# [`TinyDNSClient`](https://pschatzmann.github.io/TinyDNS/class_tiny_d_n_s_client.html)

[`TinyDNSClient`](https://pschatzmann.github.io/TinyDNS/class_tiny_d_n_s_client.html) resolves hostnames by sending a DNS query over a generic
Arduino `Client`. Each lookup opens a connection, sends the query, reads
the answer, and closes the connection.

## Constructing a client

```cpp
WiFiClient net;
TinyDNSClient dns(net, IPAddress(1, 1, 1, 1));  // server on port 53
```

Use a `Client` that is not shared with other code during a lookup. The
client object can be reused for later calls.

## IPv4 lookups

```cpp
IPAddress ip;
if (dns.resolve("example.com", ip)) {
  Serial.println(ip);
} else {
  Serial.println((int)dns.lastResult());  // see DNSResult
}
```

## IPv6 lookups

`resolveV6()` returns the raw 16-byte address. It does not use `IPAddress`,
because IPv6 support in `IPAddress` differs across Arduino cores.

```cpp
uint8_t addr6[16];
if (dns.resolveV6("example.com", addr6)) {
  // addr6 holds the 16 bytes of the AAAA record
}
```

## Rewriting a URL in place

The `String&` overload replaces only the hostname in a URL. The scheme,
port, and path stay the same.

```cpp
String url = "http://example.com:8080/status";
if (dns.resolve(url)) {
  Serial.println(url);  // http://93.184.216.34:8080/status
}
```

## Errors and TTL

- `lastResult()` returns a `DNSResult` for the most recent call, such as
  `ConnectFailed`, `Timeout`, `ServerError`, or `NotFound`.
- `lastTtl()` returns the TTL in seconds of the last successful answer.
- `setTimeout(ms)` sets the per-query timeout. The default is 5000 ms.

## Protocol notes

- Messages use the 2-byte length prefix from RFC 1035 section 4.2.2.
- Only the first matching answer record is returned. CNAME records are not
  followed.
- The client supports TCP only. For DNS over TLS, pass a TLS client such as
  `WiFiClientSecure` and connect to port 853 through the matching server
  address.
