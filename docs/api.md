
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
