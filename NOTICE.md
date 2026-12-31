# NOTICE

`rdap_wire` (`Blood-Libs/rdap-wire`) is an independent, clean-room pure Blood implementation of
ICANN Registration Data Access Protocol (RDAP) wire parsing, zero-allocation summary scanning,
RFC 7095 jCard extraction, RFC 9082 query path parsing/building, RFC 9083 conformance validation,
and canonical JSON serialization.

## Upstream Reference Studied

- **Project:** `icann/icann-rdap` (crate `icann-rdap-common` `1.0.1`, `43K+` downloads)
  - **Repository:** <https://github.com/icann/icann-rdap>
  - **Commit SHA studied:** `42fb8255ee2b0b881f379546412ec3b5a875bebd` (crates.io `icann-rdap-common` `1.0.1` tarball SHA-256 `4accbe359f8f61c407f61893a48ac07220f746ebfc166253d9814d7f2a30f865`)
  - **Original Authors:** Internet Corporation for Assigned Names and Numbers (ICANN) and contributors
  - **Original License:** `MIT OR Apache-2.0`

## Specifications Implemented

- **RFC 9083 (JSON Responses for the Registration Data Access Protocol — STD 95):**
  - Common Data Structures (§4): `rdapConformance`, `notices`, `remarks`, `links` (`value`, `rel`, `href`, `hreflang`, `title`, `media`, `type`), `events` (`eventAction`, `eventActor`, `eventDate`, `links`), `status`, `publicIds`, `port43`, `lang`.
  - All 5 Object Classes (§5): `Domain` (`ldhName`, `unicodeName`, `variants`, `nameservers`, `secureDNS` with `dsData`/`keyData`, `entities`, `network`), `Entity` (`vcardArray`, `roles`, `publicIds`, `asEventActor`, `networks`, `autnums`), `Nameserver` (`ldhName`, `unicodeName`, `ipAddresses` `v4`/`v6`), `Autnum` (`startAutnum`, `endAutnum`, `name`, `type`, `country`), `IpNetwork` (`startAddress`, `endAddress`, `ipVersion`, `name`, `type`, `country`, `parentHandle`, `cidr0_cidrs`).
  - Search Results (§8): `domainSearchResults`, `entitySearchResults`, `nameserverSearchResults`.
  - Error Response (§6) and Help Response (§7).
- **RFC 9082 (Registration Data Access Protocol Query Format — STD 95):**
  - Lookup paths (`/domain/{name}`, `/ip/{addr}[/{prefix}]`, `/autnum/{num}`, `/entity/{handle}`, `/nameserver/{name}`), search paths (`/domains?...`, `/nameservers?...`, `/entities?...`), `/help`, and RFC 3986 percent-encoding.
- **RFC 7095 (jCard — JSON Format for vCard):**
  - Complete `["vcard", [[name, params, type, value], ...]]` model and direct accessors (`version`, `fn`, `kind`, `org`, `email`, `tel`, `adr` structured + `label`/`cc`, `contact-uri`, `title`, `role`, `lang`, `url`).
- **RFC 7480–7484 & CIDR0 Extension (`cidr0_cidrs`):**
  - IPv4 (`v4prefix`) and IPv6 (`v6prefix`) CIDR0 blocks used by ARIN, RIPE NCC, APNIC, LACNIC, and AFRINIC, plus RFC 3339 date-time validation.

This repository contains no code copied verbatim from any upstream crate; all Blood source files
are original implementations written in Blood `v0.0.26` and licensed under the Apache License,
Version 2.0 (see `LICENSE`).
