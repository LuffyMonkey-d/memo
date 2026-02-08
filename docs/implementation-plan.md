# Memo App - 実装計画

## 方針

**垂直スライス方式**: 1機能ずつ DB → API → UI を貫通させる。
Walking Skeleton で最小限の動くものを早期に確保する。

## 技術スタック

| レイヤー | 技術 |
|----------|------|
| フロントエンド (Web) | Next.js 15 (App Router) + Tailwind CSS |
| フロントエンド設計 | FSD (Feature-Sliced Design) |
| バックエンド | FastAPI（学習用）→ Go（再実装） |
| バックエンド設計 | オニオンアーキテクチャ |
| DB | PostgreSQL |
| 認証（MVP 外） | JWT |

---

## Milestone 0: 環境構築

- [ ] [#1 PostgreSQL セットアップ（Docker Compose）](https://github.com/LuffyMonkey-d/memo/issues/1)
- [ ] [#2 FastAPI プロジェクト作成（オニオンアーキテクチャ）](https://github.com/LuffyMonkey-d/memo/issues/2)
- [ ] [#3 Next.js プロジェクト確認 + FSD ディレクトリ構成整備](https://github.com/LuffyMonkey-d/memo/issues/3)

**完了条件**: API サーバーと DB が接続でき、フロントが起動する

---

## Milestone 1: Walking Skeleton（ノート作成 + 一覧）

- [ ] [#4 ノート作成 API（POST /api/notes）](https://github.com/LuffyMonkey-d/memo/issues/4)
- [ ] [#5 ノート一覧 API（GET /api/notes）](https://github.com/LuffyMonkey-d/memo/issues/5)
- [ ] [#6 ノート一覧 UI（サイドバー）](https://github.com/LuffyMonkey-d/memo/issues/6)
- [ ] [#7 ノート作成 UI（新規作成ボタン + 基本エディタ）](https://github.com/LuffyMonkey-d/memo/issues/7)

**完了条件**: ノートを作成してサイドバーに表示される

---

## Milestone 2: ノート CRUD 完成

- [ ] [#8 ノート詳細 API + UI（GET /api/notes/:id）](https://github.com/LuffyMonkey-d/memo/issues/8)
- [ ] [#9 ノート編集 API + UI（PATCH /api/notes/:id）](https://github.com/LuffyMonkey-d/memo/issues/9)
- [ ] [#10 ノート削除 API + UI（DELETE /api/notes/:id）](https://github.com/LuffyMonkey-d/memo/issues/10)

**完了条件**: ノートの作成・閲覧・編集・削除が全て動く

---

## Milestone 3: Markdown WYSIWYG エディタ

- [ ] [#11 WYSIWYG エディタ導入（tiptap or Milkdown）](https://github.com/LuffyMonkey-d/memo/issues/11)
- [ ] [#12 Markdown リアルタイムレンダリング](https://github.com/LuffyMonkey-d/memo/issues/12)

**完了条件**: Markdown を書くと即座に見た目が変わる Notion 風エディタ

---

## Milestone 4: タグ機能

- [ ] [#13 タグ DB + API](https://github.com/LuffyMonkey-d/memo/issues/13)
- [ ] [#14 ノートへのタグ付け API + UI](https://github.com/LuffyMonkey-d/memo/issues/14)
- [ ] [#15 サイドバーのタグフィルタ UI](https://github.com/LuffyMonkey-d/memo/issues/15)

**完了条件**: ノートにタグを付けて、タグで絞り込める

---

## Milestone 5: ピン留め

- [ ] [#16 ピン留め API + UI](https://github.com/LuffyMonkey-d/memo/issues/16)

**完了条件**: ノートをピン留めするとサイドバー上部に固定される

---

## Milestone 6: 検索

- [ ] [#17 全文検索 API（GIN インデックス）](https://github.com/LuffyMonkey-d/memo/issues/17)
- [ ] [#18 検索 UI（サイドバー検索バー）](https://github.com/LuffyMonkey-d/memo/issues/18)

**完了条件**: タイトル・本文からキーワードで検索できる

---

## Milestone 7: 双方向リンク

- [ ] [#19 リンク DB + 自動抽出（note_links テーブル）](https://github.com/LuffyMonkey-d/memo/issues/19)
- [ ] [#20 [[]] 入力 UI（ノートサジェスト）](https://github.com/LuffyMonkey-d/memo/issues/20)
- [ ] [#21 インラインリンク表示（uuid → タイトル変換）](https://github.com/LuffyMonkey-d/memo/issues/21)
- [ ] [#22 バックリンク UI（ノート下部）](https://github.com/LuffyMonkey-d/memo/issues/22)

**完了条件**: ノート同士をリンクで繋げ、バックリンクが表示される
