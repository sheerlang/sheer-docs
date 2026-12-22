# Sheer 階層標準ライブラリ・オプショナル汎用アーキテクチャレイヤー・分散外部パッケージ仕様

> バージョン: **`v0.0.3`（`M2` 組み込み `std.*` ローダ＆閉じた Host ABI v1 ＋ `M3-A`／`M3-B` 純粋 `std.*` 23 モジュール拡充反映）**
> 本書は、Sheer の階層標準ライブラリ（`std.*`）名前空間設計、オプショナルかつ自由名の汎用アーキテクチャレイヤー仕様（案 A、`sheer.toml` `[layers.<name>]`）、中央レジストリなしの分散外部パッケージ管理仕様（`[dependencies]` / `[overrides]` / 条件付き `sheer.lock`）、および最小言語コアと純粋 Sheer パッケージ・外部ツールの境界を定義する。
> 本仕様は完全にバックエンド非依存であり、特定のホスト言語・ツールチェインを前提としない。

---

## 1. 階層標準ライブラリ（`std.*`）設計方針

Sheer はフラットな標準ライブラリ配置（例: OS・時刻・HTTP を単一の `std.os` に混在させる構成）を採用せず、**責務と副作用レベルを明確に分離した階層名前空間**を提供する。

この階層構造により、任意の `[layers.<name>]` 定義において「どの標準名前空間・効果をどの層へ許可するか」を例外ルールゼロの接頭辞・完全一致パターン（`std.math`、`std.text.*`、`std.time.clock.*`、`std.os.*` 等）だけで表現できる。

### 1.1 標準パッケージ階層一覧（組み込み全 30 モジュール）

`v0.0.3`（`M3-B` 完了時点）の組み込み標準ライブラリは全 **30 モジュール**で構成され、4 段階の検証マニフェスト（`l2_proved` **5** モジュール・`l2_algo_checked` **18** モジュール・`l2_runtime_checked` **7** モジュール・`no_obligations` **0** モジュール）により各モジュールの検証境界を誠実に管理する。プリミティブ値の書式化・解析は `std.text.conv`、文字列操作は `std.text`、構造化データ符号化は `std.encoding.{json, toml, csv}` に責務分離している（`M2` の予約空プレースホルダ `std.encoding` は `std.encoding.{binary, utf8, hex, base64, json, toml, csv}` へ発展的に置換・廃止済み）。

