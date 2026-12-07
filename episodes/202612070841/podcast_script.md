## AIとWebの最前線 デイリーニュースキャスト
**2026年12月7日（月）** ｜ 本日のトピック: 3件 ｜ サブテーマ: セキュリティ

本日は、Qwen4初のオープンウェイト**Qwen4-35B-A3B**、Cloudflare Pages対応を終えた**SvelteKitのadapter-cloudflare 9.0**、悪用が確認された**Movable Typeの緊急脆弱性（CVE-2026-125615）**の3本です。

---

### トピック1: Alibaba、Qwen4初のオープンウェイト「Qwen4-35B-A3B」をApache 2.0で公開
📅 2026年12月4日公開（出典: Hugging Faceブログ、Qwen公式モデルカード）

AlibabaのQwenチームが、Qwen4シリーズで**初めて重みを公開**したモデル**Qwen4-35B-A3B**をHugging Faceで公開しました。ライセンスは**Apache 2.0**です。

- 総**35B**、アクティブ**3B**のMoE（モデルカード値）
- n-gram埋め込み等を含む全体は**57B**
- 文脈長はネイティブで**約100万**トークン（1,048,576）
- 入力はテキスト・画像・動画、出力はテキスト
- transformers・llama.cpp・vLLM・SGLangで初日から利用可能
- BF16・FP8・GGUF（Q4_K_M等）のチェックポイントあり
- `reasoning_effort` は xhigh / high / low / off（既定high）
- vLLM（H200 1枚・BF16）で単一リクエスト**約330**トークン/秒（Hugging Face測定）
- ベンチは主にQwen側・コミュニティの測定値

---

### トピック2: SvelteKitのCloudflareアダプター9.0でPages対応終了、公式Bunアダプターも登場
📅 2026年12月1日公開（出典: Svelte公式ブログ「What's new in Svelte: December and November 2026」）

Svelte公式ブログが11〜12月のアップデートまとめを公開しました。**Cloudflare Pagesへの対応が削除**され、Workersが前提になります。

- adapter-cloudflare **9.0**で**Cloudflare Pages対応を削除**（破壊的変更）
- adapter-auto **9.0**はWorkers向けにビルド（破壊的変更）
- `fallback` オプション削除、`assets.not_found_handling` へ
- `paths.assets` の指定はエラーに
- 単体Bunサーバーを出力する公式**adapter-bun 1.0**が登場
- SvelteKit **3.1**でCSPの report-sha256 等に対応
- `sv add devtools` でDevToolsを公式アドオンとして追加

| 変更前（adapter-auto 9.0より前） | 変更後（adapter-auto 9.0） |
|---|---|
| Cloudflare Pages向けにビルド | Cloudflare Workers向けにビルド |

---

### 🔒 トピック3: Movable Typeに認証不要のOSコマンドインジェクション（CVE-2026-125615）、悪用を確認
📅 2026年12月1日公開（出典: JPCERT/CC、窓の杜）

Movable Typeのインストール用スクリプト**mt-wizard.cgi**に、**ログインなしで任意のOSコマンドを実行**される脆弱性が見つかりました。シックス・アパートは**実際の攻撃を確認**しています。

- CVSSは3.0で**9.8**、4.0で**9.3**（JVN#73624238）
- 影響: 9.3.1以前・9.0.11以前・8.8.7以前（Advanced含む）
- Premiumは9.3.1以前・9.0.11以前・2.19以前
- サポート終了の**3.3以降の全バージョン**も影響（修正版なし）
- Movable Type Cloudは12/1のメンテナンスで修正済み
- 回避策: **mt-wizard.cgiを削除**
- アクセスログでmt-wizard.cgiへの不審なリクエストを確認
- 更新はDBをバックアップし、別ディレクトリへ新規設置が推奨

| 変更前（影響あり） | 変更後（修正版） |
|---|---|
| Movable Type 9.3.1 / 9.0.11 / 8.8.7 以前 | **9.3.2 / 9.0.12 / 8.8.8** |
| Premium 9.3.1 / 9.0.11 / 2.19 以前 | **9.3.2 / 9.0.12 / 2.20** |

---

## まとめ

- **生成AI**: Qwen4初のオープンウェイトがApache 2.0で登場。約100万トークン文脈のMoEを手元で試せる
- **Web**: SvelteKitのCloudflareアダプター9.0でPages対応が終了。Pages運用中なら更新前にWorkers移行を
- **セキュリティ**: Movable Typeの緊急脆弱性は**悪用中**。今日中に更新、無理ならmt-wizard.cgiを削除

今週も良い一週間を。
