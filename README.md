# `eui48_mac` — Pure Blood Zero-Alloc IEEE EUI-48 / MAC-48 & EUI-64 Library

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/eui48-mac/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/eui48-mac/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/eui48-mac@v0.1.0 --name eui48_mac`
> **Docs & Benchmarks:** [blood-libs.github.io/eui48-mac/](https://blood-libs.github.io/eui48-mac/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Web, HTTP & Wire Protocols

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.024 ms | 8.976 ms | **Blood 369.28× faster** |
| WASM32 `Oz` gz | 3.7 KiB | 286.4 KiB | -99% |
| Native ELF / RSS | 147.1 KiB / 1608 KiB | 1657.2 KiB / 3212 KiB | -91% ELF |
| LLVM Tests | 60/60 passed (2.56s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, zero-allocation **IEEE EUI-48 (MAC-48) & EUI-64 address library** in
pure **Blood `v0.0.26`** with full semantic parity against
[`abaumhauer/eui48`](https://github.com/abaumhauer/eui48) (`1.1.0`, 1.79M+
downloads, `MIT/Apache-2.0`), extended with first-class `Eui64` parsing and
formatting, RFC 4291 IPv6 SLAAC Modified EUI-64, RFC 1112 / RFC 2464 multicast
predicates, and SWAR + LUT zero-allocation hot paths.

## Capabilities & Scope

- **Core Value Types (`types.blood`):**
  - `MacAddress` (`@derive(Copy, Eq, Ord, Hash, Show)` over `[u8; 6]`) and
    `Eui64` (`@derive(Copy, Eq, Ord, Hash, Show)` over `[u8; 8]`).
  - Constructors (`new`, `from_bytes`, `nil`, `default`, `broadcast`,
    `from_u64`, `from_u64_checked`, `from_oui_nic`) and accessors (`as_bytes`,
    `to_array`, `to_u64`, `oui`, `nic`).
  - O(1) predicates: `is_nil`, `is_broadcast`, `is_unicast`, `is_multicast`,
    `is_universal`, `is_local`, `is_interface`, `is_ipv4_multicast`
    (`01:00:5e:00:00:00/25`), `is_ipv6_multicast` (`33:33::/16`),
    `is_eui48_mapped`, plus `with_local` / `with_universal`.
  - IEEE EUI-64 & RFC 4291 IPv6 SLAAC conversions: `to_eui64()` (inserts
    `0xFF, 0xFE`), `to_modified_eui64()` (flips U/L bit `0x02` + `0xFF, 0xFE`),
    `to_ipv6_link_local()` (`[u8; 16]` `fe80::/64`), and reverse `Eui64.to_mac`
    / `Eui64.from_modified_to_mac`.
- **SWAR & 256-Byte LUT Zero-Alloc Parsers (`parse.blood`):**
  - Strict zero-allocation parsers (`parse_bytes`, `parse_bytes_range`,
    `parse_str`) accepting all 5 standard EUI-48 formats (`xx-xx-xx-xx-xx-xx`,
    `xx:xx:xx:xx:xx:xx`, `xxxx.xxxx.xxxx`, `xxxxxxxxxxxx`, `0xxxxxxxxxxxxx`,
    case-insensitive hex) and all 4 EUI-64 widths (`23`, `19`, `18`, `16` bytes)
    while strictly rejecting mixed separators, non-hex characters, malformed
    prefixes (`0X`), and invalid lengths.
  - Exact `eui48 1.1.0` legacy compatibility parser (`parse_bytes_compat`,
    `parse_str_compat`) reproducing the exact `11..=17` length check and
    `(0x)?([0-9a-fA-F]{1,2})[:.-]?` scan semantics with zero regex overhead and
    zero heap allocations.
- **Packed-LUT Zero-Alloc Formatters (`format.blood`):**
  - `MacAddress.format_into` across all 7 `MacAddressFormat` variants
    (`Canonical`, `HexString`, `UpperCanonical`, `UpperColon`, `DotNotation`,
    `BareHex`, `Hexadecimal`), plus `format_interface_id_into` and
    `format_link_local_into`.
  - `Eui64.format_into` across all 8 `Eui64Format` variants (`Canonical`,
    `HexString`, `UpperCanonical`, `UpperColon`, `InterfaceId`, `DotNotation`,
    `BareHex`, `Hexadecimal`) plus `format_link_local_into`.
  - Ergonomic string helpers: `to_canonical`, `to_hex_string`, `to_colon`,
    `to_upper_canonical`, `to_upper_colon`, `to_dot_string`, `to_bare_hex`,
    `to_hexadecimal`, `to_interface_id` / `to_interfaceid`, `to_link_local`,
    `to_string`, `to_str`.

## Design Highlights

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, **0
  external dependencies** (`std` only) — compiles identically on native LLVM,
  BIR VM, and freestanding `wasm32-unknown-unknown` (`0` host imports).
- **Proven zero-allocation hot paths (`@budget(max_heap_allocs: 0)`):**
  `parse_bytes`, `parse_bytes_range`, `parse_bytes_compat`, `Eui64.parse_bytes`,
  `format_into`, `Eui64.format_into`, `format_interface_id_into`, and
  `format_link_local_into` all pass `@budget(max_heap_allocs: 0)` verification.
- **Verified & fuzz-hardened:** 60 tests across `eui48_tests.blood` and
  `budget_property_tests.blood` porting 100% of upstream `eui48 1.1.0` tests,
  exhaustive 256-byte × every-lane SWAR validation, 5 `@budget(max_heap_allocs: 0)`
  proofs, 6 `std.Tape` property tests, and 4 zero-trap fuzz suites.

## Installation

Add `eui48_mac` to your `package.blood`:

```blood
Package {
    name: "my_app"
    src: "."
    deps: [
        Dep { name: "eui48_mac", git: "https://github.com/Blood-Libs/eui48-mac", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Parse, Inspect Predicates & Format (Zero-Alloc)

```blood
let mac: eui48_mac.MacAddress = eui48_mac.MacAddress.parse_str("00:0c:29:68:22:3c")?
assert mac.is_unicast() && mac.is_universal() && mac.is_interface()
assert mac.oui() == [0x00u8, 0x0Cu8, 0x29u8]
assert mac.nic() == [0x68u8, 0x22u8, 0x3Cu8]

let buf: [u8; 32] = [0u8; 32]
let n1: u64 = mac.format_into(.Canonical, mut buf)?
assert std.bytes.eq(buf[0u64..n1], "00-0c-29-68-22-3c")

let n2: u64 = mac.format_into(.DotNotation, mut buf)?
assert std.bytes.eq(buf[0u64..n2], "000c.2968.223c")
```

### EUI-64 & IPv6 SLAAC Link-Local (RFC 4291)

```blood
let mac: eui48_mac.MacAddress = eui48_mac.MacAddress.parse_str("12:34:56:AB:CD:EF")?
let mod64: eui48_mac.Eui64 = mac.to_modified_eui64()
assert mod64.to_interface_id() == "1034:56ff:feab:cdef"
assert mac.to_link_local() == "fe80::1034:56ff:feab:cdef"
assert mod64.from_modified_to_mac() == .Some(mac)

let ipv6_bytes: [u8; 16] = mac.to_ipv6_link_local()
assert ipv6_bytes[0u64] == 0xFEu8 && ipv6_bytes[1u64] == 0x80u8
```

## Parity & Coverage vs Upstream `eui48 1.1.0`

| Capability | Upstream `eui48 1.1.0` | `eui48_mac` `v0.1.0` |
|---|---|---|
| `MacAddress` (`[u8; 6]`, `Copy`, `Eq`, `Ord`, `Hash`, `Default`) | Yes | Yes (`+ Show`, `to_u64`/`from_u64`) |
| `new`, `from_bytes`, `nil`, `broadcast`, `as_bytes`, `to_array` | Yes | Yes (`+ oui`, `nic`, `from_oui_nic`) |
| Predicates (`is_nil`, `is_broadcast`, `is_unicast`, `is_multicast`, `is_universal`, `is_local`) | Yes | Yes (`+ is_interface`, `is_ipv4_multicast`, `is_ipv6_multicast`) |
| `MacAddressFormat` (`Canonical`, `HexString`, `DotNotation`, `Hexadecimal`) | Yes | Yes (`+ UpperCanonical`, `UpperColon`, `BareHex`) |
| `to_canonical`, `to_hex_string`, `to_dot_string`, `to_hexadecimal`, `to_interfaceid`, `to_link_local` | Yes (allocating `format!`) | Yes (`+ zero-alloc format_into`) |
| `parse_str` / `parse_bytes` (strict IEEE / Cisco / bare / `0x`) | Regex `(0x)?([0-9a-fA-F]{1,2})[:.-]?` (accepts mixed seps & garbage) | Strict SWAR/LUT zero-alloc `parse_bytes`/`parse_str` + exact legacy `parse_bytes_compat`/`parse_str_compat` |
| First-class `Eui64` parser, formatter & RFC 4291 SLAAC `[u8; 16]` | Type alias `[u8; 8]` only | Full `Eui64` struct, 4 input widths, 8 formats, `to_eui64`, `to_modified_eui64`, `to_ipv6_link_local` |
| `serde` / `rustc-serialize` / `disp_hexstring` feature flags | Optional Cargo features | Out of scope (pure core, zero external deps) |

## Known Limitations

- Optional third-party Rust ecosystem integrations (`serde`, `serde_bytes`,
  `rustc-serialize`) and compile-time feature toggles (`disp_hexstring`) are
  intentionally omitted to keep `eui48_mac` dependency-free (`std` only);
  callers choose any output representation explicitly via `MacAddressFormat`.
- By default, `parse_str` / `parse_bytes` enforces strict IEEE/Cisco/bare/`0x`
  syntax (rejecting mixed separators, single-digit octets, and surrounding
  garbage such as `"!0x00000000000"`). Callers requiring exact legacy
  `eui48 1.1.0` regex leniency can use `parse_str_compat` / `parse_bytes_compat`.

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `eui48` 1.1.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`13650687546670510177`), ABBA interleaving, and `5×` liveness gates. Full harness and all 290 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 283-eui48-mac Benchmark Workload (IEEE EUI-48 / MAC-48 Parsing, Predicates & 3-Mode Formatting)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.024 ms/call | 8.976 ms/call | **Blood 369.28× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1608 KiB | 3212 KiB | -50% |
| **Native ELF binary** (stripped release) | 147.1 KiB | 1657.2 KiB | -91% |
| **Release build time** (cold) | 2.8s | 10.6s | 3.8× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.024 ms/call | 12.651 ms/call | **Blood 517.08× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 7.6 KiB / **3.4 KiB** | 1008.1 KiB / 326.4 KiB | -99% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 6.3 KiB / **3.7 KiB** | 800.6 KiB / 286.4 KiB | -99% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=60 executed=60 passed=60 failed=0 skipped=0 refused=0` (2.56s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 369.28× faster natively** (`0.024 ms` vs `8.976 ms`) and **Blood is 517.08× faster in WASM32** (-99% `Oz` gz), with `0 unsafe`, `caps: []`, -91% native ELF, and -50% Peak RSS.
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

## Credits & License

- Licensed under the **MIT License** (see [`LICENSE`](LICENSE)).
- Upstream attribution and specification notes are documented in [`NOTICE.md`](NOTICE.md).
