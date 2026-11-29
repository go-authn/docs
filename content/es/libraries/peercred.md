---
title: "peercred — quién está al otro extremo de un socket local"
linkTitle: "peercred"
weight: 118
description: "go-authn/peercred nombra el proceso y el usuario tras un socket unix o una tubería con nombre de Windows, según lo que el kernel registró, y rechaza cuando no puede responder."
tags: [bibliotecas, local, autorización]
---

**¿Qué usuario local está al otro extremo de esta conexión?**
Un demonio que escucha en un socket unix o en una tubería con nombre suele
admitir solo a su propio usuario. El kernel sabe quién se conectó; este módulo
se lo pregunta, en Linux, macOS, FreeBSD y Windows, y **rechaza** donde no
puede responder. Sustituye las copias que `go-theca/theca` y
`go-fileshare/fileshare` llevaban cada uno.

```sh
go get github.com/go-authn/peercred@v0.1.0
```

## Ejemplo {#example}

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

| llamada | responde |
|---|---|
| `Of(c net.Conn) (Cred, error)` | el `UID`, el `GID` y el `PID` que el kernel registró para el par de un `*net.UnixConn` |
| `UID(c)` | solo el uid |
| `Require(c, uid)` | `nil` solo si el par es `uid`; cualquier otro resultado envuelve `ErrDenied` |
| `ClientPID`, `ClientSID`, `PipeClientSID` | solo Windows: el proceso y la cuenta tras el cliente de una tubería con nombre |

## Qué dice cada sistema {#what-each-system-says}

| sistema | fuente | uid | gid | pid |
|---|---|---|---|---|
| Linux | `SO_PEERCRED` | sí | sí | sí, `-1` desde otro espacio de nombres PID |
| macOS | `LOCAL_PEERCRED`, `LOCAL_PEERPID` | sí | primer grupo | sí |
| FreeBSD | `LOCAL_PEERCRED` | sí | primer grupo | `-1` |
| Windows | `GetNamedPipeClientProcessId`, el token del proceso | SID | | sí |
| otro | | `ErrUnsupported` | | |

El pid sirve para los registros: un pid puede reutilizarse cuando su proceso
termina, así que se decide por el uid o el SID, nunca por el pid.

## El rechazo es lo normal {#refusal-is-the-default}

- Toda consulta fallida es un error, y `Require` las envuelve todas en
  `ErrDenied`.
- Una conexión que no es un `*net.UnixConn`, un nil tipado incluido, es
  `ErrNotUnix`; un sistema sin soporte es `ErrUnsupported`.
- macOS y FreeBSD: un `xucred` de otra versión, o sin grupo, se rechaza.
- Linux: la respuesta `(uid_t)-1` que el kernel da a un socket no conectado se
  rechaza en lugar de leerse como un usuario.
- Windows: un cliente cuyo proceso o token no se puede leer, o el proceso 0,
  es un error.

## Con qué se comprueba {#what-it-is-checked-with}

Las pruebas se ejecutan contra el kernel real en Linux, macOS y Windows en CI,
el paquete se pasa por `vet` para FreeBSD, OpenBSD, NetBSD, Solaris, illumos y
DragonFly y se compila para seis arquitecturas, con `-race` y `govulncheck`.
Cada rechazo está sujeto por una aserción, comprobada por mutación.
