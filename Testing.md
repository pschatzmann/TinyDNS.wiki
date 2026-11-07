# Testing

The unit tests run on the development machine with CMake. They do not need
an Arduino toolchain.

The tests compile the headers in `src/` against stub versions of
`Arduino.h`, `IPAddress.h`, and `Client.h` in `tests/stubs/`. An in-memory
client stands in for the network. `millis()` is a mock clock, so expiry
tests are deterministic.

## Running the tests

```bash
cmake -S . -B build
cmake --build build
ctest --test-dir build --output-on-failure
```

Use `-DBUILD_TESTING=OFF` to skip the tests during configuration.

## What is covered

- **LRU cache:** capacity validation, case-insensitive lookup, qtype keys,
  eviction order, expiry, invalid `put()` arguments, and `resize()`.
- **Client:** A and AAAA answers, NXDOMAIN, SERVFAIL, connection failure,
  and URL rewriting.
- **Server:** host-table answers without an upstream query, caching of
  upstream answers, and NXDOMAIN replies.

The stubs do not test the Arduino core or real hardware. Build the examples
for ESP32 or RP2350 to check the PSRAM code paths.

## Continuous integration

The Doxygen workflow runs on every push to `main`. It generates the API
reference and publishes it to GitHub Pages. The unit tests run locally with
the commands above.
