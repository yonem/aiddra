---
scope: all-workers
status: active
---

# 自動化操作・受入要求ルール

## TASK-033標準工程の参照境界

工程構成の既定値はPlanner→Implementer→Tester→Security Operator→Reviewer→Documenterとし、各フェーズを別実行単位で順番に接続する。同時稼働は1件とする。工程構成はローカルルールで上書きでき、上書きした場合は根拠をWorker Registryとhandoff eventへ記録する。用語は`rules/glossary.md`、固有責務は`worker-definitions/`、完了境界は`rules/development-improvement-record.md`を正本として参照する。

## 目的

承認済み計画の対象機能は、タスク対応中に直ちに有効化し、同じタスク内で検証する。計画承認完了を自動発動契機とし、人間の別途開始指示を待たない。Agentは条件達成を検知して承認要求を起動するが、Reviewer受入・Owner承認・不可逆操作を自動確定しない。

実行環境の移植性、handoff eventを主経路とする工程遷移、復旧監査へ限定する境界は `rules/execution-portability.md` を正本とする。実行バックエンド固有の操作・状態値・監査起動機構は、選択されたバックエンド規約だけに定義し、共通責務そのものと同一視しない。

## 適用境界

- 記録同期、ゲート照合、エスカレーション、リトライ制御、外部接続、worker作成に適用する。
- 外部接続の承認・検証は既存`integration-ledger`を唯一の正本とする。新しい接続台帳を作成しない。
- 削除、上書き、完了確定、承認の代行は自動化しない。

## OwnerとWorkflow Coordinatorの分離

- `Owner`は人間が直接指示・承認を行うチャット／役割である。
- `Workflow Coordinator`は、タスク進行を担当する実行主体である。
- Workflow Coordinatorはworker接続、result照合、工程遷移、IRリマインド、停止、承認要求を担当する。
- 人間への承認要求・エスカレーションはWorkflow Coordinatorを経由して直接提示する。
- OwnerとWorkflow Coordinatorの間に自動接続、転送、専用の復旧監査起動機構を設定しない。

## IM段階の非介入境界

IM・要件定義はOwnerと人間が直接行う一問一答であり、Workflow Coordinatorの責務ではない。Coordinatorは、IMの質問・回答・判断・記録更新を代行、集約、最適化、再通知、event化してはならない。IMを確定してPlannerへの計画作成が明示指示されるまで、worker接続、handoff event、heartbeat、Worker Registry、自律サイクルを開始しない。`rules/quick-operation.md`の適格な簡易対応も、task工程ではないためCoordinator、worker、event、heartbeatを開始しない。

計画承認後からReviewer受入までがCoordinatorの自律工程である。判断最適化、重複抑止、修正依頼の集約、再試行制御はこの自律工程だけに適用し、IMの一問一答とReviewer受入後のDocumenter記録工程へ適用しない。Reviewer受入後は自律工程を終了し、Ownerの明示承認を待つ。

## 計画承認後の即時有効化

Ownerが計画を承認した時点で、承認範囲内の対象機能を「対応中・有効」として扱い、Agentは実装、設定、記録同期、検証の手順を直ちに開始する。解決済み実行バックエンドの再指定・再確認、自律サイクル開始、Coordinator再開、復旧監査起動機構の有効化、実運用効果測定、次タスク開始を別の発動条件にしてはならない。実行バックエンドの選択は`rules/execution-portability.md`と`rules/local-rules.md`に従う。

対象機能を有効化できない場合は、実行基盤の不存在を理由に放置せず、承認済み計画に定義した媒体中立の手順へ切り替える。手順自体が定義されていない場合は、計画外変更として停止し、不足、影響、実行可能な発動条件・入力・出力・証跡・停止条件を記録してOwnerへ再承認または新規taskを求める。

## Workflow Coordinatorによるworkerオーケストレーション

