# Changelog

All notable changes to `eui48_mac` (`Blood-Libs/eui48-mac`) are documented here.

## [0.1.0] - 2026-12-31

### Added
- **Core EUI-48 & EUI-64 Types (`types.blood`):** `MacAddress` (`[u8; 6]`) and
  `Eui64` (`[u8; 8]`) with `@derive(Copy, Eq, Ord, Hash, Show)`, `EUI48_LEN`,
  `EUI64_LEN`, `IPV6_LEN`, `MAX_EUI48_U64`, `MacAddressFormat` (7 variants),
  `Eui64Format` (8 variants), zero-alloc `ParseError` and `FormatError`,
  O(1) IEEE 802 / RFC 1112 / RFC 2464 predicates (`is_nil`, `is_broadcast`,
  `is_unicast`, `is_multicast`, `is_universal`, `is_local`, `is_interface`,
  `is_ipv4_multicast`, `is_ipv6_multicast`, `is_eui48_mapped`), `oui`/`nic`/
  `to_u64`/`from_u64`, EUI-64 encapsulation (`to_eui64`), RFC 4291 SLAAC
  Modified EUI-64 (`to_modified_eui64`), and 16-byte IPv6 link-local derivation
  (`to_ipv6_link_local`).
- **SWAR & LUT Zero-Alloc Parsers (`parse.blood`):** branchless 8-byte and
  4-byte SWAR ASCII hex validation/decoding + 256-byte `HEX_LUT` for strict
  EUI-48 (`12`/`14`/`17` bytes) and EUI-64 (`16`/`18`/`19`/`23` bytes) parsing
  (`parse_bytes`, `parse_bytes_range`, `parse_str`, `Eui64.parse_bytes`,
  `Eui64.parse_bytes_range`, `Eui64.parse_str`), plus zero-allocation legacy
  `eui48 1.1.0` compatibility parser (`parse_bytes_compat`, `parse_str_compat`).
- **Packed LUT Zero-Alloc Formatters (`format.blood`):** `format_into`,
  `format_interface_id_into`, `format_link_local_into`, and `Eui64.format_into`
  using 512-byte packed hex-pair LUTs and `u64`/`u32`/`u16` unaligned slice
  stores, plus ergonomic string helpers (`to_canonical`, `to_hex_string`,
  `to_colon`, `to_upper_canonical`, `to_upper_colon`, `to_dot_string`,
  `to_bare_hex`, `to_hexadecimal`, `to_interface_id`, `to_interfaceid`,
  `to_link_local`, `to_string`, `to_str`).
- **Verification Suite:** 60 tests across `eui48_tests.blood` and
  `budget_property_tests.blood` porting 100% of upstream `eui48 1.1.0` tests,
  exhaustive 256-byte × every-lane SWAR proofs, 5 `@budget(max_heap_allocs: 0)`
  proofs, 6 `std.Tape` property tests, and 4 zero-trap fuzz suites.
