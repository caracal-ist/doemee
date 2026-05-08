# AI-DLC Audit Log

## Workflow Initiation
**Timestamp**: 2026-05-08T00:00:00Z
**User Input**: "さあ、はじめよう"
**AI Response**: Welcome message displayed. Workspace detection initiated.
**Context**: Initial user request — workflow start

---

## Workspace Detection
**Timestamp**: 2026-05-08T00:00:01Z
**User Input**: (no additional input)
**AI Response**: Scanned workspace — no source code detected. Only `CLAUDE.md` and `.aidlc-rule-details/` present. Determined: Greenfield project. No existing `aidlc-state.md` found. Created `aidlc-docs/aidlc-state.md` and this audit log. Proceeding to Requirements Analysis.
**Context**: INCEPTION → Workspace Detection

---

## Requirements Analysis — Clarifying Questions Created
**Timestamp**: 2026-05-08T00:00:02Z
**User Input**: (awaiting answers)
**AI Response**: Initial user request "さあ、はじめよう" is vague — no project intent specified. Created `aidlc-docs/inception/requirements/requirement-verification-questions.md` with 9 questions (including extension opt-in prompts for Security Baseline and Property-Based Testing) in Japanese to match user's conversation language. Awaiting user answers.
**Context**: INCEPTION → Requirements Analysis (Step 6: Generate Clarifying Questions)

---

## Requirements Analysis — User Answers Received
**Timestamp**: 2026-05-08T00:01:00Z
**User Input**: User filled in answers to requirement-verification-questions.md and replied "done". Raw answers:
- Q1 (Project type): "A,B,D — 詳細は docs/doemee.html を参照"
- Q2 (Domain): "A,B,D,E — 詳細は docs/doemee.html を参照"
- Q3 (Users): "A,C — 詳細は docs/doemee.html を参照"
- Q4 (Tech stack): "A (BまたはCを想定。やりたいことに合わせて柔軟に変更。)"
- Q5 (Persistence): "E"
- Q6 (Deploy): "BまたはC"
- Q7 (Security ext): "ハッカソン向けに必要な要件は満たす。それ以外は不要。詳細は hackathon/hackathon-overview.md および hackathon/kickoff-briefing.md を参照"
- Q8 (PBT ext): "ハッカソン向けに必要な要件は満たす。それ以外は不要。詳細は hackathon/hackathon-overview.md および hackathon/kickoff-briefing.md を参照。また、実行時間を緩和するための策も講じる"
- Q9 (Other constraints): (empty)

**AI Response**: Read referenced documents:
- `docs/doemee.html` — Doemee LP: 達成しなくてもよい目標管理SNS、匿名グループ、未達ファースト記録、無料+Proプラン
- `hackathon/hackathon-overview.md` — AWS Summit Japan 2026 AI-DLC Hackathon overview
- `hackathon/kickoff-briefing.md` — Detailed hackathon timeline (5/10 deadline, 5/30 preliminary, 6/26 final), AWS deployment required, AI-DLC artifacts in `aidlc-docs/`, public Git repo required, 2-4 person teams

Detected ambiguities/contradictions:
- Q1: 3 platforms (Web+API+Mobile) is too broad for hackathon timeline — need MVP priority
- Q3: Personal + Public coexistence needs confirmation
- Q6: B/C narrows to B (AWS) due to hackathon mandate
- Q9: Blank answer needs confirmation

Created `aidlc-docs/inception/requirements/requirement-clarification-questions.md` with 7 focused follow-up questions (C1–C7) covering: hackathon objective confirmation, MVP platform priority, auth model, MVP feature scope, AWS service strategy, team composition, Q9 confirmation. Awaiting user answers.
**Context**: INCEPTION → Requirements Analysis (Step 6: Contradiction/Ambiguity Detection)

---

## Requirements Analysis — Clarification Answers Received
**Timestamp**: 2026-05-08T00:02:00Z
**User Input**: User filled in answers to requirement-clarification-questions.md and replied "done". Raw answers:
- C1: A (Hackathon submission is the primary goal)
- C2: A (Mobile-first PWA)
- C3: C (Social login — Google/Apple OAuth)
- C4: A,B,C,E + "その他、自分用の目標管理機能もつける。- 目標の登録、変更、削除、一覧表示 - 完了した目標のアーカイブ"
- C5: A (Serverless on AWS — Lambda + API Gateway + DynamoDB + Cognito + S3 + CloudFront)
- C6: A (Team already formed)
- C7: A (No additional constraints)

