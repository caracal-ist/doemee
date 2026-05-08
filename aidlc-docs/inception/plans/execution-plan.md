# Execution Plan — Doemee

> **Phase**: INCEPTION → Workflow Planning  
> **Project**: Greenfield (新規)、AWS Summit Japan 2026 AI-DLC ハッカソン提出作品  
> **Today**: 2026-05-08  

---

## 1. Detailed Analysis Summary

### 1.1 Project Overview

| 項目 | 内容 |
|---|---|
| **Project Type** | Greenfield (新規プロジェクト) |
| **Primary Goal** | AWS Summit Japan 2026 AI-DLC ハッカソン提出 (5/10 書類審査 → 5/30 予選 → 6/26 決勝) |
| **Workspace Root** | `/Users/user/priv-project/doemee` |
| **Tech Stack (確定)** | Vite + React + TypeScript SPA / Hono on AWS Lambda Web Adapter / DynamoDB / Cognito Hosted UI / S3 + CloudFront / AWS CDK (TypeScript) |
| **Repo Structure** | pnpm monorepo: `apps/web`, `apps/api`, `packages/shared`, `infra` |

### 1.2 Change Impact Assessment

| 項目 | 該当 | 説明 |
|---|---|---|
| **User-facing changes** | ✅ Yes | 全機能がユーザー対面 (匿名アイデンティティ、目標管理、達成度投稿、フィード、通知) |
| **Structural changes** | N/A | Greenfield のため既存構造なし |
| **Data model changes** | ✅ Yes | 新規モデル: User / Profile / Goal / Tag / Post / Reaction |
| **API changes** | ✅ Yes | 新規 REST API 群 (認証・目標・タグ・投稿・フィード・通知) |
| **NFR impact** | ✅ Yes | パフォーマンス目標 (LCP<3s, p95<800ms)、セキュリティ (Cognito JWT, HTTPS, Secrets Manager)、スケーラビリティ (サーバーレス)、コスト ($50/月以下) |

### 1.3 Application Layer Impact

- **Code**: 全コード新規 — `apps/web` (SPA UI)、`apps/api` (Hono API)、`packages/shared` (型/Zod スキーマ)
- **Dependencies**: Vite, React, React Router, Tailwind, shadcn/ui, Hono, AWS SDK, web-push, fast-check (PBT 限定)、 NG ワード辞書 (外部 OSS)
- **Configuration**: 環境変数 (Cognito Pool ID、タグ昇格しきい値 N、VAPID キー、API URL 等)
- **Testing**: Vitest (unit) + Playwright (E2E 最小限) + fast-check (PBT 部分適用)

### 1.4 Infrastructure Layer Impact

- **Deployment**: AWS Lambda Web Adapter + API Gateway + DynamoDB + Cognito + S3 + CloudFront、すべて AWS CDK で IaC 化
- **Region**: ap-northeast-1 (東京)
- **Networking**: VPC 不使用、API Gateway 公開エンドポイント + Cognito JWT 検証
- **Storage**: S3 (プロフィール画像)、DynamoDB (構造データ)
- **Scaling**: サーバーレス自動追従 (予選 ~50, 決勝 ~200 同時接続見込み)

### 1.5 Operations Layer Impact

- **Monitoring**: CloudWatch Logs / Metrics
- **Alerting**: 5xx 率閾値アラーム最小 1 件
- **Deployment**: GitHub Actions + AWS CDK Deploy (推奨。Public GitHub 必須要件と整合)

### 1.6 Risk Assessment

| 項目 | 評価 |
|---|---|
| **Risk Level** | **Medium** |
| **Rollback Complexity** | Easy (CDK Stack ロールバック可、データは論理削除のみ) |
| **Testing Complexity** | Moderate (PWA + サーバーレス + Cognito Federation + Web Push) |

