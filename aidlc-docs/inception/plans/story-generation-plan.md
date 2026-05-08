# Story Generation Plan — Doemee

> **Phase**: INCEPTION → User Stories (Part 1: Planning)
> **承認後に Part 2: Generation で stories.md / personas.md を生成します**

## 0. プラン概観

このプランは Doemee のユーザーストーリーとペルソナを生成するための実行手順を定義します。Round 1〜3 の要件分析で確定した内容 (`requirements.md` v3) を基に、Doemee 哲学を体現するストーリー集を作成します。

---

## 1. 実行ステップ (Part 2 で実行する手順、checkbox 付き)

- [x] **Step A**: ペルソナ初期定義 — 後述の Q-A1〜A2 の回答に基づき 3〜4 体のペルソナを `personas.md` に記述
- [x] **Step B**: ペルソナごとの代表的ユーザージャーニー特定 — 各ペルソナの主要シナリオを 1〜2 本ずつ抽出
- [x] **Step C**: ストーリー粒度の確定 — 後述 Q-A3 の回答に基づき、Story / Epic の使い分けを決定
- [x] **Step D**: ストーリー組織化方針の確定 — 後述 Q-A4 の回答 (機能別 / ペルソナ別 / ジャーニー別) に基づき構造を決定
- [x] **Step E**: ストーリー本体の生成 — 全 FR (FR-1〜FR-8) を網羅し、INVEST 基準に従って `stories.md` を作成
- [x] **Step F**: 受け入れ基準 (Acceptance Criteria) の付与 — 後述 Q-A5 の回答に基づき各ストーリーに AC を付与 (Given/When/Then 形式 or チェックリスト形式)
- [x] **Step G**: ペルソナ ↔ ストーリーのマッピング表を `stories.md` に追加
- [x] **Step H**: ハッカソン審査観点 (ビジネス意図、創造性とテーマ適合性) を強調したサマリセクションを `stories.md` の冒頭に配置
- [x] **Step I**: INVEST 基準のセルフチェックを実施し、結果を `stories.md` 末尾に記載
- [x] **Step J**: aidlc-state.md を更新し User Stories 完了をマーク

---

## 2. 質問 (Part 1 で回答してください)

各 `[Answer]:` タグの後にレターを記入してください。「特に意見なし → 推奨で OK」もまとめて答えていただけます。

---

### Q-A1 ペルソナの粒度

A) **3〜4 体に絞った代表ペルソナ** (推奨。ハッカソン審査資料として読みやすく、MVP 範囲の判定にも十分)
B) 5〜7 体の幅広いペルソナセット
C) 1〜2 体の最小ペルソナ (時間最優先)
X) Other (please describe after [Answer]: tag below)

[Answer]: A

---

### Q-A2 ペルソナの含めるべき軸

A) **「ストイック疲れ系」中心** で 3〜4 体 (推奨。Doemee のターゲットど真ん中、LP の声と整合)
   - 例: 早起き続かない 26 歳社会人 / 三日坊主常習 29 歳フリーランス / 読書未達常連 23 歳学生 / 家事育児で詰んだ 35 歳保護者 など
B) ペルソナの多様性を意識して、ストイック疲れ系 + 別カテゴリも含める (例: 「自分専用機能だけ使う」ユーザー、「審査員的」観察ユーザー)
C) ペルソナを最低限 (1〜2 体) に絞る
X) Other

[Answer]: A
「疲れている」も良いが、「挫折経験がある」の方が妥当。

---

### Q-A3 ストーリー粒度

A) **Epic + Story の 2 階層** (推奨。Epic = FR 単位、Story = FR の各機能単位。ハッカソン提出物として読みやすい)
B) Story のみのフラット構造 (Epic を使わない)
C) Theme + Epic + Story の 3 階層 (粒度過多、ハッカソン規模では過剰)
X) Other

[Answer]: A

---

### Q-A4 ストーリー組織化方針

A) **Feature-Based (Epic = FR 単位で機能別)** (推奨。要件書の FR と 1:1 対応で読み合わせが容易、ハッカソン審査向き)
B) User Journey-Based (体験フロー単位で組織化、例: 初回登録〜投稿〜継続)
C) Persona-Based (ペルソナごとにストーリーをまとめる)
D) Hybrid (Feature-Based を主軸に、巻末にペルソナ別マッピング表を追加) — A の発展形
X) Other

[Answer]: A

---

### Q-A5 受け入れ基準のフォーマット

A) **Given / When / Then 形式 (Gherkin 風)** (推奨。テスタビリティが高く、Construction フェーズの自動テスト記述に転用可能)
B) シンプルなチェックリスト形式 (Given/When/Then は使わず、満たすべき条件を箇条書き)
C) 両方併用 (主要ストーリーは Given/When/Then、補助ストーリーはチェックリスト)
X) Other

[Answer]: A

---

### Q-A6 ストーリー記述のスタイル・トーン

A) **公式 (Standard agile style)** "As a [persona], I want [action], so that [benefit]." (推奨。ハッカソン審査でも読みやすい)
B) **Doemee トーン (LP の柔らかい言い回し)** に揃える "わたしは [persona] で、[action] したい。なぜなら [benefit] だから。" 形式
C) ハイブリッド (公式形式で書きつつ、各ストーリー末尾に Doemee トーンの一文補足を添える)
X) Other

[Answer]: A、ただし日本語で。

---

### Q-A7 「人をダメにする」テーマの強調方法

ハッカソン審査基準「創造性とテーマ適合性」を伝えるため、ストーリー集に何を含めるか。

A) **冒頭サマリで「人をダメにする」設計指針 (要件書 §3.3) を引用 + 各 Epic にテーマとの関連注記** (推奨)
B) ストーリー本文に直接「ダメにする」表現を散りばめる (やりすぎリスク)
C) 注記なし、要件書から推測してもらう
X) Other

[Answer]: A

---

### Q-A8 MVP 範囲外ストーリーの扱い

要件書では決勝までに再評価する機能 (モデレーション、AI 寄り添いメッセージ等) があります。

A) **MVP 範囲のストーリーのみ作成し、範囲外は「将来候補」として末尾に箇条書きで列挙のみ** (推奨。スコープ最小)
B) MVP 範囲外も同等の粒度でストーリー化する (網羅性は高いが工数大)
C) MVP 範囲のみ。範囲外は一切触れない
X) Other

[Answer]: A

---

### Q-A9 ストーリー優先度マーキング

A) **MoSCoW (Must / Should / Could / Won't) でマーク** (推奨。MVP スコープ確定済の v3 を踏まえ、Must が MVP、Should/Could は決勝までの拡張候補)
B) MVP / Post-MVP の 2 値だけ
C) 優先度マーキングなし
X) Other

[Answer]: B、MustがMVP、Should/CouldがPost-MVPとすればAと同等になるだろう。

---

### Q-A10 各ストーリーへの Story Point or 規模見積

A) **見積は付けない** (推奨。ハッカソンではアジャイル見積より要件の明確さを優先)
B) T シャツサイズ (S/M/L/XL) で大雑把に
C) フィボナッチ数で Story Point
X) Other

[Answer]: A

---

完了したら「完了」「done」などとお知らせください。回答に基づき Part 2 で `stories.md` と `personas.md` を生成します。
