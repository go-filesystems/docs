---
title: "exfat"
weight: 60
---

# exfat {#exfat}

<img src="../../assets/fs/go-filesystems-exfat.png" width="110" align="right">

Extended FAT for large media.

Implements [`filesystem.Filesystem`]({{< relref "../interface.md" >}}). No cgo, no root.

## Status {#status}

| Read | Write | Format | Label | Symlinks | On-disk format |
|:--:|:--:|:--:|:--:|:--:|---|
| ✅ | ✅ | ✅ | ✅ | ✕ | exFAT |

## Supported {#supported}

- Read/write files
- Directories, recursive delete, rename
- Bare images + MBR/GPT
- Times (`filesystem.TimesReader`, v0.5.0): creation and modification to 10 ms, access
  to 2 s, each with its UTC-offset byte (a clear OffsetValid bit reads as `time.Local`,
  as the spec says); no change time. An invalid date is "not recorded". Checked against
  an image written by macOS `newfs_exfat`

## Not implemented {#not-implemented}

- No POSIX symlinks, permissions or ACLs (not in exFAT)

## Sync {#sync}

Since v0.9.0, `Sync` on a file opened through `OpenReader` reports what it can
promise. A backing with a `Sync` of its own (an `*os.File`) is flushed and its
error returned. A writable backing with none (an in-memory image, a bare
`io.WriterAt`) returns `ErrSyncUnsupported`, which wraps `errors.ErrUnsupported`
as fsync(2) answers EINVAL, instead of the `nil` that claimed a durability that
did not happen. A caller that only needs the bytes written can treat
`errors.Is(err, ErrSyncUnsupported)` as success. A volume opened over a bare
reader refuses every write, so its `Sync` stays `nil`.

## Untrusted input {#untrusted-input}

Every allocation a value in the image can size is bounded before it happens: a
cluster buffer is allocated only after the cluster's last byte has been read, and
a directory is at most 256 MiB. A hostile image gets an error, not an
out-of-memory kill. Since v0.7.1 `DeleteDir` refuses a directory cycle before it
frees anything (the `go-volumes/safeio` walk: `safeio.ErrCycle`, and
`safeio.ErrTooDeep` past 256 levels).

## Install {#install}

```bash
go get github.com/go-filesystems/exfat
```

- Source: <https://github.com/go-filesystems/exfat>
- API reference: <https://pkg.go.dev/github.com/go-filesystems/exfat>

{{< callout type="info" >}}
See the module's README for full, up-to-date details.
{{< /callout >}}