| 階層区分 | モジュール | 主な提供要素 | 副作用 / 検証区分 |
|---|---|---|---|
| **純粋ユーティリティ** | `std.math` | `Int32`/`Int64` の `min`/`max`/`clamp`/`abs`/`sign`、`absDiffInt32`、`checkedAbsDiffInt64`、`checkedAdd`/`checkedSub`/`checkedMul`、ユークリッド除算・剰余（`divEuclid`/`remEuclid`）、`gcdInt32`/`gcdInt64`、`checkedPowInt64`、IEEE-754 `Float64` の `absFloat64`/`minFloat64`/`maxFloat64`/`clampFloat64`（全 29 関数） | 純粋（`effects {}`、`l2_proved`） |
| **純粋ユーティリティ** | `std.time.duration` | `Duration` 値型・定数群（`MILLIS_PER_*`, `MAX_*`/`MIN_*`）、生成（`zero`/`fromMillis`/`fromSecs`/`fromMinutes`/`fromHours` および `checkedFrom*`）、正確なアクセサ（`asMillis`/`asSecsTrunc`）、符号判定・`checkedAbs`・加減算（通常/`checked`/`saturating`）・`cmp` | 純粋（`effects {}`、`l2_proved`） |
| **純粋ユーティリティ** | `std.time.instant` | エポックミリ秒時刻値 `Instant`（`std.time.duration` のみに依存し `Clock` 効果から独立）：`fromEpochMillis`/`epochMillis`、`add`/`sub`/`diff`、`checkedAdd`/`checkedSub`/`checkedDiff`、`isBefore`/`isAfter`/`cmp` | 純粋（`effects {}`、`l2_proved`） |
| **純粋ユーティリティ** | `std.encoding.binary` | 固定幅 Big-Endian / Little-Endian バイナリ読み書き（`readUInt16BE/LE`, `readInt32BE/LE`, `readInt64BE/LE`, `encode*`, `append*`, `writeInt32BE/LE`, `writeInt64BE/LE`） | 純粋（`effects {}`、`l2_proved`） |
| **純粋ユーティリティ** | `std.testing` | `Result` を返す純粋アサーション補助（`fail`, `assertTrue`, `assertFalse`, `assertEq`, `assertNe`, `assertFloatBits`, `assertOk`, `assertErr`, `assertSome`, `assertNone`）。非制約ジェネリック型は `match` ベース契約で検証し文字列補間のみ使用 | 純粋（`effects {}`、`l2_proved`） |
| **純粋アルゴリズム** | `std.text` | ASCII バイト述語群、`StringPair`、`join`、`repeat`（64 MiB 積上限付き）、`padLeft`/`padRight`、`trimStart`/`trimEnd`/`trimPrefix`/`trimSuffix`、`toUpperAscii`/`toLowerAscii`/`eqIgnoreAsciiCase`、`lines`、`splitOnce`、`lastIndexOf`、`countOccurrences` | 純粋（`effects {}`、`l2_algo_checked`） |
| **純粋アルゴリズム** | `std.text.conv` | プリミティブ値の書式化・解析：`formatBool`/`parseBool`、`formatInt32`/`formatInt64`（10 進および任意基数 `Radix`）、`parseInt32`/`parseInt64`（同）、純粋 Sheer `BigUInt`（基数 $2^{28}$）による IEEE-754 `Float64` 最短往復書式化 `formatFloat64` および厳密 10 進解析 `parseFloat64` | 純粋（`effects {}`、`l2_algo_checked`） |
| **純粋アルゴリズム** | `std.collections` | `Pair<A, B>`、`SearchResult`、2 スタック償却 $O(1)$ `Deque<T>`（オーバーフローしない `Int64` 戻り値の `len` 付き）、`reverse`、反復安定マージソート（`sort`, `sortInt32/64/String`, 効果多相 `sortBy<T, effects E>`）、`isSorted`、最左二分探索（`binarySearch*`）、`dedup`/`dedupConsecutive`/`dedupBy`、`chunk`、`zip`、効果多相コンビネータ（`map`/`filter`/`fold`/`any`/`all`） | 純粋／効果多相（`l2_algo_checked`） |
| **純粋アルゴリズム** | `std.path` | 字句的な POSIX スラッシュ正規化パス操作（`normalizeSlashes`, `isAbs`, `splitSegments`, `clean`, `join`, `joinAll`, `dir`, `base`, `ext`, `stem`, `hasTraversal`） | 純粋（`effects {}`、`l2_algo_checked`） |
| **純粋アルゴリズム** | `std.encoding.utf8` | 厳格な RFC 3629 UTF-8 スカラー符号化・復号（`REPLACEMENT_SCALAR`, `MAX_SCALAR`, `Utf8Scalar`, `isValidScalar`, `scalarByteLen`, オーバーフロー安全な境界契約付き `decodeScalarAt`, `isValid`, `encodeScalar`, `decodeScalars`, `encodeScalars`, `scalarCount`）および最大部分列 U+FFFD 置換復号 `decodeLossy` | 純粋（`effects {}`、`l2_algo_checked`） |
| **純粋アルゴリズム** | `std.encoding.hex` | 厳格な RFC 4648 base16 16 進符号化・復号（`encode`, `encodeUpper`, `decode`） | 純粋（`effects {}`、`l2_algo_checked`） |
| **純粋アルゴリズム** | `std.encoding.base64` | 厳格な RFC 4648 標準／URL セーフ Base64 符号化・復号（パディングあり／なし 8 関数、正規末尾ビット検証付き） | 純粋（`effects {}`、`l2_algo_checked`） |
| **純粋アルゴリズム** | `std.encoding.json` | 厳格な RFC 8259 JSON パーサ（`MAX_DEPTH = 128`、重複オブジェクトキー・単独サロゲート・非有限数を拒否）、`JsonValue`・型付きアクセサ群、および決定的な正規シリアライザ `stringify` / `stringifyPretty`（有限数のみ、`-0.0` → `"0"`、整数値小数は末尾 `".0"` を省略） | 純粋（`effects {}`、`l2_algo_checked`） |
| **純粋アルゴリズム** | `std.encoding.toml` | 厳格な TOML v1.0 サブセットパーサ（`MAX_DEPTH = 64`、構造化テーブルパスによる引用符ドット衝突防止、`sheer.toml` 固有の狭小マニフェストサブセットとは独立）、`TomlValue`/`TomlDoc`・型付きアクセサ群、および決定的な正規 `stringify` | 純粋（`effects {}`、`l2_algo_checked`） |
| **純粋アルゴリズム** | `std.encoding.csv` | 厳格な RFC 4180 CSV/TSV パーサ＆フォーマッタ（`CsvOptions`［タブおよび印字可能 ASCII 区切り文字］、`defaultOptions`, `parse`, `parseWith`, `parseRecords`, `format`, `formatWith`、単一空フィールド往復保存） | 純粋（`effects {}`、`l2_algo_checked`） |
| **純粋アルゴリズム** | `std.cli` | 純粋 POSIX Utility Syntax および GNU getopt 風 CLI 仕様検証器（`validateSpec`）・引数パーサ（`parseArgs`：長短・連結オプション、`--` 終端、`-` 標準入力、既定値、反復オプション）・決定的ヘルプ整形（`renderHelp`）・照会補助（`hasFlag`, `getOpt`, `getOptAll`, `getPositional`） | 純粋（`effects {}`、`l2_algo_checked`） |
| **純粋アルゴリズム** | `std.log` | 純粋な構造化ログ整形・レベル判定（`LogLevel`, `LogField`, `LogRecord`, `levelRank`, `levelName`, `parseLevel`, `shouldLog`, `field`、キー検証付き logfmt `formatText`、64 ビット厳密整数 `ts`・ネスト `fields`・重複キー拒否の `formatJson`） | 純粋（`effects {}`、`l2_algo_checked`） |
| **純粋アルゴリズム** | `std.regex` | 線形時間 Unicode スカラー単位 Thompson NFA 正規表現エンジン（`MAX_PATTERN_LEN = 4096`, `MAX_STATES = 4096`, `MAX_REPEAT = 256`, `MAX_NESTING = 128`、明示スタックによる非再帰 ε 閉包、`compile`, `isMatch`, 真のアンカー `isFullMatch`, `find`, `findAll`, `replaceAll`, `split`） | 純粋（`effects {}`、`l2_algo_checked`） |
| **純粋アルゴリズム** | `std.compress.inflate` | 純粋な伸長・チェックサム群（`DEFAULT_MAX_OUTPUT`, `HARD_MAX_OUTPUT`, `adler32`, `crc32`、展開爆弾上限 `maxOutput` 保護付き RFC 1951 `inflateRaw`［末尾バイト厳格拒否］・RFC 1950 `inflateZlib`・RFC 1952 マルチメンバー＆`FHCRC` 検証付き `inflateGzip`） | 純粋（`effects {}`、`l2_algo_checked`） |
| **純粋アルゴリズム** | `std.crypto.constant_time` | アルゴリズム水準で早期リターン分岐を排除した比較・選択補助（`constantTimeEq`, `constantTimeByteEq`, `constantTimeSelect`；ランタイム・コード生成境界のタイミング注意書きを明記） | 純粋（`effects {}`、`l2_algo_checked`） |
| **純粋アルゴリズム** | `std.crypto.sha256` | FIPS 180-4 ストリーミング 64 バイトブロック処理 SHA-256（`DIGEST_LEN`, `BLOCK_LEN`, `hash`, `hashString`, `hashHex`；入力全体コピーなし） | 純粋（`effects {}`、`l2_algo_checked`） |
| **純粋アルゴリズム** | `std.crypto.hmac` | RFC 2104 / RFC 4231 HMAC-SHA256 および定数時間検証（`sha256`, `sha256Hex`, `verifySha256`） | 純粋（`effects {}`、`l2_algo_checked`） |
| **純粋アルゴリズム** | `std.crypto.hkdf` | RFC 5869 HKDF-SHA256 鍵導出（`MAX_OUTPUT_LEN = 8160`, `extractSha256`, `expandSha256`, `deriveSha256`） | 純粋（`effects {}`、`l2_algo_checked`） |
| **決定論モック可能ポート** | `std.time.clock` | `Clock` 効果（現在時刻取得等） | スコープ付きポート効果（`Clock`、テスト時は固定値モック可、`l2_runtime_checked`） |
| **決定論モック可能ポート** | `std.random` | `Random` 効果（乱数・トークン生成等） | スコープ付きポート効果（`Random`、テスト時はシード固定可、`l2_runtime_checked`） |
| **OS 境界ルート効果** | `std.os.env` | `Env` 効果（環境変数参照） | OS ルート効果（`Env`、`main()` 宣言分のみ供給、`l2_runtime_checked`） |
| **OS 境界ルート効果** | `std.os.io` | `Stdio` 効果（標準入出力・標準エラー出力） | OS ルート効果（`Stdio`、`main()` 宣言分のみ供給、`l2_runtime_checked`） |
| **OS 境界ルート効果** | `std.os.fs` | `Fs` 効果（ファイルシステム操作） | OS ルート効果（`Fs`、`main()` 宣言分のみ供給、`l2_runtime_checked`） |
| **OS 境界ルート効果** | `std.os.net` | `Net` 効果（TCP / TLS 等の低位ネットワーク I/O） | OS ルート効果（`Net`、`main()` 宣言分のみ供給、`l2_runtime_checked`） |
| **高位プロトコル標準パッケージ** | `std.net.http` | `Http` 効果、`HttpRequest`、`HttpResponse`、`HttpServer` | 高位標準効果（`Http`、`std.os.net.Net` 上の標準アダプタ、`main()` で `with { Http: HttpServer.default() }` 結線、`l2_runtime_checked`） |

> **将来の標準ライブラリ拡張区分と外部エコシステム境界**:
> - OS プロセス／シグナル境界（`std.os.process`, `std.os.signal`）は `M3-C` で設計収束後に追加し、`v0.0.4` へ昇格する。
> - ストリーミング通信・TLS・HTTP/1.1・WebSocket 等のネットワークプロトコル群は **`std.net.*`**（`M4`）に配置する。
> - DB・メッセージブローカー・プロトコル特化生成器・GUI コア等のアプリケーション／エコシステム領域（`postgres`, `redis`, `nats`, `openapi`, `ui-core` 等）は標準ライブラリへ入れず、公式およびサードパーティの分散外部パッケージ（`sheerlang/*`、`M5`）として提供する。

### 1.2 `std.os.*` と `std.net.http` の分離理由

