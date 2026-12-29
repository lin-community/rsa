# rsa

English | [简体中文](README.zh-CN.md)

Pure-Lin RSA-2048/3072/4096 (PKCS#1 v1.5, PSS, OAEP) and deterministic RFC 6979 ECDSA (P-256, P-384, secp256k1) library built for [Lin](https://github.com/linlang-dev/lin).

Built on `lin-community/asn1` and `std.encoding` / `std.crypto` with an internal `@NoGC` Base-2^32 / Base-2^64 (`U128`) unsigned big-integer and Fused-CIOS Montgomery modular exponentiation core (`fixed`-pinned and stack-owned raw pointers with `// SAFETY:` annotations on every `unsafe` block). Zero FFI, zero external commands, `pure: true`.

> **Security / Compliance Disclaimer**
>
> This library is an independent pure-Lin cryptographic implementation intended for ecosystem interoperability and learning. It has **not** been independently audited by a third-party cryptographer and has **not** undergone formal side-channel analysis or FIPS 140-3 certification. Do **not** deploy it in high-assurance or regulated production environments without an independent security review.

## Features

- **RSA Key Parsing (`ParsePublicPem`, `ParsePrivatePem`)**:
  - Public keys: SPKI (`PUBLIC KEY`) and PKCS#1 (`RSA PUBLIC KEY`).
  - Private keys: PKCS#8 (`PRIVATE KEY`) and PKCS#1 (`RSA PRIVATE KEY`), supporting CRT validation & acceleration with Bellcore fault verification (`s^e == c mod n`).
  - Strict validation: rejects `< 2048`-bit and `> 4096`-bit moduli, even moduli, even or `< 3` public exponents, non-canonical DER, trailing bytes, non-NULL AlgorithmIdentifier parameters, and invalid CRT parameters.
- **RSASSA-PKCS1-v1_5 (`SignPkcs1v15`, `VerifyPkcs1v15`)**:
  - Supports SHA-256, SHA-384, and SHA-512.
  - Strict fixed-length full-block constant-time `DigestInfo` comparison (Bleichenbacher defense).
- **RSASSA-PSS (`SignPss`, `VerifyPss`, `SignPssWithSalt`)**:
  - RFC 8017 §8.1 / §9.1 with MGF1 over SHA-256 / SHA-384 / SHA-512.
- **RSAES-OAEP (`EncryptOaep`, `DecryptOaep`, `EncryptOaepWithSeed`)**:
  - RFC 8017 §7.1 with MGF1, branchless padding verification, and uniform `.InvalidPadding` error responses (Manger defense).
- **ECDSA (`GenerateEcKey`, `EcdsaSign`, `EcdsaVerify`, `EcPrivateKeyFromBytes`, `EcPublicKeyFromCoords`)**:
  - NIST `P-256` (`secp256r1` / SHA-256), NIST `P-384` (`secp384r1` / SHA-384), and `secp256k1` (SHA-256).
  - **RFC 6979 deterministic nonce generation** (`EcdsaSign`) — immune to CSPRNG failure or nonce reuse attacks.
  - Strict DER signature parsing via `asn1.ParseDerWithLimits` — rejects trailing bytes, non-canonical lengths, redundant leading zeros, negative integers, and out-of-range `(r, s)`.

## Installation

```toml
[dependencies]
"lin-community/rsa" = "0.2.8"
```

Requires Lin `>=0.22.0-rc.1`.

## Quick Start

```lin
import rsa

pub fun Demo(pubPem: String, privPem: String) {
	let priv = match rsa.ParsePrivatePem(privPem) {
		.Ok(k) => k
		.Err(e) => panic(e.ToString())
	}
	let pubKey = match rsa.ParsePublicPem(pubPem) {
		.Ok(k) => k
		.Err(e) => panic(e.ToString())
	}
	let msg = "hello lin rsa".Bytes()
	let sig = match rsa.SignPkcs1v15(priv, .Sha256, msg) {
		.Ok(s) => s
		.Err(e) => panic(e.ToString())
	}
	let ok = rsa.VerifyPkcs1v15(pubKey, .Sha256, msg, sig.AsSlice())

	let ecPriv = match rsa.GenerateEcKey(.P256) {
		.Ok(k) => k
		.Err(e) => panic(e.ToString())
	}
	let ecSig = match rsa.EcdsaSign(ecPriv, msg) {
		.Ok(s) => s
		.Err(e) => panic(e.ToString())
	}
	let ecOk = rsa.EcdsaVerify(ecPriv.pubKey, msg, ecSig.AsSlice())
	_ = ok && ecOk
}
```

## Public API Summary

- Errors: `RsaErrorKind` (`InvalidKey`, `InvalidSignature`, `InvalidPadding`, `UnsupportedAlgorithm`, `LimitExceeded`, `Crypto`), `RsaError { kind, message }`
- Enums: `HashAlg` (`Sha256`, `Sha384`, `Sha512`), `EcCurve` (`P256`, `P384`, `Secp256k1`)
- Key types: `RsaPublicKey`, `RsaPrivateKey`, `EcPublicKey`, `EcPrivateKey`
- RSA: `ParsePublicPem`, `ParsePrivatePem`, `SignPkcs1v15`, `VerifyPkcs1v15`, `SignPss`, `SignPssWithSalt`, `VerifyPss`, `EncryptOaep`, `EncryptOaepWithSeed`, `DecryptOaep`
- ECDSA: `GenerateEcKey`, `EcPrivateKeyFromBytes`, `EcPublicKeyFromCoords`, `EcdsaSign`, `EcdsaVerify`

## Performance Benchmarks

Measured with `lin bench --opt speed --samples 5 --time 300ms .` on `Lin 0.22.0-rc.1` (`aarch64-macos`, Apple Silicon), comparing `0.2.7` vs `0.2.8` (Fused-CIOS Montgomery multiply + specialized `k64 = 32` RSA-2048 kernel + dedicated `MontReduceU64Ptr` + zero-alloc `@NoGC` stack RSA-2048/3072/4096 verification & stack P-256 SEC1/scalar encoding):

| Benchmark | `0.2.7` Median (`B/op`, `allocs`) | `0.2.8` Median (`B/op`, `allocs`) | Speedup |
| --- | ---: | ---: | ---: |
| `BenchRsa2048MontMulU32` | `28.8 us` (`0 B`, `0`) | **`7.3 us`** (`0 B`, `0`) | **3.95x** |
| `BenchRsa2048VerifyPss` | `74.6 us` (`4.6 KB`, `38`) | **`38.2 us`** (`0 B`, `0`) | **1.95x** |
| `BenchRsa2048VerifyPkcs1v15` | `69.1 us` (`4.1 KB`, `30`) | **`36.5 us`** (`0 B`, `0`) | **1.89x** |
| `BenchRsa2048MontMulU64U128` | `2.7 us` (`0 B`, `0`) | **`1.7 us`** (`0 B`, `0`) | **1.59x** |
| `BenchEcdsaP256Sign` | `703.8 us` (`0 B`, `0`) | **`698.6 us`** (`0 B`, `0`) | **1.01x** |
| `BenchEcdsaP256Verify` | `1.6 ms` (`2.8 KB`, `41`) | **`1.6 ms`** (`0 B`, `0`) | `41 -> 0` allocs |

All 6 benchmarks consume live outputs via `b.Keep` and run at **`0 B / 0 allocs`**.

## Known Limitations

- Pure-Lin Base-2^32 software arithmetic is not hardware-accelerated and has not been formally verified for microarchitectural constant-time execution (cache/branch side channels).
- `EcdsaSign` emits exact RFC 6979 `(r, s)` values without forced low-S normalization so signatures match RFC 6979 Appendix A vectors byte-for-byte; `EcdsaVerify` accepts canonical DER `s` across `1..n-1`.
- RSA key generation is not currently included; load RSA keys via `ParsePublicPem` / `ParsePrivatePem`.
- OS CSPRNG wrappers (`SignPss`, `EncryptOaep`, `GenerateEcKey`) are gated to Unix, Windows, and WASI targets; deterministic APIs compile without OS entropy.

## Verification

```bash
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
lin test --no-cache --race -v .
lin bench . --samples 5 --time 200ms
```

## License

[Apache-2.0](LICENSE)
