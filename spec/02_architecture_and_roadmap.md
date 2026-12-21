# Sheer コンパイラ／検証器アーキテクチャ & ロードマップ

> 本書は、`sheerlang/sheer` におけるコンパイラ・インタプリタ・コード生成器・形式検証器のパイプライン構造、初日から導入する方針逸脱防止の 3 本柱、実装フェーズ順序、および非目標を定義する。

---

## 1. リポジトリ分離と技術基盤

| リポジトリ | 責務 | 実装スタック |
|---|---|---|
| **`sheerlang/sheer`** | コンパイラ・フォーマッタ・リンタ・参照インタプリタ・コード生成器・増分 SMT-LIB2（既定 Z3／cvc5 切替可）L2 検証器・内蔵 L3 モデル検査器（任意 TLA+ 出力対応）・`SpecGraph` 抽出器・標準ランタイム | Stage 0 ブートストラップ実装は純粋 Go 1.24+（`import "C"` / `import "unsafe"` 禁止）。将来的にセルフホスティングおよび Go 非依存の独立ネイティブバックエンドへ移行予定 |
| **`sheerlang/sheer-docs`** | 言語仕様正本・標準ライブラリ＆レイヤー仕様・アーキテクチャ設計・ADR・ガイド | Markdown + 仕様スキーマ |

---

## 2. コンパイラ／検証器パイプライン

Sheer 処理系は、すべてのステージが決定論的に動作する多段パイプラインとして構成する。

```mermaid
flowchart LR
    SRC[".sheer + sheer.toml"] --> CST["internal/cst<br/>Lexer / Parser / fmt / lint"]
    CST --> SIR["internal/sir<br/>Resolve / Types / Layers / Effects / MVS / Actor"]
    SIR --> INTERP["internal/interp<br/>Reference Interpreter<br/>sheer run / sheer test"]
    SIR --> CODEGEN["internal/codegen<br/>Bootstrap Backend (Stage 0: Go 1.24+)<br/>sheer build"]
    SIR --> VIR["internal/vir<br/>Verification IR"]
    VIR --> VERIFY["internal/verify<br/>L2 Incremental SMT + Built-in L3 MC (+ TLA+)<br/>sheer verify / sheer diff"]
    SIR --> SPEC["internal/spec<br/>Markdown + SpecGraph JSON<br/>sheer doc / sheer spec"]
    VERIFY -. "Witness Re-exec" .-> INTERP
    SIR -. "Post-Freeze" .-> LEAN["Lean 4<br/>Core Soundness Proof"]
```

### 各ステージの責務

1. **`internal/cst`（字句解析・構文解析・整形・リント）**
   - `spec/keywords.toml` を単一正本としてハード予約語 15 語・文脈キーワード 31 語・標準属性 7 種を厳密に解析する。
   - 散文コメント（`//`, `/* */`）を字句エラーとして拒否し、`@doc` / `@why` を CST/AST ノードとして保持する。
   - 100% LL(1) の改行終端・呼び出し引数ラベル規則・裸 `struct` リテラル禁止を検査し、`sheer fmt`（往復一致）および `sheer lint` を提供する。
2. **`internal/sir`（意味解析・型・3 層・効果・MVS・並行検査）**
   - モジュール解決、`sheer.toml` `[layers]` による `domain < workflow < service` 検証、パッケージ孤児規則と `(TraitOrEffect, Type)` 一意性検査（`SHR-IMPL-DUPLICATE`）。
   - `effect` 型の 2 箇所許可リスト、`uses(param)` / `uses(tx)` 来歴追跡、`with` 効果消去、`<effects E>` の `suspends` 非含有単一化、`@sealed` と盲目的シャドーイング検査、`main()` 未束縛効果検査（`SHR-CHK-MAIN-UNHANDLED`）。
   - `mut` プレースの構文的非重複、クロージャ／`spawn` の不変捕捉、`Task<T>` の非流出、`@exclusive` の厳格な `effects {}` 検査。
3. **`internal/interp`（参照インタプリタ）**
   - MVS 値セマンティクス、スコープ付き効果、`task scope`、`@exclusive` 原子コミット、および全実行時安全チェックの**規範的動作定義**を提供する。
   - `sheer run`、`sheer test`（`@test` 隔離実行）、L3 内蔵モデル検査の遷移実行エンジン、および `sheer diff --fail-on-weaken` の SMT 反例実機再実行ゲートとして機能する。
