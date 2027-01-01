# `rdap_wire` (`Blood-Libs/rdap-wire`)

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/rdap-wire/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/rdap-wire/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/rdap-wire@v0.1.0 --name rdap_wire`
> **Docs & Benchmarks:** [blood-libs.github.io/rdap-wire/](https://blood-libs.github.io/rdap-wire/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Web, HTTP & Wire Protocols

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.329 ms | 1.511 ms | **Blood 4.60× faster** |
| WASM32 `Oz` gz | 41.4 KiB | 147.3 KiB | -72% |
| Native ELF / RSS | 373.0 KiB / 2164 KiB | 939.1 KiB / 2764 KiB | -60% ELF |
| LLVM Tests | 33/33 passed (0.99s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure Blood (`v0.0.26`) **RFC 9083 / RFC 9082 / RFC 7480–7484 ICANN RDAP** (Registration Data Access
Protocol — the modern JSON successor to WHOIS for domains, IPv4/IPv6 networks, ASNs, nameservers,
and entities) wire codec over raw UTF-8 `[u8]` slices and `view str` — **zero capabilities (`caps: []`),
`0 unsafe`, zero external services, zero external dependencies**, compatible with **Native LLVM**,
**BIR VM**, and freestanding **`wasm32-unknown-unknown`** (`0` host imports).

## Features

- **Direct Single-Pass Typed SIMD JSON Parser (`scanner.blood`, `parser.blood`):**
  - Zero external JSON dependencies; scans `[u8]` directly using `std.simd.u8x32` / `std.simd.u8x16` and `std.bytes.find_byte*` straight into typed `RdapResponse` structures without allocating an intermediate `JsonValue` DOM.
  - Handles arbitrary top-level key ordering (including trailing `"objectClassName"` as emitted by ARIN RDAP servers) in a single pass, full RFC 8259 UTF-8 & `\uXXXX` surrogate-pair validation, lenient real-world server quirks (`Stringish`, `VectorStringish`, `Numberish`, `Boolish`), and strict container nesting limits (`MAX_DEPTH = 32`).
- **Complete RFC 9083 Data Model (`types.blood`):**
  - Unified `RdapResponse` covering all 10 response classes: `Domain`, `Entity`, `Nameserver`, `Autnum`, `IpNetwork` (+ `cidr0_cidrs` IPv4/IPv6), `DomainSearchResults`, `EntitySearchResults`, `NameserverSearchResults`, `ErrorResponse`, and `Help`.
  - Complete §4 Common Data Structures (`rdapConformance`, `NoticeOrRemark`, `Link`, `Event`, `status`, `PublicId`, `port43`, `lang`) plus DNSSEC (`SecureDns`, `DsData`, `KeyData`), `IpAddresses` (`v4`/`v6`), and IDN `Variant`/`VariantName`.
- **Complete RFC 7095 jCard (`jcard.blood`):**
  - Direct streaming parser & serializer for `["vcard", [[name, params, value_type, value], ...]]` with fast accessors (`version`, `fn_name`, `kind`, `org`/`orgs`, `email`/`emails`, `tel`/`tels`, `adr`/`adrs` structured 7-tuple + `label`/`cc`, `contact_uri`/`contact_uris`, `title`, `role`, `lang`, `url`).
- **Zero-Allocation Streaming Summary Scanner (`view.blood`):**
  - `RdapSummaryScanner` / `scan_rdap_summary` validates JSON structure and extracts zero-copy `ByteSpan`s and counts (`objectClassName`, `handle`, `ldhName`, `startAddress`, `endAddress`, `startAutnum`, `endAutnum`, `errorCode`, `status`, `events`, `roles`, `nameservers`, `dsData`, `keyData`, `cidr0_cidrs`, `vcardArray`) with **0 heap allocations** (proven via `@budget(max_heap_allocs: 0)`).
- **RFC 9082 Query Path Parser & Builder (`query.blood`):**
  - `parse_query_path`, `format_query_path`, `build_query_url`, `percent_encode`, and `percent_decode` supporting `/domain/{name}`, `/ip/{addr}[/{prefix}]`, `/autnum/{num}`, `/entity/{handle}`, `/nameserver/{name}`, `/domains?...`, `/nameservers?...`, `/entities?...`, and `/help`.
- **RFC 9083 Conformance Validator (`validate.blood`):**
  - `validate_response` returning structured `Vec<CheckItem>` diagnostics (`rdap_level_0`, `cidr0`, handles, IANA §10.2.3 event actions, zero-alloc Gregorian leap-year `is_valid_rfc3339`, IP versions, CIDR0 bounds, `startAutnum <= endAutnum`, links, notices, jCard, DNSSEC, HTTP error codes).
- **Canonical RFC 9083 JSON Writer (`writer.blood`):**
  - `RdapWriter`, `write_response`, and `write_response_str` emitting strict RFC 9083 UTF-8 JSON with SIMD-accelerated escaping — 100% deserializable by both `rdap_wire.parse_response` and upstream Rust `icann-rdap-common`.

## Quickstart

```blood
namespace example

