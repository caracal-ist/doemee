# 要件クラリフィケーション質問

ご回答ありがとうございます。参照ドキュメント(`docs/doemee.html`、`hackathon/hackathon-overview.md`、`hackathon/kickoff-briefing.md`)を確認し、以下の点を明確化させてください。

## 検出した曖昧さ・矛盾点

1. **Q1「Webアプリ + API + モバイル」**: 3つを同時開発するには 5/30 予選会・6/26 決勝までのタイムラインが厳しい。MVPの優先プラットフォームを明確化したい。
2. **Q3「自分専用 + 一般公開」**: 開発時は自分用、ハッカソン提出後は一般公開を想定、と理解してよいか?
3. **Q6「クラウド or PaaS」**: ハッカソン規約上、決勝では **AWS 上で動作するデモ** が必須。AWS 前提で進めてよいか?
4. **Q9 が未回答**: 制約・希望なしと解釈してよいか?

## 追加確認質問

---

## Question C1
このプロジェクトの **第一の目的** は?

A) AWS Summit Japan 2026 AI-DLC ハッカソン への提出 (5/10 書類審査 → 5/30 予選 → 6/26 決勝)
B) 個人プロジェクト / 学習目的
C) 商用リリースを目指す
X) Other (please describe after [Answer]: tag below)

[Answer]: A

---

## Question C2
**MVP の優先プラットフォーム**は? (5/30 予選会のデモで動作するもの)

A) **モバイル優先 PWA** (スマホのブラウザで動作。ネイティブ風UX。LPがモバイル風モックなので親和性高い)
B) **Web アプリ** (PCブラウザ中心。レスポンシブでモバイルも可)
C) ネイティブモバイルアプリ (iOS/Android) — 推奨しない (ハッカソン期間内には厳しい)
D) おまかせ
X) Other (please describe after [Answer]: tag below)

[Answer]: A

---

## Question C3
**認証 / アカウントモデル**は? (匿名性を保ちつつ識別する方式)

A) **完全匿名** — ブラウザのローカル識別子のみ (アカウント作成不要、デバイス間同期なし)
B) **匿名アカウント** — Cognitoでメール/パスワードのみ。ニックネーム・本名不要 (デバイス間同期可)
C) **ソーシャルログイン** — Google/Appleなど (匿名性を保ちつつOAuth)
D) おまかせ (推奨を提案)
X) Other (please describe after [Answer]: tag below)

[Answer]: C

---

## Question C4
**MVP に含めるコア機能**を選んでください (複数選択可)

A) 目標カテゴリの一覧表示・参加 (覗く / 入る)
B) 達成・未達のワンタップ記録 (こぼす)
C) グループ内のフィード表示 (匿名 #ID 形式)
D) 達成率/未達率の可視化
E) 通知・リマインド (無理しない通知)
F) AIによる優しい / 寄り添う系のメッセージ生成 (生成AI活用)
G) Pro プラン (課金) — MVPでは不要として後回し推奨
X) Other (please describe after [Answer]: tag below)

[Answer]: A,B,C,E
その他、自分用の目標管理機能もつける。
- 目標の登録、変更、削除、一覧表示
- 完了した目標のアーカイブ

---

## Question C5
**AWS サービスの利用方針**は?

A) おまかせ — サーバーレス中心 (Lambda + API Gateway + DynamoDB + Cognito + S3 + CloudFront 等) を提案
B) おまかせ — コンテナ中心 (ECS Fargate + RDS + ALB) を提案
C) 自分で選びたい (Other で詳細)
X) Other (please describe after [Answer]: tag below)

[Answer]: A

---

## Question C6
**チーム構成・役割分担**は? (ハッカソンは 2〜4名チーム必須)

A) すでにチーム編成済み (人数を Other に記入)
B) 自分1人でAIと進める (※ ただしハッカソン規約は2人以上必須なので、提出時は別途チームメイトを確保予定)
C) 未定
X) Other (please describe after [Answer]: tag below)

[Answer]: A

---

## Question C7
**Q9 の確認**: 期限・予算・参考にしたいサービス・避けたい技術 など、その他の制約や希望はありますか?

A) 特になし
B) あり (Other に記入)
X) Other (please describe after [Answer]: tag below)

[Answer]: A

---

回答が完了したら「完了」「done」などとお知らせください。