4. **`internal/codegen`（Stage 0 ブートストラップ・コード生成）**
   - 現行の Stage 0 ブートストラップ段階では、同一の入力ソースからバイト単位で同一の Go 1.24+ ソースを出力し静的バイナリを生成する（ビルド決定性）。将来的にバックエンド非依存 IR を経由した独立ネイティブコード生成へ移行する前提で、言語仕様や `internal/sir` へ Go 固有仕様を漏らさない。
   - `std.os.*` / `std.time.clock` / `std.random` のルート効果供給（`main()` 宣言分のみ）、`<effects E>` の証拠トンネリング、コールバック効果操作（`Http.listen<effects E>` 等）の呼び出し地点クロージャ shim を生成する。
   - `@exclusive` アクターは排他ロック下で `state` 構造体の $O(1)$ MVS CoW シャローコピーを操作し、正常 return 時のみ原子コミットする。
   - すべての実行時安全チェック（オーバーフロー・ゼロ除算・境界・`where`・ホスト境界 `ensures`）を本番ビルドでも省略しない。
5. **`internal/vir` ＋ `internal/verify`（検証 IR・L2 増分 SMT-LIB2・L3 内蔵モデル検査・仕様差分）**
   - **L2 増分 SMT-LIB2（単一外部ソルバ、既定 Z3／cvc5 等へ切替可）**: TCB 最小化のため内蔵ソルバは作らず、最小限の定数畳み込み以外は 1 セッション `(push)`/`(pop)` の SMT-LIB2 で `VC-VACUITY`、`VC-REQUIRES`、`VC-ENSURES`、ループ `invariant`/`decreases`、`VC-AORTE`、`actor` 不変条件、`impl` 行動部分型を fail-closed で検証する。`Map`/`Set` の挿入順込み `==` により合同性を保持し、`Float64` の `==`/`!=` は `fp.eq` に変換する。
   - **L3 組み込み有界明示状態モデル検査（＋任意直接 TLA+ 出力）**: Quint (TLC) 必須依存を排し、`effects {}` な `@exclusive` アクター遷移を `internal/interp` と同一意味論で探索して Sheer 形式の反例トレースを出力する。非有界な外部効果ドメイン等は `degraded_to_l2_unbounded_effect_domain` として正直に報告し、高度な時相論理向けには任意オプション `--emit-tla` で TLA+（`.tla` / `.cfg`）を直接出力する。
   - **`sheer diff <old> <new> --fail-on-weaken`**: VCS 非依存の 2 パス比較（任意の `--git-base <ref>` 補助対応）により、推移的契約弱化（SMT Witness ＋ インタプリタ実機再実行）、P0（`[layers]` 変更・効果行拡大・`@sealed` 変更・`effect` 契約弱化・`@test` モック混入）、P1（本番 `with` 結線差分・公開効果行縮小）を 1 画面へ集約する。
6. **`internal/spec`（プロトコル中立仕様抽出）**
   - `sheer doc` / `sheer spec` により、Markdown API/仕様ドキュメントおよび機械可読な **`SpecGraph` JSON** を出力する。
   - `@sensitive` データの公開境界漏洩を **`SHR-DOC-SENS-001`** で静的遮断する。
   - OpenAPI 3.1・AsyncAPI・GraphQL 等の特定プロトコル出力は `SpecGraph` JSON を消費する外部エコシステムツールへ委譲する。
7. **構文凍結後の Lean 4 形式化**
   - 言語仕様および `internal/sir` のコア規則が凍結された段階で、Sheer コア計算（型・効果消去・`uses` 来歴・MVS 非重複・Leaf-Only `@exclusive` のデッドロックフリー性）の健全性を Lean 4 で一括形式化し、仕様変更による証明やり直しをゼロにする。

---

## 3. 初日（Day 1）から導入する逸脱防止の 3 本柱

実装の進行に伴う仕様ドリフトや非目標の混入を、人手レビューではなく機械的ゲートで初日から防止する。

### 柱 1: `spec/keywords.toml` 単一正本

- ハード予約語 15 語、文脈キーワード 31 語（宣言 12 ＋ 効果・並行・契約 19）、標準属性 7 種を `spec/keywords.toml` に一元定義する。
- CI で「`spec/keywords.toml` ↔ `internal/cst` 字句解析器テーブル ↔ 仕様書語彙表」の 3 者完全一致テストを毎回実行する。

### 柱 2: 仕様先書き（Spec-First）＋ 代表サンプル 15 本

- 新たな構文・意味規則をパーサや型検査器へ追加する前に、必ず言語仕様ドキュメントと対応する `.sheer` 代表サンプルを先に確定する。
- 初日から言語仕様の各機能を網羅する代表サンプル 15 本（`.sheer`）をリポジトリに配置し、全ステージのゴールデン検証セットとして維持する。

### 柱 3: `sheer-gate`（CI 禁止事項・決定性ゲート）

`sheer-gate` を初日から CI 必須チェックとして組み込み、以下を機械的に遮断する。

