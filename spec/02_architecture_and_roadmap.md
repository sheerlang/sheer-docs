# Sheer コンパイラ／検証器アーキテクチャ & ロードマップ

> 本書は、`sheerlang/sheer` におけるコンパイラ・パッケージローダ・インタプリタ・コード生成器・形式検証器のパイプライン構造、初日から導入する方針逸脱防止の 3 本柱、実装フェーズ順序、および非目標を定義する。

---

## 1. リポジトリ分離と技術基盤

| リポジトリ | 責務 | 実装スタック |
|---|---|---|
| **`sheerlang/sheer`** | 分散パッケージローダ・コンパイラ・フォーマッタ・リンタ・参照インタプリタ・コード生成器・増分 SMT-LIB2（既定 Z3／cvc5 切替可）L2 検証器・内蔵 L3 モデル検査器（任意 TLA+ 出力対応）・`SpecGraph` v2 抽出器・標準ランタイム | Stage 0 ブートストラップ実装は純粋 Go 1.24+（`CGO_ENABLED=0`、外部 Go 依存ゼロ、`import "C"` / `import "unsafe"` 禁止）。将来的にセルフホスティングおよび Go 非依存の独立ネイティブバックエンドへ移行予定 |
| **`sheerlang/sheer-docs`** | バックエンド非依存の言語仕様正本・標準ライブラリ＆汎用レイヤー＆分散パッケージ仕様・アーキテクチャ設計・ADR・ガイド | Markdown + 仕様スキーマ |

---

## 2. コンパイラ／検証器パイプライン

Sheer 処理系は、すべてのステージが決定論的に動作する多段パイプラインとして構成する。

```mermaid
flowchart LR
    SRC[".sheer + sheer.toml + sheer.lock"] --> PKG["internal/pkg (Loader / Lock / Cache / Raw Git)"]
    STD["internal/stdembed (//go:embed .sheer.src + verify_manifest.toml + Host ABI v1)"] --> SIR
    PKG --> CST["internal/cst (Lexer / Parser / fmt / lint)"]
    CST --> SIR["internal/sir (Resolve / OriginEmbeddedStd / prog.StdModules / LinkedModules / Layers / Effects / MVS / Actor / Sensitive)"]
    SIR --> INTERP["internal/interp (Reference Interpreter: run / test)"]
    SIR --> CODEGEN["internal/codegen (Stage 0 Go 1.24+ Backend: build)"]
    SIR --> VIR["internal/vir (Verification IR)"]
    VIR --> VERIFY["internal/verify (L2 SMT + --verify-std + L3 MC + TLA+ / diff)"]
    PKG -. "Raw Git --git-base" .-> VERIFY
    SIR --> SPEC["internal/spec (Markdown + SpecGraph v2: doc / spec)"]
    VERIFY -. "Witness Re-exec" .-> INTERP
    SIR -. "Post-Freeze" .-> LEAN["Lean 4 (Core Soundness Proof)"]
```

### 各ステージの責務

1. **`internal/stdembed`（組み込み `std.*` ローダ・`verify_manifest.toml`・閉じた Host ABI v1）**
   - Stage 0 ブートストラップ実装として `//go:embed std` により、`internal/stdembed/std/` 配下の正規化済み（有効 UTF-8・NUL 拒否・LF 正規化）`.sheer.src` ソース **30 本**（純粋 `l2_proved` 5 本：`math`, `time/{duration,instant}`, `encoding/binary`, `testing`；純粋アルゴリズム `l2_algo_checked` 18 本：`text`, `text/conv`, `collections`, `path`, `encoding/{utf8,hex,base64,json,toml,csv}`, `cli`, `log`, `regex`, `compress/inflate`, `crypto/{constant_time,sha256,hmac,hkdf}`；Host ABI v1 `l2_runtime_checked` 7 本：`net/http`, `os/{env,fs,io,net}`, `random`, `time/clock`）と `verify_manifest.toml` をコンパイラバイナリへ埋め込む。`.sheer.src` 拡張子を採用することで、`internal/pkg` のパッケージ走査や `sheer-pkg-v1` ハッシュ規則・`SHR-PKG-UNREFERENCED-NESTED` に一切干渉しない。
   - 公開 API では `.src` を除去した正規相対パス（`std/math.sheer`）・仮想 URI（`<std:std/math.sheer>`）・モジュールパス（`std.math`）およびソート済み不変バイト列を返し、`os` パッケージおよび外部依存を一切インポートしない。
   - 閉じた Host ABI v1 の全 18 操作（`HostOpID` 1..18: 6 ルート効果 16 操作＋`HttpServer.default()`＋`impl Http for HttpServer` の `listen`、M3-A/M3-B で増設ゼロ）の単一テーブルと、`verify_manifest.toml` の 4 段階厳格 1 対 1 全単射検証器（`SHR-STD-MANIFEST-001`）を提供する。