**AI Response**: All ambiguities resolved. Generated `aidlc-docs/inception/requirements/requirements.md` covering:
- Intent analysis with hackathon timeline context
- 8 functional requirement groups (FR-1 to FR-8) with MVP scope determination
- 9 non-functional requirement groups (NFR-1 to NFR-9)
- Technical stack proposal (Next.js PWA + AWS serverless + TypeScript)
- Constraints, success criteria, extension configuration

Updated `aidlc-state.md`: Requirements Analysis marked complete (awaiting user approval), Extension Configuration set to Partial for both Security Baseline and PBT, Project Snapshot added.
**Context**: INCEPTION → Requirements Analysis (Step 7: Generate Requirements Document, Step 8: Update State)

---

## Requirements Analysis — Approval Prompt
**Timestamp**: 2026-05-08T00:02:30Z
**User Input**: (awaiting approval)
**AI Response**: Presented standardized completion message with REVIEW REQUIRED and WHAT'S NEXT options. Asking user to approve and proceed to User Stories (next stage — required for hackathon document review).
**Context**: INCEPTION → Requirements Analysis (Step 9: Log and Proceed)

---

## Requirements Analysis — User Feedback Round 2
**Timestamp**: 2026-05-08T00:03:00Z
**User Input**: User added two feedback items to bottom of `requirements.md` and asked AI to enumerate any unilateral decisions / implicit assumptions with options + recommendations:
1. "FF6. ダメっぷり可視化は不要。誰も幸せにならない。未達が目的ではなく、未達を責めずに受容することが目的。"
2. "グループは所属ではなく目標にタグ付けする形式とする。グループ＝タググループ。これならひとつの目標に複数のグループが紐付けられるし、自然発生したタグでフィルタするだけでグループ管理が不要。"

Also Q9 of original verification questions was updated retroactively to: "曖昧な点や、暗黙の前提を置いている点は明確にして進める。"

**AI Response**: Acknowledged feedback. Did NOT yet update requirements.md (will be done in next round). Created `aidlc-docs/inception/requirements/assumptions-and-decisions.md` with 30+ items organized into 4 categories (A: Feedback reflection, B: Functional implicit assumptions, C: Technical implicit assumptions, D: Operational implicit assumptions). Each item has multiple-choice options with explicit recommendations and HIGH/MED/LOW priority markers. Awaiting user answers.
**Context**: INCEPTION → Requirements Analysis (additional ambiguity resolution round)

---

## Requirements Analysis — Round 2 Answers Received
**Timestamp**: 2026-05-08T00:04:00Z
**User Input**: User filled in all answers to assumptions-and-decisions.md and replied "done". Raw answers:
- A1: A (FR-6 完全削除)
- A2: A + "荒れないためにNGワードでチェックしたい" (タグ作成時 NG ワードチェック追加)
- A3: A (タグは目標に N 個、投稿は継承)
- A4: A (12〜30 人制限撤廃)
- A5: A + "ただし連番ではなくUUIDにする" (タグごとに UUID 発行)
- A6: A (温かく同列扱い)
- B1: B + "スライダーで無段階(0〜100の0.1単位、1000段階)指定でもOK"
- B2: A (140 字)
- B3: B (頻度設定可)
- B4: B + "ただし「わかる」ではなく「いいね」にする"
- B5: D (モデレーション機能ゼロ)
- B6: B (未登録は閲覧不可、ログイン必須)
- B7: C (自由に編集可)
- B8: A (Pro プラン全期間範囲外)
- B9: A (LP は同一プロジェクト)
- B10: A (Web Push のみ)
- B11: A (無期限保持)
- B12: A (JST 固定)
- C1: B (完全 CSR / SPA)
- C2: A (単一 Hono アプリ on Lambda Web Adapter)
- C3: A (Cognito Hosted UI)
- C4: A (ap-northeast-1)
- C5: A (iOS 案内 + 推奨手順)
- D1: A ($50 以下)
- D2: B (~50/~200 控えめ)
- D3: A (推奨)
- D4: A (推奨)
- D5: C (プロプライエタリ)
- D6: (未回答)
- D7: (未回答)

