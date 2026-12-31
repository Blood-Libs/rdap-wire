# `rdap_wire` (`Blood-Libs/rdap-wire`)

<!-- blood-libs:install:start -->
> **Install (Blood `v0.0.26`):** `blood pkg add github:Blood-Libs/rdap-wire@v0.1.0 --name rdap_wire` · Pure Blood (`caps: []`, `0 unsafe`, native + freestanding `wasm32-unknown-unknown`).
<!-- blood-libs:install:end -->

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

## License

Apache-2.0 — see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