2. **`internal/pkg`（統一パッケージローダ・分散外部依存・ロックファイル・生 Git スナップショット）**
   - 厳格な TOML v1.0 サブセットパーサと閉じたテーブルホワイトリストにより `sheer.toml` を解析し、未知テーブル／未知キーや旧フラット `[layers]` を fail-closed 拒否する。ネストされた別 `sheer.toml` を境界として扱い、未参照のサブパッケージを `SHR-PKG-UNREFERENCED-NESTED` で検出する。
   - `[dependencies]`（相対 `path` XOR 固定 `git`、`git` 内相対 `path` モノレポ依存を含む）とルート専用 `[overrides]` を解決し、正規パッケージ識別子 `<ns>`・グローバル一意性（`SHR-PKG-CONFLICT`）・条件付き `sheer.lock` v1（意味的等価性検証）を管理する。
   - クロス OS パス衛生（`SHR-PKG-UNSAFE-FILE`）、単一読み込み改行正規化バッファおよび長さ前置 SHA-256 `ComputePackageHash`（`sheer-pkg-v1`）、URL 単位の OS カーネル排他キャッシュロック（`unsafe` ゼロ）を実装する。
   - 堅牢化された Git 輸送・環境隔離・`--prune` なりすましコミット防止、および **`git --no-replace-objects ls-tree -r -z --full-tree` ＋ `cat-file --batch`** による生オブジェクト抽出を提供し、外部 `git` 依存取得（`sheer lock` / `sheer fetch`）と `sheer diff --git-base <ref>`（`sheer fetch --git-base <ref>` 連携）の双方で単一の実装を共有する。
3. **`internal/cst`（字句解析・構文解析・整形・リント）**
   - `spec/keywords.toml` を単一正本としてハード予約語 15 語・文脈キーワード 31 語・標準属性 7 種を厳密に解析する（汎用レイヤー・分散パッケージ・組み込み `std.*` ローダ導入に伴う語彙変更はゼロ）。
   - 散文コメント（`//`, `/* */`）を字句エラーとして拒否し、`@doc` / `@why` を CST/AST ノードとして保持する。
   - 組み込み `std.*` 向けの専用パーサモードで、`impl I for T` メソッドおよび関連関数（`TypeName.fnName`）に限って本体なし宣言を解析可能とする（アクターメソッドおよび通常トップレベル `fn` の本体省略は不可）。
   - 100% LL(1) の改行終端・呼び出し引数ラベル規則・裸 `struct` リテラル禁止を検査し、`sheer fmt`（往復一致）および `sheer lint` を提供する。