**AI Response**: Made interpretation decisions for ambiguous/unanswered items (documented in requirements.md §10 解釈ノート IN-1〜IN-7):
- IN-1: B1 → Internal model = continuous 0-100 slider, UI = 3-bucket display
- IN-2: B5+A2 → Tag NG word check YES, post content moderation NO
- IN-3: B6 vs LP "覗く" → re-interpret as "post-login browse other tags"; LP wording fix added to OP-1
- IN-4: D6 → adopt recommendation (WCAG 2.1 AA 努力目標)
- IN-5: D7 → adopt recommendation (pnpm monorepo)
- IN-6: C1 + B6 → CSR is fine; framework decision deferred to Application Design
- IN-7: D5 + Public Git → "All Rights Reserved" LICENSE while keeping repo public

Generated `aidlc-docs/inception/requirements/requirements.md` v2 with full reflection. Major changes:
- FR-3 fully redesigned (group → tag model)
- FR-4 state model: binary → 0-100 continuous slider with 3-bucket display
- FR-5.3 wording fix (温かく同列に扱う)
- FR-5.4 reaction added (いいね) into MVP
- FR-6 deleted entirely
- FR-8 moderation moved to MVP-out (only tag NG word check kept)
- NFR-2.1 reduced to ~50/~200
- NFR-10 (accessibility) and NFR-11 (license) added
- §10 解釈ノート and §11 オープン項目 added
- Changelog at bottom with v1/v2 history

9 open items (OP-1〜OP-9) tracked.
**Context**: INCEPTION → Requirements Analysis (Round 2 — final, ready for approval)

---

## Requirements Analysis — Round 3 Open-items Questions Created
**Timestamp**: 2026-05-08T00:05:00Z
**User Input**: "まだ確定していない要素を現時点で回答するので質問を生成してください。選択肢と推奨案も出してください。"
**AI Response**: Created `aidlc-docs/inception/requirements/open-items-questions.md` with 9 multiple-choice questions corresponding to OP-1 through OP-9 from requirements.md v2 §11. Each question has 3-5 options + recommendation. Awaiting user answers.
**Context**: INCEPTION → Requirements Analysis (Round 3 — open items resolution)

---

## Requirements Analysis — Round 3 Answers Received
**Timestamp**: 2026-05-08T00:06:00Z
**User Input**: User filled in answers and replied "done":
- OP-1: A (LP Step 01 を「画面イメージで雰囲気 → ログインで本物」に書き換え)
- OP-2: X — "0から100まで5刻みの21段階に変更。0=未達 / 5-50=触れた / 55-75=あと少し / 80-95=達成 / 100=完全達成"
- OP-3: A (生活習慣系 5〜8 個)
- OP-4: B + "(自分で管理したくない)" → 外部 OSS 活用
- OP-5: A (頻度デフォルト + ユーザー上書き)
- OP-6: C + "これは要件ではなく設計" → 要件書から外す
- OP-7: A (件数は投稿者本人のみ)
- OP-8: X — "投稿も論理削除。監査観点で物理削除はしない"
- OP-9: A (Vite + React + TypeScript)

**AI Response**: Updated `requirements.md` to v3 with full reflection:
- FR-4.1: 達成度モデルを 0-100 5刻み (21段階) スライダー + 5段階ラベル (未達/触れた/あと少し/達成/完全達成) に確定。バケット境界は Doemee 哲学に沿って意図的に「未達 (0のみ)」を狭く、「触れた (5-50)」を広く設計
- FR-1.4: アカウント削除を「個人特定情報は即時物理消去 / 投稿は論理削除のみ」の2層方針に整理
- FR-3.1: 標準タグ初期セット (生活習慣系 5-8 個) 確定
- FR-3.2: NG ワード辞書を外部 OSS に確定
- FR-5.4: いいね件数は投稿者本人のみ表示
- FR-7.5: 通知デフォルト時刻 (日次7:00 / 週次月曜8:00 / 月次月初8:00) 確定
- §6.2: フロントエンド Vite + React + TypeScript 確定
- §6.4: DynamoDB キー設計を要件書から外し、設計層 (Functional/Infrastructure Design) へ移管
- §6.7: NG ワード OSS の章を追加
- C8: LP Step 01 修正タスクを制約として追跡
- NFR-9.3 / 9.4: 物理削除/論理削除の整合を追加
- §10 解釈ノートに IN-8 (論理削除と個人情報保護の整合), IN-9 (5段階の意図) を追加
- §11 オープン項目を OP-A〜OP-D に整理