- `std.os.{env, io, fs, net}` は OS カーネル境界に直接接する最小ルート効果群であり、ランタイムは `pub fn main()` が `effects { ... }` に明示宣言したルート効果（および `std.time.clock.Clock` / `std.random.Random`）のみを供給する。
- 一方、`std.net.http` は `std.os.net.Net` を背景効果として実装された上位プロトコル標準パッケージである。`Http` を `std.os` から分離することで、プロトコル実装の差し替え・ミドルウェア装飾・テスト用インメモリハンドラ結線が一貫した `with { Http: ... }` モデルに収まり、OS ルート効果集合の肥大化を防ぐ。

### 1.3 純粋 Sheer `std.*` モジュールの検証モデルと主要契約仕様

組み込み標準ライブラリのうち、ホスト束縛を一切持たない 23 個の純粋 Sheer モジュールは、検証マニフェスト上 **`l2_proved`（5 モジュール）** と **`l2_algo_checked`（18 モジュール）** に厳格分離される（4 段階検証モデルの規範的定義は [spec/00_language_spec.md](00_language_spec.md) §6.3 を参照）。

- **`l2_proved`（5 モジュール：`std.math`, `std.time.duration`, `std.time.instant`, `std.encoding.binary`, `std.testing`）**:
  - すべての定数初期化子・精錬型・関数契約・ループ不変条件・AoRTE・`VC-VACUITY` が L2 外部 SMT ソルバによって完全証明され、`sheer verify --verify-std` で **`verified`** として報告される。
  - **依存単調性規則（`SHR-STD-MANIFEST-004`）**: `l2_proved` モジュールは `l2_algo_checked` および `l2_runtime_checked` モジュールに依存（インポート／呼び出し）してはならず、`verified` 証明が本体未証明の契約に依拠することを構造的に禁止する（例：`std.time.instant` は `std.time.duration` のみに依存し `std.time.clock` には依存しない。`std.testing` は文字列補間のみを用い `std.text` / `std.text.conv` に依存しない）。
- **`l2_algo_checked`（18 モジュール：`std.text`, `std.text.conv`, `std.collections`, `std.path`, `std.encoding.{utf8, hex, base64, json, toml, csv}`, `std.cli`, `std.log`, `std.regex`, `std.compress.inflate`, `std.crypto.{constant_time, sha256, hmac, hkdf}`）**:
  - 多重ループ・再帰降下パーサ・任意長多倍長算術（`BigUInt`）・暗号ハッシュ・Thompson NFA・DEFLATE ハフマン復号等を含む複雑な純粋アルゴリズム群であり、L2 では契約・定数・精錬型の AoRTE および非空虚性（`VC-VACUITY` および `implies` 同時充足）を必須証明しつつ、独立参照オラクルおよび標準仕様テストベクタ（RFC 1950/1951/1952 / RFC 2104 / RFC 3629 / RFC 4180 / RFC 4231 / RFC 4648 / RFC 5869 / RFC 8259 / FIPS 180-4 / IEEE-754 / TOML v1.0 / POSIX・GNU CLI 規則）に対する網羅的差分検証を必須ゲートとする。
  - 宣言された `requires` / `ensures` 契約は実行時にも毎回の呼び出しで `SHR-TRAP-CONTRACT` により強制され、ユーザープログラムの `sheer verify` がこれらの `ensures` を仮定した場合は **`trustedStdContracts`** として明示開示される。決して `verified` と偽って報告しない。
- **`no_obligations`（0 モジュール）**:
  - `M2` 時点の予約空プレースホルダはすべて実体化またはサブモジュール化により廃止され、現在 `no_obligations` に属するモジュールは 0 件である。

純粋層（`allow_effects = []`）では、用途に応じて `std.math`、`std.text.*`、`std.collections.*`、`std.path`、`std.encoding.*`、`std.time.duration`、`std.time.instant`、`std.cli`、`std.log`、`std.regex`、`std.compress.*`、`std.crypto.*`、`std.testing` を `allow_std` に許可できる（接頭辞パターン `"std.text.*"` は `std.text` 本体と `std.text.conv` の双方に一致する）。

#### 主要な純粋 `std.*` モジュールの契約・意味論ハイライト

- **`std.math`（`l2_proved`）**: オーバーフロー安全な全域整数補助（`min`/`max`/`clamp`/`abs`/`sign`、`absDiffInt32`、`checkedAbsDiffInt64`、`checkedAdd`/`checkedSub`/`checkedMul`、`divEuclid`/`remEuclid`［非負剰余］、`gcdInt32`/`gcdInt64`、`checkedPowInt64`）および IEEE-754 `Float64` 補助（`absFloat64` は NaN 保存・非 NaN 時 `result >= 0.0`、`minFloat64`/`maxFloat64`/`clampFloat64`）を L2 完全証明済みで提供する。
- **`std.time.duration` / `std.time.instant`（`l2_proved`）**: `Duration` と `Instant` の全算術・変換に対してオーバーフロー境界定数と `checked*` / `saturating*` 変種を備え、`Duration.asMillis` / `Instant.epochMillis` は内部フィールドとの厳密等価を `ensures` で保証する。
- **`std.encoding.binary`（`l2_proved`）**: 16/32/64 ビット Big-Endian / Little-Endian の境界検査付き読み書き・エンコード・追記を 8 ビット算術により完全証明する。
- **`std.testing`（`l2_proved`）**: 非制約型引数 `<T>` / `<T, E>` を受ける `fail` / `assertOk` / `assertErr` / `assertSome` / `assertNone` の事後条件を `match` ベースで完全証明し、値等価比較には `T: Eq` 境界を要求する。
- **`std.text` / `std.text.conv`（`l2_algo_checked`）**: `std.text.repeat`・`padLeft`・`padRight` は 64 MiB 上限の事前条件を備え、`std.text.conv.formatFloat64` は純粋 Sheer `BigUInt` により IEEE-754 最短往復表現を決定的な正規文法（指数 `-4 <= E < 16` では固定小数、整数値は `".0"` 付き、範囲外は小文字 `e` 指数表記、特殊値は `"NaN"`/`"Inf"`/`"-Inf"`）で生成し、`parseFloat64` と厳密往復する。
- **`std.collections` / `std.path`（`l2_algo_checked`）**: `Deque<T>` は前後 2 スタックにより償却 $O(1)$ 操作とオーバーフローしない `Int64` 戻り値の `len` を提供し、`sortBy`/`binarySearchBy`/`dedupBy`/`map`/`filter`/`fold`/`any`/`all` は効果行変数 `<effects E>` による同期効果多相をサポートする。`std.path` は OS 依存 I/O なしの純粋字句 POSIX パス正規化を行う。
- **`std.encoding.{utf8, hex, base64, json, toml}`（`l2_algo_checked`）**: すべてのエンコーダ／デコーダは不正入力を黙殺せず `Result` で明示拒否する。`std.encoding.json` は厳格な RFC 8259 準拠に加えて決定的な正規数値出力（有限数のみ、`-0.0` → `"0"`、整数値小数は末尾 `".0"` 除去）を規定し、`std.encoding.toml` は構造化テーブルパス表現により引用符内ドットと階層テーブルの衝突を防止する。
- **`std.cli` / `std.log`（`l2_algo_checked`）**: OS 環境変数・時刻・標準入出力へ一切触れず、`std.cli` は `List<String>` と `CliSpec` のみから純粋に検証・解析・ヘルプ生成を行い、`std.log` は `LogRecord` からキー検証付き logfmt および 64 ビット厳密整数 `ts`・ネスト `fields` 付きの構造化 JSON 行を純粋生成する。
- **`std.regex`（`l2_algo_checked`）**: Unicode スカラー単位で動作する線形時間 Thompson NFA（非再帰明示スタック ε 閉包、`MAX_STATES = 4096` / `MAX_REPEAT = 256` / `MAX_NESTING = 128`）により破滅的バックトラッキングと UTF-8 バイト分断を構造的に排除する。
- **`std.compress.inflate`（`l2_algo_checked`）**: 展開爆弾対策の明示出力上限 `maxOutput`（最大 64 MiB）をすべての伸長 API に必須化し、RFC 1951 生 DEFLATE（末尾ゴミ厳格拒否）・RFC 1950 zlib・RFC 1952 マルチメンバー＆`FHCRC` 検証付き gzip を純粋 Sheer で復号する。
- **`std.crypto.{constant_time, sha256, hmac, hkdf}`（`l2_algo_checked`）**: 入力コピーなしの 64 バイトブロック処理 SHA-256、RFC 2104 HMAC-SHA256、RFC 5869 HKDF-SHA256（最大出力 8,160 バイト契約）、および早期リターン分岐を排除した比較・選択補助を提供する。

