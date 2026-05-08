# Application Design Plan — Doemee

> **Phase**: INCEPTION → Application Design
> **Status**: Plan — 質問回答後に Step 10 で 5 つのデザイン成果物を生成します

---

## 1. Plan Overview

要件 v4.1、ストーリー v2.1、ペルソナ、execution-plan.md を基に、Doemee の高レベル設計を確立します。

**生成成果物** (Step 10 で実施):
- `aidlc-docs/inception/application-design/components.md` — 主要コンポーネントの責務
- `aidlc-docs/inception/application-design/component-methods.md` — コンポーネントのメソッドシグネチャ
- `aidlc-docs/inception/application-design/services.md` — サービス層・オーケストレーション
- `aidlc-docs/inception/application-design/component-dependency.md` — 依存関係・通信パターン
- `aidlc-docs/inception/application-design/application-design.md` — 統合ドキュメント

---

## 2. 実行ステップ (回答後に AI が実施)

- [ ] **Step A**: フロントエンド (`apps/web`) のコンポーネント抽出 — Auth / Profile / Goals / Tags / Posts / Feed / Notifications / Schedule UI
- [ ] **Step B**: バックエンド (`apps/api`) のコンポーネント抽出 — Auth / Profile / Goal / Tag / Post / Reaction / Notification Scheduler / Push Sender
- [ ] **Step C**: 共通 (`packages/shared`) の構成要素抽出 — Zod スキーマ / 定数 / スケジュールパーサー / 共通エラー型
- [ ] **Step D**: コンポーネントの責務記述 → `components.md`
- [ ] **Step E**: 主要メソッドのシグネチャ記述 → `component-methods.md`
- [ ] **Step F**: サービス層 + ユースケース別オーケストレーション記述 → `services.md`
- [ ] **Step G**: 依存マトリクス + 通信パターン + データフロー → `component-dependency.md`
- [ ] **Step H**: 上記を統合した application-design.md を作成
- [ ] **Step I**: aidlc-state.md 更新

---

## 3. 質問 (Part 1)

各 `[Answer]:` タグの後にレターを記入してください。「全部推奨で OK」もまとめて答えていただけます。

---

### Q-D1 コンポーネント境界の組織化方針

A) **機能単位 (Feature-based)** — 例: Auth / Profile / Goal / Tag / Post / Feed / Notification の 7 機能で分け、各機能内部に UI/Service/API を配置 (推奨。要件書の FR と整合、ハッカソン審査で読みやすい)
B) レイヤー単位 (Layered) — UI / Service / Data の 3 層で分け、機能はその中に分散
C) ドメイン駆動 (DDD) — Aggregate Root を中心に分割
X) Other (please describe after [Answer]: tag below)

[Answer]: 

---

### Q-D2 API 設計スタイル

A) **REST (リソース指向)** — `/api/v1/goals`, `/api/v1/tags`, `/api/v1/posts/feed?tag=xxx` 等。OpenAPI 風だが厳密に OAS 文書は作らず Zod で型契約を担保 (推奨。シンプル、Hono と相性良)
B) RPC (関数指向) — `/api/v1/createGoal`, `/api/v1/postAchievement` 等
C) GraphQL — Hono + GraphQL Yoga 等 (柔軟だがハッカソン規模では過剰)
X) Other

[Answer]: 

---

### Q-D3 サービス層パターン

A) **各コンポーネントに対応するサービス** + 共通の `BaseService` (DI で DynamoDB クライアント等を受け取る) (推奨。テスタブル、責務分離)
B) サービス層を持たず、Hono ハンドラ内に直接ビジネスロジック (時短だがテスト困難)
C) Use Case (Interactor) パターン — サービスより細かく、1 ユースケース 1 クラス
X) Other

[Answer]: 

---

### Q-D4 バックエンドアーキテクチャパターン