Ownerが計画を承認した場合、Workflow Coordinatorは追加の開始指示を待たず、選択済み実行バックエンドを有効化して承認済み計画に従うworker実行単位を接続し、結果を照合して次工程へ渡す。オーケストレーションを任意扱いにしたり、ユーザー向け会話・ファイル側thread・実行コンテキストで代替したりしてはならない。接続、完了通知、Registry更新、結果照合の各事実は同一taskの`task-log.md`へ直ちに記録する。

計画承認後からReviewer受入までは、Workflow Coordinatorが自律的に工程を継続する。人間へ処理を返す状態は、(1)承認済み範囲では解決できない続行不能事項についてOwner判断を求める状態、または(2)Reviewer受入結果に対するDocumenter開始承認を求める状態だけとする。「次工程待ち」「Reviewer待ち」「再接続待ち」を理由に人間へ続行指示を求めてはならず、必要なworker接続、再接続、結果照合、品質上の修正サイクルをこのtask内で実行する。Reviewer受入後のDocumenter接続だけは例外であり、Ownerの明示承認を必要とする。

完了通知は実行単位の接続・終了状態の証跡、担当resultは担当作業の内容・判定・次工程入力の正本、handoff eventは工程遷移の排他制御と処理証跡である。完了通知は担当resultの内容または判定を上書きせず、担当resultは完了通知の接続・終了状態を代替しない。worker自身の報告にある「接続機能なし」「実行不可」等の環境主張は、Workflow Coordinatorの接続結果を覆さない。Coordinatorは、選択バックエンドが返した実行単位ID、状態、接続、close相当の結果を接続事実の正本とする。

### agent-workflow起因の輻輳分離

ReviewerまたはCoordinatorが検出した事項は、最初に`品質修正`、`接続同期差分`、`工程境界不備`へ分類する。完全一致する代表ケースは`rules/issue-classification-cases.md`の固定処理を適用し、複数一致・根拠不足・定義との矛盾は工程境界不備として停止する。`品質修正`だけが、承認済み計画の成果物を是正する適用される工程構成に従う修正ラウンド対象である。

- `接続同期差分`は、task ID、担当責務、担当resultの正本パス、内容フィンガープリントが一致し、時刻、表示状態、完了通知本文、観測値の取得可否だけが異なる場合に限る。Coordinatorは接続・終了状態を接続結果の正本としてWorker Registryと`task-log.md`へ一度だけ同期し、担当resultの内容・判定を変更しない。同期後に同じ工程境界の入力ゲートを再照合して継続し、Implementer・Reviewerの再接続、修正ラウンド、予算消費、eventの再発行を行わない。
- `工程境界不備`は、task ID、担当責務、担当resultの正本パス、内容フィンガープリント、承認範囲、親Coordinator、実行ディレクトリの既知の不一致、結果資料の欠落または判定不能、正本の複数候補、eventのclaimまたは状態の矛盾、接続前指定制約の未確定をいう。Coordinatorは当該eventを`blocked`にし、原因、期待値、実際値、根拠、影響、停止理由、再開条件を一件の集約報告へ記録する。再開条件には、正本resultまたは接続証跡の訂正責任者、訂正対象、再照合する資料、Owner再判断の要否を必ず含める。現行taskの品質修正ラウンドへ混在させず、Implementer・Tester・Security Operator・Reviewer・Documenterを自動再接続しない。
- `工程境界不備`の是正が必要な場合は、Ownerの明示判断により、現行taskを再開可能にする最小の記録同期か、agent-workflowの別imとして扱う。Coordinator、Reviewer、Implementerは自己判断でルール・接続設計・正本境界を変更して品質修正として処理しない。
- 一つの報告に品質修正と工程境界不備が併存する場合は、指摘ID・根拠・影響・再開条件を分離して記録する。工程境界不備が品質修正の入力または証跡の信頼性に影響する場合は、品質修正も開始せず`blocked`にする。影響しない場合だけ、品質修正を既存予算内で継続できる。

