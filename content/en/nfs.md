---
title: "NFS server"
weight: 26
---

# The NFS server {#nfs}

[`go-filesystems/nfs`](https://github.com/go-filesystems/nfs) is a pure-Go NFSv3
server that exports any `Filesystem`. This page covers the server limits that
bound what an unauthenticated peer can make it hold, and the security advisories
published for it. Release: **v0.19.3**. Where this page differs from the
repository, the repository wins.

## The record-buffer budget {#record-budget}

Record framing (RFC 5531 record marking) is read before any authentication, so
any peer that can reach the port can ask the server to buffer a record. Two
other limits bound the calls (`MaxInFlight`, 32 per connection, and
`MaxInFlightTotal`, 128 server-wide) and the size of one record (`MaxRecord`,
2 MiB). Since v0.19.3 the **bytes** the record buffers hold have a budget of
their own, shared by all connections.

- The length each fragment header announces is charged to the budget before the
  fragment's bytes are read, and a buffer grows only into room already charged.
- The charge is released when the call has run or its connection ends, also
  when a panic unwinds the call.
- A record that holds nothing yet and finds no room waits unread; if no room is
  freed before the record's deadline (`RecordTimeout`), its connection is
  dropped. A record that already holds a part is dropped at once rather than
  wait for records that wait for it.
- A record larger than the whole budget is refused at once.

Before v0.19.3 the buffers were not counted, and 128 calls of 2 MiB held 589 MiB
resident at the peak (Go 1.27.4, linux/arm64); with the budget the same load
peaks near 330 MiB. That is one measurement, not a bound.

| Option | Where | Default | Meaning |
|---|---|---|---|
| `MaxRecordBytes` | `nfs.ConnLimits`, `rpc.Server` | 160 MiB (`rpc.DefaultMaxRecordBytes`) | Byte budget of the record buffers of all connections. Zero means the default. |
| `RecordTimeout` | `nfs.ConnLimits`, `rpc.Server` | 30 s (`rpc.DefaultRecordTimeout`) | How long the rest of a record may take once its first byte has arrived, or how long a record waits for budget. Zero means the default. |
| `MaxInFlightTotal` | `nfs.ConnLimits` | 128 | Calls in flight across all connections. Raise it together with `MaxRecordBytes`. |
| `MaxInFlight` | `nfs.ConnLimits` | 32 | Calls in flight per connection (-1: one at a time). |

The default, 160 MiB, is 128 WRITEs of 1 MiB and a quarter to spare. `nfs.Server`
passes `ConnLimits.MaxRecordBytes` and `ConnLimits.RecordTimeout` to the RPC
server it owns.

## Security advisories {#advisories}

Upgrade to v0.19.3 or later: it contains every fix below.

| Advisory | Severity | Affected | Fixed | Summary |
|---|---|---|---|---|
| [GHSA-x7r7-xfm5-hhgr](https://github.com/go-filesystems/nfs/security/advisories/GHSA-x7r7-xfm5-hhgr) | Medium (CWE-770) | < 0.19.3 | v0.19.3 | Unauthenticated peers could make the RPC server hold more record-buffer memory than its limits implied. Fixed by the budget above. Workaround before the upgrade: firewall the port, lower `MaxInFlightTotal` or `MaxRecord`. |
| [GHSA-pg28-mjwc-p666](https://github.com/go-filesystems/nfs/security/advisories/GHSA-pg28-mjwc-p666) | Low (CWE-863) | 0.17.0 to 0.19.0 | v0.19.1 | A permitted client could end another client's `NFS3ERR_JUKEBOX` run with a call refused on its arguments alone. |
| [GHSA-v2wh-5qvc-g7xf](https://github.com/go-filesystems/nfs/security/advisories/GHSA-v2wh-5qvc-g7xf) | Low (CWE-400, CWE-770) | 0.17.0 to 0.18.0 | v0.18.1 | The JUKEBOX bound could be defeated by evicting entries of its table. |
| [GHSA-rrww-jg3c-wrr2](https://github.com/go-filesystems/nfs/security/advisories/GHSA-rrww-jg3c-wrr2) | High (CWE-672, CWE-706) | < 0.17.0 | v0.17.0 | Stale file handles resolved to a different object at the same path. Handles of earlier versions are refused once; clients must remount. |
