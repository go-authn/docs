---
title: "peercred — qui est au bout d'un socket local"
linkTitle: "peercred"
weight: 118
description: "go-authn/peercred nomme le processus et l'utilisateur derrière un socket unix ou un tube nommé Windows, d'après ce que le noyau a enregistré, et refuse dès qu'il ne peut pas répondre."
tags: [bibliothèques, local, autorisation]
---

**Quel utilisateur local est au bout de cette connexion ?**
Un démon qui écoute sur un socket unix ou un tube nommé n'admet souvent que son
propre utilisateur. Le noyau sait qui s'est connecté ; ce module le lui demande,
sous Linux, macOS, FreeBSD et Windows, et **refuse** là où il ne peut pas
répondre. Il remplace les copies que `go-theca/theca` et
`go-fileshare/fileshare` portaient chacun.

```sh
go get github.com/go-authn/peercred@v0.1.0
```

## Exemple {#example}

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

| appel | répond |
|---|---|
| `Of(c net.Conn) (Cred, error)` | l'`UID`, le `GID` et le `PID` que le noyau a enregistrés pour le pair d'un `*net.UnixConn` |
| `UID(c)` | l'uid seul |
| `Require(c, uid)` | `nil` seulement si le pair est `uid` ; tout autre résultat enveloppe `ErrDenied` |
| `ClientPID`, `ClientSID`, `PipeClientSID` | Windows seulement : le processus et le compte derrière le client d'un tube nommé |

## Ce que dit chaque système {#what-each-system-says}

| système | source | uid | gid | pid |
|---|---|---|---|---|
| Linux | `SO_PEERCRED` | oui | oui | oui, `-1` depuis un autre espace de noms PID |
| macOS | `LOCAL_PEERCRED`, `LOCAL_PEERPID` | oui | premier groupe | oui |
| FreeBSD | `LOCAL_PEERCRED` | oui | premier groupe | `-1` |
| Windows | `GetNamedPipeClientProcessId`, le jeton du processus | SID | | oui |
| autre | | `ErrUnsupported` | | |

Le pid sert aux journaux : un pid peut être réutilisé une fois son processus
terminé, donc on décide sur l'uid ou le SID, jamais sur le pid.

## Le refus est la règle {#refusal-is-the-default}

- Toute recherche en échec est une erreur, et `Require` les enveloppe toutes
  dans `ErrDenied`.
- Une connexion qui n'est pas un `*net.UnixConn`, nil typé compris, donne
  `ErrNotUnix` ; un système sans prise en charge donne `ErrUnsupported`.
- macOS et FreeBSD : un `xucred` d'une autre version, ou sans groupe, est
  refusé.
- Linux : la réponse `(uid_t)-1` que le noyau donne à un socket non connecté
  est refusée au lieu d'être lue comme un utilisateur.
- Windows : un client dont le processus ou le jeton est illisible, ou le
  processus 0, est une erreur.

## Avec quoi on le vérifie {#what-it-is-checked-with}

Les tests tournent contre le vrai noyau sous Linux, macOS et Windows en CI, le
paquet est passé à `vet` pour FreeBSD, OpenBSD, NetBSD, Solaris, illumos et
DragonFly et compilé pour six architectures, avec `-race` et `govulncheck`.
Chaque refus est tenu par une assertion, vérifiée par mutation.