### 1.4 閉じた Host ABI v1 境界（全 18 操作）と `Random.nextBytes` 契約

組み込み `std.*` モジュールのうち、ホストランタイムと直接接続する操作は **閉じた Host ABI v1（全 18 操作）** に厳格限定される。外部パッケージやユーザーモジュールによる `std.*` 名前空間の定義・上書き、および本体なしホスト宣言は静的に禁止される（詳細は [spec/00_language_spec.md](00_language_spec.md) §4.6 を参照）。

| モジュール | 宣言区分 | 閉じた Host ABI v1 操作（計 18 操作） | 操作数 |
|---|---|---|---|
| `std.os.env` | 非 `@sealed` ルート効果 `Env` | `get` | 1 |
| `std.os.io` | 非 `@sealed` ルート効果 `Stdio` | `println`, `print`, `eprintln`, `readLine` | 4 |
| `std.os.fs` | 非 `@sealed` ルート効果 `Fs` | `readText`, `writeText`, `readBytes`, `writeBytes`, `exists` | 5 |
| `std.os.net` | 非 `@sealed` ルート効果 `Net` | `connect`, `send` | 2 |
| `std.time.clock` | 非 `@sealed` ルート効果 `Clock` | `nowMillis` | 1 |
| `std.random` | 非 `@sealed` ルート効果 `Random` | `nextInt32`, `nextInt64`, `nextBytes` | 3 |
| `std.net.http` | ホスト関連コンストラクタ＋`impl Http for HttpServer effects { Net }` | `HttpServer.default()`, `HttpServer` の `listen<effects E>` | 2 |

- **ホスト型の直接構築禁止**: `std.net.http.HttpServer` のようなホスト境界アダプタ型は、定義モジュール外での構造体リテラル構築（`HttpServer { ... }`）をコンパイル時に禁止し、正規のホストコンストラクタ `HttpServer.default()` 経由でのみ生成する。
- **`std.random.Random.nextBytes(length: Int32) -> Bytes` の実行可能 `ensures` 契約**:
  - 宣言契約: **`ensures (length >= 0 && length <= 67108864) implies result.len() == length`**
  - 範囲外入力（`length < 0 || length > 67108864`）に対しては、ホスト実装は **`SHR-TRAP-BOUNDS`** で決定的にトラップする。
  - 有効範囲内（`0 <= length <= 67108864`）で返却バイト長が `length` と一致しない場合、ホスト実装およびユーザー `with` モックの双方について、当該 `ensures` 契約節のスパンで **`SHR-TRAP-CONTRACT`** が決定的に発火する。
  - ユーザーがモック `impl Random for ...` を定義した場合、L2 検証器は上記 `ensures` に対する行動部分型義務（**`VC-LSP-ENSURES`**）を静的に検証し、契約を満たさないモック実装をコンパイル／検証段階で反証する。
- **検証マニフェスト上の誠実な分類**: 上記 7 つの Host ABI モジュールは `sheer verify --verify-std` において **`l2_runtime_checked`** として分類され、契約本体の AoRTE および `VC-VACUITY` を必須検証した上で、決して純粋証明済みの `verified` とは混同しない。

---

## 2. オプショナル＆自由名の汎用アーキテクチャレイヤー仕様（案 A）

Sheer は特定の固定レイヤー名（`domain` / `workflow` / `service` 等）をコンパイラへハードコードしない。小規模 CLI・スクリプト・純粋ライブラリはレイヤー定義なしで即座に書け、アーキテクチャ境界を強制したいプロジェクトでは `sheer.toml` に任意名の `[layers.<name>]` DAG を宣言できる。モジュールのレイヤー所属は `.sheer` 内の自己申告を禁止し、**パッケージルートの `sheer.toml` のみで一元決定**する。

### 2.1 厳格な TOML v1.0 サブセットと閉じたテーブルホワイトリスト

マニフェストの誤記による制約のサイレント無効化を根絶するため、`sheer.toml` は以下の厳格な TOML v1.0 サブセットおよび閉じたホワイトリストで解析する。

- **字句・構文規則（違反は `SHR-MANIFEST-SYNTAX`）**:
  - UTF-8 のみ（UTF-8 BOM `0xEF 0xBB 0xBF` は拒否）。
  - 改行は `\n` または `\r\n` のみ（単独 `\r` は拒否）。
  - ドット区切りキー（`a.b = 1`）、テーブル外のトップレベルキー、重複キー、重複テーブル、およびインラインテーブルとサブテーブルの併用（例: `[dependencies] foo = {...}` と `[dependencies.foo]` の混在）を禁止する。
- **閉じた許可テーブル一覧**:
  - `[package]`（必須: `name`, `version`, `edition`）
  - `[dependencies]` / `[dependencies.<alias>]`（任意）
  - `[overrides]` / `[overrides.<ns>]`（任意、**ルートパッケージのみ**）
  - `[layers.<name>]`（0 個以上）
- **未知テーブル／未知キーの fail-closed 拒否**:
  - `[layer]`、`[layer.domain]`、`[dependency]`、`[dev-dependencies]` 等の未知テーブル、および各許可テーブル内の未知キーはすべて `SHR-MANIFEST-SYNTAX` で即座に拒否する。
- **旧フラット `[layers]` の移行診断**:
  - 旧ドラフトのフラット `[layers]`（例: `domain = [...]`）および空の `[layers]` テーブルは、専用メッセージ付きの **`SHR-MANIFEST-LAYER`** で fail-closed 拒否し、`[layers.<name>]` サブテーブル記法への移行方法または省略による無レイヤー化を案内する。

### 2.2 無レイヤーモード（Unlayered Mode）

`sheer.toml` に `[layers.<name>]` サブテーブルを 1 つも記述しないパッケージ、および `sheer.toml` なしの単一 `.sheer` ファイルは**無レイヤーモード**となる。

