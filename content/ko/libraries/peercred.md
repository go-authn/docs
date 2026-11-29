---
title: "peercred — 로컬 소켓의 반대편에 있는 것은 누구인가"
linkTitle: "peercred"
weight: 118
description: "go-authn/peercred는 커널이 기록한 정보로 유닉스 소켓이나 Windows 네임드 파이프 반대편의 프로세스와 사용자를 알아내고, 답할 수 없으면 거부합니다."
tags: [라이브러리, 로컬, 인가]
---

**이 연결의 반대편에 있는 로컬 사용자는 누구인가?**
유닉스 소켓이나 네임드 파이프에서 대기하는 데몬은 흔히 자기 자신의 사용자만
들여보냅니다. 누가 연결했는지는 커널이 압니다. 이 모듈은 Linux, macOS, FreeBSD,
Windows에서 커널에 그것을 묻고, 답할 수 없는 곳에서는 **거부**합니다.
`go-theca/theca`와 `go-fileshare/fileshare`가 각각 갖고 있던 사본을 대체합니다.

```sh
go get github.com/go-authn/peercred@v0.1.0
```

## 예제 {#example}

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

| 호출 | 답 |
|---|---|
| `Of(c net.Conn) (Cred, error)` | `*net.UnixConn`의 상대에 대해 커널이 기록한 `UID`, `GID`, `PID` |
| `UID(c)` | uid만 |
| `Require(c, uid)` | 상대가 `uid`일 때만 `nil`, 그 밖의 모든 결과는 `ErrDenied`를 감싼 오류 |
| `ClientPID`, `ClientSID`, `PipeClientSID` | Windows 전용: 네임드 파이프 클라이언트 뒤의 프로세스와 계정 |

## 각 시스템이 알려 주는 것 {#what-each-system-says}

| 시스템 | 출처 | uid | gid | pid |
|---|---|---|---|---|
| Linux | `SO_PEERCRED` | 있음 | 있음 | 있음, 다른 PID 네임스페이스는 `-1` |
| macOS | `LOCAL_PEERCRED`, `LOCAL_PEERPID` | 있음 | 첫 번째 그룹 | 있음 |
| FreeBSD | `LOCAL_PEERCRED` | 있음 | 첫 번째 그룹 | `-1` |
| Windows | `GetNamedPipeClientProcessId`, 프로세스의 토큰 | SID | | 있음 |
| 그 밖 | | `ErrUnsupported` | | |

pid는 로그용입니다. 프로세스가 끝나면 pid는 재사용될 수 있으므로 uid나 SID로
판단하고 pid로는 판단하지 않습니다.

## 거부가 기본값 {#refusal-is-the-default}

- 실패한 조회는 모두 오류이며, `Require`는 그 모두를 `ErrDenied`로 감쌉니다.
- `*net.UnixConn`이 아닌 연결(타입이 있는 nil 포함)은 `ErrNotUnix`, 지원 없는
  시스템은 `ErrUnsupported`입니다.
- macOS와 FreeBSD: 다른 버전의 `xucred`이거나 그룹이 없는 것은 거부됩니다.
- Linux: 연결되지 않은 소켓에 커널이 돌려주는 `(uid_t)-1` 답은 사용자로 읽지
  않고 거부됩니다.
- Windows: 프로세스나 토큰을 읽을 수 없는 클라이언트, 또는 프로세스 0은
  오류입니다.

## 무엇으로 검증하는가 {#what-it-is-checked-with}

테스트는 CI에서 Linux, macOS, Windows의 실제 커널을 대상으로 실행되고,
FreeBSD, OpenBSD, NetBSD, Solaris, illumos, DragonFly에서는 `vet`을 거치며, 여섯
가지 아키텍처로 빌드되고, `-race`와 `govulncheck`도 사용합니다. 모든 거부는
어서션으로 고정되어 있고 변이로 검증됩니다.
