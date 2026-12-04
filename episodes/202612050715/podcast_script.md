## AIとWebの最前線 デイリーニュースキャスト
**2026年12月5日（土）** ｜ 本日のトピック: 3件 ｜ サブテーマ: インフラ・DevOps

本日は、API先行で公開された**MiniMax M4**、型チェックが最大**2.2倍**速くなった**TypeScript 7.1 RC**、本番データのコピーでマイグレーションを試せる**Aurora PostgreSQLのデータベースブランチング**の3本です。

---

### トピック1: MiniMax、M4をAPIで公開（総2.74T・100万トークン、重みは後日）
📅 2026年12月3日公開（出典: MiniMax公式発表、DEV Community（API販売事業者SandBaseの解説））

中国のMiniMaxが、新モデル**MiniMax-M4**をMiniMax API・M Plan・MiniMax Codeで公開しました。**重みはまだ未公開**で、GitHubのREADMEは「近日公開」としています。

- 総パラメータ**2.74T**、アクティブ**66B**のMoE（公式値）
- 文脈長は**100万**トークン
- 料金（100万トークンあたり）は入力**$0.80**・出力**$3.10**
- キャッシュ読み取りは**$0.05**
- Anthropic互換とOpenAI互換の両APIで呼び出せる
- 思考は**常時オン**。disabled指定はHTTP 400
- effortはlow〜maxの5段階、省略時は**max**
- 公開ベンチマークは確認できず、速度の主張は自社発表

| 項目 | Anthropic互換 | OpenAI互換 |
|---|---|---|
| エンドポイント | api.minimax.io/anthropic | api.minimax.io/v1 |
| effortの指定 | output_config.effort | reasoning_effort |

---

### トピック2: TypeScript 7.1 RC公開、型チェック最大2.2倍・メモリ最大49.2%削減
📅 2026年12月4日公開（出典: TypeScript公式ブログ）

Microsoftが**TypeScript 7.1のRC**を公開しました。正式版は**約2週間後**の予定で、それまでは重大なバグ修正以外ほぼ変更しない方針です。

- インストールは `npm install -D typescript@rc`
- import attributesごとにアンビエントモジュールの型を宣言できる
- `import source` と `import.source()`（source phase imports）に対応
- `--target es2026` を正式サポート
- Vue・Svelte・Astro等の単一ファイル形式を扱う**Content mappers**
- 分配条件型の型パラメータのチェックが**厳格化**（新エラーの可能性）

| 変更前（TypeScript 7） | 変更後（7.1 RC） |
|---|---|
| mui-docsの型チェック **19.1秒** | **8.77秒**（**2.2倍**速） |
| メモリ 7,043 MiB | 3,580 MiB（**49.2%**削減） |
| vscodeの型チェック 19.4秒 | 14.9秒（1.3倍速） |

---

### 🛠 トピック3: Aurora PostgreSQLのデータベースブランチングがプレビュー公開
📅 2026年12月2日公開（出典: AWS What's New、クラスメソッド DevelopersIO）

AWSがre:Invent 2026で、**Aurora PostgreSQLのデータベースブランチング**をプレビュー公開しました。copy-on-writeで本番のコピーを作り、専用のサーバーレスコンピュートで動かせます。

- 対象は**Aurora PostgreSQL 17以降**
- プレビューはオハイオ・フランクフルト・ムンバイ（**東京なし**）
- ブランチ自体は**追加料金なし**。コンピュートと変更データ量に課金
- TTLは**1時間〜90日**、期限で自動削除
- 上限はクラスターあたり**50本**、アカウントあたり2,000本
- 親へのマージ機能はなく、確認済みSQLを親で流し直す
- 検証では作成**約1分半**、0 ACUからの再開**約21秒**（DevelopersIO）
- Data API有効やaws/rds等のキーで暗号化したクラスターからは作成不可（DevelopersIO）

---

## まとめ

- **生成AI**: MiniMax M4はAPIだけ先行公開。重み・ベンチマークは未確認で、思考は常時オンなのでコストと遅延に注意。
- **Web**: TypeScript 7.1 RCは大規模プロジェクトほど速さを実感しやすい。分配条件型の厳格化だけは事前にチェック。
- **インフラ・DevOps**: Auroraのブランチは「本番コピーでマイグレーションのリハーサル」に最適。ただし東京リージョン未対応・作成元クラスターの条件に注意。
