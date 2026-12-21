# Sheer 階層標準ライブラリ & 3 層アーキテクチャ仕様

> 本書は、Sheer の階層標準ライブラリ（`std.*`）名前空間設計、例外ルールゼロの 3 層依存マトリクス（`domain < workflow < service`）、`sheer.toml` の `[layers]` スキーマ、および言語コアと業務ドメインパッケージの境界を定義する。

---

## 1. 階層標準ライブラリ（`std.*`）設計方針

Sheer はフラットな標準ライブラリ配置（例: OS・時刻・HTTP を単一の `std.os` に混在させる構成）を採用せず、**Java 等にならった明確な階層名前空間**で責務と副作用レベルを分離する。

この階層構造により、**「どの名前空間がどのレイヤーからインポート可能か」を例外ルールゼロの接頭辞規則だけで表現**できる。

### 1.1 標準パッケージ階層一覧

| 階層区分 | 名前空間 | 主な提供要素 | 副作用の性質 | 許可レイヤー下限 |
|---|---|---|---|---|
| **純粋ユーティリティ** | `std.text.*` | 文字列操作・正規化・フォーマット補助 | 純粋（`effects {}`） | `domain` |
| **純粋ユーティリティ** | `std.collections.*` | `List` / `Map` / `Set` 拡張アルゴリズム・ソート・検索 | 純粋（`effects {}`） | `domain` |
| **純粋ユーティリティ** | `std.encoding.*` | JSON・Base64・Hex・UTF-8 エンコード／デコード | 純粋（`effects {}`） | `domain` |
| **決定論モック可能ポート** | `std.time.clock` | `Clock` 効果（現在時刻取得等） | スコープ付き効果（テスト時は固定値モック可） | `workflow` |
| **決定論モック可能ポート** | `std.random` | `Random` 効果（乱数・トークン生成等） | スコープ付き効果（テスト時はシード固定可） | `workflow` |
| **OS 境界ルート効果** | `std.os.env` | `Env` 効果（環境変数参照） | OS ルート効果（`main()` 宣言分のみ供給） | `service` |
| **OS 境界ルート効果** | `std.os.io` | `Stdio` 効果（標準入出力・標準エラー出力） | OS ルート効果（`main()` 宣言分のみ供給） | `service` |
| **OS 境界ルート効果** | `std.os.fs` | `Fs` 効果（ファイルシステム操作） | OS ルート効果（`main()` 宣言分のみ供給） | `service` |
| **OS 境界ルート効果** | `std.os.net` | `Net` 効果（TCP / TLS 等の低位ネットワーク I/O） | OS ルート効果（`main()` 宣言分のみ供給） | `service` |
| **高位プロトコル標準パッケージ** | `std.net.http` | `Http` 効果、`HttpRequest`、`HttpResponse`、`HttpServer` | `std.os.net.Net` 上に構築された標準アダプタ（`main()` で `with { Http: HttpServer.default() }` 結線） | `service` |

### 1.2 `std.os.*` と `std.net.http` の分離理由

- `std.os.{env, io, fs, net}` は OS カーネル境界に直接接する最小ルート効果群であり、ランタイムは `pub fn main()` が `effects { ... }` に明示宣言したルート効果（および `std.time.clock.Clock` / `std.random.Random`）のみを供給する。
- 一方、`std.net.http` は `std.os.net.Net` を背景効果として実装された上位プロトコル標準パッケージである。`Http` を `std.os` から分離することで、プロトコル実装の差し替え・ミドルウェア装飾・テスト用インメモリハンドラ結線が一貫した `with { Http: ... }` モデルに収まり、OS ルート効果集合の肥大化を防ぐ。

---

## 2. 3 層アーキテクチャと依存マトリクス（例外ルールゼロ）

Sheer の標準 3 層鎖は厳格な全順序 **`domain < workflow < service`** をなす。各モジュールは必ず 1 つのレイヤーに所属し、**同一または下位レイヤーのモジュールのみ**をインポートできる。

### 2.1 レイヤー別許可マトリクス

| 機能 / インポート対象 | `domain` | `workflow` | `service` |
|---|:---:|:---:|:---:|
| `struct` / `enum` / `type ... where ...` / `interface` / 純粋 `fn` (`effects {}`) | 許可 | 許可 | 許可 |
| `domain` レイヤー内モジュールのインポート | 許可 | 許可 | 許可 |
| `std.text.*`, `std.collections.*`, `std.encoding.*` | 許可 | 許可 | 許可 |
| 純粋 Sheer ドメインパッケージ（`Money`, `Decimal`, `Timestamp` 等） | 許可 | 許可 | 許可 |
| `workflow` レイヤー内モジュールのインポート | 禁止 | 許可 | 許可 |
| 業務 `effect` 宣言、`actor`、`@exclusive`、`stateful` | 禁止 | 許可 | 許可 |
| `suspends`、`.await`、`task scope` / `spawn` | 禁止 | 許可 | 許可 |
| 業務効果・ポート効果に対する `with` 束縛 | 禁止 | 許可 | 許可 |
| `std.time.clock` (`Clock`), `std.random` (`Random`) | 禁止 | 許可 | 許可 |
| `service` レイヤー内モジュールのインポート | 禁止 | 禁止 | 許可 |
| `std.os.env`, `std.os.io`, `std.os.fs`, `std.os.net` | 禁止 | 禁止 | 許可 |
| `std.net.http` (`Http`, `HttpServer` 等) | 禁止 | 禁止 | 許可 |
| 外部インフラドライバ（`ext.*`）およびアダプタ `impl`（例: `impl Db for PgPool effects { Net }`） | 禁止 | 禁止 | 許可 |
| 本番 `with` 結線・`pub fn main()` | 禁止 | 禁止 | 許可 |

