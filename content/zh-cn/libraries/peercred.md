---
title: "peercred — 本地套接字的另一端是谁"
linkTitle: "peercred"
weight: 118
description: "go-authn/peercred 依据内核记录的信息，说出 unix 套接字或 Windows 命名管道另一端的进程和用户，无法回答时拒绝。"
tags: [库, 本地, 授权]
---

**这个连接另一端的本地用户是谁？**
监听 unix 套接字或命名管道的守护进程，通常只放行自己的用户。谁连上来，内核是知道的；
本模块在 Linux、macOS、FreeBSD 和 Windows 上向内核询问，无法回答的地方就**拒绝**。
它取代了 `go-theca/theca` 和 `go-fileshare/fileshare` 各自带的副本。

```sh
go get github.com/go-authn/peercred@v0.1.0
```

## 示例 {#example}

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

| 调用 | 回答 |
|---|---|
| `Of(c net.Conn) (Cred, error)` | 内核为 `*net.UnixConn` 的对端记录的 `UID`、`GID` 和 `PID` |
| `UID(c)` | 仅 uid |
| `Require(c, uid)` | 只有对端是 `uid` 时才返回 `nil`；其他结果都包裹 `ErrDenied` |
| `ClientPID`, `ClientSID`, `PipeClientSID` | 仅 Windows：命名管道客户端背后的进程和账户 |

## 各系统能告诉你什么 {#what-each-system-says}

| 系统 | 来源 | uid | gid | pid |
|---|---|---|---|---|
| Linux | `SO_PEERCRED` | 有 | 有 | 有，来自其他 PID 命名空间时为 `-1` |
| macOS | `LOCAL_PEERCRED`, `LOCAL_PEERPID` | 有 | 第一个组 | 有 |
| FreeBSD | `LOCAL_PEERCRED` | 有 | 第一个组 | `-1` |
| Windows | `GetNamedPipeClientProcessId`，进程的令牌 | SID | | 有 |
| 其他 | | `ErrUnsupported` | | |

pid 只用于日志：进程退出后 pid 可能被复用，所以要依据 uid 或 SID 做决定，绝不依据 pid。

## 默认是拒绝 {#refusal-is-the-default}

- 任何失败的查询都是错误，`Require` 把它们全部包裹进 `ErrDenied`。
- 不是 `*net.UnixConn` 的连接（包括带类型的 nil）是 `ErrNotUnix`；不支持的系统是
  `ErrUnsupported`。
- macOS 和 FreeBSD：版本不同或没有组的 `xucred` 会被拒绝。
- Linux：内核对未连接套接字给出的 `(uid_t)-1` 会被拒绝，而不是当作一个用户。
- Windows：进程或令牌读不出来的客户端，或进程 0，都是错误。

## 用什么来检验 {#what-it-is-checked-with}

测试在 CI 中针对 Linux、macOS 和 Windows 的真实内核运行，对 FreeBSD、OpenBSD、
NetBSD、Solaris、illumos 和 DragonFly 做 `vet`，并为六种架构构建，同时使用 `-race`
和 `govulncheck`。每一处拒绝都由断言守住，并用变异检验过。
