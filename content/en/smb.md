---
title: "SMB server"
weight: 25
---

# The SMB server {#smb}

[`go-filesystems/smb`](https://github.com/go-filesystems/smb) is a pure-Go SMB2
server that exports any `Filesystem`, so a disk image can be mounted by the file
manager of Windows, macOS or Linux. Release: **v0.22.0** (the sections on the
server are written from the
[README](https://github.com/go-filesystems/smb/blob/v0.15.0/README.md) at
v0.15.0 and the release notes of v0.14.0 and v0.15.0; the client sections from
v0.22.0). Where this page differs from the repository, the repository wins.

| Item | Status at v0.22.0 |
|---|---|
| Server | SMB 3.1.1, encryption and signing, replay window, connection limits |
| Client engine | **in-house, the only one** (library and `smbc`) |
| go-smb2 engine | **removed** in v0.22.0 (see [migration](#v0220)) |
| Encryption | required by default; `--allow-unencrypted` warns |

## v0.22.0: the go-smb2 engine is removed {#v0220}

The client has one engine, the in-house one. Nothing changes on the wire
contract: SMB 3.1.1, NTLMv2 or Kerberos, encryption required by default.

**Migration**

- command line: drop `--engine`, or use `--engine=own`. `smbc --engine=go-smb2`
  now fails with exactly:
  `the go-smb2 engine was removed in v0.22.0; the in-house engine is the only one (drop --engine, or use --engine=own)`.
- library: delete `Engine: client.EngineGoSMB2` from `client.Options`; the
  constant no longer exists, so code that names it stops compiling. `EngineOwn`
  stays and is the default.
- `Options.Notify` (it carried the deprecation notice) is deprecated.
- `client.Initiator` remains as an alias.
- an `NTLM.Initiator` that is set is an error: the in-house engine builds the
  NTLM exchange itself.

The measurement tables further down compare the engine of v0.20.2 with go-smb2
v0.1.1; they are **historical**, kept because the engine that was measured is no
longer in the module.

Lost with the engine: end-to-end tests of the dialects 2.1, 3.0 and 3.0.2
through a client (the in-house client speaks 3.1.1 only; the server side stays
covered), and of server-side copychunk and share enumeration through a client.
They are tracked in the [smb repository](https://github.com/go-filesystems/smb/issues).

## What v0.13.0 to v0.15.0 changed {#v015}

- **SMB 3.1.1**: negotiate contexts, the pre-authentication integrity hash over
  NEGOTIATE and SESSION_SETUP, and signing with AES-GMAC when the client offers
  it. Dialects are 2.1, 3.0, 3.0.2 and 3.1.1.
- **Encryption**: AES-128-CCM on 3.0 and 3.0.2; AES-128-GCM, AES-128-CCM,
  AES-256-GCM and AES-256-CCM on 3.1.1. It is offered by default and **required**
  per share with `smb.RequireEncryption()` or for every session with
  `Server.EncryptData`.
- **Signing required**: `Server.RequireSigning` makes the server insist on
  signing for every session, whether or not the client asked.
- **Replay window** (v0.14.0): a command sequence window, so a captured signed or
  encrypted frame sent again is refused.
- **Signing enforced** (v0.14.0): a session that requires signing refuses an
  unsigned request, and on 3.1.1 a TREE_CONNECT that is neither signed nor
  encrypted ends the connection.
- **Session-hijack fix** (v0.15.0): the logins in progress are keyed by the
  session id the server allocated, not one per connection, so an injected
  SESSION_SETUP cannot overwrite another's exchange.
- **Connection limits** (v0.15.0): `Server.MaxConnections`,
  `Server.MaxPreAuthConnections`, `Server.PreAuthTimeout` and
  `Server.IdleTimeout` bound the connections and what an unauthenticated one may
  hold.

## v0.16.0 and v0.16.1: per-source caps {#v016}

- **v0.16.0**: the connections one source may hold are capped.
- **v0.16.1**: a zoned link-local source is keyed by its /64.

Release notes: [v0.16.0](https://github.com/go-filesystems/smb/releases/tag/v0.16.0),
[v0.16.1](https://github.com/go-filesystems/smb/releases/tag/v0.16.1). The values
used by theca v0.6.1 (32 per source, 16 pre-auth; loopback is not exempt) are
from its CHANGELOG.

## v0.17.2: a handle belongs to its session and tree {#v0172}

A file handle belongs to the session and tree that opened it. Before v0.17.2 a
second session on the same connection could READ, WRITE and CLOSE another
session's open file without access to its share. Now READ, WRITE, CLOSE, FLUSH,
LOCK, IOCTL, QUERY_DIRECTORY, CHANGE_NOTIFY, QUERY_INFO and SET_INFO answer
`STATUS_FILE_CLOSED` to any other session or tree (MS-SMB2 3.3.5.10 to 3.3.5.13);
the all-ones FileId no longer resolves to a connection-wide last file, and the
related-operation FileId (3.3.5.2.7.2) lives in the compound chain only. FLUSH of
an unknown handle is `STATUS_FILE_CLOSED` instead of success. Release notes:
[v0.17.2](https://github.com/go-filesystems/smb/releases/tag/v0.17.2).

## v0.20.0: `smbc` requires encryption {#v0200}

The client command `smbc` now refuses a session the server does not encrypt:
`client.Options.AllowUnencrypted` is false by default, which sets the
negotiator's `RequireEncryption`, and `Session.Encrypted()` reports the outcome.
`smbc --allow-unencrypted` opts out and prints a warning. (Until v0.20.2 the client used the
fork [`go-filesystems/go-smb2`](https://github.com/go-filesystems/go-smb2) v0.1.0;
the change is proposed upstream as
[CloudSoda/go-smb2#80](https://github.com/CloudSoda/go-smb2/pull/80).) Tested
against Samba with encryption `required` and `desired`.

## v0.21.0: the in-house client engine is the default {#v0210}

`client.Dial` and `smbc` now run on the engine of this module (SMB 3.1.1,
NTLMv2, signing and encryption required, pipelined reads and writes) instead of
go-smb2. Nothing changes on the wire contract: encryption is still required and
`--allow-unencrypted` still prints its warning.

**The opt-out** (historical: removed in v0.22.0, see [above](#v0220)), kept for
v0.21.x, printed a deprecation notice:

- command line: `smbc --engine=go-smb2 ...` (the default is `--engine=own`);
- library: `client.Options{Engine: client.EngineGoSMB2}`; the notice goes to
  `Options.Notify`, or to stderr when it is nil.

v0.21.0 takes NTLMv2 only; Kerberos arrives in v0.21.1 (next section), so that
the go-smb2 engine can still be removed in v0.22.0.

## v0.21.1: Kerberos on the in-house client engine {#v0211}

The in-house engine now logs in with Kerberos: SPNEGO (RFC 4178) over as many
legs as the initiator needs, the GSS-API mechanism of RFC 4121, the session key
taken from the Kerberos initiator and the `mechListMIC` exchanged when the
server sends one. NTLMv2 is unchanged. The core module does not depend on
Kerberos: the authenticator lives in the sub-package
`github.com/go-filesystems/smb/client/krb`.

```go
a, err := krb.FromCCache("", "")                          // KRB5CCNAME, KRB5_CONFIG
// or: krb.FromKeytab("alice.keytab", "alice", "EXAMPLE.ORG", "/etc/krb5.conf")
// or: krb.New(cl, tgt)                                   // a *krb5.Client and its TGT (v0.23.0)
ses, err := client.Dial(ctx, client.Target{Host: "fs.example.org", Share: "data"},
    client.Options{Auth: a})
```

The service principal is `cifs/<Host>` (set `Authenticator.SPN` to override), so
`Host` must be the name the KDC knows the server by, not an address. A signed
or encrypted session uses the key the AP exchange agreed on (the acceptor
subkey when the server sends one); AES-256 tickets give the 32-byte key AES-256
ciphers need.

Tested against the in-repo server, against a go-authn/kdc, and against Samba
4.22 (Debian 13) with an MIT KDC in containers: ticket cache, keytab, signed and
`server smb encrypt = required` sessions, and the refusal of a ticket made under
a key the server does not hold. Run them with `SMB_INTEROP=1 go test ./...` in
the `interop` directory (Docker needed; `SMB_INTEROP_ENGINE=podman` for podman,
rootless works).

### v0.23.0: Kerberos on go-authn/krb5 {#v0230}

`client/krb` no longer uses gokrb5: it runs on
[go-authn/krb5](https://github.com/go-authn/krb5) (v0.6.2). What changes for a
caller:

- `krb.New(cl, tgt)` takes a `*krb5.Client` and its TGT, instead of a gokrb5
  client.
- `ParseCCache` is gone; `krb.FromCCache` reads the ticket cache.
- There is no DNS SRV lookup: every realm in `krb5.conf` needs a `kdc =` line.
- `udp_preference_limit` is honoured (1 or less makes this client use TCP only; MIT krb5 tries TCP first), as gokrb5 did.
- A keytab authenticator logs in again when its TGT is about to end; a TGT you
  pass to `krb.New` is yours to renew.

Interop, measured with rootless podman 4.9.3, Samba 4.22.11 and MIT KDC
1.21.3: ticket cache, keytab, SMB encryption required, and a wrong server key
refused with `STATUS_LOGON_FAILURE`, for `aes128-cts-hmac-sha1-96` and
`aes256-cts-hmac-sha1-96`, all passing. A Samba AD DC as the KDC is an opt-in
case (`SMB_INTEROP_ADDC=1`) that needs a rootful engine, because Samba cannot
provision a DC under rootless podman; it has not been run to completion.

### The measurement behind the change (historical) {#engine-measured}

Historical: go-smb2 is no longer in the module as of v0.22.0. In-house engine (v0.20.2) against go-smb2 v0.1.1, SMB 3.1.1, AES-128-GCM,
AES-128-GMAC signing, encryption required. Median of 7 rounds (min-max):

| Case | go-smb2 | go-smb2 (A/A) | in-house | in-house vs go-smb2 |
|---|---|---|---|---|
| read 256 MiB | 189 ms (177-212) | 180 ms (172-192) | 152 ms (143-164) | 1.25x faster |
| write 256 MiB | 209 ms (194-231) | 199 ms (194-224) | 106 ms (98-128) | 2.0x faster |
| `du`, 100,000 files | 1.61 s (1.59-1.71) | 1.61 s (1.52-1.63) | 1.22 s (1.17-1.23) | 1.3x faster |
| create 5,000 small files | 7.38 s (7.28-7.46) | 7.47 s (7.22-7.59) | 6.85 s (6.76-6.88) | 7% faster |
| read 5,000 small files | 1.38 s (1.33-1.41) | 1.39 s (1.35-1.44) | 1.04 s (0.99-1.08) | 1.33x faster |

Method: host *fractal*, bare metal (Ryzen 9 7950X, Zen 4, Linux 6.8), Go 1.27.4.
Server: **Samba 4.19.5** run as an unprivileged user on loopback, pinned to cores
2-3. Client: pinned to **core 13** with **GOMAXPROCS=1**. Per round the sessions
run in the order A, B, A' and then reversed, where A' is a second go-smb2
session: **the gap between A and A' is the noise floor** (the A/A control).
Measured 2026-11-29, 1-min load 1.9-2.4 at the start of a round. The cases are
reads and writes of a 256 MiB file, `du` over 100,000 files in 1,000
directories, and creating then reading 5,000 files of 4 KiB. The in-house engine
also makes fewer allocations on all five cases. Before v0.20.2 it was slower on
large writes and small reads; the README of the repository keeps both tables.

## Measured, and where {#measured}

The README records the macOS kernel client (`mount_smbfs`, which settles on
3.1.1), the Linux kernel client in CI, and go-smb2. The Windows run it reports
predates 3.1.1 and encryption (it negotiated 3.0.2, not encrypted) and has not
been repeated.

Used by [go-fileshare/fileshare](https://github.com/go-fileshare/fileshare) and,
since [theca](https://go-theca.github.io/docs/) v0.5.0, by `theca serve`.
