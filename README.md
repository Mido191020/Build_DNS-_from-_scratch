# DNS Wire Client and UDP Proxy

Small C programs for learning DNS message encoding, response parsing, and UDP forwarding. This repository currently contains a standalone DNS client and a basic forwarding proxy; it is not a DNS cache or a production resolver.

## Components

- `dns_wire.c` / `dns_wire.h` build a DNS A-record query and parse an IPv4 answer.
- `main.c` sends a query for `example.com` to `8.8.8.8:53` and waits up to three seconds for a response.
- `proxy.c` listens on `127.0.0.1:5353`, forwards one request at a time to `8.8.8.8:53`, and waits up to three seconds for the upstream response.

The proxy is synchronous: it handles one request and its response before reading another client request. It does not implement caching, TCP fallback, configurable upstream servers, or production DNS features.

## Build

Requires a C compiler and POSIX sockets for the proxy.

```sh
gcc -std=c11 -Wall -Wextra -Wpedantic dns_wire.c main.c -o dns-client
gcc -std=c11 -Wall -Wextra -Wpedantic proxy.c -o dns-proxy
```

Run the standalone client:

```sh
./dns-client
```

Run the proxy in a separate terminal:

```sh
./dns-proxy
```

Configure a DNS client to use `127.0.0.1` on port `5353` to send test queries to the proxy. The proxy uses the hard-coded upstream resolver `8.8.8.8`.

## Scope and limitations

- The client uses a fixed hostname, resolver, and UDP request.
- The wire parser supports the response shape implemented in `dns_wire.c`; it is not a general-purpose DNS parser.
- The proxy is a learning example and should not be exposed as a public or production DNS service.

There is no automated test suite or repository-level build system yet.