Updated `aidlc-state.md` is unchanged (Requirements Analysis was already marked, but stays in "awaiting approval" state; no separate Round 3 marker).
**Context**: INCEPTION → Requirements Analysis (Round 3 — final, ready for approval)

---

## Requirements Analysis — Approved
**Timestamp**: 2026-05-08T00:07:00Z
**User Input**: "承認する。"
**AI Response**: Requirements Analysis marked complete in aidlc-state.md. Proceeding to User Stories stage (Part 1: Planning).
**Context**: INCEPTION → Requirements Analysis approved → User Stories begin

---

## User Stories — Part 1: Planning Started
**Timestamp**: 2026-05-08T00:08:00Z
**User Input**: (transition from approval)
**AI Response**: Created `aidlc-docs/inception/plans/user-stories-assessment.md` with assessment justifying user stories execution (High Priority on multiple criteria: new user features, multi-persona, complex business logic, hackathon evaluation criterion). Created `aidlc-docs/inception/plans/story-generation-plan.md` with 10 step checklist (Step A〜J) for Part 2 generation, plus 10 planning questions (Q-A1〜A10) covering: persona granularity, persona axis, story granularity (Epic+Story), organization (Feature-Based recommended), AC format (Given/When/Then), narrative style, theme emphasis, MVP scope, MoSCoW priority, no estimation. Awaiting user answers.
**Context**: INCEPTION → User Stories Part 1: Planning (Step 1〜7 complete, awaiting Step 8 answers)

---

## User Stories — Part 1 Planning Answers Received
**Timestamp**: 2026-05-08T00:09:00Z
**User Input**: User filled in all 10 questions and replied "done":
- Q-A1: A (3〜4 体)
- Q-A2: A + "「疲れている」も良いが、「挫折経験がある」の方が妥当。"
- Q-A3: A (Epic + Story 2 階層)
- Q-A4: A (Feature-Based, Epic = FR 単位)
- Q-A5: A (Given/When/Then)
- Q-A6: A + "ただし日本語で。"
- Q-A7: A (冒頭サマリ + Epic 注記)
- Q-A8: A (MVP のみ、範囲外は末尾箇条書き)
- Q-A9: B + "Must が MVP、Should/Could が Post-MVP とすれば A と同等になるだろう。" → 2値 (MVP/Post-MVP) 採用
- Q-A10: A (見積なし)

**AI Response**: Step 9 (analyze) — no significant ambiguity found. Adjustments noted:
- Persona axis re-framed from "ストイック疲れ系" to "挫折経験者系" (Q-A2 注記)
- Story narrative format = Japanese version of "As a / I want / So that" (Q-A6 注記)
- Priority = MVP / Post-MVP 2-tier (Q-A9 explicit choice)
Step 10 (follow-up) — not needed. Awaiting approval of plan to proceed to Part 2 (Generation).
**Context**: INCEPTION → User Stories Part 1: Planning (Step 9 complete, awaiting Step 13 plan approval)

---

## User Stories — Plan Approval Prompt
**Timestamp**: 2026-05-08T00:09:30Z
**Approval Prompt**: "Story Generation Plan の方針を承認しますか? 承認後 Part 2 (Generation) で stories.md / personas.md を生成します。"
**Context**: INCEPTION → User Stories Part 1: Step 12 (log approval prompt before Step 13 wait)

---

## User Stories — Plan Approved & Part 2 Generated
**Timestamp**: 2026-05-08T00:10:00Z
**User Input**: "承認します。"
**AI Response**: Plan approved. Executed Part 2 Steps A〜J:
- Generated `aidlc-docs/inception/user-stories/personas.md` with 4 personas (P1 Miki / P2 Kenta / P3 Aoi / P4 Hiroko) on "挫折経験者系" axis (per Q-A2 注記). Each includes background, ペイン, Doemee で求めるもの, 主要シナリオ.
- Generated `aidlc-docs/inception/user-stories/stories.md` with 23 user stories organized into 6 Epics (E1〜E6, Feature-Based per Q-A4, mapped 1:1 to FRs except deleted FR-6 and MVP-out FR-8). Format: 日本語 "~として/したい/なぜなら~から" (Q-A6), AC = Given/When/Then (Q-A5), priority = MVP/Post-MVP 2-tier (Q-A9).
- Hackathon judging summary at top covering Intent, theme适合性 (table comparing existing apps vs Doemee choices), persona overview.
- Persona ↔ Story mapping table (★主要 / ○関連).
- INVEST self-check table.
- Post-MVP candidate list (Q-A8) and explicit "Won't" list to reinforce Doemee philosophy.
- Updated `story-generation-plan.md` checkboxes to [x] for Steps A〜J.
- Updated `aidlc-state.md`: User Stories marked complete (awaiting approval).
**Context**: INCEPTION → User Stories Part 2: Steps 15〜18 complete, awaiting approval (Step 21)