- **自由なモジュール構成**: パッケージ内モジュール間のインポート、`std.*`、直接宣言した外部依存、効果宣言、`actor`、`pub fn main()` にレイヤー制限は課されない。
- **言語安全性不変条件はすべて常時有効**: 効果行検証、`uses(...)` 来歴追跡、盲目的シャドーイングの `@why` 要求、`@sealed`、`main()` 未束縛効果検査（`SHR-CHK-MAIN-UNHANDLED`）、MVS 非重複 `mut`、`Task<T>` 非流出、Leaf-Only `@exclusive`、契約検証、`SHR-LAYER-TEST-IMPORT`、`@test` 隔離、`SHR-TEST-CALL`、および依存 `main()` 実行禁止（`SHR-RUN-DEP-MAIN`）は無レイヤー時でも一切緩まない。
- **`@sensitive` 公開境界検査（`SHR-DOC-SENS-001`）**: `sheer check` 以降すべてのフェーズで常時有効となる。無レイヤーモードでは **`public_boundary = false`** として扱われ、外向き漏洩・非 `@sensitive` 公開フィールド・コールバックコンテナ・汚染解析を引き続き遮断しつつ、コンストラクタや検証関数での機微ラッパー型生成（`S` / `Option<S>` / `Result<S, E>` の返却）を妨げない。

### 2.3 `[layers.<name>]` スキーマと検証規則

1 個以上の `[layers.<name>]` サブテーブルが存在する場合、パッケージは**レイヤー構成モード**となる。層名 `<name>` は `^[a-z][a-z0-9_]*$` を満たさなければならない。

| キー | 型・既定値 | 検証規則・意味論 |
|---|---|---|
| `paths` | `[]String`（**必須・非空**） | パッケージ相対 glob（`**`, `*`, `?`）。パッケージ内のすべての本番 `.sheer` ファイルは**ちょうど 1 層**に一致しなければならない（0 件または 2 層以上への重複一致は `SHR-MANIFEST-LAYER`）。 |
| `depends_on` | `[]String`（既定 `[]`） | 同一パッケージ内で直接参照可能な他層名リスト（**非推移的**。自層内参照は常時許可）。未定義層・自己参照・循環依存（非 DAG）は `SHR-MANIFEST-LAYER`。 |
| `allow_std` | `[]String`（既定 `[]`） | 当該パッケージから**直接**参照可能な `std.*` パターン（`"*"`、完全一致 `"std.time.clock"`、接頭辞 `"std.text.*"`）。未知の `std.*` パターンは `SHR-MANIFEST-LAYER`。 |
| `allow_deps` | `[]String`（既定 `[]`） | 直接参照可能な `[dependencies]` エイリアス（`"*"` または `<alias>`）。未宣言エイリアスは `SHR-MANIFEST-LAYER`。 |
| `allow_effects` | `[]String`（既定 `[]` ＝ 純粋） | 許可する効果パターン: `"*"`、`"suspends"`、`"stateful"`、`"self.*"`、`"self.<pat>"`、`"std.<pat>"`、`"<alias>.<pat>"`。依存パッケージの効果は必ず当該パッケージの `[dependencies]` に宣言したローカル `<alias>` で記述しなければならず、未宣言エイリアスや正規パッケージ名の直書きは `SHR-MANIFEST-LAYER` で拒否し、照合時に正規名前空間へ解決する。 |
| `allow_effect_decls` | `Bool`（既定: `allow_effects` に `"*"` または `"self.*"` を含むとき `true`、それ以外は `false`） | 当該層内での `effect` 宣言の許可。明示的に `true` を指定する場合は、`allow_effects` に 1 つ以上の名前付き効果パターンを含めなければならない（`SHR-MANIFEST-LAYER`）。 |
| `allow_actors` | `Bool`（既定 `false`） | `actor` 宣言・構築およびアクター型（`SymActor`）の使用許可。 |
| `allow_main` | `Bool`（既定 `false`） | `pub fn main()` 宣言の許可。 |
| `public_boundary` | `Bool`（`allow_main = true` なら**明示指定必須**、それ以外は既定 `false`） | `true` の層では、`pub` 関数・メソッド・`pub actor` コンストラクタの**入力・出力双方**で `@sensitive` を含む型を全面禁止する（コンストラクタ例外なし）。`allow_main = true` で省略した場合は `SHR-MANIFEST-LAYER`。 |

### 2.4 使用ベース（Use-Based）の強制・テスト例外・依存パッケージ層

`import` 文のみを検査する表層的なチェックでは、戻り値経由のメソッド呼び出し（`h.purge()`）や関数値の受け渡し（`Job { run: adapters.fetch }`）によって純粋性や層境界が迂回されうる。そのため Sheer は、意味解析の解決済み表現上で以下の**使用ベース強制**（違反時は `SHR-LAYER-VIOLATION`）を行う。

- **検査対象**:
  - 宣言（`effect` / `actor` / `pub fn main()`）、`import` 文、修飾型注釈
  - 関数・メソッド呼び出し先（`CallTargets`）および関数値参照（`FnRefSigs`）
  - 構造体・アクターのフィールド参照（`RefStructField` / `RefActorCtorParam`）および構造体リテラル（`StructLit`）
  - `with` 束縛のハンドラ実装（`WithBindingImpls`。派生ハンドルや Mode B 引数束縛の場合は結線エッジ `WiringEdges` の束縛対象効果を検査）
  - 関数シグネチャの効果行（`FnSig.Effects`）、`impl` の背景効果（`ImplRecord.BackgroundEffects`）、全式の効果（`ExprEffects`）、全式およびローカル束縛の型（`ExprTypes` / `LetTypes`）中に現れる `FnType` 効果行、引数・派生ハンドル来歴効果（`AtomUses`）、およびアクター型（`SymActor`）の使用
- **効果行変数 `AtomRowVar`（`<effects E>`）の扱い**: 行変数 `E` 自体は純粋層を含むすべての層で常に許可される。具体的な効果行は呼び出し地点の層で `allow_effects` に対して検査される。
- **推移的依存経由の不透明値例外**: 直接依存の公開 API から返された推移的依存パッケージの型を受け渡すこと自体は `allow_deps` 違反とせず、その上での呼び出し・効果・アクター利用に対して `allow_effects` および `allow_actors` を検査する。
- **依存パッケージ内部の純粋 `std.*` 実装詳細の非結合**: `allow_std` は当該パッケージのソースコードからの直接参照のみを検査する。許可された依存パッケージの内部が `std.text.*` や `std.collections.*` 等の純粋標準ライブラリを使っていても、呼び出し元の層に不要な `allow_std` 結合を要求しない。
- **テスト規則（インライン `@test` および `*_test.sheer`）**:
  - `*_test.sheer` および本番ファイル内のインライン `@test fn` の本体・効果行は、所属層のレイヤー制限対象外とする（テスト用モック `impl` や `with` 結線を自由に記述できる）。ただし `@test` 関数の既定効果は `effects { suspends, stateful }`（OS 効果ゼロ）であり、モックなしの外部効果呼び出しは型エラーで遮断される。
  - 非 `@test` コードからの `@test` 関数呼び出しおよび関数値参照は **`SHR-TEST-CALL`** で禁止する。
  - 本番ファイル（`*.sheer`）からの `*_test.sheer` インポートは **`SHR-LAYER-TEST-IMPORT`** で禁止する。
- **依存パッケージ自身のレイヤーと `public_boundary`**: 各依存パッケージに定義された `[layers.<name>]` および各層の `public_boundary` に基づく `@sensitive` 検査は、その依存パッケージ自身のコードに対して常に実行される。
- **PR 監査での P0 保護**: `[layers.<name>]` の変更、レイヤー構成の有効／無効切替、モジュールの所属レイヤー移動はいずれも `sheer diff --fail-on-weaken` において **P0（`SHR-DIFF-P0-LAYERS`）** として検出され、単一ファイル指定（`OnlyModules` フィルタ）でも抑止されない。

