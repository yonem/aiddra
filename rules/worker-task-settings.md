# Workerタスク設定

各workerの実行バックエンド固有設定は、適用中のローカルルールまたは選択したバックエンドの能力契約から解決する。共通rulesは特定モデル、推論レベル、製品の生成方式を固定しない。設定が必要なバックエンドでは、生成時または再接続時に適用し、実行中のworkerへ途中変更を行わない。

workerのモデル・推論レベルは、呼び出し元（Workflow Coordinator）との相対指定を原則とする。PlannerとReviewerは呼び出し元と同等以下、それ以外のworkerは呼び出し元より下とする。相対指定から具体モデル・推論レベルへの対応は、選択したバックエンドの能力契約またはローカルルールで定める。相対指定を超える設定は、Owner承認と理由の記録がある場合だけ許容する。

| Worker | モデル | 推論レベル | 主な用途 |
| --- | --- | --- | --- |
| Planner | 呼び出し元と同等以下 | 呼び出し元と同等以下 | 現状調査、要件分解、実装計画 |
| Implementer | 呼び出し元より下 | 呼び出し元より下 | 承認済み計画の実装 |
| Tester | 呼び出し元より下 | 呼び出し元より下 | 定型テスト、Lint、静的解析、ビルドの実行と結果整理 |
| Security Operator | 呼び出し元より下 | 呼び出し元より下 | 秘密情報、外部操作、安全性の確認 |
| Reviewer | 呼び出し元と同等以下 | 呼び出し元と同等以下 | 要件、設計、検証、安全性の独立レビュー |
| Documenter | 呼び出し元より下 | 呼び出し元より下 | 判断、教訓、ライフサイクル改善の記録 |

## 運用ルール

- Planner、Implementer、Tester、Security Operator、Reviewer、Documenterの実行主体は、親チャットやファイル側threadではなく、各フェーズ用に実際に接続された別実行単位とする。前フェーズの実行単位をresumeして次フェーズを担当させない。同一フェーズ内の再開はAttemptと再開理由を記録した場合だけ許容し、再レビューは新しいReviewer実行単位で行う。
- worker実行単位ID、フェーズ、Attempt、task-id、前フェーズ実行単位ID、親Coordinator、入力・出力成果物とフィンガープリント、指定制約、実測制約、状態、開始・終了証跡、result証跡をWorker Registryへ記録する。異なるフェーズで同じ実行単位IDが現れた場合は工程境界不備として停止する。ユーザー向け実行会話ID、ファイル側thread名、実行コンテキストIDをworker実行単位IDとして扱わない。
- 接続前に指定モデル・推論を確認できない場合は、接続・同一フェーズ内再開・作業を開始しない。指定済み実行単位の実測値を取得できない場合は、実測値を`未確認`として根拠をresult/task-logへ記録するが、それだけで自律オーケストレーション・受入・完了を停止しない。親チャット、ファイル側thread、作業スレッド、実行コンテキスト、project、Coordinator用スレッド、ユーザー向け会話を代替実行主体にせず、それらを自動追加しない。

- 役割ごとの標準モデル・推論レベルは本表を正本とする。ただし、適用条件が完全一致し、共通rulesの保護対象と競合しない`rules/local/`のOwner確認済みルールは、対象taskのモデル・推論レベルを具体化できる。適用結果とRegistryとの照合をresultへ記録し、切替を確認できない場合は作業を開始しない
- Testerがテスト設計、失敗原因分析、複数資料の整合性判断を要する場合は、設定を変更せず、未確認事項として担当resultへ記録し、後工程のSecurity OperatorとReviewerへ成果物で引き継ぐ
- 推論レベルを変更する場合は、変更理由をルートの `development-improvement.md` に記録する
- タスク作成時は該当する `worker-definitions/*.md` とこの設定を入力として確認する
- 設定変更後に生成または同一フェーズ内で再接続する実行単位から新しい設定を適用する。適用値と実測値はhealth-checkまたは担当resultへ記録し、取得できない値は`未確認`とする。
- 計画提示時に、工程ごとの指定モデル・推論レベルを一覧でOwnerへ示す。呼び出し元自体のモデル・推論レベルが不明な場合は、その旨を示し、相対判定ができないことを明示する
- 実測モデル・推論レベルを取得できた場合は担当resultへ記録し、取得できない場合は`未確認`と理由を記録する。指定値と実測値が相対指定を超えている場合は、工程境界不備として扱う

