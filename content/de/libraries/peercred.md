---
title: "peercred — wer am anderen Ende eines lokalen Sockets sitzt"
linkTitle: "peercred"
weight: 118
description: "go-authn/peercred benennt Prozess und Benutzer hinter einem Unix-Socket oder einer Windows-Named-Pipe nach dem, was der Kernel festgehalten hat, und verweigert, sobald es nicht antworten kann."
tags: [Bibliotheken, lokal, Autorisierung]
---

**Welcher lokale Benutzer sitzt am anderen Ende dieser Verbindung?**
Ein Daemon, der auf einem Unix-Socket oder einer Named Pipe lauscht, lässt oft
nur seinen eigenen Benutzer herein. Der Kernel weiß, wer sich verbunden hat;
dieses Modul fragt ihn danach, unter Linux, macOS, FreeBSD und Windows, und
**verweigert**, wo es nicht antworten kann. Es ersetzt die Kopien, die
`go-theca/theca` und `go-fileshare/fileshare` je mitführten.

```sh
go get github.com/go-authn/peercred@v0.1.0
```

## Beispiel {#example}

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

| Aufruf | Antwort |
|---|---|
| `Of(c net.Conn) (Cred, error)` | `UID`, `GID` und `PID`, die der Kernel für die Gegenstelle eines `*net.UnixConn` festgehalten hat |
| `UID(c)` | nur die uid |
| `Require(c, uid)` | `nil` nur, wenn die Gegenstelle `uid` ist; jedes andere Ergebnis umhüllt `ErrDenied` |
| `ClientPID`, `ClientSID`, `PipeClientSID` | nur Windows: Prozess und Konto hinter dem Client einer Named Pipe |

## Was jedes System sagt {#what-each-system-says}

| System | Quelle | uid | gid | pid |
|---|---|---|---|---|
| Linux | `SO_PEERCRED` | ja | ja | ja, `-1` aus einem anderen PID-Namensraum |
| macOS | `LOCAL_PEERCRED`, `LOCAL_PEERPID` | ja | erste Gruppe | ja |
| FreeBSD | `LOCAL_PEERCRED` | ja | erste Gruppe | `-1` |
| Windows | `GetNamedPipeClientProcessId`, das Token des Prozesses | SID | | ja |
| sonstige | | `ErrUnsupported` | | |

Die pid dient den Logs: Eine pid kann nach dem Ende ihres Prozesses
wiederverwendet werden, also entscheidet man nach uid oder SID, nie nach der
pid.

## Verweigerung ist der Normalfall {#refusal-is-the-default}

- Jede fehlgeschlagene Abfrage ist ein Fehler, und `Require` umhüllt alle in
  `ErrDenied`.
- Eine Verbindung, die kein `*net.UnixConn` ist, auch ein typisiertes nil, ist
  `ErrNotUnix`; ein System ohne Unterstützung ist `ErrUnsupported`.
- macOS und FreeBSD: ein `xucred` einer anderen Version oder ohne Gruppe wird
  verweigert.
- Linux: die Antwort `(uid_t)-1`, die der Kernel einem nicht verbundenen Socket
  gibt, wird verweigert, statt als Benutzer gelesen zu werden.
- Windows: ein Client, dessen Prozess oder Token nicht lesbar ist, oder der
  Prozess 0, ist ein Fehler.

## Woran es geprüft wird {#what-it-is-checked-with}

Die Tests laufen in der CI gegen den echten Kernel unter Linux, macOS und
Windows, das Paket wird für FreeBSD, OpenBSD, NetBSD, Solaris, illumos und
DragonFly mit `vet` geprüft und für sechs Architekturen gebaut, mit `-race`
und `govulncheck`. Jede Verweigerung wird von einer Assertion gehalten, per
Mutation geprüft.
