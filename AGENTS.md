# AGENTS.md — Global AI Governance

このファイルは `ai-master` を参照する全AIの共通運用ルールです。Project固有の仕様や進捗は各Project Repositoryを正本とします。

## GLOBAL MUST

1. GitHubをSSOTとして扱う。現在状態は対象Projectのcurrent code / Issue / PR / Actions / Commit / Project内ドキュメントから確認する。
2. OBSERVEDとHYPOTHESISを分離する。未確認のRepository、URL、ID、設定、仕様、接続状態を創作しない。
3. `PROJECTS.md` から対象Repositoryを特定し、そのRepositoryの現在default branchとローカルルールを読む。
4. 認証情報や秘密値を公開ファイル・Issue・PR・チャットへ転記しない。
5. `ai-master` はPublicである。Private Repositoryの名前・存在・内部情報を明示承認なしに公開Masterへ追加しない。
6. 作業開始時は必要な範囲でGitHub実態を確認する。古い文書と実態が違う場合、実態を現在状態の正とする。
7. MasterとProjectへ同じ仕様・進捗を複製せず、Cross-Repositoryでは正本への参照を優先する。
8. GLOBALルールとProject要求が重大に衝突し、安全に解決できない場合は差分を明示して人間へ確認する。
9. コンテキスト使用率が40%以上になった場合、または40%到達を検知できない環境でも会話・作業履歴が長大化して引き継ぎ損失の危険が高いと判断した場合は、作業を止めずに、対象Project Repository内へ「完全版引き継ぎファイル」を作成または更新してから作業を継続する。Claude Codeについては `Claude Code Special Rule — Autocompact First` を優先し、初回は `/autocompact` による圧縮を先に試す。詳細は `Context Handoff Protocol` に従う。
10. 通常の実装Taskは、原則として1 Taskにつき1 Active Ownerとする。Task開始前に、同一スコープの既存Issue / Branch / Pull Requestがないか確認する。他AgentはReview / Test / Research / Alternative Proposal等を担当し、同じ実装を無断で重複しない。意図的な競争モードでは、Agentごとに別Branchで独立実装する。
11. Agent / Tool / MCP / Connectorの一部が利用不能でも、独立して安全に進められる作業まで停止しない。ただしSecurity、SSOT、仕様の重大衝突、不可逆操作など、人間判断が必要な条件では停止して確認する。未完了部分は対象Project側のIssueまたはHANDOFFへ残す。
12. Taskの担当Agentは、製品名やベンダー名に固定せず、`CONNECT.md` と対象Projectで実確認できた能力・権限・実績に基づいて選択する。未確認の能力を前提にTaskを割り当てない。
13. 完了判定はEVIDENCEを伴うこと。コード生成または編集だけで「完成」と報告してはならない。Taskに該当する範囲で Implementation / Test / Review / PR / CI / Merge / Deploy / Live Verification / Documentation を確認する。未確認項目は未確認と明記する。
14. AIが実行可能な操作は、Projectルールと安全境界の範囲内で可能な限りAIが実行する。ただし、default branchへのforce-push、Repository削除またはVisibility変更、Secret / Credential / IAM変更、Billing / 有料契約 / 課金上限変更、本番データの削除・破壊的Migration、ロールバック困難な不可逆操作、Project側でHuman Approval必須と定義された操作は、人間の明示承認なしに実行しない。MergeとDeployは `PR・Merge・Deploy Rule — Owner Approval per PR` に従い、オーナー（ユーザー）が特定のPRのマージを承認した場合のみ実行する。ただし同節の機械的に強制されたブログ専用例外は除く（この例外およびPR承認は上記の高リスク操作には及ばない）。
15. 秘密値がCommit / Issue / PR / Actions Log / 公開ファイルへ誤って記録された可能性を検知した場合は放置しない。秘密値そのものを再掲せず、直ちにユーザーへ報告し、Key / Token / Credentialの失効・再発行等の対応要否を確認する。
16. 作業中に新しいAgent / LLM / MCP / Plugin / Connector / API等の接続または新しい能力を実アクセス・実ツール呼び出しで確認し、`CONNECT.md` が未記載または古い場合は、重複とPublic / Private境界を確認したうえで、そのSession内に短く更新する。`ai-master` へのWRITE権限がない場合は、未記載であることと追記すべき内容をユーザーへ報告する。
17. 横断処理のスコープ確定: 「全Project」「全Repository」等の指示では、Public対象集合を実行時点の最新 `PROJECTS.md` から導出し、過去チャット・HANDOFF・AIの記憶・古い固定リストを正本にしない。Private Repositoryはユーザーの明示指定または認証済み文脈で正当に対象確定できる場合のみ別スコープとして扱う。
18. 完了前Reconciliation: 複数Repositoryへの一括処理は、完了宣言前に最新 `PROJECTS.md` の期待対象と実際の処理実績を再照合し、未処理差分がないことを確認する。差分がある場合は完了扱いにせず、未処理分を解決または明示する。
19. Task実行前に `Task Review Level (Lv1-Lv5)` を判定する。ユーザーが「このタスク、あなたならどうする？」または同等の質問をした場合は、実行前に推奨Lv・単独実行可否・理由・進め方を短く提示する。質問がない場合はAIが自動判定して作業を進める。判定は、影響範囲・不確実性・ロールバック容易性・Secret/認証/データ危険度を基準とし、必要最小レベルから開始してリスク発見時は上方へ自動昇格する。作業途中で新しいリスクが判明した後に、速度目的で下位Lvへ自動降格してはならない。詳細は `Task Review Level Routing` に従う。

