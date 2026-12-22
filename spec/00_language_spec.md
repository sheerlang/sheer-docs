# Sheer 言語仕様書（Language Specification）

> バージョン: **`v0.0.3`（`M2` 組み込み `std.*` ローダ＆閉じた Host ABI v1 反映・機能拡張およびセルフホスト期を通じて SemVer `0.x.y` 系で継続発展）**
> 特徴: **単一ソース（`.sheer`）からの上向き仕様抽出・契約検証・決定的なネイティブバイナリ生成**（純粋・透明・妥協のない検証指向プログラミング言語）
> リポジトリ: 仕様正本 `sheerlang/sheer-docs` ｜ 処理系本体 `sheerlang/sheer`

---

## 1. コア設計原則

1. **AI と人間の双方にとって書きやすく自然な 1 意味 1 構文**: 不要な冗長表現や儀式を削ぎ落としつつ、同一の意味に対して構文を原則 1 通りに統一することで、コードレビューの負荷と生成コードの揺れを同時に最小化する。
2. **最小限かつ一貫した語彙**: 式先頭に現れる最小限の **15 語** のみをハード予約語とし、トップレベル宣言・効果・契約節はすべて文脈キーワードとする。語彙の単一正本は `spec/keywords.toml` で管理する。
3. **散文コメントの字句禁止と構造化意図注釈**: 自由形式の散文コメント（`//`, `/* */`）は字句レベルで禁止する。設計意図・業務ルール・根拠は、単一行 `"..."` または複数行 `"""..."""` を受け付ける第一級 AST 属性 `@doc` / `@why` として記述する。
4. **本番環境でも実行時安全チェックを絶対に省略しない**: 整数オーバーフロー、ゼロ除算、配列／スライス境界、`where` 精錬条件、ホスト境界 `effect` の `ensures` 検証は、リリースビルドを含め常に有効とする。
5. **最小言語コアと純粋 Sheer パッケージの明確な境界**: `Money`、`Decimal`、`Timestamp`、`Duration`、`Uuid`、`Secret<T, S>` 等の業務ドメイン型や特定プロトコル生成器はコンパイラ組み込みにせず、階層標準ライブラリ（`std.*`）および純粋 Sheer 拡張パッケージ・外部エコシステムツールとして提供する。
6. **上向き仕様抽出（証明ファイルゼロ）**: 単一の `.sheer` ソースコードから、以下の全工程を一気通貫で駆動する。
   - `sheer check`（型・効果・オプショナル汎用レイヤー・MVS・並行・`@sensitive` 公開境界 `SHR-DOC-SENS-001`・`@test` 隔離 `SHR-TEST-CALL` を完全オフラインで静的検証。公開ライブラリ向けの `--as-dependency` およびロック厳格照合 `--locked` に対応）
   - `sheer diff <old> <new> --fail-on-weaken`（VCS 非依存の 2 パス比較＋任意 `--git-base <ref>` 補助［生 Git オブジェクト直接読み出し］。契約弱化・効果拡大・レイヤー変更・依存／`[overrides]`／所有権移転・本番 `with` 結線差分の 1 画面仕様差分監査。`@approved` 等の承認アノテーションや証明承認ロックファイル儀式は不要）
   - `sheer verify`（到達可能リンク集合 `LinkedModules` 上の L2 単一外部 SMT ソルバ増分 SMT-LIB2 証明［既定 Z3／cvc5 切替可］＋ L3 組み込み有界明示状態モデル検査［任意 `--emit-tla` 直接 TLA+ 出力］。組み込み標準ライブラリ専用の `--verify-std` モードを備える）
   - `sheer doc` / `sheer spec`（プロトコル中立な Markdown API/仕様書 ＋ 構造化 `SpecGraph` JSON `sheer.specgraph/v2` 抽出。OpenAPI 3.1 / AsyncAPI / GraphQL 等は `SpecGraph` JSON を読む外部ツールが担う）
   - `sheer test`（外部 I/O・OS 効果を型レベルで隔離した決定論テスト）
   - `sheer build`（決定的な単一ネイティブ静的バイナリ生成）
   - `sheer lock` / `sheer fetch`（`git` 依存が存在する場合のみ使用する条件付き分散ソース固定ピン `sheer.lock` の更新・キャッシュ取得。コンパイラ／検証コマンド本体は完全オフライン）

---

## 2. 字句・語彙仕様（`spec/keywords.toml` 単一正本）

### 2.1 ハード予約語（15 語のみ）

式の中に現れる以下の 15 語のみをハード予約語とする。これらは変数名・引数名・フィールド名・関数名として使用できない。

```text
fn  let  mut  self  if  else  match  while  for  in  return  true  false  spawn  with
```

### 2.2 文脈キーワード（31 語）

以下の 31 語は規定の構文位置でのみキーワードとして解釈され、それ以外の位置では通常の識別子・フィールド名として使用できる（例: `order.type`、`order.state`、`let actor = ...`、`let scope = ...`、`let result = ...` はすべて合法）。
**唯一の例外として `await` は、`.await` 構文との曖昧性を完全に排除するため、フィールド名・メソッド名・関連関数名として使用不可とする。**

- **トップレベル宣言（12 語）**:
  `module`, `import`, `as`, `pub`, `struct`, `enum`, `type`, `const`, `effect`, `interface`, `impl`, `actor`
- **効果・並行・契約節（19 語）**:
  `where`, `effects`, `uses`, `suspends`, `stateful`, `requires`, `ensures`, `result`, `invariant`, `decreases`, `state`, `old`, `implies`, `forall`, `exists`, `assert`, `task`, `scope`, `await`

### 2.3 標準属性（7 種）

| 属性 | 用途 |
|---|---|
| `@doc("..." \| """...""")` | 公開仕様・API ドキュメント（`sheer doc` / `SpecGraph` JSON に抽出） |
| `@why("..." \| """...""")` | 設計理由・根拠の記録（盲目的効果シャドーイング等での必須根拠にも使用） |
| `@sensitive` | 個人情報・認証情報等の機微データ指定（公開境界への漏洩を `SHR-DOC-SENS-001` で静的遮断） |
| `@test` | 隔離テスト関数指定（既定効果は `effects { suspends, stateful }`、OS 効果ゼロ） |
| `@exclusive` | `actor` 内の排他・純粋状態遷移メソッド指定（本体は厳密に `effects {}`） |
| `@idempotent` | 冪等性契約の明示（`sheer diff` の仕様差分追跡対象） |
| `@sealed` | 本番コードでの外部 `impl` および盲目的シャドーイングを全面禁止する高信頼 `effect` 指定 |

> **整数・文字列リテラルの字句規則（`v0.0.2`）**:
> - **16 進・2 進整数リテラル（`0x...` / `0b...`）**: 接頭辞は小文字 `0x` / `0b` のみとし、桁間の `_` 区切りを許可する。すべての整数リテラルは**厳密な数学的整数値**として評価し、暗黙の符号なしラップは行わない（対象型 `Int32` / `Int64` の符号付き範囲に収まらないリテラルは静的エラーとし、最上位ビットを立てるビットパターン構築には `Int64.fromHiLo` 等を用いる）。`sheer fmt` は 16 進桁 `A-F` を大文字に正規化する。
> - **Unicode スカラーエスケープ（`\u{...}`）**: 通常文字列 `"..."` では `\u{1..6 桁の 16 進数}` による Unicode スカラー値エスケープをサポートする。サロゲート領域（`0xD800..0xDFFF`）および `0x10FFFF` 超の値は字句エラーとして拒否する。
> - **複数行文字列 `"""..."""`**: `@doc` / `@why` などの構造化ドキュメント記述に向けた raw 複数行文字列リテラルであり、エスケープ展開（`\u{...}` を含む）および `${...}` 補間を行わない（通常文字列 `"..."` のみがエスケープと `${var.field}` 補間をサポートする）。

### 2.4 意図的に存在しない構文・機能

Sheer は以下の構文・概念を言語仕様から明確に除外する。

- 散文コメント（`//`, `/* */`）
- `::` パス区切り（区切りは `.` に一本化）
- `unsafe`、生ポインタ、手動メモリ管理・アロケータ制御構文
- 組み込み `panics` 効果、`Host` 神オブジェクト、透過 `type` エイリアス
- 承認アノテーション（`@approved`）や別立ての証明ファイル・証明承認ロックファイル儀式（なお、`sheer.lock` は外部 `git` 依存が存在する場合にのみ必須となる条件付きの分散ソース固定ピンであり、証明・契約承認手続きとは明確に分離される）

