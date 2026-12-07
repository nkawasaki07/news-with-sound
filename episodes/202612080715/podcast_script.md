## AIとWebの最前線 デイリーニュースキャスト
**2026年12月8日（火）** ｜ 本日のトピック: 3件 ｜ サブテーマ: インフラ・DevOps

本日は、**オープンなWebエージェント**、**エージェント対応のUI開発ツール**、**Docker Desktopの新しい仮想化基盤**の3本です。

---

### トピック1: Ai2、ブラウザを操作するオープンなWebエージェント「MolmoWeb 2」を公開
📅 2026年12月2日公開（出典: Let's Data Science、nocode.mba AI Release Tracker）

Ai2が、スクリーンショットを見てブラウザを操作するビジュアルWebエージェント「MolmoWeb 2」を公開しました。**重み・学習データ・学習コード**がまとめて公開されています。

- サイズは**4B・9B・27B**の3種類
- 4B・9BはQwen3.5、27BはQwen3.6-27Bがベース
- 教師あり学習2段階の後、実サイトで強化学習
- 27BのOnline-Mind2Web: **64.8%→75.3%**（強化学習後）
- 4B・9Bは強化学習後で**60.3%・66.8%**
- 拒否すべき依頼への対応（WebTailBench-Refusals）は**61.9%→95.5%**
- 数値は**Ai2自身の評価**（審査はGPT-6 Luna）

| 項目 | 内容 |
| --- | --- |
| 入力 | タスク、直近30ステップの履歴、現在のスクリーンショット |
| 出力 | 考えと、computer_useツール呼び出し1回 |

- 実行には**GPUマシンとvLLM**が必要（vllm 0.19.1を指定）
- **--chat-template を渡さない**。別テンプレートだとスコアが黙って下がる

---

### トピック2: Storybook 11が登場、コーディングエージェント向けの公式スキルを搭載
📅 2026年12月1日公開（出典: Storybook公式ブログ）

UIコンポーネント開発ツールStorybookの**バージョン11**が公開されました。テーマは「人とエージェントが共有するUI工房」です。

- Claude Code・Codex向けプラグインで**公式スキル**を提供
- スキルは component-docs・write-stories・test-stories・ui-review
- **npx storybook tools** でブラウザなしに情報を取得
- 型安全なファクトリー形式の新ストーリー形式**CSF 4**
- 変更されたUIの状態を一覧できる**UIレビューページ**
- パッケージは**29%小さく**、文脈の受け渡しは最大**19倍**高速（発表元の値）
- MCPサーバーも引き続きサポート

| 変更前（CSF 3） | 変更後（CSF 4） |
| --- | --- |
| オブジェクトをexportする形式 | preview.meta() と meta.story() のファクトリー関数 |
| アドオンのパラメータは型が弱い | アドオンが型を拡張でき、a11y設定も型付き |

- アップグレード: **npx storybook@latest upgrade**
- CSF 4への移行: **npx storybook automigrate csf-factories**（旧形式も動作）

---

### 🛠 トピック3: Docker Desktopの自社製仮想化基盤「Docker VMM」が正式版に
📅 2026年12月1日公開（出典: Docker公式ブログ、窓の杜）

Dockerが、自社開発の仮想化基盤「Docker VMM」を**Docker Desktop 4.101**で一般提供しました。Windows（x86系）・macOS・Linuxに対応します。

| 変更前（OSごとの既存基盤） | 変更後 |
| --- | --- |
| Windows: WSL 2 / Hyper-V | Docker VMM（全OS共通） |
| macOS: Apple Virtualization framework | Docker VMM |
| Linux: QEMU | Docker VMM |

- 起動直後のコード検索: WSL 2比**19.5倍**、Hyper-V比**7.0倍**
- 同じ検索がMacでは**2.6倍**
- git worktree add: WSL 2比**6.8倍**、Macで**2.2倍**
- 数値は**Docker自身の計測**（PostHogリポジトリ、中央値）
- 使い終わったメモリを**ホストへ返却**
- 新規インストールの既定へ**段階的に切り替え**
- 既存ユーザーは**今の基盤のまま**。設定 > General > Virtual Machine Options で切り替え
- 従来の基盤（WSL 2・Hyper-V等）も引き続きサポート

---

## まとめ

- **生成AI**: MolmoWeb 2は学習コードまで公開。自前のWebエージェント研究の土台になるが、ベンチはAi2自身の評価
- **Web**: Storybook 11はエージェントにUIの作法を教える方向へ。まずはupgradeとCSF 4の自動移行を試す
- **インフラ・DevOps**: Docker VMMは正式版に。既存環境は自動では切り替わらないので、速度が気になる人は設定から試す
