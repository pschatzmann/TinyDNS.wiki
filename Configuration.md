# Configuration

Settings can be changed at compile time with defines, or at runtime with
methods on the client and server.

## Compile-time defines

Define these before including the library header.

| Define | Default | Meaning |
|---|---|---|
| `TINY_DNS_MAX_PACKET_SIZE` | 512 | Size of the internal message buffer, in bytes. |
| `TINY_DNS_DEFAULT_TIMEOUT_MS` | 5000 | Default resolver timeout, in milliseconds. |
| `TINY_DNS_CACHE_SIZE` | 16 | Default number of cache entries. The maximum is 254. |
| `TINY_DNS_MAX_TTL` | 3600 | Default cap for cached TTLs, in seconds. |
| `TINY_DNS_NO_PSRAM` | not set | Forces the cache into internal RAM. |

## Runtime settings

| Method | Applies to | Purpose |
|---|---|---|
| `setTimeout(ms)` | client and server | Per-query timeout. |
| `setMaxTtl(seconds)` | server | Upper bound for cached TTLs. |
| `setCacheCapacity(n)` | server | Resize the cache. Entries are dropped. |
| `clearCache()` | server | Remove all entries. |

## Cache memory

The cache table is allocated by `begin()`. Each entry takes about 90 bytes,
so a 16-entry cache needs about 1.5 KB. The exact size depends on the
compiler and target.

Placement depends on the platform:

- **ESP32 with `BOARD_HAS_PSRAM`:** the table is allocated with
  `heap_caps_calloc(MALLOC_CAP_SPIRAM)`. If PSRAM is unavailable, it falls
  back to internal RAM.
- **RP2350 with `RP2350_PSRAM_CS` (arduino-pico):** the table is allocated
  with `pmalloc()` and released with `free()`. If that fails, it falls back
  to internal RAM.
- **All other boards:** the table is allocated with `calloc()`.

Call `begin()` from `setup()`, not from a global constructor. PSRAM may not
be initialized yet while global objects are constructed.

```cpp
TinyDNSServer dnsServer(upstream, hosts);

void setup() {
  if (!dnsServer.begin(32)) {
    Serial.println("cache allocation failed");
  }
}
```

## ESP32 WiFi powersave

On ESP32, WiFi powersave can delay or drop DNS replies. The examples call:

```cpp
WiFi.setSleep(false);
```

before `WiFi.begin()`.
