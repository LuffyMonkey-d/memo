# Memo App - データモデル

---

## リンク解決方式

`[[...]]` リンクは **ID ベース** で解決する（Notion 方式）。

- DB 上: `content` に `[[uuid]]` 形式で保存
- 表示時: エディタが UUID をノートタイトルに変換して描画
- タイトル変更してもリンクが壊れない

---

## ER 図

```
notes ──1:N── note_tags ──N:1── tags
  │
  ├──1:N── note_links（source_note_id）
  └──1:N── note_links（target_note_id）
```

---

## テーブル定義

### notes

```sql
CREATE TABLE notes (
    id          UUID        PRIMARY KEY DEFAULT gen_random_uuid(),
    title       VARCHAR(255) NOT NULL,
    content     TEXT        NOT NULL DEFAULT '',
    is_pinned   BOOLEAN     NOT NULL DEFAULT false,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

| カラム | 型 | 制約 | 説明 |
|--------|-----|------|------|
| id | UUID | PK, auto | `gen_random_uuid()` で自動生成 |
| title | VARCHAR(255) | NOT NULL | ユニーク制約なし（ID ベースリンクなので同名OK） |
| content | TEXT | NOT NULL, default '' | Markdown 本文。`[[uuid]]` 形式でリンクを埋め込む |
| is_pinned | BOOLEAN | NOT NULL, default false | ピン留めフラグ |
| created_at | TIMESTAMPTZ | NOT NULL, default now() | 作成日時 |
| updated_at | TIMESTAMPTZ | NOT NULL, default now() | 更新日時 |

- `TIMESTAMPTZ` を使用（タイムゾーン付き。マルチプラットフォーム対応に必須）
- `title` にユニーク制約なし（ID ベースリンクのため同名ノート許容）

### tags

```sql
CREATE TABLE tags (
    id         UUID        PRIMARY KEY DEFAULT gen_random_uuid(),
    name       VARCHAR(50) NOT NULL UNIQUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

| カラム | 型 | 制約 | 説明 |
|--------|-----|------|------|
| id | UUID | PK, auto | 主キー |
| name | VARCHAR(50) | NOT NULL, UNIQUE | タグ名。重複不可 |
| created_at | TIMESTAMPTZ | NOT NULL, default now() | 作成日時 |

- `updated_at` 不要（タグ名の変更は想定しない）

### note_tags（中間テーブル: notes ↔ tags の多対多）

```sql
CREATE TABLE note_tags (
    note_id UUID NOT NULL REFERENCES notes(id) ON DELETE CASCADE,
    tag_id  UUID NOT NULL REFERENCES tags(id)  ON DELETE CASCADE,
    PRIMARY KEY (note_id, tag_id)
);
```

| カラム | 型 | 制約 | 説明 |
|--------|-----|------|------|
| note_id | UUID | NOT NULL, FK → notes.id | ノート |
| tag_id | UUID | NOT NULL, FK → tags.id | タグ |
| — | — | PK (note_id, tag_id) | 複合主キー。同じノートに同じタグは2回つけられない |

- `ON DELETE CASCADE`: ノートまたはタグ削除時に紐づけも自動削除

### note_links（中間テーブル: notes の自己参照多対多）

```sql
CREATE TABLE note_links (
    source_note_id UUID NOT NULL REFERENCES notes(id) ON DELETE CASCADE,
    target_note_id UUID NOT NULL REFERENCES notes(id) ON DELETE CASCADE,
    PRIMARY KEY (source_note_id, target_note_id)
);
```

| カラム | 型 | 制約 | 説明 |
|--------|-----|------|------|
| source_note_id | UUID | NOT NULL, FK → notes.id | リンク元ノート |
| target_note_id | UUID | NOT NULL, FK → notes.id | リンク先ノート |
| — | — | PK (source_note_id, target_note_id) | 複合主キー |

- `ON DELETE CASCADE`: ノート削除時にリンクも自動削除
- フォワードリンク: `WHERE source_note_id = ?` で取得
- バックリンク: `WHERE target_note_id = ?` で取得

---

## インデックス

```sql
-- ピン留めノートの取得（サイドバー）
CREATE INDEX idx_notes_is_pinned ON notes(is_pinned) WHERE is_pinned = true;

-- 最近のノート一覧（サイドバー）
CREATE INDEX idx_notes_created_at ON notes(created_at DESC);

-- バックリンク取得（ノート下部）
CREATE INDEX idx_note_links_target ON note_links(target_note_id);

-- タグでノートをフィルタ
CREATE INDEX idx_note_tags_tag_id ON note_tags(tag_id);

-- 全文検索（タイトル + 本文）
CREATE INDEX idx_notes_search ON notes
    USING GIN (to_tsvector('simple', title || ' ' || content));
```

- `note_tags.note_id` と `note_links.source_note_id` は複合 PK の先頭カラムなので追加インデックス不要

---

## API 設計（REST）

### Notes

| メソッド | パス | 説明 |
|----------|------|------|
| `GET` | `/api/notes` | ノート一覧取得（サイドバー用） |
| `POST` | `/api/notes` | ノート作成 |
| `GET` | `/api/notes/:id` | ノート詳細取得 |
| `PATCH` | `/api/notes/:id` | ノート更新（タイトル・本文・ピン留め） |
| `DELETE` | `/api/notes/:id` | ノート削除 |

### Tags

| メソッド | パス | 説明 |
|----------|------|------|
| `GET` | `/api/tags` | タグ一覧取得 |
| `POST` | `/api/tags` | タグ作成 |
| `DELETE` | `/api/tags/:id` | タグ削除 |
| `POST` | `/api/notes/:id/tags` | ノートにタグを付ける |
| `DELETE` | `/api/notes/:id/tags/:tagId` | ノートからタグを外す |

### Search

| メソッド | パス | 説明 |
|----------|------|------|
| `GET` | `/api/notes/search?q=keyword` | タイトル・本文・タグで検索 |

### Links

| メソッド | パス | 説明 |
|----------|------|------|
| `GET` | `/api/notes/:id/backlinks` | このノートを参照しているノート一覧 |

**リンク管理方式: 自動抽出**
- ノート保存時（`POST` / `PATCH`）にバックエンドが本文中の `[[uuid]]` を解析
- `note_links` テーブルを自動更新（追加・削除）
- フロントはリンクを意識せず、ノートの保存だけ行えばよい
- これにより本文の `[[uuid]]` と `note_links` テーブルの整合性が常に保証される
