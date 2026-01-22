# Codex Autonomous Starter

OpenAI Codex CLI を使った**完全自律型 AI 開発**のためのテンプレートリポジトリ。

ユーザーは「何を作りたいか」を伝えるだけ。要件定義から実装、テスト、継続的改善まで、AI エージェントが自律的に遂行する。

---

## 特徴

- **フェーズ分割型ワークフロー**: 仕様策定 → 自律実装 → 継続的改善
- **ゴールドリブン・アプローチ**: ユーザーの目的から最適な要件を導出
- **TDD + SDD**: テスト駆動 + 仕様駆動の厳密な開発プロセス
- **自己完結型**: 追加の質問なしで実装完了まで到達
- **継続開発対応**: 初期構築後のリファクタリング・機能追加にも対応
- **フィードバック駆動改善**: ユーザーフィードバックから自動で PR 作成

---

## クイックスタート

### 1. テンプレートを使用

```bash
# GitHub からテンプレートとしてリポジトリを作成
# または直接クローン
git clone https://github.com/YOUR_ORG/codex-autonomous-starter.git my-project
cd my-project
```

### 2. Codex CLI をインストール

```bash
npm install -g @openai/codex
```

### 3. OpenAI API キーを設定

```bash
export OPENAI_API_KEY="sk-..."
```

### 4. プロジェクトを開始

```bash
codex "タスク管理アプリを作りたい。シンプルで使いやすいものがいい。"
```

これだけで、エージェントが：
1. 市場調査・競合分析を実施
2. REQUIREMENTS.md（要件定義書）を作成
3. ユーザー承認後、完全自律で実装
4. テストを書きながら TDD で開発
5. PR を作成して完了報告

---

## ワークフロー概要

```
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  フェーズ1: 目的起点の仕様策定                                        │
│  ─────────────────────────────                                       │
│  ユーザーの目的を理解 → 市場調査 → REQUIREMENTS.md 作成              │
│  → ユーザー承認                                                      │
│                                                                     │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  フェーズ2: 完全自律実装                                              │
│  ─────────────────────                                               │
│  ExecPlan 生成 → TDD サイクル → 追加質問なしで実装完了               │
│  → PR 作成 → 「MISSION COMPLETE」                                    │
│                                                                     │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  フェーズ3: 継続的改善（オプション）                                   │
│  ──────────────────────────────                                      │
│  フィードバック収集 → 自動分類 → GitHub Issue 作成                   │
│  → 条件を満たせば自動で PR 作成                                       │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## ディレクトリ構成

```
.
├── AGENTS.md                          # エージェント動作の中核定義
├── CONTEXT.md                         # プロジェクトコンテキスト（テンプレート）
├── README.md                          # このファイル
│
├── .codex/
│   ├── config.toml                    # Codex CLI 設定
│   └── requirements.example.toml      # 管理者制約テンプレート
│
└── .agent/
    ├── REQUIREMENTS_TEMPLATE.md       # 要件定義書テンプレート
    ├── SECURITY_POLICY.md             # セキュリティポリシー
    ├── PLANS.md                       # ExecPlan 管理
    ├── plans/                         # 個別の ExecPlan ファイル
    │   └── EXAMPLE_execplan.md
    └── guidelines/
        ├── UI_UX.md                   # UI/UX 開発ガイドライン
        ├── FEEDBACK_WORKFLOW.md       # フィードバック駆動ワークフロー
        ├── ERROR_HANDLING.md          # エラーハンドリングガイドライン
        ├── AGENT_EVALUATION.md        # エージェント評価・品質保証
        └── OBSERVABILITY.md           # オブザーバビリティ設計
```

---

## 主要ファイルの説明

### AGENTS.md

エージェントの動作を定義する中核ファイル。Codex CLI が最初に読み込む。

- フェーズ分割型ワークフローの定義
- TDD + SDD の実装ルール
- 継続開発モードの判断基準
- コミット規約（Conventional Commits）

### .codex/config.toml

Codex CLI の設定ファイル。プロジェクトレベルで自動読み込み。

```toml
# 使用モデル
model = "gpt-5.2-codex"

# サンドボックスモード
sandbox_mode = "workspace-write"

# 承認ポリシー（autonomous プロファイルでは "never"）
approval_policy = "untrusted"
```

**プロファイル**:
- `autonomous`: 完全自律モード（推奨）
- `research`: 読み取り専用の調査モード
- `development`: ネットワークアクセス有効の開発モード

### .agent/REQUIREMENTS_TEMPLATE.md

フェーズ1 で生成される REQUIREMENTS.md のテンプレート。

- ビジョンとゴール
- 市場・競合調査結果
- 機能要件（MVP / 体験向上 / 差別化）
- 技術スタック選定
- UI/UX コンセプト
- テスト戦略
- フィードバック機能の設定

---

## 設定のカスタマイズ

### サンドボックス設定

```toml
# .codex/config.toml

# 安全モード（推奨）
sandbox_mode = "workspace-write"

