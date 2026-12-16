## AIとWebの最前線 デイリーニュースキャスト
**2026年12月17日（木）** ｜ 本日のトピック: 3件 ｜ サブテーマ: モバイル・デスクトップ

本日は、Claude APIの**公式Rust SDK**と「**Claudeでサインイン**」のベータ公開、Cloudflare Workersの**キー不要なOIDCバインディング**、Androidの**生体認証ライブラリ刷新**をお届けします。

---

### トピック1: Claude APIの公式Rust SDKがパブリックベータ、「Claudeでサインイン」もベータ公開
📅 2026年12月16日公開（出典: Claude Platformリリースノート）

Anthropicが12月16日、Claude APIの**公式Rust SDK**をパブリックベータで公開しました。同日、利用者が自分のClaudeアカウントでアプリやWebサイトにログインできる「**Claudeでサインイン**」もベータで始まっています。

- 導入は **`cargo add anthropic`** の1行
- 認証: APIキー、Workload Identity Federation、`ant` CLIプロファイル
- Amazon Bedrock、Claude Platform on AWSに対応
- Claude Models on Google Cloud（Anthropic管理・Google管理）にも対応
- Microsoft Foundry経由でも利用可能
- **1.0まではマイナーリリースでも破壊的変更**がありうる
- サインイン用アプリは**申請なし**でClaude Consoleから作成できる
- **最大10人**のテストユーザーで試し、審査に出して公開する
- 同日、OpenTelemetry出力が**ベータを終了**（beta header不要に）

---

### トピック2: Cloudflare Workersに、APIキー不要で外部クラウドを呼べるOIDCバインディング
📅 2026年12月16日公開（出典: The Cloudflare Blog）

Cloudflareが12月16日、Workersに**2種類の新バインディング**をオープンベータで追加しました。ランタイムが短命なOIDCトークンを作って交換・付与するため、**Workerのコードはトークンも鍵も見ない**仕組みです。

| 変更前 | 変更後 |
|---|---|
| 長期のAPIキーをシークレットに保存 | 静的なキーを置かない |
| コードがキーを読んで署名・付与 | ランタイムが短命な認証情報で認証 |
| キー漏えいのリスクが残る | コードから見えないので漏れない |

- `federated_credentials`: 認証済みの `fetch()` を提供
- 対応はAWS・Google Cloud・Anthropic・OpenAIの**4社**（今後追加予定）
- OIDCトークンの有効期限は**5分**。キャッシュがなければ発行して交換
- 宛先はHTTPSのみ、各社の許可済みホストだけに送れる
- AWSはSigV4署名、ほかは `Authorization` ヘッダーに付与
- `oidc_tokens`: `getToken()` で署名済みJWTを返す（他のOIDC対応先向け）
- `oidc_tokens` は専用の**ゲートウェイWorker**に集約する構成を推奨
- プレビュー環境は本番のバインディングを引き継がない
- リモートバインディングでのローカル開発は「近日対応」（先に1回デプロイが必要）
- 耐量子署名（ML-DSA）のJWTは**2027年第2四半期末**までに対応予定

---

### 📱 トピック3: AndroidX Biometric 1.4.0公開、Composeから生体認証を直接呼べる
📅 2026年12月15日公開（出典: Android Developers Blog）

Googleが12月15日、刷新した**AndroidX Biometric 1.4.0**と、新しい**AndroidX Biometric Compose 1.4.0**を公開しました。生体認証ダイアログを、ComposeやComponentActivityから直接呼び出せるようになります。

| 変更前 | 変更後 |
|---|---|
| FragmentActivityのラッパーが必要 | composableやComponentActivityから直接呼べる |
| 3つのコールバックメソッドで受け取る | 最終結果を1つで受け取る |
| 不正な組み合わせは実行時にクラッシュ | ビルダーがコンパイル時にはじく |
| Kotlin対応は実験的な biometric-ktx | コア・Composeライブラリに組み込み |

- 結果は **Success / Error / CustomFallbackSelected** のどれか1つ
- 画面回転・折りたたみ・分割画面でもダイアログがつながったまま
- 代替手段のボタンを**最大4個**、アイコン付きで置ける
- 本文に箇条書きリストを表示できる
- 暗号機能に `KeyAgreement` と `PresentationSession` を追加
- Wear OSの認証情報を自動で扱う
- 既存の `BiometricPrompt` は**そのまま動く**。画面ごとに移行できる

---

## まとめ

- **生成AI**: Claude APIの公式Rust SDKと「Claudeでサインイン」がベータに。Rust SDKは1.0まで破壊的変更に注意
- **Web**: Cloudflare Workersが長期APIキーなしでAWS・Google Cloud・Anthropic・OpenAIを呼べるように。まずは `federated_credentials` から
- **モバイル・デスクトップ**: Androidの生体認証がCompose対応。既存コードは動くので、新しい画面から順に移行できる
