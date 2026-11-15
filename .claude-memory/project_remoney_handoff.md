---
name: re-money-lab.com セッション引き継ぎ（最新＝2026-11-12 uriel-evaluation 公開）
description: 方針＝評判型（店・業者の評判）の新規を週1本＋判定で効いたやり方のリライト（2026-11-12 Satoshi決定）。最新新規=uriel-evaluation（11/12）。11/09に弱い記事8本を整理（サイトマップ59URL）。ラクーダ¥10,500は11/30に確定確認。⚠️SCは2〜3日遅れ。
type: project
originSessionId: 2026-06-07-session-66-cartier-published
modified: 2026-11-13T12:46:35.650Z
---

# re-money-lab.com 引き継ぎメモ
> 2026-11-13 週次整理で圧縮。旧全文＝`_archive/project_remoney_handoff_2026-11-13_before-compress.md`（それ以前＝`…_2026-10-30_…`／`…_2026-10-23_…`）。予定の正本は `~/.captain-rotor/SCHEDULE.tsv`。

## 🧭 現況（2026-11-12時点）
- **方針（11/12 Satoshi決定）**：評判型（店・業者の評判）の新規を週1本＋判定で効いたやり方のリライト。根拠→[project_remoney_genre_decision.md](project_remoney_genre_decision.md)（SC 90日で「店・業者」が最多。業者名×評判の型は正しく、弱い案件に流していたのが問題）
- **最新新規＝uriel-evaluation（11/12・commit 00847f2・評判型1本目）**：タイトル「評判は？口コミと現役査定員が見た注意点3つ」型（アン合意）。図解＝NotebookLM PDF→右下の白い角を塗りつぶし（1枚目は絵が欠け除外）。アイキャッチA案。SC登録リクエスト済
- **11/09 弱い記事8本の整理（c5ca225・9147be9）**：noindex4本（brand-bag-uru-souba／tag-heuer-kaitori-osusume／kikinzoku-kaitori-tokyo／souzoku-jikka-uru-mae-ni）・統合3本（rolex-uri-doki→rolex-uru-doko／ihinseiri-mitsumori-hikaku→ihinseiri-trouble／ng-actions-5→shucchou-kaitori-yobu-mae）。**記事は消さず worker.js で301＋frontmatter `mergedInto: <統合先>` で一覧・RSSから除外**（今後の統合もこの2点）。サイトマップ59URL
- **内部リンク方針（11/02 アン合意）**：noindex記事へのリンクは意図的に残す（noindex,follow）。張替は文脈に合うインデックス記事がある時だけ・関連カードの自動除外はしない。見直し＝2027-02-01
- 11/09 迷っている人向け6記事→評判記事（コメ兵4・ブランドオフ2・ラクーダ1）へ内部リンク7本。11/12 komehyo-umeda-kaitori への内部リンクを2→5本に

## ⏳ 残タスク（2026-11-13更新）
1. uriel-evaluation のA8広告掲載URL登録（ウリエル ジュエリー s00000026456014／福ちゃん金 s00000014709003）：11/12は `a8-register-url-v4.sh` が「textarea未出現」で失敗（ログインは有効）→画面の変化を調べてからやり直し→[feedback_sc_a8_automation.md](feedback_sc_a8_automation.md)
2. laquda-evaluation 再判定＝11/16（11/09は悪化。戻らなければタイトル・冒頭を調べて提案）／ラクーダ¥10,500の確定確認＝11/30
3. komehyo-evaluation・konyaku-yubiwa-uru の次手は**Satoshi判断待ち（独断で直さない）**。アン所見（11/12）＝コメ兵「安い」はタイトルでなく中身＋内部リンクで上げる
4. コメ兵梅田店へSatoshiが査定に行く（日程未定）→体験（混雑・予約・待ち時間・説明）を追記
5. a8mat共有問題（コメ兵店頭を8記事／ラクーダ素材002を3本／リクロ宅配を2本で共有＝発生記事を区別できない）→記事別素材の発行
6. 全記事の og:image が blog-placeholder-1 のまま（SNS共有のサムネが出ない）
7. `~/Library/Scripts/article-quality-check.sh` が廃止ルール（プロフィール上280px・読了時間バッジ等）で❌を出す＝スクリプト更新／`gemini-review.sh` がPARSE ERROR
8. 未コミットの `noindex: true` 保留（audio-kaitori-tokyo／koukyu-tokei-nisemono-mikiwakekata／tetsubin-mikiwakekata／tudor-kaitori-osusume ほか・8/3から）→扱い未決。ihin-kikinzoku-kyoudai-wakekata（未公開）の広告表記修正も未コミット