[sandbox_workspace_write]
network_access = false          # ネットワークアクセス
writable_roots = ["."]          # 書き込み可能なパス
```

### 承認ポリシー

| ポリシー | 動作 |
|---------|------|
| `untrusted` | 安全でない操作は承認を要求（推奨） |
| `on-failure` | 失敗時のみ承認要求 |
| `on-request` | モデルが判断 |
| `never` | 承認を要求しない（完全自律） |

### MCP サーバー（拡張機能）

```toml
# Playwright による UI 自動検証
[mcp_servers.playwright]
command = "npx"
args = ["-y", "@playwright/mcp@latest"]
```

---

## 継続開発モード

初期構築完了後も、機能追加・リファクタリング・バグ修正に対応。

### 変更規模の判断

| 規模 | 例 | ExecPlan | REQUIREMENTS.md 更新 |
|------|-----|----------|---------------------|
| 軽微 | タイポ修正、1-2ファイルのバグ修正 | 不要 | 不要 |
| 中規模 | 新機能追加、部分リファクタリング | 必要 | 検討 |
| 大規模 | アーキテクチャ変更、技術スタック変更 | 必須 | 必須 |

### 使用例

```bash
# 軽微な修正
codex "ログインボタンの色を青から緑に変更して"

# 中規模の機能追加
codex "ユーザープロフィール画面に通知設定を追加したい"

# 大規模な変更
codex "認証方式を JWT から OAuth 2.0 に移行したい"
```

---

## フィードバック駆動改善（フェーズ3）

ユーザーからのフィードバックを自動的に実装に反映。

### 有効化

REQUIREMENTS.md 作成時に設定：

```toml
# .codex/feedback_config.toml
[feedback]
enabled = true

[auto_implement]
enabled = true
max_priority = "low"        # low までは自動実装
```

### ワークフロー

```
[ユーザーがフィードバック投稿]
       ↓
[アプリが GitHub Issue 作成]
       ↓
[auto-implement ラベル付与]
       ↓
[GitHub Actions → Codex CLI 実行]
       ↓
[自動で PR 作成]
```

詳細は [.agent/guidelines/FEEDBACK_WORKFLOW.md](.agent/guidelines/FEEDBACK_WORKFLOW.md) を参照。

---

## セキュリティ

### 基本原則

- **最小権限の原則**: タスクに必要な最小限の権限のみ使用
- **可逆性の確保**: 破壊的変更は段階的に実行、ロールバック手順を記録
- **シークレット保護**: 環境変数パターンで機密情報を除外

### 環境変数の除外パターン

```toml
exclude = [
    "AWS_*", "AZURE_*", "GOOGLE_*",
    "*_API_KEY", "*_SECRET*", "*_TOKEN", "*_PASSWORD",
    "DATABASE_*", "DB_*"
]
```

詳細は [.agent/SECURITY_POLICY.md](.agent/SECURITY_POLICY.md) を参照。

---

## 開発ガイドライン

### エラーハンドリング

生のエラーをユーザーに見せないための実装パターン。

- Error Boundary（React）の実装
- API エラーレスポンスの標準化
- ユーザーフレンドリーなエラーメッセージ設計
- 構造化ログとセンシティブ情報のマスキング

詳細は [.agent/guidelines/ERROR_HANDLING.md](.agent/guidelines/ERROR_HANDLING.md) を参照。

### エージェント評価・品質保証

エージェントが生成したコードの品質を評価するための基準。

- REQUIREMENTS.md の評価チェックリスト
- 生成コードのレビュー基準
- 自動チェック（CI）の設定
- ワークフロー全体のメトリクス

詳細は [.agent/guidelines/AGENT_EVALUATION.md](.agent/guidelines/AGENT_EVALUATION.md) を参照。

### オブザーバビリティ

エージェントの動作とアプリケーションの状態を可視化。

- Decision Log（意思決定の記録）
- 構造化ログの実装
- リクエストトレーシング
- メトリクス収集とアラート設定

詳細は [.agent/guidelines/OBSERVABILITY.md](.agent/guidelines/OBSERVABILITY.md) を参照。

---

## よくある質問

### Q: Codex CLI のバージョンは？

最新版を推奨。`npm install -g @openai/codex` でインストール。

### Q: Claude Code でも使える？

AGENTS.md の設計思想は Claude Code でも適用可能。ただし、設定ファイル（.codex/config.toml）は Codex CLI 固有の形式。

### Q: 既存プロジェクトに適用できる？

可能。`.agent/` と `.codex/` をコピーし、CONTEXT.md にプロジェクト情報を記載すればエージェントが既存コードベースを理解して作業を開始する。

### Q: ネットワークアクセスが必要な場合は？

```toml
[sandbox_workspace_write]
network_access = true
```

ただし、セキュリティリスクを理解した上で使用すること。

---

## 貢献

Issue や Pull Request を歓迎します。

1. Fork する
2. Feature ブランチを作成 (`git checkout -b feature/amazing-feature`)
3. コミット (`git commit -m 'feat: add amazing feature'`)
4. Push (`git push origin feature/amazing-feature`)
5. Pull Request を作成
