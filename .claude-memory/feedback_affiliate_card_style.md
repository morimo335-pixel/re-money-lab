---
name: 【確定・変更禁止】業者紹介＆A8アフィリエイトカード固定フォーマット
description: re-money-lab全記事の「業者紹介＋A8アフィリリンク」は、必ず以下のmybest風カードデザインで実装する。G-4（2026-04-29）で確立・Satoshi承認。
type: feedback
originSessionId: e56fc015-0f1e-4808-8511-01fcb9190704
---
# 【確定・変更禁止】業者紹介＆A8アフィリエイトカード固定フォーマット

## 🔴🔴🔴 2026-06-01 再発・最優先：文章の途中に青下線A8リンクを"埋め込む"の絶対禁止（Satoshi「前から言ってる」）
**事案**：記事55で「📌 まず結論だけ知りたい方へ」BOXの本文中に `<a ...>専門書の宅配買取（無料・送料無料）</a>` を青下線インラインで埋め込み→Satoshi「このリンクわかりにくい！前から言ってる！」と再激怒（5/30 記事50に続き2回目）。
**鉄則**：
- **本文の文章（`<p>`の地の文）の中にA8テキストリンクを埋め込まない。** 読者は「押せる」と気づかず離脱する。
- A8送客は必ず **①光る緑グラデCTAボタン（gold-cta-shine）か ②mybest風カード** の"明確に押せる形"だけ。
- 「まず結論だけ／早期送客BOX」等の説明枠にCTAを置きたい時も、地の文リンクではなく**枠の下にボタンを独立配置**。ただし**その直後に水色「あわせて読みたい」カードが来る配置はNG（A8直後の内部リンク隣接禁止）**＝この場合はBOXからA8を抜いて純案内文にし、送客は直後の早見表＋ボタン群に一本化する。
- 例外で許容されるインラインリンクは **mybestカード末尾の「公式サイト：〇〇」表記のみ**（緑ボタン直下で文脈上明確なため）。

## ⚡⚡⚡ 2026-05-30 絶対ルール：リンク・CTAは必ず「明るく光らせる」（暗い色は絶対NG）

**Satoshi 2026-05-30「基本的にリンクは明るくして光らせるのが絶対！！！！」確定。** A8リンク・CTAボタンを**暗い色（深緑#2E5E4E等のdark/muted）でベタ塗りするのは禁止**。必ず：
- **明るいグラデ＋`class="gold-cta-shine"`（光沢アニメ）＋強めのグロー影**にする。
- 標準＝買取査定系＝**明るいティールグラデ `linear-gradient(135deg,#1ABC9C,#16A085)`＋`box-shadow:0 4px 14px rgba(26,188,156,0.45)`**（メインmybestカードCTAと同系）。
- 別ニーズ（家ごと整理110番等）で差別化したい時は**明るいアンバーグラデ `linear-gradient(135deg,#F4A93C,#E8852C)`**等、別の"明るい"色に。暗くしない。
- **青い下線テキストリンクだけ（裸の`<a>`）でA8送客するのもNG**＝「押せる感」が無く分かりにくい（2026-05-30 記事50で指摘）。必ず光るボタン化。
- **複数の品目別リンクは横並び（`display:flex;flex-wrap:wrap;gap:10px`）**で並べる（縦積みより一覧性◎・2026-05-30確定）。
- **🔑 単品CTA（110番・専門査定など独立した1つの送客）は必ず「リベ大流3要素構成」で行く（2026-05-30 Satoshi「単品の場合 基本的にこの構成で！構成ね！！」）**：①**＼黄リボン訴求／**（#FFEB3B・赤文字「＼ 全国対応・無料 ／」等）→ ②**緑/明色グラデの光るボタン（gold-cta-shine・display:block）**→ ③**公式サイト：[業者名] の青リンク**。福ちゃんmybestカード末尾CTAと完全同型。ボタン単体だけ置くのはNG（「何のCTAか分からない」）＝枠＋一言説明も添える。
- 横並び品目ボタン群（複数選択肢のクイックメニュー）はこの3要素フル構成の例外＝明るい光るボタンを並べるだけでOK。

## 🚨🚨🚨 2026-05-23 Satoshi激怒「このフォーマット覚えて！！今すぐ直す！！」確定テンプレート（最重要・全記事必須）

**事案：** 記事43で独自設計（mybest風table付きヘッダー「🌟 多品目同時査定No.1」「🌟 親の終活｜業界人イチオシ」等）を使い、Satoshi激怒。記事42スクショで「これが正規フォーマット」と明示指示。**全A8カード（上ミニ・中フル・下フル・110番すべて）この完全テンプレートを使う・改変禁止**。

### 🔒 福ちゃん総合出張買取 完全コピペテンプレ