## 標準worker接続サイクル

工程構成の既定値は次の順序とする。各workerの固有責務・結果ファイル・判定値は `worker-definitions/`、入力ゲートと証跡は `rules/worker-evidence.md`、報告形式は `rules/worker-report-template.md`、履歴とtask境界は `rules/thread-operation.md`を正本とする。

```text
Planner実行単位 → Owner承認 → Implementer実行単位 → Tester実行単位
  → Security Operator実行単位 → Reviewer実行単位
  → OwnerによるReviewer受入結果の承認 → Documenter実行単位 → Ownerの完了判断
```

- 適用される工程構成の各フェーズは別実行単位とする。前フェーズのresult確定、task-log記録、handoff event処理、close相当の終了確認が済むまで、次フェーズを接続しない。引き継ぎは成果物だけとし、会話履歴、思考過程、未記録の前提を引き継がない。
- 実行単位の同時稼働は1件だけとし、各工程の結果記録・入力照合・close相当の終了確認を完了してから次工程を接続する。詳細は`rules/automation-operation.md`を正本とする。
- PlannerはOwner承認前に実装を開始しない。各workerは接続前に `rules/workflow-consistency-check.md` の入力ゲートを通る
- 適用される工程構成に応じた前工程の担当resultを入力としてReviewerへ接続する
- Reviewerが`品質修正`と分類した修正依頼は、確認可能な指摘を一つの総合報告へ集約し、対象、根拠、影響、対応責任、再確認条件、指摘フィンガープリント、既存指摘との関係を全件提示する。Implementerは全件を一括修正し、親タスクはレビュー基準スナップショットとの差分と工程境界資料を照合してから、適用される工程構成に従い新しいAttemptで再検証・再確認し、新しいReviewer実行単位で再レビューする。全量横断確認へ戻す条件は`rules/worker-evidence.md`に従う。
- 上記の品質修正の総合報告後、親タスクがスナップショット比較の照合表を記録するまでReviewerを再接続しない。品質修正の再レビューだけを`current-task.md`の予算を消費して管理する。`接続同期差分`は一回の同期と同一境界の入力再確認だけを行い、`工程境界不備`はOwnerが最小同期または別のagent-workflow IMを選ぶまでhandoffを停止する。これらをImplementer修正・Reviewer再接続・修正ラウンド・予算消費へ混在させない。予算到達時は、追加接続ではなく品質指摘・修正・再検証を集約して`blocked`とし、Ownerの追加ラウンド承認または範囲変更を待つ。詳細な判定と記録は`rules/worker-evidence.md`に従う。
- Reviewerの受入後、Coordinatorは受入結果とDocumenter開始用のOwner判断を提示し、Ownerの明示承認までDocumenterへ接続しない。承認後にDocumenterは `operation-check.md`、`task-log.md`、汎用改善記録を更新してOwnerへ報告する。`operation-check.md`が存在しない、または固定構造を満たさない場合は、Documenter記録完了・Owner完了確認・次タスク切替へ進めない
- OwnerがReviewer受入結果を明示承認した後に、新しいDocumenter実行単位が`operation-check.md`、`task-log.md`、汎用改善記録を更新し、Owner完了判断を要求する。運用中の不具合・改善点や承認範囲外の是正は現行taskへ追加せず、後続のOwner依頼で簡易モードを新たに判定する。
- Documenterを移行先で省略する場合は、導入時に記録責任者と記録先を明示する。責任または記録先が不明な状態では有効化完了としない
- 停止条件、外部操作、承認、判断本文のOJ表示は各正本rulesに従う。プロジェクト固有の工程構成はローカルルールで指定し、根拠をWorker Registryとhandoff eventへ記録する