### 2.5 構成レシピ集

#### レシピ 1: クラシック 3 層構成（`domain` / `workflow` / `service`）

従来の 3 層アーキテクチャは、コンパイラ側の固定層名ハードコードなしで以下のように記述できる。

```toml
[package]
name = "acme-order-api"
version = "0.1.0"
edition = "2026"

[dependencies]
ext = { path = "packages/ext" }

[layers.domain]
paths = ["src/domain/**"]
allow_std = ["std.math", "std.text.*", "std.collections.*", "std.encoding.*"]
allow_effects = []

[layers.workflow]
paths = ["src/workflow/**"]
depends_on = ["domain"]
allow_std = ["std.math", "std.text.*", "std.collections.*", "std.encoding.*", "std.time.clock.*", "std.random.*"]
allow_effects = ["suspends", "stateful", "self.*", "std.time.clock.*", "std.random.*"]
allow_actors = true

[layers.service]
paths = ["src/service/**"]
depends_on = ["domain", "workflow"]
allow_std = ["*"]
allow_deps = ["*"]
allow_effects = ["*"]
allow_actors = true
allow_main = true
public_boundary = true
```

#### レシピ 2: 4 層 CLI / GUI MVC 構成（`model` / `state` / `view` / `controller`）

状態管理（`actor`）・描画（`view`）・入出力／エントリポイント（`controller`）を分離する 4 層 DAG 構成の例を示す（`depends_on` は非推移的であるため、直接参照する全下位層を明示する）。

```toml
[package]
name = "acme-desktop-editor"
version = "0.1.0"
edition = "2026"

[dependencies]
ui = { path = "packages/ui" }

[layers.model]
paths = ["src/model/**"]
allow_std = ["std.math", "std.text.*", "std.collections.*", "std.encoding.*"]
allow_effects = []

[layers.state]
paths = ["src/state/**"]
depends_on = ["model"]
allow_std = ["std.math", "std.text.*", "std.collections.*"]
allow_effects = ["stateful"]
allow_actors = true

[layers.view]
paths = ["src/view/**"]
depends_on = ["model", "state"]
allow_std = ["std.math", "std.text.*", "std.collections.*"]
allow_deps = ["ui"]
allow_effects = ["stateful", "ui.*"]
allow_actors = true

[layers.controller]
paths = ["src/controller/**"]
depends_on = ["model", "state", "view"]
allow_std = ["*"]
allow_deps = ["*"]
allow_effects = ["*"]
allow_actors = true
allow_main = true
public_boundary = true
```

---

## 3. レジストリなし分散外部パッケージ管理仕様

Sheer は中央集権パッケージレジストリを前提とせず、**相対 `path` 依存**と**厳格固定 `git` 依存**による分散外部パッケージ管理を採用する。

### 3.1 `[dependencies]` とルート専用 `[overrides]`

```toml
[package]
name = "acme-order-api"
version = "0.1.0"
edition = "2026"

[dependencies]
ext   = { path = "packages/ext" }
money = { git = "https://github.com/acme/sheer-money", tag = "v0.2.0", package = "acme-money" }
pg    = { git = "https://github.com/acme/drivers", rev = "0123456789abcdef0123456789abcdef01234567", subdir = "postgres", package = "acme-pg" }

[overrides]
acme_json = { git = "https://github.com/acme/json", tag = "v1.0.1" }
```

- **依存指定の排他規則（違反は `SHR-MANIFEST-DEP`）**:
  - 各依存エントリは **`path`**（マニフェストからの相対パス）**XOR** **`git`**（リポジトリ URL）のいずれか一方のみを指定する。
  - `git` 依存では **`tag`** **XOR** **40 桁小文字 16 進 `rev`** のいずれか一方を必須とする。可変な **`branch` 指定は禁止**する。
  - 任意の補助キーとして `subdir`（リポジトリ内の相対サブディレクトリ）および `package`（期待される対象パッケージ名の一致検証）を指定できる。
  - **`[dev-dependencies]` は採用しない**（本番・テスト間で単一のパッケージグラフと `impl` コヒーレンスを保つため、`SHR-MANIFEST-SYNTAX` で拒否する）。
- **ルート専用 `[overrides]`**:
  - 推移的依存で同一パッケージの異なるソース／リビジョンが衝突した場合（ダイアモンド依存）、**ルートパッケージの `sheer.toml` のみ** `[overrides]` で正規パッケージ識別子 `<ns>` ごとの単一ソースを指定できる。
  - 依存パッケージ内に記述された `[overrides]` は拒否する。
  - 依存グラフに一度も現れない未使用の `[overrides]`（dead override）は **`SHR-MANIFEST-DEP`** で拒否する。
  - `[overrides]` の追加・削除・変更は `sheer diff --fail-on-weaken` で **P0（`SHR-DIFF-P0-DEPS`）** として報告される。
- **依存内 `sheer.lock` の無視**: 依存パッケージ側に同梱された `sheer.lock` は常に無視し、ルートパッケージの `sheer.lock` のみを単一の権威とする。

### 3.2 正規パッケージ識別子・名前空間・可視性・コヒーレンス・ネスト境界

- **正規パッケージ識別子 `<ns>`**:
  - パッケージの `[package].name` から `ns = replace(name, "-", "_")` により一意な識別子を導出する。
  - `std`、`await`、15 ハード予約語、および `spec/keywords.toml` に定義された 20 廃止語は、パッケージ正規識別子および依存エイリアスとして使用できない（`SHR-PKG-NAMESPACE`）。
- **自己エイリアスの禁止**:
  - ルートおよび全依存パッケージにおいて、`[dependencies]` のエイリアス名が自身の `ns(P)` または自パッケージ内モジュールの先頭セグメントと衝突することを禁止する（`SHR-PKG-NAMESPACE`）。
- **依存パッケージのモジュール名前空間規則**:
  - 非ルート依存パッケージ（および `sheer check --as-dependency` 指定時のルートパッケージ）内のすべての `.sheer` ファイルは、`module <ns>` または `module <ns>.<rest>` で始まらなければならない（`SHR-PKG-NAMESPACE`）。
- **直接依存可視性（`SHR-PKG-VISIBILITY`）**:
  - パッケージ $P$ は自身の `[dependencies]` に直接宣言した `<alias>` 経由でのみ外部依存モジュールを参照できる。推移的依存の直接参照や、宣言エイリアスを経由しない正規名での迂回参照は **`SHR-PKG-VISIBILITY`** で拒否する。
- **グローバル `<ns>` 一意性と `impl` コヒーレンス（`SHR-PKG-CONFLICT`）**:
  - 1 つのビルド全体を通じて、正規パッケージ識別子 `<ns>` ごとに高々 1 つのパッケージインスタンスのみ存在する。異なるソース・リビジョン・サブディレクトリが同一 `<ns>` へ衝突した場合は **`SHR-PKG-CONFLICT`** で fail-closed とする（ルートの `[overrides]` により単一化可能）。この不変条件により、ビルド全体のパッケージ孤児規則と `(TraitOrEffect, Type)` 一意性（`SHR-IMPL-DUPLICATE`）が保証される。
- **`git` 依存内の相対 `path` 依存（モノレポ規則）**:
  - `git` 依存 `(url, rev, subdir)` 内の相対 `path` 依存は、正規化後のパスが当該 Git リポジトリルート内に留まる場合のみ許可する（リポジトリ外への脱出は **`SHR-PKG-URL`**）。
  - 解決後は同一の `(url, rev, normalizedSubdir)` を同一性とする独立した `[[package]]` エントリとして扱い、自身の `content_hash` と親パッケージからの由来メタデータ（`via_parent` / `via_path` 等、オフライン検証時は `requested_refs` ではなく親由来として照合）を記録する。