**主要リスク**:
- ⚠️ **タイトな日程**: 5/10 まで残り 2 日 (Inception 残作業)、5/30 までに MVP 動作必須
- ⚠️ **iOS Safari Web Push 制約**: ホーム画面追加要件のオンボーディング体験設計が必要
- ⚠️ **AWS コスト自己負担**: クレジット未支給前提のためコスト最小化が必須
- ⚠️ **チームの AI-DLC 初体験**: 各ステージの手順習熟が初回

**緩和策**:
- 各 Inception ステージを **本ワークフローで自動化** (アジリティ確保)
- 必須スキル集中: PWA 化、Cognito Federation、CDK セットアップは早期に検証
- AWS 無料枠の活用 + アイドル時コストゼロ構成 (Always-on の VPC/EC2 不使用)

---

## 2. Workflow Visualization

```mermaid
flowchart TD
    Start(["User Request"])

    subgraph INCEPTION["INCEPTION PHASE"]
        WD["Workspace Detection<br/><b>COMPLETED</b>"]
        RE["Reverse Engineering<br/><b>SKIP</b><br/>Greenfield"]
        RA["Requirements Analysis<br/><b>COMPLETED</b>"]
        US["User Stories<br/><b>COMPLETED</b>"]
        WP["Workflow Planning<br/><b>IN PROGRESS</b>"]
        AD["Application Design<br/><b>EXECUTE</b>"]
        UG["Units Generation<br/><b>EXECUTE</b>"]
    end

    subgraph CONSTRUCTION["CONSTRUCTION PHASE (per Unit)"]
        FD["Functional Design<br/><b>EXECUTE</b>"]
        NFRA["NFR Requirements<br/><b>EXECUTE</b>"]
        NFRD["NFR Design<br/><b>EXECUTE</b>"]
        ID["Infrastructure Design<br/><b>EXECUTE</b>"]
        CG["Code Generation<br/><b>EXECUTE</b>"]
        BT["Build and Test<br/><b>EXECUTE</b>"]
    end

    subgraph OPERATIONS["OPERATIONS PHASE"]
        OPS["Operations<br/><b>PLACEHOLDER</b>"]
    end

    Start --> WD
    WD --> RE
    RE --> RA
    RA --> US
    US --> WP
    WP --> AD
    AD --> UG
    UG --> FD
    FD --> NFRA
    NFRA --> NFRD
    NFRD --> ID
    ID --> CG
    CG -.->|Next Unit| FD
    CG --> BT
    BT --> OPS
    OPS --> End(["Complete"])

    style WD fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style RA fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style US fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style WP fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style CG fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style BT fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style RE fill:#BDBDBD,stroke:#424242,stroke-width:2px,stroke-dasharray: 5 5,color:#000
    style AD fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000
    style UG fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000
    style FD fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000
    style NFRA fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000
    style NFRD fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000
    style ID fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000
    style OPS fill:#BDBDBD,stroke:#424242,stroke-width:2px,stroke-dasharray: 5 5,color:#000
    style Start fill:#CE93D8,stroke:#6A1B9A,stroke-width:3px,color:#000
    style End fill:#CE93D8,stroke:#6A1B9A,stroke-width:3px,color:#000
    style INCEPTION fill:#BBDEFB,stroke:#1565C0,stroke-width:3px,color:#000
    style CONSTRUCTION fill:#C8E6C9,stroke:#2E7D32,stroke-width:3px,color:#000
    style OPERATIONS fill:#FFF59D,stroke:#F57F17,stroke-width:3px,color:#000

    linkStyle default stroke:#333,stroke-width:2px
```

---

## 3. Phases to Execute

### 3.1 🔵 INCEPTION PHASE

| ステージ | 状態 | 理由 |
|---|---|---|
| Workspace Detection | ✅ COMPLETED | ワークスペース解析完了 (Greenfield 確定) |
| Reverse Engineering | ⊘ SKIP | Greenfield プロジェクトのため不要 |
| Requirements Analysis | ✅ COMPLETED | `requirements.md` v4.1 まで確定 |
| User Stories | ✅ COMPLETED | `stories.md` v2.1 + `personas.md` 確定 (ハッカソン書類審査の評価対象) |
| Workflow Planning | 🔄 IN PROGRESS | 本ステージ |
| **Application Design** | 🟧 **EXECUTE** | 新規コンポーネント設計が必須。匿名アイデンティティ・タグモデル・達成度バケット化等の業務ロジック明示が必要。**ハッカソン書類審査の評価対象**でもある |
| **Units Generation** | 🟧 **EXECUTE** | 4 つのモジュール (`apps/web`, `apps/api`, `packages/shared`, `infra`) への分解とユニット間依存の整理が必要。**ハッカソン審査基準「Unit 分解の適切さ」**に直結 |

