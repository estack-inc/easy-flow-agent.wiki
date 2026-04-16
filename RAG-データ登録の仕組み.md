# RAG データ登録の仕組み

作成日: 2026-04-16  
作成者: mell-takeda

---

Easy Flow の RAG（Retrieval-Augmented Generation）では、pgvector にベクトルデータを登録する 2 つの仕組みがある。

## 1. AGENTS.md ルール投入（事前登録）

各エージェントの振る舞いルール（`AGENTS.md` / `AGENTS-CORE.md`）をチャンク分割してベクトル化し、pgvector に登録する。

- **sourceType**: `agents_rule`
- **実行タイミング**: デプロイ時に手動実行
- **コマンド**:

```bash
npx tsx packages/migrate-memory/src/cli.ts migrate-memory agents \
  --namespace agent:<agentId> \
  --backend pgvector
```

- **用途**: エージェントのコアルール・ガイドラインの登録
- **特徴**: 冪等（同一内容は重複登録されない）

## 2. 会話メモリの自動蓄積（リアルタイム + Compaction）

日常の会話を通じて、メモリが pgvector に自動蓄積される。

### リアルタイム蓄積（ingest）

- 各メッセージ受信時に `ingest()` が呼ばれ、即座にベクトル化・upsert
- **sourceType**: `session_turn`
- セッション中の会話ターンが逐次的にベクトル DB に保存される

### Compaction（定期バッチ処理）

- **`compactAfterDays`**（デフォルト: 7 日）で制御
- `compact()` メソッドが古い会話ターンを読み出し、チャンク分割・ベクトル化・upsert
- 要約や統合は行わず、元テキストをそのまま保存（重複排除あり）
- OpenClaw Runtime が古いセッションファイルの削除を担当

### 蓄積の効果

- 蓄積量が増えるほど、エージェントの応答に過去の文脈が反映される
- セマンティック検索により、類似の過去会話が参照される
- トークン効率が向上（全履歴をプロンプトに含める必要がない）

## 今後の課題

- **任意ドキュメントの事前登録**: PDF・マニュアル等を汎用的にベクトル化して登録する仕組みは未実装（検討中）

## 関連リソース

- Spec: `specs/pinecone-memory/requirement.md`, `specs/pinecone-memory/design.md`
- 移行ツール: `packages/migrate-memory/`
- pgvector プラグイン: `packages/openclaw-pgvector-plugin/`
- [Pinecone Context Engine 導入効果・リスク分析](Pinecone-Context-Engine-導入効果・リスク分析)
