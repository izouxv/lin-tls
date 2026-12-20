# lin-tls

**Experimental** · Lin 0.16.1 · OpenSSL 3

The `tls` package provides TLS 1.2 and 1.3 client and server streams over IPv4 TCP. It connects OpenSSL memory BIOs to Lin's `std.net.TcpStream`. For HTTP/2 and gRPC, use [lin-grpc](https://github.com/izouxv/lin-grpc) on its own.

## Installation

Once [Lin Packages](https://github.com/linlang-dev/packages) lists `izouxv/lin-tls`, run this in your project.

```sh
lin add izouxv/lin-tls --as tls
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
- **Blocking I/O.** Handshakes and reads can wait indefinitely. There are no public deadlines or cancellation controls. Serialize reads, writes and closes across all copies of a stream. A single read returns at most 16 KiB.
- **Disconnects.** On macOS and Linux this package uses Lin 0.16.1's TCP sender without the per-write `MSG_NOSIGNAL` protection used in lin-grpc. Writing after a peer disconnects can raise `SIGPIPE`.
- **Shutdown.** `Close()` attempts to send `close_notify` and releases the socket without waiting for the peer's reply. A successful write alone does not confirm that the peer processed the data.

### Verification and availability

The [loopback suite](tests/interop.py) uses Python's TLS implementation as the peer. It covers certificate and identity failures, SNI, ALPN, binary data across records and shutdown.

| Platform | Lin client | Lin server |
| --- | --- | --- |
| macOS Apple Silicon | TLS 1.2 and 1.3 passed | TLS 1.2 and 1.3 passed |
| Linux ARM64 | TLS 1.2 and 1.3 passed | TLS 1.2 and 1.3 passed |
| Linux x86_64 | TLS 1.2 and 1.3 passed | TLS 1.2 and 1.3 passed |
| Windows x64 | Cross-compiled only | Cross-compiled only |

Native Windows execution remains unverified. This repository has no project license file.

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

## Tests

Run from the project root with Lin and Python 3. Use an isolated test certificate valid for IP 127.0.0.1, invalid for localhost, and untrusted by default. The certificate file doubles as the test trust anchor. Keep the key outside the repository.

```sh
lin check . --deny-warnings
lin test . --no-cache
lin build tests/peer.lin -o peer
python3 tests/interop.py ./peer /path/to/test-cert.pem /path/to/test-key.pem
```

On Windows use `peer.exe` and pass its path to Python. The loopback tests check both roles and versions, binary data spanning records, ALPN, SNI, trust errors, identity mismatch and shutdown.
