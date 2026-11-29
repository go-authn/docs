---
title: "peercred — who is at the other end of a local socket"
linkTitle: "peercred"
weight: 118
description: "go-authn/peercred names the process and user behind a unix socket or a Windows named pipe, from what the kernel recorded, and refuses whenever it cannot."
tags: [libraries, local, authorization]
---

**Which local user is on the other end of this connection?**
A daemon that listens on a unix socket or a named pipe often lets in only its
own user. The kernel knows who connected; this module asks it, on Linux, macOS,
FreeBSD and Windows, and **refuses** where it cannot answer. It replaces the
copies that `go-theca/theca` and `go-fileshare/fileshare` each carried.

```sh
go get github.com/go-authn/peercred@v0.1.0
```

## Example {#example}

```go
package main

import (
	"log"
	"net"
	"os"

	"github.com/go-authn/peercred"
)

func main() {
	l, err := net.Listen("unix", "/run/user/1000/app.sock")
	if err != nil {
		log.Fatal(err)
	}
	for {
		c, err := l.Accept()
		if err != nil {
			log.Fatal(err)
		}
		// Only the user running this daemon gets in; a failed lookup is a refusal.
		if err := peercred.Require(c, uint32(os.Getuid())); err != nil {
			log.Println("refused:", err)
			c.Close()
			continue
		}
		go serve(c)
	}
}

func serve(c net.Conn) { c.Close() }
```

## API {#api}

| call | answers |
|---|---|
| `Of(c net.Conn) (Cred, error)` | the `UID`, `GID` and `PID` the kernel recorded for the peer of a `*net.UnixConn` |
| `UID(c)` | the uid alone |
| `Require(c, uid)` | `nil` only when the peer is `uid`; every other outcome wraps `ErrDenied` |
| `ClientPID`, `ClientSID`, `PipeClientSID` | Windows only: the process and the account behind a named pipe's client |

## What each system says {#what-each-system-says}

| system | source | uid | gid | pid |
|---|---|---|---|---|
| Linux | `SO_PEERCRED` | yes | yes | yes, `-1` from another PID namespace |
| macOS | `LOCAL_PEERCRED`, `LOCAL_PEERPID` | yes | first group | yes |
| FreeBSD | `LOCAL_PEERCRED` | yes | first group | `-1` |
| Windows | `GetNamedPipeClientProcessId`, the process token | SID | | yes |
| other | | `ErrUnsupported` | | |

The pid is for logs: a pid can be reused once its process exits, so decide on
the uid or the SID, never on the pid.

## Refusal is the default {#refusal-is-the-default}

- Any failed lookup is an error, and `Require` wraps all of them in
  `ErrDenied`.
- A connection that is not a `*net.UnixConn`, a typed nil included, is
  `ErrNotUnix`; a system with no support is `ErrUnsupported`.
- macOS and FreeBSD: an `xucred` of another version, or with no group, is
  refused.
- Linux: the `(uid_t)-1` answer the kernel gives an unconnected socket is
  refused instead of being read as a user.
- Windows: a client whose process or token cannot be read, or process 0, is
  an error.

## What it is checked with {#what-it-is-checked-with}

The tests run against the real kernel on Linux, macOS and Windows in CI, the
package is vetted for FreeBSD, OpenBSD, NetBSD, Solaris, illumos and DragonFly
and built for six architectures, with `-race` and `govulncheck`. Every refusal
is held by an assertion, checked by mutation.