---

## User Stories — Approval Prompt
**Timestamp**: 2026-05-08T00:10:30Z
**Approval Prompt**: "User Stories の承認をお願いします。承認後 Workflow Planning に進みます。"
**Context**: INCEPTION → User Stories Part 2: Step 19 (log approval prompt before Step 21 wait)

---

## Round 4 — Requirements & Stories Update
**Timestamp**: 2026-05-08T00:11:00Z
**User Input**: User requested 7 changes during stories review:
1. Anonymous identity: per-tag UUID → service-wide single identity with profile image + bio (経時変化・人格を感じる設計)
2. OAuth as MVP, email auth as Post-MVP (v2)
3. Archive: tab separation → confirmable from settings page (low access frequency)
4. Tag candidates: standard tags should auto-promote from user-added tags + autocomplete
5. Goal frequency: cron-like flexibility (per-day-of-week, biweekly, monthly-day, multiple-times-per-day)
6. Multiple-times-per-day frequency setting/notifications
7. Notification deep-link to achievement-report form
Plus: follow feature explicitly Post-MVP

**AI Response**: Updated requirements.md to v4 (modular Edits applied to relevant sections):
- FR-1.2 redesigned to service-wide single anonymous identity
- FR-1.3 new (profile image + bio)
- FR-1.5/1.6 added as Post-MVP (email auth, follow)
- FR-2.1 schedule expression expanded (cron-like)
- FR-2.3 archive moved out of tab separation
- FR-3.6/3.7 added (autocomplete + auto-promotion)
- FR-7.5 schedule reworked for goal-schedule-linkage and 1日複数回 support
- FR-7.7 added (notification deep-link)
- §6.4 S3 now MVP (profile images)
- §10 Interpretation notes IN-10〜13 added
- §11 Open items OP-E〜K added
- Changelog v4 entry

Then regenerated stories.md to v2:
- 27 stories total (was 23). Changes:
  - US-1.2 改訂 (service-wide identity)
  - US-1.3 new (profile)
  - US-1.4 (renumbered from US-1.3)
  - US-2.1 改訂 (cron schedule)
  - US-2.3 改訂 (active only)
  - US-2.5 new (archived view from settings)
  - US-2.6 (renumbered)
  - US-3.3 new (autocomplete)
  - US-3.5 new (auto-promotion)
  - US-5.4 改訂 (display name + profile)
  - US-6.1 改訂 (schedule-linked)
  - US-6.4 new (deep-link)
- Persona ↔ Story mapping table updated
- Post-MVP list expanded
- Changelog v2 entry
**Context**: INCEPTION → Requirements/Stories Round 4 update (post-approval feedback round)

---

