# RAG データ登録の仕組み

作成日: 2026-04-16  
更新日: 2026-04-16  
作成者: mell-takeda

---

Easy Flow の RAG（Retrieval-Augmented Generation）では、pgvector にベクトルデータを登録する 3 つの仕組みがある。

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

## 2. ドキュメント事前登録（ingest-document）

任意のドキュメントやウェブページを事前にベクトル化して pgvector に登録する。

- **sourceType**: `document`
- **実行タイミング**: 手動実行（業務マニュアル・FAQ 等の初期投入時）
- **コマンド**:

```bash
npx tsx packages/migrate-memory/src/cli.ts ingest-document \
  --namespace agent:<agentId> \
  [--category <カテゴリ>] \
  [--dry-run] \
  <ソース...>
```

### 対応形式

| 形式 | 拡張子/パターン | 抽出方法 |
|------|----------------|---------|
| テキスト/Markdown | `.txt`, `.md`, `.markdown`, `.text` | 直接読み込み |
| Word | `.docx` | mammoth |
| Excel | `.xlsx` | xlsx (SheetJS) → CSV 変換 |
| PowerPoint | `.pptx` | jszip → slide XML テキスト抽出 |
| PDF | `.pdf` | pdf-parse |
| URL (HTML) | `http://`, `https://` | fetch + cheerio |
| Google Docs | `docs.google.com/document/d/...` | export URL → テキスト |
| Google Sheets | `docs.google.com/spreadsheets/d/...` | export URL → CSV |
| Google Slides | `docs.google.com/presentation/d/...` | export URL → テキスト |

### 使用例

```bash
# テキスト/Markdown（複数ファイル対応）
easy-flow ingest-document --namespace agent:mell manual.md faq.txt guide.md

# Office ファイル
easy-flow ingest-document --namespace agent:mell --category manual report.docx data.xlsx slides.pptx

# PDF
easy-flow ingest-document --namespace agent:mell --category policy 就業規則.pdf

# URL（ウェブページ）
easy-flow ingest-document --namespace agent:mell https://example.com/guide

# Google Docs（公開ドキュメント）
easy-flow ingest-document --namespace agent:mell "https://docs.google.com/document/d/xxx/edit"

# ドライラン（実際に登録せず確認のみ）
easy-flow ingest-document --namespace agent:mell --dry-run *.md
```

### 特徴

- **冪等**: 同一ソースの再登録時は古いチャンクを削除してから再投入（stale データが残らない）
- **カテゴリ分類**: `--category` で用途別にフィルタリング可能（例: `manual`, `faq`, `policy`）
- **reranker 重み**: `document` は `agents_rule`(1.0) に次ぐ 0.9 で、会話メモリ(0.6)より優先される

### 制限事項

- Google Docs/Sheets/Slides は**公開ドキュメント**（リンクを知っている人全員が閲覧可）のみ対応。非公開ドキュメントは Google API の認証設定が別途必要

## 3. 会話メモリの自動蓄積（リアルタイム + Compaction）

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

## 関連リソース

- Spec: `specs/pinecone-memory/requirement.md`, `specs/pinecone-memory/design.md`
- 移行ツール: `packages/migrate-memory/`
- pgvector プラグイン: `packages/openclaw-pgvector-plugin/`
- [Pinecone Context Engine 導入効果・リスク分析](Pinecone-Context-Engine-導入効果・リスク分析)
