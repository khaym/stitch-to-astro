# Stitch to Astro

[English version](README.md)

## ✨ 特徴

Google Stitch のデザインモックから、Astro で編集しやすいウェブサイトを生成する Claude Code ツールキットです。  
各工程をSKILL化することでほぼ手直しの不要なソースコードが出力されます。

- **見やすいデザイン** — [デジタル庁デザインシステム(DADS)](https://design.digital.go.jp/)を参考に8pxベース余白・カラースケール・日本語のカーニング対応など統一感のあるデザイントークンを生成
- **編集しやすいページ構成** — Google Stitchで生成されたモックのテキストや画像編集が簡単

| Stitch のデザインモック | 生成されたサイト |
|:---:|:---:|
| ![Stitch のデザインモック](docs/images/stitch-design.png) | ![生成されたサイト](docs/images/generated-site.png) |


## 🚀 クイックスタート

```bash
# リポジトリをクローン
git clone https://github.com/<your-username>/stitch-to-astro.git
cd stitch-to-astro

# Claude Code を起動してセットアップ開始
claude
```

`サイト生成を始めましょう` と話しかければ Claude Code が Stitch MCP の設定とプロジェクトのヒアリングを対話形式ではじめます。


## 📖 詳しい使い方

### 事前準備

| 必要なもの | 説明 |
|-----------|------|
| [Claude Code](https://docs.anthropic.com/en/docs/claude-code) | AI コーディングエージェント（CLI） |
| [Google Stitch](https://stitch.withgoogle.com/) アカウント | デザインモックの作成と API キーの取得 |
| Node.js 18+ | Astro のビルドに必要 |
| [Cloudflare](https://pages.cloudflare.com/) アカウント（任意） | デプロイする場合のみ |

### 生成されるプロジェクト構造

サイト生成後、以下の構造が作られます。コンテンツの編集に関わるディレクトリを把握しておくと便利です。

```
your-site/
├── src/
│   ├── assets/images/       # 📸 画像ファイルの保存先
│   ├── components/          # コンポーネント（セクションごとに分割）
│   ├── content/             # Content Collections（ブログ記事など）
│   ├── data/                # 📝 ページデータ（テキスト・ラベル・URL）
│   ├── layouts/             # 共通レイアウト（ヘッダー・フッター）
│   ├── pages/               # ページファイル
│   └── styles/
│       └── global.css       # デザイントークン + CSS リセット
├── docs/stitch/             # Stitch のキャッシュデータ（自動生成）
├── public/                  # そのまま配信される静的ファイル
├── progress.md              # プロジェクト進捗 & ヒアリング結果
└── astro.config.mjs
```

### テキストの編集

ページに表示されるテキスト・ラベル・URL は `src/data/` の Markdown ファイルに YAML frontmatter として集約されています。コンポーネントを編集せずに内容を変更できます。

```yaml
# src/data/index.md
---
hero:
  badge: "Welcome"
  heading: "Alex's Portfolio"
  description: "フルスタックエンジニア。UI設計からバックエンドまで。"
projects:
  - title: "ECサイトリニューアル"
    description: "Next.js + Stripe で構築したECプラットフォーム"
    tags: ["Next.js", "Stripe", "PostgreSQL"]
    liveUrl: "https://example.com"
    githubUrl: "https://github.com/example/ec-site"
  - title: "社内ダッシュボード"
    description: "リアルタイムデータ可視化ツール"
    tags: ["React", "D3.js", "WebSocket"]
---
```

ブログ記事やコレクション型のコンテンツは `src/content/` に配置されます。こちらも Markdown で管理されるため、テキストエディタで直接編集可能です。

### 画像の追加

画像の配置場所は用途によって異なります。

- **共通の画像**（ロゴ、プロフィール写真など）は `src/assets/images/` に配置します  
- **Content Collections の画像**（ブログ記事のヒーロー画像など）は、各エントリのディレクトリに配置します：

```
src/content/works/
├── EC/
│   ├── index.mdx    # コンテンツ
│   ├── hero.jpg     # この記事の画像
│   └── item01.jpg   # この記事の画像
└── Corporate/
    ├── index.mdx
    └── hero.jpg
```


Astro が自動的に画像を最適化（WebP 変換・リサイズ）します。favicon など最適化が不要なファイルは `public/` に直接配置してください。

### プレビューとビルド

```bash
# 開発サーバーで確認
npm run dev        # → http://localhost:4321/

# 本番用ビルド
npm run build      # → dist/ に静的ファイルが生成
```


## 🔧 仕組み

必要に応じてSKILLをカスタマイズして使ってください。

```
メインセッション（オーケストレーター）
├── /setup          ← 初期設定 & ヒアリング
├── /scaffold       ← Astro プロジェクト生成
├── /stitch-cache   ← Stitch データ取得 & 解析
├── /progress       ← 進捗管理
├── /deploy         ← デプロイ
│
└── developer サブエージェント ← 実装担当
    ├── design-guideline   (DADS デザインルール)
    ├── develop-guideline  (コーディング規約)
    ├── css-procedure      (デザイントークン生成手順)
    └── page-procedure     (ページ実装手順)
```

メインセッションがユーザーとの対話とタスク管理を担当。実装は **developer サブエージェント**に委譲します。サブエージェントには 4 つのスキル（ガイドライン + プロシージャ）が事前ロードされており、一貫したルールに基づいてコードを生成します。


### ワークフロー（9 ステップ）

`/progress` でいつでも進捗を確認できます。

| Step | 操作 | 内容 |
|:----:|------|------|
| 1 | `/setup` | 環境設定 & ヒアリング |
| 2 | `/scaffold` | Astro プロジェクトのスケルトン生成 |
| 3 | `/stitch-cache` | Stitch デザインデータをローカルにキャッシュ |
| 4 | developer | デザイントークン（`global.css`）生成 |
| 5 | developer | 共通レイアウト・コンポーネント実装 |
| 6 | developer | ページ実装 |
| 7 | developer | Favicon 生成 |
| 8 | レビュー | ブラウザで確認 & フィードバック |
| 9 | `/deploy` | Cloudflare Pages にデプロイ（任意） |

Step 4〜7 は通常、単一の developer サブエージェントにまとめて委譲されます。


### スキル一覧

| スキル | 説明 |
|--------|------|
| setup | Stitch MCP 設定 & プロジェクトヒアリング |
| scaffold | 最小限の Astro プロジェクト構造を生成 |
| stitch-cache | Stitch スクリーンの HTML・スクリーンショットを取得し、デザインリファレンスを作成 |
| progress | 9 ステップの進捗表示・管理 |
| deploy | Cloudflare Pages へデプロイ |
| design-guideline | DADS に基づくカラー・タイポグラフィ・スペーシング・アクセシビリティ |
| develop-guideline | Astro コーディング規約、CSS ルール、Content Collections |
| css-procedure | Stitch データから CSS カスタムプロパティを生成 |
| page-procedure | Content Collections と動的ルーティングでページを実装 |


## ❓ トラブルシュート

### Stitch MCP の手動設定

Claude Code が初期セットアップの案内をしますが、手動で設定する場合は別のターミナルで以下を実行してください：

```bash
claude mcp add stitch --transport http https://stitch.googleapis.com/mcp \
  --header "X-Goog-Api-Key: <YOUR_API_KEY>" -s user
```

`-s user` により設定は `~/.claude.json` に保存され、リポジトリにはコミットされません。設定後は Claude Code のセッションを再起動（`/exit` → `claude -c`）してください。


## 📜 ライセンス

MIT