Workflow Coordinatorは計画承認後、適用される工程構成に従い、各フェーズを新しい実行単位で順番に接続する。Reviewerが受入と判定した時点で自律工程を終了し、Coordinatorは受入根拠とDocumenter開始用のOwner判断を提示する。Ownerが受入結果を明示承認した場合だけ、新しいDocumenter実行単位を接続する。完了通知だけでは次工程を開始せず、担当resultの内容・判定を確定し、`task-log.md`、Owner判断、入力ゲートを照合した後にhandoff eventを処理する。人間のOwnerとWorkflow Coordinatorの間に自動接続は作らず、承認要求はCoordinatorから人間へ提示する。

worker実行単位は実際に接続された実行主体であり、親会話、ユーザー向け実行会話、ファイル側thread、実行コンテキストでは代替できない。Planner、Implementer、Tester、Security Operator、Reviewer、Documenterは各フェーズ別実行単位とし、前フェーズの実行単位をresumeして次フェーズを担当させない。引き継ぎは承認済み`current-task.md`、担当result、Owner判断記録、正本資料への参照、未確認事項・停止条件・再開条件だけとし、会話履歴、思考過程、未記録の前提を引き継がない。同一フェーズ内の再開はAttemptと再開理由を記録した場合だけ許容し、再レビューは新しいReviewer実行単位で行う。worker固有の指定制約は、選択したバックエンドと適用中ローカルルールから接続前に指定・照合する。指定設定が確認できない場合は接続・作業を停止する。指定済み実行単位の実測値が取得不能な場合は未確認として証跡を記録するが、それだけを理由に自律オーケストレーション、受入、記録完了を停止しない。自律サイクル、PC移行、バックエンド移行、復旧監査、接続失敗を理由に、作業スレッド、ファイル側thread、実行コンテキスト、project、Coordinator用スレッド、ユーザー向け会話を自動追加してはならない。新規作成はOwnerが対象と目的を明示して指示した場合だけとし、計画承認や自律サイクル開始はその承認を代替しない。自律サイクル中に新規作成してよいのは、既存Coordinator配下のフェーズ別worker実行単位だけである。

## フェーズ別worker実行単位運用

### 接続後報告不整合の継続基準

- worker接続前に、指定制約を確定し、選択バックエンドの接続要求へ渡す。作成前に確定できない場合は接続しない。
- 接続後の差分は、`接続同期差分`と`工程境界不備`の定義に従って分類する。接続同期差分では接続結果を接続状態の実測正本としてWorker Registryとtask-logへ一度だけ同期し、担当resultを更新しない。
- task ID、担当責務、結果パス、内容フィンガープリント、承認範囲、親Coordinatorコンテキスト、実行ディレクトリの既知の不一致、結果資料の欠落または判定不能は工程境界不備として停止する。
- Reviewerの実行単位IDはレビューAttempt単位の値とする。再接続で新しいIDが発行されることは正常であり、過去AttemptのIDを現行資料の不一致として扱わない。現行AttemptのIDだけを接続結果・現行`review.md`・Worker Registryへ同期し、過去AttemptのIDは履歴として保持する。
- タスク工程状態（次worker、Documenter接続可否、受入状態）はReviewer IDと別に管理する。ID変更だけでは工程状態を未同期・不受入と判定しない。

workerの役割は責務の区分であり、常設実行単位や事前作成済みの役割枠を意味しない。Workflow Coordinatorは、承認済み計画の次工程に必要な役割だけをjust-in-timeで接続する。

