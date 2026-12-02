## AIとWebの最前線 デイリーニュースキャスト
**2026年12月3日（木）** ｜ 本日のトピック: 3件 ｜ サブテーマ: モバイル・デスクトップ

本日は、Amazon Bedrockで始まったClaude Managed Agentsのプレビュー、開発サーバーを許可リストで守るVite 8.4、SwiftUIとSPMへ移ったCapacitor 9の3本です。

---

### トピック1: Claude Managed AgentsがAmazon Bedrockでプレビュー開始
📅 2026年12月1日公開（出典: DEV Community、The Register）

AWSがAWS re:Invent 2026で、Anthropicのエージェントサービス**Claude Managed Agents**を**Amazon Bedrockでプレビュー提供**すると発表しました。エージェントループはAWSが運用し、ツールは自分のアカウント内で動きます。

- エージェントループとセッション履歴は**AWSが運用**
- bash・ファイル編集などのツールは**自分のAWSアカウント内**で実行
- 対応リージョンは**14**（東京 ap-northeast-1 を含む）
- プレビュー中は**サービス自体の追加料金なし**
- 支払うのはモデルのトークンと使ったAWSリソース
- MCPサーバーは**AgentCore Gateway経由のみ**

| Anthropic版 | Bedrock版 |
|---|---|
| Anthropic APIキーで認証 | **IAMロールの資格情報**でSigV4署名 |
| api.anthropic.com | bedrock.<region>.amazonaws.com/anthropic/v1 |
| 素のモデル名 | 推論プロファイルID（us. などの接頭辞付き） |

- IAMユーザーやルートの資格情報では**403エラー**
- プレビュー時点では**Web検索ツール・Files API・Skills APIは未対応**
- セッション予算（budget）や定時実行もなく、EventBridge Schedulerで代替
- 未対応機能の整理はDEV Community記事の筆者による調査

---

### トピック2: Vite 8.4、開発サーバーに許可リスト方式のファイル配信チェック
📅 2026年11月26日公開（出典: Vite公式ブログ）

Vite 8.4が公開され、開発サーバーが配信するファイルを**許可リスト方式**で絞り込めるようになりました。次のメジャーバージョンでは**既定になる予定**です。

- server.fs.strict に **'extended'** を追加
- 'extended' と server.fs.allow: [] で**許可リスト方式**にオプトイン
- エントリーポイントから辿れるファイルだけを配信
- CSSの url() で参照したファイルも許可リストに入る
- import以外で参照するプラグインは this.environment.addSafeModule を使う

| 変更前 | 変更後（オプトイン時） |
|---|---|
| 禁止するファイルを列挙するブロックリスト方式 | 辿れるファイルだけ配信する**許可リスト方式** |

- Wasmの**ソースフェーズインポート**（import source）に対応
- CSSの url() でNode.jsの**サブパスインポート**を解決
- 同じプロジェクトで開発サーバーを二重起動するとエラー（--bypass-lockで回避）
- SSR向けバンドル開発モードを**非常に実験的**に追加

---

### 📱 トピック3: Capacitor 9が正式リリース
📅 2026年11月30日公開（出典: Ionic Blog）

Web技術でiOS・Androidアプリを作る**Capacitor 9**が正式リリースされました。iOSはSwiftUIとSPMへ、AndroidはR8既定有効へと、**既定値が大きく変わります**。

- iOSのエントリポイントが**SwiftUI**に（cap migrate が自動対応）
- XCFramework配布を廃止し**SPMのみ**に
- Androidのリリースビルドで**R8が既定で有効**
- Androidのセーフエリア処理が既定で**'native'**に
- **Node 24以上**が必須
- Cordova互換レイヤーはCordovaプラグインがある場合だけ追加

| 変更前（Capacitor 8） | 変更後（Capacitor 9） |
|---|---|
| iOSはAppDelegateが入口 | **SwiftUI**が入口 |
| XCFrameworkでも配布 | **SPMのみ** |
| --safe-area-inset-* のCSS変数を注入 | 注入しない。env(safe-area-inset-*) を使う |

- 移行は npm i -D @capacitor/cli@latest → **npx cap migrate**
- CocoaPods trunkは**2026年12月2日**に読み取り専用になる見込み
- 折りたたみ・大画面向けの新APIは**Capacitor 9.1**で提供予定

---

## まとめ

- **生成AI**: Claude Managed AgentsがBedrockでプレビュー。認証はIAMロール、未対応機能が残る点に注意
- **Web**: Vite 8.4の許可リスト方式は今はオプトイン。次のメジャーで既定になる前に試しておきたい
- **モバイル・デスクトップ**: Capacitor 9はSwiftUI・SPM・R8既定有効。リリースビルドでのテストが必須

どれもプレビューや既定値の変更を含むため、導入前に注意点を確認しておきましょう。
