# [`TinyDNSServer`](https://pschatzmann.github.io/TinyDNS/class_tiny_d_n_s_server.html)

[`TinyDNSServer`](https://pschatzmann.github.io/TinyDNS/class_tiny_d_n_s_server.html) answers DNS queries that arrive over TCP. It checks three
sources in order:

1. The static **host table** ([`TinyDNSHost`](https://pschatzmann.github.io/TinyDNS/struct_tiny_d_n_s_host.html) entries).
2. The **LRU cache** of earlier answers.
3. The **upstream** [`TinyDNSClient`](https://pschatzmann.github.io/TinyDNS/class_tiny_d_n_s_client.html), whose answers are stored in the cache.

## Basic setup

The upstream resolver must use a different `Client` from the one that
accepts incoming connections.

```cpp
WiFiClient upstreamNet;
TinyDNSClient upstream(upstreamNet, IPAddress(1, 1, 1, 1));

TinyDNSHost hosts[] = {
    {"esp32.local", IPAddress(192, 168, 1, 50)},
    {"gateway.local", IPAddress(192, 168, 1, 1)},
};

TinyDNSServer dnsServer(upstream, hosts);
WiFiServer listener(53);

void setup() {
  dnsServer.begin();  // allocates the cache
  listener.begin();
}

void loop() {
  WiFiClient client = listener.available();
  if (client) {
    dnsServer.handle(client);  // one query per connection
    client.stop();
  }
}
```

## Host table

- The array must stay alive while the server runs. The server keeps a
  pointer to it, not a copy.
- Host-table answers do not use the cache and do not contact upstream.
- An AAAA query for a host with only an IPv4 address returns an empty answer
  (NODATA).
- Names are case-insensitive.

Other ways to set the table:

```cpp
TinyDNSServer dnsServer(upstream, hosts, 2);  // pointer and count
dnsServer.setHosts(hosts, 2);                 // change it later
```

## Cache

- Entries are keyed by `(name, qtype)`, and names are case-insensitive.
- When the cache is full, the least recently used entry is evicted.
- A record expires after its upstream TTL. `setMaxTtl(seconds)` caps that
  value. The default cap is 3600 seconds.
- Only A and AAAA questions are answered. Other types get `NOTIMP`.

Statistics and management:

```cpp
dnsServer.clearCache();
dnsServer.setCacheCapacity(32);  // drops existing entries
size_t n = dnsServer.cacheSize();
size_t cap = dnsServer.cacheCapacity();
uint32_t hits = dnsServer.cacheHits();
uint32_t misses = dnsServer.cacheMisses();
```

## Calling begin()

The cache is allocated by `begin()`, not by the constructor. This lets
PSRAM initialize first. Call `begin()` from `setup()`. If it returns
`false`, no cache is available. Queries still go to the host table and to
upstream.

See [Configuration](Configuration) for memory placement.

## Example

See `examples/DNSServer/DNSServer.ino`. It prints cache statistics for each
query.