4. **`internal/sir`（意味解析・単一解決テーブル・組み込み `std.*` 来歴・汎用レイヤー・効果・MVS・並行・`@sensitive` 検査）**
   - `internal/stdembed` からキャッシュ済み正規化バイト列を読み出し、`Program` ごとに新しい CST をパースして組み込み標準モジュールを構築する。偽装不能な非公開来歴 **`OriginEmbeddedStd`**（`Module.origin`、`IsEmbeddedStd()`）を付与し、外部入力の非公開フラグ強制クリアと `FileInput.Package == "std"` の拒否により偽装を構造的に遮断する。
   - 組み込み標準モジュールはユーザー／依存モジュール一覧（`prog.Modules`）へ混在させず、専用の **`prog.StdModules`** として保持しつつ `moduleByPath` / `progEnv` へ登録し、到達した組み込み標準モジュールを **`sir.LinkedModules`** へ含めることで検証集合と出力集合の厳密一致を維持する。
   - 組み込み標準宣言は `IsBuiltin = false` とした上で閉じた Host ABI v1 ID（`HostOp` 1..18）を付与し、`SHR-HOST-BODY-REQUIRED`、`SHR-HOST-ABI-UNKNOWN`、`SHR-HOST-CONTRACT-001..004`（純粋・引数／`result`／定数限定・`old()` 禁止・実行可能断片）および `std.net.http` 外での `HttpServer { ... }` リテラル禁止を静的に検査する。
   - パッケージ間エイリアス解決、直接依存可視性（`SHR-PKG-VISIBILITY`）、任意長ローカル変数／定数優先、および下流ステージへ引き渡す解決済みテーブル（**`ResolvedRefs`** / **`ResolvedInterps`** / モジュール単位 `UsesTargets`）を記録する。
   - 案 A（オプショナル＆自由名の汎用 `[layers.<name>]` DAG）の使用ベース検査（`CallTargets`, `FnRefSigs`, フィールド参照, `WithBindingImpls`, `ExprTypes` 内 `FnType` 効果行, `AtomUses`, 依存パッケージ自身のレイヤー検査）を実行する。
   - `@sensitive` 公開境界検査（`CheckSensitiveBoundaries` / `SHR-DOC-SENS-001`）を `CheckFiles` へ統合し、各層の `public_boundary`（無レイヤー時は `false`）に基づき `check` / `verify` / `build` / `run` / `test` / `doc` / `spec` のすべてで常時強制する。
   - パッケージ孤児規則と `(TraitOrEffect, Type)` 一意性（`SHR-IMPL-DUPLICATE`）、`effect` 型の 2 箇所許可リスト、`uses(param)` / `uses(tx)` 来歴追跡、`with` 効果消去、`<effects E>` の `suspends` 非含有単一化、`@sealed` と盲目的シャドーイング、`main()` 未束縛効果検査（`SHR-CHK-MAIN-UNHANDLED`）、`SHR-TEST-CALL` / `SHR-LAYER-TEST-IMPORT` / `SHR-RUN-DEP-MAIN`、`mut` プレースの構文的非重複、`Task<T>` 非流出、`@exclusive` の厳格な `effects {}` を検査する。
5. **`internal/interp`（参照インタプリタ）**
   - `sir.LinkedModules` および SIR 解決済みテーブル（`ResolvedRefs` / `ResolvedInterps`）のみを用いて動作し、生 `ModuleByPath` 結合参照を行わない。
   - 閉じた Host ABI v1 の全 18 操作を `HostOpID` によりディスパッチし、MVS 値セマンティクス、スコープ付き効果、`task scope`、`@exclusive` 原子コミット、および全実行時安全チェック（Host ABI `ensures` 違反時の正確な契約節スパン付き `SHR-TRAP-CONTRACT` を含む）の**規範的動作定義**を提供する。
   - `sheer run`、`sheer test`（`@test` 隔離実行）、L3 内蔵モデル検査の遷移実行エンジン、および `sheer diff --fail-on-weaken` の SMT 反例実機再実行ゲートとして機能する。
6. **`internal/codegen`（Stage 0 ブートストラップ・コード生成）**
   - 現行の Stage 0 ブートストラップ段階では、`sir.LinkedModules` と SIR 解決済みテーブルから同一入力に対してバイト単位で同一の Go 1.24+ ソースを出力し静的バイナリを生成する（ビルド決定性）。将来的にバックエンド非依存 IR を経由した独立ネイティブコード生成へ移行する前提で、言語仕様・パッケージ／レイヤー仕様・`internal/sir` へ Go 固有仕様を一切漏らさない。
   - 純粋組み込み `std.*` モジュール（ホスト束縛ゼロ、例: `std.math`）は通常の Sheer モジュール同様に `shr_mod_std_<slug>.go` として直接コード生成する一方、Host ABI v1 `std.*` モジュールは `shr_std.go`（ランタイム型・アダプタ層）および `HostOpHttpServerDefault` 経由でブリッジし、`SupportsHostOp` と `SHR-GATE-HOST-001` により `stdembed`・`sir`・`interp`・`codegen` 間の 4 者 18 操作完全一致を機械的に強制する。効果操作ディスパッチ生成時には実体の組み込み `*sir.Module` を渡すことで、インタプリタと生成バイナリの間で `<std:std/...>:line:col` の `SHR-TRAP-CONTRACT` スパン完全一致を保証する。
   - `std.os.*` / `std.time.clock` / `std.random` のルート効果供給（`main()` 宣言分のみ）、`<effects E>` の証拠トンネリング、コールバック効果操作（`Http.listen<effects E>` 等）の呼び出し地点クロージャ shim を生成する。
   - `@exclusive` アクターは排他ロック下で `state` 構造体の $O(1)$ MVS CoW シャローコピーを操作し、正常 return 時のみ原子コミットする。
   - Stage 0 ランタイムのコレクション実装として、`List` / `Bytes` にロックフリー CAS ウォーターマーク CoW バッファ（`shrSliceBuf`：共有時の `set` は誠実な $O(N)$ クローン、ユニーク末尾所有時は償却 $O(1)$ 追記）を採用し、`Map` / `Set` にプロセス単位 `crypto/rand` シード付き SipHash-2-4 の高密度挿入順ハッシュテーブル（順序保存＋HashDoS 耐性）を採用する。
   - すべての実行時安全チェック（オーバーフロー・ゼロ除算・境界・`where`・ホスト境界 `ensures`）を本番ビルドでも省略しない。
