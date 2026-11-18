# TinyDNS Wiki

TinyDNS is a header-only DNS library for Arduino. It sends DNS over any
Arduino `Client`, so it works with plain TCP (port 53) and TLS (port 853).

## Pages

- [`TinyDNSClient`](TinyDNSClient): resolving A and AAAA records from an Arduino.
- [`TinyDNSServer`](TinyDNSServer): a caching DNS server with a static host table.
- [Ad blocking](AdBlocking): blocking unwanted domains with RAM rules or a compressed flash store.
- [Configuration](Configuration): compile-time options, cache sizing, and PSRAM.
- [Testing](Testing): building and running the host-side unit tests.

API reference is generated from the source with Doxygen:
<https://pschatzmann.github.io/TinyDNS/annotated.html>.