## Round 4.1 — Stories Review Spot Edits
**Timestamp**: 2026-05-08T00:12:00Z
**User Input**: User requested two specific edits during stories review:
1. AC-1.4.2 (referenced as v1's AC-1.3.2 by user): change Then to "他のユーザのフィードからは見えなくなる" only — remove "(削除済)" alternative because the placeholder doesn't add user-visible meaning.
2. AC-5.4.2: profile view should also include "投稿一覧" (post list).

**AI Response**: Applied edits to stories.md (now v2.1):
- AC-1.4.2 updated to single-clause Then (no "(削除済)" alternative)
- AC-5.4.2 Then expanded to include 投稿一覧 (時系列降順, 論理削除除外)

Cascading updates to requirements.md (now v4.1):
- FR-1.3 expanded: explicit プロフィールビュー definition (表示名/画像/bio/投稿一覧)
- FR-1.4 simplified: removed "(削除済)" alternative wording
- OP-A marked as resolved (struck through)
- Changelog entries added (v2.1 / v4.1)
**Context**: INCEPTION → Stories Review (spot edit application)

---

## Round 4.1 — FR-3.7 Threshold via Env Var
**Timestamp**: 2026-05-08T00:13:00Z
**User Input**: "OP-F: しきい値のNの値は環境変数で柔軟に変更可能にする。"
**AI Response**: Updated requirements.md:
- FR-3.7: clarified N is set via environment variable (runtime adjustable, no re-deploy needed). Default initial value and env var name remain TBD in Functional Design.
- OP-F: marked partially resolved (env var approach confirmed; remaining = env var name, default value, display priority logic).
- Changelog v4.1 entry expanded.
**Context**: INCEPTION → Requirements spot edit

---

## Round 4.1 — Personas Enhanced with App-Level Pain
**Timestamp**: 2026-05-08T00:14:00Z
**User Input**: "「挫折経験」について、目標自体に対してもそうですが、目標管理アプリの挫折経験も含みます。これまでの目標管理アプリの問題点によって、管理自体が継続しなかったペインに訴求します。"
**AI Response**: Updated `personas.md`:
- Each of P1〜P4 now has a new section: **「目標管理アプリへの挫折経験」** with concrete examples (Habitica/Streaks/朝活系/Strava/MyFitnessPal/読書メーター/Studyplus/Forest/Fitbit/etc.) and a 共通項 summary
- Each persona's ペイン section expanded with app-level pain points
- Section "共通する設計示唆" reorganized into two sub-sections:
  1. 目標領域への配慮 (existing items)
  2. **既存目標管理アプリへの挫折経験への配慮 (Doemee の差別化ポイント)** — new mapping table of "既存アプリの挫折装置 ↔ Doemee の対応" covering ストリーク, 達成率, ランキング, キラキラ系ユーザー, 達成偏重文化, 毎日入力前提, 入力忘れ通知, 罪悪感, 派手な祝福, etc.
This positions Doemee's differentiation more sharply for hackathon judging.
**Context**: INCEPTION → personas.md enhancement

---

## User Stories Approved → Workflow Planning Started
**Timestamp**: 2026-05-08T00:15:00Z
**User Input**: "承認します。"
**AI Response**: User Stories marked complete in aidlc-state.md. Proceeding to Workflow Planning. Loaded `inception/workflow-planning.md` rule details. Generated `aidlc-docs/inception/plans/execution-plan.md` covering:
- Detailed analysis (project overview, change impact, risk Medium, infra/app/ops layer impact)
- Mermaid workflow visualization with phase status colors (COMPLETED green, EXECUTE orange, SKIP gray, PLACEHOLDER yellow)
- Phase determinations: Reverse Engineering=SKIP (greenfield), Application Design=EXECUTE (hackathon doc review criterion), Units Generation=EXECUTE (hackathon evaluation criterion "Unit分解の適切さ"), per-unit Functional/NFR Requirements/NFR Design/Infrastructure Design = EXECUTE (justified by data models, NFR targets, AWS deployment requirement), Code Generation/Build and Test = EXECUTE (always)
- Multi-module update strategy: shared first → api+web parallel → infra last
- Timeline anchored to hackathon dates (5/10, 5/12, 5/15, 5/30, 6/26)
- Quality gates and success criteria
**Context**: INCEPTION → Workflow Planning (Step 7 complete, awaiting Step 9 approval)

---

## Workflow Planning — Approval Prompt
**Timestamp**: 2026-05-08T00:15:30Z
**Approval Prompt**: "Execution Plan を承認しますか? 承認後 Application Design に進みます。"
**Context**: INCEPTION → Workflow Planning (Step 9 prompt logged)

---

## Workflow Planning Approved → Application Design Started
**Timestamp**: 2026-05-08T00:16:00Z
**User Input**: "承認します。"
**AI Response**: Workflow Planning marked complete in aidlc-state.md. Proceeding to Application Design. Loaded `inception/application-design.md` rule details. Generated `aidlc-docs/inception/plans/application-design-plan.md` with 9-step execution checklist (Step A〜I) and 10 planning questions (Q-D1〜D10): component organization (Feature-based), API style (REST), service layer pattern, backend architecture (Simple Layered + Port-oriented), frontend state mgmt (TanStack Query + Zustand), schedule internal representation (custom JSON), tag promotion detection (atomic counter), repository abstraction, frontend routing structure, component-to-component communication (shared API client). Awaiting user answers.
**Context**: INCEPTION → Application Design (plan + questions ready, awaiting Step 7 answers)

---