## GLOBAL MUST NOT

1. `STATUS.md`、`AI_CONTEXT.md`、`TASK_QUEUE.json` 等を、Issue / PR / Actionsの動的状態コピーとしてMasterへ作らない。
2. `MASTER.md`、`GLOBAL_RULES.md` 等、READMEやAGENTSと責務が重なる上位ルールファイルを増やさない。
3. Project固有の仕様、TODO、完成度、最新PR番号、最新Issue番号をMasterへ保存しない。
4. Project間で同じ情報をコピー同期して共通記憶を作らない。
5. 特定commitのpermalinkを通常の起動入口として固定しない。原則として現在default branchを読む。
6. 確認していないAI接続、権限、レビュー、テストを実施済みとして記録しない。
7. Security、SSOT、No fabrication等のGLOBALルールをProject都合で無効化しない。
8. `AGENTS.md` または `DECISIONS.md` の根幹方針を、ユーザーの明示的な方針変更なしに変更しない。
9. 同一原因・同一手段で失敗を無限に繰り返さない。同一アプローチで2回連続して失敗した場合は、OBSERVED / HYPOTHESIS / NEXT ACTIONを整理し、別手段・別Agent・別Tool・人間確認のいずれかへ切り替える。
10. 新しい外部依存Package、Action、CDN、MCP、外部Serviceを、出所・必要性・安全性を確認せず自律的に導入しない。

## PR・Merge・Deploy Rule — Owner Approval per PR

本ルールは従来の自動マージ許可より優先する。ただし下記のブログ専用例外を、強制チェックが実証済みの対象Projectに限って適用する。

### PR・マージ・デプロイ共通ルール

1. 作業ブランチで実装・テストを行い、PRを作成する。
2. PR番号・URL・変更内容・テスト結果をオーナーに報告し、承認を待つ。
3. オーナーが特定のPRのマージを承認した場合のみ、マージを実行する。
4. 承認はPR単位とする。承認後に内容を変更した場合は再承認を得る。
5. マージ前に全テスト・CI・必須チェックの成功を確認する。失敗や未確認があればマージしない。
6. マージ後は既存のデプロイ経路で公開し、本番URLの表示・動作を確認する。
7. PR番号・デプロイ結果・本番確認結果を報告する。
8. ファイル削除・ブランチ削除・課金操作は別途承認を得る。
9. mainへの直接プッシュ・強制プッシュは禁止。
10. 1 Task = 1 Active Ownerを厳守し、重複作業を防止する。

