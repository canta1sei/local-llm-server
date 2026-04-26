# local-llm-server

複数プロジェクトから共有して使える、Docker Compose ベースのローカル LLM サーバー構成。

> **「貧乏人のローカルLLM」** — APIコスト$0で、個人開発を全力で回すための土台。

---

## なにこれ

- **共有のollamaサーバーを1台立てて**、複数プロジェクトのコンテナから同じ LLM API を叩けるようにする構成集。
- モデルは1回 pull すれば全プロジェクトから使える（ストレージも回線も節約）。
- **OpenAI互換API**(`/v1/chat/completions` 等)なので、コードを変えずに将来クラウド（OpenAI、Anthropic 等）にスイッチ可能。
- NVIDIA GPU パススルー対応。

## 思想

1. **APIコスト$0で殴り続ける** — 個人開発・試作フェーズで有償 API を叩き続けるのはお財布に厳しい。ローカル LLM なら気兼ねなくガンガン試せる。
2. **モデルは資産** — 一度 pull したらボリュームに永続化。プロジェクト跨いで使い回す。重複ダウンロードしない。
3. **クラウド移行は env 1行** — `LOCAL_LLM_BASE_URL` を切り替えるだけで OpenAI 互換 API のクラウドに引っ越せる設計。
4. **シンプルに留める** — 自動 pull 等の凝った仕組みは入れない。標準 ollama ワークフローで運用する。困ったときに調べやすい。

## アーキテクチャ

```
┌─ ローカルPC ──────────────────────────────────────────┐
│                                                        │
│  Dockerボリューム: ollama_shared_data                  │
│  ├─ llava:7b                                           │
│  ├─ llama3.1:8b                                        │
│  └─ ...                                                │
│        ▲                                               │
│        │ mount (/root/.ollama)                         │
│  ┌─────┴──────────────────┐                          │
│  │ ollama-server          │ ← shared-llm-network      │
│  │ (このリポジトリ)        │   経由でAPI公開            │
│  └────────────────────────┘                          │
│        ▲           ▲           ▲                       │
│        │API        │API        │API                    │
│  ┌─────┴────┐ ┌────┴─────┐ ┌──┴────────┐            │
│  │プロジェクトA│ │プロジェクトB│ │プロジェクトC│        │
│  └──────────┘ └──────────┘ └───────────┘            │
│                                                        │
└────────────────────────────────────────────────────────┘
```

- **ボリューム** `ollama_shared_data` にモデルが永続化される
- **ネットワーク** `shared-llm-network` 経由で各プロジェクトから接続
- 各プロジェクトは hostname `ollama-server` で API にアクセス

## 必要な環境

- Docker / Docker Compose
- NVIDIA GPU + nvidia-container-toolkit（CPU でも動くが激遅。GPU 必須レベル）
- ディスク容量（モデル1個あたり数GB〜10GB）

## セットアップ

### 1. 共有ネットワーク作成（初回のみ）

```bash
docker network create shared-llm-network
```

### 2. 共有ボリューム作成（初回のみ）

```bash
docker volume create ollama_shared_data
```

### 3. サーバー起動

```bash
docker compose up -d
```

### 4. 必要なモデルを pull（初回1回）

各プロジェクトが必要とするモデルを `docker exec` で pull する。pull したモデルはボリュームに永続化されるので次回以降は不要。

```bash
docker exec ollama-server ollama pull <モデル名>
```

導入済みモデルの確認：

```bash
docker exec ollama-server ollama list
```

## プロジェクトからの接続方法

### 1. プロジェクトの `docker-compose.yml` に追記

```yaml
services:
  your-app:
    # ...
    networks:
      - default
      - shared-llm-network

networks:
  shared-llm-network:
    external: true
```

### 2. プロジェクトの `.env` で接続先を指定

```bash
# OpenAI互換エンドポイント
LOCAL_LLM_BASE_URL=http://ollama-server:11434/v1
LOCAL_LLM_MODEL=llama3.1:8b

# Ollama native API（必要な場合）
OLLAMA_BASE_URL=http://ollama-server:11434
```

### 3. 接続テスト

```bash
# プロジェクトのコンテナ内から、または localhost から
curl http://localhost:11434/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model":"llama3.1:8b","messages":[{"role":"user","content":"hello"}]}'
```

## モデルを追加したいとき

新しいモデルを使いたくなったら、**ローカルのターミナルで以下を実行**（ollama-server が起動している状態で）。

```bash
# 1. モデルを pull（一回だけ。以降はボリュームに残る）
docker exec ollama-server ollama pull <モデル名>

# 例: gemma4:e4b を追加する場合
docker exec ollama-server ollama pull gemma4:e4b
```

完了したら確認：

```bash
docker exec ollama-server ollama list
```

あとは各プロジェクトの `.env` でモデル名を切り替えるだけで使える。

```bash
LOCAL_LLM_MODEL=gemma4:e4b
```

> **ヒント**: モデルサイズの目安  
> `7b` 〜 `8b` → 約5GB、GPU 6GB以上推奨  
> `12b` → 約7GB、GPU 8GB以上推奨  
> `e4b`（Gemma4等の有効4Bパラメータ） → 約10GB、GPU 8GB以上推奨

## クラウドへの移行

ローカルじゃ性能が足りなくなったら、`.env` を以下に書き換えるだけ。

**OpenAI に切り替え:**
```bash
LOCAL_LLM_BASE_URL=https://api.openai.com/v1
LOCAL_LLM_MODEL=gpt-4o-mini
OPENAI_API_KEY=sk-...
```

**Anthropic（OpenAI互換エンドポイント経由）:**
```bash
LOCAL_LLM_BASE_URL=https://api.anthropic.com/v1
LOCAL_LLM_MODEL=claude-haiku-4-5
ANTHROPIC_API_KEY=sk-ant-...
```

OpenAI 互換クライアントを使ってる限り、コード変更ゼロで切り替えできる。

## 運用例

| プロジェクト | 用途 | 利用モデル |
| --- | --- | --- |
| [mcz-lyric-video-maker](https://github.com/canta1sei) | 歌詞認識・字幕生成 | `gemma4:e4b`（テキスト）、`llava:7b`（OCR） |

新しく使い始めたプロジェクトはここに追記。

## 構成のFAQ

**Q. なんで `image: ollama/ollama:latest` のまま？ Dockerfile で起動時自動 pull すれば便利では？**

A. やらない方針。理由：
- モデルはボリュームに永続化されるので、起動の度にチェックする意味が薄い
- モデル名を Dockerfile にハードコードすると、新規プロジェクト追加の度にこのリポジトリのリビルドが必要になる
- ollama 標準の `ollama pull` ワークフローから外れると、トラブル時の調査がしづらい
- シンプルが正義

**Q. ボリューム `ollama_shared_data` を `external: true` にしてる理由は？**

A. うっかり `docker compose down -v` でモデル全消去事故を防ぐため。external 指定だと compose が削除しない。

**Q. ネットワーク `shared-llm-network` を `external: true` にしてる理由は？**

A. 複数の独立した docker-compose プロジェクト間で共有するため。external じゃないと、このリポジトリがネットワークの所有者になってしまい、他プロジェクトから参照しにくくなる。

## ライセンス

[MIT](LICENSE)