7. **`internal/vir` ＋ `internal/verify`（検証 IR・L2 増分 SMT-LIB2・`--verify-std`・L3 内蔵モデル検査・仕様差分）**
   - **L2 増分 SMT-LIB2（単一外部ソルバ、既定 Z3／cvc5 等へ切替可）**: TCB 最小化のため内蔵ソルバは作らず、最小限の定数畳み込み以外は 1 セッション `(push)`/`(pop)` の SMT-LIB2 で、`sir.LinkedModules`（`--verify-all` 指定時は未到達依存含む全モジュール）に対して `VC-VACUITY`、`VC-REQUIRES`、`VC-ENSURES`、ループ `invariant`/`decreases`、`VC-AORTE`（`const` 初期化子含む）、`actor` 不変条件、`impl` 行動部分型（`VC-LSP-ENSURES` 含む）を fail-closed で検証する。`Map`/`Set` の挿入順込み `==` により合同性を保持し、`Float64` の `==`/`!=` は `fp.eq`（再帰型には Tarjan SCC による `define-fun-rec`/`define-funs-rec`）、汎用 `Ord` 比較は `Real` 単射ランク埋め込み（量指定子なしの基底単射公理付き）、`Bytes.byteAt`/`get` は `0..255` 基底補題をそれぞれ健全にエンコードする。また、ユーザー検証が `l2_algo_checked` / `l2_runtime_checked` 標準モジュールの `ensures` 契約を仮定した場合は、検証レポートの **`TrustedStdContracts`** として明示開示する。
   - **`sheer verify --verify-std` CI ゲート**: `internal/stdembed/std/verify_manifest.toml` の全単射照合と 4 段階検証（`l2_proved` → `verified`、`l2_algo_checked` → `LowerOptions.ContractsOnly` による定数・精錬型・関数契約の AoRTE＋`VC-VACUITY` 検証の上で `l2_algo_checked`、`l2_runtime_checked` → 契約 AoRTE＋`VC-VACUITY` 必須確認の上で `l2_runtime_checked`、`no_obligations` → `no_obligations`）および依存単調性検査（**`SHR-STD-MANIFEST-004`**：`l2_proved` が `l2_algo_checked`/`l2_runtime_checked` へ依存することを禁止）を実行し、CI パイプラインで毎回必須検証する。
   - **L3 組み込み有界明示状態モデル検査（＋任意直接 TLA+ 出力）**: Quint (TLC) 必須依存を排し、`effects {}` な `@exclusive` アクター遷移を `internal/interp` と同一意味論で探索して Sheer 形式の反例トレースを出力する。到達可能な依存アクターは既定で **`l3_skipped_dependency`** を明示報告し（`--verify-deps` で探索、`--l3-strict` でスキップ／縮退残存時に fail-closed）、非有界な外部効果ドメイン等は `degraded_to_l2_unbounded_effect_domain` 等として正直に報告する。高度な時相論理向けには任意オプション `--emit-tla` で TLA+（`.tla` / `.cfg`）を直接出力する。
   - **`sheer diff <old> <new> --fail-on-weaken`**: VCS 非依存の 2 パス比較（および `internal/pkg` 経由の生 Git オブジェクト `--git-base <ref>` 比較）により、推移的契約弱化（SMT Witness ＋ インタプリタ実機再実行）、P0（汎用 `[layers.<name>]` 変更 `SHR-DIFF-P0-LAYERS`・依存追加／削除／ソース変更／`[overrides]`／パッケージ所有権移転 `SHR-DIFF-P0-DEPS`［`OnlyModules` 非抑止］・効果行拡大・`@sealed` 変更・`effect` 契約弱化・`@test` モック混入）、P1（本番 `with` 結線差分・公開効果行縮小）を 1 画面へ集約する。
