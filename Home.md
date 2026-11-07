# TinyDNS Wiki

TinyDNS is a header-only DNS library for Arduino. It sends DNS over any
Arduino `Client`, so it works with plain TCP (port 53) and TLS (port 853).

## Pages

- [`TinyDNSClient`](https://pschatzmann.github.io/TinyDNS/class_tiny_d_n_s_client.html) ([guide](TinyDNSClient)): resolving A and AAAA records from an Arduino.
- [`TinyDNSServer`](https://pschatzmann.github.io/TinyDNS/class_tiny_d_n_s_server.html) ([guide](TinyDNSServer)): a caching DNS server with a static host table.
- [Configuration](Configuration): compile-time options, cache sizing, and PSRAM.
- [Testing](Testing): building and running the host-side unit tests.

API reference is generated from the source with Doxygen:
<https://pschatzmann.github.io/TinyDNS/annotated.html>.

## Migrating from earlier versions

The resolver class was called `DNSResolver` and is now [`TinyDNSClient`](https://pschatzmann.github.io/TinyDNS/class_tiny_d_n_s_client.html).
`using DNSResolver = TinyDNSClient;` is kept, so existing code still
compiles. Use `#include <TinyDNS.h>` as the entry point.
