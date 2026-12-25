# valk-smtp

Send standards-compliant email from pure [Valk](https://valk-lang.dev) — SMTP with STARTTLS, mTLS, OAuth2, connection pooling, DKIM signing, streaming attachments, and a full MIME builder.

**[Example](example/) · [API Reference](docs/api.md) · [Full API](docs/api-full.md)**

## Install

Requires Valk 0.12.0 or newer.

```sh
vman install github.com/0xlorenz/valk-smtp
```

## Quick start

```rust
use smtp

let message = smtp.Message {
    from: "Ada Lovelace <ada@example.com>"
    to: .{ "Charles Babbage <charles@example.com>" }
    cc: .{ "mary@example.com" }
    bcc: .{ "archive@example.com" }          // envelope only, never in headers
    subject: "Notes on the Analytical Engine"
    text: "Charles,\n\nThe notes are attached.\n\nAda"
    html: "<p>Charles,</p><p><img src=\"cid:logo@example.com\"></p><p>The notes are attached.</p>"
}
message.embed_file("logo@example.com", "logo.png") ! panic("%{E.message}")
message.attach("notes.csv", "text/csv", "step,value\n1,0.5\n")
message.attach_file("diagram.png") ! panic("%{E.message}")

let config = smtp.Config {
    host: "smtp.example.com"                // STARTTLS on port 587 by default
    username: "ada@example.com"
    password: "secret"
}
smtp.send(config, message) ! panic("Not sent: %{E.message}")
```

For production throughput with DKIM signing and retries, use a connection pool:

```rust
let signer = smtp.DkimSigner.from_file("example.com", "mail", "/etc/dkim/mail.key") ! panic("%{E.message}")
let pool = smtp.pool(smtp.Config { host: "smtp.example.com", dkim: signer }, smtp.PoolConfig {
    max_connections: 8, max_idle: 4, idle_timeout_ms: 60000, max_retries: 2
})
defer pool.close()

pool.send(message) ! panic("Not sent: %{E.message}")
```

## Highlights

- **Complete MIME builder** — Plain text, HTML, inline `cid:` images, calendar invites (`text/calendar`), attachments, email threading (`in_reply_to`/`references`), RFC 8058 one-click unsubscribe, and automatic RFC 2047/2231 UTF-8 encoding.
- **Modern TLS & SASL auth** — `STARTTLS`, implicit TLS (`465`), mutual TLS client certs, and `PLAIN`, `LOGIN`, `CRAM-MD5`, `XOAUTH2`, `OAUTHBEARER`, and `EXTERNAL` (refuses plaintext credentials by default).
- **Coroutine-safe connection pool** — Idle eviction, `NOOP` health checks, connection/message limits, stale-socket reconnects, and exponential-backoff retries on transient 4xx or network errors.
- **Built-in DKIM signing** — RFC 6376 (`rsa-sha256`) and RFC 8463 (`ed25519-sha256`) with `relaxed`/`simple` canonicalization on `Config.dkim`, `Message.dkim`, or standalone `DkimSigner`.
- **Streaming & pipelined delivery** — Automatic RFC 2920 `PIPELINING`, chunked disk streaming (`attach_file_stream`), zero-copy `render_into` / `send_raw_bytes` / `send_stream`, VERP / null reverse-path, and RFC 3461 DSN.
- **Injection-safe & structured errors** — Rejects header/filename line breaks and control characters with `invalid`, and surfaces `reply_code`, RFC 3463 `status_code`, `is_temporary`, and `is_permanent` on `smtp.Error`.

<details>
<summary><strong>Ergonomic vs. streaming & zero-copy APIs</strong></summary>

| Task | Ergonomic API | Streaming / zero-copy API |
| :--- | :--- | :--- |
| Render MIME | `message.render() String` | `message.render_into(out: io.Writer) uint` (streams QP & base64 without copies) |
| Attachments | `attach_file(path)` / `embed_file(cid, path)` | `attach_file_stream(path)` / `embed_file_stream(cid, path)` (chunked from disk) |
| Binary parts | `attach(name, type, String)` | `attach_bytes(...)` / `embed_bytes(...)` (accepts `local &[u8]`) |
| Raw delivery | `client.send_raw(from, to, String)` | `client.send_raw_bytes(from, to, &[u8])` / `client.send_stream(from, to, reader, size)` |
| Sending | `smtp.send(config, message)` | `smtp.connect_with(config)` (`client.send_many`) or `smtp.pool(config, opts)` |

</details>

<details>
<summary><strong>Connection modes, URLs, TLS/mTLS, errors & limitations</strong></summary>

| `security` | Behavior | Default port |
| :--- | :--- | :---: |
| `starttls` (default) | Plain text, then upgrade via `STARTTLS` (fails if not offered) | 587 |
| `starttls_optional` | Upgrade via `STARTTLS` when offered, else plain text | 587 |
| `tls` | Implicit TLS from the first byte (SMTPS) | 465 |
| `plain` | No TLS (local relays or test servers) | 25 |

- **Connection URLs**: `smtp.connect_url("smtps://ada\%40example.com:secret@smtp.example.com")` or `smtp://localhost:1025?security=plain&timeout_ms=10000` (supports `security`, `verify`, `auth`, `helo_name`, `allow_insecure_auth`, `timeout_ms`, `server_name`, `ca_file`, `pipelining`).
- **TLS & mTLS**: Configure `tls: .{ ca_file, server_name, min_version, max_version, certificate_file, private_key_file, key_password, verify }`. Also supports `local_host`, `cancel` (`sync.CancelToken`), and `on_debug` transcript hooks.
- **Error variants (`smtp.Error`)**: `connect`, `tls`, `auth`, `sender`, `recipient` (with `E.address`), `rejected`, `protocol`, `timeout`, `closed`, `invalid`.
  ```rust
  client.send(message) ! {
      if E is .recipient : println("No such mailbox: " + E.address)
      else if E.is_temporary : println("Try again later: " + E.message)
      else : println(E.message)
  }
  ```
- **Not supported**: `CHUNKING` (`BDAT`), partial delivery after a refused recipient, S/MIME, and direct MX delivery (send via a relay or mail provider).

</details>

## Development

```sh
make server               # Start Mailpit in Docker (STARTTLS :2525, TLS :2465)
make test                 # Run full suite (scripted + Mailpit integration tests)
SKIP_MAILPIT=1 make test  # Run offline scripted tests without Docker
make test-mailpit         # Run Mailpit integration tests only
make server-down          # Stop and remove Mailpit containers
make example              # Render and send the example message to Mailpit
make lint                 # Lint with --deny-warnings
make docs                 # Regenerate docs/api.md and docs/api-full.md
```

Override the compiler with `make vc=/path/to/valk test`.

## License

[MIT](LICENSE).