- **ネストされた `sheer.toml` 境界と `SHR-PKG-UNREFERENCED-NESTED`**:
  - パッケージのソース探索中にサブディレクトリ内で別の `sheer.toml` を検出した場合、そこを独立パッケージ境界とみなして親パッケージのソース収集対象から除外する。そのサブパッケージが親の `[dependencies]` から `path` 依存として参照されていない場合は **`SHR-PKG-UNREFERENCED-NESTED`** を報告し、意図しないソース除外や設定漏れを防ぐ。
- **ローカル外部パッケージの統一**:
  - 従来の `<root>/packages` 自動探索のような暗黙の特別扱いは廃止し、リポジトリ内の補助パッケージやドライバも通常の `sheer.toml` を備えた第一級 `path` 依存（例: `ext = { path = "packages/ext" }`）として明示宣言する。

### 3.3 条件付き `sheer.lock` v1 スキーマと完全オフライン原則

`sheer.lock` は `00_language_spec.md` が禁止する「証明・契約承認ロックファイル儀式」ではなく、**外部 `git` 依存のソース改ざんと非決定性を防ぐための純粋な条件付き依存ピン**である。

- **条件付き必須規則**:
  - 依存グラフに `git` 依存が **0 件**（ローカル単体または `path` 依存のみ）の場合、`sheer.lock` は不要である。ただし古い `sheer.lock` が残存している場合は **`SHR-PKG-LOCK-OUTDATED`** で fail-closed 拒否する。
  - 依存グラフに `git` 依存が **1 件以上** 含まれる場合、ルートパッケージ直下の `sheer.lock`（スキーマ `version = 1`）が必須となる。
- **`sheer.lock` v1 スキーマ**:
  ```toml
  version = 1

  [[package]]
  name = "acme_money"
  source = "git"
  url = "https://github.com/acme/sheer-money"
  subdir = ""
  requested_refs = ["tag:v0.2.0"]
  rev = "0123456789abcdef0123456789abcdef01234567"
  content_hash = "sha256:<64-hex-sha256>"
  dependencies = []
  ```
  - `[[package]]` エントリは正規パッケージ識別子 `name`（`<ns>`）の昇順で決定的に整列する。`git` 依存内からの相対 `path` 依存は `requested_refs` に代えて親由来メタデータ（`via_parent` / `via_path`）を記録する。
  - ローカル `path` 依存のコンテンツハッシュは `sheer.lock` へ書き込まない（日常のローカル編集で不要なロックファイル差分を発生させないため）。`path` 依存の変更は `sheer diff` 実行時にメモリ上のハッシュ比較で検出する。
  - `sheer.lock` の検証は CRLF 改行を許容し、生バイト一致ではなく意味的等価性で行う。
- **完全オフラインコンパイラと明示的ネットワークコマンド**:
  - `sheer check` / `sheer verify` / `sheer build` / `sheer run` / `sheer test` / `sheer doc` / `sheer spec` / `sheer diff` はすべて**完全オフライン（ネットワークアクセスゼロ）**で動作する。`--locked` を指定すると `sheer.lock` とマニフェスト・ローカルキャッシュの厳格一致を要求する。
  - ネットワーク通信を行うコマンドは **`sheer lock [dir]`**（`sheer.lock` の解決・書き出しと取得）および **`sheer fetch [--locked] [--git-base <ref>] [dir]`**（ロック済み依存のローカルキャッシュ取得）の 2 つのみに厳格限定する。
  - 外部公開予定パッケージが依存先として正しくロード可能か（`module <ns>[.<rest>]` 規則等）を事前検証するため、**`sheer check --as-dependency`** を提供する。

### 3.4 クロス OS パス衛生・単一読み込みハッシュ・並行キャッシュ整合性

- **クロス OS パス衛生（`SHR-PKG-UNSAFE-FILE`）**:
  Windows・Linux・macOS のいずれの環境でも安全かつ同一に展開・検証できるよう、パッケージ内のファイルパスについて以下を**全 OS 共通で一律拒否**する:
  - 相対ローカルパスとして不正なパス（先頭 `/`、`..`、ドライブ文字等）
  - 予約文字（`\` `:` `<` `>` `"` `|` `?` `*`、制御文字、セグメント末尾の `.` または空白）
  - Windows 予約デバイス名（拡張子の有無を問わず `con`, `prn`, `aux`, `nul`, `com1`..`com9`, `lpt1`..`lpt9`）
  - 大文字小文字を区別しない環境で衝突する同名ファイル群（case-folding collision）
  - `sheer.toml` または `.sheer` 拡張子の大文字混在（`Sheer.toml`、`Foo.SHEER` 等）
  - シンボリックリンクおよび Git サブモジュール
- **単一読み込みバッファ＆改行正規化ハッシュ（`sheer-pkg-v1`）**:
  - 各パッケージの `sheer.toml`（正規化前に単独 `\r` を拒否）と本番 `*.sheer`（依存パッケージの `*_test.sheer` はハッシュ計算およびロード双方から除外）を 1 回だけメモリへ読み込み、`\r\n` → `\n`（`.sheer` では単独 `\r` → `\n`）に正規化した単一の不変バッファに対して、長さ前置 SHA-256 による **`ComputePackageHash`（`sheer-pkg-v1`）** と構文／意味解析を同一バッファ上で実行する。
  - これにより検証〜読み込み間の TOCTOU を排除し、Windows（`core.autocrlf=true`）と Linux / macOS の間で同一の `content_hash` が得られる。
- **並行 `fetch` 排他ロックと破損キャッシュ修復**:
  - リモート URL ごとの OS カーネル排他ファイルロックにより並行実行される `sheer fetch` / `sheer lock` を安全に直列化する。
  - 既存キャッシュのコンテンツハッシュが一致していれば冪等に成功し、破損が検出された場合、`sheer fetch` / `sheer lock` は原子的に差し替え修復を行い、オフラインコマンドは **`SHR-PKG-HASH-MISMATCH`** で fail-closed 拒否する。

### 3.5 堅牢化された Git 輸送・なりすましコミット防止・生オブジェクト抽出

外部 `git` 依存の取得および `sheer diff --git-base <ref>` の比較基盤では、サプライチェーン改ざんと任意コード実行を防ぐため以下の規則を強制する。

- **URL ホワイトリスト（`SHR-PKG-URL`）**:
  - 許可スキームは `https://`（userinfo 全面禁止）、`ssh://`（パスワード禁止）、SCP 形式 `<user>@<host>:<path>`、および `file:///<abs>`（**空ホスト必須**、かつルートパッケージまたは純 `path` 依存連鎖からのみ許可）に限定する。
  - 先頭 `-`、制御文字、パーセントエンコードされた制御文字（`%00`..`%1F`, `%7F`）、`?`、`#`、`http://`、`git://`、`ext::` はすべて拒否する。
