# デザインカタログ — 1日2回ハッカソン

単一HTMLの小さなプロダクトでも「今どきで、チープに見えない」UIを作るための型と数値トークン集。
出典: モンスターラボのUI/UX記事で紹介されていたギャラリー（Collect UI、Dribbble、UI Pocket）を2026-11-29に実際に閲覧して抽出。数値は作品画像からの目視推定（目安）。方針は「Dribbble/Collect UI の型を骨格に、色数と情報量は UI Pocket（実在アプリ）並みに絞る」。

## 基本トークン

### 角丸
- カード: 20〜24px（コンセプト寄りの今風）／実用寄りにするなら 16px
- ボタン: フルピル 999px、または 12〜16px
- チップ／ピル: 999px（完全な楕円）
- 入力欄・検索バー: ピル型が今風

### 影
- 基本は「大きく・柔らかく・薄く」: ぼかし 24〜48px、広がり 0、黒 8〜16%
- 二重影が効く: 小さく濃い影 ＋ 大きく薄い影
- **色付きの影**: ブランド色を 10〜25% で落とすと一気に今風になる（CTAや主役カードに）
- ダーク基調では影の代わりに「面の明るさの差 ＋ 白10%の境界線」で立体感を出す

### 色
- 基調はニュートラル（白＋グレー、またはダーク #0C0C0C〜#121212）に絞る
- アクセントは **1色**。置く場所は「主役カード／CTA／選択中の要素」だけ
- グラデーションは面全体ではなく、ヒーローカードかCTAの **1か所** に集中（青→紫、紫→ピンク、同系色の斜め）
- 意味のある色（成功＝緑、警告＝橙、危険＝赤）は小さなピルや数字だけに使い、面積を小さく

### タイポグラフィ
- 見出し: ウェイト 700〜800、字間はやや詰める（-0.02em 前後）
- 数字（スコア・金額・残り時間）は **画面で一番大きく・一番太く**。小数部や単位は小さく薄く添える
- ラベル: 11〜12px・太字・グレーで数字の上に置く（TOTAL SCORE のような大文字ラベル風）
- 変化率は数字の横に小さなピル（緑背景＋緑文字など）で添えるのが定番
- 階層の目安: 見出し 20〜28px ／ 本文 13〜15px ／ キャプション 11〜12px

### 余白とレイアウト
- カード型レイアウトが基本。1画面は「1つの主役 ＋ 補助要素3〜4個」に絞る
- 画面端パディング 16〜24px、カード間ギャップ 16〜24px、カード内余白 20〜24px、セクション間 24〜32px

### 質感
- グラスモーフィズム: 半透明（白20〜40%）＋ backdrop-blur 12〜24px ＋ 白い境界線 ＋ 柔らかい影。背景にグラデーションを敷くと際立つ
- グラデーションメッシュ: 背景に2〜3色のぼかした円形グラデーション（radial-gradient の重ね）

## パターンカタログ（単一HTMLで再現しやすい7型）

### 1. 大きな数字のヒーローカード
主役の数字を1枚のカードで見せる。ラベル（小さく・グレー）＋大きな数字＋変化率ピル。
```css
.hero{border-radius:24px;padding:24px;background:linear-gradient(135deg,#145FB9,#7C5CFF);color:#fff}
.hero .label{font-size:11px;font-weight:700;letter-spacing:.08em;opacity:.75}
.hero .num{font-size:38px;font-weight:800;letter-spacing:-.03em;font-variant-numeric:tabular-nums}
```

### 2. ピル型チップと切り替え
カテゴリ・期間・モードの切り替えに。選択中だけアクセント色背景＋白文字。
```css
.chip{border-radius:999px;padding:6px 14px;background:rgba(20,95,185,.1);color:#145FB9;font-weight:600}
.chip.on{background:#145FB9;color:#fff}
```

### 3. クイックアクション（2×2グリッド）
丸いアイコン（48px、アクセント色10%背景）＋ラベルの4マス。
```css
.qa{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.qa .ic{width:48px;height:48px;border-radius:50%;background:rgba(20,95,185,.1)}
```

### 4. 3列のリスト行
左に丸アイコン（40〜48px）、中央にタイトル＋補足、右に数値（＋は緑、−は赤/黒）。
```css
.row{display:flex;align-items:center;gap:12px;padding:12px 4px}
```

### 5. Bentoグリッド
大小のカードをグリッドに詰める。全カードの角丸・余白・影を統一するのがコツ。
```css
.bento{display:grid;grid-template-columns:1fr 1fr;gap:16px}
.bento .wide{grid-column:span 2}
```

### 6. 色付きの影＋グラデーションCTA
```css
.cta{background:linear-gradient(135deg,#145FB9,#7C5CFF);box-shadow:0 12px 24px rgba(20,95,185,.25);border-radius:999px;color:#fff;font-weight:700}
```

### 7. グラスモーフィズムの浮動バー／カード
```css
.glass{background:rgba(255,255,255,.55);backdrop-filter:blur(16px);border:1px solid rgba(255,255,255,.6);border-radius:24px;box-shadow:0 16px 40px rgba(12,12,30,.18)}
```
ダーク基調なら `background:rgba(20,22,30,.55)` ＋ 境界は白10%。

### ゲージ／プログレスの型
- 円形リング: 太さ 8〜12px、中央に達成率の数字
- 横棒: 高さ 6〜8px、角丸、背景グレー＋アクセント色の進捗

## 使い方
- 要件定義で「どのパターンを主役にするか」を1つ決め、トークン（角丸・影・余白・タイポ）を作品全体で揃える
- 迷ったらこのカタログの型に寄せる。型から外す場合は理由（世界観の演出など）があるときだけ
- 実在アプリの現実解（色数・情報量の絞り方）は UI Pocket、トレンドの先端は Collect UI の Liquid Glass / Bento、完成度の高い型は Dribbble が参考