8. **`internal/spec`（プロトコル中立仕様抽出）**
   - `sheer doc` / `sheer spec`（`--include-deps` 対応）により、Markdown API/仕様ドキュメントおよび機械可読な **`SpecGraph` JSON（`sheer.specgraph/v2`）** を出力する（決定的スライス表現によるレイヤー定義・依存メタデータ・`Layered`・`CanonicalName`・`PublicBoundary` を含み、公開契約式内の `@sensitive` は伏字化）。
   - OpenAPI 3.1・AsyncAPI・GraphQL 等の特定プロトコル出力は `SpecGraph` JSON を消費する外部エコシステムツールへ委譲する。
9. **構文凍結後の Lean 4 形式化**
   - 言語仕様および `internal/sir` のコア規則が凍結された段階で、Sheer コア計算（型・効果消去・`uses` 来歴・MVS 非重複・Leaf-Only `@exclusive` のデッドロックフリー性）の健全性を Lean 4 で一括形式化し、仕様変更による証明やり直しをゼロにする。

---

## 3. 初日（Day 1）から導入する逸脱防止の 3 本柱

実装の進行に伴う仕様ドリフトや非目標の混入を、人手レビューではなく機械的ゲートで初日から防止する。

### 柱 1: `spec/keywords.toml` 単一正本

- ハード予約語 15 語、文脈キーワード 31 語（宣言 12 ＋ 効果・並行・契約 19）、標準属性 7 種、および廃止語 20 語を `spec/keywords.toml` に一元定義する。
- CI で「`spec/keywords.toml` ↔ `internal/cst` 字句解析器テーブル ↔ 仕様書語彙表」の 3 者完全一致テストを毎回実行する。

### 柱 2: 仕様先書き（Spec-First）＋ 代表サンプル 15 本

- 新たな構文・意味規則をパーサや型検査器へ追加する前に、必ず言語仕様ドキュメントと対応する `.sheer` 代表サンプルを先に確定する。
- 初日から言語仕様の各機能を網羅する代表サンプル 15 本（`.sheer`）をリポジトリに配置し、全ステージのゴールデン検証セットとして維持する。

### 柱 3: `sheer-gate`（CI 禁止事項・決定性・健全性ゲート）

`sheer-gate` を初日から CI 必須チェックとして組み込み、以下を機械的に遮断する。

- **言語仕様逸脱**: 低レイヤー構文・`unsafe`・暗黙グローバル I/O・散文コメント（`//`, `/* */`）・禁止記号（`::`）の混入。
- **Go 処理系品質**: コンパイラ／ランタイム側での `import "C"` および `import "unsafe"` の使用。
- **決定性破壊**: コアパッケージ（`internal/stdembed` / `pkg` / `cst` / `sir` / `interp` / `vir` / `codegen` / `spec` / `verify`）内での非決定的 `map` 反復走査や未ソート出力、不要な共有可変ポインタ引き回し。
- **組み込み `std.*` ＆ Host ABI 整合性（`SHR-GATE-STD-001` / `SHR-GATE-HOST-001` / `SHR-GATE-STD-ALGO-001`）**: 組み込み `std.*` 判定の偽装・直書き迂回を禁止し、`internal/stdembed` 定義・`sir`・`interp`・`codegen` 間の閉じた Host ABI v1（18 操作）の 4 者完全一致と、`internal/stdembed/std/**/*.sheer.src` の `fmt` / `lint` 適合を機械的に強制する。さらに `SHR-GATE-STD-ALGO-001` により、すべての `l2_algo_checked` モジュールについて、ペアとなる外部オラクル／RFC 差分テストファイルが存在し、その AST 上で独立オラクルまたは仕様テストベクタを参照し、かつ当該モジュールの全公開 `pub fn` がテスト内で参照されていることを機械検証し、CI で `sheer verify --verify-std` を必須実行する。
- **SIR 単一解決の強制（`SHR-GATE-SIR-001`）**: 下流ステージ（`internal/interp` / `internal/codegen` / `internal/vir` / `internal/verify` / `internal/spec`）がエイリアス・ローカル優先規則を迂回して生の `ModuleByPath` 結合参照を行うことを禁止し、`ResolvedRefs` / `ResolvedInterps` / `sir.LinkedModules` 経由への一本化を機械的に強制する。
- **`git archive` 全面禁止（`SHR-GATE-GIT-001`）**: 処理系全体で `git archive` サブプロセス呼び出しおよび `archive/tar` 依存を機械的に禁止し、`git --no-replace-objects ls-tree` ＋ `cat-file --batch` による生 Git オブジェクト読み出しを強制する。
- **プロトコル中立性逸脱**: コンパイラ本体への特定プロトコル（OpenAPI 固有コード等）や業務ドメイン型のハードコード混入。

