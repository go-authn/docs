---
title: "peercred — ローカルソケットの向こう側にいるのは誰か"
linkTitle: "peercred"
weight: 118
description: "go-authn/peercred は、カーネルが記録した情報から unix ソケットや Windows の名前付きパイプの向こう側のプロセスとユーザーを特定し、答えられないときは拒否します。"
tags: [ライブラリ, ローカル, 認可]
---

**この接続の向こう側にいるローカルユーザーは誰か。**
unix ソケットや名前付きパイプで待ち受けるデーモンは、自分自身のユーザーだけを
通すことがよくあります。誰が接続したかはカーネルが知っています。このモジュールは
Linux、macOS、FreeBSD、Windows でそれをカーネルに尋ね、答えられない場合は
**拒否**します。`go-theca/theca` と `go-fileshare/fileshare` がそれぞれ持っていた
コピーを置き換えます。

```sh
go get github.com/go-authn/peercred@v0.1.0
```

## 例 {#example}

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

| 呼び出し | 答え |
|---|---|
| `Of(c net.Conn) (Cred, error)` | `*net.UnixConn` の相手についてカーネルが記録した `UID`、`GID`、`PID` |
| `UID(c)` | uid のみ |
| `Require(c, uid)` | 相手が `uid` のときだけ `nil`。それ以外はすべて `ErrDenied` を包んだエラー |
| `ClientPID`, `ClientSID`, `PipeClientSID` | Windows のみ：名前付きパイプのクライアントのプロセスとアカウント |

## 各システムが返すもの {#what-each-system-says}

| システム | 取得元 | uid | gid | pid |
|---|---|---|---|---|
| Linux | `SO_PEERCRED` | あり | あり | あり、別の PID 名前空間からは `-1` |
| macOS | `LOCAL_PEERCRED`, `LOCAL_PEERPID` | あり | 先頭のグループ | あり |
| FreeBSD | `LOCAL_PEERCRED` | あり | 先頭のグループ | `-1` |
| Windows | `GetNamedPipeClientProcessId`、プロセスのトークン | SID | | あり |
| その他 | | `ErrUnsupported` | | |

pid はログ用です。プロセスが終了すると pid は再利用されうるため、判断には uid か
SID を使い、pid は使いません。

## 拒否が既定 {#refusal-is-the-default}

- 失敗した問い合わせはすべてエラーで、`Require` はそれらをすべて `ErrDenied` に
  包みます。
- `*net.UnixConn` でない接続（型付き nil を含む）は `ErrNotUnix`、対応のない
  システムは `ErrUnsupported` です。
- macOS と FreeBSD：別バージョンの `xucred`、またはグループのないものは拒否
  されます。
- Linux：未接続のソケットにカーネルが返す `(uid_t)-1` は、ユーザーとして読まず
  に拒否されます。
- Windows：プロセスやトークンを読めないクライアント、またはプロセス 0 は
  エラーです。

## 何で検証しているか {#what-it-is-checked-with}

テストは CI で Linux、macOS、Windows の実際のカーネルに対して実行され、
FreeBSD、OpenBSD、NetBSD、Solaris、illumos、DragonFly では `vet` を通し、6 つの
アーキテクチャ向けにビルドし、`-race` と `govulncheck` も使います。すべての拒否は
アサーションで保持され、ミューテーションで確認されています。