fn inspect_rdap(payload: [u8]) -> u64 fails { rdap_wire.RdapError } {
    // 1. Zero-allocation streaming summary (0 heap allocs)
    let summary: rdap_wire.RdapSummary = rdap_wire.scan_rdap_summary(payload)?

    // 2. Full single-pass typed RFC 9083 parse
    let resp: rdap_wire.RdapResponse = rdap_wire.parse_response(payload)?

    // 3. RFC 9083 conformance validation
    let checks: Vec<rdap_wire.CheckItem> = rdap_wire.validate_response(resp)

    // 4. Build an RFC 9082 query URL
    let url: str = rdap_wire.build_query_url(
        "https://rdap.verisign.com/com/v1",
        .Domain { name: "example.com" },
    )

    // 5. Canonical RFC 9083 JSON round-trip
    let encoded: Vec<u8> = rdap_wire.write_response(resp)?
    summary.entity_count + checks.len() + url.len() + encoded.len()
}
```

## Module Layout

| File | Responsibility |
| --- | --- |
| `error.blood` | `RdapError` (`@derive(Copy, Eq, Show)`), `ByteSpan`, protocol constants, slice & ASCII helpers |
| `scanner.blood` | Purpose-built SIMD RFC 8259 streaming JSON scanner, escape/surrogate decoder, fixed-depth skipper |
| `jcard.blood` | Complete RFC 7095 `vcardArray` data model, direct streaming parser, structured contact accessors |
| `types.blood` | Complete RFC 9083 data model across all 10 response classes, DNSSEC, IDN variants, and CIDR0 |
| `parser.blood` | Single-pass direct typed `parse_response` and class-specific typed helpers |
| `view.blood` | Zero-allocation `@budget(max_heap_allocs: 0)` `RdapSummaryScanner` & `scan_rdap_summary` |
| `query.blood` | RFC 9082 `RdapQuery` parser, builder, URL joiner, and RFC 3986 percent-encoding |
| `validate.blood` | RFC 9083 conformance validator (`validate_response`) and zero-alloc RFC 3339 date validator |
| `writer.blood` | Canonical `RdapWriter`, `write_response`, `write_response_str`, and `write_jcard` |
| `rdap_tests.blood` | 25 unit & integration tests across all RFC 9083 classes, jCard, queries, validation, errors |
| `property_tests.blood` | `@budget(max_heap_allocs: 0)` proofs, `std.Tape` round-trip property suites, and zero-trap fuzzing |

## Coverage Parity vs Upstream (`icann-rdap-common 1.0.1`)

| Capability | `rdap_wire` `v0.1.0` | `icann-rdap-common` `1.0.1` |
| --- | --- | --- |
| RFC 9083 Core Object Classes (`Domain`, `Entity`, `Nameserver`, `Autnum`, `IpNetwork`) | Full | Full |
| RFC 9083 Search (`domainSearchResults`, `entitySearchResults`, `nameserverSearchResults`) | Full | Full |
| RFC 9083 `ErrorResponse` & `Help` | Full | Full |
| CIDR0 (`cidr0_cidrs` `v4prefix` / `v6prefix` + `length`) | Full | Full |
| DNSSEC (`secureDNS`, `dsData`, `keyData`) & IDN `variants` | Full | Full |
| RFC 7095 jCard (`vcardArray`) parser, accessors & writer | Full | Full (`Contact::from_vcard`) |
| Lenient server quirks (`Stringish`/`VectorStringish`/`Numberish`/`Boolish`) | Full | Full |
| Zero-allocation streaming summary scanner (`@budget(max_heap_allocs: 0)`) | Full (`scan_rdap_summary`) | N/A |
| RFC 9082 query path parser/builder & percent-encoding | Full | Partial (`has_rdap_path` / client crate) |
| RFC 9083 conformance validator & RFC 3339 checker | Core STD 95 / CIDR0 / jCard | Extended (incl. IANA/gTLD/RPKI checks) |
| RPKI (`rpki1_*`), JSContact (`jscontact_card`), RFC 9537 Redacted, TTL0 extensions | Phase 2 (skipped cleanly on wire) | Supported |
| Purity & Freestanding WASM32 | `caps: []`, `0 unsafe`, `0` deps, `0` host imports | 11 crate deps (`serde`, `chrono`, `cidr`, `idna`, …) |

## Verification & Quality Gates

```bash
blood check
blood lint
blood test --engine vm
```

- `blood check`: `ok: check`
- `blood lint`: `ok: 0 lint findings`
- `blood test --engine vm`: `33/33` tests passing (`failed=0, refused=0`), including `@budget(max_heap_allocs: 0)` zero-alloc proofs and `std.Tape` property/fuzz suites.
- Purity: `caps: []`, `0 unsafe`, zero external services, zero external dependencies.

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `icann-rdap-common` 1.0.1 using identical fixtures, identical FNV-1a 64-bit output checksums (`16928613535788100246`), ABBA interleaving, and `5×` liveness gates. Full harness and all 196 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 195-rdap-wire Benchmark Workload (RFC 9083 / RFC 9082 ICANN RDAP Wire Codec)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.329 ms/call | 1.511 ms/call | **Blood 4.60× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 2164 KiB | 2764 KiB | -22% |
| **Native ELF binary** (stripped release) | 373.0 KiB | 939.1 KiB | -60% |
| **Release build time** (cold) | 3.7s | 29.6s | 8.0× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.613 ms/call | 1.661 ms/call | **Blood 2.71× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 275.1 KiB / **62.2 KiB** | 620.1 KiB / 204.3 KiB | -70% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 143.9 KiB / **41.4 KiB** | 420.8 KiB / 147.3 KiB | -72% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=33 executed=33 passed=33 failed=0 skipped=0 refused=0` (0.99s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 4.60× faster natively** (`0.329 ms` vs `1.511 ms`) and **Blood is 2.71× faster in WASM32** (-72% `Oz` gz), with `0 unsafe`, `caps: []`, -60% native ELF, and -22% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License

Apache-2.0 — see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
