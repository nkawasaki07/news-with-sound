## AIとWebの最前線 デイリーニュースキャスト
**2026年12月16日（水）** ｜ 本日のトピック: 3件 ｜ サブテーマ: プログラミング言語

本日は、並列ツール呼び出しに対応した **DeepSeek-V4.1-Flash-1214**、fetchLater()追加とunload廃止が入った **Safari Technology Preview 258**、そして ?? 演算子を試せる **Python 3.16.0 alpha 3** をお届けします。

---

### トピック1: DeepSeek、V4.1-Flash-1214を公開　並列ツール呼び出しとPC操作に対応
📅 2026年12月14日公開（出典: DeepSeek公式 API Docs、MarkTechPost）

DeepSeekが高速モデルの改良版 **DeepSeek-V4.1-Flash-1214** を公開し、Web・アプリ・APIで提供を始めました。エージェント用途に向けて、**並列ツール呼び出し** と **コンピューター操作** を強化しています。

| 変更前（V4.1-Flash-1017） | 変更後（V4.1-Flash-1214） |
| --- | --- |
| ツール呼び出しは1回ずつ | 独立した複数の呼び出しを **1回の往復** で発行 |
| Terminal-Bench 4.1: **39.2** | Terminal-Bench 4.1: **61.1**（自己申告） |
| OSWorld V2.1: **74.9** | OSWorld V2.1: **83.3**（自己申告） |

- APIのモデルIDは **deepseek-flash** のまま
- 呼び出し方法と価格は **変更なし**（自動で1214に切り替わる）
- 出力の長さは1017と同程度で、作業時間を短縮
- 構成は **552B** のMoE本体＋196BのEngramメモリ
- 動くパラメータはprefill 8B・decode 16B
- 文脈は **100万** トークン、最大出力は **384K** トークン
- 重みは **MIT License** でHugging Face・ModelScopeに公開
- 自前運用はvLLMで最小 **614GB** のVRAMが必要

**コンピューター操作**
- 画面を読み、クリック・入力・スクロールの位置を決める
- 実際の操作はクライアント側が実行し、結果を返す
- 対応クライアント: DeepSeek Harness・Codex・Claude Code・OpenCode
- 動作環境は **macOS 14以降** か **Windows 11 x64**（WSLは非対応）
- ベンチマークはすべて **DeepSeekの自己申告**

---

### トピック2: Safari Technology Preview 258、fetchLater()を追加しunloadイベントを廃止
📅 2026年12月10日公開（出典: WebKit公式ブログ）

AppleのWebKitチームが、開発者向けプレビュー版 **Safari Technology Preview 258** を公開しました。ページ離脱時の送信に使う **fetchLater()** が加わり、**unloadイベントのサポートが削除** されています。

| 変更前 | 変更後 |
| --- | --- |
| unloadイベントで離脱時に送信 | unloadは **削除**、fetchLater()で送信を予約 |
| scroll-snap-margin-* の別名が使える | 別名を **削除**（scroll-margin-* を使う） |

- 対象は **macOS Golden Gate** と **macOS Tahoe**
- **fetchLater()** と **FetchLaterResult** を追加
- fetchLater()はページ終了時や指定時間後にブラウザが送信
- link rel="preload" が **サブリソース完全性（SRI）** を検証
- アクセシブルネームがdisplay: contentsで途切れる不具合を修正

**CSS・Canvasの新機能**
- background-clip: **text border-area** に対応
- CSSのURLリクエスト修飾子 **integrity()** に対応
- ブロックコンテナで **white-space-trim: discard-inner** に対応
- 参照ボックス **half-border-box** に対応
- @importとSVGフィルターのURLでリクエスト修飾子が使える
- Canvasに **CanvasToneMapping** を追加

---

### 💻 トピック3: Python 3.16.0 alpha 3が公開予定日に登場、??演算子を試せる最初のアルファに
📅 2026年12月15日公開（出典: python.org、TecAdmin、Real Python）

Python 3.16の3番目のアルファ版が、予定日の12月15日に公開されました（python.orgのalpha 1ページに「3.16.0a3に置き換え」と表示）。11月24日に承認された **None合体演算子 ??** を初めて試せるアルファになる見込みです。

| or を使う場合 | ?? を使う場合 |
| --- | --- |
| 0・空文字列・空リスト・Falseでも既定値になる | **Noneのときだけ** 既定値になる |
| timeout = 0 → timeout or 30 は **30** | timeout = 0 → timeout ?? 30 は **0** |

- 提案は **PEP 824**、運営委員会が **2026年11月24日** に承認
- 右辺は必要なときだけ評価される（遅延評価）
- 連結でき、最初のNoneでない値で止まる
- or・andより結合が弱く、混ぜるときは括弧が推奨
- 代入形の **??=** は承認の条件として見送り
- ?. と ?[ ] の **PEP 823** はまだ審議中
- mainへの取り込みは **alpha 2の後**（alpha 2ではSyntaxError）
- alpha 3への収録は報道ベースの **見込み**

**今後の予定（PEP 826）**
- alpha 4: **2027年1月12日**
- beta 1（機能凍結）: **2027年5月4日**
- 正式版: **2027年10月5日**
- アルファ版は **本番環境での利用は非推奨**

---

## まとめ

- **生成AI**: DeepSeek-V4.1-Flash-1214は同じ deepseek-flash のまま中身が更新。並列ツール呼び出しとコンピューター操作が加わった
- **Web**: Safari TP 258でfetchLater()が入り、unloadは削除。離脱時の計測送信は置き換えを検討したい
- **プログラミング言語**: Python 3.16の ?? はNoneだけを補う演算子。alpha 3で挙動を確かめられる見込み
