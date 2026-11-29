---
title: "Lockedfs"
weight: 27
---

# Lockedfs {#lockedfs}

[`go-filesystems/lockedfs`](https://github.com/go-filesystems/lockedfs) serialises
a driver behind one mutex, without losing any optional capability the driver
had, and latches the first failed fsync.

```go
import "github.com/go-filesystems/lockedfs"

fsys := lockedfs.Lock(driver)               // a directory, or an image with no file of its own
fsys := lockedfs.LockImage(driver, imgFile) // an image the driver reads and writes through imgFile
mu, ok := lockedfs.Mutex(fsys)              // the one lock, to run a driver setting exclusive with every call
```

The `filesystem.Filesystem` interface promises nothing about concurrent calls,
so a server that shares one image between SMB, NFS, SFTP and WebDAV needs a
lock. A wrapper struct that embeds `filesystem.Filesystem` answers only the base
methods: it silently erases `Opener`, `Truncater`, `LabelReader`, `TimesReader`,
`MetadataSetter` and a handle's `WritableFile`, and positional I/O falls back to
the whole-file path (about 70x slower). `Lock` returns a value that answers
exactly the capabilities of what it wraps: all 32 shapes are asserted by a table
test.

## fsyncgate {#fsyncgate}

`Sync` on the wrapper calls the driver's own `Sync`, else fsyncs the image given
to `LockImage`. The first failure, of that fsync or of a writable handle's
`Sync`, is latched until the wrapper is dropped: after an EIO the kernel may
report success on the retry without the data on the medium, so every later `Sync`
returns the first error. A `Sync` on an already closed handle does not latch.

## Cost {#cost}

One uncontended mutex pair per call and no allocation per call. 100% statement
coverage and the race detector run in CI.

[fileshare](https://github.com/go-fileshare/fileshare) uses it for every share.