- 同時に稼働してよいworker実行単位は1件だけとし、並行接続を行わない。
- Worker Registryのフェーズ／Attempt行は接続許可または在庫を示さない。未接続フェーズは`準備中`とし、適用される工程構成のフェーズを実行単位なしで完了扱いにしない。
- 既定の工程構成はPlanner、Implementer、Tester、Security Operator、Reviewer、Documenterの各フェーズ別実行単位とする。フェーズ切替時は前フェーズのresult確定、task-log記録、handoff event処理、close相当の終了確認を終えてから、新しい実行単位を接続する。
- 各実行単位は担当resultとtask-logの記録を完了し、次工程の入力照合を終えた直後にclose相当の終了状態へ遷移する。完了済み実行単位を待機・常設・次フェーズや次task用の予備として保持しない。
- 同一フェーズ内の継続、計画修正、品質修正、記録修正では、同じ実行単位を再開してよい。その場合はAttempt、再開理由、入力成果物をRegistryとtask-logへ記録する。接続不能や実行単位喪失で新しい実行単位を使う場合も、同一フェーズの新しいAttemptとして前Attemptのresultと未完了事項を引き継ぐ。再レビューだけは新しいReviewer実行単位を必須とする。
- 実行単位の作成、同一フェーズ内再開、close相当の終了は、フェーズ、Attempt、task-id、理由、入力・出力成果物、前後の稼働件数をtask-logへ記録する。1件上限を照合できない場合は接続せず停止する。
- 接続失敗時は、新しい作業スレッド等を作成して回避せず、前フェーズの実行単位、Coordinator、Owner本体でも代替しない。同一フェーズの新しいAttemptとして再接続するか、停止理由と再開条件を記録してOwner判断を求める。接続失敗と、接続後にresultを出さなかった失敗は分けて記録する。
- 現行実行単位一覧は運用・監査履歴として保持し、一覧を減らすための削除操作を前提にしない。完了済み実行単位はclose相当の状態として記録し、履歴上の存在と現在の稼働件数を分けて扱う。異なるフェーズで同じ実行単位IDが現れた場合は工程境界不備として停止する。

## handoff eventの排他制御と復旧監査

handoff eventは通常遷移の排他制御を行い、復旧監査の起動方式は選択バックエンド規約に従う。通常経路の正本は現行taskの`result/handoff-events.md`とし、Workflow Coordinatorだけが更新する。eventの必須項目、状態遷移、claim、確定点は`rules/handoff-event-contract.md`に従う。

1. Workflow Coordinatorは処理前に、task-id、発生元責務、結果資料、内容フィンガープリントから再実行安全なevent IDを確定する。日時だけをevent IDに使用しない。
2. 同一イベントIDが`processing`または`completed`なら、資料更新、通知、worker接続、OJ提示を行わず終了する。
3. 別eventが`processing`なら、同一工程境界と結果フィンガープリントを先に照合する。同一工程・異なる結果なら後発eventを`blocked`としてOwnerへ提示し、それ以外だけを`queued`として記録する。並行処理・通知・worker接続を行わない。
4. `processing`eventを`completed`へ更新した後、契約に従い同一工程境界のeventを照合する。同一IDは再利用し、異なる結果フィンガープリントは`blocked`としてOwnerへ提示する。
5. 矛盾のない未処理eventだけを`processing`としてclaimしてから結果照合・次工程接続を行う。処理終了後に`completed`へ更新する。
6. イベントID、台帳、状態、claimのいずれかを照合できない場合は、推測で再実行せず停止する。競合を実行バックエンド固有の監査設定の再作成・複製・状態変更で回避してはならない。

`handoff-events.md`は`rules/handoff-event-contract.md`の必須項目を保持する。新規taskは完全な必須項目で台帳を作成し、進行中taskの既存eventは同契約の移行境界に従って補完または当該eventだけを`blocked`にする。状態は`queued`、`processing`、`completed`、`blocked`、`cancelled`を使用する。`processing`が残る場合は同一eventを再実行せず、接続結果を照合して`completed`または`blocked`へ確定するまで後続eventを進めない。台帳不整合または復旧不能だけをOwner判断の停止理由とする。

工程遷移は、適用される工程構成に従う。既定値はPlanner→Implementer→Tester→Security Operator→Reviewer→OwnerによるReviewer受入結果の承認→Documenter→Workflow CoordinatorのIRリマインド・完了判断要求とする。Reviewer受入で自律工程を終了し、DocumenterはOwner承認後の別工程として扱う。人間はWorkflow Coordinatorへ指示し、worker間の任意送信を正式な引継ぎにしない。次工程の接続前に、直前workerの完了通知、担当result、Owner判断、Registry更新を、それぞれの正本範囲で照合する。完了通知だけではhandoff eventを処理せず、担当resultの内容・判定と入力ゲートを確定してからclaimする。実行単位IDの取得不能だけでは停止せず、接続同期差分は一度の同期後に継続する。工程境界不備、結果資料の欠落、承認不足、または代替証跡間の既知の矛盾は停止する。停止・再開の扱いはOwner判断または記録完了の工程境界でのみ確定する。