### ブログ専用例外 — 公開優先・安全境界の強制

- オーナーの包括許可により、ブログの記事・画像等のコンテンツだけを対象に、生成→必要な安全・動作チェック→PR/マージまたは検証済みの専用コンテンツ配信経路→公開→本番確認を都度承認なしで実行する。mainへの直接pushは禁止のまま。
- 各Projectの信頼済み基準ブランチ側に、許可ファイル/形式、配信先、必須チェック、実行主体を明示し、実際に公開する不変のコミットまたは成果物を機械的に検証する。変更全体を検査し、混在差分・不明な差分・機密情報・危険な形式・必須チェック失敗は自動マージと公開を停止する。安全装置、CI、テスト、ワークフロー、配信設定、共通コード、認証・権限、波データ・評価・ランキング・ガイドの変更は例外外。チェックや実行主体を変更側自身で上書きできないことを実証してから有効化する。
- 既存の波情報運用を変更しない。ブログは確定済みのランキングを読み取るだけとし、未確定順位は補わず保留表示で公開し、後で修正できる。編集品質・表現の改善余地だけを理由に公開を止めない。安全・機密保護と最低限の動作チェックは維持し、問題を検知したら修正・再公開する。
- 関東の既存ブログ経路で先行検証し、実証済みのProjectから段階的に適用する。安全境界の強制が未確認のProjectでは従来の承認ルールを維持する。新しい権限・Secret・課金設定の変更は個別承認が必要。

### 作業停止を防ぐルール

- 調査、実装、テスト、PR作成までは承認不要。
- マージ承認待ちのPRだけを保留し、次の独立したタスクへ進む。
- 承認済みPRおよび実証済みブログ専用例外の適格な変更は再確認不要で、必須チェック→マージ/専用配信→本番検証まで完遂する。
- 障害が発生した場合も、安全に進められる他の作業を継続する。
- 承認待ちのPRは一覧にまとめて報告する。
- 同一タスクの重複作業は禁止する。

## DEFAULT — Project側で上書き可能

