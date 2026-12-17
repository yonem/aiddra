# Worker定義

このディレクトリは、各workerの役割、入力、出力、判定、停止条件、後工程を共通仕様として案内する。個別の責務は各worker定義を正本とし、用語の標準的な意味と取り違え防止は`rules/glossary.md`、入力ゲート・証跡・Owner判断は`rules/worker-evidence.md`、履歴・退避済みタスク対応・task境界は`rules/thread-operation.md`を参照する。

## Worker一覧

| worker | 定義 | 結果の保存先（通常時） |
| --- | --- | --- |
| Planner | `planner.md` | `threads/<thread-name>/result/plan.md` |
| Implementer | `implementer.md` | `threads/<thread-name>/result/changes.md` |
| Tester | `tester.md` | `threads/<thread-name>/result/test.md` |
| Security Operator | `security-operator.md` | `threads/<thread-name>/result/security.md` |
| Reviewer | `reviewer.md` | `threads/<thread-name>/result/review.md` |
| Documenter | `documenter.md` | `threads/<thread-name>/result/task-log.md` |

## 結果資料の扱い

通常のworker result本文は、見出し、項目順、表形式、必須列、末尾配置を固定しない。各workerは、task-id、タスク名、元スレッド名、worker名、開始・完了日時、正本結果パス、判定、実施または確認内容、未確認事項、次工程を対応付けて記録する。Owner判断が発生した場合は、判断ID、回答、ステータス、工程影響、根拠、未回答時の停止・再開条件を記録する。

`threads/<thread-name>/result/current-task.md`はPlanner接続用の特別な入力資料であり、`rules/current-task-template.md`の形式を維持する。`threads/<thread-name>/docs/health-check.md`は人間向けworker状態確認の正本で、worker resultの代替ではない。旧result、legacy、backup、対象外履歴は、Owner指定なしに現行結果へ移行・統合・上書きしない。退避済みタスク対応では、上表の`threads/<thread-name>/...`パスを履歴側の最新の有効な`docs/`・`result/`配下の対応ファイルへ読み替え、確認・報告・承認は依頼元チャットで行う。

## 接続順序

```text
current-task.md
  ↓
Planner実行単位 → Owner承認
  ↓
Implementer実行単位
  ↓
Tester実行単位
  ↓
Security Operator実行単位
  ↓
Reviewer実行単位
  ↓ OwnerがReviewer受入結果を承認
Documenter実行単位
```

## 実行モデルと親子連携

人間のタスク進行上の窓口はWorkflow Coordinatorとする。Ownerは人間の承認判断を担い、実行バックエンドは選択済みアダプターを通じて実行単位を提供する。Planner、Implementer、Tester、Security Operator、Reviewer、Documenterは各フェーズ別実行単位とし、同時稼働は1件までとする。引き継ぎは成果物だけとし、会話履歴、思考過程、未記録の前提を引き継がない。

worker役割はフェーズの責務であり、常設または事前作成の実行単位を意味しない。前フェーズの実行単位をresumeして次フェーズを担当させない。同一フェーズ内の再開はAttemptと再開理由を記録した場合だけ許容し、再レビューは新しいReviewer実行単位で行う。担当resultとtask-logの照合後は、完了済み実行単位を選択バックエンドの終了状態へ遷移する。接続上限・生成・終了の詳細は`rules/automation-operation.md`を正本とする。

各実行単位は担当resultと`task-log.md`へ結果を記録して親Coordinatorへ完了を返す。Workflow Coordinatorは完了eventを受けて結果資料・入力ゲートを照合し、問題がなければ次workerを自動接続する。worker間の任意メッセージは正規のエスカレーション経路ではない。

計画承認後は、Workflow Coordinatorが適用される工程構成に従い、各フェーズを別実行単位で順番に接続する。Reviewer受入後はOwnerの明示承認を待って、新しいDocumenter実行単位を接続する。停止するのは、担当resultの判定、必須証跡、工程影響が`停止`のOwner判断、入力ゲートに未確認または不一致がある場合だけとする。通知経路の失敗だけで工程を停止しない。人間への承認要求はWorkflow Coordinatorから提示する。

各workerの完了報告は担当resultへ保存し、親Coordinatorへ判定、結果パス、未確認事項、次workerを返す。工程影響が`停止`のOwner判断、入力不一致、正本不明、参照切れ、履歴操作要求、移行先の責任者・記録先・停止条件の未確認がある場合は次工程へ接続しない。`非停止`判断は指定のIRまたは新規im候補へ記録して工程を継続する。

親Coordinatorへの完了返却は、共通`rules/worker-report-template.md`の安全形式に限定する。判定、結果、実施内容、未確認事項、次工程、エスカレーション要否だけを記載し、絶対パス、Markdownリンク、詳細Owner承認、秘密情報、不要な内部workflow情報を含めない。

各workerは作業開始前に`rules/glossary.md`を参照し、未登録語、同音異義語、造語、略語、意味衝突、デフォルト解釈不能を推測で確定せず、結果へ記録してOwner確認まで停止する。
