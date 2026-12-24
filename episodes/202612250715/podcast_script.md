## AIとWebの最前線 デイリーニュースキャスト
**2026年12月25日（金）** ｜ 本日のトピック: 4件 ｜ サブテーマ: セキュリティ

本日は、Codex CLIの実行オプション拡充、TypeScriptのRust移植「tsrs」の安定版、そして**GrafanaとServiceNowの重大な脆弱性**をお届けします。

---

### トピック1: Codex CLI 0.180.0、codex execで推論の深さなどを指定可能に
📅 2026年12月23日公開（出典: OpenAI ChatGPT & Codex changelog）

OpenAIがCodex CLI **0.180.0** を公開しました。非対話実行の `codex exec` とレビュー用の `codex review` で、**実行ごとに推論の深さ（effort）を指定**できるようになりました。

- `--effort` が `codex exec` と `codex review` で使える
- `--verbosity` と `--reasoning-summary` もローカル実行で有効
- `codex exec` で `--service-tier`・`--approvals-reviewer`・`--web-search` を指定可
- メモリ読み込みも実行ごとに制御できる
- 対象の書き込みセッションは**自動承認レビューが既定**に
- 長時間のMCPタスクを最後まで実行し、進捗を表示
- `/export` が履歴の一部を落とす不具合を修正

| 変更前 | 変更後 |
|---|---|
| 推論の深さなどは設定側で決める | `--effort` 等で**実行ごと**に指定 |

※各オプションに渡せる値は変更履歴に記載なし。`codex exec --help` で確認を。

---

### トピック2: TypeScriptのRust移植「tsrs」、初の安定版7.1を公開
📅 2026年12月18日公開（出典: Oxc公式ブログ）

CloudflareとVoidZeroが開発する、TypeScriptコンパイラのRust移植版 **tsrs 7.1** が、**初の安定版**として公開されました。数値はいずれも開発元の測定です。

- TypeScript 7.1比で型チェックが**1.3〜3.0倍**速い（既定）
- `--fast` 付きなら**1.4〜5.1倍**速い
- ピークメモリは既定で**49〜61%**少ない
- 週間npmダウンロードは**1600万**超（12/17時点）
- Owner.comは3万7000ファイルで**80秒→7秒**
- Oxlint 1.92.0以降は型認識リントにtsrsを使う
- `@tsrs/wasm` でブラウザ上でも型チェックできる

| 変更前 | 変更後 |
|---|---|
| tsrsは実験版・RC | **7.1で初の安定版** |
| Owner.comの型チェック 80秒 | 7秒 |

試すなら `npm add -D tsrs` のあと、既存の tsconfig.json のまま `tsrs --noEmit` を実行します。

---

### 🔒 トピック3: Grafanaに重大な脆弱性、閲覧権限だけでサーバーを壊せる恐れ
📅 2026年12月22日公開（出典: Grafana Labs セキュリティアドバイザリ、The Hacker News）

Grafanaの **SQL Expressions** に競合状態の脆弱性 **CVE-2026-142621**（CVSS **9.2**）が見つかりました。細工したSQLでサーバーのメモリを壊し、停止させたり、Grafanaのプロセス権限でコードを実行したりできる恐れがあります。

- 再帰CTEを含むグループ化クエリでメモリが壊れる
- **閲覧者（Viewer）ロールだけで攻撃可能**
- 匿名でViewerを許可していれば未ログインでも狙える
- **13.1.0からSQL Expressionsが既定で有効**
- それ以前の版は `sqlExpressions` を有効にした場合のみ
- 修正版は6系列で提供、12.1〜12.3系は修正なし（サポート切れ）
- 発見者はOpenAI。悪用は記事時点で未確認

すぐ更新できない場合の回避策（ただしパネル・アラートが依存している場合あり）:

```ini
[feature_toggles]
sqlExpressions = false
```

---

### 🔒 トピック4: ServiceNowの悪用済み脆弱性、CISAが緊急対応を指示
📅 2026年12月23日公開（出典: SecurityWeek、The Hacker News）

ServiceNow AI Platformのスクリプトサンドボックスを抜け出せる **CVE-2026-138442**（CVSS **9.3**）が、**修正前から悪用**されていました。認証なしで任意のコードを実行できます。

- CISAが**12月22日**にKEV（悪用済み脆弱性一覧）へ追加
- 米連邦機関の対応期限は**12月25日**
- ServiceNowが運用するホスト型インスタンスは修正済み
- 自社ホスト型は Zurich・Australia・Brazil の修正パッチを適用
- 同時にアクセス制御不備 CVE-2026-133518（6.9）、XSS CVE-2026-129922（8.7）も修正
- 攻撃の開始時期や被害規模は非公表

---

## まとめ

- **生成AI**: Codex CLI 0.180.0で `codex exec` の実行ごとの設定が充実。CIへの組み込みが楽に
- **Web**: tsrs 7.1が初の安定版。`tsrs --noEmit` で既存プロジェクトのまま試せる
- **セキュリティ**: Grafana 13.1系は既定で影響。ServiceNowの自社ホスト型は即パッチを

年末休みに入る前に、Grafanaのバージョンと匿名アクセス設定を確認しておきましょう。