## 📊 リライト・変更の判定結果（**答え＝タイトルだけでは動かない。本文を直すと動く**）
| 記事 | 打った手 | 結果 |
|---|---|---|
| 毛皮 kegawa-coat-jidai-okure | 9/22 タイトル＋本文（66f8ba4） | 23.0位・1click→**10.8位・4click**（10/16） |
| 離婚 rikon-kekkonyubiwa | 10/6 タイトル＋本文＋画像（6dbb06c） | 37.0→**24.0位**。離婚系クエリの受け皿（11/7時点158表示20.7位・7click） |
| 婚約指輪 konyaku-yubiwa-uru | タイトルのみ×2→10/16本文（ef5405c） | 主KW「婚約破棄 指輪 売る」31表示8.5位→14表示10.9位＝**表示戻らず**（11/7）。AI概要が壁 |
| コメ兵 komehyo-evaluation | 10/18本文（e112854）→10/28タイトル・メタ（af654ec） | 本文で10.1→9.0位（確定）／タイトル刷新は**効果なし**（50表示9.0位→20表示10.2位・click0） |
| コメ兵梅田 komehyo-umeda-kaitori | 10/30本文＋タイトル（900be6f） | **やや改善**：主KW 7.3→6.5位・新しい検索語5つ（11/9） |
| ラクーダ laquda-evaluation | 10/30本文＋**タイトルも変更**（a6b9e7a） | **悪化・戻らず**：34表示6.1位4click→12表示8.0位（11/9）→13表示8.0位0click（11/16）。表示は10/23から先に減・順位はリライト後に6台→8台。⚠️中身は削っていない（弱み→注意点H2・実績と向く人はH3で残存）。変わったのは①タイトル頭「ラクーダ一括査定」→「ラクーダ」②「LaQuda」表記6→0回③「弱み/デメリット」の語が0。**11/16 検索結果を確認＝「ラクーダ 口コミ」は別物（せなかラクーダ・ラクーダEX・楽天の店）が混ざる＝名前があいまい**。上位の買取系＝みん評(★2.7・6件)／brand-kaitori.site・kaitori-ex（実際に売った体験）。**11/16 直しを公開（39bdf90・curl確認・SC再登録済み）**＝タイトル「ラクーダ（LaQuda）一括査定の評判は？口コミと現役査定員が見た注意点3つ」(38字)・「多め／評判は良い」全削除（アン指摘：説明文・H2-1・まとめ）・悪い口コミ／デメリット表記。⚠️みん評の総合2.73点はカテゴリ平均と同じ値で、投稿6件の星は5×1・4×4・3×1＝「★2.7で厳しめ」とは書けない→点数と星の内訳を両方書いた。判定11/30。品質チェックの❌4件（プロフィール上・読了バッジ＝廃止済みルール／rel＝「sponsored nofollow noopener」で実際は付与済み／結論BOX2個＝以前から）は今回の直しと無関係 |
| ブランドオフ brandoff-evaluation | 11/02全面書き直し（4c7151a） | 半年表示0（未クロール）→登録され11/2-11 71表示10.5位・click0。最多「ブランドオフ なぜ 安い」43表示 |
- 毛皮の肝：関連質問は「着ていいのか」なのに金額から入っていた→「着ないと傷む」H3を新設。**ファッションの良し悪しは書かない**（専門外）
- コメ兵の芯（Satoshi一次情報）：特段安いと思わない／高いのは「その会社に在庫がなく世間で人気の品」／客から他店額を聞くことはない→「金額は在庫と人気で決まる→店ごとに違う→2〜3社で比べる」。梅田は「比べられるのは売る本人だけ」
- コメ兵 公式で確認済の事実：創業79年余・年間39万件/680名・宅配3営業日以内・運送保険1箱100万・真贋鑑定なし・ファストファッション不可。梅田店＝komehyo.jp/kaitori/shop/umeda と照合済（Google口コミ「929件・4.8」は未照合）
- 🚨 **金額の盛り**：旧記事に実際の1.5〜2倍の誇張（本文と画像の焼き込み）があった。**リライト時は画像の中身もReadで確認**・相場は日付入りで更新。根拠不明の実績表・定休日等は削除
- 🤖 **AI概要が最大の壁**：AIが答え切れる問い（法律・制度）は報われない。**武器は査定現場の実数字・店員の本音**
- ⚠️ サイト全体の28日表示は縮小（9/22=5,150→10/16=3,530）・平均順位は21.2→16.0。原因（noindexかAI概要か）は未切り分け
- 新規ずらしKW（悩み系）は9/25で打ち止め：kaitoriten-satei-dake・yubiwa-hairanaku-natta・jewelry-danshari-dekinai が3本連続で需要なし。📌**新規KWは聞き取りから掘り、表示20回/28日以上の需要を先に確認**
- ❌切手は見送り（10/18）：案件最強でも1ページ目が満員。📌**高EPC＝自分が稼げる、ではない。入口の有無を先に見る**

