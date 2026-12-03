
# Documentation

Namespaces: [main](#main)

---

# main

## Enums for 'main'

```js
// How to log in.
+ enum AuthMethod { auto, plain, login, cram_md5, xoauth2, oauthbearer }
// How the connection is protected with TLS.
+ enum Security { plain, starttls, starttls_optional, tls }
```

### AuthMethod

How to log in.

### Security

How the connection is protected with TLS.

## Functions for 'main'

```js
// Reads an `smtp://` or `smtps://` URL as a `Config`.
+ fn config_from_url(text: String, timeout_ms: uint (30000)) Config !Error
// Opens a connection to `host` and logs in when `username` is given.
+ fn connect(host: String, port: u16 (0), security: Security (Security.starttls), username: String (""), password: String (""), timeout_ms: uint (30000)) Client !Error
// Opens a connection described by an `smtp://` or `smtps://` URL; see `config_from_url`.
+ fn connect_url(text: String, timeout_ms: uint (30000)) Client !Error
// Opens a connection described by a `Config`: greets the server, switches to TLS as `security` says, and logs in when `username` is set.
+ fn connect_with(config: Config) Client !Error
// The date as RFC 5322 writes it, such as `Tue, 22 Sep 2026 14:07:09 +0000`, with the offset of the zone the date is in.
+ fn format_date(date: DateTime) String
// Reads an address as it is written in a message: `ada@example.com`, `<ada@example.com>`, `Ada Lovelace <ada@example.com>` or `"Lovelace, Ada" <ada@example.com>`.
+ fn parse_address(text: String, allow_utf8: bool (false)) Address !Error
// Connects, sends one message and closes the connection again. Returns what the server answered to the message, which often names the id it was queued under.
+ fn send(config: Config, message: Message) String !Error
```

### config_from_url

Reads an `smtp://` or `smtps://` URL as a `Config`.

`smtps://` is TLS from the first byte and `smtp://` switches to TLS with `STARTTLS`, which
the server has to offer. The URL may carry the credentials:
`smtp://user%40example.com:secret@smtp.example.com:587`. The query string can set
`security` (`plain`, `starttls`, `starttls_optional` or `tls`), `verify` (`true`/`false`/`1`/`0`),
`auth` (`auto`, `plain`, `login`, `cram_md5`, `xoauth2` or `oauthbearer`), `helo_name`,
`allow_insecure_auth` (`true`/`false`/`1`/`0`), `timeout_ms`, `server_name`, `ca_file`,
and `pipelining` (`true`/`false`/`1`/`0`).

```valk
let config = smtp.config_from_url("smtp://localhost:1025?security=plain") ! panic("%{E.message}")
```

### connect

Opens a connection to `host` and logs in when `username` is given.

A `port` of 0 picks the usual one for `security`. See `Config` for everything else, and
`connect_with` to set it.

```valk
let client = smtp.connect("smtp.example.com", 587, smtp.Security.starttls, "ada@example.com", "secret") ! panic("%{E.message}")
defer client.close()
```

### connect_url

Opens a connection described by an `smtp://` or `smtps://` URL; see `config_from_url`.

### connect_with

Opens a connection described by a `Config`: greets the server, switches to TLS as
`security` says, and logs in when `username` is set.

```valk
let client = smtp.connect_with(smtp.Config {
    host: "smtp.example.com"
    username: "ada@example.com"
    password: "secret"
}) ! panic("%{E.message}")
```

### format_date

The date as RFC 5322 writes it, such as `Tue, 22 Sep 2026 14:07:09 +0000`, with the offset
of the zone the date is in.

### parse_address

Reads an address as it is written in a message: `ada@example.com`, `<ada@example.com>`,
`Ada Lovelace <ada@example.com>` or `"Lovelace, Ada" <ada@example.com>`.

Throws `invalid` when the text is not one address. By default the address must be ASCII: a
local part of letters, digits, dots and ``!#$%&'*+-/=?^_`{|}~``, and a domain of letters,
digits, hyphens and dots, or an address literal such as `[192.0.2.1]`. Pass
`allow_utf8: true` to allow internationalized UTF-8 addresses (`SMTPUTF8`, RFC 6531). The
name may be any text, except that it cannot hold a line break.

```valk
let address = smtp.parse_address("Ada <ada@example.com>") ! panic("%{E.message}")
println(address.name)   // Ada
println(address.email)  // ada@example.com
```

### send

Connects, sends one message and closes the connection again. Returns what the server
answered to the message, which often names the id it was queued under.

```valk
smtp.send(config, message) ! panic("%{E.message}")
```

## Classes for 'main'

```js
// An email address, with the name shown for it.
+ class Address {
    // The address itself, such as `ada@example.com`.
    + email: String
    // The display name, such as `Ada Lovelace`; empty when there is none.
    + name: String

    // Returns the domain: everything after the `@`, or `""` when there is no `@`.
    + fn domain() String
}
```

### Address

An email address, with the name shown for it.

#### email

The address itself, such as `ada@example.com`.

#### name

The display name, such as `Ada Lovelace`; empty when there is none.

#### domain

Returns the domain: everything after the `@`, or `""` when there is no `@`.

```js
// A file sent along with a message.
+ class Attachment {
    // Optional `Content-ID` (with or without surrounding `<` `>`), used to reference an inline part as `cid:...` from HTML.
    + content_id: String
    // The MIME type, such as `application/pdf` or `text/csv; charset=utf-8`.
    + content_type: String
    // The bytes of the file.
    + data: String
    // Optional path to a file on disk to stream while rendering, avoiding buffering the whole file in memory. Used when non-empty and `data` is empty.
    + file_path: String
    // The name the file is shown and saved under.
    + filename: String
    // Whether the part is shown inline (wrapped with HTML in `multipart/related` when HTML is present) rather than as a downloadable attachment.
    + inline: bool
}
```

### Attachment

A file sent along with a message.

#### content_id

Optional `Content-ID` (with or without surrounding `<` `>`), used to reference an inline
part as `cid:...` from HTML.

#### content_type

The MIME type, such as `application/pdf` or `text/csv; charset=utf-8`.

#### data

The bytes of the file.

#### file_path

Optional path to a file on disk to stream while rendering, avoiding buffering the whole
file in memory. Used when non-empty and `data` is empty.

#### filename

The name the file is shown and saved under.

#### inline

Whether the part is shown inline (wrapped with HTML in `multipart/related` when HTML is
present) rather than as a downloadable attachment.

```js
// A connection to a mail server, ready to send messages.
+ class Client {
    // Whether the client logged in.
    ~ authenticated: bool
    // Whether `close` was called, or the connection broke.
    ~ closed: bool
    // The settings this client was opened with.
    ~ config: Config
    // Prints every line sent and received to stdout when true (unless `on_debug` is set); credentials are left out.
    + debug: bool
    // The extensions the server announced in its `EHLO` reply, by keyword in upper case, each with the rest of its line: `SIZE` with `"35882577"`, `AUTH` with `"PLAIN LOGIN"`. Empty for a server that only speaks `HELO`.
    ~ extensions: Map[String]
    // The first line of the server's greeting, without its code.
    ~ greeting: String
    // Optional debug log callback receiving each protocol line (`C: ...` / `S: ...`) with credentials redacted. When set, replaces stdout `println` output.
    + on_debug: ?fn(String)()
    // Whether the connection runs over TLS.
    ~ tls_active: bool

    // Says goodbye with `QUIT` and closes the connection. Does nothing when it is closed already.
    + fn close() void
    // Returns whether the server announced an extension, such as `SMTPUTF8` or `PIPELINING`.
    + fn has_extension(name: String) bool
    // Sends `NOOP` and returns whether the server answered, to check that the connection is still up.
    + fn ping() bool
    // Sends `RSET` to clear any pending mail transaction on the server.
    + fn reset() void !Error
    // Sends a message and returns what the server answered to it, which often names the id it was queued under.
    + fn send(message: Message) String !Error
    // Sends a message that is already rendered, with an envelope of its own: `from` is where bounces go (pass `""` or `"<>"` for the RFC 5321 null reverse-path `MAIL FROM:<>`), and `recipients` is who receives it, whatever the headers in `data` say.
    + fn send_raw(from: String, recipients: Array[String], data: String) String !Error
    // Zero-copy counterpart of `send_raw` accepting a byte slice `local &[u8]` and streaming directly onto the socket through a fixed-size dot-stuffing buffer without copying `data`.
    + fn send_raw_bytes(from: String, recipients: Array[String], data: local &[u8]) String !Error
    // Streams a rendered message from `reader` directly onto the socket through a fixed-size dot-stuffing buffer without loading the message into memory.
    + fn send_stream(from: String, recipients: Array[String], reader: Reader, size: uint (0)) String !Error
    // Sends `message` using an explicit SMTP envelope (`envelope_from` and `recipients`) without altering the message's `From`, `To` or `Cc` headers.
    + fn send_with_envelope(envelope_from: String, recipients: Array[String], message: Message) String !Error
}
```

### Client

A connection to a mail server, ready to send messages.

Messages go one after another over the same connection. A client belongs to one coroutine
or one thread at a time.

#### authenticated

Whether the client logged in.

#### closed

Whether `close` was called, or the connection broke.

#### config

The settings this client was opened with.

#### debug

Prints every line sent and received to stdout when true (unless `on_debug` is set);
credentials are left out.

#### extensions

The extensions the server announced in its `EHLO` reply, by keyword in upper case, each
with the rest of its line: `SIZE` with `"35882577"`, `AUTH` with `"PLAIN LOGIN"`. Empty
for a server that only speaks `HELO`.

#### greeting

The first line of the server's greeting, without its code.

#### on_debug

Optional debug log callback receiving each protocol line (`C: ...` / `S: ...`) with
credentials redacted. When set, replaces stdout `println` output.

#### tls_active

Whether the connection runs over TLS.

#### close

Says goodbye with `QUIT` and closes the connection. Does nothing when it is closed
already.

#### has_extension

Returns whether the server announced an extension, such as `SMTPUTF8` or `PIPELINING`.

#### ping

Sends `NOOP` and returns whether the server answered, to check that the connection is
still up.

#### reset

Sends `RSET` to clear any pending mail transaction on the server.

#### send

Sends a message and returns what the server answered to it, which often names the id it
was queued under.

The message goes to everyone in `to`, `cc` and `bcc`. Uses `message.envelope_from` as
`MAIL FROM` when set, otherwise `message.from`. When the server refuses one recipient,
nothing is sent and `recipient` is thrown, naming that address.

#### send_raw

Sends a message that is already rendered, with an envelope of its own: `from` is where
bounces go (pass `""` or `"<>"` for the RFC 5321 null reverse-path `MAIL FROM:<>`), and
`recipients` is who receives it, whatever the headers in `data` say.

Line breaks in `data` are sent as CRLF, and lines that start with a dot are escaped.

#### send_raw_bytes

Zero-copy counterpart of `send_raw` accepting a byte slice `local &[u8]` and streaming
directly onto the socket through a fixed-size dot-stuffing buffer without copying `data`.

Pass `""` or `"<>"` as `from` for an RFC 5321 null reverse-path (`MAIL FROM:<>`).

#### send_stream

Streams a rendered message from `reader` directly onto the socket through a fixed-size
dot-stuffing buffer without loading the message into memory.

Pass `size > 0` when the wire size is known so the server's `SIZE` limit is checked and
advertised on `MAIL FROM`; pass `0` when unknown. Pass `""` or `"<>"` as `from` for a
null reverse-path (`MAIL FROM:<>`).

#### send_with_envelope

Sends `message` using an explicit SMTP envelope (`envelope_from` and `recipients`)
without altering the message's `From`, `To` or `Cc` headers.

Pass `""` or `"<>"` as `envelope_from` for an RFC 5321 null reverse-path (`MAIL FROM:<>`).

```js
// Everything needed to open a connection.
+ class Config {
    // Allows logging in over a connection without TLS. Leave it off unless the network in between is trusted, such as a relay on the same machine.
    + allow_insecure_auth: bool
    // The login mechanism.
    + auth: AuthMethod
    // Optional cancellation token applied to the connection's I/O operations.
    + cancel: ?CancelToken
    // The name this client introduces itself with in `EHLO`. Empty sends the address of this end of the connection, as `[192.0.2.1]`.
    + helo_name: String
    // Host name or address of the server.
    + host: String
    // Optional local IP address to bind the outgoing TCP socket to. Null lets the OS choose.
    + local_host: ?String
    // Optional debug log callback receiving each protocol line (`C: ...` / `S: ...`) with credentials redacted. When set, replaces stdout `println` output.
    + on_debug: ?fn(String)()
    // The password or OAuth2 access token to log in with.
    + password: String
    // Whether to use RFC 2920 command pipelining when the server advertises `PIPELINING`.
    + pipelining: bool
    // Port of the server; 0 picks the usual one for `security`: 25 for `plain`, 587 for `starttls` and `starttls_optional`, 465 for `tls`.
    + port: u16
    // How the connection is protected.
    + security: Security
    // How long connecting may take, and how long any one reply may take, in milliseconds.
    + timeout_ms: uint
    // TLS settings, used by every security mode but `plain`.
    + tls: TlsOptions
    // The user name to log in with, or "" to send without logging in.
    + username: String

    // Returns `port`, or the usual port of `security` when it is 0.
    + fn port_or_default() u16
}
```

### Config

Everything needed to open a connection.

`connect` builds one of these, and `connect_with` and `send` take one. It holds the
password, so keep it out of logs.

#### allow_insecure_auth

Allows logging in over a connection without TLS. Leave it off unless the network in
between is trusted, such as a relay on the same machine.

#### auth

The login mechanism.

#### cancel

Optional cancellation token applied to the connection's I/O operations.

#### helo_name

The name this client introduces itself with in `EHLO`. Empty sends the address of this
end of the connection, as `[192.0.2.1]`.

#### host

Host name or address of the server.

#### local_host

Optional local IP address to bind the outgoing TCP socket to. Null lets the OS choose.

#### on_debug

Optional debug log callback receiving each protocol line (`C: ...` / `S: ...`) with
credentials redacted. When set, replaces stdout `println` output.

#### password

The password or OAuth2 access token to log in with.

#### pipelining

Whether to use RFC 2920 command pipelining when the server advertises `PIPELINING`.

#### port

Port of the server; 0 picks the usual one for `security`: 25 for `plain`, 587 for
`starttls` and `starttls_optional`, 465 for `tls`.

#### security

How the connection is protected.

#### timeout_ms

How long connecting may take, and how long any one reply may take, in milliseconds.

#### tls

TLS settings, used by every security mode but `plain`.

#### username

The user name to log in with, or "" to send without logging in.

#### port_or_default

Returns `port`, or the usual port of `security` when it is 0.

```js
// Thrown by every operation of this package.
+ union Error {
    connect(String, uint, String)
    tls(String, uint, String)
    auth(String, uint, String)
    sender(String, uint, String)
    recipient(String, uint, String, String)
    rejected(String, uint, String)
    protocol(String, uint, String)
    timeout(String)
    closed(String, uint, String)
    invalid(String)

    + get address: String
    // True when the error came from a permanent SMTP reply (500 or higher).
    + get is_permanent: bool
    // True when the error came from a temporary SMTP reply (400..499) and may succeed later.
    + get is_temporary: bool
    + get message: String
    + get reply: String
    + get reply_code: uint
    + fn to_string() String
}
```

### Error

Thrown by every operation of this package.

- `connect(message, reply_code, reply)`: the TCP connection could not be opened, the server
  refused the connection in its greeting, or reading and writing failed.
- `tls(message, reply_code, reply)`: the TLS handshake failed, its settings could not be
  used, or STARTTLS was required and the server does not offer it.
- `auth(message, reply_code, reply)`: the server rejected the credentials, offers no
  mechanism this package speaks, or the credentials would have gone over a connection without
  TLS.
- `sender(message, reply_code, reply)`: the server refused the sender (`MAIL FROM`).
- `recipient(message, reply_code, reply, address)`: the server refused a recipient
  (`RCPT TO`); `address` holds which one.
- `rejected(message, reply_code, reply)`: the server refused the message itself, at `DATA` or
  after it, or the message is larger than the server accepts.
- `protocol(message, reply_code, reply)`: the server sent something this package did not
  expect.
- `timeout(message)`: the server did not answer in time.
- `closed(message, reply_code, reply)`: the connection is closed, or the server answered
  `421` to say it is closing it.
- `invalid(message)`: the message or the settings cannot be used as they are: a missing
  sender or recipient, an address that is not valid, a line break in a header, or a URL that
  is not an SMTP URL.

`reply_code` holds the three digit SMTP code of the reply that caused the error, and 0 when
there was none. A code from 400 to 499 is temporary, so the same message may succeed later;
one from 500 up is permanent. `reply` holds the text of that reply.

#### is_permanent

True when the error came from a permanent SMTP reply (500 or higher).

#### is_temporary

True when the error came from a temporary SMTP reply (400..499) and may succeed later.

```js
// An email: who it is from and for, what it says, and what comes with it.
+ class Message {
    // Allows sending UTF-8 text bodies as `8bit` instead of quoted-printable/base64 when all lines fit within 998 bytes. `Client.send` negotiates `BODY=8BITMIME` when advertised.
    + allow_8bit: bool
    // The files (and inline parts) that go with the message.
    + attachments: Array[Attachment]
    // Recipients who receive a copy without appearing anywhere in the message.
    + bcc: Array[String]
    // Recipients who receive a copy, visible to everyone.
    + cc: Array[String]
    // The date the message shows; null uses the moment it is rendered.
    + date: ?DateTime
    // Optional SMTP envelope sender (`MAIL FROM`) for VERP or bounce routing. Set to `"<>"` for a null reverse-path. Empty uses `from`.
    + envelope_from: String
    // The sender shown in the `From` header. Also used for SMTP `MAIL FROM` unless `envelope_from` is set.
    + from: String
    // More headers, such as `List-Unsubscribe` or `X-Priority`, by name. The headers this class writes itself cannot be set here.
    + headers: Map[String]
    // The HTML body. With `text` as well, the message carries both and the mail client shows the one it prefers.
    + html: String
    // Optional `In-Reply-To` message id, such as `<prev@example.com>`, for email threading.
    + in_reply_to: String
    // The `Message-ID` header, such as `<id@example.com>`. Empty makes one up when the message is rendered, and keeps it here, so that sending the message again sends the same id.
    + message_id: String
    // Optional `References` message ids, such as `.{ "<root@example.com>", "<prev@example.com>" }`, for email threading.
    + references: Array[String]
    // The address replies go to, when it is not `from`.
    + reply_to: String
    // Allows internationalized UTF-8 email addresses (`SMTPUTF8`, RFC 6531). Sending such a message requires the server to advertise `SMTPUTF8`.
    + smtputf8: bool
    // The subject line.
    + subject: String
    // The plain text body.
    + text: String
    // The main recipients.
    + to: Array[String]

    // Adds a file with its name, MIME type and bytes.
    + fn attach(filename: String, content_type: String, data: String) void
    // Adds a file with its name, MIME type and raw byte slice.
    + fn attach_bytes(filename: String, content_type: String, data: local &[u8]) void
    // Adds the file at `path`, under its own name, reading its contents into memory.
    + fn attach_file(path: String, content_type: String ("")) void !Error
    // Adds the file at `path`, under its own name, to be streamed directly from disk when rendered or sent instead of buffering the entire file in memory.
    + fn attach_file_stream(path: String, content_type: String ("")) void !Error
    // Embeds an inline part referenced from `html` as `<img src="cid:...">` (`multipart/related`).
    + fn embed(content_id: String, filename: String, content_type: String, data: String) void
    // Embeds an inline part from a raw byte slice, referenced from `html` via `cid:...`.
    + fn embed_bytes(content_id: String, filename: String, content_type: String, data: local &[u8]) void
    // Embeds the file at `path` as an inline part referenced from `html` via `cid:...`.
    + fn embed_file(content_id: String, path: String, content_type: String ("")) void !Error
    // Embeds the file at `path` as an inline part streamed directly from disk when rendered.
    + fn embed_file_stream(content_id: String, path: String, content_type: String ("")) void !Error
    // Returns the addresses the message is delivered to: `to`, `cc` and `bcc`, without the names and without doubles.
    + fn recipients() Array[String] !Error
    // Returns the message as it goes over the wire: headers and body with CRLF line breaks, no line longer than 998 characters, and everything outside ASCII encoded.
    + fn render() String !Error
    // Streams the rendered RFC 5322 / MIME message directly into `out` and returns the total number of bytes written.
    + fn render_into(out: Writer) uint !Error
}
```

### Message

An email: who it is from and for, what it says, and what comes with it.

Addresses are written the way they appear in a mail client: `ada@example.com` or
`Ada Lovelace <ada@example.com>`. Recipients in `bcc` receive the message without appearing
in it.

```valk
let message = smtp.Message {
    from: "Ada <ada@example.com>"
    to: .{ "bob@example.com" }
    subject: "The report"
    text: "It is attached."
}
message.attach("report.csv", "text/csv", "a,b\n1,2\n")
```

#### allow_8bit

Allows sending UTF-8 text bodies as `8bit` instead of quoted-printable/base64 when all
lines fit within 998 bytes. `Client.send` negotiates `BODY=8BITMIME` when advertised.

#### attachments

The files (and inline parts) that go with the message.

#### bcc

Recipients who receive a copy without appearing anywhere in the message.

#### cc

Recipients who receive a copy, visible to everyone.

#### date

The date the message shows; null uses the moment it is rendered.

#### envelope_from

Optional SMTP envelope sender (`MAIL FROM`) for VERP or bounce routing. Set to `"<>"`
for a null reverse-path. Empty uses `from`.

#### from

The sender shown in the `From` header. Also used for SMTP `MAIL FROM` unless
`envelope_from` is set.

#### headers

More headers, such as `List-Unsubscribe` or `X-Priority`, by name. The headers this
class writes itself cannot be set here.

#### html

The HTML body. With `text` as well, the message carries both and the mail client
shows the one it prefers.

#### in_reply_to

Optional `In-Reply-To` message id, such as `<prev@example.com>`, for email threading.

#### message_id

The `Message-ID` header, such as `<id@example.com>`. Empty makes one up when the message is
rendered, and keeps it here, so that sending the message again sends the same id.

#### references

Optional `References` message ids, such as `.{ "<root@example.com>", "<prev@example.com>" }`,
for email threading.

#### reply_to

The address replies go to, when it is not `from`.

#### smtputf8

Allows internationalized UTF-8 email addresses (`SMTPUTF8`, RFC 6531). Sending such a
message requires the server to advertise `SMTPUTF8`.

#### subject

The subject line.

#### text

The plain text body.

#### to

The main recipients.

#### attach

Adds a file with its name, MIME type and bytes.

#### attach_bytes

Adds a file with its name, MIME type and raw byte slice.

#### attach_file

Adds the file at `path`, under its own name, reading its contents into memory.

An empty `content_type` is taken from the file extension, and is
`application/octet-stream` for an extension `fs.mime_type` does not know. Throws
`invalid` when the file cannot be read.

#### attach_file_stream

Adds the file at `path`, under its own name, to be streamed directly from disk when
rendered or sent instead of buffering the entire file in memory.

Throws `invalid` when `path` does not refer to a readable regular file.

#### embed

Embeds an inline part referenced from `html` as `<img src="cid:...">` (`multipart/related`).

#### embed_bytes

Embeds an inline part from a raw byte slice, referenced from `html` via `cid:...`.

#### embed_file

Embeds the file at `path` as an inline part referenced from `html` via `cid:...`.

Throws `invalid` when the file cannot be read or `content_id` is invalid.

#### embed_file_stream

Embeds the file at `path` as an inline part streamed directly from disk when rendered.

Throws `invalid` when the file cannot be opened or `content_id` is invalid.

#### recipients

Returns the addresses the message is delivered to: `to`, `cc` and `bcc`, without the
names and without doubles.

Throws `invalid` when one of them is not a valid address.

#### render

Returns the message as it goes over the wire: headers and body with CRLF line breaks,
no line longer than 998 characters, and everything outside ASCII encoded.

Throws `invalid` when the message has no sender or no recipient, an address is not
valid, or a header holds a line break, which could otherwise smuggle in headers of its
own.

#### render_into

Streams the rendered RFC 5322 / MIME message directly into `out` and returns the total
number of bytes written.

Validates all headers, addresses and attachments before writing any bytes. Encodes text
bodies and attachments in fixed-size chunks (including streaming `file_path` attachments
from disk) without allocating full-message copies.

```js
// TLS settings for a connection.
+ class TlsOptions {
    // A directory of more certificate authorities to trust.
    + ca_dir: ?String
    // A PEM file with more certificate authorities to trust.
    + ca_file: ?String
    // A PEM file with the client certificate, optionally followed by the intermediate certificates, sent when the server asks for one.
    + certificate_file: ?String
    // The password of an encrypted private key.
    + key_password: String
    // Highest TLS protocol version accepted. Null uses OpenSSL's default.
    + max_version: ?TlsVersion
    // Lowest TLS protocol version accepted. Null uses OpenSSL's default.
    + min_version: ?TlsVersion
    // The PEM private key of `certificate_file`. Null reads it from `certificate_file`.
    + private_key_file: ?String
    // Overrides the SNI server name and certificate hostname check, useful when connecting through an IP address, SSH tunnel or proxy. Null uses `Config.host`.
    + server_name: ?String
    // Whether the certificate of the server is checked.
    + verify: bool
}
```

### TlsOptions

TLS settings for a connection.

The defaults verify the server certificate against the system CA bundle, which is what a
mail provider with a certificate from a public CA needs. A server with a self-signed
certificate needs its certificate in `ca_file`, or `verify: false` to check nothing, which
leaves the connection open to a machine in the middle.

The certificate is checked against the host that was connected to (or `server_name`, when
set). A server that wants to know the client by its certificate, such as a relay that trusts
client certificates, gets the one in `certificate_file`.

#### ca_dir

A directory of more certificate authorities to trust.

#### ca_file

A PEM file with more certificate authorities to trust.

#### certificate_file

A PEM file with the client certificate, optionally followed by the intermediate
certificates, sent when the server asks for one.

#### key_password

The password of an encrypted private key.

#### max_version

Highest TLS protocol version accepted. Null uses OpenSSL's default.

#### min_version

Lowest TLS protocol version accepted. Null uses OpenSSL's default.

#### private_key_file

The PEM private key of `certificate_file`. Null reads it from `certificate_file`.

#### server_name

Overrides the SNI server name and certificate hostname check, useful when connecting
through an IP address, SSH tunnel or proxy. Null uses `Config.host`.

#### verify

Whether the certificate of the server is checked.
