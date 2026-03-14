# GitHub設計

`factory` リポジトリでの Issue・Project 運用設計。レビュー・お問い合わせ・バグを一元管理する。

---

## リポジトリ

`factory` — 全アプリ共通のモノレポ。Issue もこのリポに集約する。

---

## Labels

### 種別

| ラベル    | 色           | 用途                        |
| --------- | ------------ | --------------------------- |
| `review`  | `#0E8A16` 緑 | ストアレビュー（自動作成）  |
| `inquiry` | `#1D76DB` 青 | お問い合わせ（自動作成）    |
| `report`  | `#E4E669` 黄 | 通報（自動作成）            |
| `bug`     | `#D93F0B` 赤 | バグ（手動 or Sentry 起点） |
| `feature` | `#5319E7` 紫 | 機能追加・改善（手動）      |

### アプリ

| ラベル  | 用途             |
| ------- | ---------------- |
| `perch` | アプリごとに追加 |

### ステータス補助

| ラベル        | 用途                                        |
| ------------- | ------------------------------------------- |
| `needs-reply` | 未返信。返信したら外す                      |
| `updated`     | ユーザーがレビュー / お問い合わせを更新した |
| `raw`         | AI 要約前の原文状態。要約完了後に外す       |

---

## GitHub Projects

### Reviews & Inquiries（ボードビュー）

レビューとお問い合わせの対応管理。

#### ステータス

| ステータス    | 意味                                                 |
| ------------- | ---------------------------------------------------- |
| `Needs Reply` | 未返信（デフォルト）                                 |
| `Replied`     | 返信済み（一次返信）                                 |
| `In Progress` | 対応中（「実装します」等、作業を伴う返信をした場合） |
| `Closed`      | 対応完了 / 対応不要                                  |

#### カスタムフィールド

| フィールド | 型     | 説明                           |
| ---------- | ------ | ------------------------------ |
| Deadline   | Date   | 作成日時 + 48h。返信期限の目安 |
| Rating     | Number | 星（レビューのみ）             |

#### ステータス遷移

```
レビュー:
  Needs Reply → Replied（返信して完了）→ Closed
  Needs Reply → In Progress（「実装します」）→ Replied（「実装しました」）→ Closed
  Needs Reply → Closed（⭐5 等、対応不要）

お問い合わせ:
  Needs Reply → Replied → Closed（14日間無反応で自動クローズ）
  Needs Reply → In Progress → Replied → Closed
  Closed → Needs Reply（ユーザーが再度メッセージ送信で自動リオープン）
```

#### 運用

- Cloud Functions が Issue 作成時に `Needs Reply` + `Deadline` + `raw` ラベルを自動セット
- Claude Code が `raw` ラベルの Issue を要約・翻訳し、`raw` ラベルを外す
- 返信したら `Replied` に移動、`needs-reply` ラベルを外す
- 対応を約束した場合は `In Progress` に移動。完了後に再返信して `Replied` → `Closed`
- 対応不要なレビュー（⭐5 のポジティブレビュー等）は直接 `Closed` へ
- お問い合わせ: `Replied` のまま14日間反応なしで GitHub Actions（daily cron）が自動 `Closed`
- お問い合わせ: ユーザーが再度メッセージを送信した場合、Cloud Functions が Issue を Reopen + `Needs Reply` に戻す

---

### Dev（ボードビュー）

バグ・機能開発のタスク管理。

#### ステータス

| ステータス    | 意味                 |
| ------------- | -------------------- |
| `Backlog`     | 未着手（デフォルト） |
| `In Progress` | 作業中               |
| `Done`        | 完了                 |

#### カスタムフィールド

| フィールド | 型            | 説明                                   |
| ---------- | ------------- | -------------------------------------- |
| Priority   | Single select | `Critical` / `High` / `Medium` / `Low` |

---

## Issue の自動作成

| ソース         | 作成者                        | ラベル                                       | Project             |
| -------------- | ----------------------------- | -------------------------------------------- | ------------------- |
| ストアレビュー | Cloud Functions（中央PJ）     | `review` + アプリ名 + `needs-reply` + `raw`  | Reviews & Inquiries |
| お問い合わせ   | Cloud Functions（各アプリPJ） | `inquiry` + アプリ名 + `needs-reply` + `raw` | Reviews & Inquiries |
| 通報           | Cloud Functions（各アプリPJ） | `report` + アプリ名                          | Dev                 |
| バグ           | 手動                          | `bug` + アプリ名                             | Dev                 |

---

## Issue テンプレート

### レビュー（Cloud Functions が自動作成）

```markdown
**App:** perch
**Rating:** 4
**Country:** JP
**Reviewer:** ニックネーム
**Date:** 2026-03-15

{レビュー本文}
```

### お問い合わせ（Cloud Functions が自動作成）

```markdown
**App:** perch
**Category:** 不具合
**Platform:** ios
**App Version:** 1.2.0
**OS Version:** 18.3

{お問い合わせ本文}
```

### 通報（Cloud Functions が自動作成）

```markdown
**App:** perch
**Reporter:** {uid}
**Target:** {対象のユーザー uid / コンテンツ id}
**Reason:** {通報理由}
**Date:** 2026-03-15
```

### バグ（手動作成）

```markdown
**Sentry:** {Sentry Issue URL}
**App:** perch
**Platform:** ios / android
**影響範囲:** {ユーザー数・発生頻度}

## 概要

{エラーの概要}

## 再現手順

1. ...

## スタックトレース（抜粋）

...
```

---

## Sentry 連携

Sentry のアラートを直接 GitHub Issue にすると、1エラーにつき1 Issue が大量に作成され、ノイズになる。

### 方針

- **Sentry → GitHub Issue の自動作成はしない**
- Sentry → Discord `#アラート` に通知。Sentry ダッシュボードで確認・トリアージ
- 対応が必要なバグは**手動で `bug` Issue を作成**し、Sentry の Issue URL をリンクする
- Sentry 上でのグルーピング・無視設定で、対応すべきエラーを絞り込む

### Sentry → Discord 通知の条件

- 新規エラー（初回発生）
- 回帰（resolved → 再発）
- 閾値超え（例：1時間に10回以上）