> [!NOTE]
> 上記マトリクスは名前空間単位で完全に閉じるため、特定の型だけ例外的に許可・禁止する特別ルールは存在しない。レイヤー違反はコンパイルエラー（`SHR-LAYER-VIOLATION`）となる。

### 2.2 `@test` ファイル（`*_test.sheer`）のレイヤーと隔離規則

- `*_test.sheer` は対応する対象モジュールと同等以上の権限でモック `impl` および `with` を記述できるが、**本番ファイル（`*.sheer`）から `*_test.sheer` をインポートすることは禁止**される。
- `@test` 関数の既定効果は **`effects { suspends, stateful }`** であり、たとえ `service` 層のテストであっても、明示的な `with { ... }` モックなしに `std.os.*`・`std.time.clock.Clock`・`std.random.Random` を呼び出すことはできない。

---

## 3. `sheer.toml` の `[layers]` スキーマ

モジュールのレイヤー所属はソースコード内のアノテーションによる自己申告を禁止し、パッケージルートの **`sheer.toml`** で一元管理する。

### 3.1 マニフェスト例

```toml
[package]
name = "acme-order-api"
version = "0.1.0"
edition = "2026"

[layers]
domain = ["src/domain/**"]
workflow = ["src/workflow/**"]
service = ["src/service/**"]
```

### 3.2 スキーマ・検証ルール

1. **既定マッピング**: `[layers]` 内の各キーが省略された場合、それぞれ `src/domain/**`、`src/workflow/**`、`src/service/**` が既定値となる。
2. **網羅性と一意性**: パッケージ内のすべての本番 `.sheer` ファイルは、`domain`・`workflow`・`service` のいずれか **ちょうど 1 つ** の glob パターンに一致しなければならない（未分類または複数一致はマニフェストエラー `SHR-MANIFEST-LAYER`）。
3. **PR 監査での P0 保護**: `sheer.toml` の `[layers]` に対するいかなる変更（パターン追加・削除・境界移動）も、`sheer diff --fail-on-weaken` において **P0（最優先監査対象）** として検出される。これにより、`domain` ファイルを黙って `service` へ移して制約を回避する抜け道を防ぐ。
4. **コヒーレンス（パッケージ単位の孤児規則）**: `impl TraitOrEffect for Type` の正当性判定は `sheer.toml` で定義されるパッケージを単位として行われる。

---

## 4. 最小言語コアと業務ドメインパッケージの境界

Sheer は言語コア（コンパイラ・Prelude）を最小限の汎用プリミティブに保ち、業務ドメイン固有のデータ型や外部プロトコル変換器をコンパイラ組み込みにしない。

### 4.1 言語コア（Prelude）に留めるもの

- プリミティブ値型: `Unit`, `Bool`, `Int32`, `Int64`, `Float64`, `String`, `Bytes`
- 汎用コレクション・代数型: `Range<T>`, `List<T>`, `Map<K, V>`, `Set<T>`, `Option<T>`, `Result<T, E>`, `Task<T>`
- 構造的等価性／順序導出（`Eq`, `Ord`）および精錬ラップ型 `type Name(Inner) where ...`

### 4.2 純粋 Sheer パッケージとして提供するもの

以下の業務ドメイン型は、`struct` / `type ... where ...` / `@sensitive` / 契約節（`requires` / `ensures`）を用いて**100% 純粋 Sheer（`effects {}`、`domain` レイヤー利用可能）**で実装される標準／拡張パッケージとして提供する。

| パッケージ／型 | 表現方法（純粋 Sheer） | コア組み込みにしない理由 |
|---|---|---|
| `Money` / `Currency` | `struct` + 通貨一致 `requires` + 整数最小単位演算 | 丸め規則・通貨コード体系・為替要件は業務領域ごとに異なるため |
| `Decimal` | 固定小数点 `struct` + オーバーフロー安全な純粋算術 | 精度・丸めモードをライブラリ側で明示選択できるようにするため |
| `Timestamp` / `Duration` | `Int64` ベースの名目 `type` / `struct` + 範囲 `where` | 時刻「値」の純粋計算（`domain` 可）と時刻「取得」効果 `std.time.clock.Clock`（`workflow`+）を明確に分離するため |
| `Uuid` | `Bytes` / `String` 精錬型 + `std.random.Random` 連携生成関数 | 生成効果（`workflow`+）と値表現・検証（`domain` 可）を分離するため |
| `Secret<T, S>` | `@sensitive` 付き名目ラップ型 + 明示アンラップ境界 | ログ・API レスポンス漏洩防止規則（`SHR-DOC-SENS-001`）を汎用属性 `@sensitive` の合成として一貫実現するため |

### 4.3 外部エコシステムツールに分離するもの

- **プロトコル特化仕様生成器**（例: `sheer-openapi` による OpenAPI 3.1 出力、`sheer-asyncapi` による AsyncAPI 出力、`sheer-graphql` による GraphQL スキーマ出力）はコンパイラ本体に含めず、言語コアの `sheer doc` / `sheer spec` が出力する **プロトコル中立な `SpecGraph` JSON** を消費する独立ツールとして提供する。
- **DB・メッセージング・クラウドドライバ**（例: `ext.postgres`、`ext.redis`、`ext.kafka`）は `std.os.net.Net` 等の標準効果上に構築された外部パッケージとして提供し、`service` レイヤーでのみ業務 `effect` に結線する。
