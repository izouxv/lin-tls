# lin-tls

**Experimental** · Lin 0.16.1 · OpenSSL 3

The `tls` package provides TLS 1.2 and 1.3 client and server streams over IPv4 TCP. It connects OpenSSL memory BIOs to Lin's `std.net.TcpStream`. For HTTP/2 and gRPC, [lin-grpc](https://github.com/izouxv/lin-grpc) depends on this package.

## Installation

Version 0.1.2 uses [generated FFI bindings](#regenerating-the-ffi). The Git example uses the published 0.1.1 tag until 0.1.2 is released.

For a fresh project with Lin 0.16.1, install the [runtime dependencies](#runtime-dependencies) and run these commands in a POSIX shell.

```sh
(
set -e
mkdir lin-tls-demo
cd lin-tls-demo
cat > lin.toml <<'TOML'
[package]
name = "demo"
version = "0.1.0"
entry = "main.lin"

[dependencies]
tls = { git = "https://github.com/izouxv/lin-tls.git", tag = "0.1.1" }
TOML
cat > main.lin <<'LIN'
import tls

pub fun Main() {
    match tls.Connect("example.com", 443, "", ["http/1.1"]) {
        .Ok(conn) => {
            Println(conn.NegotiatedProtocol())
            conn.Close()
        }
        .Err(e) => Println(e)
    }
}
LIN
lin run main.lin
)
```

The example requires internet access and an OpenSSL trust store. For an existing project, use the following command instead of the Git dependency. Once [Lin Packages](https://github.com/linlang-dev/packages) lists `izouxv/lin-tls` 0.1.2, run this in your project.

```sh
lin add izouxv/lin-tls --as tls --version 0.1.2
```

The alias preserves `import tls` in the examples below.

## Supported features

- `Connect` verifies the certificate chain and DNS name or IPv4 address. DNS names also enable client SNI. Supply a PEM CA file or use OpenSSL's default trust paths.
- `Accept` takes ownership of an accepted TCP connection and uses a PEM certificate chain and matching unencrypted key.
- Both roles support ALPN, negotiated protocol lookup, binary reads and writes, and TLS shutdown. See [Usage](#usage) for connection ownership and EOF handling.

## Current limitations

These limits describe the Lin API. OpenSSL itself offers additional capabilities.

- **HTTPS and networking.** IPv6 is unsupported. The HTTPS example sends a raw HTTP/1.1 request and reads one chunk. Applications must parse HTTP framing and read the remaining response.
- **Certificates and trust.** No mutual TLS, encrypted private keys or server certificate selection by SNI. OpenSSL's default CA paths may differ from the OS trust store. The API exposes no custom verification callback, CRL configuration or OCSP status checks.
- **TLS configuration.** Each connection creates its own OpenSSL context. The API exposes no cipher suite selection, session cache or resumption controls, or TLS 1.3 early data (0-RTT).
- **Blocking I/O.** Connect, Accept and Read can wait indefinitely. ConnectUntil limits client handshake I/O only. There is no cancellation API. Serialize reads, writes and closes across all copies of a stream. A single read returns at most 16 KiB.
- **Disconnects.** [SendTCP](tls/send.lin) uses per-write `MSG_NOSIGNAL` on macOS and Linux. It relies on Lin 0.16.1 socket field offsets and netpoll functions. Recheck these when upgrading Lin. Windows uses the standard sender.
- **Shutdown.** `Close()` attempts to send `close_notify` and releases the socket without waiting for the peer's reply. A successful write alone does not confirm that the peer processed the data.

### Verification and availability

The [loopback suite](tests/interop.py) uses Python's TLS implementation as the peer. It covers certificate and identity failures, SNI, ALPN, binary data across records and shutdown.

| Platform | Lin client | Lin server |
| --- | --- | --- |
| macOS Apple Silicon | TLS 1.2 and 1.3 passed | TLS 1.2 and 1.3 passed |
| Linux ARM64 | TLS 1.2 and 1.3 passed | TLS 1.2 and 1.3 passed |
| Linux x86_64 | TLS 1.2 and 1.3 passed | TLS 1.2 and 1.3 passed |
| Windows x64 | Cross-compiled only | Cross-compiled only |

The 0.1.2 run covered macOS and Linux ARM64. Linux x86_64 was cross-compiled for this version and its runtime results above are from earlier builds. Native Windows execution remains unverified. This repository has no project license file.

## Regenerating the FFI

The generator reads `openssl/ssl.h` and `openssl/err.h` for 38 functions. For the five Unix entry points in [system.lin](tls/system.lin), it extracts declarations **only** from `$LIN_HOME/std/net/net.lin` and gives bindgen a temporary C header. No runtime source checkout is needed. The two netpoll symbols still depend on Lin 0.16.1.

Only maintainers changing the bindings need [bindgen 0.1.0](https://github.com/lin-community/bindgen/tree/0.1.0), Clang, Python 3.9+ and the development headers. Applications use the checked-in files. Bindgen's static mode emits private `@Extern` declarations here. The native libraries still load dynamically.

The following commands reproduce the check on Apple Silicon with Lin 0.16.1, Apple Clang 21 and OpenSSL 3.6.3. Run from the repository root with `LIN_HOME` set to the Lin installation. Header versions can affect the generated parameter names.

```sh
(
set -e
tmp=$(mktemp -d)
git clone --depth 1 --branch 0.1.0 https://github.com/lin-community/bindgen.git "$tmp/bindgen"
test "$(git -C "$tmp/bindgen" rev-parse HEAD)" = "197197e0c614f690eaff3c72eddf700e9966c540"
export BINDGEN="$tmp/bindgen-cli"
(cd "$tmp/bindgen" && lin build cmd/bindgen -o "$BINDGEN")
python3 tools/generate_ffi.py --include "$(brew --prefix openssl@3)/include" --check
)
```

Remove `--check` to regenerate the macOS, Linux and Windows bindings together. Review the diff and rerun the interop tests before committing.

## Runtime dependencies

| Target | OpenSSL 3 shared libraries |
| --- | --- |
| Apple Silicon macOS | `brew install openssl@3` under `/opt/homebrew` |
| Linux x86_64 or ARM64 (glibc) | `libssl.so.3` and `libcrypto.so.3` |
| Windows x64 | `libssl-3-x64.dll` and `libcrypto-3-x64.dll` from the same distribution beside the executable |

## Usage

```lin
import tls

fun Fetch() -> String ! String {
    let conn = try tls.Connect("example.com", 443, "", ["http/1.1"])
    defer { conn.Close() }
    _ = try conn.Write("GET / HTTP/1.1\r\nHost: example.com\r\nConnection: close\r\n\r\n")
    // Return just the first chunk.
    conn.Read(4096)
}
```

- `tls.Connect(host, port, caFile, alpn)` verifies the certificate chain and DNS name or IPv4 address. DNS names also send SNI. Supply a PEM CA file or use `""` for OpenSSL's default trust paths. These can differ from the OS trust store.
- `tls.Accept(tcp, certFile, keyFile, alpn)` takes ownership of an accepted TCP stream even on failure. Supply a PEM certificate chain and matching unencrypted PEM key. Do not reuse or close the original TCP stream.
- Both return `tls.Stream ! String`. Pass an empty list to disable ALPN. If both sides offer protocols, the server selects its first match or rejects the handshake. `NegotiatedProtocol()` returns the selected name or `""`.
- Serialize operations on each stream. `Write(data)` sends the complete binary string or reports an error. `Read(max)` returns up to 16 KiB per call. With positive `max`, an empty result means TLS close_notify. Abrupt TCP EOF is an error.
- Always call `Close()`. It attempts close_notify and releases the connection. Copies share the same state.

## Low-level transport for HTTP/2

- `ConnectUntil(host, port, caFile, alpn, deadline)` takes an absolute `std.time.NowNanos()` deadline or zero. After DNS and TCP connect, the remaining time sets per-operation handshake timeouts. These are cleared on success. This is not a hard total deadline.
- In record mode, one reader may borrow `stream.Transport()` for TCP receives only. Never close the borrowed socket. Forward ciphertext in chunks of at most 16 KiB, in order, to a single owner that calls `stream.DecodeRecords(packet)`, `stream.Write`, `stream.ReceivedClose()` and `stream.Close()` serially. Start with an empty packet to drain buffered records. Do not mix this mode with `stream.Read`. Check `ReceivedClose()` for close_notify after processing returned data.
- `tls.SendTCP(tcp, bytes)` writes raw TCP bytes and can return a partial count. Never send application data directly to a TLS socket.

## Tests

Run from the project root with Lin and Python 3. Use an isolated test certificate valid for IP 127.0.0.1, invalid for localhost, and untrusted by default. The certificate file doubles as the test trust anchor. Keep the key outside the repository.

```sh
lin check . --deny-warnings
lin test . --no-cache
lin build tests/peer.lin -o peer
python3 tests/interop.py ./peer /path/to/test-cert.pem /path/to/test-key.pem
```

On Windows use `peer.exe` and pass its path to Python. The loopback tests check both roles and versions, binary data spanning records, ALPN, SNI, trust errors, identity mismatch and shutdown.
