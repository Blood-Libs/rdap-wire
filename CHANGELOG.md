# Changelog

All notable changes to `rdap_wire` (`Blood-Libs/rdap-wire`) will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Error Taxonomy & Zero-Copy Spans (`error.blood`):**
  - `@derive(Copy, Eq, Show)` `RdapError` covering UTF-8 validation, RFC 8259 JSON syntax, escapes/surrogates, integer overflow, depth limit (`MAX_DEPTH = 32`), wrong JSON types, unknown object/response classes, invalid jCard, RFC 9082 query syntax, percent-encoding, and writer errors.
  - Zero-copy `ByteSpan` and ASCII case-insensitive comparison helpers.
- **SIMD Streaming JSON Scanner (`scanner.blood`):**
  - Purpose-built RFC 8259 streaming JSON scanner using `std.simd.u8x32` / `std.simd.u8x16` and `std.bytes.find_byte*` without allocating an intermediate `JsonValue` DOM.
  - Full escape & UTF-16 surrogate-pair decoding, unescaped control-byte rejection, lenient server field readers (`Stringish`, `VectorStringish`, `Numberish`, `Boolish`), and iterative zero-allocation `skip_value` with fixed depth bound (`MAX_DEPTH = 32`).
- **Complete RFC 7095 jCard Codec (`jcard.blood`):**
  - `JCard`, `JCardProperty`, `JCardParam`, `JCardValue`, `PostalAddress`, direct streaming parser `parse_jcard`, and fast accessors (`version`, `fn_name`, `kind`, `org`/`orgs`, `email`/`emails`, `tel`/`tels`, `adr`/`adrs` structured + `label`/`cc`, `contact_uri`/`contact_uris`, `title`, `role`, `lang`, `url`).
- **Complete RFC 9083 Data Model (`types.blood`) & Single-Pass Direct Parser (`parser.blood`):**
  - Unified `RdapResponse` enum covering all 10 RFC 9083 response types (`Domain`, `Entity`, `Nameserver`, `Autnum`, `IpNetwork` + `cidr0_cidrs`, `DomainSearchResults`, `EntitySearchResults`, `NameserverSearchResults`, `ErrorResponse`, `Help`), all §4 common structures, DNSSEC (`secureDNS`, `dsData`, `keyData`), and IDN `variants`.
  - True single-pass `parse_response` handling arbitrary key ordering (including trailing `objectClassName` as emitted by ARIN) plus typed wrappers `parse_domain`, `parse_entity`, `parse_nameserver`, `parse_autnum`, and `parse_ip_network`.
- **Zero-Allocation Streaming Summary Scanner (`view.blood`):**
  - `RdapSummaryScanner` and `scan_rdap_summary` extracting zero-copy `ByteSpan`s and object/element counts in streaming mode with **0 heap allocations** (proven via `@budget(max_heap_allocs: 0)`).
- **RFC 9082 Query Path Codec (`query.blood`):**
  - `RdapQuery`, `parse_query_path`, `format_query_path`, `build_query_url`, `percent_encode`, and `percent_decode` supporting all RFC 9082 lookup, search, and `/help` endpoints.
- **RFC 9083 Conformance Validator (`validate.blood`):**
  - `validate_response` returning structured `Vec<CheckItem>` (`Severity`, `CheckCode`, JSON path, message) plus zero-allocation Gregorian leap-year validated `is_valid_rfc3339` / `is_valid_rfc3339_bytes` and IANA §10.2.3 `is_registered_event_action`.
- **Canonical RFC 9083 JSON Writer (`writer.blood`):**
  - `RdapWriter`, `write_response`, `write_response_str`, and `write_jcard` with SIMD-accelerated UTF-8 JSON escaping, 100% interoperable with upstream `icann-rdap-common`.
- **Verification Suite (`rdap_tests.blood`, `property_tests.blood`):**
  - 33 BIR VM tests including `@budget(max_heap_allocs: 0)` proofs, `std.Tape` round-trip property tests, and zero-trap fuzzing.