実行単位の完了通知が取得不能な場合は、Workflow Coordinatorの次回実行時に現行resultと`task-log.md`を照合して未接続工程を復旧する。通知送信の失敗や実行画面の表示だけでは工程を停止しない。結果資料の欠落、不一致、停止判定、または工程影響が`停止`のOwner判断残件は停止条件とする。

## 自動受入要求の発動条件

Agentは次の条件をすべて確認した時点で、Reviewer受入要求を自動起動する。

1. 対象task、project、thread、repository、branchが一致している。
2. 承認済みplanとOwner判断の範囲内である。
3. 実行対象、入力、権限、依存、重複の確認が完了している。
4. 実行結果、監査証跡、停止条件、復旧方法が記録されている。
5. 未確認、不一致、計画外変更、失敗、復旧不能が残っていない。

条件未達の場合は受入要求を起動せず、6項目（期待値、実際値、根拠、影響、停止理由、再開条件）で停止・エスカレーションする。

## 方式切替

1. 計画承認完了を検知し、承認済み範囲の機能を有効化して承認付き実行を開始する。
2. Agentが受入条件の達成を検知し、Reviewer受入要求を起動する。
3. Reviewer受入後、AgentがDocumenter開始のOwner承認要求を起動し、自律工程を終了する。
4. Owner承認後にDocumenter記録工程へ切り替える。

承認要求の起動から一定時間応答がない場合も、Agentは自動切替せず、未承認として停止状態を維持し、再通知またはエスカレーションを記録する。

再通知・承認要求のリトライ上限、状態更新、再開承認の扱いは選択バックエンド規約に従う。上限到達または同一原因の失敗継続時は自動継続せず、復旧監査起動機構を停止状態へ更新してから6項目エスカレーションへ移行する。共通ルールは固有の状態値や回数を固定しない。

## 外部接続・worker作成

- 外部接続は`integration-ledger`の承認済み・有効・期限内・対象一致を確認してから実行要求を起動する。
- worker作成は既存Coordinator、既存の作業スレッド／ファイル側thread／実行コンテキスト／project、フェーズ、Attempt、権限、重複、実行環境、失敗時停止を確認してから実行要求を起動する。worker作成を理由に作業スレッド等を新規作成しない。
- 接続または作成に失敗した場合、同一原因の自動リトライを繰り返さず停止し、6項目で報告する。

## 監査証跡

各自動化イベントへ、task-id、実行者、対象、入力、承認状態、開始・終了時刻、結果、失敗、停止、復旧、次の承認要求、証跡パスを記録する。Agentの「要求起動」とReviewer・Ownerの「受入・承認」を別イベントとして扱う。

### 記録同期・リトライ監査項目

記録同期とゲート照合では、正本、参照先、更新責任、更新境界、競合の確認結果を記録する。再通知・承認要求・同一原因の再試行は原因単位で、試行識別子、対象、時刻、結果、適用した上限と解決根拠を記録する。上限は選択バックエンド規約または`current-task.md`の方針に従い、到達時は自動継続せず停止・集約エスカレーションへ移行する。原因不明、権限逸脱、対象不一致、復旧不能は試行せず直ちに停止する。

Agentの受入要求起動、Reviewer受入、Documenter開始のOwner承認、Documenter記録は別イベントとして記録し、前イベントの成功を次イベントの発動条件とする。承認・受入の未応答は成功とみなさない。

## 再開条件

停止後は、原因、影響、修正、再発防止、承認範囲、復旧方法を確認し、Reviewer再確認とOwner承認が揃うまで自動実行を再開しない。工程境界不備からの再開では、正本resultまたは接続証跡の訂正責任者、訂正対象、再照合資料、Owner再判断の要否を記録し、これらが満たされた事実を確認するまで推測でeventを`queued`へ戻さない。