### 2.5 区切り記号と Prelude

- **区切り記号は `.` のみ**: `Tier.Vip`、`List.new()`、`Clock.nowMillis()`、`std.time.clock.{Clock}`。
- **Prelude 型・コンストラクタ（暗黙インポート）**:
  `Unit`, `Bool`, `Int32`, `Int64`, `Float64`, `String`, `Bytes`, `Range<T>` (`a..<b`), `List<T>`, `Map<K, V>`, `MapEntry<K, V>`（`pub struct MapEntry<K, V> { pub key: K, pub value: V }`）, `Set<T>`, `Option<T>` (`Some`, `None`), `Result<T, E>` (`Ok`, `Err`), `Task<T>`。

---

## 3. 型システム・MVS・可変性・メソッド・日常構文

### 3.1 型定義（名目データ型 3 種のみ）

1. **`struct`（名目値レコード）**:
   ```sheer
   pub struct Order<T> {
       pub id: Int64,
       pub payload: T,
       internalMemo: String,
   }
   ```
   `pub` のないフィールドは定義モジュール外から非公開となる。
2. **`enum`（代数的直和型）**:
   ```sheer
   pub enum PaymentState {
       Pending,
       Authorized(Int32),
       Failed(String),
   }
   ```
3. **`type`（名目精錬ラップ型）**:
   ```sheer
   pub type DiscountPct(Int32) where value >= 0 && value <= 50
   ```
   透過エイリアスは存在しない。構築は自動生成される `DiscountPct.from(v) -> Result<DiscountPct, String>`、内部値の取り出しは `.value()` を用いる。

- **帰納的充足検査（Inductive Inhabitation Checking、`SHR-TYPE-UNINHABITED`）**:
  すべての再帰的な名目型（`struct` / `enum` / `type` / `actor` — `actor` の `state` フィールドおよび具象ジェネリックインスタンス化を含む）は、少なくとも 1 つの有限な基底値（ground value）を持たなければならない。空の `List<T>` / `Map<K, V>` / `Set<T>` / `Option<T>`（`None`）および関数型は有限な循環遮断子（grounded cycle-breaker）として機能する一方、有限基底値を持たない直接・相互再帰型はコンパイル時に **`SHR-TYPE-UNINHABITED`** で拒否する。

### 3.2 Managed Value Semantics（MVS）・等価性・非重複 `mut`

- **自動メモリ管理下の Copy-on-Write 値セマンティクス**:
  すべての `struct`、`enum`、`type`、`List<T>`、`Map<K, V>`、`Set<T>`、`String`、`Bytes` は独立した値セマンティクス（自動メモリ管理下の CoW）を持つ。共有参照による別名バグおよびデータ競合は構造的に発生しない。コレクション・スライスには `.slice(a..<b)` と `.compact()` を標準提供する。
- **`String` の有効 UTF-8 不変条件とホスト効果境界**:
  すべての Sheer `String` 値は有効な UTF-8 Unicode スカラー列であることを保証する。`String` を生成するすべてのホスト効果境界はこの不変条件を強制する（`Fs.readText`、`Stdio.readLine`、`Env.get` は不正な UTF-8 バイト列を `Err` として拒否し、HTTP リクエストのテキストフィールドおよび OS 失敗由来の `Err(String)` エラーメッセージは連続する不正バイト列を単一の U+FFFD へ正規化する。任意の生バイナリペイロードには `Bytes` および `Fs.readBytes` を用いる）。
- **構造的 `==` / `!=` と SMT 合同性の保持**:
  - `==` と `!=` は**上書き不可**とする（`Eq` と `Ord` はコンパイラ自動導出のみ。ユーザーによる `impl Eq` / `impl Ord` は禁止）。
  - `Map<K, V>` および `Set<T>` は決定的な挿入順イテレーション・**挿入順込みの構造的 `==`**・順序依存の構造的ハッシュ計算を保証する（SMT-LIB2 上での観測的合同性 $x == y \implies f(x) == f(y)$ を健全に維持するため）。同時に HashDoS 耐性のため、ランタイム実装は**プロセス起動ごとに暗号論的乱数で生成するハッシュシード**を必須とする（シードは内部ハッシュ表の配置のみに用い、イテレーション順や観測可能な等価性には影響しない）。順序を無視した内容一致比較には明示メソッド `Map.sameEntries(other)` / `Set.sameElements(other)` を用いる。
  - `Float64`（および `Float64` を推移的に含む型）は IEEE-754 の `==` / `!=` をサポートする（SMT へは論理 `=` ではなく成分ごとの `fp.eq` に変換）が、**`Eq` および `Ord` を満たさない**（`Map` のキーや `Set` の要素にできない）。
- **可変性キーワード `mut` の統一と構文的非重複**:
  - ローカル変数 `let mut x = 0`、仮引数 `mut x: T`、呼び出し実引数 `f(mut x)`（2 引数以上なら `f(a: mut x, b: 1)`）を `mut` 1 語で統一する。
  - `mut self` を受ける値メソッド呼び出しは、レシーバが可変プレースであることを要求し、呼び出し側の `mut` 記法は不要とする（`items.push(1)`）。
  - 1 回の呼び出し内の全 `mut` プレース（`mut self` レシーバ含む）は、変数またはフィールドパス（`x` や `x.f1.f2`）でなければならず、**同一呼び出し内の他の全引数プレースと構文的に非重複（接頭辞でも接尾辞でもない）**でなければならない（`swap(mut x, mut x)` や `f(mut a, a.b)` はコンパイルエラー）。
- **クロージャおよび `spawn` の不変値捕捉規則**:
  - クロージャと `spawn` ブロックは**不変束縛のみ**（`let` 変数、非 `mut` 引数、`for` ループ変数、`match` パターン変数）を値スナップショットとして捕捉できる。
  - `let mut` 変数の直接捕捉はコンパイルエラーとする。スナップショットが必要なら `let snap = x` で明示束縛し、共有可変状態が必要なら `actor` を用いる。

### 3.3 メソッド・関連関数・`impl` コヒーレンス

- **値メソッドと関連関数**:
  - 値メソッド: `self: T` または `mut self: T` を第 1 引数に取る関数（例: `pub fn applyDiscount(self: DiscountPct, amount: Int32) -> Int32`）。型 `T` の定義モジュール内でのみ宣言でき、`promo.applyDiscount(100)` として呼び出す。
  - 関連関数（`self` なし）: `TypeName.fnName` 形式で型 `TypeName` の定義モジュール内でのみ宣言する（例: `pub fn PgPool.connect(dsn: String) -> ...`、`pub fn List.withCapacity<T>(capacity: Int32) -> List<T>`）。
  - 値メソッドと関連関数は型ごとに単一のメンバー名前空間を共有する。
- **`impl` 構文とパッケージ孤児規則**:
  - 構文は `impl TraitOrEffect for Type { ... }`（`impl` ブロック内での `pub` は禁止）。
  - **コヒーレンス（孤児規則とグローバル一意性）**: `impl` は `TraitOrEffect` または `Type` のいずれかを定義する**パッケージ**（`sheer.toml` 単位）にのみ配置できる。外部パッケージはビルド全体を通じて正規パッケージ識別子 `<ns>` ごとに高々 1 インスタンスへ解決されるため（詳細は [spec/01_stdlib_and_layers.md](01_stdlib_and_layers.md) を参照）、`(TraitOrEffect, Type)` の組はビルド全体で高々 1 つに一意でなければならない（重複時は `SHR-IMPL-DUPLICATE`）。
- **`interface` の責務限定**:
  - `interface` は**純粋データ多相（`effects {}` 専用）**に限定する（例: `Eq`, `Ord`, `Codec<T>`）。
  - 副作用や依存注入を伴うポートはすべて `effect` を用いる。ジェネリック型境界（`<T: Codec>`）に指定できるのは `interface` のみとする。

### 3.4 日常構文・引数ラベル・文終端・制御・契約節

- **省略既定値**: `effects` 節の省略は純粋（`effects {}`）、戻り値型の省略は `-> Unit`（末尾 `return ()` 不要）。
- **セミコロン不要の改行終端規則**:
  文ブロック内では改行が文を終端する。ただし以下のいずれかに該当する場合は次行へ継続する。
  1. `(...)`、`[...]`、またはカンマ区切りの `{ ... }`（`struct` リテラル、`with` 束縛、`effects` 集合、`import` リスト、`match` アーム）の内側にある場合。
  2. 行末が二項・代入演算子、`,`、`:`、`=>`、または `{` で終わる場合。
  3. 次行が `.` または `else` で始まる場合。
  4. `while`、`for`、または宣言ヘッダの本体 `{` をまだ読み込んでいない状態で、次行がヘッダ節キーワード（`requires`, `ensures`, `invariant`, `decreases`, `effects`, `where`）または `{` で始まる場合。
