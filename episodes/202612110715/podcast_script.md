## AIとWebの最前線 デイリーニュースキャスト
**2026年12月11日（金）** ｜ 本日のトピック: 3件 ｜ サブテーマ: セキュリティ

本日は、Claude APIの**非同期ツール**、**Firefox 162**、そしてマイクロソフトの**12月月例更新**を取り上げます。

---

### トピック1: Claude APIに「非同期ツール」、時間のかかるツールを待たずに会話を続けられる
📅 2026年12月9日公開（出典: Claude Platform リリースノート、Claude公式ドキュメント）

Anthropicが、Messages APIで**非同期ツール（async tools）**を提供開始しました。遅いツールには「実行中」の結果を先に返し、本当の結果は後から送れます。

| 変更前 | 変更後 |
|---|---|
| ツールが終わるまで次に進めない | `status: "running"` の結果を先に返せる |
| 待つ間Claudeは止まる | Claudeは別の作業や会話を続ける |
| — | 結果ができたら最終の `tool_result` を送る |

- 新しい**待機ツール（wait tool）**を `tools` で宣言する
- Claudeはやることがないときに待機ツールを呼ぶ
- 対象は**数分**かかる**自作ツール**のみ
- 実行中の呼び出しの管理・待ち合わせは**アプリ側**の仕事
- 対応は `capabilities.async_tools.supported`（Models API）で確認
- Claude Managed Agentsでもベータ提供（`async_tools` を有効化）
- デプロイや決済など危険な操作は、安全な扱い方のガイドを先に読む

---

### トピック2: Firefox 162が公開、ページをまたぐビュートランジションに対応
📅 2026年12月8日公開（出典: MDN Firefox 162 リリースノート、CSS-Tricks）

Mozillaが**Firefox 162**を公開しました。**ページをまたぐビュートランジション**（`@view-transition`）に対応し、この機能は**Baseline**になりました。

- 同一オリジンのページ遷移にアニメーション（`@view-transition`）
- `background-clip: border-area` に対応（同じくBaselineに）
- **`headingoffset` / `headingreset` 属性**で見出しレベルをずらす
- `:heading` と `:heading(2, 3)` 疑似クラスに対応
- **CSS Typed OM**が全チャネルで既定有効
- `fetch` の `body` に `ReadableStream` を渡すストリーミングアップロード
- 正規表現の `\A` と `\z`、複数の `importmap` に対応
- サービスワーカー不要の**Declarative Web Push**に対応

---

### 🔒 トピック3: マイクロソフト12月の更新、IISを狙う「NemesIIS」に要注意
📅 2026年12月8日公開（出典: BleepingComputer集計、PlayCISO、Searchlight Cyber・Huntress報告）

マイクロソフトが12月の月例更新を公開しました。BleepingComputerの集計で**1,541件**と過去最大で、**悪用済みゼロデイ2件**を含みます。

- Critical（緊急）は**105件**（BleepingComputer集計）
- マイクロソフト自身の件数は約1,330件という集計もあり、数え方で差がある
- **NemesIIS（CVE-2026-142748）**: .NET FrameworkのRCE、CVSS **9.8**
- 認証なしのHTTPリクエスト**1回**で、実行時コンパイルを使うASP.NETアプリが対象
- 影響は.NET Framework 3.5と4.6.2〜4.8.1、.NET 5以降は対象外
- Huntressが12/9から約**400台**のIISへの攻撃を報告、CISAが12/9にKEV追加
- 悪用済み: Azure API Management Classic（CVE-2026-139934、9.8）は修正済みだが**シークレットの再発行**が必要
- 悪用済み: Exchange Server SEのOWA（CVE-2026-145693、9.3）は12/9時点でMS上は**緩和策のみ**（修正済みとの報道もあり食い違い）
- Windows OpenSSHサーバーのRCE（CVE-2026-125570、9.8）も修正

**優先順位**: 公開IISサーバー → Exchange・SharePoint → その他。Windows Server 2012/2012 R2は今回の更新対象外です。

---

## まとめ

- **生成AI**: Claude APIの非同期ツールで、遅いツールを待たずに会話を続けられる
- **Web**: Firefox 162でページをまたぐビュートランジションがBaselineに
- **セキュリティ**: 12月の更新は過去最大。NemesIISとExchangeのゼロデイに最優先で対応を