## 💰 発生ログ（A8成果）
- **確定 ¥3,900**：コメ兵 店頭買取 `s00000018067002`｜クリック7/13→確定9/4。発生記事＝konyaku-yubiwa-uru（GA4の時刻一致）。a8mat `4B1SPX+9GJZKQ+3VEM+BX3J6` は8記事で共有
- **未確定 ¥10,500**：ラクーダ一括査定 `s00000012553003`｜クリック10/28 23:32→注文23:36・注文ID 261028872108・素材002（a8mat `…+HVFKY`）。条件＝WEB査定申込後30日以内の**買取成立**・確定率83%→**11/30確認**。発生元＝laquda-evaluation のH2-2「強み3つ」末尾ボタン「▶ ラクーダで無料査定を申し込む」（**位置・文言は変えない**）
- 🔎 **発生元の特定手順**：A8の注文時刻→GA4「ページとスクリーン」をその日1日で→Clarity録画一覧でその時刻のセッション→「詳細」で押したボタン文言
- 教訓：A8の緑「確定」は提携ステータスでなく成果／簡易レポートは今月分のみ／SCの`start_date`パラメータは効かない（既定3ヶ月）
- ⌚3社＝ラクーダ s00000012553003／コメ兵 s00000018067001／ウリエル s00000026456012。ブランドオフ宅配＝a8mat `4B1SPX+9VFTP6+56WW+5YJRM`
- ⚠️ 提携解除：7/14 オーディオ／楽器／カメラの買取屋さん、9/13 ゴミ屋敷七福神。**楽器案件を使う前に提携状態を再確認**。福ちゃん宅配＝受付停止中／ウリエル宅配ページ＝404（9月調査）

