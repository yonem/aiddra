---
scope: all-threads
status: active
---

# current-task.md テンプレート

ファイル側threadの初期登録だけでは`current-task.md`をtask入力として確定しない。要件定義開始が明示され、task-id、対象、対象外、完了条件、停止条件、実行環境が確定した後に作成・更新する。初期登録段階で必要な入力は未指定または空として扱い、会話・worker・project・識別子を推測しない。

各スレッドの `threads/<thread-name>/result/current-task.md` は、次の形式を基本とする。これはPlanner接続用の特別な入力資料であり、通常のworker result本文自由化の対象外とする。退避済みタスク対応では、履歴側の最新の有効な`result/current-task.md`を同じtask-idの既存資料として直接更新し、依頼元チャット、重複確認、環境分離確認の結果をTask Lifecycleへ記録する。元のスレッド名や実行コンテキストは由来として保持し、既存スレッドへの復元を前提としない。

このファイルは、タスクの識別情報・Task Definition・Task Lifecycleの入力スキーマを正本として定義する。進行中タスクの共通台帳は次タスク以降`threads/<thread-name>/docs/task-progress.md`とし、実行環境との照合は `rules/workflow-consistency-check.md`、計画関連Owner回答の記録は `rules/plan-approval-required-info.md`、履歴と退避済みタスク対応の手順は `rules/thread-operation.md`に従う。

```markdown
# Current Task

## Task Context

- スレッド名：
- Workflow Coordinator：
- 実行バックエンド：<明示指定または適用中ローカルルールから解決した値>
- 実行バックエンドの解決根拠：<明示指定またはローカルルールの絶対パス>
- 実行コンテキストID：
- 対象リポジトリ：
- 実行ディレクトリ：
- handoff eventの通知方式：
- handoff event台帳：`result/handoff-events.md`
- 完了通知と担当resultの照合方針：<役割分離、接続同期差分の同期先、工程境界不備時の再開条件>
- 復旧監査の起動方式：
- 進捗監査方針：<進捗証跡、無進捗の判定回数、復旧手順、解決根拠>
- 修正・再レビュー予算：<初回レビュー後の上限、上限到達時の状態・集約先、解決根拠>
- ベースブランチ：
- 作業ブランチ：Planner接続時は未決定可。Implementer接続前に確定・実体照合
- 実行環境固有の補助証跡（任意）：

## Task Definition

- タスクID：
- タスク名：
- 目的：
- 対象：
- 対象外：
- 完了条件：
- リスク：
- 検証方法：

## Task Lifecycle

- 論理タスクID：
- 開始日時（Asia/Tokyo）：
- 完了日時（未完了時は空欄）：
- 退避元実行コンテキストID：
- 退避元スレッド名：

## Worker Registry

Worker Registryは、接続前の指定制約と、接続後に取得できる実測値・状態を分けて記録する正本である。ユーザー向け会話、ファイル側thread、worker実行単位、実行バックエンドを混同しない。接続前の指定制約が確認できない場合は接続しない。指定済みworker実行単位の実測値を取得できない場合は`未確認`として記録するが、それだけで自律オーケストレーション・受入・完了を停止せず、親会話、会話、ファイル側threadをworker実行単位の代替にしない。

| フェーズ | Attempt | 実行単位ID | 前フェーズ実行単位ID | 親Coordinatorコンテキスト | 所属実行コンテキスト | 入力成果物・フィンガープリント | 出力成果物・フィンガープリント | 指定制約 | 実測制約 | 実行ディレクトリ | 状態 | 開始・終了証跡 | 更新責任者 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Planner | 1 |  |  |  |  |  |  |  |  |  | 準備中 |  | Workflow Coordinator |
| Implementer | 1 |  |  |  |  |  |  |  |  |  | 準備中 |  | Workflow Coordinator |
| Tester | 1 |  |  |  |  |  |  |  |  |  | 準備中 |  | Workflow Coordinator |
| Security Operator | 1 |  |  |  |  |  |  |  |  |  | 準備中 |  | Workflow Coordinator |
| Reviewer | 1 |  |  |  |  |  |  |  |  |  | 準備中 |  | Workflow Coordinator |
| Documenter | 1 |  |  |  |  |  |  |  |  |  | 準備中 |  | Workflow Coordinator |

### Coordinator返却先

| 項目 | 値 |
| --- | --- |
| 親Coordinatorコンテキスト |  |
| 報告対象 | Workflow Coordinator。Owner判断はCoordinatorがOwnerへ提示する |

workerは既存の親Coordinatorコンテキスト配下に、担当フェーズ専用の実行単位として接続されたことを確認する。Planner、Implementer、Tester、Security Operator、Reviewer、Documenterは各フェーズ別実行単位とし、同時稼働は1件までとする。異なるフェーズで同じ実行単位IDを共有してはならない。同一フェーズ内の再開はAttemptと再開理由を記録した場合だけ許容し、再レビューは新しいReviewer実行単位で行う。ユーザー向け会話ID、ファイル側thread名、実行コンテキストID、親CoordinatorコンテキストIDは実行単位IDの代替に使用しない。親Coordinatorコンテキストまたは接続前の指定制約が確認不能なら接続を開始しない。実測値が取得不能なら未確認として証跡を記録するが、それだけで自律オーケストレーション・受入・完了を停止しない。
```