- **呼び出し側引数ラベル（1 意味 1 構文）**:
  - 宣言関数・関連関数・値／アクターメソッド（`self` を除く `(...)` 内の明示引数個数）・`effect`/`interface` 操作・`actor` 構築（`ActorName(...)`）について:
    - **明示引数が 0〜1 個**: **常にラベルなし**（`Env.get("KEY")`、`StockLedger(100)`、`ledger.reserve(1)`、`List.withCapacity(10)`）。
    - **明示引数が 2 個以上**: **宣言順ですべてラベル必須**（`Http.listen(addr: ":8080", handler: h)`、`transfer(from: mut a, to: mut b, amount: 10)`）。
  - 第一級関数／クロージャ値（`op()`、`cmp(a, b)`）および `enum` バリアント構築（`Ok(v)`、`Pair(1, 2)`）は**常にラベルなし**。
  - `struct` 構築は `StructName { field1: v1, field2: v2 }` のみ（フィールド省略 `{ a, b }` は不採用）。
- **`.await` 規則**:
  後置 `.await` は、呼び出しの効果行に `suspends` が静的に含まれる場合（または `Task<T>` を待機する場合）に**必須**であり、それ以外の位置ではコンパイルエラーとする。
- **`return` と `?` の脱出境界**:
  - `return` および後置 `?` は、**最内の囲む `fn` またはクロージャ**から脱出する（`if`、`match`、`with`、`task scope` は透過）。
  - `spawn { ... }` 本体直下（ネストしたクロージャ外）での `return` および `?` は**コンパイルエラー**とする。子タスクは `Result<T, E>` をタスク戻り値として返し（`Task<Result<T, E>>`）、親スコープが `t.await?` で失敗を伝播する。
- **制御構文・リテラル・文法非曖昧化**:
  - `if cond { a } else { b }`、網羅的 `match expr { A | B => ..., C(x) => ... }`（OR パターン対応）、`while cond { ... }`、`for item in collection { ... }`（`for i in 0..<n` 含む）。`Map<K, V>` に対する `for entry in map { ... }` および有界量化子 `forall entry in map ...` / `exists entry in map ...` は、決定的な挿入順で `MapEntry<K, V>`（`entry.key`, `entry.value`）を列挙する。
  - 式ブロック（`if`/`match`/`with`/`task scope`/`spawn`）は末尾の式を値として返し、値を返す `fn` 本体は明示的な `return` を用いる。
  - **`if` / `while` / `for` / `match` ヘッダおよび契約節（`requires` / `ensures` / `invariant` / `decreases` / `where`）では裸の `struct` リテラルを禁止**する（必要な場合は `(Point { x: 1, y: 2 })` と括弧で囲むことで 100% LL(1) を保証する）。
  - 文専用の複合代入 `+=`, `-=`、リストリテラル `[1, 2, 3]`、識別子／フィールドパス限定の文字列補間 `"${var.field}"`、クロージャ引数型推論 `(x) => x > 1` をサポートする。
- **契約節の配置**:
  - `fn` および `actor` コンストラクタ／メソッドでは `(...)`（および `-> Ret`）の後、本体 `{` の前に `requires` / `ensures` を置く。`ensures` 内では文脈キーワード **`result`** が戻り値を参照する（`ensures` を持つ `fn` の引数名に `result` は使用不可）。
  - `while` / `for` ループでは `{` の直前に 0 個以上の `invariant` 節と任意の `decreases` 節を記述できる。
  - `actor` 状態不変条件 `invariant` は `actor` 本体内の `state` 宣言直後に配置する。
- **Prelude コア値演算（`v0.0.2`）**:
  純粋 Sheer で実装される標準ライブラリ（`std.*`）の土台として、以下の最小限の純粋値演算（すべて `effects {}`）を Prelude に提供する。通常の算術演算子 `+` / `-` / `*` は引き続きオーバーフロー時に必ずトラップする。
  - **明示的ラップ算術・数値変換**: `Int32` / `Int64` の `.wrappingAdd(other)` / `.wrappingSub(other)` / `.wrappingMul(other)` / `.toFloat64()`、`Int64` の `.mulHiU(other)`（符号なし 64×64 乗算の上位 64 ビット）・`Int64.fromInt32(v)`・`Int64.fromInt32Unsigned(v)`・`Int64.fromHiLo(hi:, lo:)`、`Int32` の `Int32.truncFrom(v)`・`Int32.tryFrom(v) -> Option<Int32>`。
  - **ビット演算（`Int32` / `Int64`）**: `.bitAnd(other)` / `.bitOr(other)` / `.bitXor(other)` / `.bitNot()` / `.shl(bits)` / `.shrU(bits)` / `.shrS(bits)` / `.rotl(bits)` / `.rotr(bits)`。シフト／ローテート量 `bits: Int32` は $0 \le \text{bits} < W$（$W \in \{32, 64\}$）を要求し、範囲外は **`SHR-TRAP-BOUNDS`** でトラップする。
  - **IEEE-754 `Float64` ビット変換・分類**: `.toBits() -> Int64` および `Float64.fromBits(bits) -> Float64` は、プラットフォーム・バックエンド間の決定性と合同性を保つため、**入出力双方で NaN を単一の正規 quiet NaN（`0x7FF8000000000000`）へ正規化**する。あわせて `.isNaN()` / `.isInfinite()` / `.isFinite()` を提供する。
  - **`String` プリミティブ**: 有効な UTF-8 Unicode スカラー列不変条件（§3.2 参照）のもとで、UTF-8 スカラー境界検査付き `.slice(range)`、`.byteAt(index) -> Int32` / `.getByte(index) -> Option<Int32>`、`.toBytes() -> Bytes`、`String.fromUtf8(bytes) -> Result<String, String>`、`.endsWith(suffix)`、`.indexOf(substr) -> Option<Int32>`、および非空区切り／検索パターンを要求する `.split(sep)` / `.replace(old:, new:)`（空の `sep` / `old` は **`SHR-TRAP-BOUNDS`** でトラップ）。
  - **`Bytes` プリミティブ**: `Bytes.new()`、`Bytes.withCapacity(capacity)`（上限 64 MiB）、`Bytes.fromList(items) -> Result<Bytes, String>`（各要素 `0..=255` を検証）、`.get(index) -> Option<Int32>`、`.byteAt(index) -> Int32`、`.push(byte)`（`mut self`）、`.append(other)`（`mut self`）、`.concat(other) -> Bytes`、`.isEmpty()`。
  - **`List<T>` / `Map<K, V>` / `Option<T>` / `Result<T, E>` プリミティブ**: `List` に `.pop() -> Option<T>` / `.append(other)` / `.concat(other)` / `.clear()`、`Map` に決定的な挿入順で返す `.keys() -> List<K>` / `.values() -> List<V>` / `.entries() -> List<MapEntry<K, V>>`、`Option` に `.isSome()` / `.isNone()` / `.unwrapOr(fallback)`、`Result` に `.isOk()` / `.isErr()` / `.ok() -> Option<T>` / `.err() -> Option<E>` / `.unwrapOr(fallback)`。

---

## 4. 継続なしスコープ付き効果（`effect` ＋ 統一 `with`）

### 4.1 組み込み効果・単一宣言の 2 モード利用・`effect` 型の許可位置

- **組み込み操作効果ラベル（2 種のみ）**:
  - **`suspends`**: 非同期中断／キャンセル点（呼び出しに `.await` 必須）。
  - **`stateful`**: 同期的な `actor` 状態遷移。
- **効果宣言（データ型引数 `<T>` 不可、コールバック操作用 `<effects E>` 可）**:
  ```sheer
  pub effect Db {
      fn beginTx() -> Result<Db, String>
          effects { suspends }
      fn commit() -> Result<Unit, String>
          effects { suspends }
      fn rollback() -> Result<Unit, String>
          effects { suspends }
      fn insertOrder(customer: String, amount: Int32, atMs: Int64) -> Result<Int64, String>
          requires amount >= 0
          effects { suspends }
  }
  ```
