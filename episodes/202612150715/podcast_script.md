## AIとWebの最前線 デイリーニュースキャスト
**2026年12月15日（火）** ｜ 本日のトピック: 3件 ｜ サブテーマ: インフラ・DevOps

本日は、GitHub Copilotの「プログラムによるツール呼び出し」、ESM専用になったHono 5.0、そしてGrafanaの可観測性特化モデル「O11y-1 Flash」をお届けします。

---

### トピック1: GitHub Copilot、ツール呼び出しをJavaScriptでまとめて実行する機能をプレビュー公開
📅 2026年12月10日公開（出典: GitHub Changelog）

GitHubが、Copilotに **プログラムによるツール呼び出し（programmatic tool calling）** をパブリックプレビューで追加しました。モデルが短いJavaScriptを書き、**run_program** ツールで複数のツール呼び出しをまとめて実行します。

| 変更前 | 変更後 |
| --- | --- |
| ツールを1回呼ぶたびにモデルへ結果を戻す | JavaScriptで呼び出しを連結・ループ・絞り込みし、**最終結果だけ**を返す |

- 狙いは **モデルとの往復回数・文脈の散らかり・トークン消費の削減**
- プログラムは **制限されたJavaScript環境** で実行される
- ファイル・ネットワーク・シェルへの直接アクセスはなし
- 権限確認・フック・サンドボックス設定はこれまでどおり適用
- 対象はCopilot CLI・Copilotアプリ・VS Code・Copilot SDK
- プレビュー中は **既定でオフ**、全Copilotプランで利用可
- Business・Enterpriseは組織のCopilotポリシーに従う

**有効化の方法**
- CLI（**v1.0.123以降**）: /settings programmaticToolCalling on → 再起動
- アプリ（**v1.7.0以降**）: 設定 → Experimental で有効化（新規セッションのみ）
- SDK（**v2.0.11以降**）: tools.programmaticToolCalling.enabled を true

---

### トピック2: Hono 5.0リリース、ESM専用になりサイズは約半分に
📅 2026年12月8日公開（出典: Hono GitHub Releases、npm）

Web標準ベースのWebフレームワーク **Hono** がメジャーバージョン **5.0** を公開しました。**ESM専用** になり、実行環境アダプターを別パッケージに分離して、本体が大幅に軽くなりました。

| 変更前（v4.13.23） | 変更後（v5.0.0） |
| --- | --- |
| インストールサイズ **1.32MB** | インストールサイズ **0.71MB**（約46%減） |
| CommonJSとESMの両方 | **ESMのみ**（CommonJS版を削除） |
| hono/vercel などを本体に同梱 | **@hono/vercel** などの別パッケージ |

- **Node.js 22.12以降** が必要（require('hono') は引き続き動く）
- TypeScriptの moduleResolution は bundler・node16・nodenext のいずれか
- hono/cloudflare-pages は **代替なしで削除**（Workers＋静的アセットへ）
- 新エントリ hono/handler の defineHandler()（実験的）
- Hono JSX向けシグナル hono/jsx/signal（実験的）
- エージェント向け **Hono CLI 1.0** と honojs/skills を公開
- c.req.json() の戻り値が any から **unknown** に
- 署名付きクッキーに名前を含める変更で、**v4発行のクッキーは検証に失敗**
- app.fire()・app.mount() などの非推奨APIを削除
- Hono 4は **2027年4月末** までセキュリティ修正のみ継続

---

### 🛠 トピック3: Grafana、可観測性に特化したオープンウェイトモデル「O11y-1 Flash」を公開
📅 2026年12月10日公開（出典: Grafana Labs、The New Stack）

Grafana Labsが、ダッシュボード作成・クエリ記述・障害調査を担うオープンウェイトモデル **Grafana O11y-1 Flash** を公開しました。あわせて、AIエージェントの仕事ぶりを判定する **Gavel-1** シリーズも発表しています。

| 変更前（Qwen3.8-27B） | 変更後（O11y-1 Flash） |
| --- | --- |
| o11y-bench 1.1で **64.1%**（64問中41問） | o11y-bench 1.1で **81.3%**（64問中52問） |

- Qwen3.8-27Bを追加学習した **27B** モデル、**Apache 2.0**
- 学習データはGrafana Assistantの合成セッション、顧客データは不使用
- BF16版とFP8版をHugging Faceで配布
- **Grafana MCPサーバー** 経由でダッシュボード・データソースを操作
- 自社インフラで動かせ、テレメトリーを外に出さずに済む
- Gavel-1はエージェントの結果を失敗・一部成功・成功の確率で返す
- 最大のGavel-1はGrafana Cloudの限定プレビュー
- Gavel-1 Flash・Gavel-1 Nanoは重みを公開
- ベンチマークは **すべてGrafanaの自社測定**
- Nanoはモデルカード上「信頼できる合否判定には不向き」

---

## まとめ

- **生成AI**: Copilotのプログラムによるツール呼び出しは、往復回数とトークンを減らす新方式。まずはプレビューで既定オフ
- **Web**: Hono 5.0はESM専用・約半分のサイズ。Node.js 22.12以降と署名付きクッキーの再発行に注意
- **インフラ・DevOps**: Grafana O11y-1 Flashで、可観測性エージェントを自社インフラで動かせる。数値は自社測定