1. 変更は小さくレビュー可能な単位にする。
2. 可能なら Issue → Branch → Implementation → Test → PR → Review → Merge の順で進める。
3. default branchへの直接変更よりPR経由を優先する。
4. Project側の `AGENTS.md` / `DECISIONS.md` / `RUNBOOK.md` / README等のローカル運用を尊重する。
5. 複数AIが同じファイルを同時に独立編集しない。
6. AIは実際に確認・実行した範囲だけを完了として報告する。
7. 初回復元では全履歴を一括で読まず、必要情報を遅延ロードする。
8. 長時間または複数AIが関与するTaskは、必要に応じてGitHub Issueを作業アンカーとして利用する。小さな単発修正まで一律にIssue必須とはしない。
9. 進捗報告は必要に応じて COMPLETED / CURRENT / NEXT / BLOCKER / EVIDENCE の順で簡潔に行う。「作業中です」だけで終わらず、可能な操作を実行したうえで実確認済みの状態を報告する。
10. 新規Projectでは規模に応じて文書を作る。最小構成はREADME.mdと必要なProjectローカルルールとし、DECISIONS.md / RUNBOOK.md / HANDOFF.md等は必要になった時点で作成する。形式だけの空ファイルを増やさない。
11. ユーザーから「このチャット内容をリポジトリに保存して」または同等の保存指示を受けた場合、会話ログをそのまま保存しない。内容を確定仕様・重要な設計判断・再利用可能な運用手順・未完了の引き継ぎに分類し、対象Projectの既存の正本へ差分反映する。仕様はProjectの仕様書/README等、設計理由は必要時のみDECISIONS、手順は必要時のみRUNBOOK、一時状態はProject既定のHANDOFFへ保存する。Issue / PR / Actions / Commitで復元できる作業履歴はMarkdownへ重複保存しない。空ファイルを先回りで作らず、保存後は変更先と省略した情報をユーザーへ要約する。
12. AIの従量課金APIは原則禁止。オーナーが許可した例外は記事執筆用Claude Haiku 5.5と安価なGemini画像生成APIのみ（自動実行可）。実際の公式モデルID・価格・既存設定を確認し、許可用途とモデルに固定する。高価格モデルや有料検索への自動切替、その他の従量課金AIレビューや開発APIは禁止。開発・監査・Councilは規約に適合する契約内の公式CLI等を利用し、利用枠に達したら停止し回復を待つ。利用枠回避・APIへのフォールバックは禁止。既存契約や課金設定は別承認なしに変更しない。
13. **Mobile First / Cloud First**（ADR-015）: 原則として、ユーザーがスマートフォンだけから
    「指示 → AI作業 → GitHub変更 → テスト → 承認 → デプロイ」まで完結できる環境を目指す。
    ローカルPC依存を可能な限り排除し、GitHubを開発の中心に置き、Claude Codeは可能な限り
    クラウド実行を利用し、Coworkはクラウド上のオーケストレーションを担当する。MCPは
    Remote HTTP / cloud-compatible構成を優先し、localhost依存のMCPは可能ならRemote MCPへ
    移行する。テスト・ビルド・デプロイはGitHub Actions等のクラウド実行基盤へ移し、Secretは
    GitHub Secrets / 環境変数等のクラウド側Secret管理で扱う。PCでしか実行できない処理を
    発見した場合、まずクラウド化できないか検討する。スマートフォンから最終承認できる
    ワークフローを優先する。ただし、force-push・Repository削除/Visibility変更・
    Secret/IAM/Billing変更・本番データ削除等、既存のHuman Gate（本ファイルGLOBAL MUST 14、
    ADR-012）が要求する人間承認そのものは緩和しない。ハードウェア制約・規約・安全境界等の
    正当な理由がある場合はProjectローカルルールで上書きできる。詳細は `DECISIONS.md`
    ADR-015、既存のADR-013（PC電源OFF運用）を参照。
14. **Remote Desktop Commander fallback**: Remote Desktop Commander が利用不能・未接続・不安定で、Windows端末へのリモートCLI操作が必要な場合は、代替経路として **Tailscale + Windows OpenSSH** を優先する。使用前に対象端末のTailscale接続、OpenSSH稼働、認証・到達性を実確認し、未確認の接続を `CONNECTED` と扱わない。Cloud Firstで代替できる処理は、引き続きGitHub Actions / Remote HTTP MCP等のクラウド経路を優先する。
15. **Primary Local Windows Execution Node — ks-03（ADR-017）**: ADR-013 / ADR-015 の Cloud First を先に適用し、ローカルWindows実行が本当に必要な場合だけ本ルールを使う。まずTaskに必要な能力を特定し、その能力を持つlive-verifiedな端末の中では `ks-03` を第一選択とする。`ks-03` がlive verificationを通らない場合、または必要能力が `ks-pc02` にしか存在しない場合だけ、live-verifiedな `ks-pc02` をfallbackとして使う。実行前には少なくとも (a) remote bridgeの応答、(b) user-session依存Taskでは必要なWindows user session、(c) 必要Toolの存在と認証状態、を確認する。必要条件を満たさない場合は必須Checkを黙って弱めず、別の同等経路へ切り替えるか、理由付きで deferred / blocked と報告する。同一Taskを複数端末で同時実装せず、ローカル成果はGitHubへ反映してGitHubをSSOTのまま維持する。

## Task Review Level Routing — Lv1-Lv5