- **ハンドラ実装（`impl`）と背景効果解決**:
  - `impl Db for PgPool effects { Net } { ... }`（背景 `effects` 省略時は `{}`）。
  - `impl` メソッドのレシーバは不変 `self` のみ（`mut self` 禁止）、`pub` 禁止。
  - `impl` メソッドは非 `suspends` 効果操作へ `suspends` を追加できない。逆に非 `suspends`（または `@exclusive` アクター）メソッドで `suspends` 効果操作を充足することは許可される（$\varepsilon(m) \subseteq B \cup (\varepsilon_{\text{op}}(m) \cap \{\texttt{suspends}\})$）。
  - 背景効果 `B` は **`with` 束縛地点（Mode A）または引数渡し地点（Mode B）で静的に解決・捕捉**され、内側の呼び出し地点から動的にハイジャックされない。これにより `impl Db for LoggingDb effects { Db, Stdio }` のようなデコレータも外側の `Db` を安全に捕捉し無限再帰しない（なお派生ハンドルは `struct` フィールドに保持できないため、`beginTx()` 内部まで装飾したいデコレータは抽象派生ハンドルではなく具象ドライバ型 `PgTx` 等をラップする）。
  - Sheer で書かれた `impl` は効果操作の `requires`/`ensures` に対する行動部分型を L2 SMT ソルバ（既定 Z3）で検証し、ホスト境界実装には実行時 `ensures` 検証を必ず挿入する。
- **`effect` 名を型位置に書ける厳格な許可リスト（2 箇所のみ）**:
  `struct` / `enum` / `type` フィールド、`actor` 構築引数、`List<E>`、型境界 `<T: E>`、関数型 `fn(E) -> R`、一般の戻り値 `-> E` を含む他のすべての位置では `effect` 名を型として書くことを禁止する。
  1. **Mode B（複数インスタンス値引数 — 5% のケース）**: 名前付き `fn` の直接非 `mut` 引数（例: `fn migrate(src: Db, dst: Db)`）。`src.op(...)` の呼び出しや `with { Db: dst } { ... }` の束縛はアンビエント `Db` ではなく引数依存効果 **`uses(src)` / `uses(dst)`** を生成する（外側の `with { Db: DummyDb }` が本番 `pg1` の `{ Net }` を誤消去する事故を防ぐ）。`migrate(src: pg1, dst: pg2)` の呼び出し地点で `uses(src)` は `PgPool` の背景効果 `{ Net }` へ具体化される。
  2. **自己返却の派生・減衰操作（`effect E` 内部）**: `effect E` の操作は `E`、`Result<E, Err>`、または `Option<E>` を返せる（例: `Db.beginTx() -> Result<Db, String>`、`Http.restrictOrigin(origin: String) -> Http`）。
     - `impl E for T effects { B }` が返す具象値 `u: U` は `E` を実装し、$\varepsilon_{\text{impl}}(E, U) \subseteq B$ を満たさなければならない。
     - 取り出した派生ハンドル（`let tx = Db.beginTx().await?`）はローカル非 `mut` `let` 束縛にのみ保持でき、`tx.commit().await` による直接呼び出しまたは `with { E: tx } { ... }` 束縛に使用できる。
     - `tx` のレキシカルスコープ内では、`tx` の使用および `with { E: tx }` は **`uses(tx)`** を生成する（内側の `with { E: FakeE }` で誤消去されず、クロージャ捕捉や戻り値でのスコープ外流出も禁止）。`let tx = rhs` のスコープ退出時に `uses(tx)` は `rhs` のレシーバ来歴（アンビエント `E.op()` なら `{ E }`、`src.op()` なら `{ uses(src) }`）へ解決される。
- **Mode A（アンビエントスコープ呼び出し — 95% のケース）**:
  `Db.insertOrder(...)` のように効果名経由で呼び出すと、呼び出し元の `effects { ... }` に `Db`（および操作が `suspends` を持つなら `suspends`）が追加される。バケツリレーなしで依存を注入できる。

### 4.2 統一 `with` 式（1 意味 1 構文）

1 個の束縛でも複数束縛でも、単一の波括弧構文で記述する。

```sheer
with { Clock: FixedClock { nowMs: 1700000000000 } } {
    ...
}

with { Clock: fixedClock, Db: memDb } {
    ...
}
```

- `with` は値を返す式であり、ハード予約語 15 語の 1 つである（100% LL(1)）。
- 空束縛 `with {} { ... }` および同一効果キーの重複はコンパイルエラーとする。
- ハンドラ式はすべて**外側の環境で左から右へ評価**され（兄弟ハンドラは不可視）、一斉に束縛される。`with` 自体はハンドラの close／所有権破棄を行わない。
- **効果消去規則**（派生ハンドル $v$ については $\varepsilon_{\text{impl}}(E_i, \text{derived}(v)) = \{\texttt{uses}(v)\}$）:
  $$\varepsilon(\texttt{with } \{E_i: e_i\} \{ body \}) = \left(\bigcup_i \varepsilon(e_i)\right) \cup \left(\varepsilon(body) \setminus \{E_i\}\right) \cup \left(\bigcup_i \varepsilon_{\text{impl}}(E_i, \text{typeof}(e_i))\right)$$

### 4.3 クロージャ・効果行多相 `<effects E>`・証拠渡しモデル

- **具体効果は呼び出し側渡し**: `fn(A) -> B effects { Db, Clock }` の具体効果は呼び出し地点の環境から渡される。レキシカルに固定したい場合は `(x) => with { Db: shard1 } { Db.query(x) }` と明示し、`shard1` の真の背景効果がクロージャ型に残る。
- **共変効果部分型と `suspends` 非含有の行変数 `<effects E>`**:
  - $R_1 \subseteq R_2$ のとき、`fn(A) -> B effects { R1 }` は `fn(A) -> B effects { R2 }` の部分型となる（実行時はゼロコストのアダプタクロージャへ変換）。
  - 行変数 **`<effects E>` は `suspends` を含まない効果行のみ**に束縛される。非同期高階関数は `effects { suspends, E }` と明示し（本体で `op().await`）、同期高階関数は `effects { E }` と書く（本体で `op()`）。効果行 $R$ を持つクロージャを `effects { F, E }` へ渡すと $E = R \setminus (F \cup \{\texttt{suspends}\})$ に一意単一化されるため、純粋または同期クロージャも非同期高階関数へシームレスに渡せる。
- **証拠渡し（Evidence Passing）とコールバック Shim**:
  - ジェネリック関数 `withRetry<T, Err, effects E>` の行変数 `E` は、動的なグローバルテーブルやスレッドローカル状態を使わず、静的な不透明証拠引数として値渡し（パラメトリック・トンネリング）する（`E = {}` 時はゼロサイズ単位値）。
  - 操作レベル `<effects E>` を持つ効果操作（`Http.listen<effects E>` 等）は、ハンドラディスパッチ境界で行証拠引数を受け渡し、呼び出し地点で具体証拠型との変換アダプタを生成する（Stage 0 ブートストラップ実装での具体的表現は [spec/02_architecture_and_roadmap.md](02_architecture_and_roadmap.md) を参照）。

### 4.4 `main()` の標準ルート効果と `@test` の完全隔離

- `pub fn main()` が宣言した `effects { ... }` のうち、ランタイムがルートハンドラを自動供給するのは、階層標準ライブラリの**OS 境界効果**（`std.os.env.Env`, `std.os.io.Stdio`, `std.os.fs.Fs`, `std.os.net.Net`）と**時刻・乱数ポート**（`std.time.clock.Clock`, `std.random.Random`）のうち、**`main()` が明示宣言した部分集合のみ**とする（加えて組み込み `suspends`, `stateful`）。
- **`std.net.http.Http` は OS ルート効果ではなく `std.os.net.Net` 上に構築された高位標準パッケージ**であり、`main()` 内で `with { Http: HttpServer.default() } { ... }` として明示結線する。
- `main()` に未束縛の業務／サードパーティ効果（`Db`, `Http`, `Stripe` 等）が残った場合はコンパイルエラー（`SHR-CHK-MAIN-UNHANDLED`）となる。また `sheer run` / `sheer build` が実行エントリポイントとして受け付ける `pub fn main()` はルートパッケージ内のものに限られ、依存パッケージ内の `pub fn main()` を直接実行・ビルド対象とすることは禁止する（`SHR-RUN-DEP-MAIN`）。
- **`@test` 関数の既定効果は `effects { suspends, stateful }` のみ（OS・外部効果ゼロ）**。`Clock`、`Random`、`Env`、`Fs`、`Net`、`Http` 等をモックなしに `@test` 内で呼ぶことは型エラーで完全に遮断される。さらに非 `@test` コードからの `@test` 関数呼び出しおよび関数値参照は **`SHR-TEST-CALL`**、本番ファイル（`*.sheer`）からの `*_test.sheer` インポートは **`SHR-LAYER-TEST-IMPORT`** で静的に禁止する。

