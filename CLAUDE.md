# local-llm-server

複数プロジェクトから共有する Ollama LLM サーバーの構成リポジトリ。

## ⚠️ このリポジトリは Public

GitHub に公開してるので、秘匿情報は **絶対にコミットしない**。

- API キー、パスワード、トークン、個人情報、社内固有名詞などは入れない
- `.env` 等の秘匿ファイルは `.gitignore` 済み。新たに環境変数ファイルを増やす場合も必ず gitignore する
- モデル名・ポート番号・ネットワーク名・コンテナ名は公開して問題なし
- 何か変更を入れる前に「これ公開して大丈夫？」を一度自問する

## 構成の前提

外部から参照される識別子は固定値。変えると依存する全プロジェクトに影響する。

| 種別 | 名前 |
| --- | --- |
| コンテナ名（hostname） | `ollama-server` |
| 共有ネットワーク | `shared-llm-network`（external） |
| 共有ボリューム | `ollama_shared_data`（external） |
| ポート | `11434` |

これらを変える時は影響範囲を必ず確認する（`grep -r ollama-server ~/workspace/` 等）。

## 設計方針

- **シンプル運用**: Dockerfile / entrypoint.sh は作らない。公式イメージそのまま使う
- **モデルの自動 pull はしない**: ユーザーが `docker exec` で必要なときに手動 pull
- **OpenAI互換APIを優先**: `/v1/chat/completions` を基本とし、ollama native API はフォールバック扱い
- **詳しい設計判断の理由は README.md の「構成のFAQ」を参照**

## 開発フロー

ユーザーのグローバル CLAUDE.md に準拠：

1. コード変更前に `gh issue create` で起票
2. 実装後はユーザーに動作確認を依頼してから commit
3. コミットメッセージに `closes #N` を含めて push（GitHub の自動クローズに任せる）
4. `gh issue close` は使わない