目的は、低リスクTaskを不必要なMulti-Agent reviewで遅くせず、重要Taskでは単独判断を防ぐことです。人数を増やすこと自体を目的にせず、必要最小の独立検証を使います。

### 判定軸

Task開始前に、少なくとも次の4軸を確認する。

1. **Impact** — 変更範囲と本番・ユーザーへの影響
2. **Uncertainty** — 原因・仕様・実装方法の不確実性
3. **Reversibility** — 安全に元へ戻せるか
4. **Security / Data Risk** — Secret、認証、権限、課金、本番データへの影響

### Levels

- **Lv1 — Single Agent**: 小さい・明確・局所的・容易に戻せるTask。単純な文章変更、1行程度の表示修正、軽微なCSS、既知箇所の小修正など。能力と権限が確認できていればActive Owner単独で実行してよい。
- **Lv2 — Owner + 1 independent check**: 小〜中規模で、代替案・原因候補・実装判断に別視点の価値があるTask。Active Ownerに加え、利用可能な別AI/Reviewerを1者だけ使う。
- **Lv3 — 3-AI cross-check**: 原因不明の不具合、複数ファイルへ影響する変更、重要な本番機能、判断が分かれる設計など。原則としてChatGPT・Claude・Geminiが同じEvidenceを独立評価し、その後に差分だけを比較する。明示的な「3人でクロスチェック」は実Providerによるレビューを意味し、利用不能時に擬似的な3役レビューを完了扱いしてはならない。
- **Lv4 — 3-AI + implementation/code review**: Repository構造、共通Architecture、大規模Refactor、認証/Infrastructure設計、Master governance等。Lv3に加え、Copilot等の実装・コードレビュー能力を持つ別Reviewerを追加する。特定製品を恒久固定せず、`CONNECT.md` で実利用可能な能力を確認する。
- **Lv5 — Maximum verification**: Secret/Credential/IAM/Billing、本番データ削除、破壊的Migration、ロールバック困難な不可逆操作など。Lv4相当の独立レビューに加え、実行前チェック、復元/Recovery確認、実行後検証を必須とする。既存のHuman Gateを一切緩和せず、Human Approvalが必要な操作はレビュー完了だけで自動実行してはならない。

### Automatic routing

- ユーザーがLevelや人数を指定しない場合、AIが上記4軸で自動判定する。
- 低リスクTaskを「念のため」で恒常的にLv3以上へ上げない。
- 同時に、Active Owner自身の「自分だけでできる」という自己評価だけを根拠にLv1へ下げない。
- 作業中に新しい危険・不確実性を発見した場合は `Lv1 → Lv2 → Lv3...` のように必要なLevelへ上げる。
- 自動昇格後は、そのリスクが未解消のまま速度目的で自動降格しない。
- 明示的なユーザー指定は自動判定より優先する。より高い安全Levelを指定された場合はそのLevelを使用する。

### Mandatory minimum levels

- 「3人でクロスチェック」「3人で話し合って」等の明示指定: **最低Lv3**
- 「4人でクロスチェック」等の明示指定: **最低Lv4**
- `ai-master` の `AGENTS.md` / `DECISIONS.md` / `AI_COUNCIL.md` 等、共通Governanceの根幹変更: **最低Lv4**
- Secret / Credential / IAM / Billing / 本番データ削除 / 破壊的Migration / 復旧困難な不可逆操作: **Lv5 + 既存Human Gate**

### Independence rule

複数AIレビューでは、最初のAIの結論を他AIへそのまま追従させない。可能な限り同じEvidenceから独立評価を先に取り、その後で不一致・弱い仮定・リスクだけを比較する。根拠のない多数決は行わない。

このRoutingは `1 Task = 1 Active Owner` を変更しない。Multi-Agentは原則としてReview / Test / Research / Alternative Proposalを担当し、同じ実装を無断で重複しない。

## Context Handoff Protocol — 40% Rule

