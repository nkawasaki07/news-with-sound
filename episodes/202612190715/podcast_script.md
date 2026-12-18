## AIとWebの最前線 デイリーニュースキャスト
**2026年12月19日（土）** ｜ 本日のトピック: 3件 ｜ サブテーマ: インフラ・DevOps

本日は、Mistral AIの新オープンウェイトモデル、Next.jsの12月セキュリティリリース、そしてKubernetes 1.38の3本です。

---

### トピック1: Mistral AI、NVIDIAと共同開発した「Mistral 5 Nano」「Flash」をプレビュー公開
📅 2026年12月17日公開（出典: Mistral AI公式ブログ）

Mistral AIが、新ファミリー **Mistral 5** の最初の2モデルを**オープンウェイトのプレビュー**として公開しました。NVIDIAと共同で事前学習しており、重みはHugging Faceで入手できます。

| モデル | 総パラメータ | 動く部分（MoE） | 入力 / 出力（100万トークン） |
|---|---|---|---|
| Mistral 5 Nano | **95B** | **7B** | 0.105ドル / 0.30ドル |
| Mistral 5 Flash | **422B** | **24B** | **0.21ドル** / **0.60ドル** |

- Nanoは**Hopper世代GPU 1枚**で動作（発表元の説明）
- モデルIDは mistral-5-flash と mistral-5-nano
- API・OpenRouter・Mistral Vibe（有料ユーザー）で利用可
- ライセンスは**Mistral Ecosystem Open-Weight 5（修正MIT）**
- 大きな収益を上げる企業やホスティング事業者は別条件
- Artificial Analysis指標でFlash **40.4**、Nano 35.6
- 社内評価のコーディング課題でFlash 77%（Mistral測定）
- 悪意あるサイバー要求の拒否を強化、攻撃的用途は審査制

**ポイント**: あくまで**プレビュー版**で、今後も改良予定と発表されています。

---

### トピック2: Next.js、12月のセキュリティリリース16.5.2と15.5.31を公開
📅 2026年12月15日公開（出典: Next.js公式ブログ）

Next.jsチームが、12月1日に予告していたセキュリティリリースを公開しました。**8件**の脆弱性（High **5件**・Medium **3件**）を修正しています。

- 修正版は **16.5.2**（Active LTS）と **15.5.31**（Maintenance LTS）
- High: Server Actionのリダイレクト連鎖で認証情報が漏えい
- High: distDirが公開ディレクトリと重なると暗号鍵が露出
- High: ストリーミングRoute HandlerへのHEADでメモリ枯渇
- High: 細工したTIFF・縦横比が極端なPNGで画像最適化がDoS
- Medium: 外部オリジンのLinkプリフェッチでXSS
- Medium: 重複クエリでProxy（ミドルウェア）の認可を回避
- Medium: Turbopackのフォント取得が危険な認証局を信頼

| 変更前 | 変更後 |
|---|---|
| Proxyのすり抜けは脆弱性として扱う | Proxyのすり抜けは**通常のバグ**として扱う |

**ポイント**: 公式は「Proxyは認可の境界ではない」とし、認可チェックはServer Components・Server Actions・Route Handler・データアクセス層で行うよう勧めています。

---

### 🛠 トピック3: Kubernetes 1.38「The Lotus of the Heart」リリース、Podレベルのリソースが安定版に
📅 2026年12月16日公開（出典: Kubernetes公式ブログ、vinish.dev）

今年最後のKubernetesリリースです。機能強化は**69件**（Stable **12**・Beta **28**・Alpha **29**）でした。

- **Podレベルのリソース**が安定版、spec.resourcesでPod全体の枠を指定
- Podを作り直さずに枠を変える**インプレース・リサイズ**も安定版
- DRAのデバイス分割（GPUの一部を要求）などが安定版に
- kubectlのexec・attach・cp・port-forwardはWebSocketが標準
- KUBECTL_REMOTE_COMMAND_WEBSOCKETS等の環境変数は効果なし
- metrics.k8s.io/v1alpha1等を削除、v1へ移行
- DynamicResourceAllocationなど安定済みフィーチャーゲートを削除
- アルファで実行中Podへのコンテナ追加（Dynamic Pods）が登場

| 変更前 | 変更後 |
|---|---|
| kubectlのストリーミングはSPDYへ切り戻し可 | WebSocket標準、API server・kubeletの切り替えは無効化不可 |

**ポイント**: アップグレード前に、削除されたAPIバージョンやフィーチャーゲート、不要になった環境変数をスクリプトやCIから取り除いておきましょう。

---

## まとめ

- **生成AI**: Mistral 5 Nano・Flashで、GPU 1枚でも動く大型オープンモデルの選択肢が広がった。ライセンス条件とプレビュー版である点に注意
- **Web**: Next.jsは16.5.2／15.5.31へ早めに更新。認可はProxyではなくデータの近くで
- **インフラ・DevOps**: Kubernetes 1.38でPodレベルのリソースが安定版。削除APIの確認を忘れずに

良い週末をお過ごしください。
