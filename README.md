# Minitools

コンテンツ収集・処理・配信を自動化するPythonパッケージです。ArXiv論文、Medium記事、Google Alerts、YouTube動画などから情報を収集し、日本語に翻訳・要約してNotionやSlackに配信します。

## 特徴

- 📚 **複数のソースに対応**: ArXiv、Medium Daily Digest、Google Alerts、YouTube
- 🌐 **日本語対応**: 複数のLLMプロバイダー（Ollama / OpenAI / Gemini）に対応した高品質な翻訳・要約
- ⚡ **高速パッケージ管理**: uvによる10-100倍高速な依存関係管理
- 🚀 **高速並列処理**: 非同期処理により3-5倍の高速化
- 📝 **Notion連携**: 自動的にデータベースに保存
- 💬 **Slack通知**: 処理結果をSlackに送信
- 🎨 **カラフルなログ**: ログレベルに応じた色分け表示

## プロジェクト構造

```
minitools/
├── minitools/              # メインパッケージ
│   ├── collectors/         # データ収集モジュール
│   │   ├── arxiv.py       # ArXiv論文収集
│   │   ├── medium.py      # Medium Daily Digest収集
│   │   ├── google_alerts.py  # Google Alerts収集
│   │   ├── youtube.py     # YouTube動画処理
│   │   └── x_trend.py     # X トレンド収集（TwitterAPI.io）
│   ├── llm/               # LLM抽象化レイヤー
│   │   ├── base.py        # 基底クラス
│   │   ├── embeddings.py  # Embedding抽象化
│   │   ├── langchain_ollama.py  # LangChain Ollama
│   │   ├── langchain_openai.py  # LangChain OpenAI
│   │   ├── langchain_gemini.py  # LangChain Gemini
│   │   ├── ollama_client.py     # ネイティブOllamaクライアント
│   │   └── openai_client.py     # ネイティブOpenAIクライアント
│   ├── readers/           # データ読み取りモジュール
│   │   └── notion.py      # Notionデータベース読み取り
│   ├── researchers/       # リサーチモジュール
│   │   ├── trend.py       # Tavilyトレンド調査
│   │   └── hf_papers.py   # HuggingFace Papers API連携
│   ├── scrapers/          # Webスクレイピングモジュール
│   │   ├── medium_scraper.py    # Playwright記事取得
│   │   ├── markdown_converter.py  # HTML→Markdown変換
│   │   └── arxiv_scraper.py     # arXiv PDF→Markdown（marker-pdf）
│   ├── processors/        # データ処理モジュール
│   │   ├── translator.py  # 翻訳処理
│   │   ├── summarizer.py  # 要約処理
│   │   ├── full_text_translator.py  # 全文翻訳
│   │   ├── vlm_parse_repairer.py    # marker-pdf 解析エラーのVLM修復
│   │   ├── weekly_digest.py    # 週次ダイジェスト生成
│   │   ├── arxiv_weekly.py     # arXiv週次ダイジェスト
│   │   ├── x_trend.py         # X トレンド処理（LLMフィルタ・要約）
│   │   └── duplicate_detector.py  # 類似記事検出
│   ├── publishers/        # 出力先モジュール
│   │   ├── notion.py      # Notion連携
│   │   ├── notion_block_builder.py  # Markdown→Notionブロック変換
│   │   └── slack.py       # Slack連携
│   └── utils/             # ユーティリティ
│       ├── config.py      # 設定管理
│       └── logger.py      # カラー対応ロギング
├── scripts/               # 実行可能スクリプト
├── docs/                  # ドキュメント
│   └── core/              # コアドキュメント
└── outputs/               # 出力ファイル
```

## インストール

### 方法1: Docker を使用（推奨: Windows/Linux/Mac対応）

Dockerを使用することで、すべてのプラットフォームで統一された環境で実行できます。