```html
<div style="border:2px solid #1E3A5F;border-radius:10px;overflow:hidden;margin:24px 0;box-shadow:0 4px 12px rgba(30,58,95,0.15);">
<div style="background:linear-gradient(135deg,#1E3A5F,#2A4A75);color:#fff;padding:14px 20px;font-weight:bold;font-size:1.1em;">🏆 業界人イチオシ：福ちゃん総合出張買取</div>
<div style="padding:20px;">
<p style="margin:0 0 12px 0;">遺品14品目に対応する総合査定。腕時計・ブランド・骨董・着物・毛皮・貴金属・酒類まで一度に査定可能。<strong>「捨てる以外の選択肢を選んだ」という納得感</strong>が得られる業者です。</p>
<ul style="margin:0 0 16px 0;padding-left:1.5em;">
<li>査定料・出張費・キャンセル料すべて無料</li>
<li>古物商許可保有・全国対応・LINE査定可</li>
<li>クーリングオフ8日適用・押し買い行為ゼロ</li>
</ul>
<div style="text-align:center;margin:18px 0 0 0;">
<span style="display:inline-block;background:#FFEB3B;color:#E74C3C;font-weight:bold;font-size:0.95em;padding:5px 22px;border-radius:3px;letter-spacing:0.03em;box-shadow:0 2px 4px rgba(0,0,0,0.08);">＼ 女性査定員 指名OK ／</span>
</div>
<a href="https://px.a8.net/svt/ejp?a8mat=4B1SPX+AZBV8A+35HU+2N9KIA" rel="sponsored nofollow" target="_blank" class="gold-cta-shine" style="display:block;background:linear-gradient(135deg,#1ABC9C,#16A085);color:#fff;text-align:center;padding:16px;border-radius:8px;text-decoration:none;font-weight:bold;font-size:1.05em;margin-top:10px;box-shadow:0 4px 14px rgba(26,188,156,0.42);">▶ まずは無料で価値だけ聞いてみる</a>
<p style="text-align:center;font-size:0.82em;color:#888;margin:8px 0 0 0;">公式サイト：<a href="https://px.a8.net/svt/ejp?a8mat=4B1SPX+AZBV8A+35HU+2N9KIA" rel="sponsored nofollow" target="_blank" style="color:#1565C0;text-decoration:underline;">fuku-chan.jp</a></p>
<img class="a8-pixel" border="0" width="1" height="1" src="https://www12.a8.net/0.gif?a8mat=4B1SPX+AZBV8A+35HU+2N9KIA" alt="">
</div>
</div>
```

### 🔒 遺品整理110番 完全コピペテンプレ

```html
<div style="border:2px solid #1E3A5F;border-radius:10px;overflow:hidden;margin:24px 0;box-shadow:0 4px 12px rgba(30,58,95,0.15);">
<div style="background:linear-gradient(135deg,#1E3A5F,#2A4A75);color:#fff;padding:14px 20px;font-weight:bold;font-size:1.1em;">🏆 自力で限界を感じた時：遺品整理110番</div>
<div style="padding:20px;">
<p style="margin:0 0 12px 0;">遺品整理を全国対応の複数業者から一括見積り。買取と処分を同時に依頼でき、許可証を持つ業者だけが登録されているので<strong>選定の手間が省けます</strong>。</p>
<ul style="margin:0 0 16px 0;padding-left:1.5em;">
<li>無料見積り・全国24時間対応</li>
<li>一般廃棄物許可・古物商許可保有業者のみ登録</li>
<li>買取と処分をまとめて依頼OK</li>
</ul>
<div style="text-align:center;margin:18px 0 0 0;">
<span style="display:inline-block;background:#FFEB3B;color:#E74C3C;font-weight:bold;font-size:0.95em;padding:5px 22px;border-radius:3px;letter-spacing:0.03em;box-shadow:0 2px 4px rgba(0,0,0,0.08);">＼ 全国24時間 無料対応 ／</span>
</div>
<a href="https://px.a8.net/svt/ejp?a8mat=4B1SPX+9HQUSA+39GM+5MFLEA" rel="sponsored nofollow" target="_blank" class="gold-cta-shine" style="display:block;background:linear-gradient(135deg,#1ABC9C,#16A085);color:#fff;text-align:center;padding:16px;border-radius:8px;text-decoration:none;font-weight:bold;font-size:1.05em;margin-top:10px;box-shadow:0 4px 14px rgba(26,188,156,0.42);">▶ 無料で一括見積もりを取る</a>
<p style="text-align:center;font-size:0.82em;color:#888;margin:8px 0 0 0;">公式サイト：<a href="https://px.a8.net/svt/ejp?a8mat=4B1SPX+9HQUSA+39GM+5MFLEA" rel="sponsored nofollow" target="_blank" style="color:#1565C0;text-decoration:underline;">遺品整理110番</a></p>
<img class="a8-pixel" border="0" width="1" height="1" src="https://www16.a8.net/0.gif?a8mat=4B1SPX+9HQUSA+39GM+5MFLEA" alt="">
</div>
</div>
```

