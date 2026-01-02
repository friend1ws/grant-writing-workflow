# Grant Workflow

研究費申請書作成を支援する Claude Code Skill 集

## 概要

Claude Code + VSCode を使って、研究費申請書の作成を効率化するためのツール群です。
5つのカスタムSkillを提供し、`/doc-xxx` コマンドで各機能を呼び出せます。

## ワークフロー

```
/doc-learn   → サンプルから学習
     ↓
/doc-draft   → 初稿作成
     ↓
/doc-improve → 改善・推敲
     ↓
/doc-papers  → 文献検索
     ↓
/doc-figure  → 図表生成
```

## 機能一覧

| Skill | コマンド | 機能 |
|-------|---------|------|
| doc-learn | `/doc-learn` | サンプル文書から構造・文体パターンを学習 |
| doc-draft | `/doc-draft` | outline.yaml から文書の初稿（mdファイル）を作成 |
| doc-improve | `/doc-improve` | 作成された文書を改善・推敲 |
| doc-papers | `/doc-papers` | PubMedから関連論文を検索し、引用リストを生成 |
| doc-figure | `/doc-figure` | 研究概要からポンチ絵（概念図）をSVG形式で生成 |

## ディレクトリ構成

```
grant-workflow/
├── .claude/
│   └── skills/
│       ├── doc-learn/
│       │   └── SKILL.md           # サンプル文書から学習
│       ├── doc-draft/
│       │   └── SKILL.md           # outline.yaml→初稿作成
│       ├── doc-improve/
│       │   └── SKILL.md           # 文書の改善・推敲
│       ├── doc-papers/
│       │   ├── SKILL.md           # PubMed文献検索
│       │   └── fetch_pubmed.py    # 検索スクリプト
│       └── doc-figure/
│           └── SKILL.md           # ポンチ絵(SVG)生成
├── samples/                       # 過去の申請書（学習用）
├── templates/
│   └── proposal_template.md       # 申請書テンプレート
├── config/
│   └── pubmed_config.yaml         # PubMed検索条件
├── drafts/
│   └── outline.yaml               # 申請書の箇条書き（入力用）
├── outputs/                       # 生成物
└── README.md
```

## 使い方

### 前提条件

- Claude Code がインストール済み
- VSCode（推奨）

### 基本ワークフロー

```bash
# 1. リポジトリをクローン
git clone <repository-url>
cd grant-workflow

# 2. Claude Code を起動
claude

# 3. 過去の申請書を samples/ に配置して学習
/doc-learn

# 4. drafts/outline.yaml に箇条書きを作成し、初稿を生成
/doc-draft

# 5. 生成された初稿を改善・推敲
/doc-improve

# 6. 関連論文を検索
/doc-papers

# 7. ポンチ絵を生成
/doc-figure
```

## 各Skillの詳細

### /doc-learn - サンプル学習

`samples/` 内のサンプル文書から構造・文体パターンを学習します。
- 各セクションの文字数目安
- 段落構成パターン
- 文体・表現の特徴

### /doc-draft - 初稿作成

`drafts/outline.yaml` の箇条書きから、文書の初稿（mdファイル）を生成します。

**入力例 (drafts/outline.yaml):**
```yaml
background:
  social:           # 社会的背景
    - がんは死因第1位
  academic:         # 学術的背景
    - ゲノム解析技術の進歩
  issues:           # 課題
    - 検出精度の限界

objectives:
  main:
    - 高精度な変異検出システム開発
  sub:
    - 臨床実装

approach:
  - 深層学習モデル構築
  - 大規模データ統合

expected_outcomes:
  - 論文発表
  - 臨床ツール開発
```

**出力:** `outputs/proposal_draft.md`（初稿）

### /doc-improve - 文書改善

作成された文書を改善・推敲します。
- 文章の論理構成を強化
- 学術的な表現に洗練
- 文字数の調整
- 冗長な表現の削除

**入力:** `outputs/proposal_draft.md` または任意のmdファイル
**出力:** 改善された文書

### /doc-papers - 文献検索

`config/pubmed_config.yaml` の設定に基づいてPubMedから論文を検索します。

**設定例:**
```yaml
search:
  keywords:
    - "cancer genomics"
    - "machine learning"
  years: 5          # 過去5年以内
  max_results: 50
output:
  format: markdown  # markdown / bibtex
  include_abstract: true
```

### /doc-figure - ポンチ絵生成

研究概要から概念図をSVG形式で生成します。
- 研究フロー図
- 背景→課題→解決策→成果の概念図
- 研究計画タイムライン

## 依存関係

`/doc-papers` を使用する場合のみ、以下が必要です：

```bash
pip install biopython
```

## ライセンス

MIT License