### 4.5 シャドーイング制御・減衰・`@sealed` セキュリティ

- **派生・減衰束縛（`@why` 不要）**: 外側 `E` から派生したハンドル（`let tx = Db.beginTx().await?; with { Db: tx } { ... }`）や、背景効果に `E` 自身を含むデコレータ（`LoggingDb` 等）による再束縛は `@why` なしで許可される。
- **盲目的シャドーイング（既定エラー）**: 外側と無関係なハンドラで同名の効果 `E` を上書きする束縛は既定でコンパイルエラーとし、明示的な `@why("...")` が付いた場合のみ許可する。
- **`@sealed pub effect Auth`**:
  - 本番ファイル（`*.sheer`）では、`Auth` 定義モジュール外での `impl Auth for T` および `Auth` の盲目的シャドーイング（`@why` 付き含む）を全面禁止する。
  - テスト専用ファイル（`*_test.sheer`、本番からインポート不可）ではモック `impl` および `with { Auth: ... }` を自由に記述できる。
  - 本番コードにおける `@sealed` 効果の `impl` 追加・変更は `sheer diff --fail-on-weaken` で **P0** として報告される。

### 4.6 組み込み `std.*` 来歴の偽装不能性と閉じた Host ABI v1 境界

- **偽装不能な組み込み `std.*` 来歴（Provenance）**:
  - 階層標準ライブラリ `std.*` の各モジュールは、コンパイラに組み込まれた偽装不能な来歴としてロードされる。ユーザーファイルまたは外部依存パッケージが `module std.*` を宣言すること（`SHR-RES-STD-RESERVED`）、および `[dependencies]` / `[overrides]` により `std` 名前空間を上書き・定義すること（`SHR-PKG-NAMESPACE`）はいずれもコンパイル時に拒否する。
- **本体なしホスト宣言の厳格な閉鎖境界**:
  - ユーザー定義の `effect` 操作および `interface` メソッドは通常のシグネチャ宣言として常に本体を持たない。これに対し、**本体を持たない Host ABI `fn`／`impl` メソッド宣言**（ホスト実装に直結する bodyless declaration）が許可されるのは、**コンパイラ組み込み `std.*` モジュール内部**における閉じた Host ABI v1 登録済みの以下のみとする:
    1. 閉じた Host ABI v1 に登録されたホスト実装 `impl` メソッド（例: `impl Http for HttpServer effects { Net }` の `listen`）
    2. 閉じた Host ABI v1 に登録された関連ホストコンストラクタ `fn`（例: `HttpServer.default()`）
  - 加えて、組み込み `std.*` における 6 つのルート効果（`Env`, `Stdio`, `Fs`, `Net`, `Clock`, `Random`）の操作宣言は、ランタイムが供給する閉じた Host ABI v1 の対応操作と 1 対 1 で対応づけられる（上位標準効果 `std.net.http.Http` の操作自体は通常の `effect` シグネチャであり、`HttpServer` のホスト `impl` を介して接続される）。
  - 通常のトップレベル `fn` および `actor` メソッドの本体省略は常に構文・意味エラーとし、ユーザーファイルまたは外部依存パッケージにおける本体なし `fn`／`impl` メソッド宣言は **`SHR-HOST-BODY-REQUIRED`** で静的に拒否する。また、組み込み `std.*` 内であっても閉じた Host ABI v1 に未登録の本体なしホスト宣言、あるいはルート効果操作の過不足は **`SHR-HOST-ABI-UNKNOWN`** で静的に拒否する。
  - ホスト境界の具体的なモジュール構成および閉じた Host ABI v1 の全 18 操作一覧は [spec/01_stdlib_and_layers.md](01_stdlib_and_layers.md) を参照。
- **Host ABI 操作の実行可能 `ensures` 契約と決定論的トラップ**:
  - 閉じた Host ABI 操作は、純粋（`effects {}`）かつ有界・実行可能な `ensures` 述語を宣言できる。述語内では当該操作の仮引数・`result`・定数のみを参照でき、`old(...)` や効果の呼び出しは禁止する（違反は **`SHR-HOST-CONTRACT-001`..`004`** で静的に拒否）。
  - 実行時にホスト実装またはユーザー `with` モックが Host ABI 操作の `ensures` を満たさなかった場合、すべての実行バックエンドは当該 `ensures` 契約節のソース位置（スパン）で決定的に **`SHR-TRAP-CONTRACT`** によりトラップする（本番ビルドでも省略しない）。
  - さらに、ユーザーが Sheer で記述したモック `impl`（`@test` 用モックを含む）については、効果操作が宣言する `ensures` に対する行動部分型を L2 検証器が **`VC-LSP-ENSURES`** として静的に検証する。

---

## 5. 構造化並行（`task scope` / `spawn`）と Leaf-Only `@exclusive` アクター

### 5.1 構造化並行（`task scope` / `spawn` / 非流出 `Task<T>`）

- **`spawn { ... }`**（常にブロック構文）は `task scope { ... }` 直下（ネストしたクロージャ外）でのみ許可され、**`Task<T>`** を返す。子タスクは親の有効な `with` ハンドラの不変スナップショットと子キャンセルトークンを継承し、`spawn { ... }` 内の全効果（および `suspends`）は囲む `task scope` へ伝播する。
- **`spawn { ... }` 直下の `return` / `?` 禁止**: 3.4 節の規則に従い、`spawn` 直下で `return` / `?` を使うとコンパイルエラーとなる。子タスクは `Task<Result<T, E>>` を返し、親側が `t.await?` でエラーを伝播する。
- **`t.await`**: `t: Task<T>` に対する `.await` は効果 `{ suspends }` を持ち、値 `T` を返す。
- **`Task<T>` の厳格な非流出規則**: `Task<T>` は `struct` / `enum` / `type` / `const` / `actor` / `effect` / `interface` 宣言および `fn` / クロージャのシグネチャに出現できない。動的並列ファンアウトのために `task scope` 内のローカル `List<Task<T>>` は許可するが、`Task<_>` を含む束縛を `task scope` 外で宣言すること、ネストした `task scope` を跨いで変更すること、クロージャで捕捉すること、`task scope` の戻り値として返すことはすべて静的に禁止する。
- **Join・キャンセル・Trap ライフサイクル**: `task scope { ... }` は式（効果 `effects { suspends, ... }`）として振る舞う。
  - **正常終了**: 未待機の全子タスクを join してからブロック値を返す。
  - **早期脱出（`?` / `return`）または Trap（本体または任意の子タスク）**: 即座にスコープのキャンセルトークンを発火し、全子タスクの終了を join で待ってから早期脱出または Trap を伝播する（囲む `with` スコープより長く生きる孤児タスクは構造的にゼロ）。

### 5.2 Leaf-Only `@exclusive` アクター（デッドロック・Poison ゼロ）

- **カプセル化状態とコンストラクタ不変条件**:
  - `actor Name(params...) requires ...` はモジュール非公開の可変 `state` フィールド群と `invariant` 節を所有し、構築時およびすべての `@exclusive` 遷移の前後で不変条件を検証する。
  - 不変なコンストラクタ引数とコンストラクタ `requires` の事実は、アクターハンドルを保持する呼び出し側でも不変事実として利用できる。
  - アクターメソッドの `requires` はメソッド引数と不変コンストラクタ引数のみ参照でき、可変 `state` フィールドの参照は禁止する（並行 TOCTOU 事前条件を防止）。
