## AIとWebの最前線 デイリーニュースキャスト
**2026年12月14日（月）** ｜ 本日のトピック: 3件 ｜ サブテーマ: セキュリティ

本日は、Googleの文字起こし専用モデル、ZedのRust製UIフレームワーク「GPUI」の独立、そしてIISの悪用済み脆弱性への緊急パッチをお届けします。

---

### トピック1: Google、文字起こし専用の「Gemini Transcribe 1」と「Transcribe Live 1」を公開
📅 2026年12月10日公開（出典: Google公式ブログ、Impress Watch、labmemo）

Googleが、録音済み音声向けの **Gemini Transcribe 1** と、リアルタイム向けの **Gemini Transcribe Live 1** を発表しました。Gemini 3.5 Transcribeの後継で、Gemini APIとGoogle AI Studioから使えます。

- Transcribe 1は1リクエストで最長 **8時間** の音声を処理
- 対応言語はTranscribe 1が **93言語**、Live 1が **88言語**
- 両モデルとも **カスタム語彙を最大1,000語** 登録できる
- 話者分離は最大 **8人**、ただし **15分未満の録音** に限る
- Transcribe 1は単語単位のタイムスタンプに対応
- 処理速度はGemini 3.5 Transcribe比で **約30%高速**（Google発表）
- モデルIDは gemini-transcribe-1 と gemini-transcribe-live-1

| 変更前（Gemini 3.5 Transcribe） | 変更後（Gemini Transcribe 1） |
| --- | --- |
| 最大音声長 **1時間**（話者分離・タイムスタンプ使用時は30分） | 最大音声長 **8時間** |

- Live 1は8kHzの電話音声にも対応、Pipecat・LiveKitなどが統合予定
- Voice Arenaのストリーミング部門で誤り率1位などの順位は **Googleの発表値**

---

### トピック2: Zed、Rust製UIフレームワーク「GPUI」を独立リポジトリで公開、ブラウザでも動作
📅 2026年12月9日公開（出典: Zed公式ブログ、Phoronix、AlphaSignal）

コードエディタZedの画面を描くGPU駆動のUIフレームワーク **GPUI** が、Zed本体から **専用リポジトリ** に切り出されました。同じRustコードを **WebAssemblyにコンパイルしてブラウザで動かせる** ようになったのが大きな変化です。

- ライセンスは **Apache 2.0**、ドキュメントとショーケースは gpui.rs
- crates.ioで新版（**v0.3.0**、AlphaSignal報道）を公開、cargo add gpui で導入
- 対象はmacOS・Windows・Linuxと **WebAssembly（ブラウザ）**
- リポジトリに **AGENTS.md** とコーディングエージェント向けスキルを同梱
- バグ修正・ドキュメント・例は随時受け付け、新しいコア機能はまず議論から
- ZedとDeltaは外部依存としてGPUIを利用する形に移行

| 変更前 | 変更後 |
| --- | --- |
| Zedのモノレポ内の一部 | 独立リポジトリ・独立サイト（gpui.rs） |
| デスクトップ向け | デスクトップ＋ブラウザ（WebAssembly） |

- 注意: まだ **1.0前**。版ごとに互換性のない変更が入りうる（公式README）

---

### 🔒 トピック3: Microsoft、IISの悪用済み脆弱性CVE-2026-105519を定例外で緊急修正
📅 2026年12月10日公開（出典: Microsoft MSRC、BleepingComputer、The Hacker News）

Microsoftが、IISの脆弱性 **CVE-2026-105519** を月例更新を待たずに修正しました。**すでに悪用されており**、12月8日に修正されたNemesIIS（CVE-2026-142748）の調査中に見つかったものです。

- CVSSは **8.1**、Microsoftの評価は「緊急（Critical）」
- 原因はパスの同一性判定の不備（path equivalence）
- 条件: **ASP.NETフォーム認証** ＋ **設定ファイルによるアクセス制限** を使うアプリ
- 認証不要・ユーザー操作不要で、細工したリクエスト1つで攻撃可能
- 影響は構成次第で、制限回避・情報漏えい・DoS・リモートコード実行
- Censysによると、フォーム認証らしきログインを持つIISは約7万2,000台（脆弱台数ではない）
- CISAがKEVに追加し、連邦機関の対応期限は **12月13日**

| 誤解しやすい点 | 正しくは（MSRCの案内） |
| --- | --- |
| 12/10の緊急更新だけでよい | 12/10の更新は12/8のWindows月例分を含むが、**.NET FrameworkのNemesIIS修正は含まない** |
| 適用すれば完了 | **再起動後** に保護が有効。両方の更新を確認する |

- 侵害が疑われる場合は、ASP.NETのマシンキー流出を調べてローテーションする

---

## まとめ

- **生成AI**: Gemini Transcribe 1は8時間・93言語・カスタム語彙1,000語。話者分離は15分未満の録音に限る点に注意
- **Web**: GPUIが独立し、Rust製UIをデスクトップとブラウザで共有できる道が開けた。ただし1.0前
- **セキュリティ**: IISを運用しているなら、12/8の.NET Framework更新と12/10の緊急更新の **両方** と再起動を今日中に確認
