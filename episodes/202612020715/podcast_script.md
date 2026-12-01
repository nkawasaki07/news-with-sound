## AIとWebの最前線 デイリーニュースキャスト
**2026年12月2日（水）** ｜ 本日のトピック: 3件 ｜ サブテーマ: プログラミング言語

本日は、AmazonのオープンウェイトモデルErgo、ブラウザで本物のLinuxカーネルを動かすunkernel 0.3、Kotlin 2.5.0-RC2の3本です。

---

### トピック1: Amazon、コーディングエージェント向けのオープンウェイトモデル「Ergo」を公開
📅 2026年12月1日公開（出典: Hugging Face モデルカード、VentureBeat）

AmazonがAWS re:Invent 2026で**オープンウェイトモデル「Ergo」**を発表し、重みをHugging Faceで公開しました。コーディングエージェントや知識作業向けで、Bedrockでもすぐ使えます。

- 総パラメータ**1.1兆**、1トークンで動くのは約**550億**（MoE）
- 256の専門家から8つ＋共有1つを使う構成
- 文脈長**100万トークン**、最大出力**12万8千トークン**
- 入力はテキストのみ。推論（思考）は常時オン
- vLLM・SGLangに初日から対応、Kiroでも利用可能
- 重みのサイズはMXFP4で**626GB**、BF16で2.22TB

| 項目 | Amazon Bedrockでの条件 |
|---|---|
| 入力 | **100万トークンあたり1ドル**（キャッシュ0.03ドル） |
| 出力 | **100万トークンあたり3ドル** |
| 速度 | 通常 毎秒**400トークン超**／Turbo 毎秒約**2,200トークン**（限定プレビュー、料金未定） |

- ライセンスは独自の**Ergo Open-Weights License**（Apache 2.0ではない）
- 年間売上**2,000万ドル**超のモデル提供事業者は別契約が必要
- ベンチは主に**Amazon自身の測定**。DeepSWE **74.2**、Terminal-Bench 4.0 **46.2**（Kimi K3.1 Proは63.3）
- Amazonは一発生成より**テストと検証を回す使い方**を推奨

---

### トピック2: ブラウザで本物のLinuxカーネルを動かす「unkernel」0.3、USBやBluetoothに対応
📅 2026年11月29日公開（出典: unkernel GitHub Releases、gihyo.jp）

LinuxカーネルをWebAssemblyにコンパイルしてブラウザで動かす**unkernel**が0.3を公開。**ブラウザのWeb API経由で実機のハードウェアにつながる**ようになりました。

| Web API | Linux側で見えるもの |
|---|---|
| Web Serial | シリアルポート /dev/ttyACM0〜3 |
| WebUSB | USBホスト（FTDI・CP210x・CH341・PL2303対応） |
| Web Bluetooth | hci0（コントローラー接続時） |
| カメラ（WebCodecsでH.264） | /dev/video0（V4L2） |

- マイク入力にも対応（Settingsか ?mic=0 で切替）
- JavaScript実装の**Tailscale**でtailnetに参加可能
- 永続ディスクは**IndexedDB→OPFS**へ移行（ワーカーモード）
- squashfs・erofs・FAT・exFAT・iso9660を追加
- カーネルは約**70ミリ秒**で/initに到達
- **npm install unkernel** でNode・ブラウザ用SDK、npx unkernelでも起動
- 必要条件は**JSPI**対応ブラウザ（Chrome/Edge 137以降、Firefox 153以降、Safari 27以降）
- 制限: CPUは1つ、IPv6なし、外部からの接続は受けられない

---

### 💻 トピック3: Kotlin 2.5.0-RC2公開、companionブロックや値で比較するvalueクラスを試せる
📅 2026年11月25日公開（出典: Kotlin公式ドキュメント「What's new in Kotlin 2.5.0-RC2」）

JetBrainsが**Kotlin 2.5.0の2つ目のリリース候補（RC2）**を公開しました。正式版は**2026年12月**予定です。

- **companionブロック**（実験的）: オブジェクトなしで静的メンバーを宣言
- JVMでは@JvmStaticなしで静的メンバーになる
- **完全なvalueクラス**（実験的）: 参照ではなく**値で比較**
- equals・hashCode・toStringを自動生成、copyはなし
- 有効化は -Xcompanion-blocks-and-extensions と -Xfull-value-classes
- Kotlin/JSに**es2020ターゲット**（BigIntも設定なしで利用）
- **Swiftエクスポート**がBetaに、新DSL export { swift {} }
- **Java 28**バイトコードの生成に対応

| 変更前（Kotlin 2.4） | 変更後（Kotlin 2.5.0-RC2） |
|---|---|
| 古いJDKでもコンパイラを実行できた | **JDK 17未満でコンパイラ実行時にエラー** |
| 静的メンバーはcompanion object＋@JvmStatic | companionブロックで直接宣言（実験的） |

- 一時回避は -Xallow-pre-17-runtime-jdk（2.5.20か2.6.0で削除予定）
- 試すにはビルドスクリプトで version "2.5.0-RC2" を指定

---

## まとめ

- **生成AI**: AmazonのErgoは1.1兆パラメータのオープンウェイトモデル。独自ライセンスで、ベンチは発表元の値
- **Web**: unkernel 0.3はWeb Serial・WebUSB・Web Bluetoothで、ブラウザ内のLinuxが実機とつながる
- **プログラミング言語**: Kotlin 2.5.0-RC2でcompanionブロックとvalueクラスを試せる。正式版前にJDK 17以上か確認を
