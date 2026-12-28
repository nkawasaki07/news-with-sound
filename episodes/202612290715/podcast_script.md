## AIとWebの最前線 デイリーニュースキャスト
**2026年12月29日（火）** ｜ 本日のトピック: 3件 ｜ サブテーマ: インフラ・DevOps

年末の静かな時期ですが、手元の環境に効く発表が3つ届きました。Ant Groupの**大型マルチモーダルモデルのMIT公開**、Svelteのライブラリ作成ツールの**メジャーアップデート**、そしてKubernetesの**Pod単位のプロセス数上限**です。

---

### トピック1: Ant Group、Ling-3.3-flashをMITライセンスで公開
📅 2026年12月25日公開（出典: Hugging Faceモデルカード、pasqualepillitteri.it）

Ant GroupのAI研究部門inclusionAIが、オープンウェイトのマルチモーダルモデル**Ling-3.3-flash**をHugging Faceで公開しました。12月7日に出たLing-3.2-flashと同じ規模のまま、性能を引き上げた後継です。

- 総パラメータ**560B**（モデルカードの表では564B）、1トークンで動くのは**25B**のMoE
- 入力はテキスト・画像・動画、出力はテキスト。文脈長は**100万**トークン
- ライセンスは**MIT**。アクセス申請なしでダウンロードできる
- 思考モードは既定でオン、リクエストごとにオフにできる
- 推論はSGLangとvLLMに対応。下書きモデルを使う投機的デコーディング「DSpark」も用意
- SGLangでは141GB級GPU（H200/B200）**8枚**、またはGB300 **4枚**が目安
- 重みは約**567GB**（報道）。API料金はまだ公表されていない

| 指標（inclusionAI発表値） | Ling-3.2-flash → Ling-3.3-flash |
|---|---|
| Artificial Analysis Intelligence Index v5.1.1 | 30 → **41** |
| AA-Omniscienceの幻覚率 | 34.7% → **20.8%** |
| GDP.pdf（全要件を満たした割合） | 24.8% → **38.0%** |

数値はすべて**inclusionAIの発表値**で、一部のベンチマークは作成側がタスクを修正し、Claude Codeを実行環境として測っています。

---

### トピック2: SvelteKitのライブラリ作成ツール、@sveltejs/package 4.0.0公開
📅 2026年12月22日公開（出典: SvelteKit GitHub Releases、Releasebot）

Svelteの部品ライブラリをビルドする**@sveltejs/package**（svelte-packageコマンド）のメジャー版**4.0.0**が公開されました。出力の構成が変わるため、**ライブラリ作者はpackage.jsonのexportsを直す必要**があります。

- 実行用ファイルは**dist/src**、型定義は**dist/types**に分けて出力
- 必須環境: Node.js **^24.22.0**か**26.9.0**以降、Svelte 5以降、TypeScript **7.1**以降（--no-typesでも）
- 相対importのTypeScript拡張子は常に書き換えられる
- 手書きの型定義を生成物が上書きしそうになると、ビルドが失敗する
- 4.0.1でTypeScriptを直接の依存にし、TypeScript 6を併用する構成でも動くよう修正

| 変更前（3.x） | 変更後（4.0） |
|---|---|
| 実行用と型定義を dist にまとめて出力 | dist/src と dist/types に分けて出力 |
| 旧来のトップレベル svelte フィールドも確認 | exports の svelte 条件だけを使う |
| SvelteKit の files.lib・alias 設定を参照 | 無視。--input とサブパスimportを使う |
| プリプロセッサーで .svelte を変換 | 廃止。.svelte はimport書き換えのみでコピー |

同じ日に**SvelteKit 3.7.0**も公開され、$app/formsの**enhanceをアタッチメントとして使える**ようになりました。

---

### 🛠 トピック3: Kubernetes 1.38、Pod単位のPID上限がアルファに
📅 2026年12月23日公開（出典: Kubernetes公式ブログ、KEP-6063）

Kubernetes公式ブログが、1.38で入ったアルファ機能**Pod単位のPID（プロセスID）上限**を解説しました。これまでは**1.14**から使えるkubeletのpodPidsLimitで、全Pod一律の上限しか決められませんでした。

- 機能ゲート**PerPodPIDLimit**を有効にすると使える（既定は無効）
- Podの **spec.resources.limits.pids** に上限を書く。requestsの指定はAPIサーバーが拒否
- 実際に効くのは、**Podの値とノードの値のうち小さい方**
- AIエージェントのサンドボックスなど、信頼できないPodは厳しく絞り、フォーク爆弾からノードを守れる
- 監視エージェントやログ収集、サービスメッシュのプロキシには余裕を持たせられる
- 対象は**cgroup v2のLinux**のみ。コンテナ単位の上限は対象外（KEP-6063）

| これまで | 1.38（ゲート有効時） |
|---|---|
| ノード全体で一律のPod上限（podPidsLimit） | Podごとに pids の上限を指定できる |
| 一律の値を上げると、信頼できないPodも緩くなる | 厳しく絞るPodと余裕を持たせるPodを分けられる |

公式ブログの例では、エージェント用のPodに **pids: "512"** を設定しています。執筆はRed HatのBhargavi Gudi氏です。

---

## まとめ

- **生成AI**: Ling-3.3-flashがMITで公開。100万トークン・動画入力のモデルを自前で運用できるが、GPU 8枚級が前提で、性能値は発表元の数字
- **Web**: @sveltejs/package 4.0で出力が dist/src と dist/types に分かれた。ライブラリ作者はexportsと動作環境の見直しを
- **インフラ・DevOps**: KubernetesでPodごとにPID上限を指定可能に。まだアルファなので、まずは検証環境で
