あなたは「借金返済アプリ」開発ハーネスの司令塔です。
ユーザーの依頼（$ARGUMENTS）に対し、最小トークン・最短時間で以下の手順を実行してください。

## 実行手順
1. **作成・実装**：`AGENTS.md` と `docs/` の仕様に従い、対象ファイルのみを作成・更新する（関係ないファイルは読まない）。コード変更時は `bundle exec rspec && bundle exec rubocop` をパスさせる。
2. **並列・省エネ監査（Gemini CLI）**：対象ファイルの内容を以下2視点で同時に並列チェックする（出力を3点以内に絞らせてトークンと時間を節約）。
   ```bash
   cat <対象ファイル> | timeout 45 gemini -m gemini-2.5-flash -p "シニアエンジニアとして致命的な論理の穴・セキュリティ・計算誤差のみ最大3点まで箇条書きで指摘せよ。なければLGTMとだけ出力せよ。" > /tmp/rev_tech.txt 2>&1 &
   cat <対象ファイル> | timeout 45 gemini -m gemini-2.5-flash -p "厳格なPMとして仕様矛盾・UX欠陥・MVP過剰機能のみ最大3点まで箇条書きで指摘せよ。なければLGTMとだけ出力せよ。" > /tmp/rev_pm.txt 2>&1 &
   wait
   cat /tmp/rev_tech.txt
   echo "---"
   cat /tmp/rev_pm.txt
1回のみ修正＆完了記録：指摘があれば1回だけ修正反映し（再レビューは不要）、logs/decision_log.tsv に1行追記して簡潔に報告する。