- **サブプロセス環境隔離と最小 Git バージョン**:
  - 呼び出しプロセスから継承されたすべての `GIT_*` 環境変数を除去した上で、`LC_ALL=C`、`GIT_TERMINAL_PROMPT=0`、`GCM_INTERACTIVE=never`、`GIT_ASKPASS=`、`SSH_ASKPASS=`、`GIT_CONFIG_NOSYSTEM=1`（システムレベルの Git 設定による挙動変化・フック介入を遮断）、および `GIT_ALLOW_PROTOCOL`（`https:ssh`、許可条件を満たす場合のみ `:file`、オフライン操作時は空）を明示設定する。
  - コマンドライン引数へ `-c protocol.allow=never`、`-c core.sshCommand="ssh -o BatchMode=yes"`、`-c core.hooksPath=<Sheer管理の空ディレクトリ>`、`-c core.fsmonitor=false`、`-c submodule.recurse=false`、`-c transfer.fsckObjects=true`、`-c fetch.fsckObjects=true` を強制付与する。
  - 最小サポート Git バージョンは **`Git 2.30+`**（`--end-of-options` 対応）とし、未満の環境では fail-closed で拒否する。
- **なりすまし（Fork）コミット防止とタグ完全一致**:
  - `ls-remote` の参照照合は `<oid>\t<refname>` の**完全一致**のみを採用する（タグは剥がし先 `refs/tags/<tag>^{}` を優先し、部分一致を禁止）。
  - リモートミラーの取得は `fetch --prune --no-tags --no-recurse-submodules` により `+refs/heads/*:refs/heads/*` と `+refs/tags/*:refs/tags/*` のみを取り込み（`refs/pull/*` 等は取得しない）、`for-each-ref --contains=<sha40> --count=1 refs/heads refs/tags` が空の場合はフォーク経由のなりすましコミットや到達不能リビジョンとみなして **`SHR-PKG-UNREACHABLE-REV`** で fail-closed 拒否する。
- **生 Git オブジェクト抽出（`git archive` 全面廃止）**:
  - 外部 `git` 依存および `sheer diff --git-base <ref>` の双方で `git archive` を一切使用せず、`git --no-replace-objects rev-parse --verify --quiet --end-of-options <ref>^{commit}` で 40 桁コミット OID を確定した後、**`git --no-replace-objects ls-tree -r -z --full-tree <oid>`** と **`git --no-replace-objects cat-file --batch`** により生 blob を直接読み出す（`<oid> missing` は即エラー、16 MiB/ファイル・64 MiB/パッケージ・4,096 ファイル上限）。
  - これにより `.gitattributes` の `export-ignore` による差分監査回避、`export-subst` によるハッシュ漂流、`filter=` / LFS 経由の任意コマンド実行、および `git replace` によるオブジェクト差し替えを構造的に根絶する。
  - ツリーエントリの `120000`（シンボリックリンク）および `160000`（サブモジュール）は**使用対象パッケージディレクトリ内のみ** `SHR-PKG-UNSAFE-FILE` で拒否し、モノレポ他ディレクトリの無関係なシンボリックリンクによる誤爆を避ける。
- **`sheer diff --git-base <ref>` の厳格境界**:
  - `git --no-replace-objects rev-parse --show-prefix` でリポジトリ内のパッケージ位置を特定し、ベースコミットの木から対象パッケージおよびリポジトリ内相対 `path` 依存を直接読み出す（ワークツリーへのフォールバック禁止）。リポジトリ外へ出る `path` 依存は **`SHR-DIFF-GITBASE-OUTSIDE-REPO`** で fail-closed 拒否する。ベースコミットの `sheer.lock` が参照する旧 `git` 依存は **`sheer fetch --git-base <ref>`** で事前キャッシュできる。

---

## 4. 最小言語コアと業務ドメインパッケージ・外部ツールの境界

Sheer は言語コア（コンパイラ・Prelude）を最小限の汎用プリミティブに保ち、業務ドメイン固有のデータ型や外部プロトコル変換器をコンパイラ組み込みにしない。

### 4.1 言語コア（Prelude）に留めるもの

- プリミティブ値型: `Unit`, `Bool`, `Int32`, `Int64`, `Float64`, `String`, `Bytes`
- 汎用コレクション・代数型: `Range<T>`, `List<T>`, `Map<K, V>`, `MapEntry<K, V>`, `Set<T>`, `Option<T>`, `Result<T, E>`, `Task<T>`
- コア値プリミティブ演算: オーバーフロー安全算術を補完する明示的ラップ演算・数値変換（`wrappingAdd` / `wrappingSub` / `wrappingMul`, `mulHiU`, `fromHiLo`, `fromInt32`, `fromInt32Unsigned`, `truncFrom`, `tryFrom`, `toFloat64`）、ビット演算（`bitAnd` / `bitOr` / `bitXor` / `bitNot` / `shl` / `shrU` / `shrS` / `rotl` / `rotr`）、正規化 NaN 付き `Float64.toBits` / `fromBits`・分類メソッド、UTF-8 境界検査付き `String` および `Bytes` / `List` / `Map` / `Option` / `Result` の最小プリミティブ演算（純粋 Sheer 製 `std.*`［`M2`–`M3`］をコンパイラ肥大化なしで実装するための基盤として Prelude に留める）
- 構造的等価性／順序導出（`Eq`, `Ord`）および精錬ラップ型 `type Name(Inner) where ...`

### 4.2 純粋 Sheer パッケージとして提供するもの

以下の業務ドメイン型は、`struct` / `type ... where ...` / `@sensitive` / 契約節（`requires` / `ensures`）を用いて**100% 純粋 Sheer（`effects {}`、純粋層から利用可能）**で実装される分散パッケージとして提供する。

| パッケージ／型 | 表現方法（純粋 Sheer） | コア組み込みにしない理由 |
|---|---|---|
| `Money` / `Currency` | `struct` + 通貨一致 `requires` + 整数最小単位演算 | 丸め規則・通貨コード体系・為替要件は業務領域ごとに異なるため |
| `Decimal` | 固定小数点 `struct` + オーバーフロー安全な純粋算術 | 精度・丸めモードをライブラリ側で明示選択できるようにするため |
| `DateTime` / `Calendar` | `std.time.instant` / `std.time.duration` 上に構築する純粋暦・タイムゾーン・営業日 `struct` / `type` | エポックミリ秒単位の純粋時刻・期間算術は `std.time.{instant, duration}`（`l2_proved`）で提供し、タイムゾーン規則・暦計算・時刻「取得」効果 `std.time.clock.Clock` と明確に分離するため |
| `Uuid` | `Bytes` / `String` 精錬型 + `std.random.Random` 連携生成関数 | 生成効果と値表現・検証を分離するため |
| `Secret<T, S>` | `@sensitive` 付き名目ラップ型 + 明示アンラップ境界 | ログ・公開境界漏洩防止規則（`SHR-DOC-SENS-001`）を汎用属性 `@sensitive` と `public_boundary` の合成として一貫実現するため |

### 4.3 外部エコシステムツールに分離するもの

- **プロトコル特化仕様生成器**（例: `sheer-openapi` による OpenAPI 3.1 出力、`sheer-asyncapi` による AsyncAPI 出力、`sheer-graphql` による GraphQL スキーマ出力）はコンパイラ本体に含めず、言語コアの `sheer doc` / `sheer spec` が出力する **プロトコル中立な `SpecGraph` JSON（`sheer.specgraph/v2`）** を消費する独立ツールとして提供する。
- **DB・メッセージング・クラウドドライバ・GUI コア**（例: `ext.postgres`、`ext.redis`、`ext.nats`、`ui-core`）は `std.os.net.Net` 等の標準効果（または純粋 Sheer）上に構築された分散外部パッケージ（`sheerlang/*` 等）として提供し、利用側のインフラ境界層（あるいは無レイヤー構成のエントリポイント）で業務 `effect` に結線する。