#### 前提条件
- Docker Desktop のインストール
  - [Windows](https://docs.docker.com/desktop/install/windows-install/)
  - [Mac](https://docs.docker.com/desktop/install/mac-install/)
  - [Linux](https://docs.docker.com/desktop/install/linux-install/)

#### クイックセットアップ（推奨）

プラットフォーム別の自動セットアップスクリプトを用意しています：

**macOS (Apple Silicon)**
```bash
# GPU（Metal/MPS）を使用するハイブリッド構成
chmod +x setup-mac.sh
./setup-mac.sh
```

**Windows (NVIDIA GPU)**
```powershell
# PowerShellを管理者として実行
Set-ExecutionPolicy Bypass -Scope Process -Force
.\setup-windows.ps1
```

**または手動セットアップ**
```bash
# リポジトリのクローン
git clone https://github.com/yourusername/minitools.git
cd minitools

# 環境変数の設定
cp .env.docker.example .env
# .env ファイルを編集してAPIキーを設定

# Gmail認証ファイルをコピー（Medium/Google Alerts使用時）
# credentials.json と token.pickle を配置

# プラットフォーム別のビルド
make setup  # 自動的にOSを検出して適切な設定を使用
```

#### 使用方法

**Makefileを使った実行（推奨）:**

```bash
# ArXiv論文の検索・翻訳
make arxiv
make -- arxiv --date 2025-09-04 --min-upvotes 20

# Medium Daily Digestの処理
make medium
make -- medium --date 2024-01-15 --notion

# Google Alertsの処理
make google
make -- google --hours 24

# YouTube動画の要約
make -- youtube --url https://youtube.com/watch?v=...

# テストモード（1記事のみ処理）
make arxiv-test
make medium-test

# 注意: ダッシュで始まるオプションを使う場合は -- (ダブルダッシュ) を使用

# その他の便利なコマンド
make build        # Dockerイメージのビルド
make shell        # インタラクティブシェル
make jupyter      # Jupyter Notebook（開発用）
make help         # 利用可能なコマンドの表示
```

**従来のdocker-composeコマンド:**

```bash
# ArXiv論文の検索・翻訳
docker-compose run minitools arxiv --date 2025-09-04

# Medium Daily Digestの処理
docker-compose run minitools medium --date 2024-01-15

# Google Alertsの処理
docker-compose run minitools google-alerts --hours 12

# 週次ダイジェスト
docker-compose run minitools google-alert-weekly-digest --days 7 --top 20

# YouTube動画の要約（whisper機能付きビルドが必要）
BUILD_TARGET=development docker-compose build
docker-compose run minitools youtube --url "https://youtube.com/watch?v=..."

# インタラクティブシェル
docker-compose run minitools bash

# Jupyter Notebook（開発用）
docker-compose --profile development up jupyter
# http://localhost:8888 でアクセス
```

### 方法2: ローカルインストール

このプロジェクトは[uv](https://github.com/astral-sh/uv)を使用してPython環境と依存関係を管理しています。uvはRustで実装された高速なPythonパッケージマネージャーです。

**uvのインストール:**
```bash
# macOS/Linux
curl -LsSf https://astral.sh/uv/install.sh | sh

# または Homebrew (macOS)
brew install uv

# Windows
powershell -c "irm https://astral.sh/uv/install.ps1 | iex"
```

### 1. リポジトリのクローン

```bash
git clone https://github.com/yourusername/minitools.git
cd minitools
```

### 2. 依存関係のインストール

```bash
# 基本機能のインストール（ArXiv、Medium、Google Alerts）
uv sync

# YouTube要約機能も含める場合
uv sync --extra whisper

# 仮想環境を有効化（必要に応じて）
source .venv/bin/activate  # macOS/Linux
# または
.venv\Scripts\activate  # Windows
```

**注意**: Apple Silicon Macユーザーへ
- YouTube要約機能（mlx-whisper）はオプションです
- scipyのインストールでエラーが出る場合は、基本機能のみインストールしてください

従来のpipを使用する場合:
```bash
# pipでもインストール可能（uvを使いたくない場合）
pip install -e .
# YouTube要約機能を含める場合
pip install -e ".[whisper]"
```

### 3. 設定ファイルの準備

#### 環境変数の設定（セキュリティ関連）

`.env`ファイルを作成し、APIキーなどのセキュリティ関連の環境変数を設定：

```bash
# Notion API
NOTION_API_KEY="your_notion_api_key"
NOTION_DB_ID="your_arxiv_database_id"
NOTION_DB_ID_DAILY_DIGEST="your_medium_database_id"
NOTION_DB_ID_GOOGLE_ALERTS="your_google_alerts_database_id"

# Slack Webhooks（オプション）
SLACK_WEBHOOK_URL="your_arxiv_slack_webhook"
SLACK_WEBHOOK_URL_MEDIUM_DAILY_DIGEST="your_medium_slack_webhook"

# Gmail API（Medium/Google Alerts用）
GMAIL_CREDENTIALS_PATH="credentials.json"
```

#### アプリケーション設定（モデル、パラメータ等）

`settings.yaml.example`を`settings.yaml`にコピーして、必要に応じて設定を変更：

```bash
cp settings.yaml.example settings.yaml
```

主な設定項目：
- **models**: Ollamaモデルの設定（翻訳・要約用）
- **processing**: 並列処理やリトライの設定
- **defaults**: 各ツールのデフォルト値
- **logging**: ログレベルや出力先の設定

詳細は`settings.yaml.example`のコメントを参照してください。

### 4. 必要なセットアップ

- **Ollama**: ローカルLLMの実行環境
  ```bash
  # Ollamaのインストールと起動
  brew install ollama
  ollama serve
  ollama pull gemma3:27b  # 翻訳・要約用（メイン）
  ollama pull gemma3:12b  # YouTube要約用（軽量版）
  ```

- **Gmail API**: Google Cloud Platformで有効化し、`credentials.json`を取得

- **FFmpeg**: YouTube処理用（macOS）
  ```bash
  brew install ffmpeg
  ```

### 5. uvを使った開発

```bash
# パッケージの追加
uv add package-name

# 開発用パッケージの追加
uv add --dev pytest black ruff

# 依存関係の更新
uv sync

# スクリプトの実行（仮想環境を自動的に使用）
uv run arxiv --test

# Pythonインタープリターの実行
uv run python

# 依存関係の確認
uv pip list
```

## 使い方

### コマンドラインツール

インストール後、以下のコマンドが利用可能になります。
仮想環境を有効化している場合は直接実行、uvを使う場合は`uv run`を付けて実行：

#### ArXiv論文検索
```bash
# Hugging Face Daily Papers（前日分・JST）で upvote の多い論文だけを翻訳・要約して保存
# 既定は upvote 10 以上の上位 7 件（settings.yaml の defaults.arxiv で変更可）
uv run arxiv

# HF Daily Papers の対象日を指定
uv run arxiv --date 2024-01-15

# 選定条件を上書き
uv run arxiv --min-upvotes 20 --max-papers 5

# 土曜日の実行では「今週の注目論文」ページも作る。週次ページだけ作るとき
uv run arxiv --weekly-only --date 2024-01-19

# 土曜日でも週次ページを作らない
uv run arxiv --no-weekly

# Notionのみに保存
uv run arxiv --notion

# Slackのみに送信
uv run arxiv --slack

# テストモード（最初の1論文のみ処理）
uv run arxiv --test

# 定時の回（火〜土 14:30）のうち走らなかった分だけを処理する（抜けが無ければ何もしない）
uv run arxiv --catch-up
```

##### launchd での自動実行と、抜けた回の取り戻し
- `scripts/launchd/com.tak.minitools.arxiv.plist` — 火〜土の 14:30 JST に前日分を処理する
- `scripts/launchd/com.tak.minitools.arxiv-catchup.plist` — ログインのたびに `--catch-up` を走らせる。
  launchd の定時実行は、その時刻にユーザーがログアウトしていると走らず、後から追いかけもしないため（2026-11-26 に実際に抜けた）。
  スリープ中に過ぎた回は launchd が復帰時に走らせるので、こちらは関わらない
- `outputs/arxiv/state.json` に、対象日・配信先（日次Notion、Slack、週次Notion）ごとの成功を記録する。
  直近7日以内の取り戻しでは未完了の配信先だけ再試行する。旧 `last_done` 以前は自動で再送しない。
  記録なしで取り戻しを初めて実行したときは、最新の定時回を移行境界として保存するだけで何も送らない。
- 定時と取り戻しは `outputs/arxiv/run.lock` で順に走り、どちらも成功済みの配信先をスキップする。
  送信先が受理した直後に通信やプロセスが途切れた場合は、成功を記録できず、再試行で重複する可能性がある。

```bash
cp scripts/launchd/com.tak.minitools.arxiv*.plist ~/Library/LaunchAgents/
launchctl load ~/Library/LaunchAgents/com.tak.minitools.arxiv-catchup.plist   # 読み込んだ時点でも1回走る
```

#### arXivキーワード検索（手動実行）
```bash
# 毎日の arxiv とは別に、キーワードで arXiv を直接検索したいときだけ使う
# 保存先は arxiv と同じ Notion DB（URL が既にあればスキップ）
uv run arxiv-search --keywords "LLM" "agent" --date 2026-11-20 --days 3

# 検索結果を表示するだけ（翻訳・保存・送信なし）
uv run arxiv-search --keywords "diffusion" --dry-run

# Notionのみ / Slackのみ
uv run arxiv-search --keywords "RAG" --notion
uv run arxiv-search --keywords "RAG" --slack
```

#### Medium Daily Digest
```bash
# 今日のダイジェストを処理
medium
# または
uv run medium

# 特定の日付を処理
uv run medium --date 2024-01-15

# Notionのみに保存
uv run medium --notion

# 拍手数が閾値以上の記事を全文翻訳してNotionに追記
uv run medium --translate --notion

# CDPモード（Cloudflare回避、推奨）
uv run medium --translate --cdp --notion
```

#### Medium記事全文翻訳
```bash
# 個別記事を翻訳してNotionに保存（CDPモード推奨）
uv run medium-translate --url "https://medium.com/..." --cdp

# 複数記事を一括翻訳
uv run medium-translate --url "https://..." --url "https://..." --cdp

# Geminiプロバイダーで高速翻訳（推奨）
uv run medium-translate --url "https://..." --cdp --provider gemini

# OpenAIプロバイダーで翻訳
uv run medium-translate --url "https://..." --provider openai

# プレビュー（Notionに保存しない）
uv run medium-translate --url "https://..." --cdp --dry-run

# 取得 HTML をダンプするデバッグモード
uv run medium-translate --url "https://..." --cdp --debug
```

**動作仕様:**
- 指定 URL が Notion Medium DB の既存ページにマッチする場合: 翻訳本文を末尾に追記し `Translated` を `True` に更新
- 既存ページが無い場合: 記事 HTML からメタデータ（タイトル / 著者 / 公開日 / 拍手数）を抽出し、日本語タイトル翻訳・日本語要約と共に Notion へ**新規ページを作成**
- 既に `Translated=True` のページはスキップ
- 起動時に Notion DB に `Translated` (checkbox) プロパティが存在することを検証し、不足時はエラー終了

**必要なセットアップ:**
```bash
# Playwrightのブラウザインストール
playwright install chromium

# CDPモード使用時: 初回のみChromeが自動起動し、手動でMediumにログインが必要
# ログイン後のセッションは ~/.minitools/chrome-profile に保存される

# .envに環境変数を追加
GEMINI_API_KEY=your-gemini-api-key  # Geminiプロバイダー使用時
```

#### Medium記事スクレイプ（英語原文Markdown出力）
```bash
# Medium記事の英語原文Markdownをstdoutに出力（翻訳・要約・Notion保存は行わない）
uv run scrape-medium --url "https://medium.com/..."

# CDPモード（ログイン済みChrome利用、Cloudflare回避、推奨）
uv run scrape-medium --url "https://medium.com/..." --cdp
```

**動作仕様:**
- stdout に英語原文 Markdown（YAML フロントマターなし）のみを出力。ログは stderr に出力されるため `> article.md` でリダイレクト可能
- `--cdp` 未指定時はスタンドアロン Playwright（内蔵 Chromium）で実行（Cloudflare にブロックされる可能性あり）
- 成功時 exit 0、失敗時 exit 1（stderr にエラーメッセージ）
- 既存の `MediumScraper` + `MarkdownConverter` を再利用。外部ツール（llm-wiki 等）からの呼び出しを想定

#### Notion Medium DB からの記事発見（JSON出力）
```bash
# Notion Medium DB から直近7日分の記事をJSON配列でstdoutに出力
uv run discover-notion-medium

# 直近3日分
uv run discover-notion-medium --days 3

# DB ID を明示指定
uv run discover-notion-medium --days 7 --database-id "abc123"
```

**動作仕様:**
- stdout に JSON 配列（`url` / `title` / `japanese_title` / `claps` / `summary` / `date` / `author`）を日付降順で出力。0 件時も `[]` を出力
- 未登録フィールドは空文字列 `""`（`null` にしない）、`claps` は整数
- DB ID は `--database-id` → `NOTION_MEDIUM_DATABASE_ID` → `NOTION_DB_ID_DAILY_DIGEST` の順で解決
- `NOTION_API_KEY` 必須。未設定時は exit 1
- 既存の `NotionReader` を再利用。外部ツール（llm-wiki 等）からの呼び出しを想定

#### ArXiv論文全文翻訳
```bash
# 論文PDFをダウンロード→Markdown変換→日本語翻訳→Notion保存（フルパイプライン）
uv run arxiv-translate --url "https://arxiv.org/abs/2401.12345"

# arXiv 以外の一般 PDF・Webページも同じパイプラインで翻訳できる（種類は自動判定）
uv run arxiv-translate --url "https://cdn.openai.com/better-language-models/language_models_are_unsupervised_multitask_learners.pdf"
uv run arxiv-translate --url "https://d2l.ai/chapter_attention-mechanisms-and-transformers/self-attention-and-positional-encoding.html"

# OpenAIプロバイダーで翻訳
uv run arxiv-translate --url "https://..." --provider openai

# プレビュー（Notionに保存しない）
uv run arxiv-translate --url "https://..." --dry-run

# 個別ステップ実行（失敗時のリトライ用）
uv run arxiv-translate parse     --url "https://arxiv.org/abs/..."  # PDF→Markdown（VLM修復含む）
uv run arxiv-translate translate --url "https://arxiv.org/abs/..."  # Markdown→日本語
uv run arxiv-translate upload    --url "https://arxiv.org/abs/..."  # 日本語→Notion

# VLM (multimodal LLM) によるパース欠陥修復
uv run arxiv-translate parse --url "https://..." --no-vlm-repair  # 修復をスキップ
uv run arxiv-translate repair --url "https://..."                 # 既存 raw.md に修復のみ実行
uv run arxiv-translate repair --url "https://..." --dry-run       # 検出のみログ出力（書き換えなし）

# VLM 呼び出し上限を一時的に引き上げる（settings.yaml の max_total_calls を上書き）
# 図やテーブルの多い大きな論文で "VLM call budget reached; N defects skipped" が出たときに使用
uv run arxiv-translate parse  --url "https://..." --max-total-calls 60
uv run arxiv-translate repair --url "https://..." --max-total-calls 60
uv run arxiv-translate        --url "https://..." --max-total-calls 60   # フルパイプラインでも指定可
```

##### arXiv 以外の入力

| 入力 | 判定 | 変換 | メタデータ | 画像 | VLM修復 |
|---|---|---|---|---|---|
| arXiv URL | ホスト名 | arXiv PDF → marker-pdf | arXiv API | Notion へアップロード | あり |
| 一般 PDF URL | `%PDF-` / content-type | marker-pdf | PDF 情報辞書 → 先頭見出し、Abstract 節 | Notion へアップロード | あり |
| Webページ | content-type `text/html` | HTML → Markdown（数式 `$`/`$$`・コード・表を保持） | `citation_*` / `og:*` / `<title>` | 元サイトの URL を外部画像として参照 | なし |

- 保存先は ArXiv と同じ Notion DB（`NOTION_ARXIV_DATABASE_ID`）
- 出力フォルダ名は `{host}_{slug}_{URLのSHA-1先頭8桁}`（例: `cdn.openai.com_language_models_are_unsupervised_multitask_learners_ed680185`）
- Webページはタブ切替のコード（フレームワーク別など）はアクティブなタブのみ残す
- 要ログイン・JavaScript で本文を描画するページ（SPA）は非対応

##### 出力ディレクトリ構造

論文ごとに `outputs/arxiv_translate/{safe_id}/` フォルダが作成され、関連ファイルがすべてその直下にまとめられる:

```
outputs/arxiv_translate/{safe_id}/
├── {safe_id}.pdf              # PDF（識別性のため safe_id 維持）
├── metadata.json              # 論文メタデータ
├── raw.md                     # marker-pdf 出力
├── repaired.md                # VLM 修復後（修復が適用された場合のみ）
├── translated.md              # 日本語訳（最終出力）
├── _page_X_Figure_Y.jpeg ...  # PDF から抽出した画像
└── page_images/               # VLM 修復用ページレンダリングキャッシュ
```

##### 旧フラット構造からの移行

以前のバージョンでは `outputs/arxiv_translate/` 直下にすべてのファイルがフラットに配置されていた。新構造に手動で移行するには次のスクリプトを利用できる:

```bash
cd outputs/arxiv_translate
for f in *.pdf; do
    id="${f%.pdf}"
    [ -d "$id" ] && continue   # 既に新構造のフォルダなら skip
    mkdir -p "$id"
    mv "${id}.pdf"             "$id/${id}.pdf"          2>/dev/null
    mv "${id}_raw.md"          "$id/raw.md"             2>/dev/null
    mv "${id}_repaired.md"     "$id/repaired.md"        2>/dev/null
    mv "${id}.md"              "$id/translated.md"      2>/dev/null
    mv "${id}_metadata.json"   "$id/metadata.json"      2>/dev/null
    [ -d "${id}_images" ]      && mv "${id}_images/"* "$id/" && rmdir "${id}_images"
    [ -d "${id}_page_images" ] && mv "${id}_page_images" "$id/page_images"
done
```

#### Google Alerts
```bash
# 過去6時間のアラートを処理（デフォルト）
google-alerts
# または
uv run google-alerts

# 過去12時間のアラートを処理
uv run google-alerts --hours 12

# 特定の日付のアラートを処理
uv run google-alerts --date 2024-01-15
```

`google-alerts` は Notion への保存だけを行い、Slack には送らない。Slack へは
`google-alert-daily-digest`（毎日 19:00・Notion から Top10 を選ぶ）が送る。

#### Google Alerts記事の全文翻訳
```bash
# 単一URLの本文をJina AI Reader経由で取得し、日本語訳をNotionに保存
uv run google-alerts-translate --url "https://example.com/article"

# 複数URLを一括処理
uv run google-alerts-translate --url "https://..." --url "https://..."

# プロバイダ指定
uv run google-alerts-translate --url "https://..." --provider openai

# Dry-run（Notionに書き込まずターミナル出力のみ）
uv run google-alerts-translate --url "https://..." --dry-run
```

> 既存のNotionページがあれば本文を追記し`Translated`を`true`に更新する。存在しない場合はメタデータごと新規ページを作成する。事前にDBへ`Translated` (checkbox) プロパティを追加しておくこと。

#### Google Alerts週次ダイジェスト
```bash
# 過去7日間の上位20記事をSlackに送信
google-alert-weekly-digest
# または
uv run google-alert-weekly-digest --days 7 --top 20

# プレビュー（Slackに送信しない）
uv run google-alert-weekly-digest --dry-run

# 重複除去を無効化
uv run google-alert-weekly-digest --no-dedup

# Embedding プロバイダーを個別指定（重複検出用）
uv run google-alert-weekly-digest --embedding openai
```

#### Google Alerts日次ダイジェスト
```bash
# 過去24時間の上位10記事を Slack に送信（毎晩 19:00 JST に launchd で実行する想定）
google-alert-daily-digest
# または
uv run google-alert-daily-digest --hours 24 --top 10

# プレビュー（Slack に送信しない）
uv run google-alert-daily-digest --dry-run

# 0件のときは送信せず終了（警告はログにだけ残る）
uv run google-alert-daily-digest --quiet

# OpenAI 以外の LLM を使う
uv run google-alert-daily-digest --provider gemini

# 重複除去をスキップ
uv run google-alert-daily-digest --no-dedup

# Embedding プロバイダーを個別指定
uv run google-alert-daily-digest --embedding openai

# 出力ファイルにも保存
uv run google-alert-daily-digest --output outputs/daily.md
```

記事が0件の日は、「本日該当記事なし」に警告を添えて送る。通常は1日に数十件以上入るため、0件は供給元（Google アラートのメール → `google-alerts` → Notion）が止まっている合図として扱う。警告には Notion で最後に入った記事の日付と、それが何日前かを入れる。

Slack メッセージは「📝 今日のまとめ」（過去24時間の全記事を俯瞰した4〜6文の日本語サマリ）と「🏆 今日の重要記事 Top N」の2セクションで構成される。

##### launchd で毎日 19:00 JST に自動実行
1. `which uv` で uv の絶対パスを確認し、必要なら `scripts/launchd/com.tak.minitools.google-alert-daily-digest.plist` の `ProgramArguments` を書き換える
2. `WorkingDirectory` と `StandardOutPath` / `StandardErrorPath` を自分の環境に合わせて書き換える（plist 内の `tak` を自分のユーザ名に置換）
3. plist を LaunchAgents にコピーしてロード:
   ```bash
   cp scripts/launchd/com.tak.minitools.google-alert-daily-digest.plist ~/Library/LaunchAgents/
   launchctl load ~/Library/LaunchAgents/com.tak.minitools.google-alert-daily-digest.plist
   ```
4. 動作確認: `launchctl start com.tak.minitools.google-alert-daily-digest`
5. 停止: `launchctl unload ~/Library/LaunchAgents/com.tak.minitools.google-alert-daily-digest.plist`

アプリログは `outputs/logs/google_alert_daily_digest.log`、launchd の標準出力/エラーは plist の `StandardOutPath` / `StandardErrorPath`（デフォルト `logs/google-alert-daily-digest.log`）に出力される。
必要な環境変数: `NOTION_GOOGLE_ALERTS_DATABASE_ID`、`SLACK_GOOGLE_ALERTS_DAILY_DIGEST_WEBHOOK_URL`、`OPENAI_API_KEY`（既定プロバイダ使用時）。

#### ArXiv週次ダイジェスト
```bash
# 過去7日間の論文をSlackに送信（2層構成: HF upvotes + LLMスコア）
arxiv-weekly
# または
uv run arxiv-weekly --days 7 --top 10

# プレビュー（Slackに送信しない）
uv run arxiv-weekly --dry-run

# Tavilyトレンド調査をスキップ
uv run arxiv-weekly --no-trends

# Gemini APIを使用してスコアリング
uv run arxiv-weekly --provider gemini
```

#### YouTube要約
```bash
# YouTube動画を要約（whisperオプションのインストールが必要）
youtube --url "https://www.youtube.com/watch?v=..."
# または
uv run youtube --url "https://www.youtube.com/watch?v=..."

# 出力ディレクトリとモデルを指定
uv run youtube --url "URL" --output_dir outputs --model_path mlx-community/whisper-large-v3-turbo
```

#### YouTube Mail Digest

特定の送信元メール内に含まれる YouTube 動画を要約し、Slack 配信 + Notion 保存する。字幕を優先取得し（無ければ Whisper にフォールバック）、日本語の要約文＋ポイント箇条書きを生成する。`settings.yaml` の `youtube_mail_digest.profiles` に「送信元 → 保存先」を複数定義して実行する。重複動画はプロファイルごとに `processed.json` に記録してスキップする。

```bash
# 全プロファイルを直近24時間分処理
uv run youtube-mail-digest

# 取得期間を指定 / 特定日のメールを処理
uv run youtube-mail-digest --hours 24
uv run youtube-mail-digest --date 2026-06-07

# 特定プロファイルのみ処理
uv run youtube-mail-digest --profile ai-newsletter

# Slackのみ（Notion保存なし） / Notionのみ（Slack配信なし）
uv run youtube-mail-digest --profile x --no-notion
uv run youtube-mail-digest --profile x --no-slack

# 各プロファイル先頭1動画のみ（テスト） / Slack・Notion送信なしのプレビュー
uv run youtube-mail-digest --test
uv run youtube-mail-digest --dry-run

# 要約 LLM プロバイダを指定（gemini/openai/ollama）
uv run youtube-mail-digest --provider openai
```

### Pythonモジュールとして使用

```python
import asyncio
from minitools.collectors import ArxivCollector
from minitools.processors import Translator
from minitools.publishers import NotionPublisher

async def main():
    # ArXiv論文を収集
    collector = ArxivCollector()
    papers = collector.search(
        queries=["machine learning"],
        start_date="20240101",
        end_date="20240131"
    )
    
    # 翻訳処理
    translator = Translator()
    for paper in papers:
        result = await translator.translate_with_summary(
            title=paper['title'],
            content=paper['abstract']
        )
        paper.update(result)
    
    # Notionに保存
    publisher = NotionPublisher()
    await publisher.batch_save_articles(
        database_id="your_database_id",
        articles=papers
    )

asyncio.run(main())
```

### 既存スクリプトとの互換性

従来のスクリプトも引き続き使用可能です：

```bash
# 従来の方法（後方互換性のため維持）
python scripts/arxiv.py --date 2024-01-15
python scripts/medium.py --date 2024-01-15
python scripts/google_alerts.py --hours 12
python scripts/youtube.py --url "https://www.youtube.com/watch?v=..."

# uvを使った実行
uv run python scripts/arxiv.py --date 2024-01-15
uv run python scripts/medium.py --date 2024-01-15
uv run python scripts/google_alerts.py --date 2024-01-15
uv run python scripts/youtube.py --url "URL"
```

## 各ツールの詳細

### ArXiv論文要約ツール

Hugging Face Daily Papers に前日（JST）載った論文のうち、upvote の多いものだけを選び、要旨を日本語に翻訳・要約して Notion に保存し、Slack に通知します。キーワードでは絞らないので、AI 分野を幅広く追えます。

**選定**:
- upvote が `min_upvotes`（既定 10）以上の論文を、upvote の多い順に最大 `max_papers`（既定 7）件
- 条件を満たす論文が無い日は 0 件のまま（Slack には 0 件と通知）

**Notion に保存する欄**（無ければ初回に自動で追加）:
- HF Upvotes・HF URL・GitHub・GitHub Stars・HF要約（HF の AI 要約）・タグ（HF の ai_keywords）・HF掲載日・注目分野（LLM・RAG・エージェント・ファインチューニングに当たる論文）

**Aidotters AIオフィスアプリへの連携**

Slackへの配信に成功すると、対象日ごとに `outputs/arxiv/papers/YYYY-MM-DD.json` に論文ID・原題・日本語タイトル・日本語要約・得票数を配信順に保存します。0件の日は空の一覧です。テスト配信とNotionのみの実行は対象外です。保存に失敗してもSlackに再送しません。NotionとSlackを併用する初回の通常配信時、または配信実績がありログイン時の未配信分がないときに、過去90日分をNotionのHF掲載日から補います。既存のSlack分を上書きせず、出典は `source`（slack / notion）で区別します。保存対象がない場合や初回の補完に失敗した場合は、次回の通常配信時やログイン時に再試行します。配信時刻は変わりません。秘書の自動選定を有効にすると、保存された論文は次の夜間リサーチ（日本時間1時30分）から候補になります。

**今週の注目論文**:
- 土曜日の実行（対象日＝金曜）で、その週（土〜金）に保存した論文を upvote を取り直して上位 `weekly_top`（既定 10）件に並べ、arXiv DB の親ページに子ページとして作ります

**オプション**:
- `uv run arxiv --export-papers` は `--date`（既定は昨日）までの90日間で、Notionに記録がありローカルに一覧がない日だけを補います。Slack送信・Notionへの書き込み・配信履歴の更新は行いません。
- `--date`: HF Daily Papers の対象日（YYYY-MM-DD、デフォルト: 昨日）
- `--min-upvotes`: upvote の下限
- `--max-papers`: 1日に保存する最大件数
- `--notion`: Notionへの保存のみ実行
- `--slack`: Slackへの送信のみ実行
- `--no-weekly`: 土曜日でも週次ページを作らない
- `--weekly-only`: 日次処理をせず、`--date` を最終日とする週次ページだけを作る
- `--test`: 最初の1論文のみ処理

詳細: [docs/core/architecture.md](docs/core/architecture.md)

### Medium Daily Digest

Gmail経由で受信したMedium Daily Digestメールから記事を抽出し、日本語要約を付けてNotionに保存、Slackに通知します。

**特徴**:
- 10記事を約12秒で処理（4倍高速化）
- Gmail API連携で自動取得
- デフォルトはメールのプレビューテキストを使用（高速・Cloudflareブロック回避）
- `--use-jina` 指定時のみ Jina AI Reader (`r.jina.ai`) で全文を取得（ブロック時はプレビューにフォールバック）
- 重複チェック機能

**オプション**:
- `--date`: 処理する日付（YYYY-MM-DD形式）
- `--notion`: Notion保存のみ
- `--slack`: Slack送信のみ

詳細: [docs/core/architecture.md](docs/core/architecture.md)

### Google Alerts

Google Alertsメールから各アラートを抽出し、日本語要約を付けてNotionに保存、Slackに通知します。

**特徴**:
- デフォルトで過去6時間のメールを処理
- 並列処理で高速化
- 定期実行に最適

**オプション**:
- `--hours`: 過去何時間分を処理するか
- `--date`: 特定日付の全メールを処理
- `--notion`: Notion保存のみ
- `--slack`: Slack送信のみ

**定期実行の設定例（cron）**:
```bash
# 6時間ごとに実行（uvを使用）
0 */6 * * * cd /path/to/minitools && /path/to/uv run google-alerts

# または仮想環境を直接指定
0 */6 * * * cd /path/to/minitools && .venv/bin/google-alerts
```

### 週次ダイジェスト

NotionのGoogle Alertsデータベースから過去1週間の記事を取得し、AIが重要度を判定して上位記事を選出。週のトレンド総括と各記事の要約をSlackに送信します。

**特徴**:
- LLMによる重要度スコアリング（技術的影響、業界への影響等を評価）
- **バッチスコアリング**: 20件を1回のLLM呼び出しで処理し、500件を5分以内で処理可能
- Embeddingベースの類似記事検出・重複除去
- 週のトレンド総括を自動生成
- **デフォルトでOpenAI API使用**（高速バッチ処理のため）

**オプション**:
- `--days`: 集計対象の日数（デフォルト: 7）
- `--top`: 上位記事数（デフォルト: 20）
- `--dry-run`: プレビューモード（Slackに送信しない）
- `--no-dedup`: 重複除去を無効化
- `--provider`: LLMプロバイダーの選択（デフォルト: openai）
- `--embedding`: Embedding 用プロバイダーを個別指定（重複検出に使用）

**定期実行の設定例（cron）**:
```bash
# 毎週月曜日9時に実行
0 9 * * 1 cd /path/to/minitools && /path/to/uv run google-alert-weekly-digest
```

### ArXiv論文全文翻訳

arXiv論文のPDFをダウンロードし、marker-pdfでMarkdownに変換後、LLMで日本語に翻訳してNotionに保存します。

**特徴**:
- marker-pdfによる高精度なPDF→Markdown変換（セクション、数式、図表対応）
- 数式の保持（インライン `$...$`、ブロック `$$...$$`）
- 見出し単位でチャンク分割し、構造を保ったまま翻訳
- コードブロック内はコメントのみ翻訳
- 3ステップ（parse / translate / upload）に分離可能で失敗時のリトライが容易

**オプション**:
- `--url`: arXiv論文のURL（必須、`abs/` または `pdf/` 形式）
- `--provider`: LLMプロバイダーの選択（ollama / openai / gemini）
- `--dry-run`: プレビュー（Notionに保存しない）

### ArXiv週次ダイジェスト

NotionのArXivデータベースから過去1週間の論文を取得し、2層構成で上位論文を選出。週のトレンド総括と各論文の要約をSlackに送信します。

**特徴**:
- **2層構成ランキング**: HuggingFace upvotes（客観的指標）+ LLMスコアリング（主観的評価）
- **セクション1**: HF upvote上位の注目論文（再現性のあるランキング）
- **セクション2**: LLMが注目する論文（セクション1除外、隠れた良論文の発見）
- Tavilyを使用した最新AIトレンドの調査
- **バッチスコアリング**: 20件を1回のLLM呼び出しで処理し、高速化
- HF統計取得とトレンド調査の並列実行で効率化
- **デフォルトでOpenAI API使用**（高速バッチ処理のため）

**オプション**:
- `--days`: 集計対象の日数（デフォルト: 7）
- `--top`: 上位論文数（デフォルト: 10、HF未使用時のフォールバック）
- `--dry-run`: プレビューモード（Slackに送信しない）
- `--no-trends`: Tavilyトレンド調査をスキップ
- `--provider`: LLMプロバイダーの選択（ollama/openai/gemini、デフォルト: openai）

**設定項目** (`settings.yaml`):
- `defaults.arxiv_weekly.hf_top_n`: HFセクションの件数（デフォルト: 5）
- `defaults.arxiv_weekly.llm_top_n`: LLMセクションの件数（デフォルト: 5）

**定期実行の設定例（cron）**:
```bash
# 毎週月曜日10時に実行
0 10 * * 1 cd /path/to/minitools && /path/to/uv run arxiv-weekly
```

### X (Twitter) AI トレンドダイジェスト

X (Twitter) のトレンド、キーワード検索、フォロー中アカウントのタイムラインからAI関連情報を収集し、日本語要約をSlackに送信します。

**特徴**:
- 3ソース構成: トレンド（日本/グローバル）、キーワード検索、ユーザータイムライン監視
- LLMによるAI関連フィルタリングと日本語要約
- 3ソース並列収集で処理時間を最小化
- コスト最適化: トレンド名でLLMフィルタリング後にのみツイート取得

**オプション**:
- `--dry-run`: Slack送信なしのプレビュー
- `--region`: 地域指定（japan/global）
- `--provider`: LLMプロバイダー（デフォルト: gemini）
- `--test`: テストモード（最小件数で実行）
- `--no-trends`: トレンド検索をスキップ
- `--no-keywords`: キーワード検索をスキップ
- `--no-timeline`: ユーザータイムライン監視をスキップ

```bash
# 基本使用
uv run x-trend                    # デフォルト設定で実行
uv run x-trend --dry-run          # プレビューモード
uv run x-trend --region japan     # 日本トレンドのみ
uv run x-trend --provider gemini  # Gemini APIを使用
uv run x-trend --test             # テストモード

# ソースの選択
uv run x-trend --no-trends        # トレンド検索をスキップ
uv run x-trend --no-keywords      # キーワード検索をスキップ
uv run x-trend --no-timeline      # タイムライン監視をスキップ
```

### X フォロー中アカウント一覧

X（Twitter）のフォロー中アカウント一覧を取得し、`x-trend` の監視対象（`x_trend.watch_accounts`）の登録に流用できるYAMLを出力するユーティリティです。TwitterAPI.io 経由でフォロー一覧を取得し、`--format yaml` を指定すると `settings.yaml` にそのまま貼り付けられる形式で出力します。

**主な用途**:
- `x-trend --no-trends --no-keywords` で利用するユーザータイムライン監視リストの初期登録
- フォロー対象を一覧化して `settings.yaml` の編集を補助

**前提条件**:
- 環境変数 `TWITTER_API_IO_KEY` が設定済みであること

**オプション**:
- `--user`（必須）: 取得対象のXユーザー名（`@` 不要）
- `--limit`: 取得件数の上限（デフォルト: 取得可能な全件）
- `--format`: 出力形式
  - `list`（デフォルト）: 標準出力に1行1ユーザーで表示
  - `yaml`: `settings.yaml` の `x_trend.watch_accounts` 配下にそのまま貼れるYAML形式

```bash
uv run x-followings --user YOUR_USERNAME               # フォロー一覧を表示
uv run x-followings --user YOUR_USERNAME --limit 50    # 上限50件
uv run x-followings --user YOUR_USERNAME --format yaml # settings.yaml用YAML出力
```

### YouTube要約ツール

YouTube動画の音声を文字起こしし、要約を日本語で出力します。

**特徴**:
- MLX Whisperによる高速文字起こし
- Ollamaによる要約と翻訳
- Apple Silicon Mac最適化

**必要な環境**:
- Apple Silicon搭載Mac（MLX使用）
- FFmpeg
- 十分なストレージ（一時ファイル用）
- `uv sync --extra whisper`でインストール

**オプション**:
- `--url`, `-u`: YouTube動画のURL（必須）
- `--output_dir`, `-o`: 出力ディレクトリ（デフォルト: outputs）
- `--model_path`, `-m`: Whisperモデル（デフォルト: mlx-community/whisper-large-v3-turbo）
- `--no-save`: ファイル保存をスキップ

### YouTube Mail Digest ツール

特定の送信元メールに含まれる YouTube 動画を要約し、Slack 配信 + Notion 保存します。プロファイル単位で「送信元 → 保存先」を `settings.yaml` に定義して運用します。

**特徴**:
- 特定送信元（`from:`）のメール本文から YouTube 動画 URL を抽出（watch / youtu.be / shorts / embed を正規化し video_id で重複排除）
- 字幕を優先取得（手動→自動、ja→en）、字幕が無ければ MLX Whisper にフォールバック
- 日本語の要約文＋ポイント箇条書き（3〜7個）を生成（デフォルト Gemini）
- プロファイルごとに Slack / Notion の保存先を個別指定
- 重複動画はプロファイルごとに `processed.json` に記録してスキップ

**必要な環境**:
- Gmail API 認証（`credentials.json` / `token.pickle`、`google-alerts` / `medium` と共有）
- `settings.yaml` の `youtube_mail_digest.profiles`（送信元・保存先）定義
- Slack Webhook（例: `SLACK_YOUTUBE_MAIL_DIGEST_WEBHOOK_URL`）／ Notion API キー
- 字幕の無い動画で Whisper フォールバックを使う場合は `uv sync --extra whisper`

**オプション**:
- `--profile`: 処理するプロファイル名（未指定で全プロファイル）
- `--hours`: 過去何時間分のメールを取得するか（デフォルト: 24）
- `--date`: 特定日のメールを取得（YYYY-MM-DD）
- `--no-slack`: Slack 配信を無効化
- `--no-notion`: Notion 保存を無効化
- `--test`: 各プロファイル先頭1動画のみ処理
- `--dry-run`: Slack/Notion 送信なしのプレビュー
- `--provider`: 要約 LLM プロバイダ（gemini/openai/ollama）
- `--debug`: デバッグログ

## Notionデータベースの設定

各ツール用のNotionデータベースには以下のプロパティが必要です：

### ArXiv / Medium / Google Alerts共通
- `Title` (Title): 記事タイトル
- `Japanese Title` (Rich Text): 日本語タイトル
- `URL` (URL): 元記事のURL
- `Author` (Rich Text): 著者名
- `Summary` (Rich Text): 日本語要約
- `Date` (Date): 処理日付

### Medium追加
- `Claps` (Number): 拍手数
- `Translated` (Checkbox): 全文翻訳済みフラグ

### Google Alerts追加
- `Source` (Rich Text): ソース情報

## Docker トラブルシューティング

### Ollama接続エラー
```bash
# Ollamaサービスの状態確認
docker-compose ps ollama

# Ollamaログの確認
docker-compose logs ollama

# 接続テスト
docker-compose run minitools test
```

### メモリ不足エラー
```yaml
# docker-compose.yml でメモリ制限を調整
deploy:
  resources:
    limits:
      memory: 32G  # 環境に応じて調整
```

### Gmail認証エラー
```bash
# ホストマシンで先に認証
uv run medium --test

# 生成された token.pickle をコンテナで使用
docker-compose run minitools medium
```

### Windows固有の問題
- WSL2を有効化してDocker Desktopを使用推奨
- ファイルパス区切り文字の違いはDockerが自動処理

## トラブルシューティング

### Gmail API認証エラー
1. Google Cloud PlatformでGmail APIが有効になっているか確認
2. `credentials.json`が正しい場所にあるか確認
3. `token.pickle`を削除して再認証

### Ollama接続エラー
```bash
# Ollamaが起動しているか確認
ollama list

# 起動していない場合
ollama serve
```

### Notion保存エラー
- APIキーが正しいか確認
- データベースIDが正しいか確認
- 必要なプロパティが設定されているか確認

## 開発

### 開発環境のセットアップ
```bash
# 開発用依存関係のインストール
uv add --dev pytest ruff mypy

# コードフォーマット
uv run ruff format minitools/
uv run ruff check minitools/

# 型チェック
uv run mypy minitools/
```

### pre-commit hook の有効化

本リポジトリは `.githooks/pre-commit` でコミット前に ruff（format / check --fix）・mypy・pytest を自動実行します。hook はリポジトリ管理下にありますが、有効化はクローンごとに各自で設定する必要があります（`core.hooksPath` はローカル設定のため）。

```bash
# クローン後に一度だけ実行（このリポジトリの .githooks を使うよう設定）
git config core.hooksPath .githooks
```

設定後は `git commit` のたびに自動でチェックが走り、すべて通過しないとコミットできません。なお hook はコミット対象（ステージ済み）のファイルのみを再フォーマット・再ステージするため、ステージしていない無関係な変更がコミットに巻き込まれることはありません。

### テストの実行
```bash
# テストの実行
uv run pytest tests/

# カバレッジ付きテスト
uv run pytest tests/ --cov=minitools
```

### ログの確認
```bash
# ログファイルの場所
tail -f outputs/logs/arxiv.log
tail -f outputs/logs/medium_daily_digest.log
tail -f outputs/logs/google_alerts.log
tail -f outputs/logs/youtube.log
```

### uvの便利なコマンド

```bash
# 依存関係のツリー表示
uv pip tree

# 古い依存関係の確認
uv pip list --outdated

# 仮想環境の場所を確認
uv venv --python 3.11

# キャッシュのクリア（scipyエラー時などに有効）
uv cache clean
rm -rf /Users/$USER/.cache/uv  # 完全クリア

# プロジェクトの依存関係をロック
uv lock

# オプション機能の確認
uv sync --extra whisper  # YouTube要約機能
```

## ライセンス

MIT License