- **言語仕様逸脱**: 低レイヤー構文・`unsafe`・暗黙グローバル I/O・散文コメント（`//`, `/* */`）・禁止記号（`::`）の混入。
- **Go 処理系品質**: コンパイラ／ランタイム側での `import "C"` および `import "unsafe"` の使用。
- **決定性破壊**: コアコンパイラパッケージ内での非決定的 `map` 反復走査や未ソート出力、不要な共有可変ポインタ引き回し。
- **レイヤー・プロトコル中立性逸脱**: コンパイラ本体への特定プロトコル（OpenAPI 固有コード等）や業務ドメイン型のハードコード混入。

---

## 4. 段階的実装ロードマップ（手戻りゼロ順）

> バージョニング方針: 初期ドラフト **`v0.0.1`** から開始し、段階的な機能実装・検証強化・セルフホスト期を通じて SemVer **`0.x.y`** 系で継続的に発展させる。

| フェーズ | 対象 | 完了条件（Exit Criteria） |
|---|---|---|
| **Phase 0: 基盤・ゲート確立** | `spec/keywords.toml`、`sheer-gate`、代表サンプル 15 本（`.sheer`） | `sheer-gate` が CI で稼働し、代表サンプル 15 本が仕様正本と完全一致する |
| **Phase 1: 構文・整形** | `internal/cst`（Lexer / Parser / `sheer fmt` / `sheer lint`） | 代表サンプル 15 本すべてがパース成功し、`sheer fmt` で冪等な往復一致を達成する |
| **Phase 2: 意味解析・型・効果・3 層** | `internal/sir`（名前解決・ジェネリクス・型・3 層・`effect`/`with`/`uses`/`interface`/`impl`・MVS・Leaf-Only `actor`・`task scope`） | 正常系 15 本の通過と、全禁止規則（レイヤー違反・`mut` 重複・`Task` 流出・`@sealed` 違反等）の陰性テスト網羅 |
| **Phase 3: 参照インタプリタ** | `internal/interp`、`sheer run`、`sheer test` | 代表サンプルと `@test` 隔離テストが参照インタプリタ上で決定的に動作する |
| **Phase 4: Stage 0 コード生成（ブートストラップ）** | `internal/codegen`、`std.*` ルート効果、証拠トンネリング、CoW 原子コミット `actor`、`sheer build` | 決定的ネイティブ静的バイナリ（Stage 0 Go ブートストラップ経由）の出力結果が `internal/interp` と全テストで完全一致する |
| **Phase 5: 検証・仕様差分・仕様抽出** | `internal/vir`、`internal/verify`、`internal/spec`、`sheer verify`、`sheer diff <old> <new> --fail-on-weaken`、`sheer doc` / `sheer spec` | L2 単一外部 SMT ソルバ増分 SMT-LIB2（fail-closed）、L3 内蔵モデル検査（＋任意直接 TLA+ 出力）、Witness 再実行ゲート、Markdown＋`SpecGraph` JSON＋`SHR-DOC-SENS-001` が一気通貫で稼働する |
| **将来フェーズ: セルフホスティング & 独立ネイティブバックエンド** | 汎用レイヤー・分散外部パッケージ・`std.*` 拡充・GUI・コンパイラ自身の Sheer 化・Go 非依存ネイティブコード生成 | Go ツールチェイン依存を卒業し、Sheer 自身でネイティブ静的バイナリを生成できる |
| **構文凍結後: Lean 4 形式化** | Lean 4 コア健全性証明 | 構文凍結後の Sheer コア型・効果・MVS・`@exclusive` 健全性定理を Lean 4 で機械検証完了する |

---

## 5. 明確な非目標（Non-Goals）

Sheer は言語コアの明快さと検証可能性を最優先するため、以下を非目標とする。

1. **システムプログラミング領域**: OS、カーネル、デバイスドライバ、ベアメタル、マイコン、リアルタイム組み込み。
2. **極低レイテンシ／手動メモリ領域**: ブラウザエンジン、ゲームエンジン、`unsafe` ブロック、生ポインタ、手動アロケータ、C11 バックエンド。
3. **安全チェックの妥協**: リリースビルドにおけるオーバーフロー・ゼロ除算・境界チェック・`where` 精錬・ホスト境界 `ensures` の省略オプション。
4. **分離された証明儀式**: ソースコードと別立ての手動証明ファイル（`specs/`・`proofs/`）運用、承認アノテーション、ロックファイル儀式。
5. **コンパイラ肥大化**: 業務ドメイン型（`Money`、`Decimal`、`Timestamp`、`Duration`、`Uuid`、`Secret<T, S>`）や特定プロトコル生成器（OpenAPI / AsyncAPI / GraphQL）のコンパイラ組み込み。