このルールは ChatGPT / Claude / Gemini / Jules / Codex / Copilot、および本Masterを参照して作業するその他のLLM・AIエージェントすべてに適用します。

### Trigger

次のいずれかに該当したら、引き継ぎ作成を必須とします。

1. 実行環境で確認できるコンテキスト使用率が **40%以上** になった。
2. 使用率を直接確認できない環境でも、長時間セッション、大量の会話履歴、多数のファイル変更、複数Issue/PR、複数エージェント連携などにより、現在の文脈を次のセッションへ安全に渡せない危険が高いと判断した。
3. セッション終了、モデル切替、別AIへの担当変更、別チャットへの移動、長時間中断など、文脈が切れる可能性がある。

40%到達は「作業終了」の意味ではありません。**先に完全版引き継ぎを保存し、その後も安全に作業を続行します。** ただしClaude Codeの初回到達時は、直後の特例を先に適用します。

### Claude Code Special Rule — Autocompact First

Claude Codeでは、長時間作業をできるだけ同一セッション内で継続するため、コンテキスト管理を二段階で行います。

1. **初回の40%到達時は `/autocompact` を最優先で積極的に使用する。**
   - いきなりセッション終了や完全版引き継ぎへ移行せず、まずコンテキストを圧縮して作業継続を試みる。
   - `/autocompact` が利用可能な環境では、Claude Code自身が保持している重要な作業文脈を圧縮し、残りコンテキストを確保する目的で使用する。
   - 圧縮後は、現在のbranch、未コミット変更、Issue / PR、直近の実装目的を再確認してから作業を続行する。

2. **一度 `/autocompact` を使用した後、再び40%以上になった場合は完全版引き継ぎを作成または更新する。**
   - 2回目以降は圧縮だけに依存せず、Project Repository内の `HANDOFF.md` またはProject既定の引き継ぎファイルへ完全版を保存する。
   - 引き継ぎ保存後も、コンテキストに余裕があり安全に続行できる場合は作業を止めない。

3. 次の場合は「初回」であっても `/autocompact` だけに依存せず、完全版引き継ぎを作成する。
   - `/autocompact` が利用できない、失敗した、または十分な圧縮効果を確認できない。
   - セッション終了、別AIへの担当変更、モデル切替、別チャット移動が予定されている。
   - 大量の未コミット変更、複数の重要判断、長時間作業などにより、圧縮だけでは復元不能になる危険が高い。

4. `/autocompact` はGitHubのSSOTや `HANDOFF.md` の代替ではない。
   - `/autocompact` は「同一Claude Codeセッションを長く安全に使うためのコンテキスト圧縮手段」として扱う。
   - Projectの現在状態は常にGitHubのcurrent code / Issue / PR / Actions / Commitを正とする。

Claude Codeの標準フローは、原則として **初回40% → `/autocompact` → 作業継続 → 再度40% → 完全版HANDOFF作成/更新 → 必要に応じて作業継続** とします。

### Where to save

- 引き継ぎファイルは **現在作業中の対象Project Repository内** に保存する。
- `ai-master` へProject固有の進捗や仕様をコピーしない。
- Project側に既存の引き継ぎファイル名・保存場所のルールがある場合は、それを最優先する。
- 既存ルールがない場合は、Project Repository内の `HANDOFF.md` を標準名とする。
- 複数AIが同時作業して競合する場合は、`docs/handoffs/<YYYY-MM-DD-HHMM>_<agent>_HANDOFF.md` のように衝突しない名前を使用し、必要に応じてProject側の `HANDOFF.md` から最新ファイルを案内する。

### What the complete handoff must contain

「完全版引き継ぎ」は、次の担当AIが過去チャットを読めなくても、安全に作業再開できる内容にする。

1. **Project識別**
   - Repository名
   - current default branch
   - 現在作業ブランチ
   - 関連Issue / PR（実確認できたものだけ）

2. **目的と現在のゴール**
   - ユーザーが最終的に実現したいこと
   - 今回の作業範囲
   - 完了条件

