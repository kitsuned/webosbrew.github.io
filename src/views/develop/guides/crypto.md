# Cryptography

A native app can fail before opening its first connection if the loader cannot
find the OpenSSL libraries it was linked against. Check both `libssl` and
`libcrypto` when choosing a deployment target.

## The Trap

OpenSSL crosses four SONAMEs between webOS 1 and webOS 11. A binary linked against one
requires the exact name in its dependency list. Some releases ship more than one.

| webOS | OpenSSL | SONAME |
| --- | --- | --- |
| 1.x to 4.10 | 1.0.1, then 1.0.2 from 3.5 | `libssl.so.1.0.0` |
| 5.x | 1.0.2 | `libssl.so.1.0.2` |
| 6.x | 1.0.2 and 1.1.1, both present | `libssl.so.1.0.2`, `libssl.so.1.1` |
| 7.x, 8.x | 1.1.1 | `libssl.so.1.1` |
| 9.x to 11.x | 3.0.9, 3.0.13, 3.2.3 | `libssl.so.3` |

`libcrypto` carries the same version suffix as `libssl` in these rows, so this is
not only a TLS problem. An app that never opens a socket, and only wants SHA-256 or AES, is
tied to the same narrow band of TVs.

The 4.10 and 5.x rows both list OpenSSL 1.0.2. A binary requesting
`libssl.so.1.0.0` still needs that name even when `libssl.so.1.0.2` is present.

A connection can also fail after the libraries load. Protocol versions, cipher suites
and the certificate chain all matter. The OpenSSL version string alone cannot tell you
which of these failed.

[Can I Use](/develop/caniuse) carries the same data, and warns against the library for
this reason.

## Ways Out

### Let libcurl Carry TLS

For HTTPS, let libcurl select its TLS backend. Check the libcurl SONAME too. It changes
from `libcurl.so.5` to `libcurl.so.4` at webOS 5. See [Networking](/develop/guides/native/net).

It solves TLS and nothing else. If you want a hash or a cipher of your own as well, you
still need one of the two below.

### Bundle mbedTLS

mbedTLS is small, permissively licensed and built to be vendored, so you can carry one
known version to every TV and stop caring what the system has. It covers the primitives as
well as TLS, and curl can be built against it.

### Bundle OpenSSL

Heavier, and worth it only when you need something mbedTLS lacks.

## Which failure are you seeing?

* **The app exits before its first log line.** Inspect the executable and bundled
  libraries with `readelf -d`. A plugin may pull in a specific `libcrypto` even if
  the executable links only to curl. See [Library Version](/develop/guides/library-version/).
* **The server rejects the handshake.** Capture the TLS error from your client and
  check which protocol versions the endpoint accepts. Check the final download host
  as well as the original URL.
* **Unable to get local issuer certificate.** The client could not build a trusted
  chain. Check the certificates served by that host and the CA bundle used by the
  app. Bundling a TLS implementation still leaves you responsible for supplying and
  updating trust anchors.

[curl's certificate guide](https://curl.se/docs/sslcerts.html) explains how to select
a CA store. Keep both hostname and chain verification enabled when diagnosing failures.
