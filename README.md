# Memo - マルチプラットフォームメモアプリ

TUI / Web / Desktop Widget の3つのインターフェースで使えるメモアプリ。
武者修行プロジェクトとして段階的に構築する。

## 技術構成

| レイヤー | 技術 | 理由 |
|---------|------|------|
| Web フロント | Next.js (App Router) + FSD | 実務と同じ構成 |
| バックエンドAPI | FastAPI（学習メイン）/ Go（チャレンジ） | オニオンアーキテクチャで構築 |
| DB | PostgreSQL | 実務と同じ |
| TUI | Go + Bubble Tea | 後で実装 |
| Desktop Widget | Tauri | 後で実装 |

## ディレクトリ構成

```
memo/
├── README.md
├── docs/               # ドキュメント
│   ├── er-diagram.drawio  # ER図（draw.io）
│   └── schema.md          # テーブル定義（テキスト）
├── web/                # Next.js + FSD
├── api-python/         # FastAPI + オニオンアーキテクチャ
├── api/                # Go + オニオンアーキテクチャ（後で）
├── tui/                # Go TUI（後で）
└── widget/             # Tauri（後で）
```

## アーキテクチャ

### フロントエンド: FSD（Feature-Sliced Design）

```
web/
├── app/          # Next.js App Router のルーティング
├── features/     # 機能単位のモジュール
├── entities/     # ビジネスエンティティ
├── shared/       # 共通ユーティリティ
└── widgets/      # ページを構成する大きなブロック
```

### バックエンド: オニオンアーキテクチャ

```
api-python/
├── domain/           # 中心：Entity, Value Object, Repository Interface
├── application/      # ユースケース
├── infrastructure/   # DB実装, 外部API
└── presentation/     # HTTP ハンドラ（FastAPI）
```

## 進捗

- [x] モノレポ構成決定
- [x] Next.js プロジェクト作成 (`web/`)
- [ ] ドメインモデル設計
- [ ] ER図作成
- [ ] DB スキーマ定義
- [ ] FastAPI プロジェクト作成 (`api-python/`)
- [ ] Go API プロジェクト作成 (`api/`)

## 開発

```bash
# フロントエンド
cd web && npm run dev

# バックエンド（FastAPI）- 後で追加
cd api-python && uv run uvicorn app.main:app --reload

# バックエンド（Go）- 後で追加
cd api && go run cmd/server/main.go
```
