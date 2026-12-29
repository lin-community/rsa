# rsa

[English](README.md) | 简体中文

纯 Lin 实现的 RSA-2048/3072/4096（PKCS#1 v1.5、PSS、OAEP）与确定性 RFC 6979 ECDSA（P-256、P-384、secp256k1）非对称密码库，面向 [Lin](https://github.com/linlang-dev/lin) 语言生态。

基于 `lin-community/asn1` 与 `std.encoding` / `std.crypto` 构建，内置 `@NoGC` Base-2^32 / Base-2^64（`U128`）无符号大整数与融合 CIOS（Fused-CIOS）蒙哥马利模幂核（在 `fixed` 固定切片与栈数组指针热路径中使用带 `// SAFETY:` 注释的 `unsafe` 块）。零 FFI、零外部命令、`pure: true`。

> **安全与合规免责声明（Security / Compliance Disclaimer）**
>
> 本库为独立的纯 Lin 密码学实现，主要用于生态互操作与技术验证。本库**尚未**经过第三方密码学专家的独立安全审计，也**未**通过形式化侧信道分析或 FIPS 140-3 认证。在未经独立安全评估前，请**勿**直接用于高安全等级或强监管的生产环境。

## 核心特性

- **RSA 密钥解析（`ParsePublicPem`、`ParsePrivatePem`）**：
  - 公钥支持 SPKI（`PUBLIC KEY`）与 PKCS#1（`RSA PUBLIC KEY`）。
  - 私钥支持 PKCS#8（`PRIVATE KEY`）与 PKCS#1（`RSA PRIVATE KEY`），支持 CRT 参数一致性校验、CRT 加速及 Bellcore 故障注入校验（`s^e == c mod n`）。
  - 严格安全拒绝：拒收 `< 2048` 位与 `> 4096` 位模数、偶数模数、偶数或 `< 3` 的公钥指数、非规范 DER、尾随字节、非 `NULL` 算法参数及异常 CRT 参数。
- **RSASSA-PKCS1-v1_5（`SignPkcs1v15`、`VerifyPkcs1v15`）**：
  - 支持 SHA-256、SHA-384、SHA-512。
  - 验签构造完整定长规范块并做全字节恒定时间比对（防御 Bleichenbacher 伪造攻击）。
- **RSASSA-PSS（`SignPss`、`VerifyPss`、`SignPssWithSalt`）**：
  - 遵循 RFC 8017 §8.1 / §9.1，支持 MGF1（SHA-256 / SHA-384 / SHA-512）。
- **RSAES-OAEP（`EncryptOaep`、`DecryptOaep`、`EncryptOaepWithSeed`）**：
  - 遵循 RFC 8017 §7.1，解密采用无分支填充扫描与统一 `.InvalidPadding` 错误返回（防御 Manger 填充预言机攻击）。
- **ECDSA（`GenerateEcKey`、`EcdsaSign`、`EcdsaVerify`、`EcPrivateKeyFromBytes`、`EcPublicKeyFromCoords`）**：
  - 支持 NIST `P-256`（`secp256r1` / SHA-256）、NIST `P-384`（`secp384r1` / SHA-384）及 `secp256k1`（SHA-256）。
  - **`EcdsaSign` 采用 RFC 6979 确定性 nonce 生成**，从根源避免随机数故障或 nonce 复用导致的私钥泄露。
  - 严格 DER 签名解析（基于 `asn1.ParseDerWithLimits`），拒收多余尾字节、非最小长度、冗余前导 `0x00`、负整数及越界 `(r, s)`。

## 安装

```toml
[dependencies]
"lin-community/rsa" = "0.2.8"
```

要求 Lin `>=0.22.0-rc.1`。

## 快速上手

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

## 公开 API 概览

- 错误类型：`RsaErrorKind`（`InvalidKey`、`InvalidSignature`、`InvalidPadding`、`UnsupportedAlgorithm`、`LimitExceeded`、`Crypto`）、`RsaError { kind, message }`
- 枚举：`HashAlg`（`Sha256`、`Sha384`、`Sha512`）、`EcCurve`（`P256`、`P384`、`Secp256k1`）
- 密钥结构：`RsaPublicKey`、`RsaPrivateKey`、`EcPublicKey`、`EcPrivateKey`
- RSA：`ParsePublicPem`、`ParsePrivatePem`、`SignPkcs1v15`、`VerifyPkcs1v15`、`SignPss`、`SignPssWithSalt`、`VerifyPss`、`EncryptOaep`、`EncryptOaepWithSeed`、`DecryptOaep`
- ECDSA：`GenerateEcKey`、`EcPrivateKeyFromBytes`、`EcPublicKeyFromCoords`、`EcdsaSign`、`EcdsaVerify`

## 性能基准（Performance Benchmarks）

在 `Lin 0.22.0-rc.1`（`aarch64-macos`，Apple Silicon）下执行 `lin bench --opt speed --samples 5 --time 300ms .` 实测，对比 `0.2.7` 与 `0.2.8`（融合 CIOS 蒙哥马利乘法 + `k64 = 32` RSA-2048 专化微核 + 专用 `MontReduceU64Ptr` + 零分配 `@NoGC` 栈 RSA-2048/3072/4096 验签与栈 P-256 SEC1/标量编码）：

| 基准测试 | `0.2.7` 中位数（`B/op`, `allocs`） | `0.2.8` 中位数（`B/op`, `allocs`） | 提速 |
| --- | ---: | ---: | ---: |
| `BenchRsa2048MontMulU32` | `28.8 us`（`0 B`, `0`） | **`7.3 us`**（`0 B`, `0`） | **3.95x** |
| `BenchRsa2048VerifyPss` | `74.6 us`（`4.6 KB`, `38`） | **`38.2 us`**（`0 B`, `0`） | **1.95x** |
| `BenchRsa2048VerifyPkcs1v15` | `69.1 us`（`4.1 KB`, `30`） | **`36.5 us`**（`0 B`, `0`） | **1.89x** |
| `BenchRsa2048MontMulU64U128` | `2.7 us`（`0 B`, `0`） | **`1.7 us`**（`0 B`, `0`） | **1.59x** |
| `BenchEcdsaP256Sign` | `703.8 us`（`0 B`, `0`） | **`698.6 us`**（`0 B`, `0`） | **1.01x** |
| `BenchEcdsaP256Verify` | `1.6 ms`（`2.8 KB`, `41`） | **`1.6 ms`**（`0 B`, `0`） | `41 -> 0` 次分配 |

全部 6 项基准用例均通过 `b.Keep` 消费真实输出，且全部达成 **`0 B / 0 allocs`**。

## 已知限制（Known Limitations）

- 纯 Lin Base-2^32 软件大数运算暂未接入硬件指令加速，且未完成微架构级别恒定时间（缓存/分支侧信道）的形式化验证。
- `EcdsaSign` 输出严格遵循 RFC 6979 附录 A 测试向量的原始 `(r, s)`（未强制低 S 归一化）；`EcdsaVerify` 接受 `1..n-1` 范围内的规范 DER 编码。
- 当前版本暂不包含 RSA 密钥生成，需通过 `ParsePublicPem` / `ParsePrivatePem` 加载密钥。
- 依赖操作系统 CSPRNG 的包装函数（`SignPss`、`EncryptOaep`、`GenerateEcKey`）通过条件编译限定在 Unix / Windows / WASI 目标；确定性核心 API 可在无熵源目标上编译运行。

## 验证命令

```bash
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
lin test --no-cache --race -v .
lin bench . --samples 5 --time 200ms
```

## 许可证

[Apache-2.0](LICENSE)