### 3.2 🟢 CONSTRUCTION PHASE (Per Unit Loop)

各 Unit について以下を実施 (順序付き):

| ステージ | 状態 | 理由 |
|---|---|---|
| **Functional Design** | 🟧 **EXECUTE** | 新規データモデル (User/Profile/Goal/Tag/Post/Reaction) と複雑な業務ロジック (達成度バケット化、タグ昇格、cron 風スケジュール展開) の詳細設計が必要 |
| **NFR Requirements** | 🟧 **EXECUTE** | パフォーマンス目標 (LCP<3s, p95<800ms)、セキュリティ (JWT, HTTPS)、スケーラビリティ (Lambda 同時実行)、コスト目標 ($50/月以下) すべての NFR がユニットごとに具体化を要する |
| **NFR Design** | 🟧 **EXECUTE** | NFR Requirements を実装パターンに落とす段階。Lambda コールドスタート緩和、DynamoDB キャパシティ、CloudFront キャッシュ戦略、Cognito JWT 検証、Web Push 認可設計など |
| **Infrastructure Design** | 🟧 **EXECUTE** | AWS CDK で全構成を IaC 化。**ハッカソン決勝の AWS デプロイ要件に直結**。CDK Stack 構造とリソース命名規則を統一 |
| **Code Generation** | ✅ EXECUTE (ALWAYS) | 実装の主体ステージ |
| **Build and Test** | ✅ EXECUTE (ALWAYS) | ビルド + Unit/Integration/PBT (限定)/E2E (最小) のテスト計画 |

### 3.3 🟡 OPERATIONS PHASE

| ステージ | 状態 |
|---|---|
| Operations | ⊘ PLACEHOLDER (AI-DLC 構造上、現状 placeholder) |

> 補足: ハッカソン文脈では Construction の Build and Test 段階で AWS デプロイまで到達する。Operations は今後の AI-DLC 拡張で扱う領域。

---

## 4. Multi-Module Update Strategy (モノレポ向け)

### 4.1 モジュール依存関係

```
packages/shared (型, Zod スキーマ, 共通ロジック)
        ↑
        │依存
        │
┌───────┴───────┐
│               │
apps/api    apps/web
│               │
│依存       │依存 (型のみ)
│               │
└───────┬───────┘
        │
        ↓
infra/ (CDK で apps/api をデプロイ + apps/web を S3 へ同期)
```

### 4.2 Update Sequence

| 順序 | モジュール | 並列性 | 役割 |
|---|---|---|---|
| **1** | `packages/shared` | 単独 | 型・Zod スキーマ・定数 (達成度バケット境界含む) を最初に確立 |
| **2a** | `apps/api` | 並列可 | `shared` の型を消費。Hono ルーター + Lambda Web Adapter |
| **2b** | `apps/web` | 並列可 | `shared` の型を消費 (API リクエスト/レスポンス整合) |
| **3** | `infra` | `apps/api` 後 | API Lambda、CloudFront、S3、Cognito、DynamoDB を CDK で構築 |

### 4.3 Coordination Points

- **Shared 型の安定**: `shared` のスキーマは早期に固め、`apps/api`, `apps/web` の並行開発を阻害しない
- **API 契約**: `shared` の Zod スキーマで API 契約を厳格化。フロント・バックの型ズレを防ぐ
- **CDK Stack 命名**: 全リソース名 prefix `Doemee-` で統一 (例: `DoemeeApiStack`, `DoemeeFrontendStack`)
- **環境変数同期**: Cognito Pool ID、API URL、VAPID キーなどのフロント・バック共有値は CDK 出力 → `apps/web` ビルド時に注入