### 🚫 禁止パターン（記事43で使ってSatoshi激怒した独自設計）
- ❌ mybest風table（対応品目／出張エリア／手数料／女性査定員／公式実績の5行table）→ 廃止・正規ulに統一
- ❌ ヘッダー「🌟 多品目同時査定No.1｜...」「🌟 親の終活｜業界人イチオシ｜...」等の独自冠詞 → 「🏆 業界人イチオシ：」or「🏆 自力で限界を感じた時：」のみ
- ❌ CTAボタン文言「▶ 福ちゃんで無料査定を申し込む」「▶ 公式サイトで無料査定を申し込む」 → **「▶ まずは無料で価値だけ聞いてみる」**で完全統一（福ちゃん全配置）
- ❌ ボタンpadding 18px / font-size 1.15em の独自巨大化 → padding 16px / font-size 1.05em で統一
- ❌ box-shadow rgba(30,58,95,0.18) 0 6px 14px の濃すぎ → rgba(30,58,95,0.15) 0 4px 12px

### 📋 ボタン文言とアクション動詞（正規版）
- 福ちゃん総合：**▶ まずは無料で価値だけ聞いてみる**
- 遺品整理110番：**▶ 無料で一括見積もりを取る**

### 📋 黄リボン訴求（業者ごと固定）
- 福ちゃん：「＼ 女性査定員 指名OK ／」
- 遺品整理110番：「＼ 全国24時間 無料対応 ／」

### 📋 公式サイト表示テキスト
- 福ちゃん：fuku-chan.jp
- 遺品整理110番：遺品整理110番

---

## 🔒 確定情報

**Satoshi 2026-04-29 確定**：「これもいい感じやから、次からよろしく！！！」と承認。

→ **以後、全記事の業者紹介＋A8アフィリリンクは必ずこのカード形式で実装**。
→ 「パターン①：〜」のような無機質な番号見出しは禁止。
→ 点線囲み・地味なテキストリンクのみのCTAは禁止。

---

## 🆕🆕🆕 2026-05-21 追加確定：リベ大流CTA 3要素構成（明日以降全記事の標準）

**Why:** 2026-05-21、記事41毛皮集客でリベ大流CTA 3要素（黄リボン訴求＋緑ボタン＋公式サイトリンク）をSatoshi承認。「明日からこれもOK」明示指示。

**How to apply:** 全記事のA8 CTAボタンは下記3要素構成で統一。mybest風フルカード（H2-3等の主役配置）の内側CTAボタンも同仕様。

### 🔒 3要素構成（HTMLコピペテンプレ）

```html
<!-- ① 黄リボン訴求（業者の差別化ポイント） -->
<div style="text-align:center;margin:18px 0 0 0;">
<span style="display:inline-block;background:#FFEB3B;color:#E74C3C;font-weight:bold;font-size:0.95em;padding:5px 22px;border-radius:3px;letter-spacing:0.03em;box-shadow:0 2px 4px rgba(0,0,0,0.08);">＼ [業者の差別化訴求] ／</span>
</div>

<!-- ② 緑ボタン（ハードル低い文言） -->
<a href="[A8リンク]" rel="sponsored nofollow" target="_blank" class="gold-cta-shine" style="display:block;background:linear-gradient(135deg,#1ABC9C,#16A085);color:#fff;text-align:center;padding:16px;border-radius:8px;text-decoration:none;font-weight:bold;font-size:1.05em;margin-top:10px;box-shadow:0 4px 14px rgba(26,188,156,0.42);">▶ [ハードル低い文言]</a>

<!-- ③ 公式サイトURLリンク（A8経由・透明性UP） -->
<p style="text-align:center;font-size:0.82em;color:#888;margin:8px 0 0 0;">公式サイト：<a href="[A8リンク]" rel="sponsored nofollow" target="_blank" style="color:#1565C0;text-decoration:underline;">[業者ドメイン]</a></p>
```

### 🎯 ①黄リボン訴求文の選び方
**業者の差別化ポイントを1つだけ短く**（10字以内推奨）：
- ✅ 良い例：「女性査定員 指名OK」（押し買い対策との整合）「累計買取600万点」「査定後キャンセルOK」「他社で値段つかなくてもOK」
- ❌ NG：「査定料0円」（他社も同じ）「業界最高水準」（具体性なし）「クリックして」（売り込み臭）

