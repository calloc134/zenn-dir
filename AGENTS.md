# AGENTS.md

このリポジトリは Zenn (https://zenn.dev) の記事・書籍を管理するリポジトリです。

## 文体ガイド

Zenn の Markdown 記事 (`articles/*.md` / `books/*/*.md`) のリライト・推敲・文体統一を行う際は、以下のスタイルガイドに従ってください。

- `.claude/skills/calloc134-style/SKILL.md` — メインのスタイルガイド
- `.claude/skills/calloc134-style/references/observations.md` — 既存記事から抽出した実例集
- `.claude/skills/calloc134-style/references/vocabulary.md` — 語彙・表記ルールのリファレンス

記事の新規作成・修正・レビュー時は、必ず上記ファイルを読み込み、文体規則を適用してください。

## 図解スタイルガイド

Zenn の Markdown 記事 (`articles/*.md` / `books/*/*.md`)
において図解を作成・修正する場合は、
以下のスタイルガイドを読み込み、適用してください。

- `.claude/skills/calloc134-diagrams/SKILL.md`

図解の追加は必須ではありません。

図示を行う場合は、使用する AI モデルにかかわらず、
ローカル環境に `claude-visualize` スキルが存在し、
参照可能であれば必ず利用してください。

その際も、筆者固有のフォントおよびカラーパレットを
優先して適用してください。