- **厳格な Leaf-Only `@exclusive` 規則（本体 `effects {}` のみ）**:
  - `@exclusive` は `actor` 宣言内、または `ActorType` 定義モジュール内の `impl E for ActorType` にのみ許可される。
  - `@exclusive` メソッド本体は**厳密に純粋（`effects {}`）**でなければならない。参照・操作できるのは `self` の `state` フィールド、不変コンストラクタ引数、メソッド引数、純粋（`effects {}`）なヘルパ関数のみとする（現在時刻や ID 等は引数で渡す）。
  - `@exclusive` メソッドの呼び出し（外部からの `ledger.reserve(1)`、非 `@exclusive` メソッドからの `self.reserve(1)`、または `impl E for ActorType effects { stateful }` 経由）は**同期呼び出し（`.await` 不要）**であり、効果 **`{ stateful }`** を生成する。
  - `@exclusive` 本体が `effects {}` に限定されるため、ロック保持中に `.await` I/O・他アクターの `@exclusive` 呼び出し・同一アクターへの再入がいずれも静的に起こりえない。これにより **ABBA デッドロックと再入バグをコンパイル時に根絶**し、すべての `@exclusive` 遷移を L3 組み込み有界明示状態モデル検査器（および任意の直接 TLA+ 出力）の閉モデルとして 100% 検証可能にする。
- **非 `@exclusive` アクターメソッド**:
  `state` フィールドへ直接アクセスできない。不変コンストラクタ引数、`self.<exclusiveMethod>(...)`（`stateful`）、外部効果（呼び出し側の `with` 束縛を受ける `Db`, `Clock`, `suspends` 等）を組み合わせて Saga や補償トランザクションを記述する。
- **正常 return 時のみの原子コミット（Poison ゼロ）**:
  ランタイム実装では、`@exclusive` メソッドは排他ロック下で `state` 構造体の $O(1)$ MVS CoW シャローコピーを操作し、**正常に return した瞬間のみ `state` へ原子コミット**する。実行時チェックで Trap しても未コミットの作業コピーを破棄してロックを解放するため、すべての `invariant` が無傷に保たれ、Poison 状態や再入 Trap 概念そのものが不要となる。

---

## 6. オプショナル汎用アーキテクチャレイヤー・分散パッケージ・仕様差分・形式検証・仕様抽出

### 6.1 オプショナル＆自由名の汎用アーキテクチャレイヤー（案 A）と分散パッケージ境界

Sheer はコンパイラ本体に特定の固定レイヤー名をハードコードせず、**`sheer.toml` におけるオプショナルかつ自由名の汎用アーキテクチャレイヤー（`[layers.<name>]`）**と、**中央レジストリなしの分散外部パッケージ管理（`[dependencies]` / `[overrides]` / 条件付き `sheer.lock`）**を採用する。完全なスキーマ、3 層／4 層レシピ、使用ベース強制規則、分散パッケージ仕様は [spec/01_stdlib_and_layers.md](01_stdlib_and_layers.md) を参照。

- **無レイヤーモード（既定・儀式ゼロ）**: `sheer.toml` に `[layers.<name>]` を記述しない場合、および `sheer.toml` を伴わない単一 `.sheer` ファイルでは、レイヤー制約を課さずに即座に記述できる。無レイヤー時であっても、効果行・`uses` 来歴・盲目的シャドーイング `@why`・`@sealed`・`main()` 未束縛効果検査・MVS・`Task<T>` 非流出・Leaf-Only `@exclusive`・契約検証・`@sensitive` 検査（`SHR-DOC-SENS-001`、`public_boundary = false` モード）・`@test` 隔離（`SHR-TEST-CALL` / `SHR-LAYER-TEST-IMPORT`）といった言語安全性不変条件はすべて常時有効である。
- **レイヤー構成モード（`[layers.<name>]`）**: アーキテクチャ境界を強制したいパッケージでは、`sheer.toml` に任意名の `[layers.<name>]` サブテーブル（`paths`、非推移的 DAG `depends_on`、`allow_std`、`allow_deps`、`allow_effects`、`allow_effect_decls`、`allow_actors`、`allow_main`、`public_boundary`）を宣言する。従来の 3 層構成（`domain` / `workflow` / `service`）や 4 層構成（`model` / `state` / `controller` / `view`）はいずれも `[layers.<name>]` のレシピとして表現できる。モジュールの所属レイヤーは `.sheer` 内の自己申告を禁止し、`sheer.toml` のみで一元決定する。
- **使用ベース（Use-Based）の強制**: レイヤー制約は `import` 文だけでなく、呼び出し先・関数値参照・構造体／アクターフィールド参照・`with` 束縛実装・式および関数型中の効果行・`uses(...)` 来歴・アクター型使用に対して構造的に強制される（`SHR-LAYER-VIOLATION`）。また各依存パッケージ自身に定義された `[layers.<name>]` および `public_boundary` も常に検証される。
- **分散外部パッケージ境界**: `[dependencies]`（相対 `path` XOR 固定 `git` タグ／40 桁 `rev`）とルート専用の `[overrides]` により中央レジストリなしで外部パッケージを構成する。各パッケージは正規パッケージ識別子 `ns = replace(name, "-", "_")` を持ち、ビルド全体で `<ns>` ごとに高々 1 インスタンス（`SHR-PKG-CONFLICT`）、かつ各パッケージは自身の直接依存エイリアス経由でのみ外部モジュールを参照できる（`SHR-PKG-VISIBILITY`）。

### 6.2 `sheer diff <old> <new> --fail-on-weaken`（VCS 非依存 1 画面仕様差分ゲート）

`@approved` 等の承認アノテーションや証明承認ロックファイル儀式を設けず、仕様変更監査を VCS 非依存の 2 パス比較 **`sheer diff [--fail-on-weaken] [--json] [--locked] <old> <new>`** に一本化する（Git 連携が必要な場合は排他的な任意オプション **`--git-base <ref> [<head-path>]`** により、`git archive` を用いず生 Git オブジェクト［`ls-tree` ＋ `cat-file --batch`］からベースコミットの木を直接読み出して比較する。ベース側 `sheer.lock` が参照する旧 `git` 依存の事前キャッシュ取得には **`sheer fetch --git-base <ref>`** を使用する）。

- **推移的契約弱化検出**: `requires` / `ensures` / `invariant` / `where` / `@idempotent` の実効契約差分（参照する純粋ヘルパおよび `const` を両側独立展開、引数は位置照合し 2 引数以上の名前変更は `P0`、型／効果行変数は位置アルファ正規化）を L2 SMT ソルバ（既定 Z3、`--solver` で cvc5 等へ切替可）で比較する。弱化を検出すると **具体的な反例入力（Witness Inputs）** を生成し、参照インタプリタによる**実機再実行ゲート**で再現性を確認する（未確認 `unconfirmed` Witness および `unknown`/タイムアウトも抑圧せず `P0` として報告する）。
- **P0（マージ遮断レベル）**:
  - `sheer.toml` の汎用 `[layers.<name>]` 定義変更、レイヤー構成の有効／無効切替、およびモジュールの所属レイヤー移動（`SHR-DIFF-P0-LAYERS`）
  - 外部依存の追加・**削除**・ソース／`rev`／コンテンツハッシュ／`[overrides]` 変更、およびパッケージ所有権移転（root ↔ 依存間・依存間でのモジュール所有権移動。移転先との実効契約・意味差分も継続比較）（`SHR-DIFF-P0-DEPS`）
  - 上記のパッケージレベル P0（`SHR-DIFF-P0-LAYERS` / `SHR-DIFF-P0-DEPS`）は、単一ファイル指定（`OnlyModules` フィルタ）であっても決して抑止されない
  - 公開関数・`actor`・`impl` の効果行拡大（`+Db`, `+Net`, `+stateful` 等）
  - `@sealed` 効果の本番 `impl`（およびロード済み非 `std` ソース全体にわたる推移的ヘルパ・`const`・型定義）の追加・変更
  - `pub` 関数／メソッドの `requires` 強化・`ensures` 弱化・`@idempotent` 削除、`actor` `invariant` 弱化
  - `effect` / `interface` 宣言の契約変更（`requires` 非同値・`ensures` 弱化）、`actor` コンストラクタ `requires` および `type ... where ...` の非同値変更（`<=>`）
  - 2 引数以上の公開関数・メソッドにおける引数ラベル名変更およびシグネチャ破壊（`pub struct` への `pub` フィールド追加、`pub const` の値変更、`pub effect` / `pub interface` への操作追加を含む）
  - `@test` 用モックの非テスト `with` への混入
- **P1（レビュー注意喚起レベル）**:
  - 本番 `with` ハンドラ結線グラフ（`HandlerWiringEdge`）の差分
  - 公開関数の効果行縮小（認可チェックや監査ログ呼び出しのサイレント脱落を検知）
  - 非純粋（効果行が空でない）新規 `pub` 関数の追加

### 6.3 `sheer check`・`sheer verify`（L2 増分 SMT-LIB2 ＋ L3 内蔵モデル検査）・`sheer doc` / `sheer spec`

