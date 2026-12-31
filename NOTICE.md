# NOTICE

`eui48_mac` (`Blood-Libs/eui48-mac`) is an independent, clean-room pure Blood
implementation of IEEE EUI-48 / MAC-48 and EUI-64 hardware address parsing,
validation, formatting, predicates, and RFC 4291 IPv6 SLAAC Modified EUI-64
derivation.

## Upstream Reference Studied

- **Project:** `abaumhauer/eui48` (crate `eui48` `1.1.0`, 1.79M+ downloads on crates.io)
  - **Repository:** <https://github.com/abaumhauer/eui48>
  - **Crates.io Tarball SHA-256 (`eui48-1.1.0.crate`):** `887418ac5e8d57c2e66e04bdc2fe15f9a5407be20b54a82c86bd0e368b709701`
  - **Crates.io VCS SHA-1 (`.cargo_vcs_info.json`):** `7a72ad41e34470dae157bbb5418a5e343f23cda4`
  - **Original Authors / Copyright:** Andrew Baumhauer (`<andy@baumhauer.us>`),
    `<rlcomstock3@github.com>`, Michal 'vorner' Vaner (`<vorner+github@vorner.cz>`),
    Stan Drozd (`<drozdziak1@gmail.com>`), and `eui48` contributors
  - **Original License:** Dual-licensed under MIT or Apache License, Version 2.0 (`MIT/Apache-2.0`)

## Semantics Implemented

- **IEEE EUI-48 / MAC-48 (`types.blood`):** `MacAddress` (`[u8; 6]`),
  constructors (`new`, `from_bytes`, `nil`, `default`, `broadcast`, `from_u64`,
  `from_u64_checked`, `from_oui_nic`), accessors (`as_bytes`, `to_array`,
  `to_u64`, `oui`, `nic`), O(1) predicates (`is_nil`, `is_broadcast`,
  `is_unicast`, `is_multicast`, `is_universal`, `is_local`, `is_interface`,
  `is_ipv4_multicast`, `is_ipv6_multicast`), U/L bit helpers (`with_local`,
  `with_universal`), EUI-64 encapsulation (`to_eui64`), RFC 4291 Modified EUI-64
  (`to_modified_eui64`), and 16-byte IPv6 link-local derivation
  (`to_ipv6_link_local`).
- **IEEE EUI-64 (`types.blood`):** first-class `Eui64` (`[u8; 8]`) with
  constructors, predicates, `oui`, `is_eui48_mapped`, reverse extraction
  (`to_mac`, `from_modified_to_mac`), and `to_ipv6_link_local`.
- **Zero-Allocation Parsers (`parse.blood`):**
  - Strict SWAR + 256-byte LUT parsers (`parse_bytes`, `parse_bytes_range`,
    `parse_str`) for EUI-48 (`12`/`14`/`17` bytes) and EUI-64 (`16`/`18`/`19`/`23`
    bytes) rejecting mixed separators, malformed prefixes, and non-hex characters.
  - Exact `eui48 1.1.0` legacy regex-equivalent zero-alloc scanner
    (`parse_bytes_compat`, `parse_str_compat`) matching `11..=17` length check
    and `(0x)?([0-9a-fA-F]{1,2})[:.-]?` capture semantics with
    `InvalidLength` / `InvalidByteCount`.
- **Zero-Allocation Formatters (`format.blood`):** 512-byte packed hex-pair LUTs
  with `u64`/`u32`/`u16` unaligned slice stores across all 7 `MacAddressFormat`
  variants (`Canonical`, `HexString`, `UpperCanonical`, `UpperColon`,
  `DotNotation`, `BareHex`, `Hexadecimal`), all 8 `Eui64Format` variants,
  RFC 4291 interface ID (`to_interface_id`/`to_interfaceid`), and IPv6
  link-local (`to_link_local`).

This repository contains no code copied verbatim from any upstream Rust crate;
all Blood source files are original implementations written in Blood `v0.0.26`
and licensed under the MIT License (see `LICENSE`).
