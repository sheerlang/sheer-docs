# Sheer Documentation (`sheer-docs`)

**Sheer** は、**単一のソースコード（`.sheer`）から仕様・契約検証・安全なネイティブバイナリを一気通貫で導出する**、純粋・透明・妥協のない静的型付き・検証指向プログラミング言語です。

> 本リポジトリ（[`sheerlang/sheer-docs`](https://github.com/sheerlang/sheer-docs)）は、Sheer の言語仕様・標準ライブラリ階層設計・コンパイラ／検証器アーキテクチャの公式ドキュメント正本です。
> コンパイラ・検証器・ランタイム実装は [`sheerlang/sheer`](https://github.com/sheerlang/sheer) を参照してください。

---

## ポジショニングと設計思想

| 項目 | 概要 |
|---|---|
| **ステータス / バージョン** | `v0.0.3`（`M2` 組み込み `std.*` ローダ＆閉じた Host ABI v1 ＋ `M3-A`／`M3-B` 純粋 `std.*` 23 モジュール拡充反映・SemVer `0.x.y` 系で継続発展） |
| **言語名 / コンセプト** | **Sheer** — 純粋・透明・妥協のない検証指向プログラミング言語 |
| **拡張子 / マニフェスト / 診断接頭辞** | `.sheer`（テストは `*_test.sheer`） / `sheer.toml` / `SHR-` |
| **特徴** | 単一ソースからの上向き仕様抽出、Managed Value Semantics、継続なしスコープ付き効果（`effect`/`with`）、Leaf-Only `@exclusive` アクター、決定的なネイティブ静的バイナリ生成 |
| **明確な非目標** | OS・カーネル・ベアメタル・マイコン・ブラウザエンジン・ゲームエンジン・`unsafe`・生ポインタ・C11 バックエンド・本番での実行時安全チェック省略・別立ての手動証明ファイル運用 |
| **最大の差別化（上向き仕様抽出）** | 証明ファイルゼロ（`.sheer` のみ）で、仕様差分監査・SMT 契約検証・モデル検査・構造化仕様抽出・テスト・決定的なネイティブ静的バイナリ生成までを一気通貫で提供する |

### 6 つのコア原則

1. **AI と人間の双方にとって書きやすく読みやすい 1 意味 1 構文**: 不要な儀式や曖昧さを排除し、表現の揺れを文法レベルで防ぐ。
2. **最小限の語彙**: 式先頭のハード予約語は **15 語のみ**。残りの宣言・効果・契約語は文脈キーワード（31 語）として定義し、`spec/keywords.toml` を単一正本とする。
3. **散文コメント禁止・構造化意図注釈**: `//` および `/* */` は字句レベルで禁止し、複数行対応の `@doc` / `@why` 属性を第一級 AST ノードとして保持する。
4. **本番でも実行時安全チェックを省略しない**: 整数オーバーフロー・ゼロ除算・境界チェック・`where` 精錬検証・ホスト境界 `effect` の `ensures` を常に検証する。
5. **最小言語コア × 階層標準ライブラリ**: 言語コアを最小・汎用に保ち、標準ライブラリは組み込み 30 モジュールの階層パッケージ（`std.math`, `std.text`, `std.text.conv`, `std.collections`, `std.path`, `std.encoding.{binary,utf8,hex,base64,json,toml,csv}`, `std.time.{duration,instant,clock}`, `std.cli`, `std.log`, `std.regex`, `std.compress.inflate`, `std.crypto.{constant_time,sha256,hmac,hkdf}`, `std.testing`, `std.random`, `std.os.*`, `std.net.http`）で責務分離する。`Money` や `Uuid` 等の業務ドメイン型は純粋 Sheer パッケージとして提供する。
6. **プロトコル中立な仕様抽出**: `sheer doc` / `sheer spec` はプロトコルに依存しない Markdown 仕様書と構造化 `SpecGraph` JSON を出力する。OpenAPI 3.1・AsyncAPI・GraphQL 等の特定プロトコル変換は `SpecGraph` JSON を消費する外部エコシステムツールが担う。

---

## CLI 概要（`sheer`）

| コマンド | 役割 |
|---|---|
| `sheer diff <old> <new>` | VCS 非依存の 2 パス仕様差分検査（`--fail-on-weaken` / 任意の `--git-base <ref>` 補助オプション対応）。推移的契約弱化（L2 SMT 具体反例＋インタプリタ実機再実行ゲート）、`sheer.toml` `[layers.<name>]`・依存・`[overrides]` 変更、効果行拡大、`@sealed` 実装変更、本番 `with` 結線差分を 1 画面で検出する |
| `sheer verify` | L2 単一外部 SMT ソルバ（既定 Z3、`--solver` で cvc5 等へ切替可能）による増分 SMT-LIB2 契約／AoRTE／不変条件／行動部分型証明（fail-closed、組み込み `std.*` 向けの 4 段階 `--verify-std` および `trustedStdContracts` 開示対応）および L3 組み込み有界明示状態モデル検査（`@exclusive` アクター状態遷移、任意の `--emit-tla` 直接 TLA+ 出力対応）を実行する |
| `sheer doc` / `sheer spec` | `@doc`・契約・型・効果グラフからプロトコル中立な Markdown API/仕様書と構造化 `SpecGraph` JSON を抽出し、`@sensitive` 値の公開境界漏洩を静的遮断する（`SHR-DOC-SENS-001`） |
| `sheer test` | 外部 I/O・実時刻・OS 効果が型レベルで遮断された隔離環境（`@test` 既定 `effects { suspends, stateful }`）でテストを実行する |
| `sheer run` | 参照インタプリタ上で `.sheer` プログラムを実行する |
| `sheer build` | 決定的な単一ネイティブ静的バイナリをビルドする |
| `sheer lock` / `sheer fetch` | 外部 `git` 依存が存在する場合の条件付き `sheer.lock` v1 解決・キャッシュ取得（コンパイラ／検証コマンド本体は完全オフライン） |
| `sheer fmt` / `sheer lint` | 正規フォーマットの適用と静的リント検査を行う |

---

## ドキュメント目次

| ドキュメント | 内容 |
|---|---|
| [spec/00_language_spec.md](spec/00_language_spec.md) | **Sheer 言語仕様正本** — 設計原則、語彙（ハード予約語 15・文脈キーワード 31・標準属性 7）、型・MVS・`mut`・メソッド、継続なしスコープ付き効果（`effect` / `with` / `uses` / `@sealed`）、構造化並行（`task scope` / `spawn`）と Leaf-Only `@exclusive` アクター、3 層検証・仕様抽出、エンドツーエンドサンプル |
| [spec/01_stdlib_and_layers.md](spec/01_stdlib_and_layers.md) | **階層標準ライブラリ・オプショナル汎用レイヤー・分散パッケージ仕様** — 組み込み 30 モジュールの階層 `std.*` 設計と 4 段階検証区分、閉じた Host ABI v1（18 操作）、オプショナル＆自由名の `[layers.<name>]` DAG 仕様、レジストリなし分散パッケージ（`[dependencies]` / `[overrides]` / 条件付き `sheer.lock`）、最小コアと純粋 Sheer 業務ドメインパッケージの境界 |
| [spec/02_architecture_and_roadmap.md](spec/02_architecture_and_roadmap.md) | **コンパイラ／検証器アーキテクチャ & ロードマップ** — パイプライン設計（`internal/cst` → `sir` → `interp` → `codegen` → `vir`/`verify`/`spec` → 構文凍結後の Lean 4 形式化）、初日導入の逸脱防止 3 本柱（`spec/keywords.toml`・Spec-First・`sheer-gate`）、非目標の明文化 |

---

## ライセンス

本リポジトリのドキュメントは [MIT License](LICENSE) の下で公開されています。