## 🛠 作業環境のメモ（ハマりどころ）
- **ビルド確認＝`~/.cache/remoney-build`**（iCloud外・node_modules入り）。`rsync --exclude node_modules,dist,.git,.env` で同期→`npm run build`。Desktop(iCloud)直下の `astro dev`/`npm run build` は固まる。プレビューは preview-*.html 方式
- **SC読取＝`~/Library/Scripts/sc-read-tab.scpt <URL>`**（常設。scratchpadは消える）
- git：`git add` は1ファイルずつ（保留中のnoindex行・astro.config.mjs を巻き込まない。巻き込み回避は `git update-index --cacheinfo`）／コミットメッセージはファイルに書いて `-F ファイル`（ヒアドキュメントのバックグラウンド実行はindex.lockを握る）／`.git/refs/heads/main 2` 等のiCloud重複で `git fetch` は失敗（pushは通る）
- **記事内に `<style>` を書かない**：goldShineSweep の上書きでA8ボタンが光らなくなった（11/02〜09に全8本から削除済）
- スマホはみ出しは修正済（1b49a2d・`.prose` を `box-sizing:border-box`）
- NotebookLM：指示は一度に全部／記事本文をソースに入れると誤りを画像化する→数字入り図解はPIL直生成（`img-rikon/make.py`）／PDFはSatoshiがドライブ保存→`drive.google.com/uc?export=download&id=…` をChromeで開く→PyMuPDFで抽出／右下の白枠は背景色で塗る／煽りの強い絵は不採用
- アイキャッチ：同じ語を2回使わない・サブ1行・「小さく右上に」系の指示はGeminiが誤解。書体ルールは明朝（コメ兵梅田はゴシックのまま）
- A8掲載URL登録は**保存されるまで再実行→一覧で確認**。監査は対象案件だけ（全件回さない）
- 重複公開事故（6/11）の再発防止：公開前に `ls src/content/blog/ | grep -E " [0-9]\.md$"`／`_redirects` はスラあり/なし両方／本番curlで確認するまで済み扱いしない

## 🔑 恒久の教訓
- 📌 **クリック0を見たら順位メトリクスをONにして「CTR問題か順位問題か」を分ける**。CTRが低いときは実SERPで上位の空気と自タイトルの温度差を見る
- 📌 **1回に1つしか変えない**（効果測定のため）。判定は変更+2週間・SC遅れ込み
- 🚨 **着手承認済みの作業は止めずに最後まで進める**（8/13〜17に「確認してください」で4日放置しCTR低下）
- 口コミは収集→厳選・記事間で重複させない／`templates/banned-phrases.md`／数字は下限=実績・上限=理論最大を混ぜない／実買取実績テーブル4列（「○万円」右寄せ）／地域量産は3本で停止／記事削除はしない（noindexは1行で戻せる）
- 画像検索流入はゼロ（8/29判定）→画像路線は保留
- 記事一覧は `ls src/content/blog/` で再生成（保持しない）

## 🌙 Night Shift／🌅 候補プール
- `captain-rotor.sh` が毎晩発火→`planner-measure.sh`（AppleScript）でプランナー実測＋H2カニバリ判定＋A8差分＋候補3本。朝に結果が無ければ `planner-measure.sh` で補完（約1分）。A8スナップショット＝`A8_PARTNERED_*.md`・差分＝`~/Library/Scripts/a8-diff.sh`。詳細→[agent_captain_rotor.md](agent_captain_rotor.md)
- 候補（評判型以外・優先度低）：専門書・大学教科書／洋酒・ウイスキー／香水（ウリエル s00000026456004）／仏壇・仏具（要再申請）／ブランド鍋／和装小物／初版本・絶版漫画／昭和レトロ鉄瓶・銅製品／「エレクトーン 処分」（AI概要なし・楽器案件は提携要確認・Satoshiの楽器一次情報は未確認）。詳細は `ASP_NEW_LEADS_*.md`／`CANDIDATES_*.md`／`research/RESEARCH_福ちゃん切手_2026-10-17_deepresearch.md`

## 📱 スマホ用 同期Gist
- Gist ID `d9748ddcd020705289cfb3f908e70aff`（https://gist.github.com/morimo335-pixel/d9748ddcd020705289cfb3f908e70aff ）
- 同期＝handoff / workflow / article_rules_master / eyecatch_format / affiliate_card_style。`~/Library/Scripts/sync-mobile-gist.sh` を記事公開後に必ず実行