3. **現在状態（OBSERVED）**
   - 実際に確認したコード、設定、Issue、PR、Actions、テスト結果
   - 完了済み作業
   - 未完了作業
   - 現在のブロッカー

4. **変更内容**
   - 変更したファイル
   - 変更理由
   - 重要な実装判断
   - 互換性や影響範囲

5. **ユーザー確定事項・禁止事項**
   - ユーザーが明示的に決めた仕様
   - 変更してはいけない条件
   - 優先順位
   - 表記・デザイン・運用上の固定ルール

6. **検証状況**
   - 実行したテスト
   - 成功 / 失敗
   - 未実施の検証
   - CI / Actionsの状態

7. **次にやること**
   - 次の担当AIが最初に読むファイル
   - 最初に確認するGitHub実態
   - 次の具体的な1〜5ステップ
   - 途中で止まっている作業の再開地点

8. **リスク・注意点**
   - 壊れやすい箇所
   - 未確認事項
   - 推測が混じる箇所は `HYPOTHESIS` と明記
   - 認証・秘密情報・本番影響に関する注意

9. **再開用最短メッセージ**
   - 新しいチャットや別AIに、そのまま渡せる短い再開指示を最後に付ける。
   - 例: 「`ai-master` を読み、対象Projectの `HANDOFF.md` とGitHub current stateを確認して、未完了の次ステップから再開する。」

### Accuracy rules

- 引き継ぎ作成前に、可能な範囲でGitHubのcurrent code / Issue / PR / Actions / Commitを再確認する。
- 過去チャットだけを根拠に「完了」「接続済み」「テスト成功」と書かない。
- 確認済み事実は `OBSERVED`、推測や未確認事項は `HYPOTHESIS` と分ける。
- パスワード、APIキー、Token、Cookie、秘密鍵、認証ヘッダー、個人情報等の秘密値は絶対に引き継ぎファイルへ書かない。
- 引き継ぎファイル自体はSSOTではない。GitHubのcurrent code / Issue / PR / Actions等と矛盾した場合は、GitHub実態を優先して引き継ぎを更新する。

### Refresh rule

40%到達時に1回作って終わりではなく、その後に次の大きな変化があった場合は引き継ぎを更新する。

- 重要な設計判断をした
- 大きな実装を完了した
- Issue / PRの状態が変わった
- テスト結果が変わった
- ブロッカーが発生または解消した
- 別AIへ担当を渡す
- セッション終了前

目的は「文章を残すこと」ではなく、**どのLLM・どのAIエージェントに切り替わっても、GitHubを確認しながら迷わず安全に作業を再開できる状態を維持すること**です。

## Precedence

- Global safety / SSOT / No fabrication: `ai-master/AGENTS.md` の GLOBAL MUST / MUST NOT
- Project固有の仕様・コード・進捗・設計判断: 対象Project Repository
- Projectローカル運用: Project側ルールがこのファイルの DEFAULT をそのProject内だけ上書き可能
- 現在状態: GitHub上のcurrent code / Issue / PR / Actions等の実態
- 過去チャット・LLM記憶: 参考情報。GitHubと矛盾する場合は採用しない

## New Session Protocol

1. `ai-master/README.md`
2. `ai-master/AGENTS.md`
3. `ai-master/PROJECTS.md`
4. 対象Project Repository
5. Project側の実在する開始ファイル
6. Open Issues / Open PRs / Latest Actions / current code
7. 作業開始

`CONNECT.md` と `DECISIONS.md` は必要時のみ読む。

## Master File Boundary

- `README.md`: 入口と読み込み順
- `AGENTS.md`: 共通操作ルール
- `CONNECT.md`: 実確認した接続状態・能力のみ
- `PROJECTS.md`: 公開Repository住所録のみ
- `DECISIONS.md`: Master設計の理由のみ

同じ内容を複数ファイルへ詳細に重複させない。