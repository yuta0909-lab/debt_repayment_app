# ER図・テーブル定義（MVP）

DBはPostgreSQL。MVPで使うテーブルは users と debts の2つ。金額はすべて円単位の整数。AI下書きを元に、自分で理解・修正すること。

```mermaid
erDiagram
  users ||--o{ debts : has
  users {
    bigint id PK
    string email "NOT NULL, unique"
    string password_digest "NOT NULL"
    datetime created_at
    datetime updated_at
  }
  debts {
    bigint id PK
    bigint user_id FK "NOT NULL"
    string name "NOT NULL 呼び名"
    integer kind "NOT NULL 種別(enum)"
    integer balance "NOT NULL 残高(円)"
    integer monthly_payment "NOT NULL 毎月の返済額(円)"
    boolean interest_free "NOT NULL default false 利息なし(0%)"
    date due_date "NULL 支払期限"
    boolean paid_off "NOT NULL default false 完済"
    datetime created_at
    datetime updated_at
  }
```

## メモ
- kind: 0 奨学金 / 1 年金追納 / 2 携帯残債 / 3 カード分割 / 4 リボ / 5 個人間借入 / 6 その他
- 制度の名前・概要・期限目安はDBに入れず、Rubyのファイルに直接書く

## 本リリースで追加予定（MVPでは作成・使用しない）

制度診断のメモ・対応済みチェックを保存するためのテーブル。

```mermaid
erDiagram
  users ||--o{ program_checks : has
  program_checks {
    bigint id PK
    bigint user_id FK "NOT NULL"
    string program_key "NOT NULL 制度の識別名"
    text memo "NULL"
    boolean done "NOT NULL default false 対応済み"
    datetime created_at
    datetime updated_at
  }
```

- user_id + program_key の組み合わせで一意にする
- 年利の列（debts への追加）も本リリースで検討
- レベル・称号・バッジ図鑑も本リリース。テーブルを増やさず、debts の件数や完済数から数える形を想定