### 🎯 ②緑ボタン文言の選び方
**ハードル下げ・売却決断不要感**を出す（個別のPR表記は不要・記事末の広告表記1箇所＋rel="sponsored nofollow"で代替・feedback_a8_link_rules.md ③）：
- ✅ 良い例：「▶ まずは無料で価値だけ聞いてみる」「▶ 試しに査定してもらう」「▶ 相場をチェックする」
- ❌ NG：「▶ 今すぐ申し込む」（強すぎ）「▶ 公式サイトはこちら（PR）」（PR個別表記不要）

### 🎯 ③公式サイトURL
**業者の公式ドメインを明示**（透明性・E-E-A-T強化）：
- 福ちゃん：fuku-chan.info
- バイセル：buysell-kaitori.com
- コメ兵：komehyo.jp
- 七福：shichifuku.tokyo
- 等

### 📐 色仕様（変更禁止）
- 緑グラデ：`linear-gradient(135deg,#1ABC9C,#16A085)` 上品な明るめエメラルド
- 黄リボン：`background:#FFEB3B; color:#E74C3C` 黄背景＋赤文字
- 公式サイトリンク色：`#1565C0` リンクブルー＋下線
- box-shadow：`0 4px 14px rgba(26,188,156,0.42)` 緑光発光感
- `gold-cta-shine` クラス付与（光るアニメ）必須

### 🔗 関連メモリ
- `feedback_a8_link_rules.md` ③：PR個別表記廃止ルール
- `feedback_internal_link_card_style.md` 水色内部リンクカード（並列運用）


---

## 🗄 旧テンプレ参照（5/3再確定版・5/11 shineアニメ・4ブロック構造等）

撤回済みだが万一の参照用に `~/Desktop/ClaudeCode作業/memory_archive/_archive_affiliate_card_style_old_templates.md` に退避。**現行運用は本ファイル上部の5/23確定テンプレ＋5/21 CTA 3要素のみ**。

---

## 🎯 2026-07-27 確定：CTAは「本文の3割地点より前」に必ず1本（Clarity実測が根拠）
**Microsoft Clarity実測（導入3日・14セッション）でサイト平均スクロール深度＝28.55%。** 読者は記事の上から約3割で離脱している。
- 計測したら**78記事中50記事（64%）で最初のCTAが40%地点より後ろ**、6記事はCTAゼロ。＝アフィリボタンが物理的に読まれていなかった（本屋でレジを倉庫の前に置いてる状態）。
- **恒久ルール：全記事、リード文末（📖この記事で分かる事BOXの直後・最初のH2の直前）にミニCTAを1本置く。** 雛形＝`rolex-uru-doko.md` の「リード内ミニCTA」ブロック（※アフィリエイト広告を含みます＋一言＋ボタン＋A8の0.gif計測タグ）。
- **A8の0.gifはa8matごとにホストが違う**（www10/www13/www18…）。記事内の既存CTAが使っている0.gif行をそのままコピーする＝新規に組み立てない。
- ⚠️[A8バナーと「あわせて読みたい」隣接禁止](feedback_article_rules_master.md)は最優先。挿入位置が内部リンクカードの直後になる場合は位置をずらす。
- CTA文言・導入の一言は**記事ごとに必ず変える**（[[banned-phrases]]と同じ理由＝記事間コピペはテンプレ臭のもと）。
- **実施済（2026-07-27）＝SC表示数トップ20のうち19本＋rolex＝計20記事。** 残り**31本が未実施**（40%より後ろのまま）。
- ⚠️**CTAゼロで挿入できない6本**＝brand-fuku-takaku-uru-kotsu／kimono-kaitori-koukai／ng-actions-5／raise-appraisal／sell-unwanted-items／takuhai-kaitori-trouble。**既存a8matが無いので流用できない＝どの案件を貼るかの判断が要る**（記事内容との整合＋[A8規約6項目](feedback_a8_link_rules.md)チェックを通してから）。
- 挿入位置が28%前後になった記事（komehyo-evaluation 28%／kegawa-coat-sutsuru-mae-ni 24%／haha-no-kimono-shobun 24%／panerai 24%）は**リードが長すぎる**のが原因。本文リライト時にリード自体を圧縮する。

## 🧹 2026-07-27 完了：禁止フレーズ全記事一掃（130箇所→0）
`templates/banned-phrases.md` の全フレーズを78記事からgrep→**130箇所を1件ずつ別表現に書き換え完了**（「見てきました/見てきた」系104・「いちばん失敗が少ない第一歩」8・「捨てるのが一番の損」他）。
- **語尾だけ変える逃げは使っていない**＝文の構造ごと変更（「〜が現場では後を絶ちません」「〜に何百件と居合わせました」「〜を担当しました」等、記事ごとに別の型）。
- 筆者プロフィール定型文の「〜を見てきた」も品目別に個別表現へ（例：ピアノ＝「多くのピアノを担当」）。
- これで[[feedback_freeze_and_cohort_rules]]の8/1バックログ「既存76記事の禁止フレーズ一掃」は**消化済み**。