### 4.4 Testing Strategy

- **Per-module unit test**: `shared` のスキーマ、`api` のハンドラ、`web` のコンポーネント
- **Integration test**: `api` と `shared` の組み合わせ、PBT は純粋関数とラウンドトリップのみ
- **E2E**: 主要ジャーニー (登録 → 目標作成 → 投稿 → フィード閲覧) の最小ハッピーパス
- **AWS デプロイ後の煙テスト**: CDK Deploy 後に主要 API エンドポイントへの HTTP 疎通確認

### 4.5 Rollback Strategy

- **CDK Stack**: AWS CDK の `cdk deploy --rollback` または前バージョン CDK で再デプロイ
- **DB データ**: 論理削除前提のため復元容易
- **フロント**: S3 オブジェクト履歴 + CloudFront 無効化で前ビルドにロールバック可

---

## 5. Estimated Timeline (ハッカソン日程に合わせた目安)

| Milestone | 日程 | 含む作業 |
|---|---|---|
| **Inception 完了 + Git 公開** | **5/10 (日)** ⏰ あと 2 日 | Application Design, Units Generation を完了し Public Git に push |
| **運営宛 URL 通知** | **5/12 (火) 12:00** | Git URL を運営宛メール送信 |
| **書類審査結果通知** | **5/15 まで** | (待機) |
| **MVP 動作版 (1+ Construction 完了)** | **5/30 (土)** | Construction (Per-Unit Loop + Build and Test) を **少なくとも 1 ユニット分完了**、デモ可能な MVP を持つ |
| **AWS デプロイ済 動作デモ** | **6/26 (金)** | 全ユニットデプロイ完了、AWS 上で全機能が動作 |

---

## 6. Adaptive Depth

各ステージは **Standard depth** で実施 (`common/depth-levels.md` 参照):
- 詳細すぎず、簡略すぎない設計
- ハッカソン規模 (2〜4 名チーム、数週間) に最適化
- 過剰な網羅性ではなく、書類審査と予選 MVP に必要十分な記述レベル

---

## 7. Success Criteria

### 7.1 Primary Goal
**AWS Summit Japan 2026 AI-DLC ハッカソンで決勝進出 (Top 5)**、できれば優勝 (Top 1) を狙う

### 7.2 Key Deliverables (フェーズ別)

| フェーズ | デリバラブル |
|---|---|
| INCEPTION | requirements.md / stories.md / personas.md / application-design.md / units-and-decomposition.md / execution-plan.md (本書) |
| CONSTRUCTION (per Unit) | functional-design.md, nfr-requirements.md, nfr-design.md, infrastructure-design.md, ソースコード, テスト |
| Build and Test | build-instructions.md, テスト実行成果物, AWS デプロイ確認 |

### 7.3 Quality Gates

- ✅ Inception 成果物が `aidlc-docs/` 直下に揃う (5/10 まで)
- ✅ ハッカソン書類審査 4 観点 (ビジネス意図 / 創造性 / Unit 分解 / ドキュメント品質) を満たす
- ✅ MVP は予選会 (5/30) で動作デモ可能
- ✅ 決勝 (6/26) では AWS 上で全機能稼働
- ✅ コスト目標 $50/月 以下
- ✅ プロプライエタリライセンスで Public Git 公開

---

## 8. References

- 要件: `aidlc-docs/inception/requirements/requirements.md` v4.1
- ストーリー: `aidlc-docs/inception/user-stories/stories.md` v2.1
- ペルソナ: `aidlc-docs/inception/user-stories/personas.md`
- User Stories Assessment: `aidlc-docs/inception/plans/user-stories-assessment.md`
- Story Generation Plan: `aidlc-docs/inception/plans/story-generation-plan.md`
- ハッカソン情報: `hackathon/hackathon-overview.md`, `hackathon/kickoff-briefing.md`
- LP: `docs/doemee.html`