A) **Simple Layered + ポート指向 (軽量 Clean Architecture)** — Handler → Service → Repository (DynamoDB) の 3 層、Repository を interface で抽象化してテスト時に差し替え可 (推奨。ハッカソン規模でテスタビリティ確保)
B) フル Clean Architecture (Entities / Use Cases / Interface Adapters / Frameworks) — オーバーヘッド大
C) Hexagonal (Port + Adapter) — B より軽量だがやや過剰
D) ベタ書き (層なし) — 速いが拡張性なし
X) Other

[Answer]: 

---

### Q-D5 フロントエンド状態管理

A) **TanStack Query (サーバ状態) + Zustand (クライアント状態)** (推奨。サーバ状態はキャッシュ・楽観更新が得意、クライアント側ローカル状態は最小)
B) Redux Toolkit + RTK Query — フル機能だがオーバーヘッド大
C) React Context + useReducer のみ — シンプルだがキャッシュ自前
D) Jotai / Recoil 系 atomic — 小さくて柔軟だが学習コスト
X) Other

[Answer]: 

---

### Q-D6 通知スケジュールの内部表現

要件 FR-2.1 / FR-7.5 で柔軟スケジュール (cron 相当) を扱う。

A) **内部表現 = カスタム JSON (例: `{kind: 'weekly', daysOfWeek: ['mon','wed','fri'], times: ['07:00']}`)、保存もこの JSON、UI とサーバーで同じスキーマ** (推奨。直感的・テスト容易・cron 直接書かない方針と整合)
B) 内部表現 = cron 文字列 (例: `0 7 * * 1,3,5`)。UI でフォームから cron に変換
C) ハイブリッド: JSON で保存、cron に変換は配信時のみ
X) Other

[Answer]: 

---

### Q-D7 タグ自動昇格 (FR-3.7) の検出方式

ユーザー追加タグが N 個以上の目標で利用されたら標準タグ候補に昇格する仕組み。

A) **リアルタイム集計 (DynamoDB Atomic Counter)** — タグ作成・削除時に `usageCount` を即時更新、しきい値超過時にフラグを立てる (推奨。シンプル、即時性あり)
B) DynamoDB Streams + Lambda で非同期集計 (リアルタイム性は劣るが疎結合)
C) 定期バッチ (EventBridge Scheduler) で 1 時間に 1 回再計算 (即時性なし、ただし運用負荷低)
X) Other

[Answer]: 

---

### Q-D8 「サービス → DynamoDB」の Repository 抽象化レベル

A) **interface を切る (テストでモック差し替え可)** + 実装は `DynamoDbXxxRepository` 1 クラス (推奨。Q-D4 と整合、PBT 時にも便利)
B) interface なし、`XxxRepository` クラスのみ (シンプルだがテスト時に DynamoDB Mock 必要)
C) Repository パターンなし、サービスから直接 DynamoDB SDK 呼び出し (最速だが結合度高)
X) Other

[Answer]: 

---

### Q-D9 フロントエンドのルーティング構造

A) **`/` = LP (静的)、`/app` = 認証ゲート → `/app/feed`, `/app/goals`, `/app/profile/:id`, `/app/settings` 等** (推奨。LP との分離が明確)
B) `/` = LP、`/feed`, `/goals` = 認証ゲートを SPA 内で処理 (URL がフラット)
C) `/app` 配下にすべて、`/` も SPA に取り込む (LP も React で実装)
X) Other

[Answer]: 

---

### Q-D10 コンポーネント間通信 (フロント側)

A) **API Client (Hono RPC または fetch ラッパー) を共通化、TanStack Query 経由で全コンポーネントが利用** (推奨。`packages/shared` の型を共有、ボイラープレート最小)
B) コンポーネント内で fetch を直接呼ぶ (簡単だが重複)
C) 各コンポーネントに専用 API Client (細粒度、メンテ負荷)
X) Other

[Answer]: 

---

完了したら「完了」「done」などとお知らせください。Step 10 で `application-design/` 配下の 5 ファイルを生成します。