---

## 4. 段階的実装ロードマップ（手戻りゼロ順）

> バージョニング方針: 初期ドラフト **`v0.0.1`** から開始し、段階的な機能実装・検証強化・セルフホスト期を通じて SemVer **`0.x.y`** 系で継続的に発展させる。

| フェーズ / マイルストーン | 対象 | 状態・完了条件（Exit Criteria） |
|---|---|---|
| **Phase 0: 基盤・ゲート確立** | `spec/keywords.toml`、`sheer-gate`、代表サンプル 15 本（`.sheer`） | **完了** — `sheer-gate` が CI で稼働し、代表サンプル 15 本が仕様正本と完全一致する |
| **Phase 1: 構文・整形** | `internal/cst`（Lexer / Parser / `sheer fmt` / `sheer lint`） | **完了** — 代表サンプル 15 本すべてがパース成功し、`sheer fmt` で冪等な往復一致を達成する |
| **Phase 2: 意味解析・型・効果・レイヤー** | `internal/sir`（名前解決・ジェネリクス・型・レイヤー・`effect`/`with`/`uses`/`interface`/`impl`・MVS・Leaf-Only `actor`・`task scope`） | **完了** — 正常系 15 本の通過と全禁止規則の陰性テスト網羅 |
| **Phase 3: 参照インタプリタ** | `internal/interp`、`sheer run`、`sheer test` | **完了** — 代表サンプルと `@test` 隔離テストが参照インタプリタ上で決定的に動作する |
| **Phase 4: Stage 0 コード生成（ブートストラップ）** | `internal/codegen`、`std.*` ルート効果、証拠トンネリング、CoW 原子コミット `actor`、`sheer build` | **完了** — 決定的ネイティブ静的バイナリ（Stage 0 Go ブートストラップ経由）の出力結果が `internal/interp` と全テストで完全一致する |
| **Phase 5: 検証・仕様差分・仕様抽出** | `internal/vir`、`internal/verify`、`internal/spec`、`sheer verify`、`sheer diff`、`sheer doc` / `sheer spec` | **完了** — L2 増分 SMT-LIB2（fail-closed）、L3 内蔵モデル検査（＋任意直接 TLA+ 出力）、Witness 再実行ゲート、Markdown＋`SpecGraph` JSON＋`SHR-DOC-SENS-001` が一気通貫で稼働する |
| **汎用レイヤー（案 A）& 分散外部パッケージ管理（`v0.0.1`）** | `internal/pkg`（分散 `[dependencies]`/`[overrides]`・条件付き `sheer.lock` v1・生 Git オブジェクト抽出・クロス OS パス衛生・単一バッファハッシュ）、`internal/sir`（`ResolvedRefs`/`LinkedModules`・案 A 使用ベース `[layers.<name>]`・`public_boundary` `@sensitive` 昇格）、`internal/verify`（`l3_skipped_dependency`・`SHR-DIFF-P0-DEPS`・`--git-base`）、`SpecGraph` v2、`sheer lock` / `fetch`、`SHR-GATE-SIR-001` / `SHR-GATE-GIT-001` / `SHR-GATE-LAYER-001` | **完了** — Wave 0〜3 実装・Opus Phase-Gate 監査・CI グリーン達成 |
| **`M1`（`v0.0.2`）: コア値サーフェス＆健全性基盤** | `0x`/`0b`/`\u{...}` リテラル＆エスケープ、帰納的充足検査（`SHR-TYPE-UNINHABITED`）、明示的数値変換・`wrappingAdd/Sub/Mul`・`mulHiU`・ビット演算（L2 UF＋値域公理）、正規化 NaN `Float64.toBits`/`fromBits`、Prelude `String`（UTF-8 境界検査 `slice` 等）/`Bytes`/`List`/`MapEntry`＋`for e in map`/`Option`/`Result`、ランダムシード付き順序保存 IndexMap ＋ CAS ユニーク追記 CoW | **完了** — 15 ハード予約語不変、並列追記レーステスト含む差分一致、ビット演算値域公理の L2 Z3 証明通過 |
| **`M2`（`v0.0.3`）: 組み込み `std.*` ローダ＆Host ABI v1** | `internal/stdembed`（`//go:embed` 正規化 `.sheer.src` 11 本＋`verify_manifest.toml`）、非公開 `OriginEmbeddedStd` 来歴＆`prog.StdModules`、18 操作の閉じた Host ABI v1（6 ルート効果 16 操作＋`HttpServer.default()`＋`impl Http for HttpServer`）、L2 証明済み純粋シード `std.math`、`Random.nextBytes` 実行可能 `ensures`＋`SHR-TRAP-CONTRACT` スパン差分一致＋`VC-LSP-ENSURES`、`sheer verify --verify-std` 3 段階誠実報告＆CI ゲート、`SHR-GATE-STD-001` / `SHR-GATE-HOST-001` | **完了** — 15 ハード予約語・31 文脈語・7 標準属性不変、全 3 段階マニフェスト検証と差分一致・`--verify-std` CI ゲート稼働 |
| **`M3-A`（`v0.0.3` 継続）: 純粋コア `std.*` 15 モジュール拡充** | 100% 純粋 Sheer 製 `std.{math, time.{duration,instant}, encoding.{binary,utf8,hex,base64,json,toml}, testing, text, text.conv, collections, path, cli}`（組み込み全 22 モジュール、`std.encoding` プレースホルダ廃止）、4 段階 `--verify-std` マニフェスト（`5 l2_proved` / `10 l2_algo_checked` / `7 l2_runtime_checked` / `0 no_obligations`）、`SHR-STD-MANIFEST-004` 依存単調性、`SHR-GATE-STD-ALGO-001` AST オラクル網羅ゲート、`TrustedStdContracts` 信頼境界開示、`Ord` `Real` ランク埋め込み・再帰 `Float64` `==` SCC・`Bytes` 0..255 補題 | **完了** — 新規 Host ABI 操作 0（18 操作で閉鎖維持）、語彙・属性変更 0、`sheer verify --verify-std` 全 22 モジュール 1,142 L2 VC 検証通過および外部オラクル／RFC 差分テスト・`sheer-gate check-all` グリーン達成 |
| **`M3-B`（`v0.0.3` 継続）: 暗号・CSV・正規表現・圧縮・構造化ログ** | 100% 純粋 Sheer 製 `std.crypto.{constant_time,sha256,hmac,hkdf}`、`std.encoding.csv`、`std.log`、`std.regex`（Unicode スカラー単位・非再帰明示スタック Thompson NFA）、`std.compress.inflate`（RFC 1951/1950/1952＋CRC-32/Adler-32＋`maxOutput` 展開爆弾保護）、およびモジュール別 `import`＋呼出検査へ厳格化した `SHR-GATE-STD-ALGO-001`（組み込み全 30 モジュール：`5 l2_proved` / `18 l2_algo_checked` / `7 l2_runtime_checked` / `0 no_obligations`） | **完了** — 新規 Host ABI 操作 0（18 操作で閉鎖維持）、語彙・属性変更 0、`sheer verify --verify-std` 全 30 モジュール 1,218 L2 VC 検証通過および各 RFC・Go 標準ライブラリ差分オラクルテスト・`sheer-gate check-all` グリーン達成 |
| **`M3-C`（`v0.0.4`）: `Process` / `Signal` ＆ `sheer-gate` パイロット移植** | `std.os.process` / `std.os.signal`（事前に設計・監査収束、`sheer diff` P0 保護）、セルフホスティング前パイロット（純粋 Sheer 版 `sheer-gate` の移植）、完了時に仕様バージョンを **`v0.0.4`** へ昇格 | **次期着手** — Sheer 製 `sheer-gate` の実リポジトリ検査通過および `v0.0.4` リリース |
| **`M4`（`v0.1.0`）: 非同期サーバー＆ネットワーキング** | ストリーミング `Net`（スコープ束縛世代ハンドル寿命）、`Clock.sleep`/`withTimeout`、狭い契約の `std.net.tls`、純粋 Sheer `std.net.http`（HTTP/1.1）＋`std.net.ws`、仕様レベル列挙済みトラップ境界（伏字済み `TrapInfo`）、Go 製 `shr_http_rt.go` 削除 | 既存 HTTP 差分一致の上で `shr_http_rt.go` 削除、`FakeNet`+`VirtualClock` 決定論 `@test` 通過 |
| **`M5`（`v0.2.0`）: 公式分散 `sheerlang/*` パッケージ群＆純粋 GUI コア** | 汎用ドメイン（`decimal`, `uuid`, `secret`, `datetime`）、DB/MQ（`sql`, `postgres` v3+SCRAM-SHA-256, `redis`, `nats`）、`openapi`（`SpecGraph v2`）、`ui-core`（純粋 `Node<Msg>`＋`@exclusive Store`＋ディスプレイ不要 `SimUi`＋外部レンダラ／WS 接続） | 3 層業務リファレンスサービス＆ディスプレイ不要 GUI 検証リファレンス稼働 |
| **`M6`（`v0.3.0`）: `Sheer MIR` ＆ Stage 1 セルフホスト（`check` + `build`）** | バックエンド非依存の単相化 SSA `Sheer MIR` ＋ MIR Interp ＋ `SIR → MIR → Go`、純粋 Sheer 製 Stage 1 コンパイラ（`check` + `build`） | `MIR Interp == AST Interp == MIR-Go` 完全一致、Stage 1 が Stage 0 と一致出力を生成 |
| **`M7`（`v0.4.0+`）: Go 非依存ネイティブバックエンド段階展開＆卒業** | `M7a`: Linux `x86_64` 静的 ELF64 ＋ `shr_rt`（Perceus ARC＋全参照種別循環コレクタ＋反復 drop/`==`/hash＋`epoll`）→ `M7b`: macOS `aarch64` Mach-O64 → `M7c`: Windows `x86_64` PE32+（外部ツールチェイン非依存） | Go/C/LLVM ゼロのオフライン環境で `SHA-256(Stage 2) == SHA-256(Stage 3)` を達成（Post-`0.4`: HTTP/2・スコープ束縛 `std.sync`・必要に応じ `[native]` Host Extension ABI・デバッグ情報・純粋 Linux TLS） |
| **構文凍結後: Lean 4 形式化** | Lean 4 コア健全性証明 | 構文凍結後の Sheer コア型・効果・MVS・`@exclusive` 健全性定理を Lean 4 で機械検証完了する |

