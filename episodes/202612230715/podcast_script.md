## AIとWebの最前線 デイリーニュースキャスト
**2026年12月23日（水）** ｜ 本日のトピック: 4件 ｜ サブテーマ: プログラミング言語

本日は、手元で動かせるMetaの新モデル、CSSだけでコードを色分けするフォント、そしてプログラミング言語コーナーから2本をお届けします。

---

### トピック1: Meta、30Bのオープンウェイトモデル「Muse Glimmer 1.5」を公開
📅 2026年12月18日公開（出典: Meta AI Research、gihyo.jp）

Metaは、手元のGPUやMacで動かせる**300億パラメータ（30B）**のマルチモーダルモデル「Muse Glimmer 1.5」を公開しました。ライセンスは**Apache 2.0**です。

- 密（dense）構造の30Bモデル。画像・動画を入力できる
- 推論の強さを low〜xhigh で調整できる
- 4ビット版は INT4 と NVFP4 の2種類を用意
- INT4は重み＋100万トークン分のKVキャッシュで約**22.1GiB**
- 32GBで**100万トークン**、24GBのGPUで**512K**トークンが目安
- 対応: llama.cpp・ExecuTorch・vLLM・SGLang
- ローカル実行エンジン **muse-inference** もOSSで公開

| 指標（Meta発表値） | Glimmer 1.0（high） | Glimmer 1.5（xhigh） |
|---|---|---|
| DeepSWE v1.1 | 4.4 | **74.1** |
| OSWorld v2.1 | 1.9 | **32.1** |

- 1.0と1.5で推論設定が異なり、**単純比較はできない**
- RTX 5090（INT4）の生成速度は毎秒**271.8**トークン（Meta測定）

```
uv pip install muse-inference
muse-inference pull glimmer_1_5
muse-inference serve
```

---

### トピック2: CSSだけでコードを色分けする実験的フォント「Geist Mono Highlight」
📅 2026年12月21日公開（出典: gihyo.jp、Geist Mono Highlight公式ページ）

VercelのShu Ding氏が、**フォントを指定するだけで構文ハイライトされる**実験的なカラーフォントを公開しました。JavaScriptも追加のHTMLタグも不要です。

- Geist Monoに、小型の字句解析モデル **gpu-lexer** を圧縮して埋め込み
- OpenTypeの文脈依存の字形切り替え＋カラーフォントで色だけ変える
- モデルは文字の組版時にCPUで動作。**WebGPUは不要**
- `<textarea>` やコードブロックにそのまま使える
- テーマは**6種類**（Vercel・Dracula・One Dark・Monokai・Tokyo Night・Mono）
- 軸 `THME` でテーマ（0で色なし）、`DPTH` で役割ごとの太さを調整
- `font-palette` で light / dark を切り替え
- フォントは**OFL**ライセンス。WOFF2とTTFを配布

```css
pre, code, textarea {
  font-family: "Geist Mono Highlight", monospace;
  font-kerning: none;
  font-variation-settings: "THME" 1, "DPTH" 100;
  font-palette: light;
}
```

- 判定は**推測**。文章中の単語をキーワードと誤認することもある
- 言語は指定せず、行ごとに判定する

---

### 💻 トピック3: Anthropic、実行ファイルまで正しさを証明する言語「Rattle」を研究プレビュー公開
📅 2026年12月17日公開（出典: Anthropic GitHubリポジトリ、gihyo.jp、Help Net Security）

Anthropicが、Rustに似た構文の新言語「Rattle」をGitHubで公開しました。プログラムの正しさを、**生成されたx86実行ファイルのバイト列まで数学的に証明**する（形式検証）のが狙いです。

- 依存型を持つRust風の言語。ライセンスは**Apache 2.0**
- 関数に `requires`（事前条件）と `ensures`（事後条件）の契約を書く
- 契約の証明には同梱の証明支援系 **AnTT** を使う
- 対象は **x86-64 Linux** の単一ユーザー空間プロセスのみ
- 目標: デバッグビルドはRustの**10分の1**の時間、差分ビルドは**100ms**未満
- Leanの数学ライブラリMathlibのほぼ全体（**23万**超の定理）をAnTTで検査

検証済みzlib展開の予備測定（AMD EPYC 9R45、42ファイルの幾何平均）:

| 実装 | 展開速度 |
|---|---|
| libdeflate 1.26 | 1,179 MiB/s |
| Rattle高速版（検証済み） | **1,880 MiB/s** |

- 高速版はZen 5向けに調整済み。数値は**Anthropicの予備値**
- 保守されず外部の貢献も受け付けない。**本番利用は非推奨**
- 証明はCPUとカーネルのモデルを前提とし、スタック不足などのクラッシュは防げない

---

### 💻 トピック4: MCPの公式Swift SDKが1.0に到達、Tier 1 SDKへ
📅 2026年12月17日公開（出典: Model Context Protocol Blog、Swift.org）

AIとツールをつなぐ規格MCPの公式Swift SDKが**1.0.0**となり、TypeScript・Python・Goなどと並ぶ**Tier 1**に認定されました。10月からAppleが保守に加わっています。

- **2026-07-28版**のMCP仕様に完全対応
- 適合テストのTier 1対象項目にすべて合格
- 2024-11-05〜2025-11-25版のクライアントとも接続できる
- Tasks・Skills・Server Cards拡張はベータ扱い
- 旧HTTP+SSEトランスポートは非対応
- ツール引数の入力スキーマ検証は行わない

| 項目 | 0.12系 | 1.0 |
|---|---|---|
| 必要なSwift | ― | **6.2.3**以降（Xcode 26.2） |
| Apple環境の下限 | 旧OSも可 | **macOS 15 / iOS 18** |
| 位置づけ | コミュニティ主導 | **Tier 1**（Apple共同保守） |

```swift
.package(
  url: "https://github.com/modelcontextprotocol/swift-sdk.git",
  from: "1.0.0"
)
```

- 0.12.1からの移行は**コード修正が必要**。リポジトリの移行ガイドを参照
- Windowsは未対応

---

## まとめ

- **生成AI**: Muse Glimmer 1.5は24〜32GBの環境で動くApache 2.0の30Bモデル。ベンチマークはMeta発表値として扱う
- **Web**: Geist Mono Highlightは、CSSでフォントを指定するだけでコードを色分けできる実験作。判定は推測で近似的
- **プログラミング言語**: Rattleは実行ファイルまで証明する研究用言語、MCPのSwift SDKは1.0でTier 1へ

AIがコードを書く時代に「正しさをどう保証するか」という流れが見えた一日でした。
