[`TinyDNSServer`](TinyDNSServer) can refuse queries for unwanted domains, such as ad and tracker hosts. Blocking runs before the host table, the cache, and the upstream resolver. The library provides two blocklists:

- [`TinyDNSBlocklist`](https://pschatzmann.github.io/TinyDNS/class_tiny_d_n_s_blocklist.html): a RAM-based set of rules. You can add and remove rules at runtime.
- [`TinyDNSHuffmanStore`](https://pschatzmann.github.io/TinyDNS/class_tiny_d_n_s_huffman_store.html): a read-only, compressed list kept in flash (PROGMEM). It holds about 250,000 domains in roughly 1.8 MB.

Both are attached to the server's blocklist, and the server answers blocked queries with a sinkhole policy.

## Matching rules

- **Suffix matching.** A rule for `ads.example.com` also blocks `a.b.ads.example.com`. The check walks the query name from the full name to the top-level domain, and the most specific rule wins.
- **Allow rules win.** If a name is in both lists, it is allowed. An allow rule for `good.ads.com` lets that name and its subdomains through, even when `ads.com` is blocked.
- **Names are case-insensitive**, and a trailing dot is ignored.

Lists can use hosts format, AdBlock format, or plain domains:

```
0.0.0.0 ads.example.com         # hosts format; 127.0.0.1 also works
0.0.0.0 *.tracker.example.net   # the "*." prefix is removed
||ads.example.org^              # AdBlock block rule
@@||good.ads.example.org^       # AdBlock allow rule
plain.example.net               # plain domain
```

Lines with options (`$third-party`), paths, or cosmetic filters (`##`) are skipped, because they cannot be expressed as whole-domain rules. Localhost-style names such as `localhost` and `broadcasthost` are skipped too.

## RAM blocklist

Load rules from any `Stream`-like object, such as an SD `File`:

```cpp
TinyDNSServer dnsServer(upstream);

File f = SD.open("/blocklist.txt");
dnsServer.blocklist().loadHosts(f);   // or loadAllowList(f) for allow rules
f.close();

dnsServer.blocklist().blockDomain("tracker.example.net");
dnsServer.blocklist().allowDomain("api.example.com");
```

RAM use is about 45 bytes per domain on average. The full HaGeZi Multi PRO list (252,163 domains) takes about 11 MB, so this loader is only practical on boards with PSRAM or on a computer.

## Flash store

For large lists, generate a Huffman-coded store and compile it into the sketch. The store is read directly from flash, so RAM use stays small.

Generate the store from any hosts, AdBlock, or plain list (plain or `.gz`). Run this from the library folder:

```bash
python3 tools/gen_huffman_blocklist.py <list> \
    -o examples/AdBlocker/blocklist_data.h --name adblock_store --format incbin
```

- `--format incbin` (recommended) writes the tables as binary files next to the header, named `blocklist_data.h.index.bin`, `.prefix_bits.bin`, and `.suffix_bits.bin`, and embeds them with the assembler's `.incbin` directive. Keep those files next to the header. This works with GCC-based cores: ESP32, RP2040, and SAMD. It does not work on AVR.
- `--format carray` writes everything as C arrays in one header. It is portable, but the header is about 11 MB for the full list and takes much longer to compile.

Then use the store in the sketch:

```cpp
#include "blocklist_data.h"  // generated; defines adblock_store

TinyDNSHuffmanStore blocklistStore(adblock_store);

void setup() {
  if (!blocklistStore.begin()) {
    // invalid data: regenerate blocklist_data.h
  }
  dnsServer.blocklist().attachStore(&blocklistStore);
}
```

`contains()` is an exact-match check, so the server's suffix walk calls it once for each label. Attached store entries are checked after the RAM rules at each suffix, so a RAM allow rule still overrides the store. The store does not change at runtime, so to update the list, regenerate the header and rebuild.

The store is GPL-3 when it is built from the HaGeZi list (see [`data/README.md`](https://github.com/pschatzmann/TinyDNS/blob/main/data/README.md)). The rest of the library is MIT.

## Sinkhole policy

Choose how blocked names are answered:

| Policy | A query | Other query types |
| --- | --- | --- |
| `TinyDNSBlockPolicy::Sinkhole` (default) | Sinkhole address (default `0.0.0.0`) | NODATA (no answer, RCODE 0) |
| `TinyDNSBlockPolicy::NXDomain` | NXDOMAIN | NXDOMAIN |
| `TinyDNSBlockPolicy::Refused` | REFUSED | REFUSED |

```cpp
dnsServer.setBlockPolicy(TinyDNSBlockPolicy::Sinkhole);
dnsServer.setSinkholeAddress(IPAddress(0, 0, 0, 0));
dnsServer.setSinkholeTtl(60);  // seconds; the default is 60
```

Blocking applies to every query type, including HTTPS (type 65) and SVCB (type 64). Otherwise a blocked name could return address hints that bypass the sinkhole. Blocked answers are not cached, so a change to the lists takes effect right away. `blockedCount()` returns the number of queries answered by the policy.

## Example

The [`examples/AdBlocker`](https://github.com/pschatzmann/TinyDNS/tree/main/examples/AdBlocker) sketch is a complete ad blocker for an ESP32. It uses the flash store and needs no SD card.

- On ESP32, select **Tools > Partition Scheme > Huge APP (3MB)** (`PartitionScheme=huge_app`). The image is about 2.7 MB and does not fit the default partition.
- Point the devices on your network at the board's IP address as their DNS server.

## Limits

- **TCP only.** The server handles DNS over TCP. Devices that send UDP queries on port 53 will not reach it. Use a client that supports TCP, or add a UDP listener in your sketch.
- **No CNAME inspection.** The upstream client returns only the final address, so a CNAME that points to a blocked name is not detected (CNAME cloaking). Only the names the client asks for are checked.
- **The flash store is read-only.** Regenerate and rebuild to change it. Use RAM rules for changes at runtime.
