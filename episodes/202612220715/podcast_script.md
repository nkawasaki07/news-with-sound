## AIとWebの最前線 デイリーニュースキャスト
**2026年12月22日（火）** ｜ 本日のトピック: 3件 ｜ サブテーマ: インフラ・DevOps

本日は、Anthropicの新モデル**Claude Opus 5.6とSonnet 5.6**、JavaScriptを機械語に事前コンパイルできるようになった**Bun 1.5**、そしてインフラ・DevOpsコーナーとして、**GitHub Appsの秘密鍵が要らなくなるワークロードフェデレーション**をお届けします。

---

### トピック1: Anthropic、Claude Opus 5.6とSonnet 5.6を公開
📅 2026年12月21日公開（出典: Anthropic公式発表、Claude Platform移行ガイド）

Anthropicが新モデル**Claude Opus 5.6**と**Claude Sonnet 5.6**を公開しました。API料金は据え置きですが、**思考を無効にする指定などがエラーになる**ため、移行前にコードの確認が必要です。

- モデルIDは **claude-opus-5-6** と **claude-sonnet-5-6**
- Claude Platform・AWS・Google Cloud・Microsoft Foundryで利用可能
- Sonnet 5.6はClaudeの**無料プランの既定モデル**に
- 文脈長は**100万トークン**、最大出力は**128K**トークン
- 思考（thinking）は**常にオン**、既定のeffortは**medium**

| 項目 | Opus 5.6 | Sonnet 5.6 |
| --- | --- | --- |
| 入力（100万トークンあたり） | **4ドル** | **2ドル** |
| 出力（100万トークンあたり） | **20ドル** | **10ドル** |

- FrontierCode 2.0 Mainは**57.6%**（Opus 5.5は47.3%、Anthropic発表値）
- Artificial Analysisの指数はMax effortで**65**（Opus 5.5は55）
- 2倍料金で最大2.5倍速の高速モードは、まずGoogle Cloudで提供
- 生物学やLLM事前学習の研究など一部の話題は、**旧モデルへ振り替え**る分類器あり

| 移行前の書き方 | Opus 5.6での扱い |
| --- | --- |
| thinking: disabled / budget_tokens | **400エラー**。effortで調整 |
| temperature・top_p・top_k | **400エラーの場合あり**。指定しない |
| tool_choice の any / tool | **非対応**。auto＋strictなツールに |
| 末尾のアシスタント文の先出し（prefill） | **400エラー** |

- 以前のモデルより、同じ文章で**最大約35%多くのトークン**を使う場合がある

---

### トピック2: Bun 1.5、TypeScriptを機械語に事前コンパイル
📅 2026年12月18日公開（出典: Bun公式ブログ）

JavaScriptランタイムの**Bun 1.5**が公開され、**bun compile**でTypeScriptやJavaScriptを**事前に機械語へコンパイル**（AOT）できるようになりました。型チェッカー・リンター・フォーマッターも内蔵しました。

- **bun compile ./server.ts** でネイティブ実行ファイルを生成
- Claude Codeは移行で**メモリとCPUを40%削減**（Bun発表）

| 指標（Expressサーバー） | JIT（従来） | AOT（bun compile） |
| --- | --- | --- |
| 起動時間 | **78ms** | **22ms** |
| ピークメモリ | 88MiB | **53MiB** |

- 型エラーがあるとビルド失敗、作れるのは**実行中と同じOS向けのみ**
- 既定で本番モード、**.envとbunfig.tomlは読まない**
- 型のないコードやevalは、JITより遅くなる場合がある
- **bun check**: typescript-goの移植、tsc 7.1より最大**3.7倍**速い
- **bun lint**: **1,048ルール**、既存のeslint.configを読める
- **bun fmt**: Prettier互換のフォーマッター
- **bun test**がVitest形式のテストを、vitestなしで実行
- zlibやbrotliなど**16のC/C++ライブラリをRustに置き換え**
- Bun.serve()とbun buildは**既定で本番モード**に変更

---

### 🛠 トピック3: GitHub Apps、Actionsのワークフローを資格情報として信頼
📅 2026年12月18日公開（出典: GitHub Changelog）

GitHub Appsが、GitHub Actionsの**OIDCトークン**を資格情報として受け入れるようになりました（パブリックプレビュー）。アプリの**秘密鍵をActionsのシークレットに保存しなくて済みます**。

- 実行時にOIDCトークンを**短命のインストールアクセストークン**に交換
- 組織オーナーかアプリ管理者が**ワークロードフェデレーションポリシー**を作成
- ポリシーで、リポジトリ・ワークフローファイル・ブランチ・イベント種別を指定
- **actions/create-github-app-token v3.5.0以降**を使う
- client-idを渡し、private-keyは省略、**id-token: write**を付与

| 変更前 | 変更後 |
| --- | --- |
| 秘密鍵をシークレットに保存・ローテーション | OIDCトークンを実行時に交換 |
| private-key を指定 | client-id のみ、id-token: write を付与 |

- ポリシーは**1アプリ最大10個**、1ポリシーで1ワークフロー・1ブランチ
- 対象は**所有組織にだけ入れられるプライベートアプリ**のみ
- 発行元は今のところGitHub Actionsだけ（今後拡張予定）

---

## まとめ

- **生成AI:** Claude Opus 5.6とSonnet 5.6は料金据え置き。ただしthinking無効化やtemperature指定は**エラーに**なるので移行前に確認
- **Web:** Bun 1.5のbun compileは起動・メモリで有利。型のないコードやevalは遅くなる場合あり
- **インフラ・DevOps:** GitHub Appsの秘密鍵をシークレットに置かずに済む。まずは1つのワークフローで試す価値あり