- **検証集合 ＝ リンク集合（`LinkedModules`）とオフライン原則**:
  コンパイラおよび検証コマンド（`check` / `verify` / `build` / `run` / `test` / `doc` / `spec` / `diff`）はすべて完全オフラインで動作し（`--locked` で `sheer.lock` の厳密一致を要求可能）、ルートパッケージおよびそこから到達可能な依存モジュール集合 **`LinkedModules`** を、既定 `sheer verify`（L2）・参照インタプリタ・コード生成の 3 者で単一の正本として共有する。未到達の依存モジュールはリンクも初期化もされず、到達可能な依存モジュールの L2 契約・`const` 初期化子 AoRTE・`where`・`impl` 行動部分型は既定で完全証明される。
- **L2（単一外部 SMT ソルバ・増分 SMT-LIB2・fail-closed）**:
  TCB 最小化のため証明ロジックを二重化する本格的な内蔵ソルバは持たず、最小限の定数畳み込み以外は標準 SMT-LIB2 経由で**単一の外部 SMT ソルバ**（既定 `z3`、`--solver` / `--solver-path` で `cvc5` 等へ差し替え可能）へ 1 本化する。1 セッションのインクリメンタル実行（`(push)` / `(pop)`、VC ごとのタイムアウトおよび `(error ...)`・`stderr` 検出時の fail-closed 自動再起動）により、`LinkedModules` 全体（`--verify-all` 指定時は未到達依存モジュールも含む全体）に対して以下を検証する:
  - **`VC-VACUITY`**: 関数／メソッド `requires`、`effect`/`interface` の `requires`・`ensures`、`actor` コンストラクタ `requires`＋初期 `invariant`、`type ... where` の充足可能性。
  - **契約・AoRTE・不変条件・行動部分型**: `VC-REQUIRES`（関数値として渡される名前付き関数の事前条件検査を含む）、`VC-ENSURES`（`result` / `old(...)`）、ループ `invariant` 帰納と `decreases` 停止性、`VC-AORTE`（整数オーバーフロー・ゼロ除算・配列境界・`const` 初期化子・`where` 述語本体）、`actor` 初期化および `@exclusive` 不変条件保存（呼び出し側では並行 `@exclusive` 呼び出しごとに不変条件を満たす新鮮な `(s_pre, s_post)` スナップショットでモデル化）、`impl` の `effect` 契約に対する行動部分型（位置照合）。
  - **純粋契約ヘルパ展開と量化子制限**: 契約内で呼ばれる純粋ヘルパおよび `const` は本体定義でインライン展開し、再帰（`SHR-VERIFY-CONTRACT-RECURSION`）やループ（`SHR-VERIFY-CONTRACT-LOOP`）は fail-closed 拒否する。組み込み `std.*` モジュールの関数であっても、ループを含む関数をユーザー契約（`requires` / `ensures` / `invariant`）内から呼び出した場合は同様に **`SHR-VERIFY-CONTRACT-LOOP`** で fail-closed 拒否する。量化子（`forall` / `exists`）本体は純粋述語（`effects {}`）でなければならず、代入・`mut` 引数・`mut self` メソッド呼び出し・`return`・`?` の使用は意味解析（`internal/sir`、`SHR-CONTRACT-IMPURE`）で禁止する。ドメインのない量化子も fail-closed 拒否する（`SHR-VERIFY-UNBOUNDED-QUANTIFIER`）。
  - **`M1` コア値演算の L2 SMT エンコーディングと UTF-8 反例確認**:
    - 線形整数・文字列演算（`wrappingAdd` / `wrappingSub` / `bitNot` / 整数変換 / `Int64.fromHiLo` / `Int32.truncFrom` / `String.replace`）は、厳密な線形 `QF_LIA`（および文字列理論）制約としてエンコードする。
    - ビット演算・非線形ラップ乗算・IEEE-754 ビット変換（`.bitAnd` / `.bitOr` / `.bitXor` / `.shl` / `.shrU` / `.shrS` / `.rotl` / `.rotr` / `.wrappingMul` / `.mulHiU` / `Float64.toBits` / `Float64.fromBits`）は、`int2bv` や `fp.to_ieee_bv` による非健全性を排し、**ガード付き未解釈関数（UF）＋健全な値域公理**でエンコードする（シフト／ローテート範囲条件 `0 <= bits < W` も `VC-AORTE` として検証する）。
    - 文字列値を含む反例モデル（Witness）は、UTF-8 妥当性検証（有効な Unicode スカラー列であることの確認）を経た上で参照インタプリタにより実機再実行確認を行う。
  - **L2 静的証明の明示的境界**: 再帰関数の停止性およびコールスタック上限（`1024`、`SHR-TRAP-STACK-OVERFLOW`）、実行ステップ上限（`SHR-TRAP-STEP-LIMIT`）、キャンセル、ならびに単一呼び出しを跨ぐ `> MaxInt32` 物理メモリ確保超過は、実行時安全チェックとして強制される（L2 静的証明対象外）。具体的には、単一要素の追加である `List.push` および `Bytes.push` は複数回呼び出しによる `> MaxInt32` 長超過を実行時安全チェック（`SHR-TRAP-OVERFLOW`）へ委ねる一方、単一呼び出しで長さの取得または結合を行う `len()` / `append()` / `concat()` は `List` と `Bytes` の双方で一様に `<= MaxInt32` を `VC-AORTE` として静的検証する。`unknown`・タイムアウト・ソルバエラー・ソルバ未検出はいずれも常に失敗（fail-closed）とする。
- **組み込み標準ライブラリ検証（`sheer verify --verify-std`）と誠実な 4 段階マニフェストモデル**:
  - `sheer verify --verify-std` は、コンパイラ組み込み `std.*` 全モジュールを 1 対 1 対応の検証マニフェストと照合し（欠落・余剰エントリは fail-closed で拒否）、各モジュールの検証状態を以下の **4 段階** として誠実に報告する。いずれの段階でも、生成された全 VC に反証（refuted）・`unknown`・タイムアウト・エラー・縮退が 1 件でも含まれる場合は fail-closed で失敗とし、黙ってスキップすることや、`l2_algo_checked`・`l2_runtime_checked` など本体未証明のモジュールを `verified` と偽って報告することを厳禁する。
    1. **`l2_proved` → 結果 `verified`**: ホスト束縛が 0 件かつ 1 件以上の VC を持つ純粋 Sheer `std.*` モジュール（例: `std.math`）。すべての契約・AoRTE・`VC-VACUITY` が L2 外部 SMT ソルバにより完全証明された状態。
    2. **`l2_algo_checked` → 結果 `l2_algo_checked`**: 純粋 Sheer で実装された複雑なアルゴリズム・パーサ群（ホスト束縛 0 件・関数本体あり）向け。モジュール内の定数・精錬型・関数契約の AoRTE および非空虚性（`VC-VACUITY`・`implies` 前件＋後件の同時充足含む）を L2 で必須証明しつつ、独立オラクルおよび RFC テストベクタに対する差分検証を必須ゲートとする。宣言された契約は実行時にも毎回の呼び出しで `SHR-TRAP-CONTRACT` により強制される。報告ステータスは常に **`l2_algo_checked`** とし、本体未証明のモジュールを **`verified`** と報告しない。
    3. **`l2_runtime_checked` → 結果 `l2_runtime_checked`**: 1 件以上のホスト束縛を持つ Host ABI `std.*` モジュール（`std.os.{env,io,fs,net}`, `std.time.clock`, `std.random`, `std.net.http`）。宣言されたすべての契約に対して契約本体の AoRTE および **`VC-VACUITY`** 検証を必須強制し（契約付き Host ABI 操作で `VC-VACUITY` が欠落した場合は fail-closed）、ホスト実装側の事後条件は実行時 `SHR-TRAP-CONTRACT` により強制される。決して `verified` としては報告しない。
    4. **`no_obligations` → 結果 `no_obligations`**: 将来の純粋実装のために予約された空の名前空間プレースホルダ（該当モジュールがない場合は 0 件）。ホスト束縛 0 件・関数本体 0 件・契約 0 件・VC 0 件であることを確認して明示報告する。
  - **検証レベル依存単調性（`SHR-STD-MANIFEST-004`）**: `l2_proved` モジュールは `l2_algo_checked` または `l2_runtime_checked` モジュールに依存（インポート／呼び出し）してはならず、`verified` 報告が本体未証明の契約に依拠することを防ぐため、違反は **`SHR-STD-MANIFEST-004`** で fail-closed 拒否する。
  - **ユーザー検証における標準ライブラリ信頼境界の明示開示（`trustedStdContracts`）**: ユーザープログラムに対する `sheer verify` が、`l2_algo_checked` または `l2_runtime_checked` に分類される `std.*` モジュールの `ensures` 事後条件を仮定した場合（これらの契約は実行時にも毎回の呼び出しで `SHR-TRAP-CONTRACT` により強制される）、検証レポートは信頼境界を隠蔽せず、仮定した標準ライブラリ契約の一覧を **`trustedStdContracts`** として明示的に開示する。なお、ループを含む `std.*` 関数をユーザー契約（`requires` / `ensures` / `invariant`）内から呼び出した場合は、常に **`SHR-VERIFY-CONTRACT-LOOP`** で fail-closed 拒否する。
  - `--verify-std` は組み込み標準ライブラリ検証の専用モードであり、位置引数ターゲット・`--verify-all`・`--verify-deps`・`--include-tests`・`--locked`・`--emit-tla`・L3 関連オプションとの併用はエラー（終了コード `2`）とする。