---

## 5. 明確な非目標（Non-Goals）

Sheer は言語コアの明快さと検証可能性を最優先するため、以下を非目標とする。

1. **システムプログラミング領域**: OS、カーネル、デバイスドライバ、ベアメタル、マイコン、リアルタイム組み込み。
2. **極低レイテンシ／手動メモリ領域**: ブラウザエンジン、ゲームエンジン、`unsafe` ブロック、生ポインタ、手動アロケータ、C11 バックエンド。
3. **安全チェックの妥協**: リリースビルドにおけるオーバーフロー・ゼロ除算・境界チェック・`where` 精錬・ホスト境界 `ensures` の省略オプション。
4. **分離された証明儀式**: ソースコードと別立ての手動証明ファイル（`specs/`・`proofs/`）運用、承認アノテーション（`@approved`）、証明承認ロックファイル儀式（外部 `git` 依存のソース改ざん防止ピンである条件付き `sheer.lock` はこれに含まない）。
5. **中央集権パッケージレジストリ依存**: 単一障害点となる中央レジストリを必須とするパッケージ解決モデル。
6. **コンパイラ肥大化**: 業務ドメイン型（`Money`、`Decimal`、`Timestamp`、`Duration`、`Uuid`、`Secret<T, S>`）や特定プロトコル生成器（OpenAPI / AsyncAPI / GraphQL）のコンパイラ組み込み。
