# valk-smtp

Sending email from [Valk](https://valk-lang.dev): an SMTP client with STARTTLS, TLS, mTLS,
OAuth2, SASL (`PLAIN`, `LOGIN`, `CRAM-MD5`, `XOAUTH2`, `OAUTHBEARER`, `EXTERNAL`), pipelining,
DSN, connection pooling with retries, DKIM signing, and streaming zero-copy delivery, paired with a
MIME message builder for text, HTML, inline images, calendar invites, attachments, threading, and
international text. Purely written in Valk, with no os-package dependencies.

Requires Valk 0.12.0 or newer.

## Install

```
vman install github.com/0xlorenz/valk-smtp
```

## Example

```rust
use smtp

let message = smtp.Message {
    from: "Ada Lovelace <ada@example.com>"
    to: .{ "Charles Babbage <charles@example.com>" }
    cc: .{ "mary@example.com" }
    bcc: .{ "archive@example.com" }          // receives it, appears nowhere in it
    subject: "Notes on the Analytical Engine"
    text: "Charles,\n\nThe notes are attached.\n\nAda"
    html: "<p>Charles,</p><p><img src=\"cid:logo@example.com\"></p><p>The notes are attached.</p>"
}
message.embed_file("logo@example.com", "logo.png") ! panic("%{E.message}")
message.attach("notes.csv", "text/csv", "step,value\n1,0.5\n")
message.attach_file("diagram.png") ! panic("%{E.message}")    // type from the extension

let config = smtp.Config {
    host: "smtp.example.com"                // STARTTLS on port 587 by default
    username: "ada@example.com"
    password: "secret"
}
smtp.send(config, message) ! panic("Not sent: %{E.message}")
```

`smtp.send` connects, sends and says goodbye. To send several messages, keep the connection:

```rust
let client = smtp.connect_with(config) ! panic("%{E.message}")
defer client.close()
each messages as message {
    client.send(message) ! println("Not sent to %{message.to.join(", ")}: %{E.message}")
}
```

## Messages

Addresses are written as a mail client shows them: `ada@example.com`, `Ada <ada@example.com>`,
or `"Lovelace, Ada" <ada@example.com>`, and `Lovelace, Ada <ada@example.com>` works as well since
every item of `to` is one address. `smtp.parse_address(text)` checks one the same way and hands
back its `name` and `email` (pass `allow_utf8: true` for internationalized `SMTPUTF8` addresses).

What `render()` / `render_into()` does for you, and `send` calls it:

- `Date`, `Message-ID` and `MIME-Version` are added. The id is made up once and kept in
  `message.message_id`, so a retry sends the same id; set `date` or `message_id` to choose them.
- Email threading (`in_reply_to`, `references`), priority (`priority`), and one-click unsubscribe
  (`list_unsubscribe`, `list_unsubscribe_one_click`, RFC 8058) headers are supported natively.
- `text`, `html`, and optional `calendar` (`text/calendar; method=REQUEST`, RFC 5545 / RFC 6047)
  become a `multipart/alternative`; inline `embed*` parts wrap `html` in `multipart/related` with
  `Content-Disposition: inline` and `Content-ID`; regular attachments wrap the message in
  `multipart/mixed`, each file in base64.
- A subject, header or name outside ASCII is written as RFC 2047 encoded-words (B-encoding by
  default, or `header_encoding: .quoted_printable` / `.auto`), and a non-ASCII attachment name as
  RFC 2231 (with continuations when long) plus an RFC 6266 ASCII fallback. A body outside ASCII or
  with long lines goes as quoted-printable, or base64 when it is mostly non-ASCII, with
  `charset=utf-8` (or `8bit` when `allow_8bit: true` and the server supports `8BITMIME`).
- Line breaks become CRLF, long headers are folded, and no line is longer than 998 characters.
  A body that is the whole message ends with a line break, since that is how SMTP ends it.
- Bcc recipients get the message through the envelope and are never written in it.

A line break in a subject, header, name or file name — or control characters and path separators
in attachment filenames — is refused with `invalid` instead of being cleaned up, and so is an
address or `Content-ID` that is not valid.

More headers go in `headers`, by name: `message.headers.set("List-Unsubscribe", "<mailto:unsubscribe@example.com>")`.
The ones the message writes itself (`From`, `Subject`, `Content-Type`, ...) are set through
their properties instead. `message.render()` returns the whole message as text, for a look at
what goes out or to store it.

## Connection Pool & Retries

For production services sending concurrent or high-volume mail, `smtp.pool(config, options)`
manages a coroutine-safe pool of reusable SMTP connections with idle eviction, `NOOP` health
checks, connection lifetime and per-connection message limits, transparent reconnect on stale
connections, and exponential-backoff retries on transient 4xx or network errors:

```rust
let pool = smtp.pool(config, smtp.PoolConfig {
    max_connections: 8
    max_idle: 4
    idle_timeout_ms: 60000
    max_retries: 2
})
defer pool.close()

pool.send(message) ! panic("Not sent: %{E.message}")
let results = pool.send_many(messages)
```

## DKIM Signing

`smtp.DkimSigner` implements RFC 6376 (`rsa-sha256`) and RFC 8463 (`ed25519-sha256`) with
`relaxed` and `simple` header/body canonicalization. Create a reusable signer once and attach it
to `Config.dkim` (to sign every message sent through a client or pool) or `Message.dkim`, or call
`signer.sign` / `signer.sign_into` / `signer.signature_header` directly:

```rust
let signer = smtp.DkimSigner.from_file("example.com", "mail", "/etc/dkim/mail.key") ! panic("%{E.message}")
let config = smtp.Config { host: "smtp.example.com", dkim: signer }
smtp.send(config, message) ! panic("%{E.message}")
```

## High-Performance & Streaming APIs

Alongside the ergonomic `render()`, `attach_file()`, `send()`, and `send_raw()` APIs, `valk-smtp`
provides streaming, zero-copy APIs that avoid full-message copies and keep memory usage bounded
on large attachments or high-throughput mailers:

- `message.render_into(out: io.Writer) uint !Error` streams headers, quoted-printable, and
  57-byte-block base64 directly into any `io.Writer` without intermediate copies.
- `message.attach_file_stream(path)` and `message.embed_file_stream(cid, path)` stream files
  directly from disk in fixed-size chunks when rendered or sent instead of buffering them in RAM.
- `message.attach_bytes(...)` and `message.embed_bytes(...)` accept `local &[u8]` slices directly.
- `client.send_raw_bytes(from, recipients, data: local &[u8])` streams raw bytes through a
  fixed-size buffered dot-stuffing writer directly onto the socket with zero full-message copies.
- `client.send_stream(from, recipients, reader: io.Reader, size: uint (0))` streams a pre-rendered
  message from any `io.Reader` directly to the server with dot-stuffing and optional `SIZE` check.
- When the server advertises `PIPELINING` (RFC 2920), `client` automatically batches envelope
  commands (disable via `Config { pipelining: false }`), and omits redundant `RSET` round-trips
  after completed `DATA` transactions.

```rust
let out = ByteBuffer.new()
let bytes = message.render_into(out) ! panic("%{E.message}")
client.send_raw_bytes("bounces@example.com", .{ "bob@example.com" }, out) ! panic("%{E.message}")
```

## Connecting

```rust
// host, port (0 is the usual one for the mode), security, username, password, timeout
let client = smtp.connect("smtp.example.com", 0, smtp.Security.tls, "ada@example.com", "secret") ! panic("%{E.message}")

// Or from a URL: smtps:// is TLS, smtp:// is STARTTLS
let client = smtp.connect_url("smtps://ada\%40example.com:secret@smtp.example.com") ! panic("%{E.message}")

// Or from settings
let client = smtp.connect_with(smtp.Config { host: "localhost", port: 1025, security: smtp.Security.plain }) ! panic("%{E.message}")
```

| `security` | what happens | usual port |
| --- | --- | --- |
| `starttls` (default) | plain text first, then TLS with `STARTTLS`; fails when the server does not offer it | 587 |
| `starttls_optional` | `STARTTLS` when offered, plain text when not | 587 |
| `tls` | TLS from the first byte, also called SMTPS or implicit TLS | 465 |
| `plain` | no TLS at all, for a relay on the same machine or a test server | 25 |

A URL query can set `security`, `verify` (`true`/`false`/`1`/`0`), `auth` (`auto`, `plain`,
`login`, `cram_md5`, `xoauth2`, `oauthbearer`, `external`), `helo_name`, `allow_insecure_auth`,
`timeout_ms`, `server_name`, `ca_file`, and `pipelining`:
`smtp://localhost:1025?security=plain&timeout_ms=10000`.

With a `username`, the client logs in with `AUTH PLAIN`, `AUTH LOGIN`, or `AUTH CRAM-MD5` in
`AuthMethod.auto` mode, or an explicit mechanism including `AuthMethod.xoauth2`,
`AuthMethod.oauthbearer` (passing the OAuth2 bearer access token in `password`), and
`AuthMethod.external` (mTLS client-certificate authentication, where `username` is optional). Long
credentials exceeding RFC 5321's 512-byte line limit automatically fall back to two-step SASL
exchange. It only sends credentials over TLS unless `allow_insecure_auth: true` is set.

The client introduces itself in `EHLO` with `helo_name`, or with the address of its own end of
the connection, as `[192.0.2.1]`, and falls back to `HELO` for a server that has no `EHLO`.
`client.extensions` holds what the server announced, and `client.has_extension("SMTPUTF8")`
asks for one. Pass `local_host` to bind to a specific outgoing IP, `cancel` (`sync.CancelToken`)
to cancel in-flight I/O, or `on_debug` to capture redacted protocol transcripts without writing
to stdout.

### TLS

The certificate of the server is checked against the system certificate authorities and the
host name (or `tls.server_name` when connecting through an IP address, tunnel, or proxy). Use
`tls.min_version` / `tls.max_version` to constrain TLS versions:

```rust
tls: .{
    ca_file: "/etc/ssl/mail.crt"          // trust this authority as well
    server_name: "smtp.example.com"       // SNI + certificate hostname override
    min_version: net.TlsVersion.tls_1_2   // minimum TLS protocol version
}
tls: .{ verify: false }                   // check nothing, open to a machine in the middle
```

A server that knows its clients by their certificate, such as a relay that trusts client
certificates or a connector that identifies the sender by its certificate, gets one this way:

```rust
tls: .{
    certificate_file: "/etc/ssl/relay.crt"
    private_key_file: "/etc/ssl/relay.key"
    key_password: ""                     // for an encrypted key
}
```

## Sending

`client.send(message)` sends the message to everyone in `to`, `cc` and `bcc`, each address
once. It returns the server's answer, which usually names the id the message was queued under.
Set `message.envelope_from` (or call `client.send_with_envelope(from, recipients, message)`) for
VERP or bounce routing — pass `""` or `"<>"` for an RFC 5321 null reverse-path (`MAIL FROM:<>`).

When the server refuses one recipient, nothing is sent and `recipient` is thrown with the
address in `E.address`; the connection stays usable. `client.send_many(messages)` sends a batch
over one connection without letting a single refused recipient abort the remaining messages.
Set `message.dsn` (or pass `DsnOptions`) to request RFC 3461 Delivery Status Notifications
(`RET`, `ENVID`, `NOTIFY`, `ORCPT`) when the server advertises `DSN`. `client.reset()` sends an
explicit `RSET`, `client.ping()` sends `NOOP`, `client.verify(addr)` sends `VRFY`, and
`client.send_raw`, `client.send_raw_bytes`, and `client.send_stream` send pre-rendered messages
with a custom envelope.

## Errors

Everything throws `smtp.Error` (a tagged union with `to_string()` conversion to `String`).
`E.reply_code` holds the SMTP code of the reply that caused it (0 when there was none),
`E.status_code` extracts the RFC 3463 enhanced status code (such as `"5.1.1"` or `"4.2.2"`) when
present, `E.reply` holds its text, and `E.is_temporary` (400..499) / `E.is_permanent` (>= 500)
classify retryability.

| variant | when |
| --- | --- |
| `connect` | the connection could not be opened, or the server refused it in its greeting |
| `tls` | the TLS handshake failed, or STARTTLS was required and not offered |
| `auth` | the login was refused, the server offers no mechanism in common, or there is no TLS |
| `sender` | the server refused the sender |
| `recipient` | the server refused a recipient; `E.address` says which |
| `rejected` | the server refused the message itself, or it is larger than the server's `SIZE` |
| `protocol` | the server sent something that is not SMTP |
| `timeout` | the server did not answer within `timeout_ms` |
| `closed` | the connection is closed, cancelled, or the server closed it with a `421` |
| `invalid` | the message or settings cannot be used: no recipients, a bad address, a line break in a header |

```rust
client.send(message) ! {
    if E is .recipient : println("No such mailbox: " + E.address)
    else if E.is_temporary : println("Try again later: " + E.message)
    else : println(E.message)
}
```

## Development

`make server` starts two [Mailpit](https://mailpit.axllent.org) servers in docker, which
accept every message and show it in a web page and an API: SMTP on 2525 with STARTTLS on offer
(web on http://localhost:8525), and SMTP over TLS on 2465 (web on http://localhost:8526), both
with a self-signed certificate generated into `tests/certs`. `make server-down` removes them.

`make test` runs the suite. Most of it talks to a scripted SMTP server that runs inside the test
process and checks the exact conversation, so it needs nothing installed; the tests named
`Mailpit: ...` send real mail to the servers above and read it back through the API. When the
servers are not running, `Mailpit: the servers are running` fails and says so.
`make test-mailpit` runs those alone, and `SKIP_MAILPIT=1 make test` skips them where docker is
not at hand. `make example` prints a rendered message and sends it to Mailpit, `make lint`
checks the sources and `make docs` regenerates the API documentation. Override the compiler with
`make vc=/path/to/valk test`.

## Not supported

- `CHUNKING` (`BDAT`): messages are transferred via `DATA` with streaming dot-stuffing, which
  every server accepts.
- Partial delivery: a refused recipient stops that message without sending it to the remaining
  recipients.
- S/MIME encryption/signing.
- Delivering straight to the recipient's server by its MX record: send through a relay or a
  mail provider.

## License

[MIT](LICENSE).
