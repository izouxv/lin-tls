# lin-tls

Package `tls` for Lin 0.16.1. TLS 1.2 and 1.3 clients and servers use OpenSSL 3 memory BIOs over `std.net.TcpStream`. Network addressing follows Lin's IPv4 resolver.

## Current limitations

- **Transport.** The package exposes TLS 1.2 and 1.3 byte streams over IPv4 TCP. IPv6 is unsupported. The HTTPS example sends a raw request and reads one chunk. Applications must handle HTTP framing and read the rest of the response.
- **Certificates.** Clients verify the server. Mutual TLS (mTLS) is unsupported. Each `Accept` call takes one certificate chain and an unencrypted PEM key. There is no server-side certificate selection by SNI. If OpenSSL cannot find your CA through its default paths, pass an explicit PEM file to `Connect`.
- **Blocking operations.** The public API has no deadline or cancellation parameter. A stalled peer can keep a handshake or read waiting. Serialize reads, writes and close calls, including calls through copies of the same stream. A single read returns at most 16 KiB.
- **Shutdown.** `Close()` attempts to send `close_notify` and releases the socket without waiting for the peer's reply. A successful write alone does not confirm that the peer processed the data.

### Verification and availability

The [loopback tests](tests/interop.py) passed on Apple Silicon macOS and Linux ARM64 and x86_64 with both TLS versions and both connection roles. Windows x64 builds passed cross-compilation. Native Windows execution remains unverified.

The package has not been published to the Lin registry. This repository does not yet include a license file.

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
