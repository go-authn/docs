---
title: "A token at the bind, in a field that is not the password"
linkTitle: "Tokens (OIDC)"
weight: 75
description: "The oidc block: an OpenID Connect token carried in a SASL OAUTHBEARER bind, how many factors it counts for, and what is refused."
tags: [authnd, oidc, oauthbearer, sasl]
---

[go-authn/oidc]({{< relref "/libraries/_index.md" >}}) verifies a token into an
identity. The obvious way to carry one to an LDAP server is the password
field, and it works once and then stops: the password field is where the
[`mfa` block]({{< relref "/authnd/mfa.md" >}}) takes the code off the end, and
a token cannot be both.

So the token goes where the protocol has a place for it. A **SASL** bind's
credentials are an octet string of the mechanism's own shape, and RFC 7628's
`OAUTHBEARER` shape is a GS2 header followed by key/value pairs, one of which
is `auth=Bearer <token>`:

```
n,,^Aauth=Bearer eyJ…^A^A
```

The password field is left alone. On one listener, at the same time, a
person can type a password with a code on the end and another can send a
token.

```hcl
oidc {
  issuer   = "https://login.example.org/realms/staff"   # the "iss" a token must carry, and where discovery starts
  audience = "ldap"                                     # this server's client id at the provider

  username_claim = "eduperson_principal_name"          # the claim that holds ONE local@scope
  domains        = ["univ-a.example"]                  # REQUIRED: the scopes this issuer may assert
  # local_domain = "univ-a.example"   optional, one of domains: its people are published under their bare name
  # jwks_url       = "…"                    skips discovery, for a provider that does not publish it
  # allow_plaintext = true                  only when TLS is terminated in front of this process
  # token_type = "any_unsafe_accept_id_tokens"   opt-out, see "Only access tokens bind" below
}
```

`issuer`, `audience` and `domains` are required, and the name must be a
`local@scope` of one of them ([below]({{< relref "/authnd/tokens.md#scoped-name" >}})).
Without `username_claim`, the name is
`preferred_username`, then `email` when `email_verified` is true, then `sub`.
With the block, the root DSE advertises the mechanism:

```
$ ldapsearch -x -LLL -H ldap://127.0.0.1:3893 -s base -b '' supportedSASLMechanisms
dn:
supportedSASLMechanisms: OAUTHBEARER
```

Without it, every SASL bind is answered `authMethodNotSupported` — *not this
way*, which sends a client somewhere different from *wrong password*.

## The name must be scoped {#scoped-name}

