# Changelog

All notable changes to ALICE-Ledger will be documented in this file.

## [Unreleased]

### Security
- serde / serde_core / serde_derive を 1.0.229 から 1.0.230 へ (1.0.229 が取り下げられた、Cargo.lock、他の依存は動かしていない)

### Changed
- 版を 0.4.0 にする (破壊的変更): alice-sign を 0.3、alice-sync を 0.10 に上げる 公開の `SignedOrder` が `PublicKey` / `Signature` を持ち、その版が変わるため 利用側は alice-ledger "0.4" と alice-sign "0.3" を揃える lock の alice-identity は 5.0.0、sha2 は 0.11.3 (0.11.2 は取り下げ済み)、他の git 依存は動かさない
- `SignedOrder::verify` (と `verify_by`) は署名を strict に確かめる: 小さい位数の `R` や非正規の `S` を、緩い等式が成り立つ時も拒む 試験 `a_small_order_r_signature_is_refused` (R = 単位元、S = k·a の署名を外で計算、緩い検証は受け strict は拒む、検証を緩い方に戻すと red)

### Added
- CI: `Test (public siblings)` job `cargo test --all-features` を走らせ、cargo の失敗、失敗した試験、通った試験が 168 件未満のどれでも失敗 `ci/**` の push でも走る `scripts/preflight.sh` は生成し直して同じ step を持つ

### Changed

- 依存: alice-sync の要求を 0.9 (22f9374)、alice-sign の要求を 0.2 (bb9637e) に上げる lock は alice-identity 1c0df51 / alice-crypto 0.7.1 (0d3fc5e) に動き、curve25519-dalek は 4.1.3 から 5.1.0 になる (RUSTSEC-2026-0620 の対象の版は lock に残らない) 他の alice-* は元の commit のまま、code の変更なし 公開 API に出る alice-sign の型は 0.2 の型になる
- Cargo.lock: alice-db を main に取り直し、alice-db が前に rev で引いていた alice-serial も ALICE-Serial の main branch から (同じ commit 16b34eb) になった
- 依存: `alice-sync` (path) と `alice-sign` (rev 指定) を ALICE の各 repo の main (git、branch) から取る (`alice-sync` 0.8.0、`alice-sign` 0.1.0) `Cargo.lock` を追跡し、試験は `--locked` で走らせる CI は隣の repo の checkout をやめ、lock の alice-* がすべて git から来て `alice-det-math` が 1 つ以下であることを確かめる step を足した `scripts/preflight.sh` は生成し直した 公開 API は変わらない
- `alice-sign` の git rev を 8a1b00d に上げた (HMAC-SHA256 の追加のみ、使っている API と byte 列は同じ)
- Licence: `AGPL-3.0-only OR LicenseRef-Commercial` → `LicenseRef-Proprietary`
- Ed25519 の署名・検証と SHA-256 (`hash_data` / `Hash`) を `alice-sign` (MIT OR Apache-2.0、公開) から取るようにした 鍵・署名・hash の byte 列は同じ
- License: `AGPL-3.0-only` → `AGPL-3.0-only OR LicenseRef-Commercial` (2026-09-27)
- CI: `.github/preflight-exact` を置いた `scripts/preflight.sh` が生成器の出力 (見出しの `generator rev` の版) と byte で一致しなければ送る前の確認が通らない
- 設定 file の comment を中身の説明だけにし、.gitignore を project の build 出力だけにした
- ライセンス全文を公式の AGPL v3 に置き換え
- TRADEMARK_NOTICE が指す licence の file を LICENSE-* の file にした

## [0.1.1] - 2026-03-04

### Added
- `ffi` — 20 `al_ldg_*` extern "C" functions (OrderBook 11, PositionTracker 5, Memory 3, Utility 1)
- `ffi` — 4 `#[repr(C)]` structs: `FfiOrder`, `FfiFill`, `FfiPosition`, `FfiDepthLevel`
- `ffi` — 10 FFI tests (lifecycle, null safety, roundtrip)
- `bindings/unity/AliceLedger.cs` — 20 DllImport + 3 RAII handles
- `bindings/ue5/AliceLedger.h` — 20 extern C + 3 RAII types
- `Cargo.toml` — `crate-type = ["rlib", "staticlib", "cdylib"]`
- `README.md`

### Changed
- Total tests: 39 → 53

## [0.1.0] - 2026-02-23

### Added
- `order` — `Order`, `OrderId`, `Side`, `OrderType` (Market / Limit / StopLimit), `TimeInForce` (GTC / IOC / FOK / GTD)
- `book` — `OrderBook` with price-time priority matching (BTreeMap + VecDeque FIFO)
- `book` — `Fill` records, bid/ask level management, cancel, amend, `purge_expired`
- `book` — `insert_with_time` for GTD expiry check
- `position` — `Position` and `PositionTracker` for P&L accounting with mark-to-market
- Prices as `i64` ticks — deterministic fixed-point arithmetic (no floating-point)
- Integration with ALICE-Sync `Fixed` (Q16.16) via telemetry feature
- 39 tests (38 unit + 1 doc-test)