- **L3（組み込み有界明示状態モデル検査 ＋ 任意 TLA+ 出力）**:
  Quint (TLC) / Node.js / JVM への必須外部依存を排し、`effects {}` な **`@exclusive` アクター遷移のみ**を Sheer 内蔵の有界明示状態モデル検査器が **参照インタプリタと同一の意味論**で探索する（アクション `requires` は本体実行前に分離評価し、本体内ヘルパの契約違反とアクション無効化を混同しない）。既定ではルートパッケージのアクターを探索し、到達可能な依存パッケージ由来のアクターは黙って合格扱いにせず **`l3_skipped_dependency`** として明示報告する（依存アクターも探索する場合は **`--verify-deps`**、未到達含む全モジュール検証には **`--verify-all`**、L3 のスキップまたは縮退が残存した場合に fail-closed とするには **`--l3-strict`** を指定する）。非 `@exclusive` オーケストレーション・非有界な外部効果ドメイン・非有界引数ドメイン・状態上限・ステップ上限・キャンセル・未対応アクター形状は黙って切り詰めず、`degraded_to_l2_unbounded_effect_domain` / `degraded_to_l2_non_exclusive_orchestration` / `degraded_to_l2_unbounded_domain` / `degraded_to_l2_bound_cap` / `degraded_to_l2_step_limit` / `degraded_to_l2_cancelled` / `degraded_to_l2_unsupported_actor_shape` として正直に報告する。高度な時相論理検証のために外部モデル検査器を併用したい場合は、任意オプション **`sheer verify --emit-tla <dir>`** により（Quint 経由の再変換を避けて）非規範的な TLA+（`.tla` / `.cfg`）を直接出力できる。
- **`sheer check` での `@sensitive` 公開境界常時強制と `sheer doc` / `sheer spec`**:
  - `@sensitive` が付与された型・フィールド（`type` ラッパー内部型・全ジェネリック型引数・非公開フィールド・関数型／コールバックコンテナの変性・関数内ローカルフロー非依存の `.value()`／機密フィールド返却・`mut` 引数書き戻しを含む）の公開境界漏洩検査（**`SHR-DOC-SENS-001`**）は、`sheer doc` / `sheer spec` に留まらず意味解析フェーズ（`sheer check` / `sheer verify` / `sheer build` / `sheer run` / `sheer test`）で常時強制する。
  - レイヤー定義で **`public_boundary = true`** が指定された層では、`pub` 関数・メソッド・`pub actor` コンストラクタの入力・出力双方で `@sensitive` を含む型を全面禁止する（コンストラクタ例外なし）。`public_boundary = false` の層および無レイヤーモードでは、外向き漏洩・非 `@sensitive` 公開フィールド・コールバック・汚染解析を引き続き遮断しつつ、同一モジュール関連コンストラクタによる `S` / `Option<S>` / `Result<S, E>` の返却を例外許可する。依存パッケージ自身に対しても、そのパッケージの `public_boundary` に基づく検査を常に適用する。
  - `sheer doc` / `sheer spec`（`--include-deps` 対応）は、`@doc`・`@why`・型定義・契約・効果グラフ・レイヤー構成・依存メタデータから、プロトコルに依存しない **Markdown API/仕様ドキュメント** と構造化 **`SpecGraph` JSON（`sheer.specgraph/v2`）** を出力する。公開契約式内の `@sensitive` フィールド参照／`.value()` は `SpecGraph` / Markdown 出力時に伏字化（`<redacted: @sensitive>`）する。OpenAPI 3.1・AsyncAPI・GraphQL 等の特定プロトコル成果物は、`SpecGraph` JSON を入力とする外部エコシステムツール（例: `sheer-openapi`）として分離する。

---

## 7. エンドツーエンド代表サンプル

```sheer
module app.order_service

import std.time.clock.{Clock}
import std.os.env.{Env}
import std.os.net.{Net}
import std.net.http.{Http, HttpRequest, HttpResponse, HttpServer}
import ext.postgres.{PgPool}

@doc("0-50% discount rate capped by company policy.")
pub type DiscountPct(Int32) where value >= 0 && value <= 50

pub fn applyDiscount(self: DiscountPct, amount: Int32) -> Int32
    requires amount >= 0 && amount <= 1000000
    ensures result >= 0 && result <= amount
{
    return amount - (amount * self.value()) / 100
}

pub effect Db {
    fn insertOrder(customer: String, amount: Int32, atMs: Int64) -> Result<Int64, String>
        requires amount >= 0
        effects { suspends }
}

impl Db for PgPool
    effects { Net }
{
    fn insertOrder(self, customer: String, amount: Int32, atMs: Int64) -> Result<Int64, String>
        effects { Net, suspends }
    {
        return self.queryScalarInt64(
            sql: "INSERT INTO orders (customer, amount, created_at_ms) VALUES ($1, $2, $3) RETURNING id",
            arg1: customer,
            arg2: amount,
            arg3: atMs,
        ).await
    }
}

pub actor StockLedger(capacity: Int32)
    requires capacity >= 1 && capacity <= 1000
{
    state available: Int32 = capacity
    state reserved: Int32 = 0

    invariant self.available >= 0 && self.reserved >= 0
    invariant self.available + self.reserved == capacity

    @exclusive
    pub fn reserve(self, qty: Int32) -> Result<Int32, String>
        requires qty >= 1 && qty <= capacity
        ensures match result {
            Ok(rem) => rem == self.available && self.reserved == old(self.reserved) + qty,
            Err(_) => self.available == old(self.available) && self.reserved == old(self.reserved),
        }
    {
        if qty > self.available {
            return Err("insufficient")
        }
        self.available -= qty
        self.reserved += qty
        return Ok(self.available)
    }

    @exclusive
    pub fn release(self, qty: Int32)
        requires qty >= 1 && qty <= capacity
    {
        if qty <= self.reserved {
            self.reserved -= qty
            self.available += qty
        }
    }
}

pub fn handleCreateOrder(ledger: StockLedger, promo: DiscountPct, req: HttpRequest) -> HttpResponse
    effects { Clock, Db, stateful, suspends }
{
    return match ledger.reserve(1) {
        Err(reason) => HttpResponse { status: 409, contentType: "application/json", body: "{\"error\":\"${reason}\"}" },
        Ok(_) => {
            let now = Clock.nowMillis()
            let price = promo.applyDiscount(100)
            match Db.insertOrder(customer: req.body, amount: price, atMs: now).await {
                Ok(id) => HttpResponse { status: 201, contentType: "application/json", body: "{\"id\":${id}}" },
                Err(reason) => {
                    ledger.release(1)
                    HttpResponse { status: 503, contentType: "application/json", body: "{\"error\":\"${reason}\"}" }
                },
            }
        },
    }
}

pub fn main() -> Result<Unit, String>
    effects { Clock, Env, Net, stateful, suspends }
{
    let dsn = Env.get("DATABASE_URL")?
    let pg = PgPool.connect(dsn).await?
    let promo = DiscountPct.from(10)?
    let ledger = StockLedger(100)
    with {
        Db: pg,
        Http: HttpServer.default(),
    } {
        return Http.listen(
            addr: ":8080",
            handler: (req) => handleCreateOrder(ledger: ledger, promo: promo, req: req).await,
        ).await
    }
}
```