Behind a federation proxy (eduGAIN through MyAccessID, eduTEAMS, a Keycloak
broker) one issuer vouches for people of many institutions, and "alice" at
another university is not this directory's alice. So the token's name must be
**exactly one `local@scope` whose scope is one of `domains`**
(go-authn/oidc's `ScopedName`): an unscoped name, another institution's, or one
with two `@` is refused.

`local_domain` (optional, one of `domains`) is the scope whose people are
published here under their bare local part: with `local_domain =
"univ-a.example"`, `alice@univ-a.example` is the directory's `alice`. A name of
any other allowed scope is looked up as the whole `local@scope`
(`alice@univ-b.example`).

{{< callout type="warning" >}}
**From v0.16.0 `domains` is required, and the server does not start without it.**

Before, an unscoped `preferred_username` was mapped straight onto directory
names, so any institution's alice bound as the local alice. To upgrade, add
`domains = ["<your domain>"]`, set `username_claim = "eduperson_principal_name"`
(or whichever claim your issuer fills with `local@scope`) and, if your directory
names are bare, add `local_domain = "<your domain>"`. A token whose name is
unscoped can no longer bind: configure the issuer to release a scoped claim.
{{< /callout >}}

**The comparison folds ASCII case only** (since v0.17.0), as go-authn/oidc's `ScopedName` does: `Kate@univ-a.example` with a Kelvin sign (U+212A) is a different account at the issuer and no longer binds as `kate`. The lookup and the authzid comparison used Unicode case folding before.

## Only access tokens bind {#access-tokens-only}

By default (`token_type = "at+jwt"`, since v0.24.0) the token's `typ` header must
be `at+jwt` or `application/at+jwt`, as RFC 9068 4 requires of a resource
server. Without that check, an ID token issued for this audience (the client
id) would bind as the person it names. Any other `typ`, including `JWT`, is
refused with `invalid_token`.

From v0.25.0 the token must also carry the claims RFC 9068 2.2 makes
mandatory: `iss`, `exp`, `aud`, `sub`, `client_id`, `iat` and `jti`. A claim
that is missing, `null`, empty, blank or of the wrong type counts as missing,
and the bind is refused. Configure the issuer to emit them before upgrading.

`token_type = "any_unsafe_accept_id_tokens"` is the opt-out, matched exactly: it
accepts any JWT the issuer signs for the audience whose `typ` is absent, `JWT`
or `at+jwt`, and does not require the four claims added in v0.25.0 (`sub`,
`client_id`, `iat`, `jti`); `iss`, `aud` and `exp` are still checked by the
library. `authnd check` warns when it is
set.

## Discovery happens at startup

The provider's discovery document and keys are read when the server starts,
and by `check`. A provider that cannot be reached stops the server where
somebody is watching, rather than refusing every bind later:

```
$ authnd check cases/oidc.hcl
authnd: oidc "https://127.0.0.1:1/realms/staff": oidc: reading https://127.0.0.1:1/realms/staff/.well-known/openid-configuration: Get "https://127.0.0.1:1/realms/staff/.well-known/openid-configuration": dial tcp 127.0.0.1:1: connect: connection refused
```

An issuer that is not `https` is refused, except on loopback:

```
$ authnd check cases/oidc-http.hcl
authnd: oidc "http://login.example.org/realms/staff": oidc: http://login.example.org/realms/staff is not https: the key set decides every signature, and over cleartext so does anybody on the way
```

## How many factors is a token?

**Whatever the issuer says it checked, and nothing more.** A token carries
RFC 8176's `amr`, the methods the provider used. That is the only evidence
there is, so it is what the `mfa` policy counts, **by kind**:

| `amr` method | kind |
|---|---|
| `pwd`, `pin`, `kba`, `mca` | knowledge |
| `otp`, `hwk`, `swk`, `sms`, `tel`, `sc`, `pop`, `user`, `wia`, `mfa` | possession |
| `fpt`, `face`, `iris`, `retina`, `vbm`, `geo` | inherence |
| anything else | unknown, which never satisfies `distinct_kinds` |
| no `amr` at all | one factor, possession — the token itself |

Two methods of one kind are one factor. The alternative would be this server
inventing a second factor nobody performed; and a server that believes the
issuer about *who* this is has no separate ground for disbelieving it about
*how* it checked.

With an `mfa` block, `check` says it:

```
$ authnd check sasl
ldaps://127.0.0.1:3636, base dc=example,dc=org

USER   FROM                    CAN PROVE                              PUBLISHED AS        WITH
alice  the configuration file  a password                             account, uidObject  uid
tess   the configuration file  a password and a one-time-code secret  account, uidObject  uid

alice has no uidNumber, gidNumber or homeDirectory: not a posixAccount, published as account, uidObject
tess has no uidNumber, gidNumber or homeDirectory: not a posixAccount, published as account, uidObject

a bind carries a password with a 6-digit code after it, of two different kinds
or a token from http://127.0.0.1:18481, over SASL OAUTHBEARER over TLS
  a token counts for the factors its amr claim names, so one with no amr is refused by this policy
alice has no second factor here, so a password cannot satisfy this policy; a token whose amr names two kinds still can
no reader is declared: nothing may search, and binds are not affected
sambaNTPassword is not published, so nothing here can authenticate an SMB session (NTLMv2 needs the password or its MD4, and a bind cannot answer it)

this configuration can be served
```

alice has no `totp_secret`, so a password with a code can never be enough
for them; a token whose `amr` names two kinds can, as the first bind below
shows.

## What the binds look like

The issuer here is a small test provider on loopback, and `oidctool` a test
client written for these pages: it signs a token for the name given, with
the `amr` given, sends it in an `OAUTHBEARER` bind (with an `authzid` when a
fifth argument names one), and prints the bind's result code and the
server's SASL credentials. These transcripts, and the server lines below, were printed by the v0.10.0 release binary and not run again, since `oidctool` is part of no release. Against the configuration above, over `ldaps://`:

```
$ ./oidctool alice '["pwd","otp"]' 127.0.0.1:3636 tls
bind result 0, serverSaslCreds 

$ ./oidctool alice '' 127.0.0.1:3636 tls
bind result 49

$ ./oidctool alice '["pwd","kba"]' 127.0.0.1:3636 tls
bind result 49

$ ./oidctool alice '["pwd","otp"]' 127.0.0.1:3636 tls tess
bind result 14, serverSaslCreds {"status":"insufficient_scope","openid-configuration":"http://127.0.0.1:18481/.well-known/openid-configuration"}

$ ./oidctool zed '["pwd","otp"]' 127.0.0.1:3636 tls
bind result 14, serverSaslCreds {"status":"invalid_token","openid-configuration":"http://127.0.0.1:18481/.well-known/openid-configuration"}
```

0 is success, 49 `invalidCredentials`, 14 `saslBindInProgress`. A
`["pwd","kba"]` token names two methods of one kind, so it counts once. And
to the same configuration without `cert_file` and `key_file`, on a plaintext
listener:

```
$ ./oidctool alice '["pwd","otp"]' 127.0.0.1:3893 clear
bind result 13
```

13 is `confidentialityRequired`: a token is not taken over a connection that
is not encrypted.

What the server wrote for the four binds over `ldaps://` that were refused:

```
alice was refused: mfa: the policy needs 2 factor(s) and 1 were offered
alice was refused: mfa: the policy needs 2 factor(s) and 1 were offered
alice was refused: the token is for "alice" and asks to act as "tess"; this server does not delegate
zed was refused: the token verified, and no source here publishes anybody by that name
```

and for the plaintext one:

```
a token was refused: OAUTHBEARER was offered over a connection that is not encrypted, and allow_plaintext is not set
```

A successful `OAUTHBEARER` bind leaves the connection bound as
`uid=<name>,ou=people,<base_dn>`, spelled as every other entry is.

## What it refuses

- **A token in the clear.** A bearer token needs no other half: whoever reads
  it off the wire is that person until it expires. `allow_plaintext = true`
  exists for a deployment that terminates TLS in front of this process, and
  `check` then says *a token may cross this socket in the clear*.
- **A name that is not one `local@scope` of an allowed domain**: unscoped,
  another institution's, or with more than one `@`.
- **A request to be somebody else.** The GS2 header may name an `authzid`. A
  token for alice carrying a request to act as tess is refused, not quietly
  treated as either.
- **A token for somebody no source here publishes.** The client is told only
  `invalid_token`; which names exist is not something to hand out one guess
  at a time. The reason is in the server's output.
- **Channel binding.** A GS2 header with `p=` — the client insists on
  channel binding — is refused: this server does not do it, and accepting the
  header while binding nothing would let the client believe the channel was
  checked.
- **A mechanism this server does not speak**, with `authMethodNotSupported`.

A refusal of the token itself is RFC 7628 §3.2.3's: a JSON error carrying
`openid-configuration`, returned as `saslBindInProgress` so the client can
send the `^A` that ends the exchange. A token that verifies but does not
satisfy the `mfa` policy is answered plainly `invalidCredentials`, as the
second and third binds above show.

{{< callout type="info" >}}
**A token does not set a password**

A person who has only ever signed in with a token cannot use that session to
give themselves a first password, and a person who has one must still send
it to change it. See [changing a password]({{< relref "/authnd/passwords.md" >}}).
{{< /callout >}}
