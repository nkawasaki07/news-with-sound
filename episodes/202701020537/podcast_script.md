## AIとWebの最前線 デイリーニュースキャスト
**2027年1月2日（土）** ｜ 本日のトピック: 3件 ｜ サブテーマ: インフラ・DevOps

新年最初の土曜日は、**画像生成AI**・**独自エンジンのブラウザ**・**Kubernetesのドレイン状況の見える化**の3本です。

---

### トピック1: アリババ、画像の生成と編集を1つでこなすQwen-Image-3.5を公開
📅 2026年12月30日公開（出典: XenoSpectrum、Alibaba Cloud Model Studio）

アリババのQwenチームが、画像の**生成と編集を1つのモデル**で行うQwen-Image-3.5を発表しました。参照画像の上限が増え、料金は下がっています。

| 変更前（Qwen-Image-3.0） | 変更後（Qwen-Image-3.5） |
| --- | --- |
| 参照画像は最大**3枚** | 参照画像は最大**10枚** |
| 1K画像（文章のみ）**0.030ドル** | 1K画像（文章のみ）**0.012ドル** |

- モデルIDは **qwen-image-3.5**（国際版・グローバル版）
- 既定ではプロンプトを自動で書き換えるエージェントモードがオン
- consistent_edit を true にすると連続編集モード
- **100回超**の編集でも一貫性を保つとアリババが説明（検証の詳細は非公開）
- force_rgba で背景が透明なRGBA画像を出力
- 透明背景と連続編集は**併用できない**
- 東京リージョンでも利用可。重みの公開はなく**APIのみ**

---

### トピック2: 独自エンジンのブラウザLadybird、Windows版アルファを公開
📅 2026年12月30日公開（出典: SiliconANGLE）

Chromium・WebKit・Geckoを使わずゼロから作るブラウザLadybirdが、**Windows版のアルファ**を公開しました。当初はもっと後の予定でしたが、要望が多く前倒しされました。

- バージョンは **2026.53.0** から
- 対象は **Windows 10以降のx64** パソコン
- 描画はDirect3D、動画はGPUでデコード
- Windowsのスペルチェック・メディア操作と連携
- Webコンテンツはサンドボックスで隔離、自動更新に対応
- 11月23日のmacOS・Linux版アルファでは最初の8日間で**3,700件**超の報告
- アルファ版のため**セキュリティの保証はなし**

---

### 🛠 トピック3: Kubernetes 1.38、kubectl drainの進み具合をNodeの状態に書き込む機能
📅 2026年12月31日公開（出典: Kubernetes公式ブログ）

Kubernetes 1.38のアルファ機能として、kubectl drain が進み具合を **DrainInProgress** と **Drained** という2つのNodeのコンディションに書き込めるようになりました。これまでReadyやtaintだけでは「いまドレイン中か」を他のツールから判断できませんでした。

- 機能フラグ **NodeLifecycleConditions**（アルファ・既定は無効）を関係コンポーネントで有効化
- 環境変数 **KUBECTL_DRAIN_NODE_CONDITIONS=true** を付けて drain・uncordon を実行
- 開始時は DrainInProgress=True、条件を満たすと Drained=True
- 失敗・中断・uncordon では両方 False（理由は KubectlDrainFailed など）
- 書き込みには nodes/status の **patch 権限**が必要
- Drained=True は「Podゼロ」や「停止してよい」の意味ではない
- kubectl が異常終了すると DrainInProgress=True が残ることがある
- 標準のコントローラーはこの状態を見て動作を変えない

---

## まとめ

- **生成AI**: Qwen-Image-3.5は参照画像**10枚**・1K画像**0.012ドル**。重みはなくAPIのみ
- **Web**: LadybirdがWindows 10以降のx64に対応。独自エンジンでの表示確認に使える
- **インフラ・DevOps**: Kubernetes 1.38でドレイン状況をNodeコンディションとして共有できる（アルファ）

今年も開発者に役立つ最新情報をお届けしていきます。良い週末を！
