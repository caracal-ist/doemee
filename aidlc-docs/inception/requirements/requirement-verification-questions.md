# 要件確認質問

ご依頼内容(「さあ、はじめよう」)からは、何を構築するかが明確ではありません。要件を明確化するため、以下の質問にお答えください。各質問の `[Answer]:` タグの後に、選択肢のレターを記入してください。該当する選択肢がない場合は、最後の選択肢(Other)を選び、内容を自由記述してください。

---

## Question 1
何を構築したいですか? (プロジェクトの種類)

A) Webアプリケーション (フロントエンド+バックエンド)
B) APIサービス / バックエンドのみ
C) CLI ツール / スクリプト
D) モバイルアプリ
E) ライブラリ / SDK / パッケージ
F) Other (please describe after [Answer]: tag below)

[Answer]: A,B,D
詳細は [doemee.html](../../../docs/doemee.html) を参照してください。

---

## Question 2
プロジェクトのドメイン / 目的は何ですか? (構築したいものの概要を一文で)

A) 業務管理 / 生産性向上ツール (タスク管理、スケジュール、ノート等)
B) コンテンツ / メディア (ブログ、SNS、動画、画像共有等)
C) Eコマース / 決済 / 予約
D) データ処理 / 分析 / ダッシュボード
E) 学習 / 教育 / ゲーム
F) Other (please describe after [Answer]: tag below)

[Answer]: A,B,D,E
詳細は [doemee.html](../../../docs/doemee.html) を参照してください。

---

## Question 3
想定する主なユーザーは?

A) 自分専用 (個人利用 / プロトタイプ)
B) 社内 / 限定的なチーム利用
C) 一般公開 (誰でも利用可能)
D) Other (please describe after [Answer]: tag below)

[Answer]: A,C
詳細は [doemee.html](../../../docs/doemee.html) を参照してください。

---

## Question 4
技術スタックに希望はありますか?

A) おまかせ (推奨スタックを提案してほしい)
B) Python (FastAPI / Django / Flask 等)
C) TypeScript / JavaScript (Node.js / Next.js / React 等)
D) Go / Rust などその他言語
E) Other (please describe after [Answer]: tag below)

[Answer]: A（BまたはCを想定。やりたいことに合わせて柔軟に変更。）

---

## Question 5
データの永続化は必要ですか?

A) 不要 (メモリ内のみで完結)
B) 必要 — リレーショナルDB (PostgreSQL / MySQL / SQLite 等)
C) 必要 — NoSQL (MongoDB / DynamoDB / Redis 等)
D) 必要 — ファイルベース (JSON / CSV / SQLite等の軽量DB)
E) おまかせ (要件に応じて推奨してほしい)
F) Other (please describe after [Answer]: tag below)

[Answer]: E

---

## Question 6
デプロイ / 実行環境は?

A) ローカル実行のみ (デプロイ不要)
B) クラウド (AWS / GCP / Azure)
C) PaaS (Vercel / Netlify / Render / Heroku 等)
D) 自社サーバー / オンプレミス
E) おまかせ
F) Other (please describe after [Answer]: tag below)

[Answer]: BまたはC

---

## Question 7: Security Extensions
セキュリティ拡張ルールをこのプロジェクトに適用しますか?

A) はい — すべてのSECURITYルールをブロッキング制約として強制適用 (本番運用するアプリケーション向けに推奨)
B) いいえ — すべてのSECURITYルールをスキップ (PoC、プロトタイプ、実験的プロジェクト向け)
X) Other (please describe after [Answer]: tag below)

[Answer]: ハッカソン向けに必要な要件は満たす。それ以外は不要。
詳細は [hackathon-overview.md](../../../hackathon/hackathon-overview.md) および [kickoff-briefing](../../../hackathon/kickoff-briefing.md) を参照。

---

## Question 8: Property-Based Testing Extension
プロパティベーステスト (PBT) ルールをこのプロジェクトに適用しますか?

A) はい — すべてのPBTルールをブロッキング制約として強制適用 (ビジネスロジック、データ変換、シリアライゼーション、状態を持つコンポーネントのあるプロジェクト向けに推奨)
B) 部分適用 — 純粋関数とシリアライゼーションラウンドトリップのみPBTルールを強制適用 (アルゴリズム複雑度が限定的なプロジェクト向け)
C) いいえ — すべてのPBTルールをスキップ (シンプルなCRUDアプリ、UIのみのプロジェクト、ビジネスロジックがほとんどない薄い統合層向け)
X) Other (please describe after [Answer]: tag below)

[Answer]: ハッカソン向けに必要な要件は満たす。それ以外は不要。
詳細は [hackathon-overview.md](../../../hackathon/hackathon-overview.md) および [kickoff-briefing](../../../hackathon/kickoff-briefing.md) を参照。
また、実行時間を緩和するための策も講じる。

---

## Question 9
何か他に伝えておきたい制約や希望はありますか? (期限、予算、参考にしたいサービス、避けたい技術 等)

A) 特になし
B) あり (Other を選択し、自由記述)
X) Other (please describe after [Answer]: tag below)

[Answer]: 曖昧な点や、暗黙の前提を置いている点は明確にして進める。

---

すべての質問に回答が完了したら「完了」「done」などとお知らせください。