## 記載ルール

- `Task Context`の識別、実行バックエンド、解決根拠、実行コンテキスト、対象リポジトリ、実行ディレクトリ、handoff event通知方式・台帳、完了通知と担当resultの照合方針、復旧監査起動方式、進捗監査方針、修正・再レビュー予算、ブランチは必須とする。実行バックエンド、進捗監査方針、修正・再レビュー予算は明示指定または完全一致するローカルルールから解決し、その解決根拠を記録する。実行コンテキストを提供しないバックエンドでは`該当なし`と境界証跡を記録する
- 新規taskの`handoff-events.md`は`rules/handoff-event-contract.md`の必須項目をすべて含めて作成する。既存taskの台帳へ必須項目がない場合は、同契約の既存台帳の移行境界に従い、削除・上書き・再発行を行わない
- `進捗監査方針`は、少なくとも進捗として扱う結果資料・Registry・eventの変化、連続無進捗を停止候補にする基準、復旧の担当・証跡を記載する。時間経過だけを進捗または失敗と判定しない
- `修正・再レビュー予算`は、初回Reviewer判定後に許容する修正・再レビューの上限、同一指摘の統合方法、上限到達時の`blocked`・集約エスカレーションを記載する。上限の値は共通rulesから推測せず、選択したバックエンド規約またはローカルルールの値を記録する
- 実行コンテキスト、スレッド名、対象リポジトリは、実際の所属・対象と一致させる
- `実行ディレクトリ`はworkerの実行場所であり、対象リポジトリと異なっていてよい
- Planner接続時の`作業ブランチ`は未決定または候補を許容する。Implementer接続前にOwner承認済み計画と実体を照合し、確定値を記録する。
- Worker Registryの状態は`準備中`、`ready`、`接続済み`、`完了・close済み`、`失敗`、`中断`、`対象外`を区別する。不明・重複候補・確定前は再作成せずOwner確認へ停止する。
- 新規作成した作業ブランチ名は、作成後に `current-task.md` と担当結果ファイルへ記録する
- `Task Definition`はPlannerが計画を作成できる具体性で記載する
- `Task Lifecycle`はタスクの開始、完了、退避、退避済みタスク対応を追跡するために記載する。退避済みタスク対応では、依頼元チャット、同じtask-idの重複確認、作業環境の分離確認、最新の有効な履歴資料の特定結果を記録する。履歴へ退避しない場合も、未実施理由を結果ファイルへ記録する
- Worker RegistryはWorkflow Coordinatorが各フェーズ／Attemptの接続方針を承認済み計画と照合して更新する。異なるフェーズで同じ実行単位IDが現れた場合は工程境界不備として停止する。同一フェーズ内の再開で同じIDを使う場合だけ、Attemptと再開理由を記録して許容する。接続不能や実行単位喪失で新しい実行単位を使う場合は同一フェーズの新しいAttemptとして記録する。各worker実行単位は開始前に実行バックエンドの指定制約を確定して接続要求へ渡し、確定不能なら接続・作業を停止する。接続後の完了通知は接続・終了状態の証跡、担当resultは内容・判定・次工程入力の正本として分離する。接続同期差分は接続状態だけをRegistryとtask-logへ一度だけ同期し、担当resultを更新しない。task ID、担当責務、結果パス、内容フィンガープリント、承認範囲、親Coordinatorコンテキスト、実行ディレクトリの既知の不一致、結果資料の欠落または判定不能は`blocked`とし、訂正責任者、訂正対象、再照合資料、Owner再判断の要否を再開条件へ記録する。
- Reviewerの実行単位IDはレビューAttempt単位で記録し、再レビューでは新しいReviewer実行単位を使う。現行AttemptのIDをWorker Registryと現行`review.md`へ記録し、過去AttemptのIDは履歴として保持する。過去AttemptとのID差分、またはID変更だけを理由に工程状態を不一致・未受入へ戻さない。
- `current-task.md`は識別情報・対象・Task Lifecycleの正本とし、共通進捗は`task-progress.md`、承認済み計画は`result/plan.md`、Implementer結果は`result/changes.md`、Reviewer判定は`result/review.md`を正本とする。`history/index.md`は要約・候補の参照であり、これらのresultを代替しない
- 各資料の更新責任と更新境界は`rules/thread-operation.md`の資料マップに従う。正本候補が複数、参照切れ、責務重複、更新境界不明の場合は推測で補正せず停止する
- `タスクID`は新規タスクの論理識別子として必須とし、Task DefinitionとTask Lifecycleで同じ値を記録する。タスク名だけで別タスクを統合しない
- 新規運用ではhistory-key/run-idを記載しない。旧履歴に残る値は読み取り専用のlegacy情報としてのみ扱い、新規資料へ複製しない
- 新規履歴は`history/<task-id>/`へ保存し、同じtask-idの重複履歴は上書きせずOwnerへ報告する
- 旧timestamp形式historyを整理する場合は、`task-legacy-history-backup`をバックアップ領域の管理識別子として記載し、旧タスク個別へ論理task-idを遡及付与しない。旧配置対応はmanifestと`history/index.md`へ記録する
- task-idは候補資料の識別子、ファイル名、日時だけを根拠にせず、実際に作成・確定された論理タスク台帳から連番で採番する。台帳上の欠落・誤採番・重複・未確定は推測で変更せずOwnerへ報告する
- 新規タスクへ切り替える場合は、旧current-task、task-progress、現行result、退避manifest、history/index行の対応を確認し、旧資料の退避完了前にtask-progressや現行resultを新task-idへ変更しない
- タスク切替時のOwner判断は、既承認・継承可能、範囲変更による再判断、未回答、新規に分類する。既承認・継承可能な判断は再掲せず、同一論点は既存OJ-IDを継続し、別論点だけ新規OJ-IDを採番する
- 欠落、不一致、解釈不能な記載がある場合、Plannerは作業を開始せずOwnerへ報告する

新規taskへ切り替えた`current-task.md`には、可能な範囲で旧taskの状態・再開条件、Ownerの扱い選択、退避manifestと`history/index.md`の参照先、退避内容の照合結果、新規task-idの一意性確認を記録する。切替前の旧資料が退避・照合済みでない場合は、新しいtaskの入力へ変更せず停止する。同一projectのactive重複、照合不能、部分成功は未確認として扱い、再開条件が満たされるまでPlannerへ接続しない。
