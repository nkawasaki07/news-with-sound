## AIとWebの最前線 デイリーニュースキャスト
**2026年12月20日（日）** ｜ 本日のトピック: 4件 ｜ サブテーマ: プログラミング言語

本日は、Googleの新しい高速モデル**Gemini Helium**、**Nuxt 5**の最初のアルファ版、そしてプログラミング言語コーナーとして**TypeScript 7.1**の正式リリースと**PHPの12月セキュリティリリース**をお届けします。

---

### トピック1: Google、高速モデル「Gemini Helium」を一般提供
📅 2026年12月18日公開（出典: Google公式ブログ、Gemini APIドキュメント、VentureBeat）

Googleが大量処理向けの新モデル**Gemini Helium**を公開しました。約5週間前に出た**Gemini 4 Hydrogen**の後継で、**料金は据え置き**です。

- モデルIDは **gemini-helium**、一般提供（GA）
- Gemini APIの**無料枠・有料枠**、AI Studio、Antigravityで利用可
- 料金は100万トークンあたり入力**1.50ドル**・出力**7.50ドル**
- Batch・Flexは入力0.75ドル・出力3.75ドル
- 文脈長は入力・思考・出力の合計で**1,048,576トークン**
- 1回の出力上限は既定で**65,536トークン**
- Intelligence Index v5.1で**55**（Hydrogenは50、Artificial Analysis測定）
- 速度は毎秒**251トークン**（VentureBeat報道）

| 変更前（Gemini 4 Hydrogen） | 変更後（Gemini Helium） |
| --- | --- |
| 思考レベル4段階（low〜xhigh） | **minimal**が復活し5段階（既定はhigh） |
| PDFは従来の既定処理 | 既定は**ページ画像のみ**（content_layersで文字も追加） |

- **temperature・top_pは無視**され、top_kはInteractions APIで**400エラー**
- 明示的なキャッシュは非対応。4,096トークン以上は暗黙キャッシュ
- Hydrogenの提供終了日は**未発表**

---

### トピック2: Nuxt 5の最初のアルファ版「5.0.0-alpha.0」が公開
📅 2026年12月15日公開（出典: Nuxt公式Changelog、Nuxt GitHub Releases）

Vueのフルスタックフレームワーク**Nuxt**の次期メジャー版が、初めてアルファとして公開されました。最大の変化は、サーバーエンジン**Nitroを同梱しなくなった**ことです。

- **nitro**を入れるとNitro v3、**nitropack**を入れるとv2を使用
- Nitro v2のサーバーコードが動かない場合は **nitroLegacy: true**
- クライアントとサーバーのビルドを**Vite Environment API**で1本化
- vite-nodeは削除
- $fetch・useFetch・ページで**ルートの型付けが既定**に
- ページのルートはビルド時に確定し、該当なしは本番で**早期に404**
- **サーバー側の自動インポートは既定でオフ**（必要なインポートを通知）
- vue・vue-routerはpeer依存になり、インストールが軽量に
- Nuxt 4.7時点で、Nitro v3はv2よりトップページの処理数が**33%**多い（約170ページのベンチアプリ、Nuxt発表）
- Nuxt 4は5.0.0安定版から**1年間サポート**

| 変更前（Nuxt 4） | 変更後（Nuxt 5 alpha） |
| --- | --- |
| Nitro v2を同梱 | Nitroはプロジェクト側でインストール |
| クライアントとサーバーで別々のVite設定 | 共通設定＋環境ごとのプラグイン |
| サーバー自動インポートは有効 | 既定でオフ |

試す場合は **pnpm install nuxt@alpha nitro**。アルファ段階のため、**さらに破壊的変更が入る予定**です。

---

### 💻 トピック3: TypeScript 7.1が正式リリース、コンテンツマッパーとAPIが登場
📅 2026年12月17日公開（出典: TypeScript公式ブログ）

Go製の新コンパイラになった**TypeScript 7.0**の初めての機能アップデートが正式版になりました。さらに**高速・省メモリ**になり、埋め込みコードのチェックにも対応します。

| プロジェクト | 7.0 | 7.1 |
| --- | --- | --- |
| mui-docs | 19.1秒・7,043MiB | **8.77秒**・**3,580MiB** |
| sentry | 17.5秒 | 12.8秒 |
| vscode | 19.4秒 | 14.9秒 |

（--noEmit、型チェッカー4スレッド、TypeScriptチーム計測）

- **コンテンツマッパー**で.vue・.astro等の埋め込みコードを型チェック
- マッパーはtsconfig.jsonの**contentMappers**に登録
- CLIで使うには **tsc --runExternalCode** が必要
- コンパイラAPIが **typescript/sync**・**typescript/async** 等に分かれて復活
- import attributes付きのアンビエントモジュール宣言に対応
- **import source** 構文（ソースフェーズインポート）に対応
- **--target es2026** が安定版に
- 実験的なWebAssembly版 @typescript/typescript-wasip1-wasm
- **注意:** 分配条件型の制約チェックが厳格化
- 次は**TypeScript 7.2**（ビルド速度とメモリ効率を重視）

インストールは **npm install -D typescript** です。

---

### 💻 トピック4: PHP、全サポート版で15件の脆弱性を修正（クリティカル5件）
📅 2026年12月17日公開（出典: PHPセキュリティアドバイザリ、Aikido Security、Cycode）

PHPが**8.6.1・8.5.14・8.4.29・8.3.38・8.2.37**を公開し、**15件**の脆弱性を修正しました。うち**5件がクリティカル**（CVSS 4.0で9.2〜9.3）ですが、いずれも特定の設定が条件です。

- **CVE-2026-151070**（9.3）: **gb18030**でMySQL接続時にSQLインジェクション
- **CVE-2026-128988**（9.2）: **Shift_JIS**等の旧文字コードでescapeshellarg()等を回避
- **CVE-2026-150630**・**CVE-2026-151113**（9.2）: **mod_php**でのメモリ破壊
- **CVE-2026-150691**（9.2）: **OPcache JIT**有効時のメモリ破壊（JITは既定で無効）
- 残りはHigh 3件・Medium 7件（DoS、SOAP、PHP-FPMステータスページのXSS等）
- PHP-FPM・PHP-CGIはApacheモジュールの2件の対象外
- 完全な対策は**更新のみ**。更新後はPHP-FPMの再起動とコンテナの再ビルドも
- PDO＋MySQLは**エミュレートされたプリペアドステートメントを無効化**推奨（Aikido）
- **PHP 8.2は12月31日でサポート終了**

---

## まとめ

- **生成AI:** Gemini Heliumは料金据え置きで後継に。minimalの復活とPDF・サンプリング設定の既定値変更に注意
- **Web:** Nuxt 5アルファでNitroが選択式に。Vite Environment APIへの一本化と型付けの既定化が進む
- **プログラミング言語:** TypeScript 7.1は高速化とコンテンツマッパーが目玉。PHPは条件付きのクリティカル5件を修正、8.2は年内でサポート終了

年末に向けて、依存関係の更新は早めに済ませておきましょう。
