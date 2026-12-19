# Networking

Plain BSD sockets work, and they are the right place to start. The TV also ships libcurl,
OpenSSL and SDL2_net. Check [Can I Use](/develop/caniuse) for the version on your target.

> [!WARNING]
> Do not link the system OpenSSL. It crosses four SONAMEs between webOS 1 and webOS 11,
> so a binary linked against one will not start on a TV carrying another.
> [Cryptography](/develop/guides/crypto) covers the spread and the ways out.

## Choose a Library

### Sockets

The TV runs Linux, so the usual BSD socket calls are there and behave normally. For a
protocol you are implementing yourself, this is the answer. Reach for a library when it
buys you something, not by default.

### libcurl

Present since webOS 1, and the version moves without breaking the ABI. One wrinkle:
before webOS 5, webOS
[shipped libcurl as `libcurl.so.5`](https://www.openembedded.org/pipermail/openembedded-core/2017-February/132583.html)
instead of `libcurl.so.4`.

[Moonlight's packaging rules](https://github.com/mariotaku/moonlight-tv/blob/main/cmake/PackageWebOS.cmake)
install a small [compatibility library](https://github.com/mariotaku/commons-c/tree/main/platform/webos/curl-abi-fix)
to bridge the two names. For a build linked to `libcurl.so.4`, the chain on
an older release looks like this.

| Object | Dependency |
| --- | --- |
| App executable | `libcurl.so.4` |
| Bundled shim named `libcurl.so.4` | `libcurl.so.5` |
| TV's `libcurl.so.5` | Supplies the curl functions |

The build uses a placeholder to give the shim the right `DT_NEEDED` entry. **Ship
only the shim.** The [build-time placeholder](https://github.com/mariotaku/commons-c/blob/main/platform/webos/curl-abi-fix/sys-placeholder/lib.c)
calls `abort()` if loaded. Check both dependencies with `readelf -d` and make
sure the real system library wins on a release with a matching SONAME.
A name shim only works for functions with compatible ABIs.

### OpenSSL

See [Cryptography](/develop/guides/crypto).

### SDL2_net

`libSDL2_net-2.0.so.0` is on every release, but it is a thin wrapper over the same sockets.
Its selling point is portability, which buys you nothing on a target that is only ever a
TV. Use it if your code already leans on SDL elsewhere. Otherwise skip it.

## Discover Devices on the Network

mDNS is the usual answer, and the TV's own client is not it.

`libavahi-client` shows up from webOS 4 on, and is missing from every release before that.
Where it is present it does not work well enough to build on, so treat the TV as having no
mDNS client and link your own into the app.

moonlight-tv takes that route. It carries
[libmicrodns](https://github.com/videolabs/libmicrodns) in `third_party/`, with a
`libdns_sd` path beside it as a second option.

## When the server never appears

Offer a manual host and port alongside discovery. If the manual connection works,
look at multicast delivery and the advertised service type. If it also fails, check
the server's listening address, port and network isolation first. For HTTPS keep the
certificate hostname when testing. Replacing it with an IP address can introduce a
second failure.

## When the catalogue loads but an IPK fails

A catalogue, icon and release asset can come from three different hosts. Follow the
redirects for the failing asset and record the final hostname, HTTP status and
`CURLcode`. Avoid recording query strings, which can contain signed download tokens.

| [libcurl result](https://curl.se/libcurl/c/libcurl-errors.html) | First check |
| --- | --- |
| `CURLE_COULDNT_RESOLVE_HOST` | Can the TV resolve this hostname? |
| `CURLE_COULDNT_CONNECT` | Is the service listening on the requested port? |
| `CURLE_PEER_FAILED_VERIFICATION` | Check the TV clock, hostname, certificate chain and trust store. |
| `CURLE_OK` with an HTML error page | Check the HTTP status and content before passing the response to the installer. |

Set [CURLOPT_ERRORBUFFER](https://curl.se/libcurl/c/CURLOPT_ERRORBUFFER.html) before
the transfer. It can tell you which certificate check failed. Keep peer and hostname
verification enabled. If the server is yours, check that it sends the intermediate
certificates as well as the leaf.
