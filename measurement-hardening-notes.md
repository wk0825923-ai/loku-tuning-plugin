# 計測堅牢化ノート（目付 巡回学習ループからの還流）

Loku Tuningの**計測土台**（法規制以外）の堅牢化材料。
出所＝目付(metsuke)の巡回。エージェント定義=`~/.claude/agents/metsuke.md`、蓄積ノート=`~/.claude/measure-notebook/`。

**書式**：現象 → 根拠URL（S/A） → loku-attn.js（＝index.html内tick()相当の本番計測SDK）/ app.mjs collectへの対策案 → 検証方法 → 優先度。
**鉄則**：目付はここに設計材料を書くまで。**コード実装・QA・コミットはメインターミナルの領分。ここのコードは触っていない。**

---

## 現物の現在地（2026-07-13 目付が確認した事実）

- `index.html` の `tick()` は **200ms間隔の `setTimeout` ループでクライアント側engagementを計算するデモ**。4ゲート（可視・非アイドル25s・低速スクロール・中央ゾーン）で滞在秒を積む方式。
- **決定的な穴：離脱時の送信機構が一切ない。** `sendBeacon` も `pagehide` も `visibilitychange`フラッシュも未実装。可視性は `focus`/`blur` と `document.visibilityState` を計測ゲートに使うのみで、**「データを飛ばす」処理が無い**。デモだから成立しているが、本番SDK(loku-attn.js)化する際はここが最優先の設計対象。
- `app.mjs` の `/api/attn/collect` は `anon_id` キーで session/box_stats をupsert。ただし **`sess.active_sec = d.active_sec`（上書き代入）** ＝後から届いたバッチの値で単純上書き。engagementは `Math.min(100,Math.max(0,eng))` でクランプ済み・型防御あり（ここは堅い）。

---

## 種一覧（優先度つき）

### 【P0】離脱時フラッシュを visibilitychange(hidden)＋pagehide の二段で実装する
- **現象**：本番loku-attn.jsが離脱直前にデータを送らないと、滞在・視線が「途中まで」で欠落する。特にモバイル／LINE内ブラウザでは `beforeunload`/`unload` はほぼ発火しない（例えると：お客さんが店を出る瞬間に「今日どこを見たか」を書き留めるはずが、出口に誰も立っていない状態）。
- **根拠URL（S/A）**：
  - MDN `Navigator.sendBeacon`（S）：「最も確実なのは `visibilitychange` で送ること。未対応ブラウザ用に `pagehide` をフォールバックにする。`unload`/`beforeunload` は extremely unreliable」 https://developer.mozilla.org/en-US/docs/Web/API/Navigator/sendBeacon
  - Speedkit ベンチ（A・5,200万PV実測）：`visibilitychange`＋`pagehide` の併用で **91%到達**。`beforeunload` はモバイルで壊滅 https://www.speedkit.com/blog/unload-beacon-reliability-benchmarking-strategies-for-minimal-data-loss
- **対策案**：
  - loku-attn.js に `document.addEventListener('visibilitychange', ()=>{ if(document.visibilityState==='hidden') flush(); })` と `window.addEventListener('pagehide', flush)` を追加。`flush()` は現在のsession要約＋box_statsを `navigator.sendBeacon('/api/attn/collect', blob)` で送る。
  - `flush()` は冪等に（同一 `anon_id` で複数回来る前提）。→ app.mjs側の受け口修正（下記P1）とセットで効く。
- **検証方法**：モバイルSafari実機／LINEアプリ内でLPを開き、途中でホームに戻る・タブ切替・アプリ切替 → collectが届くか、`active_sec`が途中値で保存されるかをapp.mjsのstore/監査ログで確認（E2E＝メインターミナル領分）。

### 【P1】collect受け口を「上書き」から「単調増加マージ」に変える
- **現象**：`sess.active_sec = d.active_sec` は上書き。P0で複数回flushすると、後から届いた小さい値（例：バックグラウンド復帰直後の途中スナップショット）が大きい値を**巻き戻す**恐れ。box_statsのactive_view/engagementも同様に上書き。
- **根拠URL（構造的根拠）**：P0の「離脱時＋復帰時に複数バッチが飛ぶ」前提から必然。MDN同上（複数回送信が正常運用）。
- **対策案**：
  - `sess.active_sec = Math.max(sess.active_sec||0, Number(d.active_sec)||0)`（単調増加）。
  - box_stats も `active_view`/`engagement`/`revisits` を `Math.max(既存, 新値)` でマージ。※engagementは既にクランプ済みなのでmax取りだけ追加。
  - あるいはSDK側に単調増加を保証させ、サーバは「最終値優先＋降下拒否」に。設計判断はDaiyaに委ねる。
- **検証方法**：collectを `active_sec:40` → `active_sec:12` の順で叩き、保存値が40のままか確認（app.mjs単体テスト）。

### 【P2】bot/クローラを collect 受け口で除外する（UA＋挙動ベース）
- **現象**：botが混ざると滞在時間・離脱因果・タグ発火が全部歪む。GA4は既定でIAB/ABC International Spiders & Bots List＋Google独自データで自動除外しているが、**素直にUAを名乗るbotしか捕まらない**（Puppeteer/Playwright等のヘッドレスは人間と同じにカウントされる）。自前計測(loku-attn.js)は現状ノーガード。
- **根拠URL（S/A）**：
  - Google Analytics ヘルプ「Known bot-traffic exclusion」（S）：IABリスト＋Google研究で自動除外 https://support.google.com/analytics/answer/9888366
  - 各解説（B→Aへ辿り済）：IABリストはヘッドレスブラウザ・AI学習botを取りこぼす
- **対策案**：
  - 第一段（安価・確実）：app.mjs collectで `User-Agent` を見て既知botパターン（bot/crawler/spider/headless/puppeteer/playwright等）を弾く軽量フィルタ。IAB相当の最小リストを内蔵。
  - 第二段（挙動）：loku-attn.js側で「スクロール0・マウス/タッチ0・全box一瞬でin」など人間離れした挙動をフラグ化し、collectに `suspect_bot:true` を付ける → app.mjsで隔離集計（本番数字から除外・監査には残す）。
  - デモ層では「除外した件数」を店主向けに見せると信頼になる（GA4は黙って消すだけ）。
- **検証方法**：既知botUAでcollectを叩き弾かれるか／`suspect_bot`付きが本番集計から外れ監査には残るかをテスト。

### 【P3】anon_idの寿命前提を「7日で失効しうる」に置き換える（ITP対策）
- **現象**：iOS Safari(ITP)は **script-writable storage（localStorage/sessionStorage/JS書き込みcookie/IndexedDB等）を、そのサイトへの最終インタラクションから7日で全削除**。loku-attn.jsがlocalStorageに `anon_id` を置くと、7日空けた再訪は**別人**扱い＝journeyが切れ、再訪タグ・「検討期間」の因果が狂う。CNAMEクロークだと1st party cookieも7日枠に落ちる。
- **根拠URL（S/A）**：
  - Didomi「Apple adds a 7-Day Cap on All Script-Writable Storage」（A・元はWebKit公式ポスト）：localStorage含む全script-writable storageが7日で削除 https://support.didomi.io/apple-adds-a-7-day-cap-on-all-script-writable-storage
  - cookiestatus.com Safari現況（A・追跡専門）https://www.cookiestatus.com/safari/
- **対策案**：
  - 設計前提を「anon_idは長くて7日で消える揮発ID」と明記。**再訪の主軸はanon_id持続に依存させず、LINE友だち結合(merge)後の `friend_id` を恒久キーにする**（現行app.mjsのidentity Mapは既にこの思想＝正しい）。
  - loku-attn.js：anon_id新規発行時に発行日を持たせ、7日超は「新セッション・別anon」と割り切る。無理な持続延命（CNAMEクローク等）は法規制リスクもあり非推奨→**見廻りへ申し送り**。
  - 店主向け数字では「初回来訪」と「7日以内の再訪」を区別して表示、それ以上前の再訪は結合後のfriend_id基準に。
- **検証方法**：現行仕様の再確認（ITPは頻繁に更新）を次回巡回で。実装はfriend_id恒久化の設計レビュー（メインターミナル）。

## 実装照合（2026-07-13・メインターミナルが落とし込み済み）

| 種 | 実装状況 |
|---|---|
| **P0 離脱時フラッシュ** | ✅ `index.html` SDK雛形に実装（visibilitychange(hidden)主＋pagehideフォールバック・sendBeacon・800ms間引き・`FLUSH_ENDPOINT`は本番で設定＝デモはnull）。**実機検証（LINE内/モバイルSafari）は1スタジオ目の本番化時**＝watchlist「LINE内WKWebViewライフサイクル」の白待ちと同期 |
| **P1 単調増加マージ** | ✅ `app.mjs` collect：`active_sec`/box_statsの`active_view`/`engagement`/`revisits`全てmaxマージ。QA群36（因果診断への波及なしまで検証） |
| **P2 bot除外** | ✅ 二段実装：UA入口除外（`BOT_UA_RE`・Googlebot型の前方連結UAも捕捉）＋`suspect_bot`挙動フラグ（タグ発火なし・実名導線に乗せない隔離）。**黙って消さず`GET /api/attn/bot-report`で件数可視化**（種の「店主への信頼」提案を採用）。QA群37 |
| **P3 anon_id 7日揮発** | ✅ `index.html` SDK雛形：`getAnonId()`がTTL7日で発行日管理・超過は別anon割り切り。恒久キー=friend_id（既存identity設計のまま）。CNAMEクローク延命は不採用（見廻り申し送りどおり） |
| **参考 広告ブロッカー** | ✅ ノーアクション（種の判断どおり） |

QA: `node test.mjs 50` → **pass=33,800 / fail=0**・セクションF（群36–38）新設・A〜Eは前回と完全一致＝既存無影響。詳細は `qa-report.html` 実行履歴#11。

---

### 【参考・低優先】広告ブロッカーは主戦場（LINE内ブラウザ）では影響小＝現行のまま可
- **現象**：懸念していた「広告ブロッカーによる計測スクリプト遮断」は、主戦場のLINEアプリ内ブラウザ（WKWebView）では**コンテンツブロッカー拡張が効かない**ため、実質的に無視できる。SafariのSFSafariViewController経由だと効くが、LINEは自前WKWebViewが主。
- **根拠URL（S/A）**：Apple Developer / 技術解説（A）：Content Blocker拡張はSafari本体・SFSafariViewControllerでのみ機能。WKWebViewには適用されない https://developer.apple.com/documentation/safariservices/creating-a-content-blocker
- **対策案**：現状ノーアクションでよい。ただし外部トラフィック（純Safari直踏み）向けには、計測ドメインを1st party相当に寄せると遮断リストに載りにくい（P3のCNAMEとは別問題・法規制は見廻り確認）。
- **検証方法**：次回巡回で日本モバイルの遮断率実測レポートを継続捜索（現状S/Aの数字は未取得＝watchlist継続）。
- **更新（2026-07-14・目付第3回）**：日本モバイル限定の公開実数は**存在しない**ことを確定（全体21%＝Insider Intelligence／GWI「利用率20%未満の3か国」が最新到達点）。本項目はwatchlistをクローズ・優先度を下げる。主戦場LINE内WKWebViewでは影響小の結論は不変。

- **【2026-08-10 追記＝第24回巡回・持ち越し宿題を決着／新種P番号は起こさない・この参考節への追加観点＝“維持すべき現行の良い設計”のガード】ファーストパーティ耐性という“第2レイヤー”を確定＝広告ブロッカーの影響は主戦場で三重に減衰**：
  - **現象①（ドメイン照合が土台）**：EasyList/EasyPrivacy は `google-analytics.com`／`googletagmanager.com`／`connect.facebook.net` 等の**既知トラッカーの“ドメイン／URLパターン”を列挙してページ描画前にキャンセル**する仕組み（EasyList公式リポジトリ＝S一次）。＝**弾く対象は“識別できる第三者ドメイン”**。
  - **現象②（ファーストパーティは網外・公式が裏書き）**：Plausible公式Docs＝素の（第三者）設定で取りこぼしは「audienceにより概ね**5〜25%**」、自ドメイン経由（＝ファーストパーティ）にすると「**自サイトからの要求と見分けがつかず大半のブロッカーを回避**」。Umami公式も同型（自ドメインでプロキシしスクリプト名/場所を隠す）。＝**2大OSS計測がS一次で“ファーストパーティ配信が広告ブロッカー対策の本丸”と明記**。
  - **現物との突き合わせ**：Lokuの計測は `index.html` の**インライン `<script>`（本番は同一オリジン配信の loku-attn.js）＋送信先は同一オリジンの `FLUSH_ENDPOINT='/api/attn/collect'`**（現物 464・469-473行）＝**外部トラッカードメインを一切呼ばない＝EasyListのドメイン照合に構造的に非該当**。つまり**Plausible/Umamiが“プロキシ対策後”に到達する状態を最初から満たしている**＝公式の「素で5〜25%取りこぼし」の天井は**サードパーティ前提でありLokuには当たらない**。上の対策案（線79「1st party相当に寄せる」）は**既に達成済み**と確定＝第18回以来の持ち越し宿題を「率でなく3層減衰の構造結論」で決着（①ドメイン網外②ファーストパーティで大半回避③WKWebView無効＋日本21%）。
  - **根拠URL（S/A）**：EasyList公式リポジトリ（フィルタ構文＝ドメイン/URL/要素ルール・S一次） https://github.com/easylist/easylist ／ Plausible公式Docs「Bypass adblockers with a proxy」 https://plausible.io/docs/proxy/introduction ・「Do ad blockers block Plausible?」 https://plausible.io/blog/do-ad-blockers-block-plausible-analytics ／ Umami公式Docs「Bypass ad blockers」 https://docs.umami.is/docs/bypass-ad-blockers ／ 補強：cometly https://www.cometly.com/post/ad-blockers-affecting-tracking （A/B→traced）。
  - **残る唯一の穴＝“パス／ペイロード形状／挙動”での照合**：ブロッカーはドメインだけでなく**リクエストの“パス”やスクリプトの“中身”（見覚えのあるエンドポイント形・グローバル名）**でも弾け、さらに**ヒューリスティック検知**が最前線（cometly＝A/B→traced）。＝`/api/attn/collect` は今は網外だが、EasyListは**4人の有志＋フォーラムのcommunity運営でルール追加が予測しづらい**（digiday/EasyList公式）＝将来リスト化されれば刺さりうる。
  - **対策案＝“維持すべき現行設計”のガード観点（コードは触らない・採否と実装はDaiya／メイン領分・新種P番号は起こさない）**：(a) 本番の loku-attn.js は**必ず自オリジン配信を維持**しサードパーティCDNから配らない（＝ドメイン網外の維持）。(b) collectの**パス名とペイロードのキー名を“いかにもトラッカー”な形**（`/track`・`/collect?tid=`・`ga`/`pixel`/`gtag` 等）に寄せない（現状 `/api/attn/collect`＋`anon_id`/`box_key` は比較的無難だが“attn/collect”は目立つ語＝将来フィルタ化の監視対象）。(c) **“自店のcollectパスがフィルタリストに載っていないか”を常時監視**の対象に置く。※**CNAMEクローク等の無理な延命はしない（法規制は見廻り確認・線79のCNAMEとは別問題）**。
  - **検証方法**：本番のLoku実データで「特定ブラウザ/UAの客だけ来訪が薄い」偏りが出たら**パス/形状のフィルタ化を疑う**切り分け（メイン領分）。日本全体21%（GWI/WARC・B→traced＝2026再確認）はモバイル限定の精密値が取れずとも**①②③で結論（影響小）が率の高低に依存しない**ため、精密化の優先度は下げてよい＝広告ブロッカーwatchlistは実質クローズ・パスのフィルタ化を常時監視へ移行。
  - **優先度**：低（現状ノーアクションでよい＝“既に本丸を満たしている”を確定できたのが今回の収穫）。ただし(a)(b)(c)は**新種を起こさず“維持すべき現行の良い設計”として記録**＝将来の本番実装で崩さないためのガード観点。

- **【2027-01-01 追記＝第142回巡回・新種P番号は起こさない・この参考節(b)(c)への“証拠格上げ”追加観点／コード無変更・採否と実装はDaiya／メイン領分】“第一者パス遮断”への対策が大手OSS計測で実装出荷された＝(b)(c)の監視が「将来リスク」から「現在進行形」へ**：
  - **現象（clean-A raw 直読）**：posthog-js が `obscurePath` を `v1.469.0`（inline 日付 2026-12-31・PR #6412）で出荷。CHANGELOG 逐語＝「Add `obscurePath` for reverse proxies that decode randomized request paths.」＝**計測データの送信先パスを毎回ちがう綴りにランダム化し、受け口の逆プロキシがそれを元のパスへ復号して受け取る**機構（PostHog Docs の `rewriteRequestPath`＝逆プロキシのパス書き換えの親戚）。背景（B→traced）＝広告ブロッカーが**自前ドメイン上のエンドポイントの“URLパターン”まで弾き始めた**報（複数ベンダー・2026）＝「自ドメインに寄せれば網外」だった逃げ場がパス層で追われ始めた。
  - **既存(b)(c)との関係＝重複でなく証拠格上げ**：線89(b)「collect のパス名を“いかにもトラッカー”な形に寄せない」・(c)「自店の collect パスがフィルタリストに載っていないか常時監視」は 2026-08-10（第24回）に**“将来リスクとして”新種を起こさず門番**した象限。本日は、その将来リスクに対し**大手 OSS 計測が“パス中立化/ランダム化＋逆プロキシ復号”という対策を実装出荷した**＝(b)(c)が守ろうとしていた脅威が、ベンダーが対策を出荷するほど現実化した段＝**既存(b)(c)の証拠格上げ（未埋めだった“実在する対策の型”の在庫を1つ積んだ）**。
  - **現物との突き合わせ**：Loku は同一オリジン＋インライン配信でドメイン網外（P24 現物 464 行 `FLUSH_ENDPOINT='/api/attn/collect'`）＝依然ドメイン照合に非該当。ただし `attn/collect` という**固定で・意味の読める綴り**の一点は、戦線がパス層へ降りた分だけ(b)(c)監視の優先度を一段上げる注記。**主戦場 LINE 内 WKWebView はコンテンツブロッカー無効ゆえ影響小の結論は不変**（純 Safari 直踏みの外部トラフィック向けの備え）。
  - **根拠URL（A／B→traced）**：posthog-js `packages/browser/CHANGELOG.md`（`v1.469.0`・#6412・2026-12-31・clean-A raw 直読） https://raw.githubusercontent.com/PostHog/posthog-js/main/packages/browser/CHANGELOG.md ／ PostHog Docs「Deploy a reverse proxy」`rewriteRequestPath`（A→traced） https://posthog.com/docs/advanced/proxy ／ 背景（第一者パス遮断が始まった・B→traced）：Plausible「Do ad blockers block Plausible?」 https://plausible.io/blog/do-ad-blockers-block-plausible-analytics ／ getsleek「AdBlocker Impact on Web Analytics: Real Numbers from 2026」 https://getsleek.io/blog/adblocker-impact-on-analytics
  - **対策案（新種を起こさない・(b)(c)の延長）**：将来 collect パスのフィルタ化が主戦場に降りた場合に限り、**パス名の中立化 or obscurePath 方式（ランダム化パス＋逆プロキシ復号）**を“実在する対策の型”として Daiya に提示できる状態を維持。今は実装不要＝監視対象に置くのみ。
  - **検証方法**：本番 Loku 実データで「広告ブロッカー率の高いブラウザ/UA の客だけ来訪・collect が薄い」偏りが出たらパス/形状のフィルタ化を疑う切り分け（メイン領分・数字は目付が作らない）。
  - **優先度**：低（現状ノーアクション不変）。本追記は(b)(c)の証拠格上げと“対策の型”在庫化が目的。

---

## 追加の種（2026-07-14・目付第3回巡回からの還流）

**前提**：以下は上の「実装照合」表（P0-P3・実装済み）とは**重複しない新規/更新**。P5は新規の実装検討種、AFP補遺はP3の前提更新（追加実装は不要な想定だが記録）。

### 【P5】広告→LP起源の紐付けを「クリックID非依存」に設計する（Safari/iOS 26 Link Tracking Protection対策）
- **現象**：Apple が iOS/Safari 26 で **Link Tracking Protection** を全ブラウジングへ拡大する方向。クリック時にURLの**クリックID（gclid/fbclid/msclkid）がページ読込前に剥がされる**（例えると：玄関に入る前に、封筒に印字された「どのチラシから来たか」の追跡番号を配達員が消してしまう）。着地ページ側がクリックIDを読んで保存する link decoration 方式の起源判定が壊れうる。
  - **重要な但し書き**：①**utm_source/medium/campaign 等のUTMは対象外で残る**（個人特定しない集計メタデータ扱い）。②通常ブラウジングでのクリックID既定剥がしは**2026年7月時点で段階的**（STPでは既に gclid が剥がれる／正式Safari通常モードは beta で「まだ素通り」報告が混在）。③主戦場の **LINE内WKWebView に及ぶかは未確認**（コンテンツブロッカー同様、及ばない公算だが要確認＝watchlist）。直撃するのは純Safari直踏み流入。
- **根拠URL（一次はwebkit.org・403で直踏み不可／複数の実装者・計測エージェンシー報告で裏取り・Apple WWDC25/Safari 26発表と整合）**：
  - WITHIN「iOS 26 Link Tracking Protection Explained」（B→traced）https://www.within.co/blog/ios-26
  - ppc.land「Safari 26 tracking changes to impact marketing measurement」（B→traced）https://ppc.land/safari-26-tracking-changes-to-impact-marketing-measurement/
  - WebKit一次（参照先・403）https://webkit.org/tracking-prevention/
- **対策案**：
  - loku-attn.js / app.mjs が起源判定に**クリックID（gclid/fbclid）を使っているか棚卸し**。使っているなら、**着地の最初のヒットで起源情報（UTM＋あればクリックID＋referrer）をサーバサイドで即時保存**する方式へ寄せる（クライアント側でURLに残り続ける前提を捨てる）。
  - クリックIDは「**あれば使う・無くても壊れない**」フォールバック設計に。恒久の起源キーは UTM＋friend_id結合側に持たせる。
  - 純Safari直踏み以外（LINE内WKWebView）への適用有無を確認するまでは、主戦場への影響は「小」と仮置き。設計採否・優先度の判断はDaiyaに委ねる。
- **検証方法**：`?gclid=TEST&utm_source=x` 付きURLを **Safari 26 実機 / Safari Technology Preview** で開き、着地ページのJSで各パラメータが読めるか・app.mjs collectに届くかをE2Eで確認（メインターミナル領分）。LINE内WKWebViewでも同URLを開いて剥がれないことを確認。
- **優先度**：**P5**（将来・純Safari流入向け。主戦場LINE内WKWebViewは影響小の公算だが要確認）。ITPがP3を生んだのと同じ因果でLTPがP5を生んだ関係。

### 【P3 補遺】Safari 26 AFP デフォルトON——認定スクリプトのストレージ24時間床＋フィンガープリント信号の遮断
- **現象**：Safari 17で任意ONだった **Advanced Fingerprinting Protection（AFP）** が **Safari 26（2026年）でデフォルトON**に昇格。「既知のフィンガープリント（＝端末の細かな個性で個人特定する手法）スクリプト」に対し、**canvas描画・画面サイズ・`hardwareConcurrency`（CPUコア数）・オーディオバッファ等のAPIアクセスを制限**し、**認定スクリプトの長期ストレージ設定を封じ、非対話ストレージを24時間で失効**させる。これは全サイト共通のITP 7日ルールとは別レイヤーの、より厳しい"認定された追跡屋向け"措置。
- **根拠URL（一次はwebkit.org・403／複数実装者報告で裏取り）**：
  - Billy Grace（Medium）「Safari on macOS & iOS 26 Tracking changes」（B→traced）https://medium.com/billy-grace/safari-on-macos-ios-26-tracking-changes-whats-really-changing-31e2d26cb727
  - taggrs.io「Safari 26 tracking changes explained」（B→traced）https://taggrs.io/safari-26-tracking-changes/
  - WebKit一次（参照先・403）https://webkit.org/tracking-prevention/
- **対策案（追加実装は不要な想定・前提の明文化）**：
  - **P3の設計（恒久キー＝friend_id・anon_id持続に再訪判定を依存させない）は既にこの脅威をカバー済み**。追加実装は原則不要。
  - ただし前提として「**loku-attn.js はデバイスの個性（画面サイズ・canvas・CPUコア数）を識別信号に流用しない**」を明文化。将来これらをデバイス識別に使うと、AFP環境で同一端末が別人化し再訪判定が狂う。
  - P3の「anon_idは長くて7日で揮発」に「**追跡スクリプトと認定された場合は床が24時間まで下がりうる**」但し書きを追加。
- **検証方法**：（実装変更を伴わないため）次回巡回でAFPの認定基準（loku-attn.jsが認定されうるか）の一次仕様を継続確認。実機ではSafari 26でlocalStorageのanon_idが24時間/7日どちらの寿命になるかを観察（メインターミナル領分）。
- **優先度**：**P3補遺**（設計前提の更新・追加実装は想定せず。判断はDaiya）。

---

## 前提の訂正・拡張（2026-07-15・目付第4回巡回からの還流）

**前提**：以下は**新規P番号を起こさない**。既存の P3（実装済み）・P5（未実装種）・P3補遺（AFP）の**脅威範囲の訂正／適用範囲の格上げ／技術詳細の追加**。実装照合表（P0-P3済み）とは重複させない。コードは触っていない。

### 【P3 前提訂正】ITPは全WKWebViewでデフォルトON＝主戦場LINE内ブラウザにも7日削除が効く（前回見立ての訂正）
- **現象（訂正点）**：前回（07-14）P5・watchlistで「Safari機能はLINE内WKWebViewに及ばない公算（content blocker同様）」と仮置きしたが、これは**誤り**。ITP（Intelligent Tracking Prevention）は **iOS 14 以降、すべての WKWebView アプリでデフォルトON**。アプリ側は自分で無効化できず、解除できるのはユーザーだけ（Info.plistに `NSCrossWebsiteTrackingUsageDescription` を足すとユーザー向け解除トグルが出るが、アプリが勝手にオフにはできない）。**content blocker（Safari拡張の広告ブロッカー）がWKWebViewに効かないのは事実だが、ITPはそれとは別の仕組みで標準搭載**——ここを混同したのが誤りの原因。
- **根拠URL（一次＝Apple/WebKit）**：
  - Apple WWDC20「Discover WKWebView enhancements」（S・一次／WebKitエンジニア John Wilander が「ITP is enabled by default in all WKWebView apps. Apps can't disable it on their own but users can」と明言）https://developer.apple.com/videos/play/wwdc2020/10188/
  - WebKit「App-Bound Domains」（S・一次／「iOS 14.0 / macOS Big Sur で ITP は全WKWebViewアプリでデフォルトON」）https://webkit.org/blog/10882/app-bound-domains/
  - Simo Ahava「ITP in iOS 14」（A・実装者一次）https://www.simoahava.com/privacy/intelligent-tracking-prevention-ios-14-ipados-14-safari-14/
- **含意（追加実装は不要）**：P3の脅威範囲は「純Safari直踏み流入」ではなく**主戦場LINE内WKWebViewど真ん中**。script-writable storage（localStorage含む）の7日削除が主戦場でも起きる。**既存の friend_id 恒久キー設計は既にこれをカバー済み＝設計は正解だった**。追加実装は原則不要だが、**リスク説明・ドキュメントの「どこに効くか」を主戦場基準に書き換える**必要がある（店主向けに「7日以内再訪／それ以上前は結合後friend_id基準」を主戦場前提で説明）。
- **検証方法**：実機（Safari 26 / LINE内WKWebView）で localStorage の anon_id が最終操作から7日で消えるかを観察（メインターミナル領分・1スタジオ目本番化時）。

### 【P5 適用範囲の格上げ】LTP（クリックID剥がし）もアプリ内ブラウザに及ぶ濃厚＝主戦場でも要る
- **現象（格上げ点）**：Link Tracking Protection の適用範囲について、複数の独立実装者・計測エージェンシー報告が揃って「**in-app browser（アプリ内ブラウザ・例：Instagram内ブラウザ）でリンクを開くとクリックID（gclid/fbclid/msclkid）が剥がれる**」と一致。上記でITPがLINE内WKWebViewに標準で効くと一次確認できた以上、「Safari機能はWKWebViewに及ばない」という前回の前提は崩れ、**LTPがLINEのLIFF（自前WKWebView）にも及ぶ公算は前回想定より明確に高い**。よって前回P5に付けた「主戦場LINE内WKWebViewは影響小の公算」の但し書きを**撤回し「主戦場でも要る」に格上げ**。UTMは引き続き無傷。
- **根拠URL（一次webkit.org 403・複数実装者報告で裏取り）**：
  - WITHIN「iOS 26 Link Tracking Protection Explained」（B→traced・in-app browserでの剥がしを明記）https://www.within.co/blog/ios-26/
  - Singular「iOS 26 privacy」（B→traced）https://www.singular.net/blog/ios-26-wwdc-privacy/
  - Opensend「iOS 26 & Click IDs」（B→traced）https://www.opensend.com/post/ios-26-survival-kit
  - WebKit一次（参照先・403）https://webkit.org/tracking-prevention/
- **対策案（P5本体は不変・優先度のみ格上げ）**：P5の「着地の最初のヒットでUTM＋referrer＋（あれば）クリックIDをサーバサイド即時保存／クリックIDは無くても壊れないフォールバック」を、**純Safari流入向けではなく主戦場向けの標準設計**として優先度を上げる。設計採否・優先度の最終判断はDaiya。
- **検証方法（追加）**：前回の「Safari 26/STPで gclid付きURLを開く」に加え、**LINE内WKWebViewで同URLを開き、着地JSでクリックIDが読めるか／document.referrer が取れるか**を実機E2Eで確認（メインターミナル領分）。
- **格付け注記**：ITP適用＝**S（確定）**／LTPのWKWebView適用＝**A（濃厚・一次webkit.org待ち）**と格を分けて扱う。

### 【P3補遺 拡張】AFP認定スクリプトは document.referrer とURLクエリ読み取りも失う＝P3とP5を同時破壊
- **現象（追加詳細）**：Safari 26 AFPが認定スクリプトに課す制限に、前回把握分（canvas/画面/CPUコア数のノイズ注入＋非対話ストレージ24時間床）に加えて、**「script access to URL query parameters and document.referrer（URLクエリ文字列と参照元の読み取り）の制限」**が含まれることが判明。ナビゲーション追跡（どこから来たか）のURL経由相関を防ぐ措置。
- **根拠URL（一次webkit.org 403・複数実装者/批評筋で裏取り）**：
  - taggrs.io「Safari 26 tracking changes explained」（B→traced）https://taggrs.io/safari-26-tracking-changes/
  - lapcatsoftware「AFP: a confusing feature」（A・批評/実装者・認定ロジックの不透明性を指摘）https://lapcatsoftware.com/articles/2025/9/4.html
- **含意**：もし loku-attn.js が“追跡スクリプト”と**認定されると、ストレージ（P3）だけでなく起源判定の入力（referrer・URLパラメータ＝P5）まで一度に失う**。つまり**「認定されない設計に留める（＝端末個性を識別信号に使わない・フィンガープリント的挙動を避ける）」こと自体が、P3（再訪判定）とP5（起源判定）を同時に守る単一条件**。P3補遺の「デバイス個性を識別に使わない」明文化に、この二重防御の理由を追記する意味づけ。
- **検証方法**：AFP認定時に referrer/URLパラメータが消える前提の縮退テスト（auth/起源判定が referrer 単独依存で壊れないか）。認定基準の一次仕様は webkit.org 403のため次回も継続確認（実機観察が最短）。
- **優先度**：**P3補遺の拡張**（追加実装は原則不要・設計前提の明文化。判断はDaiya）。

---

## 追加の種（2026-07-16・目付第5回巡回からの還流）

**前提**：Safari privacy 3連戦から意図的にテーマ転換し、ビート2（OSS計測＝Plausible v3.0）から拾った。以下は実装照合表（P0-P3済み）・P5・P3補遺(AFP)とは**重複しない**。新規種P6＋P0の設計判断の裏書き。コードは触っていない。

### 【P6・新規種】エンゲージメントイベントに「到達最大スクロール深度（max_scroll_pct）」を第一級シグナルとして加える
- **現象**：軽量OSS計測 Plausible が v3.0（2026）で計測モデルを刷新し、トラッカーが「エンゲージメントイベント」に**「到達した最大スクロール深度（<code>sd</code>）」と「実際に読んでいた時間（<code>e</code>）」**を載せ、time-on-page をこのイベント基準に作り直した。到達最大スクロール深度は「**ページのどこまで下まで到達したか**」＝離脱ポイントの手がかり（例えると：チラシを"どの段落まで目を通して"ゴミ箱に入れたか）。
  - **現物確認（目付が目視）**：`index.html` の `tick()` は `window.scrollY` を**「スクロール"速度"（vel = |y-lastY|/TICK）＝読んでいる/流し読みの判定ゲート」にしか使っておらず**、per-box の engagement/activeView/revisits（＝中央ゾーンで足を止めた箱）は測るが、**「そのセッションで到達した最大スクロール%」を明示的な指標として保持していない**。＝Plausibleが持つ `sd` はLoku現物に無い本物の抜け（重複ではない）。
  - **なぜ per-box では代替できないか**：per-boxのengagementは「中央ゾーンに入って足を止めた箱」を測る＝**"止まった場所"**。max_scroll_pctは**"止まらず通過も含めてどこまで到達したか"**。両方あると「料金表まで到達したが止まらず離脱」と「冒頭で離脱（料金表に未到達）」が区別できる。
- **根拠URL（GitHub公開＝一次・A）**：
  - Plausible Analytics v3.0.0 リリースノート（A・GitHub Discussion #5318／`sd`・`e`・time-on-page刷新を明記）https://github.com/plausible/analytics/discussions/5318
  - Release v3.0.0 https://github.com/plausible/analytics/releases/tag/v3.0.0
  - 参照（403・検索/GitHub経由で内容確認）: https://plausible.io/docs/scroll-depth
- **対策案**：
  - loku-attn.js に「そのセッションで到達した最大スクロール%」を保持する軽量な状態を追加（`maxScrollPct = Math.max(maxScrollPct, (scrollY + innerHeight) / documentHeight * 100)` をscrollハンドラ内で更新）。既存のscroll速度計算に相乗り可＝追加コスト極小。
  - flush（P0の離脱時送信）／定期送信の payload に `max_scroll_pct` を1フィールド追加。app.mjs collect側は単調増加マージ（P1と同じ `Math.max` 方針）で受ける＝**P1のmaxマージ設計にそのまま乗る**（受け口の新規ロジック不要）。
  - 店主向けには「見込み客が平均どこまで読んで離脱したか（例：料金表の手前で60%到達で離脱が多い）」をLP改善の当て所として提示。設計採否・優先度の判断はDaiyaに委ねる。
- **検証方法**：①スクロール不要の短いページ ②一気に最下部までスクロール ③途中で離脱 の3パターンで `max_scroll_pct` が正しく（0でなく到達値で）保存されるか。Plausibleは"スクロールしない短いページで深度が欠落する"境界を実際に踏んでいる（PR #4979）ので、そこを重点に（QA＝メインターミナル領分）。
- **優先度**：**P6**（将来・店主向けLP改善の当て所。P0/P1の既存機構に相乗りで実装コスト小。判断はDaiya）。

### 【P0 裏書き】離脱時送信は sendBeacon 主を維持する（fetch keepalive へ安易に乗り換えない）
- **現象**：上のPlausible v3.0は送信を **XMLHttpRequest → `fetch` の `keepalive` フラグ付き**に既定変更し「より確実」と説明。ただし**「より確実」は"XHRより"であって"sendBeaconより"ではない**（比較対象のすり替えに注意）。
- **根拠URL（S＋実装者A）**：
  - MDN Navigator.sendBeacon（S）：「離脱時の計測送信は **sendBeacon が目的専用で最も確実**。POST以外・カスタムヘッダ・応答取得が必要な時のみ fetch(keepalive) を使う」 https://developer.mozilla.org/en-US/docs/Web/API/Navigator/sendBeacon
  - Adwait Bokade（A・実装者失敗報告）：**高遅延地域で fetch(keepalive) の計測イベントが欠落**した実運用報告 https://www.adwait.me/writings/broke-my-analytics-events-in-high-latency-regions
  - sendBeacon vs fetch keepalive 比較（B・同64KB合計上限を共有）https://blog.zackhu.com/navigatorsendbeacon-vs-fetch-keepalive
- **含意（実装変更なし・P0の設計判断の確認）**：
  - **P0が sendBeacon を主に据えている選択は正しい**。Plausibleがkeepaliveを選んだのは「応答を読む・カスタム挙動」が必要だったためで、Lokuの離脱時beacon（撃ちっぱなしでよい）には当てはまらない。とくに**主戦場Safari/LINE内WKWebViewはsendBeaconが確実側**。
  - **新しい送信APIの登場が旧定石(sendBeacon)の正しさを再確認するのは3回目**（第1回sendBeacon→第2回fetchLater→今回fetch keepalive）。柔軟性（応答で分岐する等）が本当に要る場面が出た時だけ fetch(keepalive) を局所検討。
- **検証方法**：（実装変更を伴わない）P0の回帰確認時に sendBeacon 経路が維持されているかを見るのみ。fetch keepalive を採る場合は主戦場LINE内WKWebViewの実機で離脱時欠落率を実測（メインターミナル領分）。
- **優先度**：**P0の裏書き**（新規実装なし・設計判断の確認。判断はDaiya）。

---

## 追加の種（2026-07-18・目付第6回巡回からの還流）

**前提**：以下は実装照合表（P0-P3済み）・P5・P3補遺(AFP)・P6（前回07-16のmax_scroll_pct）とは**重複しない新規種P7**。テーマは「ページのライフサイクルの“もう半分”＝bfcache（戻る/進むで生き返るページ）」。P0が離脱（入場）を締める一方、その**裏返しの復帰（退場）が未ハンドル**だと分かった。**コードは触っていない。**

### 【P7・新規種】bfcache（戻る/進むキャッシュ）復帰時に「新ビュー計上＋per-viewカウンタのリセット」を入れる
- **現象**：ブラウザは離脱するページを破棄せず**丸ごと“冷凍”してメモリに保管（bfcache）**し、ユーザーが「戻る/進む」を押すと**再読み込みせず瞬時に解凍して復帰**させる（例えると：退店客を追い出さず“一時停止”で控室に寝かせ、戻ったら同じ姿勢で起こす）。**iOS Safari と主戦場のLINE内WKWebViewを含むモバイルで多用**され、「戻る」は最も多いナビゲーション。ここで問題が2つ：
  - **復帰時に `load`/`DOMContentLoaded` は再発火しない**（冷凍・解凍＝“新しい読み込み”ではない）。代わりに `pageshow` が発火し、その `event.persisted===true` が「bfcacheから生き返った」合図。**現物 loku-attn.js（index.html内SDK雛形）を grep したところ、P0の離脱時flush（`visibilitychange`(hidden)＋`pagehide`＋sendBeacon）は実装済み＝bfcacheに“入る”瞬間は正しく発火するが、`pageshow`/`event.persisted` は一切ハンドルしていない＝“戻ってくる”瞬間が完全に無反応**（出口に番人・入口は無人）。
  - 復帰時に何もしないと、(1)「戻って見直した」再訪が**丸ごと未計測**、(2)冷凍前の古いカウンタ（active_sec・per-boxエンゲージメント・到達スクロール深度=P6のmax_scroll_pct）が**そのまま復帰して二重計上/混線**。
- **根拠URL（機構＝S・実装者実例＝A）**：
  - web.dev「Back/forward cache」（S・Google公式／pageshow・event.persisted・冷凍解凍でload非発火・pagehideでの締めを規定・403のため検索経由で内容確認）https://web.dev/articles/bfcache
  - MDN `pageshow` event（S・persistedの意味）https://developer.mozilla.org/en-US/docs/Web/API/Window/pageshow_event
  - **Plausible Analytics PR #5082「Fix bug: bfcache pageviews not firing」（A・GitHub一次／2025-02-19 merge）**：SPA用の重複防止ガード（`if (lastPage === location.pathname) return;`）が、bfcache復帰のpageviewまで巻き込んで握り潰していたバグを修正。実在のまともな計測ライブラリが踏んだ同型の穴。https://github.com/plausible/analytics/pull/5082
- **対策案**：
  - loku-attn.js に `window.addEventListener('pageshow', function(e){ if(e.persisted){ /* 新ビュー開始 */ } })` を追加。復帰時に**新しい session/view_id を切り替え、per-viewカウンタ（active_sec・エンゲージメント・max_scroll_pct）を0にリセット**し、必要なら**復帰ping**を送る。
  - **既存の重複防止ロジックがあるなら、それがbfcache復帰を握り潰さないか要確認**（Plausibleが踏んだのはまさにこれ）。SPA判定と復帰判定を切り分ける。
  - P0（bfcache入場時のflush）と**対**で設計＝「出口で締め、入口で数え直す」。ページのライフサイクルの両端を塞ぐ。view境界の持ち方（session_id刷新かview連番か）・採否の判断はDaiyaに委ねる。
- **検証方法**：LP→別ページ→「戻る」でbfcache復帰した時に ①新ビューが1件計上されるか ②active_sec/エンゲージメント/max_scroll_pctが“0から”再カウントされ冷凍前値を持ち越さないか ③復帰pingがP1（単調増加マージ）と衝突して過去ビューの値を巻き戻さないか（＝view境界の切替が要る可能性）を実機E2Eで確認（メインターミナル領分・1スタジオ目本番化時。LINE内WKWebViewのライフサイクル実機検証＝P0の宿題と同じタイミングで一緒に検証可）。
- **優先度**：**P7**（主戦場のLINE内/iOS Safariはbfcache多用＝“戻って見直す”成約直前の往復が測れるかに直結。判断はDaiya）。

---

## 追加の種（2026-07-22・目付第7回巡回からの還流）

**前提**：以下は実装照合表（P0-P3済）・P5・P3補遺(AFP)・P6（max_scroll_pct）・P7（bfcache復帰）とは**重複しない新規種P8**。テーマは「ページのライフサイクルの残る一角＝先読み（prerender／Speculation Rules）」。P0が離脱（出口）、P7が復帰＝戻る（戻る入口）を塞ぐのに対し、**P8は正面の入口が“人より先に開く”＝先読み**への対応。**コードは触っていない。**

### 【P8・新規種】先読み（prerender／Speculation Rules）に対応し、初期化を「活性化（activation）まで」遅らせる
- **現象**：ブラウザは「ユーザーは次にこのリンクを押しそう」と推測し、**まだ押されていないページを裏で丸ごと読み込んで待機**させる（prerender／Speculation Rules。例えると：来店しそうな客を見越して来店前に個室をセットし照明まで点けておく）。先読みページのJSは“先に”実行されるため、不用意な計測は**実際には見られていないページを「訪問」として数える＝幽霊ページビュー**を生む。**GA4は既定で活性化まで遅延して守るが、Metaピクセルや自前計測は既定では守らない**ものが多い。
  - **現物確認（目付がgrep）**：`index.html` の loku-attn.js 雛形は、`getAnonId()`（匿名ID発行・localStorageの`at`=最終操作時刻を更新／460行）と `tick()`（200ms計測ループ起動／490行）を**読み込み時に無条件で実行**。`document.prerendering` の分岐は無い。
  - **ただし既に堅い部分（重要）**：滞在秒を積むゲートが `(document.visibilityState==='visible') && hasFocus`（346・381行）＝**先読み中は visibilityState が 'hidden' 扱いなので active_sec もエンゲージメントも積まれない＝“滞在の水増し”という最悪の幽霊は既に防げている**（4ゲート設計の副次的な当たり）。素のGA4/ピクセル設定より一段堅い。
  - **残る穴は2つに絞られる**：(1) 先読みだけで `getAnonId()` が走り、**匿名IDの7日ITPタイマー（P3）が“来ていない訪問”でリセット/更新**される（`at`を現在時刻で書き戻すため）。(2) tickの時計・`sessionId` が**活性化時ではなく先読み時に基準を取る**ため、後で実際に開いたときのアイドル判定・ビュー境界がずれうる。
- **根拠URL（機構＝S・実装者/実例＝A/B）**：
  - Chrome for Developers「Prerender pages」（S・Google公式／`document.prerendering`・`prerenderingchange`・GA4は活性化まで遅延を規定・403のため検索経由で内容確認）https://developer.chrome.com/docs/web-platform/prerender-pages
  - MDN `Document.prerendering`（S・先読み中は visibilityState='hidden'）https://developer.mozilla.org/en-US/docs/Web/API/Document/prerendering
  - Erwin Hofman「Prevent skewed analytics when using Speculation Rules」（A・実装者／自前計測の防御パターン・403のため検索経由）https://www.erwinhofman.com/blog/prevent-skewed-analytics-when-using-speculation-rules/
  - Seresa「WordPress 6.8 Speculative Loading Fires GA4 Phantom Visits」（B・実測：ホバーで1訪問者最大9ピクセルビュー・修正後ページビュー約40%減）https://seresa.io/blog/wordpress-tracking/wordpress-6-8-speculative-loading-is-firing-ga4-and-meta-pixel-ghost-visits
- **対策案**：
  - loku-attn.js の初期化（`getAnonId()`・`tick()`起動・`sessionId`確定）を**「先読み中なら活性化まで待つ」**に変える：
    `if (document.prerendering){ document.addEventListener('prerenderingchange', start, {once:true}); } else { start(); }`
    ——`start()` に匿名ID発行・tick起動・sessionId確定をまとめ、**人が実際に開いた瞬間（活性化）に初めて計測を起こす**。
  - **匿名IDの発行/更新（`at`書き戻し）を活性化後に限定**することで、先読みだけで7日タイマー（P3）が動くのを止める。
  - P0（離脱で締め）・P7（戻るで数え直し）・P8（先読みは活性化まで待つ）で**ページの一生の“出口・戻る入口・正面入口”を全部塞ぐ**。採否・優先度の判断はDaiyaに委ねる。
- **検証方法**：Speculation Rules（`<script type="speculationrules">`のprerender）でLPを先読みさせ、①**未活性化のまま破棄した先読み**が匿名ID/計測に混ざらないか、②**活性化した時**に匿名IDの発行・tickの起点・sessionIdが“活性化の瞬間”を基準に正しく取り直されるか、③可視ゲートで active_sec が先読み中に積まれていないこと（現状の堅さの回帰確認）をE2Eで確認（メインターミナル領分）。※**主戦場のiOS/LINE内WKWebViewは先読みが“実装ありだが既定オフ”＝現状の露出は小**。露出はChrome/Android/PC流入側。
- **優先度**：**P8（低〜中）**——防御的・将来/Chromium流入向け・実装コスト小（既存initを活性化ガードで包むだけ）。可視ゲートで最悪の水増しは既に防げているため緊急ではないが、P3の7日タイマー精度とライフサイクル完結性のために安く正しい。**bfcache(P7)＝数え漏らし(過少)／prerender(P8)＝数えすぎ(過剰)の“取りこぼしの向きが逆の一対”**で、両方塞いで「1ロード＝1人の訪問」の等号を両側から守る。判断はDaiya。

---

## 追加の種（2026-07-23・目付第8回巡回からの還流）

**前提**：以下は実装照合表（P0-P3済）・P5（起源クリックID非依存）・P3補遺(AFP)・P6（max_scroll_pct）・P7（bfcache復帰）・P8（先読み）とは**重複しない新規種P9**。テーマはライフサイクル（いつ数えるか）でも起源（何を測るか）でもなく、**アイデンティティ・スティッチング＝「誰の来訪として貼り合わせるか」**。ライフサイクル3点(P0/P7/P8)が完成したので鉄則どおりライフサイクル以外の鉱脈へ振り、ビート2（PostHogの帰属/identity resolution）から入って app.mjs の**結合(merge)層**の抜けに当たった。**コードは触っていない。**

### 【P9・新規種】結合(merge)を“per-匿名ID”から“per-人（複数匿名IDの束ね）”へ広げ、辿れない範囲は店主に正直にラベリングする
- **現象**：来訪の断片を「同じ一人」と貼り合わせるのが identity stitching（例えると：マスクや帽子を替えて来ても“同じ常連さん”と気づいてカルテを1冊にまとめる見分け）。計測で最も数字を狂わせる工程。
  - **現物確認①（当たり・目付がgrep）**：`POST /api/attn/merge`（LINE友だち追加のLIFFコールバック／app.mjs 324-357行）は、`store.identity.set(anon_id → {friend_id, consented})` で結合した直後、**`for (const f of store.tag_fires) if (f.session_anon === d.anon_id) f.friend_id = d.friend_id;`（350行）で、その匿名IDの過去タグに friend_id を後埋め**している。＝競合PostHogが identify 時に「名乗る前の匿名イベントを本人へ遡及付け替え（override＋background squash で person_id 書き換え）」するのと**同型の遡及を、Lokuも単一匿名IDについては実装済み＝ここは設計の当たり・追加不要**。
  - **現物確認②（残る抜け＝P9）**：結合は `session_anon === d.anon_id`、つまり**友だち追加の瞬間に手元にある「たった1個の匿名ID」しか結ばない**。ところが**P3（既確定）のとおり iOS Safari/LINE内WKWebView の匿名IDは最終操作から7日で揮発**（AFP認定なら24時間）＝「3週間かけて4回LPを見て、やっと友だち追加した」見込み客は**各来訪ごとに別の匿名ID**を持ちうる。別端末（スマホ→PC）でも割れる。結果、**友だち追加“直前”の1個だけが結ばれ、それ以前の“迷っていた複数回”は孤児(orphan)化して friend_id に付かない**。identity Map（`anon_id → {friend_id}`）にも匿名ID同士を束ねる逆引きは無い。
- **根拠URL（機構＝A/S・現物＝目付grep・業界裏取り＝B→traced＋学術）**：
  - PostHog「Identity resolution」（A(仮)／匿名IDチェーンの merge＋override＋background squash で person_id を遡及付け替え・merge は不可逆。403のため検索経由で内容確認）https://posthog.com/docs/product-analytics/identity-resolution
  - PostHog「first & last touch attribution」（A／Initial UTM Source 等の初期値を person に保持）https://posthog.com/tutorials/first-last-touch-attribution
  - Datafly Signal「ITP: why your 7-day cookies are breaking attribution」（B→traced／IDが7日でリセット→分断ジャーニー・返訪を新規客に誤カウント）https://www.dataflysignal.com/blog/itp-7-day-cookies-and-how-to-fix-them
  - Ingest Labs「First-Party Data Strategy under Safari ITP」（B→traced／サーバセット1stパーティCookieはSafariに信頼され存続＝ただし法規制/同意は要確認）https://ingestlabs.com/first-party-data-strategy-trends-tips/
  - arXiv「The Identity Fragmentation Bias」（学術／IDの分裂が因果・帰属推定を系統的に歪めることを実証）https://arxiv.org/pdf/2008.12849
  - 前提: 匿名ID7日揮発＝**P3（既確定・S）**／現物: loku-tuning-plugin/handoff-demo/app.mjs（merge 324-357行・350行）
- **対策案（コード無変更・設計材料）**：
  - **(a) 結合APIの後埋めを配列対応に**：`/api/attn/merge` が「クライアントがITPの7日窓内で保持している直近の複数匿名ID（`anon_ids: [...]`）」を受け取り、**350行のループを全IDに対して回して一括後埋め**する（tag_fires だけでなく、必要なら sessions/box_stats の集計も friend_journey 側で全匿名IDを束ねて読む）。**P1の単調増加マージ（Math.max）にそのまま乗る**＝二重計上は max で吸収。※クライアント側で「直近発行した匿名IDの短いローリング配列」を保持する実装が要る（メイン領分）。
  - **(b) 辿れない範囲は正直にラベリング（安全側の本命）**：7日超前・別端末の匿名IDは**構造的天井**——ここを無理に埋めようとITPと戦わない。代わりに**店主向けジャーニー/CSV/friend_journeyビューに「結合後に辿れた範囲」である旨を明示**し、**「1回で決めた」と誤って見せない**。過少計上を“正直な過少”として提示するのが、数字を作らない鉄則に沿う。
  - **(c) 恒久アンカーの再確認**：束ねの恒久キーは friend_id（結合後）＋**P5のサーバ側即時起源保存**（着地初回ヒットでUTM＋referrer＋あればクリックIDを保存）。匿名IDが揮発してもサーバ側に起源の断片が残る設計に寄せる。**ITP回避のサーバセット1stパーティCookie／CNAMEは法規制論点＝見廻り(lp-mimawari)へ申し送り**（目付は採否判断しない）。
- **検証方法**：同一人物を模した**2つの匿名ID×1人**を作り、①**直近1個だけを merge** → 旧 anon のセッション/タグが孤児化しジャーニーが過少になることを確認、②**`anon_ids` 配列で一括後埋め** → 両方が friend_id に付き、かつ**P1のmaxマージで二重計上・値の巻き戻しが起きない**ことを確認、③**同意ゲート（consented）／プロファイリング拒否／テナント越境RLS相当**を全匿名IDで踏襲するかを確認（E2E＝メインターミナル領分・1スタジオ目本番化時。P7/P8実機テストと同じ群で）。
- **優先度**：**P9（中）**——「実名×視線×因果」の**因果＝検討期間・検討回数の正確さ**に直結（高単価・比較検討型のパーソナル/ピラティスほど過少計上が判断を誤らせる）。ただし積極的 stitching はITPが天井なので、**まず(b)の“正直に見せる”を確実に**、(a)は7日窓内の取りこぼし低減として。判断はDaiya。
- **位置づけ**：ITP→P3・LTP→P5 が「**何を測るか**」、bfcache→P7・prerender→P8 が「**いつ数えるか**」の起源だったのに対し、**identity fragmentation→P9 は「誰の来訪として貼り合わせるか（Who）」の起源**。計測の三つ目の軸。

---

## 追加の種（2026-07-24・目付第9回巡回からの還流）

**前提**：以下は実装照合表（P0-P3済）・P5（起源クリックID非依存）・P3補遺(AFP)・P6（max_scroll_pct）・P7（bfcache復帰）・P8（先読み）・P9（複数匿名IDの束ね）とは**重複しない新規種P10**。テーマは What（何を測るか=P3/P5）・When（いつ数えるか=P7/P8）・Who（誰の来訪か=P9）に続く**未踏の第4軸＝How-much（その成果はどれだけの価値か）**。起源地図の4軸目を埋めるべく、ビート2（広告界の value-based bidding／enhanced conversions）を物差しに現物 app.mjs の**成果(booking)層**をgrepして当たった。**コードは触っていない。**

### 【P10・新規種】成果（booking）を1ビット（予約の有無）から“粗い価値ティア”へ広げ、効果台帳・原因別成果をティア構成でも見せる
- **現象**：成果を「起きた回数」でなく「その成果がいくらの価値か」で測るのが value-based measurement（例えると：レジで「今日30件売れた」とだけ記録する店と、「500円ドリンク28件＋3万円コース2件」まで記録する店の違い。件数だけ見ると前者が繁盛に見えるが売上は後者が上）。広告界は自動入札AIに「件数」だけ教えると**「$50のガイドDL」と「$15,000の相談」を“同じ1件”**として扱い、AIが合理的に“最も安い成果”を狩る＝junk leads（安いだけの見込み客）が氾濫する、と繰り返し報告し、成果に金額(value)を持たせる value-based bidding／value optimization へ移行を促している。
  - **現物確認①（目付がgrep）＝Lokuの成果は“予約したか否か”の1ビット**：`POST /api/attn/booking`（app.mjs 429-435行）は `{friend_id}` だけを受け `store.bookings.add(d.friend_id)`（433行）＝**金額も種別も持たない `Set`**（53行 `bookings: new Set()`）。
  - **現物確認②（当たり＝過剰批判はしない）**：Lokuは**因果の判定を“行動ベース”に保ち、予約(成果)とは意図的に切り離している**（causal.mjs 25行「box_engagementだけで決める＝行動であって成果(予約)とは独立」・app.mjs 224行「因果は行動ベース＝予約(成果)には依存しない」）＝設計の当たり。また**生の金額・決済データを引き込んでいないのは privacy/特商法の観点で正しい慎重さ**。P10は「Lokuが壊れている」話ではなく、**“成果”の解像度が今1ビットで、そこに“粗い価値の重み”を1段だけ足すと効果台帳の判定が正しくなる**という話。
  - **残る本物の抜け（＝P10）**：Lokuが「打ち手が効いたか」を答え合わせする共通効果台帳 `GET /api/attn/change-outcomes` の主指標は **`booking_completed_rate`（予約人数÷来訪人数・838行）**、原因別成果 `cause-outcomes` も **`booked_rate`（予約人数÷母数・805行）**＝**どちらも“予約の有無”だけを数え、すべての予約を等価に扱う**。よって、ある打ち手が**“体験予約（低単価・気軽）”ばかりを増やし“本契約・継続（高単価）”をむしろ減らしても、件数ベースの台帳は「改善」と誤判定**する＝広告界の junk leads 問題と同型の穴が、Lokuの「効いたか」判定（因果の出口＝成果）に空いている。
- **根拠URL（機構＝S・実装解説A・数字＝ベンダー自己申告B・現物＝目付grep）**：
  - Google Ads Help「About conversion values」（S／成果に金額を持たせると“件数”でなく“事業価値”を最適化できる・公式一次）https://support.google.com/google-ads/answer/13064207
  - Google Ads Help「Value-based bidding for Search and Shopping」（S）https://support.google.com/google-ads/answer/15099424
  - Google Ads Help「About enhanced conversions for leads」（S／offline import の後継・ファーストパーティ顧客データで成約を後追い結合・CRMを握らないのが普及障壁）https://support.google.com/google-ads/answer/15713840
  - Sarah Stemen「Small Business Guide to Value-Based Bidding」（B／“$50のDLと$15,000の相談を同額に見せると安い成果を狩る”）https://www.thesarahstemen.com/blog/small-business-guide-value-based-bidding
  - hopskipmedia「Google Ads Value-Based Bidding: Fix Junk Leads」（B）https://hopskipmedia.com/google-ads-value-based-bidding-fix-junk-leads/
  - easyinsights「What is Meta Value Optimization」（B／価値最適化でROAS平均+12%＝ベンダー数字）https://easyinsights.ai/blog/what-is-meta-value-optimization/
  - 現物: loku-tuning-plugin/handoff-demo/app.mjs（booking 429-435行・store.bookings 53行・cause-outcomes 805行・change-outcomes 838行）／ causal.mjs 25行（因果は予約と独立＝当たり）
- **対策案（コード無変更・設計材料）**：
  - **(a) 成果に粗いティアを持たせる**：`POST /api/attn/booking` を `{friend_id, tier}` に拡張し、**「予約の粗いティア（例：体験／本契約／継続）」を任意フィールドで受ける**。ティアは**店主が既に手元で区別している区分＝新たな数字を作らない**（生の金額でなく“区分”）。`store.bookings` を `Set` から `Map(friend_id → {tier})` 相当へ（tierなし＝従来どおり件数集計＝後方互換）。**実名結合(friend_id)が恒久アンカーなので、成約が確定した“後”に friend_id へティアを書き足すだけで成立**（＝広告界が enhanced conversions でハッシュemail経由でやりたい後追い結合を、Lokuは friend_id で最初から持っている）。
  - **(b) 効果台帳・原因別成果をティア構成でも出す**：`cause-outcomes`／`change-outcomes` を**件数（従来）＋“ティア構成”**で返す（例：この打ち手で体験は増えたが本契約は横ばい、を並べて見せる）。件数だけの改善判定に、価値の偏りの注意書きを添えられる。
  - **(c) ティア→価値の重み付けは店主が決める**（目付は数字を作らない）。**生の金額・決済連携・LTV結合は同意/特商法論点＝見廻り(lp-mimawari)へ申し送り**（目付は採否判断しない）。P1の単調増加マージには影響しない（成果は因果とは別軸）。
- **検証方法**：同一の打ち手で「**体験だけ増え・本契約は横ばい**」の来訪群を作り、①`tier`なしの既存bookingが後方互換で壊れず従来の件数集計に一致するか、②**件数台帳は「改善」・ティア台帳は「横ばい」と出し分けられるか**、③テナント越境RLS・同意ゲートをティア集計でも踏襲するかをE2Eで確認（メインターミナル領分・1スタジオ目本番化時。P7/P8/P9実機テストと同じ群で。friend_idにティアを書き足す形＝実装は軽い）。
- **優先度**：**P10（中）**——「実名×視線×因果」の**因果の答え合わせ（効果台帳）の正しさ**に直結。件数は増えても売上が伸びない“取り違え”を防ぐ。**高単価・比較検討型（パーソナル/ピラティス）ほど体験と本契約の価値差が大きく被害大**。実名結合が恒久アンカーで後埋めが軽い＝実装コスト小。判断はDaiya。
- **位置づけ**：ITP→P3・LTP→P5 が「**何を測るか（What）**」、bfcache→P7・prerender→P8 が「**いつ数えるか（When）**」、identity fragmentation→P9 が「**誰の来訪か（Who）**」の起源だったのに対し、**value-based measurement→P10 は「その成果はどれだけの価値か（How-much）」の起源**。計測土台の第4の軸。起源地図が What/When/Who/How-much の4軸で揃った。

---

## 追加の種（2026-07-25・目付第10回巡回からの還流）

**前提**：以下は実装照合表（P0-P3済）・P5（起源クリックID非依存）・P3補遺(AFP)・P6（max_scroll_pct）・P7（bfcache復帰）・P8（先読み）・P9（複数匿名IDの束ね）・P10（成果の価値ティア）とは**重複しない新規種P11**。テーマは What(P3/P5)・When(P7/P8)・Who(P9)・How-much(P10) に続く**未踏の第5軸＝Where（決断＝予約/問い合わせが“どの面”で起きたか）**。起源地図の最後の軸を埋めるべく、ビート3（決断面の移動＝GBPがチャット/電話を畳み、LINEはリッチメニュー/ミニアプリ内へ、Instagramはプロフィール/DMへ決断面を寄せる潮流）を入口に、現物 app.mjs の**成果(booking)層と流入(entry)層**をgrepして当たった。**コードは触っていない。**

### 【P11・新規種】成果（booking）に「決断面（どの面で予約/問い合わせが起きたか）」の粗いタグを持たせ、決断面が移っても“どこで決まったか”を測れるようにする
- **現象**：Loku Tuningの戦略は「**実名来訪者が決断する面を、面がどこに移っても測る**」。ところが2026年、主戦場3プラットフォームで**決断面（意思決定UI）がこぞって“プラットフォームの内側・会話寄り”へ移動**している（例えると：昔は店の前の看板を見て店内で注文を決めていた客が、今は店に入らずSNSのDMや予約ボタンの中で決めてしまう＝決断の現場が店の外＝自分たちの計測範囲の外へ散っていく）。
  - **GBP**：会話系決断面を畳む一貫傾向——Business Messages（チャット）は終了（Google公式リリースノートS仮／完全停止の実施時期は媒体により2024/7と2026の記述が混在＝**日付は確定させず“撤去済み”のみ採用**）、2026年の地図パックでは**「電話ボタン」がワンタップ位置から“プロフィールを開いた奥”へ格下げ**（Google公式ヘルプ「chat and call history」S仮＋複数エージェンシーB）。決断は電話/ウェブサイト/予約へ回帰。
  - **LINE（主戦場・一次あり）**：**リッチメニュー（チャット下部の固定面）＋LINEミニアプリが“チャットの中の決断面”**として拡張（LINE Developers docs／LINEヤフー媒体資料S）。リッチメニューに予約/ECの外部リンクを載せ、公式アカウント→ミニアプリで予約・決済まで**LINEの中で完結**。ミニアプリのアプリ内課金手数料が**2026年7月から適用開始**（6/30まで無料）＝プラットフォームが“中の決断面”を収益化に組み込む段階に入った裏付け。
  - **Instagram**：2026年のプロフィール/bioが「**ルーティング層**（feedで関心→bioが follow/予約/電話/DM のレーンへ振り分け）」化し、**bioリンクが“ページで終わる”から“会話（DM/チャット）を開く”へ**寄る（複数媒体B）。プロフィールのアクションボタン（Book Now/Reserve/Contact）で**Instagram内で予約が完結**。
  - **業界の物差し（ゼロクリック/ウォールドガーデン）**：検索の**58%超がクリックなしで終わる**（Similarweb 2026）＝決断がSERP/AI回答/プラットフォーム内で完結し外に出ない。ウォールドガーデンは「**成果（コンバージョン）は返すが“道のり（どこで決まったか）”は返さない**」（Improvado/AI Digital B）＝プラットフォーム横断計測への注力が2026年72%へ上昇（B）。決断面がプラットフォームの内側へ移るほど、外側の計測者は「どこで決まったか」を失う。
  - **現物確認①（目付がgrep）＝Lokuの成果は“決断面ブラインド”**：`POST /api/attn/booking`（app.mjs 429-435行）は `{friend_id}` だけを受け `store.bookings.add(d.friend_id)`（433行）＝**予約が“起きた”ことは記録するが“どの面で決まったか”（LP内CTA／電話／LINEリッチメニュー・ミニアプリ／Instagram DM／GBP予約 等）を一切持たない**。効果台帳(change-outcomes 838行)も原因別成果(cause-outcomes 805行)もこの面ブラインドの booking を母数にする。
  - **現物確認②（当たり＝過剰批判はしない・現物読みで“既に堅い部分”を切り分け・6回連続）**：(1) 流入(entry)は `entry_query`/`entry_pos`/`device`（app.mjs 283-288行）を保持＝**来訪の文脈は一部取れている**。(2) merge(323-)は**同意の由来 `obtained_by`/`method`（334-335行）を記録**＝“誰が/どの方法で名乗ったか”は当たり。(3) 起源(流入元/referrer/UTM)の紐付けは**既にP5（起源クリックID非依存化）が受け持つ種**＝ここでは二重計上しない。よってP11の射程は「**来た面(entry=P5)でも成果の価値(P10)でもなく、“決断が起きた面”という別レイヤーが booking に無い**」1点に絞る。※現物の機能棚卸し表（index.html 249-250行）は「流入元/UTM＝積む」「コンバージョン経路＝LP→LINE追加→予約を接続」と**掲げている**が、booking受け口に“決断面”フィールドが無い＝**掲示と受け口の粒度差**が本物の抜け。
- **根拠URL（機構・潮流＝S/A＋B、数字＝B、現物＝目付grep）**：
  - LINE Developers「LINEミニアプリ×公式アカウント」（S・チャット内決断面の一次）https://developers.line.biz/ja/docs/line-mini-app/service/line-mini-app-oa/ ／ LINEヤフー for Business「リッチメニュー」（S）https://www.lycbiz.com/jp/column/line-official-account/technique/20180731-01/ ／ LINEミニアプリ アプリ内課金2026年7月適用・チャネル同意簡略化（socialplus B→traced）https://blog.socialplus.jp/news/summary-202604/
  - Google Business Profile Help「Changes to chat and call history」（S仮・決断面の撤去/格下げ一次／403は検索経由）https://support.google.com/business/answer/14919056 ／ Google for Developers「Update on GBM」（S仮）https://developers.google.com/business-communications/business-messages/resources/release-notes/update-on-gbm
  - Similarweb「Zero-Click Marketing 2026」（A／58%超がノークリック）https://www.similarweb.com/blog/marketing/geo/zero-click-marketing/ ／ Improvado「Walled Garden in Advertising 2026」（B／“成果は返すが道のりは返さない”）https://improvado.io/blog/walled-garden-in-advertising ／ AI Digital「Alternatives to Walled Garden Reporting」（B）https://www.aidigital.com/blog/alternatives-to-walled-garden
  - Instagram bio＝ルーティング層（TrueFuture Media／CommonNinja B）https://www.truefuturemedia.com/articles/instagram-bio-optimization-2026
  - 現物: loku-tuning-plugin/handoff-demo/app.mjs（booking 429-435行・store.bookings 53行・entry 283-288行・merge 334-335行・cause-outcomes 805行・change-outcomes 838行）／ index.html 249-250行（機能棚卸し表の掲示）
- **対策案（コード無変更・設計材料）**：
  - **(a) 成果に“決断面”の粗いタグを持たせる**：`POST /api/attn/booking` を `{friend_id, surface}` に拡張し、**「予約/問い合わせが起きた面の粗い区分（例：lp_cta／phone／line_richmenu／line_miniapp／line_chat／instagram_dm／gbp／other）」を任意フィールドで受ける**。区分は**店主/導線側が既に知っている“どのボタン/どの面から来た予約か”＝新たな数字を作らない**（面の名札を1個付けるだけ）。`store.bookings` を `Set` から `Map(friend_id → {surface, ...})` 相当へ（surfaceなし＝従来どおり件数集計＝**後方互換**）。P10のtierと同じ器（Map化）に相乗りできる＝実装は軽い。
  - **(b) 効果台帳・原因別成果を“決断面構成”でも出す**：`cause-outcomes`／`change-outcomes` を件数（従来）＋**“決断面の内訳”**でも返す（例：この打ち手の後、LP内CTA予約は減ったが LINEリッチメニュー予約が増えた＝**決断が減ったのでなく“面が移った”**を並べて見せる）。決断面が移った時に「LP改善が効かなくなった」という誤読を防ぐ注意書きを添えられる。
  - **(c) “決断面が計測範囲の外”のものは正直に other/unknown で見せる**（P9(b)と同じ“正直な過少”の思想）。GBP予約ボタンや電話や外部予約サイトでの決断は、面の名札が取れないなら**推測で埋めず unknown**にする＝数字を作らない鉄則の安全側。生の外部プラットフォーム連携（GBP/IG API結合・電話計測）の採否は**同意/特商法論点＝見廻り(lp-mimawari)へ申し送り**。
- **検証方法**：同一の打ち手で「**LP内CTA予約が減り・LINEリッチメニュー予約が増える（＝決断面の移動）**」来訪群を作り、①`surface`なしの既存bookingが後方互換で壊れず従来の件数集計に一致するか、②**件数台帳は「横ばい」・決断面台帳は「LPからLINEへ移動」と出し分けられるか**、③テナント越境RLS・同意ゲートを面別集計でも踏襲するか、④P10のtierと同居させても衝突しないか（同じMap器）をE2Eで確認（メインターミナル領分・1スタジオ目本番化時。P7/P8/P9/P10実機テストと同じ群で。friend_idの成果に名札を1個足す形＝実装は軽い）。
- **優先度**：**P11（中）**——「面がどこに移っても測る」という Loku Tuning の**定義そのもの**に直結。2026年は主戦場3面（GBP/LINE/Instagram）で決断面が同時に“プラットフォーム内側・会話寄り”へ動いており、面ブラインドのままだと**「決断が減った」と「決断面が移った」を店主が区別できない**＝改善判断を誤らせる。実名結合(friend_id)が恒久アンカーで名札の後埋めが軽い＝実装コスト小。判断はDaiya。
- **位置づけ**：ITP→P3・LTP→P5 が「**何を測るか（What）**」、bfcache→P7・prerender→P8 が「**いつ数えるか（When）**」、identity fragmentation→P9 が「**誰の来訪か（Who）**」、value-based→P10 が「**どれだけの価値か（How-much）**」の起源だったのに対し、**決断面の移動（zero-click/walled garden）→P11 は「その決断は“どの面”で起きたか（Where）」の起源**。計測土台の第5の軸。**起源地図が What/When/Who/How-much/Where の5軸で揃った回**。

## 追加の種（2026-07-26・目付第11回巡回からの還流）

**前提**：以下は実装照合表（P0-P3済）・P5（起源クリックID非依存）・P3補遺(AFP)・P6（max_scroll_pct）・P7（bfcache復帰）・P8（先読み）・P9（複数匿名IDの束ね）・P10（成果の価値ティア）・P11（決断面surface）とは**重複しない新規種P12**。起源地図5軸(What/When/Who/How-much/Where)が一巡したので、鉄則どおり新軸を無理に増やさず**ビート2/engaged-time堅牢化の深掘り**（＝carried-over宿題「visibilitychange多重発火・タブ復帰時のengagementリセット扱い」）へ舵。ライフサイクル3点(P0離脱/P7bfcache/P8先読み)の**残る一角＝“ページ遷移を伴わないタブ/アプリ切替（可視トグル）の時計”**に当たった。**コードは触っていない。**

### 【P12・新規種】タブ/アプリを短く離れて戻った時に「隠れていた秒」が滞在秒(active_sec)に混入するのを塞ぐ（可視復帰時に lastTick をリセット／dt をクランプ）
- **現象**：`tick()`（index.html 342-349行）は毎回 `dt=(now-lastTick)/1000; lastTick=now;` で経過秒を出し、`activeGate=(可視&&前面&&25秒以内に操作)` なら `totalActive+=dt`。ところが **`lastTick` はタブ/アプリを離れて戻る境目でリセットされない**。主戦場のLINE内ブラウザ(iOS)は**裏に回るとJS（時計刻み）が数秒の猶予後に凍る**（実測A：約20秒バックグラウンド→戻すとカウンタは戻ってから再開）。→ ユーザーが通知を**15秒**チラ見して戻ると、復帰直後の刻みが `dt≈15秒`（凍結中の経過）を持ち、離脱直前に操作していれば無操作ゲート(25秒=IDLE_MS)を通り抜け、**その15秒が「読んでいた時間」に加算**されうる（例えると：店員が別室に呼ばれている間、滞在ストップウォッチを止め忘れ、戻った瞬間に居なかった数秒を読了時間に足してしまう）。
- **現物確認（当たり＝過剰批判はしない・現物読みで“既に堅い部分”を切り分け・7回連続）**：(1) 裏に居る間に刻みが発火しても**可視ゲート(`document.visibilityState==='visible'&&hasFocus`・346行)で秒は積まれない**＝“裏で数え続ける”水増しは既に防御済み。(2) **25秒以上の離席は無操作ゲート(`now-lastActivity<IDLE_MS`・347行)が弾く**＝長時間離席は安全。よって漏れは「**25秒未満の往復1回ごとの、凍結中の数秒**」に限定＝**大穴ではなく“塵積”の防御種**。ただし主戦場LINE内は通知/アプリ切替の短い往復が頻繁ゆえ、塵積が効く。
- **他種との非重複（実装照合の要）**：P0（離脱時flush＝出口の“送信”）・P7（bfcache復帰＝“戻る操作での再読込”時の新ビュー計上/per-viewカウンタリセット）・P8（先読み活性化ゲート）とは別レイヤー。**P7の `pageshow`/`event.persisted` はタブ/アプリ切替では発火しない**（ページ遷移を伴わないため）。P12は“同一ページのままの可視トグル”の**時計(dt)**だけを対象＝別経路。実装時は「P7のbfcache復帰リセット」と「P12の可視復帰リセット」が同一往復で二重に走らないことだけ確認すればよい。
- **根拠URL（機構=S、実測=A、物差し=A/B、現物=目付grep）**：
  - Chrome for Developers「Heavy throttling of chained JS timers（Chrome 88〜）」（S・背景タブで setTimeout を強く間引く/5分以上隠れると毎分1回・403は検索経由）https://developer.chrome.com/blog/timer-throttling-in-chrome-88
  - MDN「Window: setTimeout()」背景タブのクランプ規定（S）https://developer.mozilla.org/en-US/docs/Web/API/Window/setTimeout
  - Apple Developer Forums「Preventing JavaScript from Stopping in Safari When It Goes into the Background」（A・実測：iOSはバックグラウンドでJS停止・戻ると再開）https://developer.apple.com/forums/thread/777860
  - 物差し：Parse.ly「Engaged Time」heartbeatで“アクティブに関与中の時間だけ”集計（A）https://www.parse.ly/glossary/engaged-time/ ／ Chartbeat 同旨 https://help.chartbeat.com/hc/en-us/articles/360045890913-User-Engagement-Tracking-Methodology ／ GA4 engagement time＝“アクティブ前面タブの時間・背景タブ除外・止めたら一時停止”（Analytify B）https://analytify.io/track-user-engagement-time-in-google-analytics/
  - 現物: loku-tuning-plugin/index.html tick() 342-349行（`dt=(now-lastTick)/1000; lastTick=now; if(activeGate) totalActive+=dt`）・可視/無操作ゲート 346-348行・visibilitychange は hidden時のflushのみ 475行（可視復帰のハンドラなし）
- **対策案（コード無変更・設計材料）**：
  - **(a) 可視復帰時に時計を取り直す（業界標準の“pause/resume”に合わせる）**：`document.addEventListener('visibilitychange', …)` の**可視化(visible)側**で `lastTick=Date.now();`（必要なら `vel`/`velSmooth` も0に）＝**隠れていた間を dt に入れない**。GA4/Parse.ly/Chartbeat/Riveted/Marfeel が全て採る「隠れたら止め、戻ったら再開」の現物版。既存の hidden時flush(475行)に visible時reset を1行足す形＝軽い。
  - **(b) もしくは dt を刻み間隔でクランプ（頭打ち）**：`var dt=Math.min((now-lastTick)/1000, TICK/1000*2)` のように**1刻みで乗る秒に上限**を設ける＝凍結明けの巨大 dt を機械的に頭打ち。(a)より雑だが取りこぼしにくい保険。(a)と併用可。
  - **(c) `focus`/`blur`(327-328行 hasFocus)との整合**：PC等でタブは可視のままウィンドウ非フォーカスの場合も、focus復帰時に同様に `lastTick` を取り直すと二重の穴を塞げる（活性判定は既に hasFocus を見ているので、時計リセットだけ足りない）。
- **検証方法**：実機E2E（メイン領分・1スタジオ目本番化時。P7/P8/P9/P10/P11のライフサイクル/結合/価値/面 境界テストと同じ群で）。①**LINE内WKWebViewで「15秒アプリ切替→戻る」を往復**させ、active_sec と各box engagement が凍結中の秒を**拾わない**こと。②**25秒境界の前後（24秒 vs 26秒離席）**で挙動が正しく分かれること（24秒＝リセットで加算なし・26秒＝従来どおり無操作ゲートで停止済み）。③**P7のbfcache復帰テストと同じ往復群**で、可視復帰リセット(P12)とbfcache復帰リセット(P7)が二重に走らないこと。④P1(単調増加マージ)と衝突せず、途中flushが飛んでも巻き戻らないこと。
- **優先度**：**P12（低〜中）**——防御的リファイン。既存の可視ゲート＋25秒無操作ゲートで“最悪の水増し”は防げており、漏れは「25秒未満の往復ごとの数秒」に限定。ただし主戦場LINE内(iOS)は短い往復が頻繁で塵積が効き、engagement(読了率)＝タグ発火の閾値判定の分子を押し上げるため、**素通り客を「検討度が高い」と誤タグ付け→店主の初回メッセージ空振り**につながる。旧Universal Analyticsの“放置タブ込み滞在の水増し”と同型の穴。実装1〜数行で軽い。判断はDaiya。
- **位置づけ**：起源地図5軸(What=P3/P5・When=P7/P8・Who=P9・How-much=P10・Where=P11)が一巡した後、**新軸ではなく「When軸(いつ数えるか)の深掘り／ライフサイクルの残る一角」**として着地。P0(離脱=出口)・P7(bfcache=戻る入口)・P8(先読み=正面入口)が“ページの一生の入退場”を塞ぐのに対し、**P12は“滞在中に一瞬席を外して戻る”という往復の時計**を塞ぐ＝ライフサイクル4点目。「ブラウザの省電力最適化（背景タブ凍結）が、皮肉にも“戻った瞬間の水増し”という計測の穴を生む」＝bfcache(P7)・先読み(P8)と同じ“最適化が定義を揺らす”構図の3例目。

## 追加の種（2026-07-29・目付第12回巡回からの還流）

**前提**：以下は実装照合表（P0-P3済）・P5（起源クリックID非依存）・P3補遺(AFP)・P6（max_scroll_pct）・P7（bfcache復帰）・P8（先読み）・P9（複数匿名IDの束ね）・P10（成果の価値ティア）・P11（決断面surface＝bookingの“着地面”）・P12（可視復帰の時計）とは**重複しない新規種P13**。起源地図5軸(What/When/Who/How-much/Where)が一巡した後の宿題「**新軸を無理に足さず“軸の交差”を掘る**」の初回として、**Where（P11＝決断がどの面で起きたか）×Who（P9＝誰の来訪として貼り合わせるか）**の交点を掘った。ビート3（決断面の移動）とビート2（クロスチャネルID解決＝PostHog帰属Explorer / deterministic vs probabilistic）を入口に、現物 app.mjs の**ジャーニー(journey)層と成果(booking)層**をgrepして当たった。**コードは触っていない。**

### 【P13・新規種／軸の交差 Where×Who】決断面(surface)を「per-人の来訪ジャーニー」に串刺しし、friend_journey と booking に共通の surface 軸を通して“面の道のり(surface path)”を実名1本で描けるようにする
- **現象**：Loku Tuningの戦略は「実名来訪者が決断する面を、面がどこに移っても測る」。P11で「**決断が“着地”した面**」（bookingの点）を種にしたが、**その面を per-人の“順路”（線）として描く軸が、ジャーニー側に無い**。2026年は主戦場3面（GBP／LINE／Instagram）で決断面が同時に移動し（GBPは native Chat→WhatsApp/SMS・予約は外部システム直結／LINEはリッチメニュー→ミニアプリで内製・7月課金化／Instagramは bio がDM/予約へのルーティング層化）、一人の客が**複数の面を跨いで**決断に至る（例えると：田中さんが「GoogleでLive店情報を見て→LPで料金を読んで→LINEのメニューから予約」と“売り場を順に回って最後の窓口で決めた”のに、台帳には「予約が入った」だけが残り“回った順路”が空欄）。
  - **現物確認①（目付がgrep）＝“誰の来訪か”の背骨は既にあるが“面”の軸が通っていない**：`GET /api/attn/journey?friend_id=`（app.mjs 373-401行）は、ある friend_id に結合された全セッションを**同意ゲート(380行)＋テナントRLS(377行)**を踏まえて束ね、各行に `entry_query`/`entry_pos`/`device`（392行・どう来たか）・`box_engagement`（どこを読んだか）・`exit_box`（389/397行・どこで離脱か・行動ベースで予約と独立）・来る前のサチコ要約（398行）まで載せる＝**per-人のジャーニー(friend_journeyビュー相当)は既に堅い**。だが**どの行にも「決断面(surface)」の区分が無い**。成果側 `POST /api/attn/booking`（429-433行）も `store.bookings.add(d.friend_id)`＝**面ブラインド（P11で指摘済み・未実装）**。→ **P9（人の束ね）とP11（決断面）は別々に存在するだけで、“面(surface)”という共通軸で交差していない**。
  - **現物確認②（当たり＝過剰批判はしない・現物読みで“既に堅い部分”を切り分け・8回連続）**：(1) ジャーニーは**per-人で束ね済み＋同意ゲート(380)＋RLS(377)**＝プライバシー安全に「誰の」が引ける（P9の背骨は当たり）。(2) `entry_query`/`entry_pos`/`device`＋サチコ要約で「**どう来たか**」の文脈は一部取れている（283-288/398行）。(3) 起源(referrer/UTM)の紐付けは**既にP5が受け持つ別種**＝ここでは二重計上しない。(4) merge(323-357行)の tag 後埋め(350行)で「名乗る直前の1匿名IDまで」は結合済み＝P9(a)の per-人束ねが前提として効く。よってP13の射程は「**“決断面(surface)”という区分が booking にも journey にも無く、P9とP11が“面”で交差していない**（人の背骨に面の軸が刺さっていない）」1点に絞る。
  - **業界の物差し（クロスチャネル・スティッチング／deterministic vs probabilistic）**：ウォールドガーデン/Cookie消滅で**顧客の道のりの42〜65%が不可視**（Improvado/Hashmeta B・数字は媒体差＝恒久採用しない）。面またぎの順路を描くID結合は**確定的(deterministic＝本人が同じ鍵=ログイン/ハッシュemail/電話を示した確証)**と**推測的(probabilistic＝IP/デバイス指紋/行動の統計推定)**の2系統で、確定的は精度が高いが「多くの事業で解けるのは全トラフィックの1割未満」の目安、推測的は射程が広いが**近年GDPRで“同意ゲート無しの人の束ね”として否定されつつある**（Herm.io/FlexyConsent B）。業界標準ツール(PostHog Session Attribution Explorer beta・A)は面またぎ順路を**チャネル×referrer×UTMの“帰属モデル(推測)”で繋ぐ**。**Lokuは友だち追加＝本人の行為で得た“確定的アンカー(friend_id)”ゆえ、推測もハッシュemailの授受もなしに面またぎ順路を1本で描ける**——それを実際に描くのがP13。
- **根拠URL（現物＝目付grep・機構/潮流＝S/A、数字＝B）**：
  - 現物: loku-tuning-plugin/handoff-demo/app.mjs（journey 373-401行・同意ゲート380/RLS377/entry 392/exit 389,397/サチコ398・booking 429-433行・merge 323-357行・tag後埋め350行）
  - Similarweb「Zero-Click Marketing 2026」（A・58%超ノークリック＝決断がプラットフォーム内で完結） https://www.similarweb.com/blog/marketing/geo/zero-click-marketing/
  - LINE Developers「LINEミニアプリ×公式アカウント」（S・チャット内決断面の一次） https://developers.line.biz/ja/docs/line-mini-app/service/line-mini-app-oa/ ／ LINE Developers News 2026（S・Messaging API作成のリッチメニューで表示/クリック統計取得可＝面の可視化が一次で進む） https://developers.line.biz/en/news/2026/
  - PostHog「Marketing analytics / Session Attribution Explorer」（A・面またぎ帰属を“モデル”で繋ぐbeta＝Lokuの確定的結合との対比） https://posthog.com/docs/web-analytics/marketing-analytics
  - arXiv「The Identity Fragmentation Bias」（S・学術・IDの分裂が帰属/因果を系統的に歪める＝“面が増えるほど一人を一人と束ねる価値が上がる”の実証） https://arxiv.org/pdf/2008.12849
  - 業界数字（B・媒体差あり・恒久採用しない）：Improvado「Cross-Channel Attribution 2026」（道のりの42〜65%不可視） https://improvado.io/blog/cross-channel-marketing-analytics ／ Hashmeta「Identity Resolution stitching post-cookie」 https://hashmeta.com/blog/identity-resolution-stitching-customer-journeys-post-cookie/ ／ Herm.io（deterministic 1割未満・probabilistic の限界） https://www.herm.io/blog/the-truth-about-cross-device-identity-resolution-in-2025
- **対策案（コード無変更・設計材料）**：
  - **(a) journey行とbooking に共通の `surface` 軸（粗い区分）を通す**：`POST /api/attn/booking` を `{friend_id, surface}` に（＝P11(a)）、**加えて各セッション/journey行にも `entry_surface`（そのセッションに“どの面から来たか”）を任意フィールドで持たせる**。語彙は**P11と共有**（`lp_cta` / `line_richmenu` / `line_miniapp` / `line_chat` / `phone` / `gbp` / `instagram_dm` / `unknown`）。`entry_surface` は**LIFFの起動文脈（リッチメニュー/ミニアプリ経由か）・entry_query/referrer から導ける範囲**で埋め、導けない面は `unknown`。＝**新たな数字を作らず、既に取れている文脈に“面の名札”を付け直すだけ**。
  - **(b) friend_journey を“面の道のり(surface path)”でも返す**：`/api/attn/journey` の各行に `surface` を載せ、時系列（`started_at` 順）に並べれば「**この田中さんは gbp → lp_cta（LP料金を読む）→ line_richmenu（で予約）**」という**順路**が実名1本で描ける。P11の booking-surface（着地面）は**この順路の最後の駅**として自然に接続。
  - **(c) off-LP面は推測せず `unknown`・外部連携は見廻り申し送り（P9(b)/P11(c)と同じ“正直な過少”）**：GBPプロフィール閲覧・Instagram DMの会話・LINEチャット（リッチメニュー前）等、**Lokuの計測範囲の外で起きた面は、推測(probabilistic)で埋めず `unknown`**。それらを実データで結ぶには外部プラットフォームAPI連携＝**同意/特商法論点＝見廻り(lp-mimawari)へ申し送り**。確定的アンカー(friend_id)は“名乗った後”しか届かない＝友だち追加“前”の複数面順路は構造的天井（P9の7日揮発と同じ限界）を正直に見せる。
- **検証方法**：「同一人物が **GBP情報→LP→LINEリッチメニューで予約**」の面またぎ来訪群を作り、①`surface`/`entry_surface` なしの既存 journey/booking が**後方互換**で壊れないか、②`/api/attn/journey` が**面の順路（surface path）を実名1本で時系列に返せるか**、③off-LP面が推測で埋まらず `unknown` になるか、④テナント越境RLS・同意ゲートを面別でも踏襲するか、⑤**P11(booking-surface＝着地面)とP13(journey-surface＝順路)が同じ surface 語彙を共有し二重定義にならないか**（P10ティア・P11と同じMap器に相乗り）をE2Eで確認（メイン領分・1スタジオ目本番化時。P7/P8/P9/P10/P11/P12の境界テストと同じ群で）。
- **優先度**：**P13（中）**——「面がどこに移っても測る」という Loku Tuning の定義の**完成形（点→線）**。P11が「決断が着地した面」を成果に付けるのに対し、P13は**その面を per-人ジャーニーに串刺しして“順路”にし、P9の人の束ねと交差**させる＝**実名結合(friend_id)という確定的アンカーの強みを、面またぎ順路の描画で初めて活かす**。面ブラインド＋順路ブラインドのままだと「決断が減った」と「決断面が移った」を店主が区別できず改善判断を誤る。実装は「既に取れている文脈に面の名札を付け、journeyに1軸足す」＝軽い。judgment はDaiya。
- **位置づけ（起源地図の“交差”フロンティア初回）**：ITP→P3・LTP→P5＝What、bfcache→P7・prerender→P8・背景タブ凍結→P12＝When、identity fragmentation→P9＝Who、value-based→P10＝How-much、zero-click/walled garden→P11＝Where——5軸が一巡した後、**新軸を足さず「軸の交差」を掘る**という第10回以降の推奨に従った初回。今回の交点＝**Where×Who**（P11×P9）を、起源掘り「なぜ deterministic と probabilistic のID結合が生まれ、なぜ推測へ後退したか」で照らした。**“面(Where)が増えるほど、一人を一人と束ねる確定的アンカー(Who)の価値が上がる”**の交差点。次の交差候補＝Where×How-much（P11×P10＝どの決断面が高価値ティアを生むか）。

## 追加の種（2026-07-30・目付第13回巡回からの還流）

**前提**：以下は実装照合表（P0-P3済）・P5（起源クリックID非依存）・P3補遺(AFP)・P6（max_scroll_pct）・P7（bfcache復帰）・P8（先読み）・P9（複数匿名IDの束ね）・P10（成果の価値ティア）・P11（決断面surface＝bookingの“着地面”）・P12（可視復帰の時計）・P13（面の道のりsurface path＝journeyの“順路”）とは**重複しない新規種P14**。交差フロンティア第2回として、前回の Where×Who（P13）に続く次の交差候補＝**Where（P11＝どの面で決めたか）×How-much（P10＝その成果はどれだけの価値ティアか）**の交点＝**「どの決断面が高価値ティアを生むか」**を掘った。ビート3（決断面の移動）とビート2（広告界の value-based / revenue attribution）を入口に、現物 app.mjs の**効果台帳（cause-outcomes / change-outcomes）層**をgrepして当たった。**コードは触っていない。**

### 【P14・新規種／軸の交差 Where×How-much】効果台帳（cause-outcomes / change-outcomes）を、booking の surface(P11)×tier(P10) で交差集計する“別ビュー”でも出し、「どの決断面が高価値ティアを生むか」を実名クロスで答えられるようにする
- **現象**：P11で「決断が“着地”した面（surface）」、P10で「成果の価値ティア（体験/本契約/継続）」を別々の種として booking に載せる設計材料は用意した。だが**その2つを掛け合わせて「面×価値」を見せる出力が、効果台帳側に無い**。現物の効果台帳（`cause-outcomes`/`change-outcomes`）は成果を**「予約の“有無”という1ビット」でしか集計しておらず**、出力は単一の件数率（`booked_rate`/`booking_completed_rate`）だけ。結果、「**LINEリッチメニュー面は本契約（高価値）が多い／電話面は体験（低単価）どまり**」といった“面ごとの価値の質”が店主に見えない（例えると：予約台帳を「どの窓口で決めたか × どのランクの予約か」のマス目の表にすれば「LINE窓口は本契約が多い／電話は体験ばかり」と一目で分かるのに、今は“合計1列＝件数”に潰している）。
  - **現物確認①（目付がgrep）＝効果台帳の器は堅いが“面×価値”の軸が無い**：`GET /api/attn/cause-outcomes`（app.mjs 788-807行）は原因（離脱理由）別に `booked_rate = booked/n`（805行）を、`GET /api/attn/change-outcomes`（810-840行）は baseline/treatment 別に `booking_completed_rate = booked/visitors`（831行）を集計する。母数の成果判定は**すべて `store.bookings.has(fid)`（803/832行）＝予約の有無（1ビット）**。→ P10（tier）も P11（surface）も booking に“載せる種”はあるのに、**台帳の出力はその2軸を掛け合わせない**＝P11とP10が“面×価値”で交差していない。
  - **現物確認②（当たり＝過剰批判はしない・現物読みで“既に堅い部分”を切り分け・9回連続）**：(1) 効果台帳は**同意ゲート(793行)＋テナントRLS(797行)＋friend単位の重複除外（seen Set・792行）**で集計＝プライバシー安全に「原因別/変更別の成果」が引ける（台帳の器は当たり）。(2) **因果は行動ベースで予約から独立**（causal.mjs 25行／app.mjs 224行コメント）＝成果に価値/面の軸を足しても因果推定は汚れない設計（当たり）。(3) `surface` という語は既に app.mjs にあるが、それは `/api/attn/product-funnel?surface=`（483-493行）＝**自社画面（オンボ/管理）のドッグフーディング用**の別名前空間で、booking の決断面(P11)とは無関係＝**二重定義しない**。(4) P10（tier）・P11（surface）・P13（journeyの順路）は**入力側/順路側の種**＝P14は**“効果台帳の出力側”で掛け合わせる集計ビュー**という別レイヤー＝非重複。よってP14の射程は「**効果台帳の“出力”が単一の件数率で、booking の surface×tier を掛け合わせる“別ビュー”が無い**」1点に絞る。
  - **業界の物差し（件数→価値・面別価値）**：広告界は **CPA/CVR（件数）→ ROAS/value-based（価値）**へ物差しを移してきた（同じ件数でも“体験5千円”と“本契約50万円”を区別しないと junk leads を“改善”と誤読する）。到達点が **Google Ads「コンバージョン値ルール」＝成果の価値を location/device/audience 別に auction 時点で調整**（S）＝「価値は面・セグメントで一様でない」を広告基盤が公式化。二次では「revenue attribution beats conversions（チャネルで AOV が違う時は件数でなく金額で測る）」「average deal size by channel（どの経路が大口/小口を連れるか）」「予約業は booking value by source が“どの経路が高価値予約を生むか”を明かす」が定着（すべてB・数字は媒体差＝恒久採用しない）。**Loku は friend_id（確定的アンカー）に tier(P10) と surface(P11) の両名札を載せられるため、業界が推測的 revenue attribution で苦労する「どの面が高価値を生むか」を推測なしの実名クロス集計で出せる**——それを効果台帳に通すのがP14。
- **根拠URL（現物＝目付grep・機構＝S、数字＝B）**：
  - 現物: loku-tuning-plugin/handoff-demo/app.mjs（cause-outcomes 788-807行・`booked_rate` 805・consent793/RLS797/dedup792・成果判定 803／change-outcomes 810-840行・`booking_completed_rate` 831・成果判定 832／booking 429-433行＝surface/tierなし／因果独立 causal.mjs 25行・app.mjs 224行コメント／別名前空間 surface＝product-funnel 483-493行）
  - Google Ads Help「コンバージョン値ルール」（S・価値を location/device/audience 別に auction 時点で調整） https://support.google.com/google-ads/answer/10518330 ／「Maximize conversion value / Target ROAS」（S・件数でなく価値を最適化する一次概念） https://support.google.com/google-ads/answer/7684216
  - 業界数字/物差し（B・媒体差あり・恒久採用しない）：Factors「Revenue attribution」/ Kickbite「Revenue beats conversions」（AOVがチャネルで違う時は金額で測る） https://www.factors.ai/blog/what-is-revenue-attribution ／ Fullcast「Channel revenue attribution / average deal size by channel」 https://www.fullcast.com/content/channel-revenue-attribution/ ／ RateGain「booking value by source」（予約業版・どの経路が高価値予約を生むか） https://rategain.com/blog/what-is-a-direct-booking/ ／ LayerFive「ラストクリックの締め面偏重バイアス 2026」 https://layerfive.com/blog/ecommerce-attribution-beyond-last-click/
- **対策案（コード無変更・設計材料）**：
  - **(a) 効果台帳に surface(P11)×tier(P10) を任意の集計軸で足す**：`cause-outcomes`/`change-outcomes` の集計 rec に、booking に付いた `surface`（P11の語彙 `lp_cta`/`line_richmenu`/`line_miniapp`/`line_chat`/`phone`/`gbp`/`instagram_dm`/`unknown`）と `tier`（P10の語彙 `trial`/`contract`/`retention` 等・店主が既に持つ区分）を**第2・第3のグルーピングキーとして任意で追加**。P10/P11/P13と**同じ Map 器に相乗り**。**新しい数字は作らず、既に booking に付いた2名札を掛け合わせて数え直すだけ**。
  - **(b) 出力は「面×価値」のクロス表・件数台帳は後方互換で残す**：`{ surface, tier, n, booked, ... }` の行を返し、UIで「決断面（縦）×価値ティア（横）」のマス目に組む＝「line_richmenu × contract = n件 / phone × trial = n件」。**既存の件数率台帳（`booked_rate`/`booking_completed_rate`）は“別ビュー”としてそのまま残し**、tier/surface なしの旧集計は後方互換で一致させる（二重定義にしない）。
  - **(c) 生金額/決済/LTV結合はしない“粗いティア止まり”（P10(c)踏襲）**：価値は**店主が既に持つ粗い区分（体験/本契約/継続）**まで。生の金額・決済額・LTV を成果価値に引き込む精緻化は**同意/特商法/景表の論点＝見廻り(lp-mimawari)申し送り**。面の外部データ（GBP/IG/電話の実測）連携も見廻り領分。
- **検証方法**：「**LP内CTAで体験（低ティア）予約が増え・LINEリッチメニューで本契約（高ティア）予約が減る**」面移動群を作り、①`surface`/`tier` なしの既存 outcomes が**後方互換**で壊れないか、②**件数台帳（`booked_rate`/`booking_completed_rate`）は横ばい/上昇に見えても、面×価値のクロス台帳では“高価値面の縮小”が出る**か（junk-leads型の誤判定を面レベルで捕まえる）、③テナント越境RLS・同意ゲートを面×価値集計でも踏襲するか、④**P10/P11/P13と同じ surface/tier 語彙・同じ Map 器を共有し二重定義にならないか**をE2Eで確認（メイン領分・1スタジオ目本番化時。P7〜P13の境界テストと同じ群で）。
- **優先度**：**P14（中）**——「面がどこに移っても測る」（Where）に「**その面はどれだけの価値を生むか**」（How-much）を重ねる交差の完成形。件数だけの台帳のままだと「体験ばかり増やし本契約を減らす打ち手」を“改善”と誤判定し（junk leads 同型）、決断面が移動している今は「本当は本契約を生んでいた面（守るべき窓口）」を「予約が減った」と誤読して店主が畳む空振りにつながる。実装は「既に付いた2名札を掛けて数え直し、別ビューで出す」＝軽い。judgment はDaiya。
- **位置づけ（起源地図の“交差”フロンティア第2回）**：ITP→P3・LTP→P5＝What、bfcache→P7・prerender→P8・背景タブ凍結→P12＝When、identity fragmentation→P9＝Who、value-based→P10＝How-much、zero-click/walled garden→P11＝Where——5軸一巡後の「軸の交差」フロンティアの第2回。前回 Where×Who（P13＝面の道のり）に続き、今回 **Where×How-much（P11×P10）**を、起源掘り「なぜ ROAS がわざわざ生まれたか＝件数(CPA)では価値の差が測れなかった」（How-muchの起源=value-based bidding の“裏面”）で照らした。**“面ごとに価値の質が違う（どの面が本契約を生むか）”**の交差点。次の交差候補＝When×Who（ライフサイクル端の取りこぼしが人の束ねをどう歪めるか）／How-much×Who（高価値客ほど束ねが効くか）。

## 追加の種（2026-07-31・目付第14回巡回からの還流）

**前提**：以下は実装照合表（P0-P3済）・P5（起源クリックID非依存）・P3補遺(AFP)・P6（max_scroll_pct）・P7（bfcache復帰）・P8（先読み）・P9（複数匿名IDの束ね）・P10（成果の価値ティア）・P11（決断面surface＝bookingの“着地面”）・P12（可視復帰の時計）・P13（面の道のりsurface path＝journeyの“順路”）・P14（面×価値の効果台帳）とは**重複しない新規種P15**。交差フロンティア第3回として、宿題どおり“Where以外”へ振り、次の交差候補＝**When（いつ数えるか＝ライフサイクル端の区切り）×Who（誰の来訪として束ねるか）**の交点＝**「同じ人が“いつ・何回”来直したか（来訪エピソードの数え上げ）」**を掘った。ビート2（OSS計測 Plausible の visits/views-per-visit・PostHog の identify/reset 跨ぎセッション継続）を入口に、現物 app.mjs の**セッション upsert 層と journey 層**をgrepして当たった。**コードは触っていない。**

### 【P15・新規種／軸の交差 When×Who】来訪エピソード（visit episode＝同じ人の“のべ訪問回数”と“間隔”）を、friend_id に紐づく一級単位として数えられるようにする
- **現象**：現物のセッション upsert は**「同一 anon×page は1行」**（app.mjs 271行のコメント）で、同じ人が日を分けて何度も来ても**同じ1行に畳まれる**。`started_at` は初回のみ（274行）、`last_seen_at` は collect のたび上書き（295行）、`active_sec` は単調増加マージ（293行・P1）で合算される。→ **再訪の“回数(frequency)”と“間隔(gap)”を数えるカウンタ／エピソード器が無い**ため、「別々に3回来てから予約した優良客」と「1回で予約した客」が**同じ“1訪問者”に潰れて**見え、再検討の厚み（買う気の強さ）が店主のレポートから消える（例えると：同じお客さんが3日連続で下見に来ても、来店台帳に“1人・合計滞在◯分”とだけ書かれ、“のべ3回来た”という熱意が記録に残らない）。`GET /api/attn/journey`（379-401行）は anon 行を列挙するが「人の再訪回数・最終来訪からの経過」は返さない。
  - **現物確認①（目付がgrep）＝セッション行の“両端”は持つが“回数”が無い**：`store.sessions` は `anon_id -> session` の Map（app.mjs 46行）で、upsert は「同一 anon×page は1行」（271行）。`started_at`（初回固定・274行）と `last_seen_at`（最新・上書き・295行）で“いつ来て・いつ最後に居たか”の両端は取れるが、**その間に“何回・いつ来直したか”のエピソード列が無い**＝翌日また来ても `started_at` は初回のまま・`last_seen_at` だけ進み・`active_sec` は合算＝**「別の来訪だった」という事実が消える**。`box_stats.revisits`（index.html 467行）は**箱の中の再表示**回数で、ページ級の再訪エピソードではない（別レイヤー）。
  - **現物確認②（当たり＝過剰批判はしない・現物読みで“既に堅い部分”を切り分け・10回連続）**：(1) `started_at`＋`last_seen_at` で recency（最終来訪からの経過）は anon 単位で導出可＝時間の両端は持っている（当たり）。(2) **P1単調増加マージ**で後着スナップショットが巻き戻さない（当たり）。(3) **P9で複数匿名IDを1人(friend_id)に束ねる**設計材料は別種で用意済み＝cross-anon の Who は非重複（P15は“束ねた人の上で回数を数える”上位レイヤー）。(4) **同意ゲート＋テナントRLS**を集計で踏襲済み（当たり）。よってP15の射程は「**同一人物の来訪エピソードの“回数(frequency)”と“間隔(gap)”を数える器が無く、翌日の再訪が同じ1行に潰れる**」1点に絞る。
  - **他種との非重複（実装照合の要）**：**P9＝複数“匿名ID”を1人に束ねる**（Who・別端末/7日TTL跨ぎの結合）／**P12＝1エピソード“内”の隠れ秒の混入**（When・時計の精度）／**P13＝journeyに“どの面(surface)”かの順路を刺す**（Where）——いずれとも別レイヤー。**P15＝“同じ人が何回・いつ来直したか”という<u>エピソードの数え上げ</u>**で、P9が束ねた「人」の上に、P12が精度化した「1回の時計」を、**“のべ回数・最終来訪・間隔”で並べ直す**位置づけ。P12の可視復帰リセット（同一ページ内の可視トグル）と、P15のエピソード境界（日をまたぐ等の“別来訪”の区切り）は別の境界＝実装時に同一往復で二重に走らないことだけ確認。
- **根拠URL（現物＝目付grep・機構＝A/S、数字＝B）**：
  - 現物: loku-tuning-plugin/handoff-demo/app.mjs（session upsert 271-296行・「同一anon×pageは1行」271／`started_at` 274／`last_seen_at` 295／`active_sec` 単調増加 293／`store.sessions` Map 46／journey 379-401行）・index.html（`getAnonId` 451-458・`anonId` 460／box `revisits` 467行）
  - Plausible Analytics v3.0.0（A・GitHub一次・「Total visits(sessions)」「Views per visit」を一級指標として別立て） https://github.com/plausible/analytics/discussions/5318 ／ CHANGELOG https://github.com/plausible/analytics/blob/master/CHANGELOG.md
  - PostHog（A・一次changelog・session replay を identify()/reset() を跨いで継続＝身元遷移でセッションを割らない設計） https://posthog.com/changelog ／ docs https://posthog.com/docs/session-replay
  - 業界数字/物差し（B・業態差あり・恒久採用しない）：マルチセッション購買＝中価格帯2〜4・高額帯5〜7回超／再訪客CVRは新規の2〜3倍 https://www.growthsuite.net/resources/shopify-conversion-rate/traffic-source-conversion/returning-visitor ／ RFM＝recency/frequency/velocityで買う気を採点 https://www.landbase.com/blog/how-to-weight-recency-vs-frequency-vs-intensity-in-email-signal-scoring ／ frequency signals https://www.saber.app/glossary/frequency-signals
- **対策案（コード無変更・設計材料）**：
  - **(a) collect 受け口で“エピソード境界”を検知して回数を持つ**：collect 時に「前回 `last_seen_at` から一定ギャップ（例：店主が持つ区分＝日をまたいだら別来訪）を超えて戻った」を検知し `visit_count++`／または `episodes: [{started_at, last_seen_at, active_sec}...]` の**エピソード列**をセッション行に持つ。**新しい数字は作らず、既にある時刻から“区切り”を数えるだけ**。P1単調増加は各エピソード内で維持。
  - **(b) journey に per-person の“のべ回数・最終来訪・間隔”を足す**：`GET /api/attn/journey` の返却に、その friend_id の**のべ訪問回数(visits)・最終来訪からの経過(recency)・平均間隔**を追加。UIで「この実名客は◯回来ていて、最後は◯日前」を店主に見せる。件数だけの既存 journey 行は後方互換で残す（別ビュー）。
  - **(c) 数字を作らない＝“ギャップ閾値”は店主の区分に寄せる／生LTVには踏み込まない**：エピソード境界の閾値は**店主が既に持つ常識（例：日をまたいだら別来訪）**に寄せ、恣意的な“セッション時間”を発明しない。生LTV/決済/来店実数との結合は**同意設計＝見廻り(lp-mimawari)申し送り**。
  - **(d) merge を跨いでエピソードを割らない（PostHog identify跨ぎと同思想）**：友だち追加（anon→friend 結合）の前後で“同一人物の来訪エピソード”を1本に保ち、「匿名の来訪」と「実名の来訪」に割れて二重計上しないようにする。P9の cross-anon 束ねと整合させる。
- **検証方法**：「**同一人物が日を分けて3回LPに来てから予約**」する来訪群を作り、①`visit_count`/エピソード器を入れても**既存の単一行集計が後方互換で壊れない**か、②`journey` が per-person で**のべ3回・最終来訪◯日前**を正しく返すか、③**merge を跨いでエピソードが割れない/二重計上しない**か（匿名2回＋実名1回が“のべ3回・1人”に束なるか）、④P1単調増加・P9束ね・同意ゲート・テナントRLSをエピソード集計でも踏襲するか、⑤**P12の可視復帰リセットとP15のエピソード境界が同一往復で二重に走らない**かをE2Eで確認（メイン領分・1スタジオ目本番化時。P7〜P14の境界テストと同じ群で）。
- **優先度**：**P15（中）**——データ破損の防御ではなく“新しく測れる価値”の enrichment。再訪の厚み（マルチセッション購買・RFMの frequency/recency）は買う気の強いシグナルで、Loku は実名アンカー(friend_id)ゆえ**推測なしに「この実名客はのべ何回・最後にいつ来たか」を名指しで店主に返せる**＝GA4等の匿名セッション集計にない強み。件数だけだと「3回下見した優良客」を見逃す。実装は「既にある時刻から区切りを数え、journey に足す」＝中程度。judgment はDaiya。
- **位置づけ（起源地図の“交差”フロンティア第3回）**：ITP→P3・LTP→P5＝What、bfcache→P7・prerender→P8・背景タブ凍結→P12＝When、identity fragmentation→P9＝Who、value-based→P10＝How-much、zero-click/walled garden→P11＝Where——5軸一巡後の「軸の交差」フロンティアの第3回。Where×Who（P13＝面の道のり）→Where×How-much（P14＝面×価値）に続き、今回は宿題どおり**Where以外**を主役に **When×Who（ライフサイクルの区切り × 人への束ね）**を、起源掘り「なぜ“セッション（30分無操作で区切る1回の訪問）”という単位が生まれたか＝サーバログには“訪問”の塊が無く人工的に組み立てた」で照らした。**“来訪という塊(episode)”を匿名の集計から実名の人に紐づけて数え直す**交差点。次の交差候補＝How-much×Who（高価値客ほど束ね/再訪が効くか＝価値ティアと結合・再訪頻度の相互作用）／When×How-much（再訪の厚みが価値ティアを予告するか）。

## 追加の種（2026-08-01・目付第15回巡回からの還流）

**前提**：以下は実装照合表（P0-P3済）・P5（起源クリックID非依存）・P3補遺(AFP)・P6（max_scroll_pct）・P7（bfcache復帰）・P8（先読み）・P9（複数匿名IDの束ね）・P10（成果の価値ティア）・P11（決断面surface＝bookingの“着地面”）・P12（可視復帰の時計）・P13（面の道のりsurface path＝journeyの“順路”）・P14（面×価値の効果台帳）・P15（来訪エピソード＝のべ回数/間隔）とは**重複しない新規種P16**。交差フロンティア第4回として、前回P15の締めが名指しした次候補どおり“How-muchを主役”に振り、**When（再訪の厚み＝P15のvisit_count/エピソード頻度）×How-much（その成果はどれだけの価値ティアか＝P10）**の交点＝**「何回も来直す“厚い”客ほど高価値ティア（本契約）になりやすいか」**を掘った。ビート2（OSS計測 PostHog Retention／Umami の cohort・retention＝返ってくる客をコホートで一級指標化）と広告界のRFM（recency/frequency/monetary）を入口に、現物 app.mjs の**効果台帳（cause-outcomes / change-outcomes）層**をgrepして当たった。**コードは触っていない。**

### 【P16・新規種／軸の交差 When×How-much】効果台帳（cause-outcomes / change-outcomes）を、booking の 再訪頻度(P15)×価値ティア(P10) で交差集計する“別ビュー”でも出し、「何回も来直す厚い客ほど高価値ティアを生むか」を実名クロスで答えられるようにする
- **現象**：現物の効果台帳は成果を**「予約の有無(1ビット)」だけ**で測る。`cause-outcomes`（app.mjs 788-807行）は原因コード別に `n` と `booked` を数え **`booked_rate`（805行）** を返すのみ、`change-outcomes`（810-840行）は baseline/treatment の **`booking_completed_rate`（831行）** を返すのみ——どちらも `store.bookings.has(fid)`（802/830行）＝**予約が起きたか否か**しか見ない。→ **「何回来てから予約したか（再訪の厚み＝P15）」も「その予約がどのくらいの価値か（ティア＝P10）」も台帳に載っていない**ため、「**3回下見してから本契約した厚い優良客**」と「**1回で体験だけ予約した薄い客**」が**同じ“予約1件”に潰れて**見え、「**厚い再訪が高価値を予告する**」という買う気の一級シグナルが店主のレポートから消える（例えると：常連になった通行人が3日通ってから高いコースを契約しても、売上台帳には“予約1件”とだけ記され、“3回通うほど本気になった”という熱の勾配が残らない）。
  - **現物確認①（目付がgrep）＝成果が1ビットで、頻度軸もティア軸も無い**：`cause-outcomes` は `rec = { cause_code, cause_label, n, booked }`（800行）に `booked++`（802行）で加算し `booked_rate = booked/n`（805行）を出すだけ＝**予約の有無の率**。`change-outcomes` の `summarize` は `booked = [...set].filter(fid => store.bookings.has(fid)).length`（830行）→ `booking_completed_rate`（831行）＝同じく**有無の率**。**どちらの出力にも「その friend_id が何回来訪したか（visit_count／エピソード数＝P15）」でバケツ分けする軸も、「予約がどの価値ティアか（P10）」で層別する軸も無い**＝頻度と価値を掛け合わせる“クロス表”を出す口が台帳に無い。
  - **現物確認②（当たり＝過剰批判はしない・現物読みで“既に堅い部分”を切り分け・11回連続）**：(1) 台帳の**器は同意ゲート（794/821行）＋テナントRLS（797/824行）＋friend重複除外（seen Set 792行）**で集計され安全（当たり）。(2) **因果は行動ベースで予約（成果）と独立**（app.mjs 224行コメント・causal.mjs 25行）＝成果側にティア/頻度を足しても因果ロジックを汚さない（当たり）。(3) 頻度そのものを“数える器”は**P15が別種で用意済み**、価値ティアは**P10が別種で用意済み**＝P16は**両者を掛け直す下流の集計軸**であって新しい生データを作らない（当たり）。(4) 生金額/決済/LTVには踏み込まず**店主が既に持つ粗いティア＋粗い頻度バケツ**で足りる（当たり）。よってP16の射程は「**効果台帳が予約の有無(1ビット)しか持たず、再訪頻度(P15)×価値ティア(P10)でクロス集計する出力が無い**」1点に絞る。
  - **他種との非重複（実装照合の要）**：**P10＝成果の価値ティア（How-muchの単軸・ティアを“作る”側）**／**P14＝Where(面surface)×How-much(ティア)＝面×価値の台帳**／**P15＝When×Who＝来訪エピソードの“のべ回数/間隔”を数える器（頻度を“作る”側）**——いずれとも別レイヤー。**P16＝When(頻度＝P15が作った visit_count)×How-much(ティア＝P10が作った tier)** を**同じ効果台帳の第2・第3軸で掛け合わせる**位置づけ。P14が「面×価値」で掛けたのと**同じ台帳・同じ Map 器**を使うが、掛ける軸が**面(surface)ではなく再訪頻度(visit_count)**＝別クロス。P15が“頻度を数える器”を作り、P16がその頻度を“価値ティアと掛ける”下流の出し分け——実装時は **P10/P11/P13/P14/P15 と同じ surface/tier/visit_count 語彙・同じ Map 器に相乗り**させ二重定義しないことだけ確認すればよい。
- **根拠URL（現物＝目付grep・機構＝S/A、数字＝B）**：
  - 現物: loku-tuning-plugin/handoff-demo/app.mjs（`cause-outcomes` 788-807行・`booked_rate` 805／`change-outcomes` 810-840行・`booking_completed_rate` 831／`store.bookings.has(fid)` 802・830／同意 794・821／RLS 797・824／seen Set 792／因果は予約と独立 224行）・causal.mjs 25行
  - RFM（S・学術一次・frequency/recency が monetary value を予告するの定式化＝Bult & Wansbeek 1995 "Optimal Selection for Direct Mail", Marketing Science／Pareto 80/20 の裏付け） https://www.techtarget.com/searchdatamanagement/definition/RFM-analysis
  - PostHog Retention（A・一次docs・first-time/recurring retention・new vs returning を anti-cohort で層別＝返ってくる客をコホートで一級指標化） https://posthog.com/docs/product-analytics/retention
  - Umami（A・GitHub一次・v3.0.0 で cohort 導入「共通イベントを持つ利用者群を経時追跡」・v3.2.0=2025-06-24 に Retention report） https://github.com/umami-software/umami/releases
  - 業界数字/物差し（B・業態差あり・恒久採用しない）：再訪客CVRは新規の2〜3倍（〜9x購買可能性）・既存客成約60〜70% vs 新規5〜20%・マルチセッション購買＝中価格帯2〜4/高額帯5〜7回超 https://www.growthsuite.net/resources/shopify-conversion-rate/traffic-source-conversion/returning-visitor ／ RFM 2026＝frequencyは習慣化/ロイヤルティの予告子 https://www.digitalapplied.com/blog/rfm-segmentation-2026-ecommerce-customer-framework
- **対策案（コード無変更・設計材料）**：
  - **(a) 効果台帳に visit_count(P15) を離散バケツで第2軸、tier(P10) を第3軸として任意で足す**：`cause-outcomes`／`change-outcomes` の集計時に、その friend_id の **再訪回数を店主区分の粗いバケツ（例：1回／2〜3回／4回以上）** に落として層別し、成果を **予約有無だけでなく価値ティア（体験/本契約/継続）** でも数える。→ 「**4回以上来た群の本契約率 vs 1回群**」のクロス表を返せる。**新しい数字は作らず、P15が数えた頻度とP10が付けたティアを掛け直すだけ**。
  - **(b) 件数率は後方互換で残す（別ビュー）**：既存の `booked_rate`（805行）・`booking_completed_rate`（831行）は**そのまま残し**、頻度×ティアのクロスは**任意パラメータ付きの別ビュー**として足す。`visit_count`／`tier` を持たない既存 booking は従来どおり集計されること。
  - **(c) “厚い再訪→高価値”を実名で見分ける＝junk-leads の逆側も捕捉**：件数だけだと「浅い1回客ばかり増やす打ち手」を改善と誤判定しうる（P10の指摘）。P16は逆に「**厚い再訪客が本契約に化ける**」打ち手を、実名アンカー(friend_id)で**推測なしに**浮かせる。「3回通った人ほど高ティア」を店主に名指しで返せる。
  - **(d) 数字を作らない＝頻度バケツ閾値は店主区分／生LTVには踏み込まない**：頻度バケツの境目は**店主が既に持つ常識**（RFM もそもそも quintile＝相対分位で絶対値を発明しない）に寄せ、恣意的な回数しきい値を作らない。生LTV/決済/来店金額との結合は**同意設計＝見廻り(lp-mimawari)申し送り**。P10/P11/P13/P14/P15 と同じ surface/tier/visit_count 語彙・同じ Map 器に相乗りし二重定義しない。
- **検証方法**：「**1回で予約**」「**3回来てから予約（厚い）**」「**3回来て未予約**」の3群を作り、①`visit_count`／`tier` を持たない既存 booking で集計しても **`booked_rate`／`booking_completed_rate` が後方互換で壊れない**か、②頻度バケツ×ティアのクロスで「**4回以上群の高ティア率＞1回群**」を正しく出し分けるか（件数率は横ばいでも厚い群の高価値を捕捉）、③**merge(P9) を跨いで頻度が割れない**（匿名2回＋実名1回が“のべ3回・1人”として同じバケツに入る）か、④**テナント越境RLS・同意ゲート**を頻度×価値集計でも踏襲するか、⑤**P10/P11/P13/P14/P15 と同じ Map 器・語彙**で二重定義せず衝突しないかをE2Eで確認（メイン領分・1スタジオ目本番化時。P7〜P15の境界テストと同じ群で。tier/visit_count は既存 booking への“任意の後埋め名札”＝実装は軽い）。
- **優先度**：**P16（中）**——データ破損の防御ではなく“新しく測れる価値”の enrichment。RFM の「**frequency（何回来たか）が monetary value（どれだけの価値になるか）を予告する**」は通販が郵送コストを削るために発見した経験則で、Loku は**実名アンカー(friend_id)ゆえ匿名コホート推定ではなく「この実名客はのべ◯回来て、結果◯ティアになった」を名指しで束ねられる**＝GA4等の匿名 retention コホートにない強み。件数だけだと「厚い再訪の優良客」も「浅い1回客」も同じ“予約1件”に潰れる。実装は「P15の頻度とP10のティアを既存台帳で掛け直す」＝中程度。judgment はDaiya。
- **位置づけ（起源地図の“交差”フロンティア第4回）**：ITP→P3・LTP→P5＝What、bfcache→P7・prerender→P8・背景タブ凍結→P12＝When、identity fragmentation→P9＝Who、value-based→P10＝How-much、zero-click/walled garden→P11＝Where——5軸一巡後の「軸の交差」フロンティアの第4回。Where×Who（P13）→Where×How-much（P14）→When×Who（P15）に続き、今回は前回P15の締めが名指しした次候補どおり**How-muchを主役**に **When×How-much（再訪の厚み × 価値ティア）**を、起源掘り「なぜRFM＝“頻度が価値を予告する”は生まれたか＝通販/ダイレクトメールが“全員に郵送するとコストで潰れる”ので過去の購買頻度で当てる必要から Bult & Wansbeek 1995 が最適選抜を定式化」で照らした。**“厚い再訪”という買う気のシグナルを、匿名コホートの近似でなく実名の人に紐づけて価値と掛け直す**交差点。残る交差候補＝**How-much×Who**（高価値客ほど束ね/結合が効くか＝価値ティアP10 × 結合P9）／**Where×When**（面×ライフサイクル区切り）。


## 追加の種（2026-08-02・目付第16回巡回からの還流）

**前提**：以下は実装照合表（P0-P3済）・P5（起源クリックID非依存）・P3補遺(AFP)・P6（max_scroll_pct）・P7（bfcache復帰）・P8（先読み）・P9（複数匿名IDの束ね）・P10（成果の価値ティア）・P11（決断面surface＝bookingの“着地面”）・P12（可視復帰の時計）・P13（面の道のりsurface path＝journeyの“順路”）・P14（面×価値の効果台帳）・P15（来訪エピソード＝のべ回数/間隔）・P16（頻度×価値の効果台帳）とは**重複しない新規種P17**。交差フロンティア第5回として、前回P16の締めが名指しした残り候補どおり、かつ「4回離した決断面(Where)を主役に戻す」テーマローテーション指示どおりに **Where（P11＝決断がどの面で起きたか）×When（P15＝何回目の来訪で起きたか）** の交点＝**「決断面は再訪を重ねるほどどこへ移るか＝どの面がどの来訪回で本予約を決めるか」**を掘った。ビート3（決断面の移動）とビート2（マルチタッチ・アトリビューション＝first-touch/last-touchで面が変わる）を入口に、現物 app.mjs の**効果台帳（cause-outcomes / change-outcomes）層**をgrepして当たった。**コードは触っていない。**

### 【P17・新規種／軸の交差 Where×When】効果台帳（cause-outcomes / change-outcomes）を、booking の 決断面(surface=P11)×再訪頻度(visit_count=P15) で交差集計する“別ビュー”でも出し、「決断面は来訪を重ねるほどどこへ移るか（どの面がどの来訪回で予約を決めるか）」を実名クロスで答えられるようにする
- **現象**：現物の効果台帳は成果を**「予約の有無(1ビット)」だけ**で測る。`cause-outcomes`（app.mjs 788-807行）は原因コード別に `n` と `booked` を数え **`booked_rate`（805行）** を返すのみ、`change-outcomes`（810-842行）は baseline/treatment の **`booking_completed_rate`（831行）** を返すのみ——どちらも `store.bookings.has(fid)`（802/830行）＝**予約が起きたか否か**しか見ない。→ **「その予約がどの面で決まったか（決断面surface＝P11）」も「何回目の来訪で決まったか（visit_count＝P15）」も台帳に載っていない**ため、「**初回にLP内CTAで即決した客**」と「**3回下見してから4回目にLINEリッチメニューで決めた客**」が**同じ“予約1件”に潰れて**見え、「**面は再訪を重ねるほどLPからLINE（会話面）へ移る**」という決断面の移動そのものが店主のレポートから消える（例えると：常連が3日通ってから店頭でなくLINEのメニューから予約しても、売上台帳には“予約1件”とだけ記され、“通うほど決める場所が店頭からスマホの中へ移った”という導線の変化が残らない）。
  - **現物確認①（目付がgrep）＝成果が1ビットで、面軸も来訪回軸も無い**：`cause-outcomes` は `rec = { cause_code, cause_label, n, booked }`（800行）に `booked++`（802行）で加算し `booked_rate = booked/n`（805行）を出すだけ＝**予約の有無の率**。`change-outcomes` の `summarize` は `booked = [...set].filter(fid => store.bookings.has(fid)).length`（830行）→ `booking_completed_rate`（831行）＝同じく**有無の率**。**どちらの出力にも「その予約がどの決断面(surface＝P11)で起きたか」で分ける軸も、「何回目の来訪(visit_count＝P15)で起きたか」でバケツ分けする軸も無く**、面と来訪回を掛け合わせる“クロス表”を出す口が台帳に無い。
  - **現物確認②（当たり＝過剰批判はしない・現物読みで“既に堅い部分”を切り分け・12回連続）**：(1) 台帳の**器は同意ゲート（794/821行）＋テナントRLS（797/824行）＋friend重複除外（seen Set 792行）**で集計され安全（当たり）。(2) **因果は行動ベースで予約（成果）と独立**（app.mjs 224行コメント・causal.mjs 25行）＝成果側に面/来訪回を足しても因果ロジックを汚さない（当たり）。(3) 決断面そのものを“付ける器”は**P11が別種で用意済み**、来訪回を“数える器”は**P15が別種で用意済み**＝P17は**両者を掛け直す下流の集計軸**であって新しい生データを作らない（当たり）。(4) off-LP面（GBP/電話/IG DM）は推測せず**unknown**で正直に（P11の見切りを踏襲）＝外部API連携・電話計測は**見廻り申し送り**（当たり）。よってP17の射程は「**効果台帳が予約の有無(1ビット)しか持たず、決断面(P11)×再訪頻度(P15)でクロス集計する出力が無い**」1点に絞る。
  - **他種との非重複（実装照合の要）**：**P11＝bookingに決断面surfaceを付ける（Whereの単軸・“着地面”を作る側）**／**P13＝journeyに面の順路(surface path)を刺す＝“1回の来訪の中での面の順番”**／**P14＝Where(面surface)×How-much(ティア)＝面×価値の台帳**／**P15＝When×Who＝来訪エピソードの“のべ回数/間隔”を数える器（頻度を作る側）**／**P16＝When(頻度)×How-much(ティア)＝頻度×価値の台帳**——いずれとも別レイヤー。**P17＝Where(面＝P11が作ったsurface)×When(来訪回＝P15が作ったvisit_count)** を**同じ効果台帳の第2・第3軸で掛け合わせる**位置づけ。P13の“面の順路”は**同一ジャーニー内**の面の並び（P13）だが、P17は**日をまたぐ別々の来訪エピソード（P15）ごとに“どの面で決めたか”**を並べる＝別クロス。P14/P16が同じ台帳・同じ Map 器で「面×価値」「頻度×価値」を掛けたのと**同じ台帳・同じ Map 器**を使うが、掛ける2軸が**面(surface)×再訪頻度(visit_count)**＝効果台帳クロス立方体（surface/tier/visit_count の3軸）の**残る一面**（P14=面×価値・P16=頻度×価値・P17=面×頻度で立方体が揃う）。実装時は **P10/P11/P13/P14/P15/P16 と同じ surface/tier/visit_count 語彙・同じ Map 器に相乗り**させ二重定義しないことだけ確認すればよい。
- **根拠URL（現物＝目付grep・機構＝S/A、数字＝B）**：
  - 現物: loku-tuning-plugin/handoff-demo/app.mjs（`cause-outcomes` 788-807行・`booked_rate` 805／`change-outcomes` 810-842行・`booking_completed_rate` 831／`store.bookings.has(fid)` 802・830／同意 794・821／RLS 797・824／seen Set 792／因果は予約と独立 224行）・causal.mjs 25行
  - マルチタッチ・アトリビューション（A・first-touch と last-touch では“クレジットを受ける面”が違う＝面は来訪/接点を重ねるほど移る、が業界の出発点。1990年代末last-click100%→2000年代半ばに他接点も貢献と認識→first/last rule-based→MTA） https://www.nielsen.com/insights/2019/methods-models-a-guide-to-multi-touch-attribution/
  - McKinsey Consumer Decision Journey / loyalty loop（B・検討は探索→再訪→決定と面をまたいで進み、ロイヤルティ段階では決断面がループ内側＝会話/直接面へ寄る） https://umbrex.com/resources/frameworks/marketing-frameworks/mckinsey-consumer-decision-journey-loyalty-loop/
  - 業界物差し（B・業態差あり・恒久採用しない）：オムニチャネルは「探索→再訪→遅延決定を面をまたいで繰り返す」・再訪ほど評価/決定フェーズの面へ予算/接点が移る https://juiceddigital.com/omnichannel-customer-journey/ ／ RFMのrecency/frequencyはロイヤルティ・チャネル選好の予告子 https://www.omniconvert.com/blog/rfm-model/
- **対策案（コード無変更・設計材料）**：
  - **(a) 効果台帳に surface(P11) を第2軸、visit_count(P15) を離散バケツで第3軸として任意で足す**：`cause-outcomes`／`change-outcomes` の集計時に、その予約が**どの決断面(lp_cta/line_richmenu/line_miniapp/phone/instagram_dm/gbp/unknown＝P11の語彙)**で起きたかと、その friend_id の**再訪回数を店主区分の粗いバケツ（例：1回目／2〜3回目／4回目以降）**に落として層別する。→ 「**1回目の予約はLP内CTAが◯%・4回目以降の予約はLINEリッチメニューが◯%**」という面×来訪回のクロス表を返せる＝**決断面の移動を来訪回の軸で可視化**。**新しい数字は作らず、P11が付けた面とP15が数えた回数を掛け直すだけ**。
  - **(b) 件数率は後方互換で残す（別ビュー）**：既存の `booked_rate`（805行）・`booking_completed_rate`（831行）は**そのまま残し**、面×来訪回のクロスは**任意パラメータ付きの別ビュー**として足す。`surface`／`visit_count` を持たない既存 booking は従来どおり集計されること。
  - **(c) “面の移動”を実名で見分ける＝決断面が動いても取りこぼさない**：件数だけだと「LP内CTAの予約が減った」を打ち手の失敗と誤判定しうるが、実際は**同じ客が再訪を重ねてLINEリッチメニューで決めるようになった＝決断面の移動**かもしれない。P17は実名アンカー(friend_id)で「**初回LP→4回目LINE**」の面移動を**推測なしに**浮かせ、面ブラインドの件数台帳では“予約減”に見える現象を「面が移っただけで総予約は健在」と正しく読み替えられる。Loku戦略「面がどこに移っても測る」の効果台帳版。
  - **(d) 数字を作らない＝取れない面はunknown／頻度バケツ閾値は店主区分**：off-LP面（GBP/電話/IG DM）は**推測で埋めずunknown**（P11の見切り踏襲）。頻度バケツの境目は**店主が既に持つ常識**に寄せ恣意的な回数しきい値を作らない。外部プラットフォーム(GBP/IG API・電話計測)連携と生LTV結合の同意設計は**見廻り(lp-mimawari)申し送り**。P10/P11/P13/P14/P15/P16 と同じ surface/tier/visit_count 語彙・同じ Map 器に相乗りし二重定義しない。
- **検証方法**：「**1回目の来訪でLP内CTAで予約**」「**3回下見して4回目にLINEリッチメニューで予約**」「**GBP経由で来て面unknownのまま予約**」の3群を作り、①`surface`／`visit_count` を持たない既存 booking で集計しても **`booked_rate`／`booking_completed_rate` が後方互換で壊れない**か、②面×来訪回のクロスで「**初回群はLP内CTA優位・4回目以降群はLINEリッチメニュー優位**」を正しく出し分けるか（件数率は横ばいでも面の移動を捕捉）、③**merge(P9) を跨いで来訪回が割れない**（匿名2回＋実名1回が“のべ3回・1人”として同じバケツに入り面も継承）か、④off-LP面が推測で埋まらず**unknown**になるか、⑤**テナント越境RLS・同意ゲート**を面×来訪回集計でも踏襲するか、⑥**P10/P11/P13/P14/P15/P16 と同じ Map 器・語彙**で二重定義せず衝突しないかをE2Eで確認（メイン領分・1スタジオ目本番化時。P7〜P16の境界テストと同じ群で。surface/visit_count は既存 booking への“任意の後埋め名札”＝実装は軽い）。
- **優先度**：**P17（中）**——データ破損の防御ではなく“新しく測れる価値”の enrichment。マルチタッチ・アトリビューションが生まれた理由そのもの（**first-touch と last-touch では決断面が違う＝面は来訪を重ねるほど移る**）を、Loku は**実名アンカー(friend_id)ゆえ確率モデルの推測ではなく「この実名客は1回目LPで迷い、4回目にLINEで決めた」を名指しで束ねられる**＝GA4等の匿名マルチタッチ・モデルにない強み。面ブラインドの件数台帳だと「決断面の移動」が“ただの予約増減”に見えて打ち手判断を誤る。実装は「P11の面とP15の来訪回を既存台帳で掛け直す」＝中程度。judgment はDaiya。
- **位置づけ（起源地図の“交差”フロンティア第5回・効果台帳クロス立方体が揃う）**：ITP→P3・LTP→P5＝What、bfcache→P7・prerender→P8・背景タブ凍結→P12＝When、identity fragmentation→P9＝Who、value-based→P10＝How-much、zero-click/walled garden→P11＝Where——5軸一巡後の「軸の交差」フロンティアの第5回。Where×Who（P13）→Where×How-much（P14）→When×Who（P15）→When×How-much（P16）に続き、今回は前回P16の締めが名指しした残り候補どおり、かつ決断面(Where)を4回離して主役に戻し **Where×When（決断面 × 再訪回）**を、起源掘り「なぜマルチタッチ・アトリビューション(first-touch/last-touch)は生まれたか＝1990年代末last-click100%クレジットの過大評価を、2000年代半ばに“他の接点も貢献している”と業界が認識して面ごとにクレジットを割った」で照らした。**“決断面の移動”という面の勾配を、確率モデルの推測でなく実名の人の来訪回に紐づけて描き直す**交差点。**これで効果台帳のクロス立方体（surface/tier/visit_count の3軸＝P14面×価値・P16頻度×価値・P17面×頻度）が揃った**。残る交差候補＝**How-much×Who**（高価値客ほど束ね/結合が効くか＝価値ティアP10 × 結合P9）が未踏の最後の1組。

## 追加の種（2026-08-03・目付第17回巡回からの還流）

**前提**：以下は実装照合表（P0-P3済）・P5（起源クリックID非依存）・P3補遺(AFP)・P6（max_scroll_pct）・P7（bfcache復帰）・P8（先読み）・P9（複数匿名IDの束ね）・P10（成果の価値ティア）・P11（決断面surface＝bookingの“着地面”）・P12（可視復帰の時計）・P13（面の道のりsurface path＝journeyの“順路”）・P14（面×価値の効果台帳）・P15（来訪エピソード＝のべ回数/間隔）・P16（頻度×価値の効果台帳）・P17（面×来訪回の効果台帳）とは**重複しない新規種P18**。交差フロンティア第6回（最後の1組）として、前回P17の締めが名指しした残り候補どおり、かつ「今回はWho or How-muchを主役に」というテーマローテーション指示どおりに **How-much（P10＝どれだけの価値ティアか）×Who（P9＝何本の匿名接点を1人に束ねたか＝結合の厚み）** の交点＝**「価値の高い客ほど、束ね（結合）が効いているか＝分断した匿名ジャーニーを縫い合わせる工程が、どの価値ティアで一番働いているか」**を掘った。ビート1（identity fragmentation＝計測精度の敵）とビート2（identity resolution／single customer view）を入口に、現物 app.mjs の**結合層（merge）×効果台帳層（cause-outcomes / change-outcomes）**をgrepして当たった。**コードは触っていない。**

### 【P18・新規種／軸の交差 How-much×Who】効果台帳を、booking の 価値ティア(tier=P10)×結合の厚み(merge-degree＝1 friend_id が束ねた匿名IDの本数=P9) で交差集計する“別ビュー”でも出し、「価値の高い客ほど結合(束ね)が効いているか＝分断ジャーニーの縫い合わせがどの価値ティアで一番働くか」を実名クロスで答えられるようにする
- **現象**：現物の結合層は「複数の匿名接点を1人の friend_id に畳む」までは持つ（`POST /api/attn/merge`）が、効果台帳（cause-outcomes / change-outcomes）は集計時に **friend_id を `seen` Set で1人=1にデデュープ（792/794-795行）** し、**「その1人が“何本の匿名IDから束ねられたか(結合の厚み)”を捨てる**。→ **「1本の匿名IDでそのまま実名化した客（縫い合わせ不要）」と「3本の匿名断片（別端末＋ITP7日揮発で割れた）を束ねて初めて1人になった客（縫い合わせが濃厚に効いた客）」が同じ“1人”に潰れて**見え、しかも成果は `store.bookings.has(fid)`＝**予約の有無(1ビット)**しか持たないため、**「価値の高い客ほど、束ねの工程が仕事をしているのか」＝結合(P9)の“価値ティア別ROI”が台帳から一切見えない**（例えると：常連客ほどスマホ・タブレット・店頭とバラバラの窓口から来て“別人の顔”で現れるのに、会員台帳では「会員1人・来店1回」とだけ記され、“この上客は実は4つの顔を1人に縫い合わせて初めて見えた客だ＝縫い合わせを失えばこの上客の全体像ごと消える”という縫合の手柄が残らない）。
  - **現物確認①（目付がgrep）＝結合の厚みがデデュープで捨てられ、価値軸も無い**：`cause-outcomes`（app.mjs 788-807行）は `for (const [, id] of store.identity)`（793行＝anon→friend の全対を走査）しながら `if (!id.consented || seen.has(id.friend_id)) continue; seen.add(id.friend_id)`（794-795行）で**friend_id 単位に1回だけ数える**＝**同一 friend_id に紐づく匿名IDの“本数”は数えず捨てる**。`change-outcomes`（810-842行）も baseline/treatment を `Set<friend_id>`（819・825-826行）で持ち同様にデデュープ。成果は両者とも `store.bookings.has(fid)`（802・830行）＝**予約の有無の率**（`booked_rate` 805／`booking_completed_rate` 831）。**どちらの出力にも「その予約が“何本の匿名断片を束ねた客”のものか（merge-degree＝Whoの厚み）」で分ける軸も、「どの価値ティア(tier=P10)か」で層別する軸も無く**、価値×結合の厚みを掛け合わせる“クロス表”を出す口が台帳に無い。※`store.identity`（anon→friend の Map）を friend_id で GROUP して各群の要素数を数えれば merge-degree は**既存データから導出可能**なのに、効果台帳は 794-795 行でそれを1に潰して捨てている＝新データ収集は不要。
  - **現物確認②（当たり＝過剰批判はしない・現物読みで“既に堅い部分”を切り分け・13回連続）**：(1) 結合そのものは**idempotent で重複行を作らず（344-346行コメント＋`store.identity.set` 上書き）**、同意由来（consent_record）も merge 時に記録（333-346行）＝**束ねる器は堅い**（当たり＝P9で確定済み）。(2) 台帳の**器は同意ゲート（794/821行）＋テナントRLS（797/824行）＋friend重複除外（seen Set 792行）**で安全（当たり）。(3) **因果は行動ベースで予約（成果）と独立**（app.mjs 224行・causal.mjs 25行）＝成果側に価値ティアや結合の厚みを足しても因果ロジックを汚さない（当たり）。(4) 価値ティアを“付ける器”は**P10が別種で用意済み**、結合そのもの（複数匿名IDの束ね）は**P9が別種で用意済み**＝P18は**両者を掛け直す下流の集計軸**であって新しい生データを作らない（当たり）。(5) 7日超前・別端末は**構造的に辿れない天井**（P3/P9の見切り踏襲）＝merge-degree は「辿れた範囲の本数」であり全接点の網羅ではない（正直に据える）。よってP18の射程は「**効果台帳がfriend_idを1にデデュープして結合の厚み(匿名IDの本数)を捨て、価値ティア(P10)×結合の厚み(P9)でクロス集計する出力が無い**」1点に絞る。
  - **他種との非重複（実装照合の要）**：**P9＝複数匿名IDを1 friend_id に束ねる“結合そのもの”を作る側（Whoの器）**／**P10＝bookingに価値ティアを付ける（How-muchの単軸を作る側）**／**P13＝journeyに面の順路（Where×Who）**／**P14＝面×価値（Where×How-much）**／**P15＝来訪エピソードの“のべ回数/間隔”を数える器（When×Who＝“再訪の回数”を作る側）**／**P16＝頻度×価値（When×How-much）**／**P17＝面×来訪回（Where×When）**——いずれとも別レイヤー。**P18＝How-much（価値ティア＝P10が作った tier）×Who（結合の厚み＝P9が束ねた匿名IDの“本数”＝merge-degree）** を**同じ効果台帳の第2・第3軸で掛け合わせる**位置づけ。**⚠️最重要の非重複**：P18の“Who軸”＝**merge-degree（1人が何本の匿名断片から縫い合わされたか＝身元の分断の深さ）**は、**P15の“When軸”＝visit_count（同一人物が何回来訪したか＝行動の再訪回数）とは別物**。1本の匿名IDのまま3回来た客（visit_count=3・merge-degree=1）も、3本の匿名断片を1回ずつ束ねた客（visit_count=3?・merge-degree=3）もあり得る＝**「再訪の回数」と「縫い合わせた断片の本数」は独立**。P18は後者（縫合の厚み）を価値ティアと掛ける。P14/P16/P17が effect-台帳クロス立方体（surface/tier/visit_count）を作ったのに対し、**P18は立方体の“外”＝結合の厚み(merge-degree)という新しい第4の軸を価値ティアと掛ける**（{Where/When/Who/How-much}の6ペアの最後の1組＝How-much×Who）。実装時は **P9のstore.identity から friend_id 別 anon 本数を導出し、P10のtier語彙・同じ Map 器に相乗り**させ二重定義しないことだけ確認すればよい。
- **根拠URL（現物＝目付grep・機構＝S/A、数字＝B）**：
  - 現物: loku-tuning-plugin/handoff-demo/app.mjs（`merge` 323-357行・`store.identity.set` 346／`cause-outcomes` 788-807行・`for (const [, id] of store.identity)` 793・`seen.has(id.friend_id)`/`seen.add` 794-795・`booked_rate` 805／`change-outcomes` 810-842行・`Set<friend_id>` 819/825-826・`booking_completed_rate` 831／`store.bookings.has(fid)` 802・830／同意 794・821／RLS 797・824／因果は予約と独立 224行）・causal.mjs 25行
  - 高価値客ほど身元が分断される（B・業界複数一致・“見込み客がスマホで広告→仕事用ノートでブログ→自宅PCでウェビナー→タブレットでデモ申込＝多くの解析は4人の別訪問者に見える”＝上客ほど長く多デバイスの検討で分断が深い） https://www.cometly.com/post/attribution-for-high-ticket-products ／ 高価値客はマルチタッチで関与が厚い https://www.useproactiveai.com/blog/high-value-customers/
  - 確定的(deterministic)結合＝認証キー(email/電話/ログイン/会員ID)は確実だが解けるのは認証済みの一部・匿名は解けない（B・英大手食品小売はロイヤルティ会員の約40%までしかデジタル到達できず、来店取引を照合して初めて75%超へ拡張＝“束ねの成否が価値の見え方を左右する”実例） https://cdp.com/glossary/identity-resolution/ ／ https://www.metarouter.io/post/what-is-identity-resolution
  - 2026の到達点＝quality over quantity（B・過剰結合は別人を1人に潰し誤クレジットを生む＝confidence/suppression/QAが要る。Lokuのfriend_id確定アンカーはこの害を構造回避） https://www.opensend.com/post/cross-broser-identity-tools-ecommerce ／ match rate 目安: 確定60-80%・+推測で85-95%（媒体差B・恒久採用しない） https://www.saber.app/glossary/identity-stitching
- **対策案（コード無変更・設計材料）**：
  - **(a) 効果台帳に tier(P10) を第2軸、merge-degree(P9) を離散バケツで第3軸として任意で足す**：`cause-outcomes`／`change-outcomes` の集計時に、その予約の friend_id が**どの価値ティア(体験/本契約/継続＝P10の語彙)**かと、その friend_id に **`store.identity` で紐づく匿名IDの本数を店主区分の粗いバケツ（例：1本＝縫合なし／2本／3本以上＝縫合が濃厚に効いた）** に落として層別する。→ 「**本契約(高ティア)の予約は◯%が“3本以上を束ねた客”・体験(低ティア)は◯%が“1本のまま”**」という価値×結合の厚みのクロス表を返せる＝**結合(P9)がどの価値ティアで一番働いているかを可視化**。**新しい数字は作らず、P10が付けたティアとP9が既に持つ匿名IDの本数を掛け直すだけ**。
  - **(b) 件数率は後方互換で残す（別ビュー）**：既存の `booked_rate`（805行）・`booking_completed_rate`（831行）は**そのまま残し**、価値×結合の厚みのクロスは**任意パラメータ付きの別ビュー**として足す。`tier`／merge-degree を持たない既存 booking は従来どおり集計されること。
  - **(c) “上客ほど縫合が効く”を実名で見分ける＝結合失敗が高価値側に偏っていないかを監視**：件数だけだと「結合(merge)の取りこぼし」が成果に見えないが、実際は**縫い合わせに失敗した匿名断片が孤児化し、その裏で高価値客の全体像が割れている**かもしれない。P18は「**高ティアの成約ほど、実は複数断片の束ねに支えられている**」を実名で浮かせ、逆に「**高ティア側で merge-degree が不自然に低い（束ねられていない）**」＝結合の取りこぼしが上客に偏る危険信号を効果台帳の側から早期に読めるようにする。「上客ほど身元が分断される」（cometly B）＝**縫合の投資対効果が最も高いのは高価値ティア**という業界事実の、Loku効果台帳版。
  - **(d) 数字を作らない＝天井は正直に／バケツ閾値は店主区分**：merge-degree は**“辿れた範囲の匿名IDの本数”**であって全接点の網羅ではない（7日超前・別端末は構造的に辿れない＝P3/P9の見切り踏襲・過剰結合の推測はしない）。バケツの境目は**店主が既に持つ常識**に寄せ恣意的なしきい値を作らない。生LTV/金額結合・外部プラットフォーム連携の同意設計は**見廻り(lp-mimawari)申し送り**（価値は粗いティア止まり）。P9/P10/P13/P14/P15/P16/P17 と同じ tier 語彙・同じ Map 器・同じ `store.identity` から導出し二重定義しない。
- **検証方法**：「**1本の匿名IDのまま実名化して体験(低ティア)予約**」「**別端末＋ITP揮発で割れた3本の匿名断片を束ねて本契約(高ティア)予約**」「**2本を束ねたが未予約**」の3群を作り、①`tier`／merge-degree を持たない既存 booking で集計しても **`booked_rate`／`booking_completed_rate` が後方互換で壊れない**か、②価値×結合の厚みのクロスで「**高ティア群は“3本以上を束ねた客”の比率が高い＝上客ほど縫合が効いている**」を正しく出し分けるか（件数率は横ばいでも結合の価値別ROIを捕捉）、③**merge(P9) を跨いで結合の厚み(本数)が正しく数えられる**（匿名2本＋実名1回が“束ね本数=3・1人”として同じバケツに入る／visit_count＝再訪回数とは独立に数える）か、④7日超前・別端末が推測で埋まらず**辿れた本数のまま**（天井を正直に）か、⑤**テナント越境RLS・同意ゲート**を価値×結合集計でも踏襲するか、⑥**P9/P10/P13/P14/P15/P16/P17 と同じ Map 器・語彙**で二重定義せず衝突しないかをE2Eで確認（メイン領分・1スタジオ目本番化時。P7〜P17の境界テストと同じ群で。tier は既存 booking への“任意の後埋め名札”・merge-degree は `store.identity` からの導出＝実装は軽い）。
- **優先度**：**P18（中）**——データ破損の防御ではなく“新しく測れる価値”の enrichment。identity resolution／single customer view が生まれた理由そのもの（**同じ人がデバイス・接点ごとに別人に割れる＝上客ほど分断が深い**）を、Loku は**friend_id＝LINE友だち追加という確定アンカー1本ゆえ確率モデルの推測に頼らず**「この本契約客は実は3つの匿名断片を1人に縫い合わせて初めて見えた」を**名指しで束ねられる**＝2026業界が警戒する“過剰結合で別人を潰す誤クレジット”の害を構造回避しつつ、GA4等の匿名モデルにない強み。結合ブラインドの件数台帳だと「上客の縫合ROI」も「高価値側の結合取りこぼし」も見えず、束ねの工程(P9)への投資判断を誤る。実装は「P10のティアとP9の匿名IDの本数を既存台帳で掛け直す」＝中程度。judgment はDaiya。
- **位置づけ（起源地図の“交差”フロンティア第6回・最後の1組＝6ペア完了）**：ITP→P3・LTP→P5＝What、bfcache→P7・prerender→P8・背景タブ凍結→P12＝When、identity fragmentation→P9＝Who、value-based→P10＝How-much、zero-click/walled garden→P11＝Where——5軸一巡後の「軸の交差」フロンティアの第6回（最後）。Where×Who（P13）→Where×How-much（P14）→When×Who（P15）→When×How-much（P16）→Where×When（P17）に続き、今回は前回P17の締めが名指しした残りの最後の1組どおり、かつ「今回はWho or How-muchを主役に」というローテーション指示どおり **How-much×Who（価値ティア × 結合の厚み）**を、起源掘り「なぜ“単一顧客ビュー(Single Customer View)＝バラバラの接点を1人の1枚に畳む”という発想が生まれたか＝社内で別々の台帳に別人として散らばる同一客を確定キーでgolden recordに解決する土台の起源」で照らした。**“結合(縫い合わせ)そのものの価値”を、確率モデルの推測でなく実名の人の価値ティアに紐づけて測り直す**交差点。**これで {Where/When/Who/How-much} の6ペア（P13〜P18）が全て完了＝交差フロンティアは出尽くし**。次は鉄則どおり**一度ビート1の“生の計測精度”（bot/beacon/ITP/離脱時送信の新定石）へ単軸で戻るか、ビート2のOSS計測指標定義の深掘りへ**明確に舵を切る（同じ「軸の交差」メタテーマを6回やったので枯渇）。

## 追加の種（2026-08-04・目付第18回巡回からの還流）

**前提**：以下は実装照合表（P0-P3済）・P5・P3補遺(AFP)・P6・P7・P8・P9・P10・P11・P12・P13〜P18（軸の交差6ペア）とは**重複しない新規種P19**、および**既実装 P2（bot除外・UA＋挙動）への追加観点**。第17回で交差フロンティア(P13〜P18)が6ペアで出尽くしたため、鉄則どおり**テーマを「軸の交差」から「ビート1＝生の計測精度」単軸へ明確に転換**。今回は**離脱時送信（sendBeacon）の2026版定石の再点検**を主題に、現物 index.html の離脱時フラッシュ(473行)をgrepして当たった。**コードは触っていない。**

### 【P19・新規種／ビート1 離脱時送信】離脱時フラッシュの `sendBeacon` の返り値(false)を見て、キュー溢れ／ペイロード64KiB超で黙って落ちた時に `fetch(keepalive:true)` へフォールバックする（＋ペイロードを軽量に保つ）
- **現象**：現物 index.html の `flush()`（465-476行）は離脱時（visibilitychange(hidden)主・pagehideフォールバック＝P0で実装済み）に `try{ navigator.sendBeacon(FLUSH_ENDPOINT, new Blob([flushPayload()],{type:'application/json'})); }catch(e){}` で送る（473行）。だが **`navigator.sendBeacon()` は「送信キューに載せられなかった時＝(1)ブラウザが保持中のビーコンの合計バイトが上限を超えた／(2)1本のペイロードが 64KiB を超えた 時」に、例外を投げるのではなく戻り値 `false` を返す**（＝「受け取れませんでした」の合図）。現状のコードは **`try/catch` で“投げられた例外”しか見ておらず、この `false` を完全に無視**している＝**「送れたつもりで、離脱直前の滞在・視線データが丸ごと静かに落ちる」**（例えると：閉店間際に「今日どこを見たか」のメモをポストに投げ込む時、投函口が満杯でメモが入らず床に落ちても、今のコードは“投げた”だけで確認せず立ち去る＝落ちた事実が誰にも残らない）。
- **根拠URL（S/A）**：
  - MDN `Navigator.sendBeacon`（S）：「確実性が要る所は sendBeacon を主に、非対応時のフォールバックを置く」「戻り値は、UA がビーコンをキューに載せられれば true、できなければ false」 https://developer.mozilla.org/en-US/docs/Web/API/Navigator/sendBeacon
  - Huli「The 64KiB Limitation of navigator.sendBeacon」（A・実装解析）：Chromium/WebKit とも sendBeacon（および fetch keepalive）に **64KiB のペイロード上限**を実装。上限超過で false を返す。**呼んだ直後に戻り値を確認し、false なら通常 fetch／リトライへフォールバックせよ** https://blog.huli.tw/2025/01/06/en/navigator-sendbeacon-64kib-and-source-code/
  - xgwang「You May Not Know Beacon」（A）：「sendBeacon が false を返したら、keepalive なし fetch や非同期 XHR へフォールバックするのが定石。離脱時保証は失うが通常セッションではデータを落とさない」 https://xgwang.me/posts/you-may-not-know-beacon/
- **対策案（コード無変更・設計材料）**：
  - **(a) 返り値をチェックし、false 時のみ fetch keepalive へフォールバック**：`flush()` を `var ok=false; try{ ok = navigator.sendBeacon(FLUSH_ENDPOINT, blob); }catch(e){}` にし、`if(!ok){ fetch(FLUSH_ENDPOINT,{method:'POST',body:flushPayload(),keepalive:true,headers:{'Content-Type':'application/json'}}).catch(function(){}); }` を置く。**sendBeacon は主のまま**＝**P0裏書き「離脱時送信は sendBeacon 主を維持し、安易に fetch keepalive へ乗り換えない」を堅持**し、keepalive は **false 時の“最後の砦”としてのみ**使う（矛盾しない）。
  - **(b) ペイロードを軽量に保って 64KiB 上限そのものを踏まない**：`flushPayload()`（465-468行）は box ごとに active_view/engagement/revisits を積む＝**box 数が増える／将来 P6(max_scroll)等でフィールドが増えると肥大**する。要約（重要 box のみ・丸め）や、大きい時は分割送信を検討。**sendBeacon の実体は `fetch(keepalive:true)` ＝keepalive 経路も同じ 64KiB 上限を共有**するので、フォールバックだけでなく“太らせない”のが本筋。
  - **(c) 受け口は既に単調増加マージ(P1)＝二重着信でも安全**：sendBeacon が実は届いていた上に fetch フォールバックも届く二重着信があっても、app.mjs collect は `Math.max` の単調増加マージ(P1)なので巻き戻らない＝**フォールバック併用は既存設計と衝突しない**。
- **検証方法**：①`flushPayload()` を意図的に 64KiB 超に膨らませた時／②送信中ビーコンのキューを満杯にした状況で、`sendBeacon` が false を返し **fetch keepalive フォールバックが発火して欠測しない**か、③フォールバックの二重着信でも **単調増加マージ(P1)で active_sec/box_stats が巻き戻らない**か、④LINE内WKWebView／モバイルSafari で「離脱二段(P0＝visibilitychange(hidden)＋pagehide)」と**二重に走っても冪等**か、をE2Eで確認（メイン領分・1スタジオ目本番化時・P7〜P18の境界テストと同じ本番タイミング）。
- **優先度**：**P19（中）**——現状 Loku の salon LP は box 約10個＝ペイロードは 64KiB に遠く**発火はまれ**だが、(1) 修正は数行で軽く、(2)「送れたつもりで静かに落ちる」は**欠測した事実すらログに残らない**目付が最も嫌う型の計測腐食で、(3) box 数増・フィールド追加で将来顕在化する。データ破損の“予防接種”。judgment はDaiya。
- **非重複（実装照合の要）**：**P0＝離脱時フラッシュの“送る仕組み”（二段発火＋sendBeacon）を入れた種（実装済✅）**／**P1＝受け口の単調増加マージ（実装済✅）**。**P19＝その sendBeacon が“実際に受理されたか”を戻り値で見て、落ちたら fetch keepalive で拾い直す**＝**P0の一段深い層（送信の成否の検知と回収）**。P0/P1 とは別レイヤーで、P0裏書き（sendBeacon 主・keepalive へ安易に乗り換えない）とも両立（keepalive は false 時のみ）。
- **位置づけ（テーマ転換・ビート1単軸 第1回）**：交差フロンティア(P13〜P18・6ペア)出尽くし後、鉄則「毎回同じテーマを繰り返さない」に従い**ビート1の生の計測精度へ単軸で復帰**した第1回。離脱時送信(sendBeacon)は P0 で“仕組み”を入れたが“成否の検知”は未装備だった＝定石内の深掘り。fetchLater(P4)は WebKit 未搭載のまま（26.6安定/27beta とも未搭載）ゆえ、当面 sendBeacon を堅くするのが正解。

### 【P2 への追加観点（拡張候補・新種ではない）】bot除外を UA＋挙動フラグ の二段から、「クラウドプロバイダ IP 帯の遮断」「1来訪あたりアクション上限」まで広げる余地
- **前提**：P2（bot除外）は**実装照合表で✅済み**（UA入口除外 `BOT_UA_RE`＋`suspect_bot` 挙動フラグ＋`bot-report` 件数可視化）。これは**新種ではなく、既実装 P2 の“現行定石に照らした拡張観点”**。今回ビート1単軸で bot 除外の現行定石を一次確認した副産物として記録する。
- **現象／根拠（A 一次）**：Cloudflare Radar（A）＝2026 Q2 で bot は全HTTP要求の 33.2%（前年30.4%）、HTML 要求の 57.5% が自動化（機械が過半）。**ただし主要 LLM クローラ（GPTBot/ClaudeBot/Perplexity/CCBot）は JavaScript を実行しない**（searchoptimo/digitalapplied・A→traced）＝**クライアントJS計測の loku-attn.js は tick も collect も踏まれず、これら bot の波には born で強い**。残る脅威は **JS を実行するブラウザ自動化AIエージェント（ヘッドレスChrome/Playwright/CDP駆動）**＝UA を偽装し `BOT_UA_RE` を抜け、素朴な「スクロール0/無操作」も欺きうる。Matomo（A・OSS実装者FAQ）は「JS トラッカーは JS 実行ブラウザの活動しか記録しない＝伝統的 bot は自動除外／高度な bot・ヘッドレスは JS を実行し人間に見える」と明言し、UA の外に **(a) ヘッドレス検知（navigator 兆候・UA偽装には無力）(b) クラウドプロバイダ IP 帯遮断（AWS/Azure/GCP/DigitalOcean/Oracle）(c) サーバ側ライブラリ検知（curl/Guzzle/Postman）(d) 1来訪あたりアクション上限（通常100〜300で頭打ち）** を Tracking Spam Prevention として持つ。PostHog（A）は **AIエージェントをトラフィックの独立クラス**として UA 分類。
  - Matomo Tracking Spam Prevention（A）: https://matomo.org/faq/how-to/block-spam-and-bot-traffic-with-tracking-spam-prevention/ ／ https://plugins.matomo.org/TrackingSpamPrevention
  - Cloudflare Radar Bots（A・33.2%/57.5%）: https://radar.cloudflare.com/bots ／ LLMクローラのJS非実行: https://searchoptimo.com/blog/do-ai-crawlers-render-javascript
- **対策案（コード無変更・設計材料）**：Loku の `BOT_UA_RE` は (c) の一部（curl/wget）を既にカバー・(a) は `suspect_bot` が近い。**未カバーは (b) クラウドIP帯 と (d) アクション上限**。主戦場（LINE→LP・モバイル実機）の正規客は**モバイルキャリア/家庭回線**から来る＝**データセンターIP からの collect はほぼ確実に自動化**。app.mjs collect で送信元 IP がクラウド帯なら `suspect_bot` 相当で隔離、「1匿名IDが短時間に不自然な回数 collect を叩く」上限（例：1来訪あたりアクション数）を足すと、**UA を偽装した JS 実行エージェントも“来る場所”と“叩く回数”で捕まえられる**＝P2 の穴（UA 偽装ヘッドレス）を塞ぐ次の一手。
- **検証方法**：クラウドIP帯の collect が `suspect_bot` として隔離され `bot-report` に残るか／アクション上限超の匿名IDが本番集計から外れ監査には残るか。
- **優先度**：**中〜低（P2 の enrichment）**。実装とQAはメイン領分、採否・優先度はDaiya。**⚠️見廻り申し送り**：(b) クラウドIP判定＝送信元 IP を条件に使うのは個人情報/プライバシー（IP アドレスの扱い）の観点があり得る＝可否・設計の線引きは法規制領分。

## 追加の種（2026-08-05・目付第19回巡回からの還流）

**前提**：以下は**新規P番号を起こさない**。既存 P15（来訪エピソード＝のべ回数/間隔）の**未指定だった「エピソード境界のギャップ閾値」に外部アンカーを与える追加観点**。前回（第18回）ビート1（離脱時送信/beacon）を離れ、鉄則のテーマローテーションで**ビート2＝計測ツールの指標“定義”の一次深掘り**へ振り、第16回以来ずっと持ち越していた宿題「visitの区切り（セッションタイムアウト）定義の一次」を消化した副産物として記録する。**コードは触っていない・実装照合表（P0-P3済）とも P4〜P19 とも重複しない（P15 の閾値“根拠づけ”＋取り違え防止に限定）。**

### 【P15 への追加観点（外部アンカー＋取り違え注意・新種ではない）】来訪エピソードの“境界ギャップ閾値”を「30分無操作＝業界横断の収束値・店主調整可」で埋め、`IDLE_MS`(25秒)との取り違えを実装照合の要にする
- **前提**：P15（来訪エピソードの数え上げ）は対策案(a)/(c)で「collect 時に前回 `last_seen_at` から一定ギャップを超えて戻ったらエピソード境界」と設計しつつ、**その“一定ギャップ”の具体値は意図的に空欄**（(c)「恣意的なセッション時間を発明しない・店主の区分＝日をまたいだら別来訪に寄せる」）にしていた。今回その空欄に、計測ツール業界一次から**外部の物差し**を与える。これは**新種ではなく P15 の閾値根拠づけ**。
- **現象／根拠（S/A 一次・3ツール独立収束）**：**「1回の来訪(visit/session)」を“無操作の空き時間(gap)”で区切る**のは計測ツール界の共通言語で、区切りの既定は**3ツールが独立に「30分の無操作」に収束**する：
  - **GA4（S・Google公式）**：セッションは `session_start` イベントで始まり、**30分の無操作で終了**（イベントごとに時計リセット）。既定30分は **5分〜7時間55分で調整可**（Admin→Data Streams）。 https://support.google.com/analytics/answer/12798876
  - **Plausible（A・docs）**：**「visit＝session。訪問者が着地した時に始まり、30分アクションが無いと終わる。1人が後で／別の日に戻れば複数visitになる」**（visitとsessionを明示的に同義で使用）。 https://plausible.io/docs/metrics-definitions ／ https://plausible.io/docs/dashboard-faq
  - **PostHog（A・docs）**：**「セッションは最初のイベントで始まり、30分の無操作で終わる」**。加えて**最長24時間で強制的に新セッション**、無操作の秒数は **`session_idle_timeout_seconds`** で設定可、同一ブラウザ・端末ならタブ跨ぎは1セッション。 https://posthog.com/docs/data/sessions
  - **出所（沿革）**：この「30分」は GA/GA4 以前の計測ソフト **Urchin（2000年代前半）の既定30分**に遡り、そのまま業界慣習値として受け継がれた（＝どれか1社の恣意でなく、20年以上の共通既定）。 https://support.google.com/urchin/answer/2605089
- **⚠️最重要の非重複メモ（実装照合の要）＝桁が3つ違う2つの時間を混同しない**：現物 index.html には既に **`IDLE_MS=25000`（25<b>秒</b>・289行）** があるが、これは**滞在秒 active_sec を数える時の「今この瞬間、活動しているか」の活動ゲート**（25秒無操作なら active_sec に加算しない／P6・P12の領分＝秒オーダー）であって、**来訪の区切り（エピソード境界＝分オーダー）とは無関係**。P15 のエピソード境界に **`IDLE_MS` を流用してはならない**：もし25秒を境界に使うと「**30秒読んで一息ついて、また読む**」だけで**1来訪が何十もの偽エピソードに割れ**、`visit_count` が異常膨張して「再訪の厚み」が逆に信用できない数字になる。**業界が「秒」でなく「30分」を来訪境界に置くのは、まさにこの誤分割を避けるため**。＝「滞在秒の活動ゲート(25秒)」と「来訪エピソードの境界(30分)」は**別レイヤー・別変数**として持つ。
- **対策観点（コード無変更・設計材料／P15 本体は変えない）**：
  - **(1) 既定＝30分無操作**：P15 のエピソード境界ギャップの**既定値を「30分無操作」**に置く。これは GA4/Plausible/PostHog が独立収束した業界値＝**恣意的発明でなく“妥当な既定”**として置ける（P15(c)「発明しない」と矛盾しない）。
  - **(2) 店主上書き可の二段**：GA4 が5分〜7時間55分で調整可にしているのと同じ思想で、**閾値を店主が動かせる設定値**にする。予約業（検討が日をまたぐ）は長め・都度消費は短め、と業態で最適が違う。P15 元案の「日をまたいだら別来訪」という粗い区分も、この設定の一つの選択肢として両立（“30分の細かい区切り”と“日境界の粗い区切り”を店主が選ぶ二段）。
  - **(3) `IDLE_MS`(25秒) 非流用の明示**：エピソード境界用の閾値変数を `IDLE_MS` とは**別に**持ち、コード・レビューで取り違えないよう明記。既にある `started_at`／`last_seen_at`（両端の時刻）の差分で判定でき、**新しい数字は作らない**。
- **検証方法**：P15 の検証群（「同一人物が日を分けて3回来てから予約」）に、①**30分超の空き**を挟んで戻った時／**日をまたいで**戻った時に別エピソードとして `visit_count` が増えるか（閾値が店主設定値で動くか）、②**負のテスト＝「30秒読み→一息→再読」で1来訪が複数エピソードに割れないか**（`IDLE_MS`=25秒を境界に誤流用していないことの確認）、③merge(P9)跨ぎでエピソードが割れない、④P12の可視復帰リセット(秒)とP15のエピソード境界(分)が同一往復で二重に走らない、を追加（メイン領分・1スタジオ目本番化時・P7〜P19と同じ群で）。
- **優先度**：**P15 と同じ中**（データ破損防御でなく“新しく測れる価値”の enrichment＋実装時の取り違え防止）。実装・QA・採否・優先度はメイン領分／Daiya。
- **位置づけ（テーマ転換・ビート2 指標定義 単軸）**：前回（P19・ビート1 離脱時送信）からローテーションし、ビート2＝計測ツールの**指標の“定義”**（session/visit の区切り）を一次で深掘り。engaged-time(P6)→visits(P15)→retention cohort(P16)→**session の区切り定義(今回)**とビート2「指標設計」鉱脈を継続。P15 の“交差フロンティア”本体には戻らず、その閾値の外部根拠づけに限定した。

---

## 追加の種（2026-08-06・目付第20回巡回からの還流）

**前提**：以下は**新規P番号を起こさない**。ビート3（決断面の移動＝GBP/LINE/Instagram の意思決定UIの変化）を久々に主役にした偵察の還流で、既存の **P11（決断面surface＝bookingの着地面）** と **P5（起源クリックID非依存化＝流入の紐付け）** への**追加観点（enrichment＋入口ブラインドの拡大への対処）**。実装照合表（P0-P3済）・P5・P6・P7〜P19 とは重複させない。**コードは触っていない。**

### 【P11 への追加観点＋P5 への波及（新種ではない）】LINE「ミニアプリタブ」新設で生まれた“LP非経由の到達路”を、決断面タグ(P11)と流入タグ(P5)の両方で正直に扱えるようにする

- **現象（ビート3・一次/準一次）**：LINEヤフーが **「ウォレットタブ」を「ミニアプリタブ」へ刷新**（2026年2月頃開始・3月から順次リリース）＝予約/会員証/EC等の“決断面”が、LINEアプリの**一級タブ（常設のディスカバリ棚）へ格上げ**。お気に入り登録・人気/カテゴリ別おすすめ・キャンペーンバナーから、**自店LP（1枚ページ）やリッチメニューを踏まずに、タブから直接ミニアプリ（予約面）へ着地する新経路**が生まれた。同時に、認証済ミニアプリのビジネスマネージャー組織連携／チャネル同意の簡略化が 2026-01-08 以降の日本の新規ミニアプリチャネルで必須化＝プラットフォームが“中の決断面”の入り口と同意を整流。
  - **3ビート横断で同方向**：GBP＝Business Messages完全終了（2024-07-31確定）＋2026年ローカルパックからワンタップ電話ボタン撤去（決断面がプロフィール奥へ後退）／Instagram＝bio最大5リンク＋comment-to-DM自動送信がMeta公式Graph APIで常態化（決断がbioからDM会話へ）。3プラットフォームがそろって「決断面を自分の内側・会話寄り・自前タブへ引き込む」。
- **現物確認（目付がgrep・過剰批判はしない）**：(1) `POST /api/attn/booking`（app.mjs 429-435行）は `{friend_id}` のみを受け `store.bookings.add(d.friend_id)`＝**“どの面で決めたか”を持たない**のは P11 で既特定（＝決断面ブラインド）。(2) 今回の新論点は**その一段手前＝「その面へ“どの到達路(reach path)”で来たか（LP経由/リッチメニュー経由/ミニアプリタブ発見経由）」を持たない**こと。(3) 流入 `entry_query/entry_pos/entry_health`（app.mjs 283-288行・P5が受け持つ）は、**タブ経由だと `entry_query/referrer` が空になりやすい**＝LP非経由のLINE内流入が増えるほど**入口ブラインドが拡大**。(4) ⚠️既存の `surface`（app.mjs 478-493行＝`/api/attn/product-events` / `product-funnel`＝**自己改善画面のステップ計測**）とは**別名前空間**（P14で確認済み）＝流用しない。
- **根拠URL（潮流＝S/一次寄り＋B、現物＝目付grep）**：
  - LINEヤフー株式会社（公式リリース S一次・本文403だが公式ドメインでタイトル/存在確定）「LINE、『ウォレットタブ』を『ミニアプリタブ』へ刷新」 https://www.lycorp.co.jp/ja/news/release/019865/ ／ ECのミカタ（B→traced・公式引用）https://ecnomikata.com/ecnews/ec_site_operation/48786/ ／ LINEヤフー for Business ミニアプリ4-6月まとめ（S公式column）https://www.lycbiz.com/jp/column/line-mini-app/service-information/mini_matome_202607/
  - Google for Developers「Update on Google Business Messages」（S仮）https://developers.google.com/business-communications/business-messages/resources/release-notes/update-on-gbm ／ GBP電話ボタン撤去2026（B）https://www.gosite.com/blog/google-business-profile-updates-removal-of-chat-and-call-history
  - Instagram Graph API comment-to-DM / bio最大5リンク（S寄り・機能／CV率はB）https://setsmart.io/blog/instagram-link-in-bio ／ https://www.truefuturemedia.com/articles/instagram-bio-optimization-2026
- **対策案（射程を絞る・2択を提示・採否はDaiya/メイン判断）**：新種P番号は起こさない。
  - **(a)** P11 の面 enum に `line_miniapp` の**到達路サブ属性**を任意で足す（例：`reach_path: lp / richmenu / miniapp_tab / unknown`）＝「面はどこで決めたか」と「その面へどう来たか」を二軸で分離。件数率は後方互換（reach_path なし＝従来集計に一致）。
  - **(b)** P5 側で「LP非経由のLINE内流入」を `entry_health` と同型の**入口フラグで正直にラベリング**（`entry_query/referrer` 空＝タブ発見経由の可能性を unknown で明示・推測で埋めない）。
  - いずれも **off-LP外部面（Instagram DM/GBP内予約）は推測で埋めず unknown**＝天井を正直に（P11の設計思想を踏襲）。**生金額/決済/同意設計は見廻り申し送り**。
- **検証方法**：実機E2E（メイン領分・1スタジオ目本番化時・P7〜P19と同じ群で）。①ミニアプリタブ→ミニアプリ→予約が `reach_path=miniapp_tab` で記録され unknown に落ちないか ②LP経由予約の後方互換（reach_path なしが従来集計に一致）③P11/P17の面別台帳でタブ経由予約が「面=line_miniapp・到達路=tab」の二軸で出るか ④product-funnel の `surface`（別名前空間）と混線しないか。
- **優先度**：**中**（データ破損防御でなく“新しく測れる価値”の enrichment＋入口ブラインド拡大への対処。ただし2026の決断面インナー化潮流に対する土台防御）。実装・QA・採否・優先度はメイン領分／Daiya。
- **位置づけ（テーマ転換・ビート3 決断面 単軸）**：前回（P19→P15追加観点＝ビート1/ビート2）からローテーションし、**久しく主役にしていなかったビート3＝決断面の移動**を偵察。P11（決断面タグ）の“実装すべき歴史的必然”を、ミニアプリタブ格上げという2026の具体的な面移動で一段強めた。新種は起こさず、既存P11/P5への追加観点に留める（seed-sprawl回避）。

---

## 追加の種（2026-08-07・目付第21回巡回からの還流）

**前提**：以下は**新規P番号を起こさない**。ビート2（計測ツールの指標の“定義”）を単軸にし、第19回で名指し・第20回で持ち越した宿題「engaged session／engagement rate の各ツール一次定義の突き合わせ」を消化した還流。既存の **実装照合表（P0-P3済）・P6（max_scroll_pct）・P12（可視復帰の時計）・タグ発火（HEAT_TH＝index.html 372-374行）** とは**重複しない**「セッション単位の engaged 下限アンカー＋“engaged”3語の取り違え防止guard」。**コードは触っていない。**

### 【P12＋タグ発火閾値への追加観点（新種ではない）】“engaged-session の10秒下限”を Loku の「この訪問はそもそも“関わった訪問”か」のセッション下限アンカーとして持ち、タグ誤点火をP12と別の側から backstop する＋“engaged”3語の取り違え防止guard

- **現象（ビート2・一次）**：GA4（公式ヘルプ＝S一次）と PostHog（公式docs＝A一次）が**独立に同一定義へ収束**＝**エンゲージ・セッション＝「10秒超 or 2ページ以上 or キーイベント(成約)1回以上」のOR条件**、しきい値は**最大60秒まで調整可**。Plausible（公式docs＝A一次）は裏返し（bounce＝関与なし離脱・1ページ訪問は0秒算入）で同義。＝**engagement率＝直帰率の置き換え（第19回で確定）に対し、今回“何秒で線を引くか＝10秒”の中身が3ツール収束で確定**（第18回の session=30分収束と同じ“独立3社が同じ数字へ”の型）。
- **現物確認（目付がgrep・過剰批判はしない＝当たりを認める）**：
  - (1) Loku の `active_sec` 積算ゲート（index.html 346-349・381行＝`(document.visibilityState==='visible') && hasFocus && (now-lastActivity < IDLE_MS)` で `totalActive+=dt`）は、GA4 の「エンゲージメント時間＝**アクティブで前面のタブの時間だけ・背景タブ除外**」の定義と**同じ思想**＝素のピクセル計測より一段堅い（P8/P12で既確認の可視ゲートの当たりの再確認）。
  - (2) ただし **Loku のタグ点火の実際の門番は滞在秒ではなく“箱ごと読了率”**（`firedTags()`＝index.html 370-375行＝`byId[rl.box].engagement>=HEAT_TH(60)` で箱タグ／`avg>=55` でホットリード）＝「10秒タブを閉じなかった」より**一段細かい“質”の門番＝Lokuの強み**。だが **“セッション全体でそもそも関与したか”のセッション単位の下限を1本も持たない**。
  - (3) **1枚もの（LP＝Loku主戦場）では『2ページ以上』の道が構造的に無効**＝GA4/PostHog自身も時間かキーイベントに頼るしかない＝**Lokuが“ページ数(量)”でなく“active_sec＋読了率(質)”で測る設計の正しさを外部標準が裏書き**（因果は行動ベースで成約と独立＝causal.mjs 25行/app.mjs 224行の既確認と接続）。
- **根拠URL（S/A一次）**：
  - GA4「Engagement rate and bounce rate」（S一次）https://support.google.com/analytics/answer/12195621?hl=en
  - PostHog「Sessions」docs（A一次・bounce＝1view/no-autocapture/<10s・engaged＝>10s or conversion or ≥2views・閾値変更可）https://posthog.com/docs/data/sessions
  - Plausible「Metrics definitions」（A一次・bounce＝関与なし離脱・1ページ訪問0秒算入）https://plausible.io/docs/metrics-definitions
  - GA4エンゲージメント時間＝前面/背景除外の言い換え（B）https://analytify.io/track-user-engagement-time-in-google-analytics/ ／ 現物: loku-tuning-plugin/index.html tick() 342-367・370-375行
- **対策案（射程を絞る・新種P番号は起こさない・採否はDaiya/メイン判断）**：
  - **(a)** タグ点火（`firedTags()`）の前段に、**「セッション `totalActive`(active_sec) が engaged 下限（既定10秒＝GA4/PostHog標準・店主調整可）に達しているか」の粗い前提ゲート**を任意で足す＝engaged未満のセッションはホット/検討タグを抑止（読了率門番HEAT_THはそのまま・その“上流”に下限を1枚かませるだけ）。
  - **(b)** あるいはタグに「engaged未満」フラグを添え、店主に「まだ関与が薄い」を正直に示す（抑止せず注記する軽い案）。
  - **(2ページ条件は採用しない)**：1枚LPで無効なので、Loku下限は**時間(active_sec)ベースのみ**を採る＝GA4の3条件のうちLPで生きる条件だけを移植する。
- **⚠️取り違え防止guard（最重要・第19回の“30分vs25秒”guardと同型の桁/レイヤーguard）**：以下の“engaged”3語を実装で混同しない——
  - **① engaged-SESSION**＝yes/noの下限（10秒 or 2view or event）＝**セッション単位**（今回の追加アンカー）。
  - **② engagement-TIME**＝分量(秒)＝Loku `active_sec`＝**P12が時計精度を担当**。
  - **③ Loku 箱ごと engagement**＝読了率(%)＝**要素単位の質**（HEAT_TH=60の門番）。
  - **桁guard**：**10秒（engaged下限・session）を `IDLE_MS=25000`（25秒＝無操作ゲート・moment単位）と混同しない**（別レイヤー。秒を流用するとゲートが壊れる＝第19回の“30分session区切り vs 25秒IDLE_MS”取り違えと同型の別事例）。
- **検証方法**：実機E2E（メイン領分・1スタジオ目本番化時・P7〜P19と同じ境界テスト群で）。①**「3秒流し見で偶然1箱だけ中央ゾーンに止まり読了率60%超」**の負のテストで、active_sec下限ゲートありならホットタグが**抑止**され、なしでは誤点火する、の出し分け ②真に10秒超関与した訪問は従来どおりタグ点火（後方互換）③下限値を店主設定で動かせるか（HEAT_THと独立に）④P12の可視復帰リセットと二重に働かないか。
- **優先度**：**低〜中**（データ破損防御でなく防御的refine＝P12の姉妹。既存の読了率門番で“質”は測れているので破損はしないが、“素通り客の偶発1箱ホット化”をセッション側から塞ぐ backstop）。実装・QA・採否・優先度はメイン領分／Daiya。
- **位置づけ（テーマ転換・ビート2 指標定義 単軸）**：前回（P20・ビート3 決断面）からローテーションし、“決断面/ミニアプリの連続”を避けて**ビート2＝指標の“定義”（engaged session/engagement rate）**を一次で深掘り。交差フロンティア(P13〜P18)には戻らず。engaged-time(P6/P12)→session区切り30分(P15追加観点)→今回engaged-session下限10秒、とビート2“指標定義”鉱脈を継続。起源掘りは“閾値で見られたかを数える”思想の始祖＝MRC/IABビューアビリティ(50%×1秒・2014)を選び、現物 `COVER_GATE=0.5` の歴史的根拠づけとした。

---

## 追加の種（2026-08-08・目付第22回巡回からの還流）

**前提**：以下は**新規P番号を起こさない**。既実装 **P2（bot除外・UA＋挙動＝実装照合表で✅済み）** への**追加観点 第2弾**。第18回（2026-08-04）の「P2への追加観点（クラウドIP・アクション上限を"抽象"で提示）」を、今回**同業OSSの実数つき既定値で"一次具体化"**し、さらに**2枚の新観点（第1層UAリストの鮮度・第3層エージェンティックブラウザ指紋）**を足した。**第18回P2追加観点・実装照合表（P0-P3済）とは重複させない（第18回は"手法名の列挙"どまり／今回は"実数つき既定値＋新脅威の名指し"）。コードは触っていない。** テーマ転換＝前回まで2回入っていたビート2（指標定義）を離れ、鉄則「ビート2の3連続を避け・次はビート1へ明確に舵」に従いビート1（計測精度の敵＝bot除外の現行定石）単軸。

### 【P2への追加観点 第2弾（新種ではない）】bot除外の"現行の当たり前3層"を一次で具体化＝(1)UAリストの鮮度 (2)クラウドIP帯遮断の実数 (3)アクション上限の実数 ＋2026新脅威エージェンティックブラウザは第3層(suspect_bot)が最後の砦

- **現象（ビート1・一次）＝現行定石は3層**：同業のオープンソース計測ツールが"既定で"持つbot除外は3層に整理できる。
  - **第1層＝UA(名札)で弾く／本家＝IAB/ABC国際スパイダー&ボットリスト（S・業界標準）**：GA4が既定使用。**2006年ABC(英)+IAB(米)発足・毎月更新・許可リスト+拒否リストの3ステップUA照合**。ただし**"素直に名乗る良性bot(検索クローラ/監視ツール)しか捕まえない"**（名札を偽る相手には無力）。
  - **第2層＝IP(来る場所)で弾く／Plausible（A・OSS一次）**：**データセンター/クラウドIP帯を約32,000帯"既定で"除外**。2023年2月以降で**偽ページビュー約14億件ブロック**を公表。層構成＝①UA照合 ②リファラースパム除外 ③データセンターIP遮断(≒32,000帯) ④不自然挙動検知の4段。
  - **第2/第3層の実装例＝Matomo（A・OSS一次）TrackingSpamPrevention**：(a)クラウドIP遮断(AWS/Azure/DigitalOcean/GoogleCloud/Oracle・「人間はVPN経由でない限りクラウドから計測要求を出さない」と明記) (b)ヘッドレス検知(**UAをカスタム偽装されると検知不能**) (c)1来訪あたりアクション上限(**通常約100〜300で頭打ち・超過は記録停止＋IPを最大24時間遮断＋管理者へメール通知**)。加えて「JSトラッカーはJS実行ブラウザの活動しか記録しない＝伝統的botは自動除外／高度bot・ヘッドレスはJSを実行し人間に見える」と一次明言。
- **現物確認（目付がgrep・過剰批判はしない＝当たりを認める）**：
  - Loku の P2 は**二段実装＝UA入口除外（`BOT_UA_RE`・handoff-demo/app.mjs 13-16行）＋挙動フラグ `suspect_bot`（277行・タグ発火させず実名導線に乗せない隔離）＋`GET /api/attn/bot-report`（692-699行）で除外件数を可視化**（GA4は黙って消すが、うちは"消した件数"を店主に見せる＝信頼の担保）。**3層のうち第1層(UA)と第3層(挙動)を既に持ち、"黙って消さない"点は同業より一段誠実＝当たり。**
  - **抜けは第2層＝クラウド/データセンターIP帯の遮断を1本も持たない**（P2はUA＋挙動のみ・IP層なし）。
  - 第1層の `BOT_UA_RE` は**固定約10語のリスト**（`/(bot|crawler|spider|scrapy|headlesschrome|puppeteer|playwright|phantomjs|python-requests|selenium)\b|curl\/|wget\//i`）＝コメントで自称する「IABリスト相当の最小版」だが、**IAB/ABCが"毎月"更新するのに対し書いた時点で凍結**＝新規の名乗りbotを取りこぼす"鮮度ギャップ"がある。
- **根拠URL（S/A一次・egress遮断のため検索経由でtraced）**：
  - IAB Tech Lab「IAB/ABC International Spiders and Bots List」（S）https://iabtechlab.com/software/iababc-international-spiders-and-bots-list/ ／ IAB Europe Q&A https://iabeurope.eu/international-iababc-spiders-and-bots-list/
  - Plausible「Google Analytics counts bots as real traffic」（A）https://plausible.io/blog/testing-bot-traffic-filtering-google-analytics ／ 約32,000帯・14億件＝同社X告知 https://x.com/PlausibleHQ/status/1816447266208485510
  - Matomo「Tracking Spam Prevention」（A）https://matomo.org/faq/how-to/block-spam-and-bot-traffic-with-tracking-spam-prevention/
  - Google Analytics Help「Known bot-traffic exclusion」（S・GA4がIABリスト既定使用）https://support.google.com/analytics/answer/9888366
  - 現物: loku-tuning-plugin/handoff-demo/app.mjs 13-16/263-268/277/692-699行
- **対策案（射程を絞る・新種P番号は起こさない・採否はDaiya/メイン判断）**：
  - **① 第2層＝クラウドIP帯の隔離**：`app.mjs` collect で送信元IPがクラウド帯（AWS/Azure/GCP/DO/Oracle）なら `suspect_bot` 相当で隔離。主戦場（LINE→LP・モバイル実機）の正規客はモバイルキャリア/家庭回線＝**データセンターIPからの collect はほぼ確実に自動化**。**全弾きでなく `bot-report` に載せて可視化**（現状 `suspect_bot` 思想を踏襲）。
  - **② 第3層＝アクション上限**：1匿名IDが短時間に不自然回数 collect を叩いたら隔離（Matomo＝約100〜300が目安）。
  - **③【新】第1層＝UAリストの鮮度**：`BOT_UA_RE`（固定約10語）を、維持されているリストの参照 or 定期更新に寄せ、新規の名乗りbotの取りこぼしを減らす。
  - **④【新】第3層＝エージェンティックブラウザ指紋**（下記の2026新脅威対策）。
- **【2026新シグナル＝エージェンティックブラウザ（A→traced）】**：AIが代わりにページを操作するブラウザが一般化。**Perplexity Comet＝エージェント経由トラフィックの48.12%（前年比+7,851%）・ChatGPT Atlas＝21.33%・2製品で約70%**（Human Security・2026年4月）。両者とも**Chromiumベース＝"普通のブラウザ"の名札／CometはユーザーPC上のChromiumセッションで動く＝住宅回線IP＋普通のUA＋JS実行**で来て人間の来訪と見分けがつかない（PerplexityはIP/ASNを広くローテーション）。＝**第1層(UA)も第2層(IP帯)も素通りし、第3層＝挙動（Lokuの `suspect_bot`）だけが最後の砦**。第18回が「JS実行ヘッドレスAIエージェント」と抽象で呼んだ脅威が、名前と実測シェアを持つ製品になった到達点。
  - **対策案④**：`suspect_bot` ヒューリスティクスに**「高アクション密度＋滞在ほぼ0（active_sec≒0）＋スクロール深度0 の同時成立」**を明示条件として追加。**Lokuが既に持つ `active_sec`／箱ごと読了率／スクロール深度（=人間らしい関与のムラ）がそのままこの挙動検知の入力になる**＝UA/IPを欺く相手を"やったこと"で捕まえる。素のピクセル計測(PVだけ)よりこの波に構造的に強い。
  - 根拠URL：Human Security「ChatGPT Atlas vs Perplexity Comet」https://www.humansecurity.com/learn/blog/chatgpt-atlas-vs-perplexity-comet-agentic-browsers/ ／ Vouched「Perplexity Agent Detection Guide」https://www.vouched.id/learn/blog/perplexity-agent-detection-guide ／ Seresa「...Already in Your Analytics」https://seresa.io/blog/ai-bot-filtering/chatgpt-atlas-and-perplexity-comet-are-already-in-your-analytics
- **検証方法**：実機E2E（メイン領分・1スタジオ目本番化時・P7〜P19と同じ境界テスト群で）。①クラウドIP帯の collect が `suspect_bot` として隔離され `bot-report` に残るか ②アクション上限超の匿名IDが本番集計から外れ監査には残るか ③**負のテスト＝企業VPN/商用VPN経由の"本物客"がクラウドIP判定で誤隔離されないか／正規のヘビー閲覧客がアクション上限で誤って切られないか**（データセンター遮断リスト＋VPN許可リストCIDRの併用が2026定石＝全弾きは危険）④エージェンティックブラウザ指紋（高密度＋滞在0＋スクロール0）で AI来訪が隔離され、迷い/止まり/ムラのある本物客は素通りするか。
- **優先度**：**中〜低（P2のenrichment）**。UA偽装ヘッドレス＋エージェンティックブラウザという"UA/IPを欺く相手"が急増中（+7,851% YoY）＝挙動層の質が数字の信頼度を左右するため、①②③は"データ破損防御"寄りで中、③④は"精度refine"で低〜中。実装・QA・採否・優先度はメイン領分／Daiya。
- **⚠️見廻り（lp-mimawari）へ申し送り**：第2層（クラウドIP判定）は**送信元IPアドレスを条件に使う**＝個人情報/プライバシー（IPの扱い・保存期間）の論点があり得る。可否・保存設計の線引きは法規制領分＝見廻りの判断を仰ぐべき点（第18回申し送りの再掲・継続）。
- **位置づけ（テーマ転換・ビート1 bot除外 単軸）**：前回P21（ビート2 engaged-session定義）からローテーションし、"ビート2の3連続"を避けてビート1（計測精度の敵）へ明確に舵。交差フロンティア(P13〜P18)には戻らず。テーマ履歴＝bot(第18)→session区切り(第19)→決断面(第20)→engaged-session(第21)→bot除外現行定石(第22)。起源掘りは"botの自己申告(robots.txt/UA honor system・1994 Koster→RFC9309 2022)"を選び、"なぜ第3層(挙動)が最後の砦になるのか"の歴史的根拠（名乗りに頼る第1層の前提=正直な相手、がエージェンティックブラウザで完全に崩れた）とした。

## 追加の種（2026-08-09・目付第23回巡回からの還流）

**前提**：以下は**新規P番号を起こさない**。ビート3（決断面の移動）を3回ぶりに主役へ戻した偵察の還流で、既存の **P11（決断面surface＝bookingの着地面）** と **P5（起源クリックID非依存化＝流入の紐付け）／reach_path 追加観点（第20回・2026-08-06）** への**追加観点「第2弾」**。実装照合表（P0-P3済）・P5・P6・P7〜P19・P20系（reach_path第1弾）・P21（engaged下限）とは重複させない。**コードは触っていない。**

### 【P11＋P5 reach_path 追加観点 第2弾（新種ではない）】決断面が“LPの前＝AI回答面／AI予約代行”へ一段移った現象を、reach_path で正直に扱い、かつ「一度もLokuに触れない構造的天井」を明示する

- **現象（ビート3・S一次/準一次）**：Google I/O 2026（2026-05-19・公式ブログ）で AI Mode の**エージェント予約（agentic booking）**をローカルサービスへ拡張。**美容・ペットケア・住宅修理など選択カテゴリで「本人に代わってAIが店へ電話・予約」が2026年夏に全米展開**（美容＝Loku主戦場スタジオの隣）。レストラン予約は先行して4月に8か国展開済み。＝**予約という決断が検索結果（AI回答）の中で完結し、客は自店LPにもGBPにも来ずに決着する**。さらに実測（Sterling Sky／Joy Hawkins）で**新AIローカルパックに載る店は旧3枠の約32%（5,943 vs 18,330店・322市場の88%で減少）**＝決断面がAI回答へ寄るほどLP到達の母数そのものが構造的に縮む。第20回（LINEミニアプリタブ＝LP非経由の“到達路”）の**次の段＝そもそもLP“来訪”自体が発生しない面**が現れた。
  - **3ビート横断で同方向（第20回の再確認＋一段進行）**：GBP＝ローカルパックのワンタップ電話ボタン撤去が2026も継続（Google公式一次告知は今回も出ず＝2026-07-16見切り継続）／Instagram＝キャプション直リンクはMeta Verified限定のまま全体展開なし／Google検索＝**ローカル検索の68%にAI Overviews出現・AIO出現時83%ゼロクリック・AI Overviewのリンクは1.5%しか店サイトへ行かない（下段B）**。3プラットフォームがそろって「決断を自分の内側・AI回答の中へ引き込む」方向で一貫。
- **現物確認（目付がgrep・過剰批判はしない・現物読みで“既に堅い部分”を切り分け）**：(1) `POST /api/attn/booking`（app.mjs 429-435行）は `{friend_id}` のみで `store.bookings.add(d.friend_id)`＝**“どの面で決めたか”を持たない**のは P11 既特定。(2) 第20回で足した論点＝**「その面へどの到達路（reach_path）で来たか（lp/richmenu/miniapp_tab/unknown）」を持たない**。(3) **今回の新論点＝reach_path の enum が“LP経由 or LINE内経由”しか想定しておらず、「AI回答面（AI Overview/AI Mode）経由でLPへ来た来訪」と「AIが予約を代行し一度もLPに来ない来訪」を区別する値が無い**こと。(4) 流入 `entry_query/entry_pos/entry_health`（app.mjs 283-288行・P5が受け持つ）は、**AI回答経由だと referrer が google系AI面 or 空になりやすく**、入口ブラインドが第20回のタブ経由に続いて更に拡大。(5) ⚠️既存の `surface`（app.mjs 478-493行＝`/api/attn/product-events`/`product-funnel`＝自己改善画面のステップ計測）とは**別名前空間**（P14で確認済）＝流用しない。
- **対策案（射程を絞る・新種P番号は起こさない・採否はDaiya/メイン判断）**：
  - **① reach_path に AI回答面の値を任意で足す**：第20回の `reach_path: lp / richmenu / miniapp_tab / unknown` に **`ai_answer`（AI Overview/AI Mode等の回答面からLPへ着地）** を1値追加。referrer が空/AI面ドメインのときに推測でLPに寄せず `ai_answer` or `unknown` で正直にラベリング。件数率は後方互換（reach_path なし＝従来集計に一致）。
  - **②【本質・より重要】“AI予約代行＝一度もLokuに触れない構造的天井”を明示的に扱う**：agentic booking で予約が完結した客は **LP来訪0のまま実名台帳にも因果の入力（来訪データ）にも現れない**＝これは「reach_path=unknown」ですらなく**レコードが存在しない天井**。P9で確立した規律「**7日超前・別端末は推測で埋めず“辿れた範囲”を正直に**」と同型で、**この天井を推測で埋めない／“予約数とLP来訪数の乖離”を異常でなく「AI経由（測れない）」と説明できる注記を効果台帳・ダッシュボードに持つ**ことを観点として記録（数字は作らない）。外部（GBP/Google予約・電話計測）との突合で母数を補足するのは**見廻り／メイン領分**。
- **根拠URL**：Google公式ブログ「Search's I/O 2026 updates: AI agents and more」（2026-05-19・agentic booking 美容/ペットケア/住宅修理・全米夏展開） https://blog.google/products-and-platforms/products/search/search-io-2026/ （本文egress遮断＝検索経由trace・存在/要旨確定＝S一次） ／ Sterling Sky「The State of Local SEO in 2026」（Joy Hawkins・AIローカルパック32%＝5,943 vs 18,330店・322市場88%減少・A→traced） https://www.sterlingsky.ca/the-state-of-local-seo-in-2026/ ／ 補強 https://www.getpassionfruit.com/blog/google-i-o-2026-every-announcement-and-what-it-means-for-seo-and-geo （B→traced）
- **検証方法**：実機E2E（メイン領分・1スタジオ目本番化時・P7〜P19と同じ境界テスト群で）。①AI回答経由のLP着地が `reach_path=ai_answer`（or 正直に unknown）で記録され、LP直来訪と切り分くか ②reach_path なしの後方互換（従来件数集計に一致）③P11/P17の面別台帳で reach_path 軸が第20回の miniapp_tab と ai_answer の両方を取れるか ④product-funnel の `surface`（別名前空間）と非混線 ⑤**“乖離注記”＝AI完結予約でLP来訪0の期間に、予約数だけ動きLP来訪が動かない状態を「異常」でなく「AI経由（測れない天井）」と表示できるか（負のテスト＝正常な乖離をアラートで誤検知しない）**。
- **優先度**：**中**（データ破損防御でなく“新しく測れる価値”の enrichment＋入口ブラインド拡大／構造的天井の正直な明示。2026の「決断面がLPの前＝AI回答面へ移る」潮流に対する土台防御）。実装・QA・採否・優先度はメイン領分／Daiya。
- **⚠️見廻り（lp-mimawari）へ申し送り**：AIが本人に代わって予約・電話を代行＝「誰が申し込んだか（本人同意・なりすまし）」「AI経由予約でもLP上の予約導線・特商法/景表法表示の射程は変わるか」の法規制論点。可否・表示設計の線引きは法規制領分＝見廻りの判断を仰ぐ点。
- **位置づけ（テーマ転換・ビート3 決断面 単軸・久々に主役復帰）**：前回P22（ビート1 bot除外）からローテーションし、"bot/ビート1の連続"を避けて**3回ぶりにビート3＝決断面の移動**へ。テーマ履歴＝session区切り(第19)→決断面(第20)→engaged-session(第21)→bot除外(第22)→決断面/AI回答面(第23)。交差フロンティア(P13〜P18)には戻らず。**第20回のreach_path(LINEミニアプリタブ)に続く“第2弾”＝前回が「LP非経由の到達路」で残した所を、今回「そもそもLP来訪が発生しないAI回答面/AI予約代行」で一段深めた**（第22回の"追加観点 第2弾＝前回が抽象/構造で残した所を新シグナルで埋める"還流の型を、ビート3でも適用）。起源掘りは Duplex(2018)→Reserve with Google→agentic booking(2026) の系譜を選び、07-25「決断面が移動する“方向”」の到達点＝“決断の主体が客からAIへ交代した瞬間”の歴史的必然を根拠づけた。**新種は起こさず既存P11/P5への追加観点に留める（seed-sprawl回避）。**

## 追加の種（2026-08-11・目付第25回巡回からの還流）

**前提**：以下は**新規P番号を起こさない**。既存の **効果台帳＝cause-outcomes / change-outcomes（app.mjs 788-841行）＋その上に載るクロス立方体 P14（面×価値）・P16（頻度×価値）・P17（面×来訪回）・P15（来訪エピソード）・P18（価値×結合の厚み）** への**「最小セル閾値ガード」追加観点**。ビート2（計測ツールの“指標定義以外”の定石）を単軸にし、第24回の締めが名指しした「ビート1/広告ブロッカーの連続を避け・ビート2の指標定義以外 or ビート3の決断面以外へ」の（a）を選択。**P14〜P18は“クロス集計を出す”種／今回は“出したマスを門番する”ガード＝非重複。実装照合表（P0-P3済）とも重複させない。コードは触っていない。**

### 【効果台帳（P14〜P18クロス集計 / cause-outcomes / change-outcomes）への追加観点＝「最小セル閾値ガード」（新種ではない）】少人数の1マスで出した“率”を、そのまま断定値として出さない（伏せる／注記／“その他(サンプル不足)”へ丸める）

- **現象（ビート2・一次/準一次で3方向が同一結論へ収束）**：計測ツール界は「少人数のマスで出した率を信じるな／見せるな」を、**別々の力から同じ結論**として標準装備している——
  - **(1) 性能/コスト＝高基数の(other)丸め**：GA4は1日500種超の値を持つ列を「高基数」と呼び、1レポート1日50,000行で頭打ち→あふれを `(other)` に丸める（**S一次** support.google.com/analytics/answer/12226705）。PostHogも内訳は上位25値＋最大3プロパティに初期制限（**A一次** posthog.com/docs/product-analytics/trends/breakdowns）。
  - **(2) プライバシー/再識別＝小セル秘匿（thresholding）**：GA4は「レポート閲覧者が個々のユーザーの身元を推測できないよう閾値を適用」＝**人数が少なすぎるマス（目安50人未満・Google Signals併用時＝閾値はB→traced）を丸ごと伏せる**（Google公式記述＝**S一次**／数値は kissmetrics/analytify **B→traced**）。源流は k-anonymity（Sweeney 2002・**学術S**・米国民87%がZIP+生年月日+性別で一意）。
  - **(3) 統計＝最小サンプル/「率は幅」**：A/Bは「1条件あたり成約おおむね100件以上で率がやっと安定」「50人3成約=6%は統計的に無意味」「率はひとつの数字でなく幅」（AB Tasty/Invesp/Kaushik/Sophisticated Cloud＝**A/B→traced**）。
- **現物確認（目付がgrep・過剰批判はしない・現物読みで“既に堅い部分”を切り分け・19回連続）**：
  - **`change-outcomes`（app.mjs 810-841行）＝半分堅い＝当たり**：(a) 母数 `visitors`/`booked` を**生で返す**（分母を隠さない＝「率は幅」の前提を満たす）／(b) **勝敗を自動宣言しない**＝`result: (baseline.visitors===0 || treatment.visitors===0) ? 'unknown' : 'pending_review'`＝**ゼロセルは抑制・それ以外は“人（番人）の判断待ち”**＝A/Bの「少人数で勝ちと言うな」と一致。
  - **穴は1点＝“ゼロ以外の薄いマス”に最小サンプルの床が無い**：`change-outcomes` は n=1/n=2 でも `booking_completed_rate` と `delta_pp` を計算して出す（ゼロだけ 'unknown'）。`cause-outcomes`（788-807行）は**最小母数の門番が無く** `booked_rate = Math.round(r.booked/r.n*100)`＝離脱理由 n=1 が偶然1件予約すると `booked_rate:100`。しかも `cause-outcomes` は自己最適化（打ち手優先度学習）の**入力**（コメント「母数が多い順=着手優先度の目安」＝n重要は認識済だが率自体は素で出す）。
  - **クロス立方体（P14〜P18）は“最も痩せる位置”**：surface×tier×visit_count の3軸クロスは、**1スタジオ目の小母数で各マスが客1〜3人**になりやすい＝薄いマスが最も量産される。
  - **非該当を正直に切り分け**：Lokuは**店内メモリの単一テナント台帳**（列指向巨大DBでない）＝(other)の“コスト崩壊”は非該当／クロス軸は**店主区分の低基数enum名札**（surface/tier/visit_count）＝高基数(other)問題の主因にも非該当。**＝効く力は(2)小セル秘匿＋(3)最小サンプルの2つに絞れる**（(1)コストは非該当）。⚠️既存 `surface`（app.mjs 478-493行＝product-events/product-funnel＝自己改善画面ステップ・別名前空間・P14で確認済）とは無関係＝流用しない。
- **対策案（コードは触らない・採否と閾値kはDaiya／プライバシー面は見廻り）**：
  - **(a) 最小セル床を“ゼロ”から“k”へ一般化**：`change-outcomes` の `visitors===0 → 'unknown'` を `visitors < MIN_CELL → 'insufficient_sample'（率=null＋n併記）` へ引き上げ。`cause-outcomes` の `booked_rate` も `n < MIN_CELL` のとき率を出さず「n少・参考値」注記 or 別バケツへ。**既存ゼロガードの一般化＝新機構でない**。
  - **(b) クロス立方体は“その他(サンプル不足)”へ丸める**：P14〜P18の各マスで `n < MIN_CELL` のマスを個別の率で出さず `(サンプル不足)` バケツへ集約（GA4の(other)・PostHogの上位N＝“薄いマスは並べない”の移植）。
  - **(c) 率は必ず母数(n)同伴**：どの台帳の率も `{rate, n}` セットで返し、率だけの独り歩きを構造的に禁じる（`change-outcomes` は既にこれ＝台帳全体へ横展開）。
  - **(d) 断定でなく“保留/幅”を既定に**：`result:'pending_review'` の思想（自動で勝ちと言わない）を cause-outcomes/クロス立方体にも敷衍。閾値 k の既定値・匿名集計としての可否は**見廻り（k-anonymity=再識別防止の法規制論点）**の判断を仰ぐ。
- **根拠URL**：GA4 Cardinality（S一次）https://support.google.com/analytics/answer/12226705 ／ GA4 Data Thresholds（Google記述=S一次・数値=B→traced）https://kissmetrics.io/blog/ga4-data-thresholds-fix ・ https://analytify.io/ga4-data-thresholding/ ／ PostHog breakdowns（A一次）https://posthog.com/docs/product-analytics/trends/breakdowns ／ A/B最小サンプル（A/B→traced）https://www.invespcro.com/blog/calculating-sample-size-for-an-ab-test/ ／「率は幅」https://www.sophisticatedcloud.com/all-blogs/your-websites-conversion-rate-is-a-range-not-a-number ・ https://www.kaushik.net/avinash/excellent-analytics-tip5-conversion-rate-basics-best-practices/ ／ k-anonymity（学術S）https://epic.org/wp-content/uploads/privacy/reidentification/Sweeney_Article.pdf ／ 現物: handoff-demo/app.mjs（cause-outcomes 788-807／change-outcomes 810-841）
- **検証方法**：実機E2E（メイン領分・1スタジオ目本番化時・P7〜P19と同じ境界テスト群で）。①n=1の離脱理由/クロスマスで `booked_rate:100` でなく「参考値(n=1)」or “サンプル不足”バケツで出るか（負のテスト＝偶然の1件を必勝面と誤学習しない）②`change-outcomes` の n=1/2 が 'insufficient_sample' で保留され、'pending_review' の自動誤宣言を招かないか ③MIN_CELL 未満のマスを丸めても、母数が閾値を超えたら従来どおり率が出る（後方互換）④率が必ず n 同伴で返る ⑤テナント越境RLS・同意ゲートを小セル集計でも踏襲。
- **優先度**：**中**（データ破損防御でなく“数字の誠実さ”＝小母数の偽陽性で自己最適化の打ち手優先度を誤学習させない防御＋再識別の副次防御。1スタジオ目=小母数=クロス立方体が最も痩せる本番タイミングに直結）。実装・QA・採否・閾値k・優先度はメイン領分／Daiya。プライバシー面（kの根拠・匿名集計の可否）は見廻り。
- **⚠️見廻り（lp-mimawari）へ申し送り**：最小セル閾値は統計の誠実さであると同時に**再識別防止（k-anonymity）**の顔を持つ。1スタジオ目の小母数で「来訪回×価値×決断面」の1マスに該当1名＝**匿名集計でも実名の1人が透ける**可能性。閾値 k の値・匿名集計としての可否・保存設計は法規制領分＝見廻りの判断を仰ぐ（第22回のクラウドIP判定申し送りに続く“集計×プライバシー”の論点）。
- **⚠️番人(qa-auditor)へ申し送り**：`change-outcomes` の `result:'pending_review'`（少人数で勝ちと言わない）は当たり＝この保留を人が握る運用を維持。QA境界テスト＝台帳の各マスに**母数nを必ず併記**し、n=1で率が“注記付き参考値”として出ること・MIN_CELL丸めの後方互換を確認。
- **位置づけ（テーマ転換・ビート2 指標定義以外 単軸）**：第24回（ビート1 広告ブロッカー）からローテーションし「ビート1の連続を避け・ビート2の指標定義以外へ」の指示どおりビート2へ。ただし**session/engaged/bounce の“指標定義”鉱脈（第18/19/21）とは別サブ＝“データモデリング/標本の規律（小セル・基数・最小サンプル）”**＝“指標定義以外”を満たす。テーマ履歴＝決断面/AI(23)→広告ブロッカー(24)→**小セル/最小サンプル(25)**。交差フロンティア(P13〜P18)には戻らず、**その上に載る“ガード”**として非重複。第24回の還流型「新種ゼロで実り多い＝良い設計(change-outcomesの母数開示/pending_review)を明文化して守る＋残る穴(最小サンプル床)を1点に絞る」を継承。起源掘りは統計局のセル秘匿→Sweeney k-anonymity(1998/2002)の系譜で「集計すれば匿名/安心」という前提が壊れた瞬間を根拠づけた。

## 追加の種（2026-08-12・目付第26回巡回からの還流）

**前提**：以下は**新規P番号を起こさない**。ビート1（生の計測精度）単軸で「背景タブのタイマー凍結×可視復帰の時計(dt)」を再点検し、既存の **P12（可視復帰の時計＝2026-07-29）** ／ **P12＋タグ発火（engaged-session 10秒下限＝2026-08-07）** ／ **P15（来訪エピソード境界＝分オーダー）** とは**重複しない「P12 の“長時間離席は安全”という自己前提の1点訂正＋対策の主従入れ替え」**。今回の横断探索で得た新シグナル（WKWebViewの**JS完全凍結**をApple一次で確定＝機構の格上げ／web-vitals公式の“復帰境界を信用しない”定石）で、P12本体が抽象で残していた「復帰境界のすり抜け条件」を精緻化した。**コードは触っていない。**

### 【P12 への追加観点（新種ではない）＝“25秒超の離席は無操作ゲートが弾く＝長時間離席は安全”に1つ例外＝「復帰直後のタップ自身がゲートをリセット」→ 対策(b)dtクランプ／異常dt加算スキップを“保険”から“必須の芯”へ格上げ】
- **P12本体の結論の訂正点（1点）**：P12は現象整理で「(2) 25秒以上の離席は無操作ゲート(`now-lastActivity<IDLE_MS`・347行)が弾く＝**長時間離席は安全**、漏れは25秒未満の往復ごとの数秒＝“塵積”」と評価していた（314-316行）。**この(2)は“離席する<u>直前</u>の操作”だけを想定している**。だが `lastActivity` は `scroll/mousemove/touchstart/touchmove/keydown/wheel/pointerdown`（325-326行）で更新される＝**復帰してLPを再び触る“<u>そのタップ／スクロール自身</u>”が `lastActivity=now` にリセットする**。もしその操作が**復帰後の最初の `tick()` より先**に発火すると、たとえ3分離席していても `now-lastActivity≈0 < IDLE_MS(25秒)` となり `activeGate=true`＝**復帰直後の1刻みの巨大 `dt`（＝離席まるごと・数分）が `totalActive` と“可視中の箱”の `activeView`(362行) に一発加算**されうる（例えると：店員が別室に3分呼ばれ、戻った瞬間にお客さんが「すみません」と声をかけた＝その声で“今も接客中”とみなし、居なかった3分を接客時間に足してしまう）。**＝P12の「長時間離席は安全」には“復帰即操作”という例外があり、最悪ケースの上限は「数秒の塵積」でなく「復帰即タップ客の分単位の単発スパイク」まで伸びる**。
- **主戦場での機構の格上げ（今回のS一次）＝“間引き”でなく“完全凍結”ゆえスパイクはほぼ確実**：P12本体は「iOSは裏に回るとJSが数秒の猶予後に凍る（実測A）」と書いていた。今回**Apple一次（radar rdar://7739943＋Apple Developer Forums）で「WKWebViewはアプリが背景化するとJS実行を<u>完全に停止</u>し、前面復帰で再開する」**を確認＝主戦場のLINE内ブラウザでは復帰 `dt` は**確率的でなくほぼ確実に「離席していた全時間」**になる。加えて非WKWebView（PC/Android等）でも背景タイマーは**budget方式で約1秒に丸め・5分超で毎分1回**（MDN/Chrome S）＝復帰dtは任意に巨大化しうる。→ **P12の`lastTick`凍結前提そのものが、主戦場では“猶予後に凍る”でなく“即・完全に凍る”へ強まる**。
- **対策の主従入れ替え（P12対策案 324-327行の(a)(b)の重みを更新）**：
  - P12は **(a)可視復帰で `lastTick=Date.now()` 取り直し** を第一対策、**(b)`dt=Math.min(…, TICK/1000*2)` のクランプ** を「(a)より雑だが取りこぼしにくい保険」と位置づけていた。今回の例外を踏まえると、**(a)は `visibilitychange(visible)` ハンドラと復帰後最初の `tick()`／ユーザーのタップの“発火順序”に依存**する（(a)が刻みより先に走れば穴は塞がるが、順序保証は仕様上ない）。**順序に依存せず必ず効くのは(b)側**＝刻みの計上時点で `dt` を頭打ちにする／**「`dt` が刻み間隔TICKを大きく超えたら“復帰境界”とみなしその刻みは加算をスキップ（`lastTick` だけ取り直す）」**。→ **(b)（またはこの“異常dtゲート”）を「保険」から「必須の芯」へ格上げ**し、(a)は併用の補助に降ろす。＝**「(a)で境界を消せなくても、(b)で巨大dtは必ず頭打ち」の二段**にすると順序race耐性ができる。**コードは触らない・設計材料のみ。**
  - 業界の裏書き（A・機構=S）：**web-vitals（Google公式）は「背景化するとブラウザは追加コールバックを発火しない前提で、`visibilitychange(hidden)` の瞬間に値を確定させ、復帰を跨いだ積み上げを信用しない」**設計＝**“復帰の境目は信用しない（跨いで積まない）”が定石**。`requestAnimationFrame` も背景で停止＝復帰まで時間が“凍る”ため、ゲームループ等では**delta-timeを必ずクランプ**するのが常識（MDN/一般定石）。Lokuの(b)クランプはこの定石の現物版。
- **他種との非重複（実装照合の要）**：**P12本体**（可視復帰の時計＝穴の特定＋対策(a)(b)提示）に対し、本追加観点は**「(2)長時間安全という結論の例外条件の特定」＋「(a)(b)の主従入れ替え」**の2点差分＝結論と優先順位の訂正。**P12＋engaged10秒下限**（第21回・セッション側からのタグ誤点火backstop）とは別軸（あちらは“関与の下限”、本件は“時計のdt上限”）。**P15**（来訪エピソード境界＝分オーダーの“別来訪”区切り）とも別レイヤー（本件は同一エピソード内の秒オーダーの時計）。実装時は「(a)可視復帰リセット」「(b)dtクランプ」「P7 bfcache復帰リセット」が**同一往復で二重に走らない**ことだけ確認（P12本体317行の非重複メモを踏襲）。**新種P番号は起こさない。**
- **根拠URL（機構＝S、定石＝A、現物＝目付grep）**：
  - Apple radar rdar://7739943「WKWebView does not suspend JS when app is backgrounded」＋Apple Developer Forums（WKWebViewは背景でJS<u>完全停止</u>・前面復帰で再開）https://openradar.appspot.com/7739943
  - MDN「Window: setTimeout()」背景タブのクランプ（背景は約1秒・S）https://developer.mozilla.org/en-US/docs/Web/API/Window/setTimeout ／ Chrome for Developers「Heavy throttling of chained JS timers（Chrome 88〜・5分超で毎分1回）」https://developer.chrome.com/blog/timer-throttling-in-chrome-88
  - GitHub GoogleChrome/web-vitals（背景化後はコールバック不発火→hiddenで確定・復帰跨ぎを信用しない・A）https://github.com/GoogleChrome/web-vitals
  - MDN「Window: requestAnimationFrame()」（背景で停止＝復帰まで時間が凍る・S）https://developer.mozilla.org/en-US/docs/Web/API/Window/requestAnimationFrame
  - 現物: loku-tuning-plugin/index.html `tick()` 342-349行（`dt=(now-lastTick)/1000; lastTick=now; if(activeGate) totalActive+=dt`・per-box `activeView+=dt*coverage` 362行）／`markActivity` と操作リスナ 325-326行／`IDLE_MS=25000` 289行／可視復帰ハンドラは無し（visibilitychange は hidden時flushのみ 475行）
- **検証方法（P12検証②の拡張）**：実機E2E（メイン領分・1スタジオ目本番化時・P7〜P19と同じ境界テスト群で）。①**「3分アプリ切替→戻って“即タップ”」**（復帰後最初の刻みより先に touchstart/scroll を起こす）で、`active_sec` と各box `engagement` が**3分を拾わない**こと＝**現状(dtクランプ無し)では条件次第で拾い／(b)クランプor異常dtスキップ後は拾わない**の出し分けを確認（従来のP12検証①②「15秒往復・24秒 vs 26秒」に加える負のテスト）。②(a)可視復帰リセットのみ実装した場合でも、**ハンドラ順序を人為的に入れ替えた**時に穴が残らないか（=(b)が芯として効くか）。③P7 bfcache復帰リセット・P12(a)可視復帰リセット・(b)クランプが**同一往復で二重に走らない**こと。④P1(単調増加マージ)と衝突せず途中flushが飛んでも巻き戻らないこと。
- **優先度**：**P12据え置き（低〜中）**——防御的リファインの範囲は変えないが、**最悪ケースの上限の見立てを「25秒未満の往復ごとの数秒（塵積）」→「復帰即タップ客の分単位の単発スパイク」へ訂正**。頻度は小さいが**1件あたりの歪みが大きく、当たる相手が最重要（戻ってタップ＝最も買う気の客）**＝engagement/タグ/因果入力への影響は無視しにくい。実装1〜数行で軽い（(b)は `tick()` 1行）。**採否・優先度・実装・QAはDaiya／メイン領分。コードは触っていない。**
- **位置づけ**：交差フロンティア(P13〜P18)出尽くし後の成熟モード＝**新種を起こさず「既存種P12の結論の1点訂正＋対策の主従入れ替え」**（第22回“追加観点第2弾”／第24回“良い設計を守るガード”／第25回“既存ゼロガードの一般化”に続く**“既存種を新シグナルで精緻化する還流型”の4例目**）。テーマは背景タブ凍結(P12)の起源(2026-07-26既掘)に対し、今回は現物への当てはめを一段深く＝「省電力最適化(可視API/タイマー凍結)が計測の穴を生む」構図の実装面での詰め。

## 追加の種（2026-08-13・目付第27回巡回からの還流）

**前提**：以下は**新規P番号を起こさない**。ビート3（決断面の移動）を単軸にし、既存の **P11（決断面surface＝bookingの着地面）** と **P5（起源/流入の紐付け）／reach_path 追加観点（第20回=ミニアプリタブ・2026-08-06／第23回=AI回答面 ai_answer・2026-08-09）** への**追加観点「第3弾」**。実装照合表（P0-P3済）・P5・P6・P7〜P19・P20系(reach_path第1弾)・P21(engaged下限)・P23系(reach_path第2弾ai_answer)・第25(小セル)・第26(P12訂正)とは重複させない。**コードは触っていない。**

### 【P11＋P5 reach_path 追加観点 第3弾（新種ではない）】Instagramの comment-to-DM（Meta公式 Private Replies API）で“予約という決断がDMの会話内で完結する面”を確定＝reach_path に `ig_dm` を足し、かつ「まだら計測（LP経由=測れる／DM内完結=天井）」を第23回 ai_answer の規律で横展開
- **現象（ビート3・S一次）**：Instagramの「投稿にコメント→自動で個別DMが届く→そのDMで予約完結」というコメント誘導DM（comment-to-DM）は、外部ツールの裏技でなく**Meta公式の「Private Replies」API**で動く正規機能だと一次で確定。仕様＝**自分の投稿/広告への公開コメントに対し、投稿から7日以内に“1通だけ”の個別DMを自動送信**（元コメントへのリンク自動付与）・送信は `/<IG_ID>/messages`・宛先はIGSID・**ビジネス/クリエイター垢向けに Messenger API for Instagram で明示サポート**。＝**予約という決断が“公開の投稿”でなく“1対1の会話(DM)の内側”で起きる面**が公式土台に載った。第23回のGoogle AI回答面（決断がAI回答内で完結）に続く**「決断が会話・回答の内側へ入る」流れのMeta版**。
  - **3ビート横断で同方向（潮流の一貫）**：Google＝ローカルパックの電話ボタン撤去＋予約格上げ＋AI予約代行(第23回)／Instagram＝今回のcomment-to-DM(S一次)／LINE＝ミニアプリタブ・2026年5月アクションボタンUI刷新・同意簡略化必須化(2026-01-08)。主戦場3面すべてで「決断をプラットフォームの内側・会話の中へ引き込む」方向で一貫。
- **現物確認（目付がgrep・過剰批判はしない・現物読みで“既に堅い部分”を切り分け）**：(1) `POST /api/attn/booking`（app.mjs 429-435行）は `{friend_id}` のみで surface/reach_path を持たない＝P11 既特定。(2) **surface enum には `instagram_dm` が既にある**（P11(a)・app.mjs booking拡張案の語彙 `lp_cta/phone/line_richmenu/line_miniapp/line_chat/instagram_dm/gbp/unknown`）＝**今回は“新しい面”ではなく“既存面 instagram_dm の到達路と計測可否”の観点**。(3) 第20回 reach_path（lp/richmenu/miniapp_tab/unknown）・第23回 ai_answer の enum に、**IG DM経由でLPへ着地した来訪を区別する値が無い**。(4) この面は**“まだら”**＝(a)DM内の予約リンクが**自店LPを開けば計測できる**（第23回 ai_answer が「referrer空/AI面で入口ブラインド」だったのに対し、**DMは店主が導線=リンク先を握れるぶん計測余地がある**のが差）／(b)DM内でそのまま外部予約ページ（Google/専用スケジューラ）へ飛んで完結すると**一度もLPに来ない＝レコードが存在しない天井**（第23回 ai_answer の「一度もLokuに触れない構造的天井」と同型）。(5) ⚠️既存 `surface`（app.mjs 478-493行=product-events/product-funnel=自己改善画面ステップ・別名前空間・P14で確認済）とは無関係＝流用しない。
- **対策案（コードは触らない・採否はDaiya／同意設計は見廻り）**：
  - **① reach_path に IG DM経由の値を任意で足す**：第20/23回の `reach_path: lp / richmenu / miniapp_tab / ai_answer / unknown` に **`ig_dm`（Instagramのコメント誘導DM経由でLPへ着地）** を1値追加。referrer が Instagram系/空のときに推測でLPに寄せず `ig_dm` or `unknown` で正直にラベリング。件数率は後方互換（reach_path なし＝従来集計に一致）。
  - **②【本質】“まだら”を明示的に扱う＝測れる(a)と天井(b)を分ける**：DM内リンクが**自店LPを開いた予約**は `reach_path=ig_dm` で計測（＝ai_answer より測れる面）／**DM内で外部予約完結した予約**は第23回と同じ規律で**「一度もLokuに触れない天井」＝推測で埋めず“予約数とLP来訪数の乖離”を異常でなく「IG DM経由（会話内で決断・測れない）」と説明できる注記**を効果台帳/ダッシュボードに持つ（数字は作らない）。P9で確立した「名乗る前・7日超前・別端末は推測で埋めない」の横展開。
- **根拠URL（機構＝S一次、潮流＝B）**：
  - Meta for Developers「Private Replies — Instagram Messaging」（公開コメントへ7日以内に単発の個別DM・自動でコメントへのリンク付与＝S一次）https://developers.facebook.com/docs/messenger-platform/instagram/features/private-replies/
  - Meta for Developers「Send Messages — Instagram API」（`/<IG_ID>/messages`・IGSID宛＝S一次）https://developers.facebook.com/docs/instagram-platform/instagram-api-with-instagram-login/messaging-api/
  - LINE側の決断面内側化（S(仮)）https://www.lycbiz.com/jp/column/line-mini-app/service-information/mini_matome_202607/（2026年5月=LIFFブラウザのヘッダー/アクションボタンUI刷新・6月=OA連携基盤強化）
  - 現物: loku-tuning-plugin/handoff-demo/app.mjs（booking 429-435行=surface/reach_pathなし／surface語彙に instagram_dm 既存＝P11(a)案／別名前空間 surface=product-funnel 478-493行）
- **検証方法**：実機E2E（メイン領分・1スタジオ目本番化時・P7〜P19と同じ境界テスト群で）。①IG DM内リンク経由のLP着地が `reach_path=ig_dm`（or 正直に unknown）で記録され、LP直来訪と切り分くか ②reach_path なしの後方互換（従来件数集計に一致）③P11/P17の面別台帳で reach_path 軸が miniapp_tab / ai_answer / ig_dm を取れるか ④product-funnel の `surface`（別名前空間）と非混線 ⑤**“乖離注記”＝IG DM完結（外部予約）でLP来訪0の期間に、予約数だけ動きLP来訪が動かない状態を「異常」でなく「IG DM経由（測れない天井）」と表示できるか（負のテスト＝正常な乖離をアラートで誤検知しない）**。
- **優先度**：**P11据え置き（低〜中）**——reach_path 名札1個の追加＝実装は軽い。効くのは「IG DM経由の予約がunknownに潰れず正直に出る」＋「DM完結型の予約でLP来訪が伴わない乖離を誤読（LP不良/計測バグ）しない」の2点。主戦場（美容/スタジオ×日本ローカル）での IG DM経由予約の実比率は未取得＝本番待ち（watchlist）。**採否・実装・QA・優先度はDaiya／メイン領分。コードは触っていない。**
- **⚠️見廻り（lp-mimawari）へ申し送り**：Meta Private Replies は「投稿から7日以内・1通のみ・コメント者への自動DM」という同意/送信の枠がAPI仕様＝**IG DM経由の予約導線を組む際の事前同意/自動送信の法規制・Metaポリシー適合**は見廻り領分。LINEの**チャネル同意簡略化（2026-01-08必須化）**も同意設計の論点。
- **⚠️番人(qa-auditor)へ申し送り**：「予約数は動くがLP来訪データが動かない」乖離を**“計測バグ/LP不良”と誤検知しないための負のテスト**（IG DM完結・LINE内完結・AI予約の3天井で乖離が“正常”と出るか）をQA境界テストに。
- **位置づけ（テーマ転換・ビート3 決断面 単軸）**：前回P12訂正(第26=ビート1)からローテーションし、"ビート1/タイマー・可視復帰の連続を避け・ビート3の決断面へ"の宿題どおりビート3へ（直近ビート3は第23=4回離れ・手薄＝主役復帰圏内）。テーマ履歴＝小セル(25)→タイマー凍結/可視復帰(26)→**決断面/IG comment-to-DM(27)**。交差フロンティア(P13〜P18)には戻らず。**第20回reach_path(ミニアプリタブ)・第23回reach_path第2弾(AI回答面)に続く“第3弾”＝別の面(IG DM)・別のAPI(Meta Private Replies=S一次)・新論点(まだら計測=DMは店主が導線を握れるぶんai_answerより測れる)で一段広げた**（第22/23回の“追加観点 第N弾”還流型をビート3で継続）。起源掘りは会話コマース(Chris Messina 2015造語→2016宣言・Uber×Messenger)を選び、07-25「決断面が内側へ移る方向」・08-06「LINEミニアプリの器」・08-09「AI予約の主体交代」に続いて“会話が取引の場になった原点”を根拠づけた。**新種は起こさず既存P11/P5への追加観点に留める（seed-sprawl回避）。**

## 追加の種（2026-08-14・目付第28回巡回からの還流）

**前提**：ビート2（計測・分析技術）の**未踏サブ＝「イベント設計／計測実装の堅牢化」**（第26回で名指し・指標定義でも小セルでもない別サブ）へローテーション。実装照合表（P0-P3済）・P5・P3補遺(AFP)・P6・P7〜P19・reach_path系(第20/23/27)・小セル(第25)・P12訂正(第26)とは**重複しない新規種P20**。テーマは「**入り口で受け取るイベントのキー(box_key)を、宣言済みの箱に照合せず“何でも”受け入れている**＝カーディナリティ無制限＋スキーマ非検証」。現物 `collect` 受け口を grep して当たった。**新種を起こす前に還流ノートのP番号一覧(P0〜P19)を grep し衝突なしを確認済（P20は未使用）。コードは触っていない。**

### 【P20・新規種／ビート2 イベント設計・堅牢化】collect受け口で `box_key` を「そのページが宣言した箱の一覧(allowlist)」に照合し、未知キーは捨てずに `(other)` バケツへ畳んで“件数を可視化”する＋1バッチの `boxes` 本数に上限を置く（＝カーディナリティ爆発とスキーマ汚染を入り口で弾く）
- **現象（目付がgrep）＝入り口は既に型防御が堅いが“キーの正しさ”は無検査**：`POST /api/attn/collect`（app.mjs 244-311行）は既に**JSON parse ガード(246)・要配慮情報の剥がし(248)・必須フィールド検証(249)・target_id/change_id/measurement_phase の正規表現/enum検証(256-259)・`active_sec` の `Number.isFinite` 型防御(292)・box の `engagement` を0〜100にクランプ(308)・P1単調増加マージ**まで施された“当たり”の受け口。ところが**box のキー `box_key` は「文字列でありさえすれば何でも」通す**（300-301行 `if (!b || typeof b.box_key !== 'string') continue;`）。**そのページが宣言した箱の一覧（`store.boxes` を `page_id` で絞ったもの＝hero/problem/…/cta の8個）に照合していない**し、**1バッチの `boxes` 配列の本数にも上限が無い**（299行 `Array.isArray(d.boxes) ? d.boxes : []` をそのまま全件ループ）。
  - **下流は宣言済みの箱しか読まない＝未知キーは“書かれるが二度と読まれない”純粋な汚染**：journey(108-110行)・evalTags(174-175行)・friend journey(209-211行)は**いずれも `store.boxes.filter(page_id==)` を回して `box_stats.get(anon::box_key)` を引く**＝**宣言済みの箱だけを集計**する。よって collect が受けた未知の `box_key` は `box_stats` Map に**格納されるが、どの集計にも二度と現れない**。＝バグったSDK版・キーのtypo/rename・悪意ある改ざん（collectは公開受け口＝クライアントが自由にPOST可能）で**無限に増えうる別キー**が、静かに Map を膨らませ続ける（例えると：お店のアンケート箱に、実在しない架空の設問番号の回答用紙が毎日投げ込まれ、集計には一切使われないのに箱だけが際限なく膨らんでいく）。
  - **カーディナリティ爆発は purge も遅くする（二次被害）**：`purgeExpired`(69-85行)は**セッションが失効した時だけ** box_stats をカスケード削除し、しかも**purge対象 anon 1件ごとに `[...store.box_stats.keys()]` 全走査**（80行）＝box_stats が肥大するほど purge が **O(anon数 × box_stats総数)** に悪化。未知キーは「座って容量を食う」だけでなく「掃除のたびに全部を舐めさせる」。
- **他種との非重複（実装照合の要）**：**P2**（bot除外＝UA/挙動でリクエスト<u>丸ごと</u>隔離）とは別レイヤー——P20は正規の人間の来訪でも起きる“キー単位”の検証。**P1**（単調増加マージ）は**正しいキー前提**で値の巻き戻りを防ぐ種＝キーの正当性は見ていない（P20が上流で補完）。**P6**（max_scroll＝新しい信号を<u>足す</u>）とも逆向き（P20は<u>受け取りを絞る</u>）。**小セル抑制（第25回）**は“数え上げが少なすぎる1マス”を伏せる話＝**カーディナリティは逆に“別キーが多すぎる”反対側の失敗**（GA4でいう高カーディナリティ→`(other)` 行）。→ P20＝**入り口のスキーマ検証（schema-on-write）／カーディナリティ上限**という未踏の機構。
- **対策案（コードは触らない・採否/しきい値はDaiya・同意/スキーマ版の法規制面は見廻り）**：
  - **① `box_key` を allowlist 照合**：collect の box ループで `store.boxes.filter(b=>b.page_id===page.id)` の `box_key` 集合に**含まれるキーだけ** box_stats へ書く。含まれないキーは**捨てるのでなく `(other)` 相当のバケツ（例：`__other__`）に畳み、かつ「未知キーを何件畳んだか」を bot-report と同じ思想で可視化**（黙って消さない＝店主/実装者が“SDKのtypoかキーrenameか改ざんか”に気づける）。＝Snowplowの「スキーマ違反イベントを bad-events に隔離して見える化」、GA4の「上限超過分を `(other)` に畳む」の現物版。
  - **② 1バッチの `boxes` 本数に上限**：`boxList` を先頭 K 本（例：宣言済み箱数＋余裕）に切り、超過は①と同じく `(other)` へ集約＋件数記録。1回のPOSTで Map を任意に膨らませられる穴を塞ぐ。
  - **③【隣接・任意】collectペイロードに `schema_version`（or `sdk_version`）を1個持たせる**：同意には既に `purpose_version`（60行・上げると旧同意は再同意待ち）があるが、**計測ペイロードのスキーマにはバージョン印が無い**。イベント設計の定石は「payload に明示的な `schema_version` を載せ、消費側が複数版を並行受理／不整合を検知」——将来 loku-attn.js のフィールドが増減した時に**古いキャッシュSDKと新受け口の食い違いを検知**できる。まずは受理して記録するだけ（弾かない）で十分。
- **根拠URL（機構＝S、定石＝A/S、現物＝目付grep）**：
  - Snowplow「Iglu schema registry / self-describing events / failed events」＝**スキーマレジストリに登録した JSON Schema でイベントを検証し、違反は bad-events に隔離**（schema-on-write の代表実装・A/S） https://docs.snowplow.io/docs/api-reference/iglu/ ／ https://docs.snowplow.io/docs/events/custom-events/self-describing-events/ ／ https://docs.snowplow.io/docs/api-reference/failed-events/
  - Google「[GA4] Cardinality」＝**1日500ユニーク超＝高カーディナリティ／レポート日次5万行上限を超えた分は `(other)` に畳む**（S一次） https://support.google.com/analytics/answer/12226705
  - 「Analytics Implementation Guide 2026」/ Trackingplan＝**payload を取込前にスキーマ検証・本番は strict validation＋エラーログ／`event_version`(schema_version) を各イベントに載せ複数版を並行受理**（A/B） https://webflow.trackingplan.com/blog/analytics-implementation-guide-2026-error-detection-en ／ Segment Protocols Tracking Plan https://segment.com/docs/protocols/tracking-plan/create/
  - Confluent「Schema Registry / Data Contracts」＝**書き込み境界に立つインラインの門で、スキーマ非互換メッセージがトピックに入る前に弾く**（schema-on-write の起源・A） https://docs.confluent.io/platform/current/schema-registry/fundamentals/data-contracts.html
  - PostHog「Schema management」＝**型付きプロパティグループでイベント構造を定義・強制**（A） https://posthog.com/docs/product-analytics/schema-management.md
  - 現物: loku-tuning-plugin/handoff-demo/app.mjs（collect 244-311行＝型防御は堅いが `box_key` は文字列チェックのみ300-301行・allowlist照合なし・`boxes` 本数上限なし299行／宣言済み箱 `store.boxes` 20-37行=8キー／下流集計は宣言済み箱のみ 108-110・174-175・209-211行／purge の box_stats 全走査 80行／同意版 `purpose_version` 60行に対しペイロードスキーマ版は無し）
- **検証方法**：実機/ユニットE2E（メイン領分・1スタジオ目本番化時・P7〜P19と同じ境界テスト群で）。①**未知の `box_key`（例 `hero_v2`・`__inject__`）を含むバッチ**を投げ、box_stats に生キーで積まれず `(other)` へ畳まれ＋「未知キーN件」がレポートに出るか（負のテスト＝汚染キーが黙って溜まらない）②**`boxes` を1万本**送っても上限で頭打ちになり Map が線形に膨らまないか③**宣言済みキーだけのバッチは従来どおり**P1単調増加マージで積まれる後方互換④purge が box_stats 肥大でも線形コストに留まるか⑤`schema_version` を載せた/載せないバッチが両方受理され、版が記録されるか。
- **優先度**：**P20（低〜中）**——データ破損の即時被害は小さい（未知キーは下流に出ないため“数字を狂わせる”より“静かに溜める/掃除を重くする”害）。ただし**collectは公開受け口**でクライアント改ざん・SDKのtypo/rename・スキーマドリフトが**構造的に起こりうる**入り口＝“入場ゲートでキーを検める”のは計測土台の衛生の基本。効くのは(1)未知キーが `(other)` に畳まれ**件数が可視化**（SDK不整合の早期発見）(2)1バッチのキー爆発でMap/purgeが暴れない(3)将来のスキーマ変更に `schema_version` で備える、の3点。実装は「allowlist 1照合＋length 1クランプ＋任意の版フィールド記録」＝軽い。**採否・しきい値(K)・実装・QAはDaiya／メイン領分。コードは触っていない。**
- **⚠️見廻り（lp-mimawari）へ申し送り**：`schema_version`（計測ペイロードのスキーマ版）を導入する場合、同意の `purpose_version`（上げると再同意待ち）と**似て非なる**——スキーマ版は“収集フィールドの構造”の版、目的版は“利用目的”の版。**新フィールド追加が「利用目的の変更」に当たるか（＝再同意要否）**の線引きは見廻り領分。`(other)` バケツに畳んだ未知キーの保持も、生キー文字列に個人情報が紛れないかの観点で一応の確認を。
- **⚠️番人(qa-auditor)へ申し送り**：**負のテスト**として「未知 `box_key`／`boxes` 過剰本数／`schema_version` 不一致」の3ケースを QA 境界テストに追加——(1)未知キーが宣言済み箱の集計（読了率・タグ発火）に**混入しない**(2)`(other)` 件数が**可視化**される(3)宣言済みキーの**後方互換**が壊れない、を確認。P1マージ・P0離脱二段との二重処理でも冪等。
- **⚠️物見(intel-scout)へ申し送り**：**スキーマレジストリ／データコントラクト／schema-on-write**（Snowplow Iglu・Confluent Schema Registry・Segment Protocols・PostHog Schema management）は2026の計測ガバナンスの本流。「イベント契約に必ず責任者を置き版管理する」思想は業界ニュースの継続鉱脈。
- **位置づけ（テーマ転換・ビート2 イベント設計/堅牢化＝第26回名指し宿題の消化）**：第27回(ビート3/IG-DM)からローテーションし、宿題「(b)ビート2のイベント設計/計測実装の堅牢化＝未踏・第26回で名指し」を消化。テーマ履歴＝小セル(25)→タイマー凍結(26)→決断面/IG-DM(27)→**イベント設計/カーディナリティ・スキーマ検証(28)**。reach_path/決断面(第20/23/27)の3連続を回避し、交差フロンティア(P13〜P18)にも戻らず。**seed-sprawl下でも“新機構（入り口のスキーマ検証）”は既存P0〜P19のどれとも重ならないと確認できたため新種P20として起こした**（追加観点でなく新種＝過去6回の追加観点連続からの転換・ただし現物の“既に堅い型防御”を過剰批判せず「無検査なのは box_key の正当性1点」に射程を絞る規律は継続）。起源掘りは「なぜ計測は“壊れたイベントを入り口で弾く”（schema-on-write／スキーマレジストリ）を発明したのか」を選び、P20の対策思想（入場ゲートでキーを検める）を根拠づけた。

## 追加の種（2026-08-15・目付第29回巡回からの還流）

**前提**：ビート1（計測精度の敵）の**未踏サブ＝「同意モード（consent mode）が計測数字に与える歪み＝同意/通知拒否の分母欠落」**（第28回で名指し・第26/28宿題の最有力候補「ITP系の新定石／consent mode の計測影響＝タイマー/beacon/bot/広告ブロッカー/可視復帰/イベント設計以外の未踏サブ」）へローテーション。実装照合表（P0-P3済）・P5・AFP補遺・P6・P7〜P19・reach_path系(第20/23/27)・小セル(第25)・P12訂正(第26)・P20 box_keyスキーマ(第28)とは**重複しない新規種P21**。**新種を起こす前に還流ノートのP番号一覧(P0〜P20)を grep し衝突なし（“同意/分母/cookieless/denominator”は既存種になし＝consented は既存種が“踏襲する制約”として言及するのみで、種の主題にした種は無い）を確認済。コードは触っていない。**

### 【P21・新規種／ビート1 計測精度の敵】同意/通知を拒否した来訪を「起きた事実（匿名の分母）」として1件だけ数え、店主に“拒否率”を数字で見せる（＝拒否率の上昇を「来訪減・予約率上昇」と取り違えない分母ガード）
- **現象（目付がgrep）＝匿名計測は当たり・だが“拒否された来訪”が黙って消え、拒否率が数字にならない**：現物の同意モデルは2層に分かれている。
  - **(当たり＝過剰批判しない)** サーバ受け口 `POST /api/attn/collect`（app.mjs 244-311行）は**`consented` を一切見ない**＝匿名の来訪計測（セッション/箱ごと読了）は同意の有無に関わらず走る。プロファイリング側 `merge`/`journey`(380行)/`evalTags` だけが `consented` ゲートを踏む。＝**「同意なしでも“来た事実”は匿名で数える／同意ありで初めて実名プロファイル・タグを作る」＝Google が advanced consent mode で「拒否時も cookieless ping で“来訪の分母”は残し、同意時だけフル計測」とした思想と構造が同型＝設計の当たり**（client index.html 429行の掲示「匿名の集計にのみ使用」＝意図もこの方向）。ここは**追加不要**。
  - **(本物の抜け＝1点に絞る)** ところが**「同意/通知を“拒否された”という事実そのもの」を数える受け皿が無い**。①client `doMerge`（index.html 422-432行）は consent 未チェックなら**その場で return＝画面上は「同意なし」と出すが、サーバへ“拒否が1件起きた”という信号は送らない**。②サーバは `require_notice`（app.mjs 62行）が ON の時、`notice_shown!==true` の collect を**403で丸ごと突き返す**（261-262行）＝**通知前の来訪は分母からも消える**。③そもそも collect には「この来訪は同意あり/なし/未定」の**consent状態フィールドが無い**（244-311行）。結果、**同意/通知の姿勢が厳しくなった（既定オフ化・通知UI変更・プライバシー意識の高い層の流入増）だけで、店主から見える来訪数が静かに目減りする**のに、**その原因が「拒否率が上がった」なのか「本当に客足が減った」なのか区別できない**（例えると：お店の入口で「アンケートに答えますか？」に首を振った客を、断った瞬間に“来店者名簿からも消して”しまうので、後で「今月お客が減った」のか「アンケート嫌いの人が増えて数え落としただけ」なのか、店主には永遠に分からない）。
  - **害の質＝“分母デフレ”で率が水増しされる**：業界の記録では**同意バナーだけで2026年下限で約20%、条件次第で「10万セッションと見えて実は16万」規模の分母欠落**が起きる（B）。Loku の効果台帳・実測CVR は `bookings`（予約が入った friend_id＝分子）を**来訪の分母**で割る。分母（測れた来訪）が拒否率上昇で縮むと、**予約率・改善効果が“実力以上に良く”見える**＝店主に見せる数字が上振れする方向に狂う。これは「数字を狂わせるより静かに溜める」P20とは逆で、**直接“率”を上向きに歪める**タチの悪さ。
- **他種との非重複（実装照合の要）**：**P3**（anon_id が ITP 7日で揮発）は**同じ人の再訪キーが切れる**話＝“縦（時間）の取りこぼし”。P21は**同意/通知を断った来訪が分母から抜ける**＝“横（母集団）の取りこぼし”で別軸。**P2**（bot 丸ごと隔離＋bot-report で可視化）とは**「黙って消さず件数を見せる」思想が同型**だが、対象が「非人間」でなく「拒否した人間の来訪」で別レイヤー。**P20**（未知 box_key を `(other)` で可視化）とも“可視化して黙って消さない”思想は同じだが、P20は分子側の汚染・P21は**分母側の欠落**で反対側。→ P21＝**同意/通知拒否の観測可能化（consent-state の記録＋拒否率の分母ガード）**という未踏の機構。
- **対策案（コードは触らない・採否/しきい値はDaiya・同意方式の法規制面は見廻り）**：
  - **① collect に軽量な `consent_state`（`granted`/`denied`/`unknown`）を1個持たせ、拒否でも“来訪1件”は匿名で必ず数える**：client が同意を断った時も、**実名プロファイル・タグは作らず**（現行の当たりを維持）、**「来訪が起き、consent=denied だった」という匿名1件だけ**を collect で送る（＝advanced consent mode の cookieless ping の現物版・index.html 429行の“匿名集計にのみ使用”の掲示を実装で裏づける）。個人識別子(anon_id の永続化)は積まなくてよい＝“数える”だけ。
  - **② 店主レポートに「同意/通知の拒否率（denied ÷ 全来訪）」を1行出す**：bot-report と同じ「黙って消さず可視化」思想で、**拒否率そのものを数字にする**。これで来訪数の変動を「拒否率が○%へ上昇」と「実来訪が減少」に**切り分けられる**＝分母デフレを率の改善と誤読しない。
  - **③【隣接・任意】`require_notice` ON時の403も“拒否/未通知として1件記録”してから弾く**：通知前の来訪を突き返すのは規律として正しい（取得タイミングの保証）。ただし**「何件を通知前で弾いたか」を数えて残す**と、通知UIの出し遅れ・不達を店主/実装者が発見できる（現行は黙って403＝消える）。弾く判断は変えず、**弾いた件数の可視化だけ**足す。
- **根拠URL（機構＝S/A、業界数字＝B、現物＝目付grep）**：
  - Google「About consent mode」/「consent mode modeling」/ Tag Platform「Consent mode overview」＝**advanced は拒否時も cookieless ping を送り“来訪の分母”を残しモデリングで補完／basic は拒否時に何も送らずタグを完全ブロック＝分母ごと欠落**（S一次） https://support.google.com/analytics/answer/10000067 ／ https://support.google.com/google-ads/answer/10548233 ／ https://developers.google.com/tag-platform/security/concepts/consent-mode
  - Apple/WebKit「Full Third-Party Cookie Blocking and More」＝ITP は script-writable storage を7日で削除（S・P3の根拠＝縦の取りこぼし側で別軸だが同意と並ぶ“分母/母集団を削る力”の一次） https://webkit.org/blog/10218/full-third-party-cookie-blocking-and-more/
  - 「consent-denied traffic / denominator distortion 2026」＝**同意バナーだけで2026下限20%の分母欠落・conversion rate は過少分母で過大表示・ROAS 誤配分／10万と見えて実16万規模**（B・数字は作らず引用） https://calibrate-analytics.com/insights/2026/04/05/How-Privacy-Laws-and-Consent-Mechanics-Are-Impacting-GA4-Measurement/ ／ https://yassersoliman.com/blog/the-analytics-trust-gap-why-your-ga4-is-lying-to-you/ ／ Google Consent Mode 2026-06-15 更新（ad_storage 一本化）secureprivacy/ALM（B・答え合わせ側の版更新） https://secureprivacy.ai/blog/google-consent-mode-june-2026-ad-storage-is-now-the-only-gate-on-ga4-ads-data
  - 現物: loku-tuning-plugin/handoff-demo/app.mjs（collect 244-311行＝`consented` 非参照＝匿名計測は同意ゲートなし＝当たり／`require_notice` 62行＋403弾き 261-262行＝通知前来訪を丸ごと突き返す／collect に consent_state フィールド無し／journey 380行 `consented` ゲート／identity `{friend_id, consented}` 48行）・index.html（consentbar 138-140行 既定checked／doMerge 422-432行＝未同意でその場return・サーバへ拒否信号なし・429行「匿名の集計にのみ使用」の掲示）
- **検証方法**：実機/ユニットE2E（メイン領分・1スタジオ目本番化時・P7〜P20と同じ境界テスト群で）。①**同意を断った来訪**で、実名プロファイル/タグが作られないまま `consent_state=denied` の匿名1件が collect され、店主レポートに拒否率が出るか（負のテスト＝断った客が“来訪ゼロ”に丸められない）②**拒否率だけを人為的に上げた**来訪群で、実測CVR/効果台帳が**上振れしない**（分母が拒否分も保つ）か③`require_notice` ON で通知前来訪を403で弾いても「弾いた件数」が残るか④consent_state を足しても P1単調増加マージ・P20 allowlist・P0離脱二段と二重に走らず冪等か⑤既存の consented ゲート（merge/journey/tag）が**従来どおり実名側だけを止める**後方互換。
- **優先度**：**P21（中）**——P20（低〜中）より一段高い。理由＝**分母デフレは“率”を直接上向きに歪め、店主の意思決定（この打ち手は効いた/効かない）に直結する**から。効くのは(1)拒否率が数字になり来訪変動の原因を切り分けられる(2)効果台帳・実測CVRが拒否率上昇で水増しされない(3)advanced consent mode の“分母を残す”定石を、実名プロファイルは同意時のみという現行の当たりを崩さずに実装できる、の3点。実装は「collect に enum 1フィールド＋レポートに1行＋403前に1カウント」＝軽い。**採否・しきい値・実装・QAはDaiya／メイン領分。コードは触っていない。**
- **⚠️見廻り（lp-mimawari）へ申し送り**：`consent_state=denied` の匿名来訪を1件数える設計は、**「同意なしで“来訪が起きた事実”を匿名集計する」ことが APPI/GDPR 上どこまで許されるか（＝個人関連情報に当たらない純粋なカウントか）**の線引きが要る。Google が advanced consent mode の cookieless ping を「個人識別子なし」と位置づけている整理が参考。`require_notice`（外部送信通知）ON時の“弾いた件数”記録も、記録内容に個人情報が紛れない設計であることの確認を。**採否・法適合の判断は見廻り／Daiya領分**。
- **⚠️番人(qa-auditor)へ申し送り**：**負のテスト**として「同意拒否の来訪／`require_notice` ON の通知前来訪／拒否率だけ上昇」の3ケースを QA 境界テストに追加——(1)拒否客が実名プロファイル/タグを一切生成しない(2)にもかかわらず匿名の分母には1件残る(3)拒否率上昇で実測CVR/効果台帳が上振れしない、を確認。P1マージ・P0離脱二段・P20 allowlist との二重処理でも冪等。
- **⚠️物見(intel-scout)へ申し送り**：**Google Consent Mode 2026-06-15 更新（ad_storage 一本化＝GA4/Ads の同意ゲート統合）**と「consent-denied による分母欠落を“モデリング/cookieless ping で埋める”か“正直に欠落を見せる”か」の議論は、2026 の計測ガバナンスの本流。プライバシー規制×計測の交点は継続鉱脈（見廻りと領分が重なるので一次の規制発表は見廻りへ、計測技術としての“分母の埋め方”は目付/物見へ振り分け）。
- **位置づけ（テーマ転換・ビート1 consent mode 計測影響＝第28回名指し宿題の消化）**：第28回(ビート2/イベント設計P20)からローテーションし、宿題「(a)ビート1のITP系/consent mode計測影響＝未踏サブが最有力」を消化。テーマ履歴＝タイマー凍結(26)→決断面/IG-DM(27)→イベント設計/box_key(28)→**consent mode/分母欠落(29)**＝直近ビート1(26=タイマー凍結)から“別サブ”へ・イベント設計(28直近)の連続も回避。**現物の“collect が consented 非参照＝匿名計測は当たり”を過剰批判せず「拒否率が数字にならない1点」に射程を絞る規律を継続（第9回以降・連続維持）。**seed-sprawl下でも“新機構（consent-state の観測可能化・分母ガード）”は既存P0〜P20のどれとも重ならないと確認し新種P21として起こした。起源掘りは「なぜ consent mode／cookieless ping は生まれたのか＝同意拒否で計測がゼロになるのを避ける発明」を選び、P21の対策思想（拒否でも分母は残す）を根拠づけた。

## 追加観点（2026-08-16・目付第30回巡回からの還流）

**前提**：以下は**新規P番号を起こさない**。既存の P11（決断面 surface）・P5（流入 reach_path）・reach_path 追加観点 第2弾（`ai_answer`）・第3弾（`ig_dm`）の**enum 精緻化**であり、実装照合表（P0-P3済）・P0〜P21 のどれとも重複させない（着手前に P0〜P21 を grep し「RwG/Reserve with Google/Google内予約完結」を主題に持つ既存種が無いことを確認済）。**コードは触っていない。** 採否・実装・QAはDaiya／メイン領分。

### 【P11＋P5 reach_path 追加観点 第4弾（新種ではない）】Google AI Mode のエージェント予約が「Reserve with Google（RwG）」を土台に“予約という決断を Google の中で完結”させる面を、reach_path で正直に扱い、かつ「RwG未接続＝AI予約に載らず母数が縮む／接続済み＝Google内完結でLP非経由の天井」の二重の穴を明示する

- **現象（ビート3・S一次→traced＋公式プログラム）**：Google I/O 2026（S一次・第23回で確認）で AI Mode の**エージェント予約（agentic booking）**を、レストラン予約（春に多国先行）に続き**美容・ウェルネスの施術予約＋イベントチケット**へ拡張。客が会話で条件を伝えると Google が**在庫・価格を集めてその場で予約完結**、選択カテゴリ（美容/ペットケア/住宅修理）では**「本人に代わってAIが店へ電話」**まで踏み込む。**2026年夏に全米ローローアウト・早8月時点で進行中**。＝第23回で `ai_answer` と抽象化した「AI予約代行」の具体的土台が **Reserve with Google（RwG）** と判明。
  - **RwG＝配管の正体（Google公式プログラム）**：店が RwG の**予約パートナー（予約SaaS）**を繋ぐと、Maps/検索の店リストに**「Book online」ボタン**が出て客はサイトに来ず1〜2タップで予約（88か国超）。AI Mode/AIローカルパックが「その店で今すぐ予約できるか」を判断する材料も、この RwG パートナーが同期する**リアルタイム在庫・価格**。→ここに**2つの穴が同時に開く**：**(a)** RwG未接続の店は AI Mode の予約候補に**載らない**＝LP到達の**母数そのものが縮む**（第23回 Sterling Sky「新AIローカルパックに載るのは旧3枠の約32%＝5,943 vs 18,330店」の掲載母数縮みの"配管版"）／**(b)** RwG接続済みの店は予約が**Google内で完結**＝客は一度もLPに来ない（第23回 `ai_answer` の"真っ暗天井"が配管まで具体化）。
  - **3ビート横断で同方向（第20/23/27の潮流の現在地）**：Google=RwG/AI Mode内完結（今回）／LINE=ミニアプリタブ・リッチメニュー内で決断（第20・S一次）／Instagram=comment-to-DM＝Meta公式 Private Replies（第27・S一次）。決断面の内側化は主戦場3面すべてで進行。
- **現物確認（目付がgrep・過剰批判はしない・現物読みで“既に堅い部分”を切り分け）**：(1) `POST /api/attn/booking`（app.mjs 429-435行）は `{friend_id}` のみで `store.bookings.add(d.friend_id)`＝**“どの面で決めたか（surface）”も“どの到達路で来たか（reach_path）”も持たない**のは P11／第2・3弾で既特定。(2) reach_path enum（提案値 `lp / richmenu / miniapp_tab / ai_answer / ig_dm / unknown`）は、**`ai_answer`（AI回答面からLPへ着地）は持つが、「RwG/AI Mode の中で予約が完結し一度もLPに来ない」真っ暗天井を区別する値／注記が無い**。(3) 流入 `entry_query/entry_pos/entry_health`（app.mjs 283-288行・P5）は、RwG/AI Mode 経由だと **referrer が Google系AI面 or 空**になりやすく入口ブラインドが拡大。(4) **母数側の穴＝RwG未接続で AI Mode に載らず来訪母数が縮む**現象は、Loku の“来訪データ”には**そもそもレコードが発生しない**ため、現物のどの層でも捕捉できない（＝第23回の掲載母数縮みと同じ「測る以前の欠落」）。(5) ⚠️既存の `surface`（app.mjs 478-493行＝`/api/attn/product-events`/`product-funnel`＝自己改善画面のステップ計測）とは**別名前空間**（P14で確認済）＝流用しない。
- **対策案（射程を絞る・新種P番号は起こさない・採否はDaiya/メイン判断）**：
  - **① `gbp` 面を"まだら"で割る（第27回 ig_dm の濃淡を横展開）**：予約の決断面 surface=`gbp` を、reach_path で **(a) `gbp_rwg`（RwG/AI Mode の中で予約完結＝真っ暗天井・LPレコードが存在しない）** と **(b) `gbp`（GBPプロフィール→自店LPへ着地＝`reach_path=gbp` で測れる）** に区別する任意サブ値を1つ足す。referrer が Google系AI面/空で、かつ booking 前に当該 friend_id のLP来訪レコードが皆無なら **推測で `lp` に寄せず `gbp_rwg`（or `unknown`）で正直にラベリング**。件数率は後方互換（reach_path なし＝従来集計に一致）。
  - **② "母数側の欠落"を店主レポに正直に注記する（数える受け皿は作れない＝正直さで代替）**：RwG未接続による掲載母数の縮みは**Loku側にレコードが発生しない構造的天井**なので、bot-report/拒否率（P21）のような"件数の可視化"はできない。代わりに、**「予約実数（店主が別途RwG/GBPで知る値）とLP来訪起点の予約数の乖離」を"異常"でなく"AI Mode/RwG経由（測れない天井）"として注記**する運用ラベルを持たせる（第23回 ai_answer・第27回 ig_dm と同じ「天井は正直に明示する」規律）。
  - **③【隣接・任意】RwG採用フラグを店設定に1個持つ**：その店が RwG パートナーに繋いでいるか（`store.rwg_connected` 相当）を店主が申告できると、乖離の原因を「RwG完結（天井）」か「本当の集客減」かに一段切り分けやすくなる。※外部API（RwG/Google予約の実データ突合）連携・同意設計は見廻り/メイン領分。
- **根拠URL（現象＝S一次→traced、RwG＝Google公式プログラム、実測母数＝A→traced、現物＝目付grep）**：
  - Google「Search's I/O 2026 updates: AI agents and more」＝AI Mode agentic booking のローカルサービス（美容/ウェルネス/イベント）拡張・夏 全米展開（S一次・第23回で確認・egress遮断のため今回は検索経由で再確認） https://blog.google/products-and-platforms/products/search/search-io-2026/
  - Search Engine Journal「Google Extends AI Travel Planning And Agentic Booking In Search」（B→traced） https://www.searchenginejournal.com/google-extends-ai-travel-planning-and-agentic-booking-in-search/561251/
  - Reserve with Google＝Google公式予約連携プログラム（Book online on Maps/Search・88か国超・予約パートナー経由でリアルタイム在庫同期）＝bukkii.ai/reserve-with-google（B・公式プログラム解説）／Professional Beauty「The New Rules of Google for Salons」（2026・B・美容店はRwGパートナー接続でAI検索に在庫を読ませる必要）／capconvert「Google's Agentic Booking for Local Services」（2026・B）
  - Sterling Sky（Joy Hawkins）＝新AIローカルパックに載る店は旧3枠の約32%（5,943 vs 18,330店・322市場88%減）＝掲載母数の縮み（A→traced・第23回で確認）
  - 現物: loku-tuning-plugin/handoff-demo/app.mjs（booking 429-435行＝`{friend_id}`のみ・面/reach_pathブラインド／entry 283-288行＝referrerブラインド／product-funnel surface 478-493行＝別名前空間）
- **検証方法**：実機/ユニットE2E（メイン領分・1スタジオ目本番化時・P7〜P21と同じ境界テスト群で）。①`reach_path` なしの既存 booking が後方互換で従来件数に一致②RwG/AI Mode 完結の予約が `gbp_rwg`（or `ai_answer`）で記録され `unknown`/`lp` に誤って落ちない（負のテスト＝推測でLP経由に丸めない）③RwG未接続による母数縮みを「計測障害」と誤検知せず"天井"として注記できるか④P11面別台帳・reach_path 第2弾（`ai_answer`）/第3弾（`ig_dm`）値との二重定義にならないか。
- **優先度**：**中**（reach_path 第2/3弾と同格）——RwG/AI Mode の美容/ウェルネス展開は主戦場ど真ん中で進行中だが、実比率は本番待ち＝“来た時に正直にラベリングできる器”を先に用意する備え。件数を狂わせるより「決断がLPの外で起きた事実を天井として明示する」正直さの担保が主眼。
- **⚠️見廻り(lp-mimawari)へ申し送り**：RwG/AI Mode 経由の予約は予約データ（氏名・連絡先・来店実績）が Google→予約パートナー→店をまたいで流れる＝APPI/GDPR上の「第三者提供・委託」の整理と、プライバシー通知への Google/RwG 連携の明記が要る可能性。RwG採用時の同意・データ連携の法規制面は見廻りの領分。
- **⚠️番人(qa-auditor)へ申し送り**：上の検証方法①〜④を境界テストに追加。特に②の負のテスト（推測で `lp` に丸めない）と③（母数縮みを障害と誤検知しない）を重視。P1マージ・P11面別・reach_path 第2/3弾との二重処理でも冪等。
- **⚠️物見(intel-scout)へ申し送り**：Reserve with Google の採用動向・AI Mode 予約の日本展開時期／エージェンティックブラウザのシェア勢力図（HUMAN Security Jun 2026＝Claude Chrome が20.8%で2位浮上・Comet 47.6%・Atlas 16.5%）は業界動向の本流。決断面の内側化＝一次のプラットフォーム発表は目付が計測影響として拾い、純ニュース面は物見へ。
- **位置づけ（テーマローテーション13手目＝第29回名指し宿題「(a)ビート3 決断面＝主役復帰圏・手薄」の消化）**：第29回(ビート1/consent mode P21)からローテーションし、宿題「(a)ビート3の決断面（第27から3回離れ・手薄・主役復帰圏。GBP/LINE/Instagram の意思決定UIの新動き）」を消化。テーマ履歴＝イベント設計/box_key(28)→consent/分母(29)→**決断面/AI Mode・RwG(30)**＝直近3回でビート2×1/ビート1×1/ビート3×1＝均等化を維持。reach_path・決断面は第27から2回空けた第30ゆえOK（3連続=第20/23/27の再来は回避）。**新種を無闇に増やさず既存 reach_path enum の精緻化（第4弾）に収めた**＝seed-sprawl回避の規律を継続（第22〜27の追加観点方式へ回帰）。

## 追加の種（2026-08-17・目付第31回巡回からの還流）

**前提**：以下は実装照合表（P0-P3済）・P5・P3補遺(AFP)・P6〜P21・reach_path追加観点第2〜4弾とは**重複しない新規種P22**。テーマは「ビート2＝計測ツールの新機能を一次で深掘り」。GA4/PostHog/Clarity が2026に揃って**「自分の計測が黙って壊れていないか」を測る機能（instrumentation health／data observability）**を実装したのを入口に、現物 index.html の `flush()` と app.mjs の `collect` をgrepして**「計測が黙って止まったことを誰も知れない」メタ層の穴**に当たった。着手前に P0〜P21 を grep し、既存種はいずれも「データは来る」前提＝**メタ層＝装置そのものの死活**は未踏と確認して新種P22とした。**コードは触っていない。** 採否・実装・QAはDaiya／メイン領分。

### 【P22・新規種／ビート2 計測ツール新機能＝計測の死活監視】計測パイプラインの"死活"を店主/実装者に見せる — (a)ページ別"最終受信ヒートビート"で「計測停止の疑い」を「客が減った」と取り違えない (b)collectの拒否(400/404/403)を黙って捨てず件数化する

- **現象（ビート2・A×2＋B＝3社が別動機で同結論へ収束）**：計測ツール業界が2026に「自分の計測の健全性を測る」機能を揃って実装。
  - **PostHog「Health Checks（Beta）」（A）**＝**「No live events（プロジェクトがイベントを受信しなくなった＝計測が沈黙）」「古いSDK」「ingestion warnings（`null`のような不正IDでの送信等）」「壊れたデータモデル」**を検知し **Self-driving Inbox** へ Signal 化（リポ接続でエージェントが原因特定～修正PRまで）。＝"送られてくる数字が正しいか"の手前で"そもそも送られてきているか"を見張る層。
  - **Microsoft Clarity（A）**＝Copilotがセッション録画を自動要約し**異常（rage click＝苛立ちの連打／dead click＝空クリック）**を報告＋**AI bot activity reporting**（どの自動化システムが自サイトに来て何に触れたか可視化）。＝「計測を歪めうる異常・非人間の来訪」自体を一級レポート化。
  - **GA4（B→traced）**＝**データストリームが不活性/誤設定になると通知する診断**・**閾値を店側が決める異常検知**（モデル予測と実データの乖離で急落/急増を旗立て）。
  - ＝**3社・別々の動機（開発者/UX/マーケ計測）で同じ「自分の計測の健全性を測れ」へ合流**＝一本崩れても結論が残る多重根拠（第25回“異分野合流”と同型）。背景思想＝**data observability（Barr Moses/Monte Carlo 2019・“silent data downtime＝データが黙って壊れる期間”）**＝「エラーを出さずに間違った値を出し続ける」最悪の失敗モードを監視対象へ格上げ。
- **現物確認（目付がgrep・過剰批判はしない・現物読みで"既に堅い部分"を切り分け）**：Lokuの受け口は既に堅い（P0-P21＝JSON検証/要配慮剥がし/型防御/engagementクランプ/P1単調増加マージ/box_key allowlist/consent分母）が、**その堅い受け口が「黙って止まった」ことを誰も知れない**のが最後の穴。
  - (1) **client `flush()`（index.html 469-476行）は `navigator.sendBeacon` を `try/catch` で包み失敗を握り潰す（473行 `catch(e){}`）**＝送信不達を誰も知らない。※P19（返り値false→fetchフォールバック）は"1発の送信"の信頼性で別レイヤー。
  - (2) **server `collect`（app.mjs 244-311行）は `sess.last_seen_at = Date.now()` を刻む（295行）が、これは purge用（66-72行）**で、**ページ別に"最後にデータが来た時刻／沈黙したか"を集計する店主向けビューは無い**。
  - (3) **拒否パス（bad json 400=246行・anon/slug無 400=249行・unknown page 404=251行・notice未提示 403=262行）は全て件数を残さず `return`＝黙って消える**（P21が require_notice 403 で指摘した"黙って消える"の一般形＝**unknown page 404 スパイク＝スラッグ古い/スニペット貼り間違いが不可視**）。
  - (4) 既存の店主向けレポは bot-report（P2・692行）/diagnose/conversion-by-tag/product-funnel＝**"計測が生きているか"のレポは無い**。
- **対策案（射程を絞る・採否はDaiya/メイン判断・コードは触らない）**：
  - **① ページ別"最終受信ヒートビート＋期待cadence"**：`page_id` 別に `last_collect_at` を持ち、"直近Nの窓でゼロ＝沈黙"を store owner レポに**「計測停止の疑い」**として出す（drop-to-zero を"客が減った"に丸めない）。bot-report/拒否率(P21)と同じ「黙って消さず可視化」思想。
  - **② collect拒否の件数化**：400/404/403 を**理由別カウンタ**に残す（unknown page 404 スパイク＝スラッグ不整合／400スパイク＝SDK破損 を実装者が発見）。弾く判断は変えず件数だけ足す（P21③「弾いた件数の可視化」の一般化）。
  - **③【隣接・任意】client 側 flush の失敗**（sendBeacon false／try/catch 捕捉）を"次バッチにピギーバック"で1カウントだけ運ぶ＝不達の可視化（P19の返り値チェックと同居可能・別目的）。
- **根拠URL（機構＝A/S、業界＝B、起源＝B、現物＝目付grep）**：
  - PostHog Docs「Health Checks (Beta)」＝**No live events／古いSDK／ingestion warnings／壊れたデータモデルを Signal 化**（A・posthog.com公式docs・egress遮断のため検索経由で内容確認） https://posthog.com/docs/health-checks ／ https://posthog.com/docs/health-checks/no-live-events ／ https://posthog.com/docs/data/ingestion-warnings
  - Microsoft Clarity（A・2026 AI機能＝Copilotセッション異常サマリ＋AI bot activity reporting） https://clarity.microsoft.com/blog/ ／ https://learn.microsoft.com/en-us/clarity/faq
  - GA4 ストリーム診断/異常検知（B→traced・support.google.comコミュニティ「No stream data detected」/「Data stream not flowing」・tatvic/whistlerbillboards）
  - data observability＝Barr Moses/Monte Carlo 2019「silent data downtime」（B・起源） https://www.accel.com/spotlight-on/episodes/montecarlo-barr-moses
  - 現物: loku-tuning-plugin/index.html（flush 469-476行＝sendBeacon try/catch握り潰し）・handoff-demo/app.mjs（collect 244-311行＝last_seen_at 295行=purge用66-72行・拒否 246/249/251/262行が件数残さず return・bot-report 692行のみで死活レポ無し）
- **検証方法**：実機/ユニットE2E（メイン領分・1スタジオ目本番化時・P7〜P21と同じ境界テスト群で）。①あるページの collect を止めた時、店主レポに**「計測停止の疑い」**が出るか（負のテスト＝"客ゼロ"に丸めない）②stale slug で 404 が出た時、拒否カウンタが増え原因が辿れるか③ヒートビート/カウンタを足しても P0離脱二段・P1マージ・P20 allowlist・P21分母と冪等か④正常時に誤検知（生きてるのに"停止"）しないか⑤死活ログ/拒否カウンタに個人情報が紛れない（page_slug・時刻・件数のみ）か。
- **優先度**：**中**——サイレント計測障害は"率"でなく**"母集団の存在自体"を偽り**、店主が「効く施策を殺す／死んだ計測を信じる」に直結。効くのは(1)沈黙を"客減"と取り違えない(2)拒否スパイクで実装ミス（スラッグ/SDK）を早期発見(3)Lokuの"黙って消さず可視化"思想（bot-report/拒否率）を計測装置自身にも適用。実装は"page別last_collect_at＋拒否カウンタ＋レポ1画面"＝中規模。**採否・しきい値・実装・QAはDaiya／メイン領分。コードは触っていない。**
- **非重複（4象限＋メタ層＝新種判断の要）**：**P20=分子の汚染（汚いキーが来る）／P21=分母の欠落（拒否した人間が消える）／P3=縦の連続性（ITPキーが7日で失効）／P2=非人間（botの除外）**＝いずれも**「データは来る」前提**。**P22＝メタ層＝計測装置そのものの死活（データが来ない／丸ごと拒否される＝"黙って止まった"を検知）＝4象限のどれとも直交**。P0（1セッションの離脱送信）/P19（1発beaconのfalse→fallback）とも別＝**スニペットが外れたページは `flush()` すら呼ばれない＝per-send ガードでは原理的に見えない"集計の沈黙"**。
- **⚠️見廻り(lp-mimawari)へ申し送り**：計測死活ログ／拒否カウンタに**個人情報を紛れさせない設計**（page_slug・時刻・件数のみで来訪者個人が復元されない）の確認を。"黙って消さず記録"は監視に有用だが、記録内容の匿名性の線引きは見廻り/Daiya領分。
- **⚠️番人(qa-auditor)へ申し送り**：上の検証方法①〜⑤を境界テストに追加。特に①の負のテスト（計測停止を"客ゼロ"に丸めない）と④（正常時の誤検知なし）を重視。P0離脱二段・P1マージ・P20 allowlist・P21分母との二重処理でも冪等。
- **⚠️物見(intel-scout)へ申し送り**：data observability（Monte Carlo等）／計測監視の専業製品（Trackingplan等）の市場拡大と、PostHog Self-driving Inbox のような「計測障害をエージェントが自動修復」する潮流は2026の計測ガバナンスの本流＝業界動向として継続鉱脈。LIFF v2.30.0「複数OA連携」（9月日本先行）は決断面/導線ニュースとして純ニュース面は物見へ。
- **位置づけ（テーマローテーション14手目＝第30回名指し宿題「(a)ビート2の計測ツール新機能一次深掘り＝最有力」の消化）**：第30回(ビート3/決断面RwG)からローテーションし、宿題「(a)ビート2の計測ツール新機能一次深掘り（Clarity/PostHog/GA4 の未消化一次）」を消化。テーマ履歴＝consent/分母(29)→決断面/RwG(30)→**計測の死活監視(31)**＝決断面/reach_path(第30直近)の連続を回避・交差フロンティア(P13〜P18)に戻らず。ビート2でも指標定義(18/19/21)/小セル(25)/イベント設計(28)と別サブ＝「計測ツールが"自分の計測"を監視する新機能」は未踏サブ。**新種は第28 P20/第29 P21以来3回目だが、P0〜P21のどれとも機構が直交（メタ層＝装置の死活）と grep 確認した上で起こした＝「害の型が既存4象限の"外側"にあれば新種・内側なら追加観点」の判断を機械化。**

---

## 追加観点（2026-08-18・目付第32回巡回からの還流）

**前提**：以下は**新規P番号を起こさない**。既存の P3補遺（AFP＝Safari 26の高度フィンガープリント保護・07-14）／P3補遺拡張（AFP認定スクリプトは referrer/URLクエリも失う＝P3とP5を同時破壊・07-15）の**「認定“基準”」欄を埋める追加観点**。テーマは「ビート1＝計測精度の敵＝ITP系/AFP認定基準/fingerprint（第31回名指し宿題・積年の未踏サブ）」。P3補遺は「AFPが認定スクリプトに何を課すか（制限内容）」までは書いていたが、**「そもそもどのスクリプトが“認定”されるか＝認定基準」が未確定**（watchlist 07-14 以来）だった。今回それを一次/学術/実装者逆解析で特定。着手前に P0〜P22 を grep し、機構は既存 P3補遺の範囲内＝**新種は起こさない**（seed-sprawl回避）。**コードは触っていない。** 採否・実装・QAはDaiya／メイン領分。

### 【P3補遺への追加観点＝AFP認定基準の正体と“認定されない挙動条件”（新種ではない）】Safari 26 AFP の認定は「名指しリスト」でなく「挙動ベース分類器→端末内“既知トラッカー表”→ITPに畳まれ既定ON」＝loku-attn.js が表に載らない単一の挙動条件を満たせば P3(保存)と P5(referrer) を同時に守れる

- **現象（S/A＝認定“基準”の枠組みを特定・積年宿題の消化）**：AFPが「既知のフィンガープリントスクリプト」をどう選ぶかが判明。
  - **(1) 認定は“挙動ベースの分類器”（S/A）**＝WebKit「Tracking Prevention Policy」（S一次）が「**単一・少数の特徴でなく、検知した“挙動”に基づいてスクリプトを分類する**」方針を明記。学術系譜 **FP-Inspector**（USENIX/PETS 2020・S）が **AST（構文木）＋実行時のAPI呼び出しパターンを機械学習で「フィンガープリンタか否か」に分類**する手法を確立＝WebKit AFP の実装路線。同系の分類特許 US 12143369（A・機構裏取り／出願人はApple確定できず）も**関数フック＋実行帰属＋階層分析**で追跡目的のフィンガープリントを選り分けると記述。＝**認定は“どのドメインか（素性）”ではなく“どんな高エントロピーAPIをどう触るか（ふるまい）”で決まる**。触られる高エントロピーAPI＝canvas 2D読み出し・WebGL・Web Audio 読み出し・`hardwareConcurrency`（CPUコア数）・精密な画面寸法・SpeechSynthesis 音声一覧 等。
  - **(2) 分類の“出力”は端末内「既知トラッカー表」＝Safari本体と独立更新（A＋B→traced）**＝実装者 lapcatsoftware の逆解析（A）＝制限（保存24時間床＋referrer/URLクエリ封じ）は**端末内に置かれる「既知トラッカー表」ファイル**に載ったスクリプトへ適用され、その表は**Safari本体と独立に随時更新**される（第三者WebKitコード解析でも「追跡ルールは別システムライブラリに格納・独立更新」と一致＝B→traced）。
  - **(3) 独立トグルでなくITPに畳まれ既定ON（A＝前回P3補遺の前提を1つ訂正）**＝lapcat の逆解析＝これらの制限は**「高度な追跡・フィンガープリント保護」トグルではなく、ITP＝「サイト越えトラッキングを防ぐ」（既定ON）に紐づく**。＝P3補遺（07-14）が「AFP＝ITP 7日ルールとは別レイヤー・AFPトグル依存」と書いた前提を**「ITPに畳まれ既定ONで効く／表はITPと同じ機械」に訂正**。主戦場（LINE内WKWebView＝ITP既定ON＝07-15確定）では AFP由来制限も**ITPの延長として既定で効きうる**と見るのが安全。
  - **(4) 複数実装者の一致（B→traced）**＝2026の実装者ソース（ppc.land/taggrs/singular/stape 等）が揃って「**AFPは正当なファーストパーティ計測ではなく既知フィンガープリンタ／サイト越え追跡を狙う**」「**ファーストパーティは単一ドメイン内で動くので原則無傷**」「canvas/audio/screen を狙う」と述べる。
- **根拠URL（一次webkit.org 403・allowed_domains検索でS確認／学術S／実装者逆解析A／実装者一致B→traced）**：
  - WebKit「Tracking Prevention Policy」（S一次・挙動ベース分類の方針） https://webkit.org/tracking-prevention-policy/
  - WebKit「News from WWDC25: Safari 26 beta」（S一次・known fingerprinting scripts への高エントロピーAPI遮断） https://webkit.org/blog/16993/news-from-wwdc25-web-technology-coming-this-fall-in-safari-26-beta/
  - FP-Inspector「Fingerprinting the Fingerprinters」USENIX/PETS 2020（S・挙動ベース分類の学術系譜） https://arxiv.org/abs/2008.04480
  - フィンガープリント分類特許 US 12143369（A・機構裏取り・出願人未確認） https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/12143369
  - lapcatsoftware「Safari 26 advanced fingerprinting protection: A confusing feature」（A・実装者逆解析＝ITP畳み込み／端末内表／未文書のクエリ隠しを試行錯誤で発見） https://lapcatsoftware.com/articles/2025/9/4.html
- **対策案（“認定されない挙動条件”の明文化・追加実装は原則不要・採否はDaiya/メイン判断・コードは触らない）**：loku-attn.js が**端末内「既知トラッカー表」に載らない単一の挙動条件**＝
  - **① ファーストパーティ同一オリジン配信**（collect も自ドメイン受け口）＝サイト越え追跡屋のふるまいをしない。※現状の loku-attn.js/app.mjs は自前配信・自前受け口＝当たり。
  - **② 高エントロピーAPI（canvas読み出し/WebGL/Web Audio/`hardwareConcurrency`/画面精密寸法/音声一覧）を“識別（匿名IDの補強）”に触らない**を明文化＝将来これらを端末識別に流用すると**挙動が“フィンガープリンタ”に寄り認定され得る**。※現状の匿名IDは端末個性に依存しない設計＝当たりを維持すること自体が条件。
  - **③ 既知トラッカー扱いのCDP/タグマネージャ（Segment/Tealium 等が分類対象化＝B→traced）と同ページ相乗り・経由をしない**＝“表”の巻き添えで loku-attn.js まで認定されるのを避ける。
  - ＝**この単一条件が P3(anon_id 保存＝再訪判定)と P5(referrer/URLクエリ＝起源判定)を同時に守る**（P3補遺拡張 07-15 が「単一条件で二重防御」と書いた線の、“基準”側を今回確定）。
- **検証方法**：AFP認定“閾値”自体はWebKit非公開ゆえ、最終判断は**実機観察（メイン領分・1スタジオ目本番化時）**＝Safari 26/LINE内WKWebView で ①anon_id 寿命が 7日/24時間どちらか ②`document.referrer`/URLクエリが着地JSで読めるか の縮退テスト（万一認定された場合の劣化確認）。＋**番人へ**：loku-attn.js が高エントロピーAPIを識別目的で触っていないかのコード監査（“フィンガープリンタの挙動”非該当の確認）。
- **優先度**：**中（前提の明文化・追加実装は原則不要）**。効くのは(1)「認定されるか否か」が**Loku側が制御できる挙動変数**だと確定した点(2)“認定されない挙動条件”をコード監査の物差しにできる点(3)P3補遺/拡張の「認定基準」欄が埋まり、P3(再訪)とP5(起源)を守る単一条件が言語化された点。**採否・実装・QAはDaiya／メイン領分。コードは触っていない。**
- **非重複（P3補遺の“基準”欄を埋める追加観点＝新種ではない）**：P3補遺（AFPの**制限内容**＝24時間床＋API遮断）／P3補遺拡張（referrer/URLクエリも失う＝**二重破壊の含意**）に対し、今回は**「認定“基準”＝挙動ベース分類器→端末内表→ITP畳み込み」**を埋める＝機構は既存 P3補遺の範囲内で**新種P番号は起こさない**（seed-sprawl回避・P0〜P22 grep 済）。同時に前回前提（別レイヤー・AFPトグル依存）を**ITP畳み込み・既定ONへ訂正**。
- **位置づけ（テーマローテーション15手目＝第31回名指し宿題「(a)ビート1のITP系/AFP認定基準/fingerprint の未踏サブ＝最有力」の消化）**：第31回(ビート2/計測死活監視)からローテーションし、宿題「(a)ビート1のITP系/AFP認定基準/fingerprint」を消化。計測死活監視(第31直近)/決断面reach_path(第30直近)の連続を回避・交差フロンティア(P13〜P18)に戻らず。ビート1でも consent(29)/タイマー(26)/bot(22)/beacon(18-19)と別サブ＝**AFPの認定“基準”は 07-14 以来の積年の未踏サブ**。**追加観点に留め新種を起こさなかった＝「制限内容(既出)の“基準”欄を埋める」は既存機構の精緻化＝seed-sprawl回避の規律を維持。**

---

## 追加の種（2026-08-19・目付第33回巡回からの還流）

**前提**：以下は実装照合表（P0-P3済）・P5〜P22・reach_path各弾（第20/23/27/30）・第25(小セル閾値ガード=P25)・第26(P12訂正)とは**重複しない新規種P23**。テーマは「ビート2＝計測・分析技術＝プライバシー計測技術（差分プライバシー／データクリーンルーム）」（第32回名指し宿題「(a)ビート2の未踏サブ」の直行消化）。**着手前に P0〜P22 を grep し、「差分/differencing/合成/composition/ノイズ/leave-one-out」を主題に持つ既存種が無いことを確認した上で新種P23を起こす**（※本ファイル686行の「P23系(reach_path第2弾)」は第27回ノート内で“第23回巡回”を指す誤記＝P番号ではない。実在の最大P番号はP22ゆえ、本種が正真の次番P23）。**コードは触っていない。** 採否・実装・QA・しきい値の値はDaiya／メイン領分、匿名性の合法判断は見廻り領分。

### 【P23・新規種／出力側の再識別 第2層＝差分・合成（differencing/composition）耐性】効果台帳を店主が時間差で何度も引くと、個別に“安全な大きさ”の集計でも「1人違いの2枚の引き算」で個人の予約有無が漏れる＝小セル抑制（P25＝1枚のセルサイズ）では塞げないクエリ間の合成を、差分床＋率丸め＋時間解像度で守る

- **現象（S/A＝“集計しきい値だけでは1人が漏れる”を業界が制度化）**：効果台帳は集計しか返さないが、**店主（や台帳を引ける第三者）が時間をおいて何度も引ける**＝“1人だけ違う”2つの集計の差で、その1人の成果が暴ける（**差分攻撃／leave-one-out**）。
  - **(1) Google Ads Data Hub が差分クエリを別床で扱う（S一次）**＝クリーンルーム最大手のADHは、通常ノイズ付き集計に**≈20ユニークユーザー/行**、クリック・CVのみに**≈10**の床を課すが、**「difference checks（差分チェック）」には≈50/行**の**別の高い床**を課す。Google の説明＝「一部の privacy check は**過去の自分の結果と照合**し、ジョブ間で結果が十分に変わらないと発火＝この leave-one-out 型の比較が“結果の揺れから個人が特定される”のを防ぐ」。基準未満の行は消す（filtered rows）。Google 自身「**差分チェックよりノイズを使うことを推奨**（ノイズなら行が消えず filtered row summary が不要）」。＝**「1枚のセルが小さいか（≈20）」と「2枚の答えの引き算で1人が出るか（≈50）」は別物として制度化されている**。
  - **(2) 差分プライバシー（DP）の枠組み（S/A）**＝NIST・学術が「集計だけで守るには群が十分大きい必要があり、それでも**2つの集計の差で個人が復元されうる**」と明言。DPの対策＝**(あ)出力に感度較正ノイズ（Laplace等）を混ぜる (い)プライバシー予算εで“同じデータに何回まで答えてよいか”を上限化し超えたら止める**。＝**守りの単位が「1回の答えの大きさ」から「答えの重ね方（composition）」へ移る**。Snowflake（製品DP）・LinkedIn Audience Engagements API（実運用ノイズ＋予算）・米国国勢調査2020・Apple/Google が実運用＝ノイズ注入は既製品。
  - **(3) Loku の現物が合成/差分に無防備（現物grep）**＝`cause-outcomes`（app.mjs 788-807行）は原因別に**生の `n`（母数）と `booked`（予約数）をそのまま返す**（804-806行）。`change-outcomes`（812-843行）は**baseline群・treatment群の生 `visitors`／`booked` と両者の差 `delta_pp` を返す＝これ自体が“差分クエリ”**（828-836行）。第25回で**小セル閾値ガード（P25）**を1枚のセル向けに足したが（visitors===0→'unknown' の一般化）、**「同じ台帳を1人予約の前後で引き直す」「群の顔ぶれを知って引く」型の漏れは単一セルのしきい値では塞げない**。
- **根拠URL（Google一次403・allowed_domains検索でS確認／NIST S／学術A／clean room B）**：
  - Google「Privacy checks in Ads Data Hub」（S一次・difference checks≈50／general(noise)≈20／click・CV only≈10） https://developers.google.com/ads-data-hub/guides/privacy-checks
  - Google「Filtered row summary in Ads Data Hub」（S一次・基準未満行の畳み込み／ノイズ推奨） https://developers.google.com/ads-data-hub/guides/filtered-row-summary
  - NIST「Differential Privacy for Privacy-Preserving Data Analysis（序）」（S・差分攻撃と“集計だけでは不十分”） https://www.nist.gov/blogs/cybersecurity-insights/differential-privacy-privacy-preserving-data-analysis-introduction-our
  - arXiv「A Comprehensive Guide to Differential Privacy」2509.03294（A・差分攻撃/ε/合成） https://arxiv.org/html/2509.03294v1
  - LinkedIn「Audience Engagements API: A Privacy Preserving Data Analytics System at Scale」arXiv 2002.05839（A・実運用ノイズ＋予算） https://arxiv.org/pdf/2002.05839
  - arXiv「QuerySnout: Automating the Discovery of Attribute Inference Attacks against Query-Based Systems」2211.05249（S寄り・クエリベース系への自動攻撃発見）
  - Dwork/McSherry/Nissim/Smith 2006（S・DP定義起源） https://www.microsoft.com/en-us/research/publication/differential-privacy/
  - 現物: loku-tuning-plugin/handoff-demo/app.mjs（cause-outcomes 788-807行=生 n/booked 返却804-806／change-outcomes 812-843行=baseline/treatment 生 visitors/booked と delta_pp 返却828-836＝差分クエリそのもの）
- **対策案（“合成を意識した安価な代替”＝フルDPは重いので段階的・採否/しきい値はDaiya/メイン、匿名性の合法判断は見廻り・コードは触らない）**：
  - **(a) 外部公開面では生カウント（n/booked/visitors）を返さず、率＋粗いバケツ（例＝「〜5人」「10〜20人」）に丸める**＝差分の分解能を下げ、1人増減の前後差を潰す。※ADHの「ノイズ推奨（行を消さず濁す）」の軽量版。
  - **(b) 差分クエリ（`change-outcomes` の baseline/treatment）には一般集計より高い母数床を課す**（ADH の 20→50 に倣う）＝**両群とも床未満なら `delta_pp` を非開示**（現状の `visitors===0→'unknown'` を「どちらかが床 k 未満→'insufficient_sample'」へ一般化＝P25の床を“差分”専用に一段高く）。
  - **(c) 同一集計の時間解像度を粗くする**（例＝同じ台帳クエリを秒/分でなく日次等に間引く／キャッシュ）＝**メンバーシップ1人増減の“前後2枚”を観測させない**。
  - **(d)【上級・任意】較正ノイズ（Laplace）＋クエリ合成予算ε**＝本格DP。重く、しきい値・ノイズ量・匿名性の合法判断は見廻り/メイン領分ゆえ現段階は(a)(b)(c)を優先。
- **検証方法**：実機/ユニットE2E（メイン領分・1スタジオ目本番化時＝小母数で台帳が最も痩せる本番タイミング。P7〜P22の境界テストと同じ群で）。①`cause-outcomes` を「1人 friend 追加＋予約」の前後で2回引き、`n`=4→5・`booked`=2→3 の1増減から個人の予約有無が読めないか（**負のテスト＝差分攻撃**）②`change-outcomes` の両群が床 k 未満で `delta_pp` が非開示になるか（片群だけ床超でも差分を出さない）③同一クエリ連打で時間解像度が粗い（同じスナップショットを返す）か④率のみ／粗いバケツ返却で既存の件数集計が後方互換で壊れないか⑤テナント越境RLS・同意ゲートを差分床/丸め集計でも踏襲するか。
- **優先度**：**中〜高**——P25（小セル抑制＝1枚）と**対で「出力側の再識別」を2層化**する残り半分。Loku は「実名×確定的束ね」ゆえ**他のどの計測より差分攻撃に構造的に弱い**（束ねた friend_id が台帳1マスの増減として現れる）＝“匿名集計”の看板が繰り返しクエリで実質破れると、Loku 最大の差別化（実名で束ねる強み）がそのまま最大の弱み（最も漏らしやすい）に反転する。効くのは**本番小母数で最も顕在化＝1スタジオ目で効く**。**採否・しきい値の値・ノイズ量・実装・QAはDaiya／メイン領分。コードは触っていない。**
- **非重複（4象限＋メタ層＋合成軸＝新種判断の要）**：**P20=分子の汚染／P21=分母の欠落／P3=縦の連続性／P2=非人間／P22=メタ層（装置の死活）**。**P25（小セル抑制）は“出力側の匿名性”だが、守るのは1枚の静的セルのサイズ**。**P23＝“出力側の匿名性”の同族だが、守る対象が「クエリ間の合成（時間経過・差分・再クエリ）”＝P25と直交する新軸**。Google ADH が **aggregation threshold（≈20）と difference checks（≈50）を別チェックとして制度化**していることが、機構が別物である何よりの証拠。P0〜P22 を grep し「合成/差分」が既存種の主題に無いことを確認して新種P23。
- **⚠️見廻り(lp-mimawari)へ申し送り**：「匿名集計」を名目にする効果台帳が繰り返し/差分クエリで実質再識別されうるのは、**GDPR/個情法の「匿名加工情報 vs 仮名加工」の線引き**に直結する法規制論点。“何回引かれても個人が復元されない”水準（差分床/ノイズ/予算）をどこに置けば法的に“匿名”と言えるかは見廻り/Daiya領分。clean room を巡る「privacy-safe か privacy-theatre か（salami/SRB攻撃）」の法務論争（hk-lawyer 2026）も共有。
- **⚠️番人(qa-auditor)へ申し送り**：上の検証方法①〜⑤を境界テストに追加。特に**「同じ台帳を時間差で2回引く」シナリオ**を P25（小セル）のテスト群に足すのが要点。小母数（本番初期）で P14〜P18 クロス台帳が1マス1〜2人に痩せた時、率が n 同伴＋差分床で守られるか。
- **⚠️物見(intel-scout)へ申し送り**：データクリーンルーム（Ads Data Hub/Snowflake/decentriq）と差分プライバシーの実運用化、clean room を巡る「privacy-safe か theatre か」の法務論争（salami/SRB攻撃）、クエリベース系への自動攻撃発見研究（QuerySnout）は計測・分析技術まわりの継続鉱脈＝業界動向として物見へ。「集計＝匿名」の素朴前提が崩れ、ノイズ＋予算＋差分床が“集計公開の作法”になりつつある潮流を共有。
- **位置づけ（テーマローテーション16手目＝第32回名指し宿題「(a)ビート2の未踏サブ＝プライバシー計測技術（差分プライバシー／データクリーンルーム）＝最有力」の直行消化）**：第32回(ビート1/AFP認定基準)からローテーションし、宿題「(a)ビート2のプライバシー計測技術（差分/合成）」を消化。AFP/fingerprint(第32直近)・計測死活監視(31)・決断面reach_path(30)の連続を回避・交差フロンティア(P13〜P18)に戻らず。ビート2でも計測ツール新機能(31)/小セル(25)/イベント設計(28)/指標定義(18-19)と別サブ＝「プライバシー計測技術＝差分/合成攻撃」は未踏サブ。**新種P23は“出力側再識別の第2層（合成）”＝P25（1枚のセルサイズ）と直交ゆえ新種（第31 P22＝メタ層以来の“既存4象限の外側”判断を継続適用）。**


---

**前提**：以下は**新種P番号を起こさない＝既存 P11（決断が着地した面＝bookingの surface）／P12（順路の面＝entry_surface）への“追加観点”**。テーマは「ビート3＝決断面の移動＝GBP/LINE/IGの直近UI変化」（第33回名指し宿題「(a)ビート3決断面が最有力・reach_path 4連続は避けつつGBP/LINE/IGの直近UI変化があれば」の消化）。**追記前に本ファイル全読＝surface語彙（`line_richmenu`/`gbp` 等）と reach_path 各弾（第20/23/27/30）・第26(P12訂正)は既存で、354行が既に「Messaging API作成リッチメニューで表示/クリック統計取得可＝面の可視化が一次で進む」を引用済みと確認。ゆえに新種でなくP11/P12の欠測条件の注記を足すに留める**（P0〜P25 grep・seed-sprawl回避）。**コードは触っていない。** 採否・実装・QA・しきい値はDaiya／メイン領分、法的判断は見廻り領分。

### 【P11/P12 追加観点・第34回巡回（2026-08-20）／決断面の“可視性”に2つの構造的欠測＝(あ)LINEリッチメニュー統計は作成経路で台帳分断・(い)GBP Chatは24時間SLA未達で面が自動消失】surface語彙を成果/順路の面別内訳に使う段で、面が“測れる/存在する”条件を天井として正直に注記する

- **現象（S一次＝決断面が2026に相次いで「測れる化／消える化」した）**：
  - **(あ) LINEリッチメニュー統計の“作成経路分断”（S一次・2026-07-01）**＝LINE Developers が **Messaging API で作成したリッチメニューの「表示回数・クリック数」統計エンドポイント（合計/日別の2種）**を追加。＝主戦場LINEの**チャット内決断面（リッチメニュー＝トーク下部の固定タップ面＝予約/クーポン/外部リンク）のタップが推測でなく一次で測れる**。**だが LINE Developers が明記＝「Messaging APIで作成したリッチメニューの統計はLINE Official Account Manager（管理画面）には表示されない／管理画面で作成したリッチメニューの統計はMessaging APIでは取得できない」**＝**同じ“リッチメニュー”でも作成経路（API作成 vs 管理画面作成）で統計の見える窓が完全に別＝片経路だけ数えると他方が丸ごと欠測**。小規模スタジオは管理画面で手作りするのが普通＝Lokuが API ルートで数えると「0」でなく「計測窓の外＝欠測」なのに 0 に見える危険。
  - **(い) GBP Chat の“SLA未達で面が消える”（S一次）**＝Google Business Profile のChat（Map上の「Chat」ボタン）は、**新着メッセージに24時間以内で返さないと、体験保護のためGoogleがプロフィールから「Chat」ボタンを自動で外す**（再オン可・維持には全新着に24h未満返信が必要）。＝`gbp` surface の分母に**「決断面そのものが店の応答遅延で消える期間＝母数がゼロになる穴」**がある。加えてGBP Performanceタブが2026刷新で **discovery share/AI面帰属（AI-surface attribution）/message・booking CV** を露出＝reach_path の `gbp_rwg`（Google内完結＝真っ暗天井・第30回）が将来Google側データで一部埋まる可能性（継続監視）。
- **根拠URL（LINE/Google一次・egress遮断のため allowed_domains 検索でS確認）**：
  - LINE Developers「ニュース：Messaging APIで作成したリッチメニューの統計情報を取得できるようになりました」**2026-07-01**（S一次・合計/日別2エンドポイント） https://developers.line.biz/ja/news/2026/
  - LINE Developers「リッチメニューの概要」（S一次・API作成統計は管理画面に出ず/管理画面作成統計はAPIで取れない、を明記） https://developers.line.biz/ja/docs/messaging-api/rich-menus-overview/
  - Google Business Profileヘルプ「Chat with customers from your Business Profile」（S一次・24時間未返信でChatボタン自動削除・再オン可） https://support.google.com/business/answer/15013580
  - Google Business Profileヘルプ「How to read & reply to messages from your Business Profile」（S一次・24時間以内返信の要件） https://support.google.com/business/answer/9114771
  - 現物: loku-tuning-plugin/handoff-demo/app.mjs（reach_path/surface 語彙は `line_richmenu`/`gbp`/`gbp_rwg`/`instagram_dm`/`lp_cta`/`unknown` を保持＝P11(a)/P12(a)。354行が既にリッチメニュー統計を面可視化の一次として引用済み）
- **対策案（既存P11/P12の器・語彙はそのまま、欠測条件の注記を足すだけ＝新種を起こさない・採否/実装はDaiya/メイン・コードは触らない）**：
  - **(a) `line_richmenu` は「どちらの作成経路で作られたメニューか」を前提化し、見えない経路側は推測で埋めず `unknown`**（P11(c)/P12(c)の“off-LP面は推測せずunknown”の規律をリッチメニュー内部にも適用）。＝Lokuがリッチメニュー統計を成果の面別内訳に使うなら、「API作成分だけ／管理画面作成分だけ」の但し書きを添え、他方を「反応0」と偽らない。
  - **(b) `gbp`（Chat経由）は“決断面の存在期間”を天井として注記＝「決断が減った」と「面が消えていた」を区別できるフラグ**（第30回 `gbp_rwg` 未接続＝母数欠落を天井として注記した横展開）。GBP Chat無効化期間中の `gbp` 成果ゼロを、施策効果/悪化に誤帰属しない注意書き。
  - **(c) Google Performanceタブの“AI面帰属”は将来 `gbp_rwg` 真っ暗天井を一部埋める可能性＝継続監視**（Google側データ連携は同意/規約論点＝見廻り申し送り）。
- **検証方法**：実機/ユニットE2E（メイン領分・1スタジオ目本番化時。P7〜P25の面別集計テストと同じ群で）。①リッチメニューを**API作成/管理画面作成の両方**で用意し、片経路集計が「反応0」と「計測窓外＝欠測（unknown）」を取り違えないか ②GBP Chatを**24時間放置→ボタン消失→再オン**のシナリオで、`gbp` surface の成果落ち込みが“面消失期間”注記付きで出るか（施策効果と誤帰属しないか）③これら注記を足しても P11/P12 の既存 surface 集計・`unknown` 後方互換が壊れないか④テナント越境RLS・同意ゲートを面別集計でも踏襲するか。
- **優先度**：**中**——面別内訳を店主に見せる段で顕在化。新種でなくP11/P12の“欠測条件の正直な注記”ゆえ実装は軽い（名札に但し書きを足す形）。**採否・実装・QAはDaiya／メイン領分。コードは触っていない。**
- **非重複**：**新種P番号なし**。P11（面の着地点）/P12（順路の面）の**語彙・器はそのまま、欠測条件（作成経路分断／SLA消失）の注記を足すだけ**＝reach_path 各弾（第20/23/27/30）とも重複せず（あれは「どの面から来たか」＝面の分類、今回は「その面が“いつ測れる/消えるか”」＝面の可視性・存在期間という直交軸）。P0〜P25 を grep し、この2欠測条件が既存種の主題に無いことを確認。
- **⚠️物見(intel-scout)へ申し送り**：決断面の“測れる化”が2026に3面同時進行（LINEリッチメニュー統計2026-07-01／GBP Performanceタブ刷新でAI面帰属／IGプロフェッショナルダッシュボード集約）＝計測・分析まわりの継続鉱脈。各面とも「集計のみ・匿名・保持短・経路/接続で見え方が割れる」共通構造。GBP予約パートナー（Acuity/Booksy/Square）経由の「Book Onlineボタン→外部完結」も面移動の潮流。
- **⚠️見廻り(lp-mimawari)へ申し送り**：LINEミニアプリのアプリ内課金手数料が2026年7月適用開始・チャネル同意簡略化が必須化（決断面がLINE内で決済まで完結＝規約/課金/同意の論点）。Google Performanceタブの“AI面帰属”をLoku側で取り込む場合の外部データ連携は同意/規約論点。法的判断・採否はDaiya/見廻り領分。
- **位置づけ（テーマローテーション17手目＝第33回名指し宿題「(a)ビート3決断面が最有力・GBP/LINE/IGの直近UI変化」の消化）**：第33回(ビート2/プライバシー計測=P23)からローテーションし、ビート3決断面へ。**reach_path（20/23/27/30）の4連続を避け“決断面そのものの可視性（測れる化/消える化）”という別サブへずらして非重複を確保**。プライバシー計測/差分(33)・AFP/fingerprint(32)・計測死活(31)には戻らず。**surface語彙/器（P11/P12）は既存・354行が既にリッチメニュー統計を引用済みゆえ、新種P番号は起こさず欠測条件の追加観点として追記（seed-sprawl回避のP0〜P25 grep済）。**

## 追加観点（2026-08-21・目付第35回巡回からの還流）

**前提**：以下は**新種P番号を起こさない＝既存 P3（anon_idは7日で失効しうる揮発ID前提・ITP対策）／P5（広告→LP起源のクリックID非依存設計）／P21（同意/通知を拒否した来訪を匿名の分母として1件数える）への“追加観点”**。テーマは「ビート1＝計測精度の敵の“未踏サブ”＝ブラウザ追跡防御の外縁2つ＝CNAMEクローキング防御／GPC」（第34回名指し宿題「(a)ビート1の未踏サブ＝GPC/CNAME cloaking/Safari以外＝最有力・AFP/fingerprint/consent/タイマー/bot/beacon/広告ブロッカー以外の別サブ厳守」の消化）。**追記前に本ファイル全読＝P0〜P25（P24欠番）を grep し、CNAMEクローキング防御／GPC が既存種の機構に無いことを確認。現物照合＝index.html 458行「無理な延命＝CNAMEクローク等はしない」・464行 `FLUSH_ENDPOINT='/api/attn/collect'`（同一オリジン相対パス）＝Lokuは既に免疫ゆえ新種でなくP3/P5/P21への注記に留める**（seed-sprawl回避・5回連続）。**コードは触っていない。** 採否・実装・QAはDaiya／メイン領分、法的判断（GPC尊重義務）は見廻り領分。

### 【P3/P5 追加観点・第35回巡回（2026-08-21）／CNAMEクローキング防御への“同一オリジン”ガードレール＝collect・匿名ID保存を別サブドメイン/別IPへ移さない】新種P番号なし

- **現象（S一次＝“計測を一人称のふりで延命する裏道”をSafariが封じ、2026に事実上死亡）**：
  - **CNAMEクローキング**＝サードパーティcookieブロック＋Safari ITPの「JS書きcookieを7日で失効」を回避するため、計測ベンダーが **DNSのCNAMEで `analytics.店ドメイン` のような“一人称に見えるサブドメイン”を、実体は別会社の追跡サーバーへ横流し**する手口。ブラウザには自ドメイン通信＝一人称に見えるので三者ブロックをすり抜けられた。
  - **WebKitの防御（S一次）**＝「一人称サブリソースがトップドメインと異なるCNAMEへ解決されたら＝CNAMEクローキングと判定し、その応答で設定されたcookieを7日で失効」。さらに **三者IPアドレスからの応答（IPで偽装したクローキング）も同じ7日天井**へ拡大（IPの上位2オクテット不一致でクローク扱い）。＝**2026年には「一人称のふり」での延命はSafariでは通らない**（業界解説も「クロークはもう効かない」で一致）。Firefox ETP/uBlock Origin は CNAME を能動的にアンクローク。
- **現物確認（目付がgrep・過剰批判せず“既に堅い部分”を切り分け・20回超連続）**：**Lokuは既に免疫＝当たり**。(a)`FLUSH_ENDPOINT='/api/attn/collect'`（index.html 464行）＝**同一オリジンの相対パス**で、別サブドメイン/別ホストへの横流しをしていない。(b)anon_id は localStorage に置き **7日天井を「TTL超過は別anonと割り切る」と正直に受容**（450-458行・P3実装済）、458行に**「無理な延命＝CNAMEクローク等はしない・法規制は見廻り確認」と明記**。＝CNAME/IPクローキング防御の判定に**構造的に一切引っかからない**。恒久アンカーは名乗り後の friend_id（merge=P9）。
- **根拠URL（WebKit一次・egress遮断のため allowed_domains 検索でS確認）**：
  - WebKit「CNAME Cloaking and Bounce Tracking Defense」（S一次・CNAMEクローク応答cookieを7日天井） https://webkit.org/blog/11338/cname-cloaking-and-bounce-tracking-defense/
  - WebKit Bugzilla #246477「Cap cookie lifetimes to 7 days for responses from third party IP addresses」（S一次・IP偽装も7日天井へ拡大） https://bugs.webkit.org/show_bug.cgi?id=246477
  - Boston University seclab「Oversharing Is Not Caring: How CNAME Cloaking Can Expose Your Session Cookies」AsiaCCS 2021（A・学術・CNAMEクロークがセッションcookie漏洩を招く実証） https://seclab.bu.edu/papers/cname_cloaking-asiaccs2021.pdf
  - 実装者解説（B→traced・IP上位2オクテット判定/2026に事実上死亡）：stape「Safari ITP Guide」 https://stape.io/blog/safari-itp ／ cookiesaver「CNAME cloaking mitigation eliminates Safari ITP workarounds」
  - 現物: loku-tuning-plugin/index.html 458行（「CNAMEクローク等はしない」明記）・464行（`/api/attn/collect` 同一オリジン相対パス）
- **対策案（既存P3/P5の設計はそのまま、ガードレール注記を足すだけ＝新種を起こさない・採否/実装はDaiya/メイン・コードは触らない）**：
  - **(a) “同一オリジン collect”を明示的な不可侵ラインとして P3/P5 に固定**：**広告ブロッカーに計測スクリプトが弾かれる率を下げる／“一人称計測”を名目に、collect や匿名ID保存を `analytics.店ドメイン` のような別サブドメイン・別IP・別ホストへ移さない**。移すと Safari/iOS で **CNAME/IP偽装と判定→匿名ID・関連cookieが7日（以下）で強制失効→P3の再訪判定が自ら短命化**する（＝回避策が主戦場では逆効果）。
  - **(b) 7日天井は「正直に受容」を維持**（現状の P3 実装＝TTL超過は別anon・恒久は名乗り後 friend_id）＝**“境界を騙して延命する”のでなく“境界を受け入れ、名乗り後に堂々と束ねる”**が唯一安定（第32回AFP「認定されない挙動に留めるのが唯一安定」の回避策側の対）。
- **検証方法**：ユニット/回帰E2E（メイン領分・P7〜P25の境界テストと同じ群で）。①**collect を別サブドメイン/別IPへ移す改修**が提案された時、Safari/iOS での**匿名IDの実効寿命が7日以下に短命化しないか**を回帰テスト（CNAME/IP偽装判定の踏み込み確認）②同一オリジンのまま P3 再訪判定が7日で回る後方互換③匿名IDの恒久化を CNAME/cookie延命でなく merge(P9)＝名乗り後 friend_id に依存し続けるか。
- **優先度**：**低〜中**——**現状は免疫確認＝低**（今すぐ直す穴ではない）。**将来の“良かれと思った改修（サブドメイン移設）”を防ぐガードレールとして中**。実装・QA・採否はDaiya／メイン領分。**コードは触っていない。**
- **非重複**：**新種P番号なし**。P3（匿名IDの7日寿命）/P5（クリックID非依存起源）の**機構はそのまま、外縁防御（CNAME/IPクローキング）が“同一オリジンを崩すな”を裏書きする注記を足すだけ**。P0〜P25 を grep し、CNAME/IPクローキング防御が既存種の機構に無いことを確認。第32回AFP（挙動ベース認定＝ファーストパーティ同一オリジン条件）の“サブドメイン移設という誘惑への”具体ガードレール版＝AFPの追加観点とも直交（あれは高エントロピーAPI非接触、今回はホスト境界を崩さない）。

### 【P21 追加観点・第35回巡回（2026-08-21）／GPC（Global Privacy Control）早期警報＝将来 collect に届く万能オプトアウト信号を黙って落とさない準備】新種P番号なし

- **現象（S一次＝機構／B＝義務化時期）**：**GPC**＝ブラウザ側が全リクエストに `Sec-GPC: 1` ヘッダーを付け、JSでは `navigator.globalPrivacyControl=true` になる**「私の個人データを売却・共有するな」を機械可読で伝える万能オプトアウト信号（UOOM）**（globalprivacycontrol.org 仕様＝S一次）。搭載状況＝**Firefox/Brave/DuckDuckGoは既定またはワンスイッチで送信・Chrome/Safari/Edgeは未搭載（拡張のみ・2026年初頭）**＝**主戦場（iOS/Safari/LINE内WKWebView）には今日ほぼ届かない＝計測への直接影響は小（正直な天井）**。効き目の範囲は**「第三者への売却・共有」に限られ、一人称（自社）の内部計測・分析は原則対象外**（Clym/Didomi＝B→traced）。**早期警報**＝加州**AB566（Opt Me Out Act）が2027-01-01までに全ブラウザへGPC搭載を義務化**＝実務家は「州単位限定は非現実的ゆえChrome/Safariは世界的に搭載」と見る（B）＝**約5か月後にはSafariからも `Sec-GPC:1` が collect に届き始めうる**。
- **現物確認（目付がgrep）**：現物 collect（handoff-demo/app.mjs）は **`Sec-GPC` ヘッダーを読まない**（GPC非対応＝今は主戦場に届かないので実害なし）。P21（第29回）で「同意/通知を拒否した来訪を匿名の分母として1件数え拒否率を店主に見せる」機構は既にある＝**GPCが届き始めたら“新しい拒否信号源”としてP21の分母へ流し込むだけ**（機構流用・新種不要）。
- **根拠URL**：
  - Global Privacy Control 公式仕様（S一次・`Sec-GPC`ヘッダー＋`navigator.globalPrivacyControl`） https://globalprivacycontrol.org/
  - ブラウザ搭載状況（Firefox/Brave/DuckDuckGo既定・Chrome/Safari/Edge未搭載＝B→traced・cookie-script/concord 2026）
  - 範囲＝売却・共有限定で一人称計測は原則対象外（B→traced・Clym「What GPC Signal Detected Means for Marketing」/Didomi「GPC in 2026」）
  - 加州AB566（Opt Me Out Act・2027-01-01までに全ブラウザGPC搭載義務化）＝B（法務系複数解説・一次条文は未直踏み・次回watchlist答え合わせ対象）
- **対策案（既存P21の器はそのまま、GPCを新しい拒否信号源として足す“早期警報の注記”＝新種を起こさない・採否/実装はDaiya/メイン・法的判断は見廻り・コードは触らない）**：
  - **(a) 将来 collect に `Sec-GPC:1` が届き始めたら黙って落とさない**＝P21と同じく**匿名の分母として1件だけ数え、拒否率（GPC率）を店主に見せる**（“来なかった”に丸めない＝第29回P21の分母ガードの信号源拡張）。
  - **(b) GPCを法的に尊重する義務が及ぶか／実名×視線×因果の内部計測が“売却・共有”に当たるか（一人称分析は原則対象外だが実名データゆえ要確認）は見廻り判断**＝目付は機構（ヘッダーがcollectに届く）と早期警報（2027搭載）まで。
  - **(c) 2027搭載までは優先度低・搭載が確認できた版更新トリガーで中へ昇格**（版が動いた時だけ回収＝第14回規律）。
- **検証方法**：ユニット/E2E（メイン領分・P21の同意拒否テスト群に足す）。①`Sec-GPC:1` ヘッダー付きの来訪を collect に投げ、**黙って落とさず匿名の分母として1件計上され、拒否率（GPC率）に反映されるか**（負のテスト＝“来訪減”に丸めない）②GPC率が上がっても「来訪減・予約率上昇」と誤読しない分母ガードが効くか③既存 P21 の同意拒否カウントと二重計上せず冪等か。
- **優先度**：**低（2027のSafari/Chrome搭載まで）→搭載確認で中**。実装・QA・採否はDaiya／メイン領分、**GPC尊重の法的義務判断は見廻り領分**。**コードは触っていない。**
- **非重複**：**新種P番号なし**。P21（同意/通知拒否の匿名分母）の**機構をそのまま流用し、新しい拒否信号源（GPC）を足す注記だけ**。P0〜P25 grep 済＝GPC自体は既存種の機構に無いが、扱い方はP21と同型ゆえ新種を起こさない（第28回獲得「新機構なら新種／既存機構の信号源拡張は追加観点」の判断が機能）。
- **⚠️見廻り(lp-mimawari)へ申し送り**：GPCは“法規制が押し上げる万能オプトアウト信号”＝加州AB566が2027-01までに全ブラウザ搭載義務化・CCPA/CPRA＋コロラド/コネチカット等が「GPC尊重」を州法要求・2025年に3州が**不尊重の合同執行スイープ**実施。**Lokuの本丸＝「GPCを尊重する義務が及ぶか」「実名×視線×因果の内部計測が“売却・共有”に当たるか（一人称分析は原則対象外だが実名データゆえ要確認）」は法規制判断＝見廻り領分**。第25回「小セル×プライバシー」に続く“計測×法規制”の論点。
- **⚠️番人(qa-auditor)へ申し送り**：外縁防御の負のテスト＝①**collectを別サブドメイン/別IPへ移す改修**でSafari/iOSの匿名ID実効寿命が7日以下に短命化しないか回帰（同一オリジンを崩さないことをP3テスト群で守る）②**`Sec-GPC:1` ヘッダー付き来訪**を黙って落とさず匿名分母で1件計上・拒否率反映（P21テスト群にGPCヘッダー経由の拒否を足す）。「一人称のふりで延命しない」「拒否信号を黙って落とさない」の2点をテストで固定。
- **⚠️物見(intel-scout)へ申し送り**：ブラウザ追跡防御の外縁が2026-2027に動く＝(a)CNAMEクロークは2026に事実上死亡（回避策の軍拡競争は業者敗け）(b)GPCが州法（UOOM）に押されSafari/Chromeへ2027搭載見込み＝“計測は回避策でなく素の設計へ”の潮流。Firefox ETP/BraveのCNAMEアンクローク＋GPC既定送信も非Safari側の継続鉱脈。
- **位置づけ（テーマローテーション18手目＝第34回名指し宿題「(a)ビート1の未踏サブ＝GPC/CNAME cloaking/Safari以外」の直行消化）**：第34回(ビート3/決断面の可視性=P11/P12追加観点)からローテーションし、ビート1の外縁未踏サブへ。**AFP/fingerprint(32)・consent(29)・タイマー(26)・bot(22)・beacon(18-19)・広告ブロッカー(24)以外の“別サブ厳守”を満たす**。決断面/可視性(34)・差分/プライバシー計測(33)・計測死活(31)には戻らず、reach_path(20/23/27/30)・交差フロンティア(P13〜P18)にも戻らない。**Lokuは同一オリジン設計でCNAMEクローキング防御に既に免疫・GPCは主戦場未到達ゆえ、新種P番号は起こさずP3/P5（同一オリジンのガードレール）＋P21（将来のGPC分母）への追加観点として追記（seed-sprawl回避のP0〜P25 grep＋全読済）。** 起源掘り＝CNAMEクローキングの生と死（サードパーティcookieブロック→DNS偽装→WebKit防御→IP天井→2026死亡＝“計測を延命する裏道”の軍拡競争は一貫して業者敗け／Lokuはレースに乗らず素の設計に投資＝唯一安定）。

## 追加の種（2026-08-22・目付第36回巡回からの還流）

**前提**：以下は**新規P番号を起こさない**。ビート3（決断面の移動）単軸で「決断面の“新しい面”＝内側化の横（プラットフォーム種別）・縦（地理）への拡大」を拾い、既存の **P11（決断面surface＝2026-07-25）** ／ **reach_path 追加観点 第2弾（ai_answer/AI予約代行）・第3弾（ig_dm）・第4弾（RwG/Google AI予約）** への**追加観点（第5弾）**に留める。P11のsurface語彙と reach_path第4弾の“AI予約天井”は既に器があり、今回は**新プラットフォーム（TikTok）と地理到達（日本）の注記を足すだけ**＝新機構でない。第35回名指し宿題「(a)ビート3の決断面が最有力＝“新しい面/新しいUI変化”（TikTok・Google MapsのAI予約日本展開）・reach_path(20/23/27/30)には戻らない」を直行消化。**コードは触っていない。**

### 【P11＋reach_path 追加観点 第5弾・第36回巡回（2026-08-22）／決断面の内側化が“短尺動画（TikTok GO）”へ横に拡大＋“日本（Ask Maps）”へ地理到達】新種P番号なし

- **現象（ビート3・S一次×2）**：2026夏、決断面（意思決定UI）の「プラットフォーム内側で予約完結（closing the loop）」が**2方向**へ広がった——
  - **(横＝プラットフォーム種別)** **TikTok GO**（TikTok Newsroom S一次・2026-05・米国18歳以上）＝**短尺動画アプリが“動画・検索・ロケーションページ→アプリ内で予約完結”する面**に。提携＝Booking.com/Expedia/Viator/GetYourGuide/Tiqets/Trip.com、クリエイター経由予約でコミッション。＝決断面の内側化が検索(RwG)・SNS(IG)・地図(Ask Maps)に続き**短尺動画という新カテゴリ**へ届いた。TikTokは米国Local Feed(2026-02・位置情報)＋スーパーアプリ化も進行。**ただし旅行・体験系×米国限定＝主戦場(美容/スタジオ×日本ローカル)のサロン予約面はまだ動かない（正直な天井）。**
  - **(縦＝地理)** **Google「Ask Maps」日本展開**（blog.google S一次・2026-08）＝Gemini×地図で**会話の中で食事注文・ホテル探し・イベント予約をAIが多段代行**。展開先にJapan明記（AU/BR/CA/ID/**JP**/MX＋英語圏150か国超）。＝reach_path第4弾で記録した「RwG土台のGoogle内予約完結＝LP非経由の構造的天井」が**米国先行から主戦場＝日本へ地理的に前進**した答え合わせ。**実来訪/実予約比率は依然本番待ち＝未取得**（GA4 AI Assistantローカル実数・AI予約代行実比率と同型の“来ているのに測れない”構造）。
  - **(下段＝同方向)** Instagram＝DM作成画面の「＋」から“Book Now”ボタン差し込み（Mindbody/Booksy/Vagaro/StyleSeat等サロン予約系連携＝reach_path第3弾ig_dmの延長・B）／LINE＝ミニアプリ内課金本格提供(release 020192)＋LINE×PayPay連携(release 020581・2026夏・LINE 1億×PayPay 7,400万)＝“予約→決済までLINEの中で完結”がさらに深化（P11現象の進行確認・S一次）。
- **現物確認（目付がgrep・過剰批判はしない・現物読みで“既に堅い部分”を切り分け）**：(1) `POST /api/attn/booking`（app.mjs 429-435行）は `{friend_id}` のみで `store.bookings.add`＝**“どの面で決めたか”を持たない**のは P11 既特定。(2) surface enum（P11対策案(a)の粗い区分＝lp_cta/phone/line_richmenu/line_miniapp/line_chat/instagram_dm/gbp/other/unknown）に**短尺動画アプリ（TikTok）の値が無い**＝新カテゴリの取りこぼし。(3) reach_path第4弾のAI予約天井は「米国先行・主戦場実比率は本番待ち」で据え置いていたが、**Ask Maps日本展開で“地理天井が主戦場(日本)へ前進”という新シグナル**が出た。(4) ⚠️既存 `surface`（app.mjs 478-493行＝product-events/product-funnel＝自己改善画面ステップ・別名前空間・P14で確認済）とは無関係＝流用しない。
- **根拠URL（機構＝S一次×2、補強＝B→traced、現物＝目付grep）**：
  - TikTok Newsroom「Introducing TikTok GO」（S一次・アプリ内予約/米国18歳以上/提携6社／本体egress遮断＝検索経由trace・存在/要旨確定） https://newsroom.tiktok.com/introducing-tiktok-go ／ TechCrunch 2026-05-12 https://techcrunch.com/2026/05/12/tiktok-now-wants-to-be-the-place-you-book-the-trip-you-just-saw-on-tiktok/ ／ Globetrender 2026-05-19 https://globetrender.com/2026/05/19/tiktok-go/ （B→traced）
  - Google blog「Order food in Ask Maps」（S一次・agentic注文/ホテル/イベント予約・展開先にJapan明記・2026-08／本体egress遮断＝検索経由trace） https://blog.google/products-and-platforms/products/maps/order-food-in-ask-maps/ ／ corriente.jp「Ask Maps日本でも提供開始」 https://corriente.jp/google-ask-maps-japan/ （B→traced）／SEO Hacks（B→traced・米国先行4月） https://www.seohacks.net/column/30555/
  - 既存reach_path第4弾（P11+P5・本ノート内 763行）＝Google I/O 2026 agentic booking（S一次→traced）
  - 現物: handoff-demo/app.mjs（booking 429-435行・surface enumはP11対策案(a)・reach_path第4弾は本ノート763行）
- **対策案（コード無変更・設計材料・採否と優先度はDaiya/メイン・法的/外部連携の同意は見廻り）**：
  - **(a) surface enum に `tiktok`（短尺動画アプリ内予約）を任意値で追加できる語彙を先回りで持つ**：TikTok GOは主戦場未展開ゆえ**「今すぐ足す」でなく「届いたら足せる語彙を用意」**。surfaceなし＝従来件数集計＝**後方互換**。P10 tier/P11 surface と同じMap器に相乗り＝実装は軽い（名札1個）。
  - **(b) reach_path第4弾のAI予約天井へ「日本到達（Ask Maps 2026-08）」を注記**：「AI予約でLPに来ない客」の母数天井が主戦場(日本)で現実化し始めた＝**予約数とLP来訪数の乖離を“異常”でなく“AI面/短尺動画面で完結（測れない天井）”と説明する乖離注記を維持**（第23回ai_answerの規律を横展開）。
  - **(c) TikTok内・Ask Maps内完結はレコードが存在しない天井ゆえ推測で埋めず unknown／乖離注記**（P9(b)「辿れた範囲を正直に」・reach_path第2/4弾「レコードが存在しない天井を推測で埋めない」と同型）。外部（GBP/Google予約・TikTok/Meta予約API・電話計測）突合で母数補足は見廻り/メイン領分。
- **検証方法**：実機/ユニットE2E（メイン領分・1スタジオ目本番化時・P7〜P25の境界テストと同群・reach_path各弾のテスト群に足す）。①`surface=tiktok` の予約が面別台帳（P11/P17）で取れ unknown に落ちないか ②surfaceなし既存bookingが後方互換で従来件数集計に一致するか ③AI面/短尺動画面で完結した「LP来訪0で予約だけ動く」期間を「異常」でなく「AI/動画経由（測れない天井）」と表示できるか（負のテスト＝正常な乖離を誤アラートしない）④product-funnelの `surface`（別名前空間）と非混線。
- **優先度**：**低〜中**——TikTokは主戦場未展開＝**低（語彙先回り）**／Ask Maps日本到達は**中（母数天井が主戦場で現実化＝LP来訪減を“集客減”と誤読する穴が日本でも開き始めた）**。データ破損防御でなく“決断面がどこに移っても測る”定義の維持＋構造的天井の正直な明示。実装・QA・採否・優先度はメイン領分／Daiya。外部API/電話計測突合の同意設計は見廻り。
- **非重複**：**新種P番号なし**。P11（決断面surface）/reach_path第2弾(ai_answer)/第3弾(ig_dm)/第4弾(RwG)の**語彙・器はそのまま、新プラットフォーム(tiktok)と地理到達(日本)の注記を足すだけ**。P0〜P25 grep＋全読済＝TikTok/Ask Mapsは既存機構(surface名札・AI予約天井)の**信号源拡張/地理更新**ゆえ新種を起こさない（第28回獲得「新機構なら新種／既存機構の拡張は追加観点」＝seed-sprawl回避を6回連続維持：31=新種P22/32=P3補遺追加/33=新種P23/34=P11/P12追加/35=P3/P5/P21追加/36=P11/reach_path追加）。
- **⚠️見廻り(lp-mimawari)へ申し送り**：プラットフォーム内予約完結（TikTok GO/Ask Maps/IG DM）の本人性・表示論点＝AI/外部アプリが本人に代わって予約・注文を代行する面が主戦場(日本)に届き始めた＝「誰が申し込んだか（本人同意・なりすまし）」「AI/アプリ内予約でもLP上の予約導線・特商法/景表法表示の射程は変わるか」＋外部突合(GBP/Google/TikTok/Meta予約API・電話計測)の同意設計は法規制判断＝見廻り領分。第35回GPC申し送り（計測×法規制）に続く“決断面の内側化×法規制”。
- **⚠️番人(qa-auditor)へ申し送り**：決断面enum拡張の後方互換テスト＝①surfaceに `tiktok` を足しても surfaceなし既存bookingが従来件数集計に一致（後方互換）②面別台帳で `tiktok`/`ai_answer` 等がunknownに落ちず取れる③「LP来訪0で予約だけ動く」乖離を“正常なAI/動画経由（測れない天井）”と表示し誤アラートしない（負のテスト）。「新しい面の名札を足しても既存集計を壊さない」「測れない面を居なかったことにしない」の2点をテストで固定。
- **⚠️物見(intel-scout)へ申し送り**：決断面の内側化が2026夏に横（短尺動画=TikTok GO/スーパーアプリ化）と縦（地理=Ask Maps日本展開）へ同時進行＝“発見の場を持つ者が取引を内側へ囲い込む（ループを閉じる）”潮流。IG DM予約ボタン＋LINEミニアプリ課金/PayPay連携も同方向。業界動向として物見へ。
- **位置づけ（テーマローテーション19手目＝第35回名指し宿題「(a)ビート3の決断面＝新しい面/新しいUI変化」の直行消化）**：第35回(ビート1/CNAME・GPC=P3/P5/P21追加観点)からローテーションし、ビート3の決断面へ。**決断面/可視性(34)・reach_path分類(20/23/27/30)の“再耕作”でなく「新しい面（短尺動画TikTok）の登場」と「AI予約天井の地理到達（日本）」という直交サブ**。CNAME/GPC(35)・差分/プライバシー計測(33)・AFP/fingerprint(32)・計測死活(31)には戻らず、交差フロンティア(P13〜P18)にも戻らない。起源掘り＝in-app booking（ループを閉じる）の系譜＝OpenTable(1998・初のリアルタイムオンライン予約)→Reserve with Google(青い予約ボタン・余計なクリックを消す)→TikTok GO(短尺動画への到達)＝“発見の場を持つ者が取引を内側へ囲い込む”必然を歴史で裏打ち＝surface語彙を先回りで拡げる(tiktok)判断の背骨。

## 追加の種（2026-08-23・目付第37回巡回からの還流）

**前提**：以下は実装照合表（P0-P3済）・P5（起源クリックID非依存）・P3補遺(AFP)・P6（max_scroll_pct）・P7（bfcache復帰）・P8（先読み）・P9（複数匿名IDの束ね）・P10（成果の価値ティア）・P11（決断面surface）・P12（可視復帰の時計）・P13〜P18（軸の交差＝効果台帳クロス）・P19（sendBeacon返り値＋keepaliveフォールバック）・P20（collect box_key allowlist＋(other)畳み込み）・P21（consent拒否の匿名分母）・P22（計測パイプラインの死活監視）・P23（出力側再識別の第2層＝差分/合成耐性）・P25（小セル抑制）とは**重複しない新規種P26**（P24は欠番）。テーマは「ビート2＝サーバーサイド計測／Measurement Protocol堅牢化・first-party proxy実装定石」（第34/35回で連続“次点指名”された未踏サブの直行消化）。広告界のサーバーサイド計測が真正性のために課す**共有秘密鍵（GA4 Measurement Protocolの api_secret／Meta CAPIのアクセストークン）はブラウザSDKには持たせられない（JSに露出）**ため、代わりに**ブラウザが偽装不可能に押す来歴スタンプ＝Fetch Metadata（`Sec-Fetch-Site`）**を受け口で読む「Resource Isolation Policy」に当たった。**追記前に本ファイル全読＝P2（bot挙動判定：UA `BOT_UA_RE`／`suspect_bot`／クラウドIP／アクション上限）・P20（box_keyの書式/allowlist検証）・P3/P5（クライアント側の同一オリジン保存）のいずれも「リクエストの来歴（誰が本当に送ったPOSTか＝same-origin/cross-site/非ブラウザ）」は見ていないことを確認**＝**「真正性/来歴」は既存P0〜P25に無い新機構ゆえ新種P26**（seed-sprawl回避の6連続を意図的に打ち切り・第33回P23＝差分/合成の新機構判断と同型）。**コードは触っていない。** 採否・優先度・しきい値・実装・QAはDaiya／メイン領分。

### 【P26・新規種／collect受け口の来歴検証（Resource Isolation Policy）】3つの書き込み受け口（collect/booking/merge）に `Sec-Fetch-Site`＋`Origin`許可リストで「本当にLoku設置ページの<u>ブラウザ</u>から来た同一オリジンPOSTか」の真正性チェックを足し、cross-site／来歴欠落（非ブラウザ）は黙って落とさず“来歴不審”バケツへ隔離・可視化する

- **現象（S/A＝広告界は「公開受け口は真正性キーで守る」を制度化・ブラウザは来歴を偽装不可能に押す）**：
  - **(1) GA4 Measurement Protocol の api_secret＝「IDを知れば誰でも偽イベントを送れる」への防御（S一次）**＝MP（サーバー→サーバーでイベントを直接POSTする受け口）は `measurement_id`＋`api_secret`＋`client_id` を要求し、Google公式が **api_secret を「スパマーがプロトコルを悪用できないようにする安全機構＝これが無ければ measurement ID を知るだけで誰でもイベントを送れる」**と明記。サーバー側で作成・保管し**ブラウザには露出させない**のが定石（露出＝Measurement Protocol abuse／ghost traffic でレポート汚染）。**＝Lokuの `/api/attn/collect`・`/api/attn/booking` も「URLと `page_slug` を知れば誰でもPOSTできる公開の書き込み受け口」だが、この真正性チェックが無い。ただし秘密鍵方式はブラウザSDKには使えない（鍵がJSに露出）＝別の手が要る。**
  - **(2) Fetch Metadata `Sec-Fetch-Site`＝ブラウザだけが押せる偽装不可能な来歴スタンプ（S一次）**＝リクエストの発信元と受け先の関係をブラウザが自動付与するヘッダ。値＝`same-origin`（同一スキーム/ホスト/ポート）／`same-site`（同一サイト別サブ）／`cross-site`（別サイト＝“potentially-evil.com が example.com を要求”）／`none`（アドレスバー/ブックマーク等ユーザー起点）。**`Sec-` で始まるヘッダは Fetch 仕様で「禁止ヘッダ名」＝ユーザーエージェント（ブラウザ）だけが設定でき JavaScript(fetch/XHR)からは設定/上書き/偽装できない**。W3C仕様が「悪意サイトがユーザーエージェントに偽メタデータを送らせるのを防ぐ＝サイトはこの情報に自信を持って応答できる」と明記＝**Resource Isolation Policy（受け口が自分由来でない要求を弾く server-side 防御）**の土台。**Safari 16.4+（2023-03）搭載＝WKWebViewも同エンジンゆえ主戦場iOS(16.4以上)で押される**。**curl等の非ブラウザはそもそも押さない＝「欠落」自体が非ブラウザの手掛かり。**
  - **(3) Loku の現物が来歴に無防備（現物grep）**＝`createServer`（app.mjs 862行）は `req.on('data')` で本文を受け、`collect`（244-321行）・`merge`（323-）・`booking`（429-435行）の3受け口が**書式検証（`target_id` 正規表現256行・`change_id` 257行・`measurement_phase` 258行）とbot挙動（`BOT_UA_RE` 265-269行・`suspect_bot` 278行）は行うが、`req.headers['sec-fetch-site']`／`req.headers['origin']` を一切読まない**（ヘッダは 241行 `x-tenant-id`・265行 `user-agent` と同じ `req.headers?.[...]` で読める＝実装容易）。＝**住宅IP＋偽装UAで正規書式の偽 `collect`／`booking` を流し込む人手スクリプトは、P2の挙動/量の網を素通りし、分母（母数）を水増しし因果（causal.mjs）の入力を汚す。**
- **根拠URL（Google一次403・allowed_domains検索でS確認／W3C・MDN・web.dev S／Safari版 A一次）**：
  - Google「Send Measurement Protocol events to GA4」（S一次・api_secret＝スパム防止の安全機構） https://developers.google.com/analytics/devguides/collection/protocol/ga4/sending-events
  - W3C「Fetch Metadata Request Headers」（S一次・仕様・偽メタデータ送出の防止） https://www.w3.org/TR/fetch-metadata/
  - MDN「Sec-Fetch-Site」（S・same-origin/same-site/cross-site/none・ブラウザ自動付与） https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Sec-Fetch-Site
  - web.dev「Protect your resources from web attacks with Fetch Metadata」（S/A・Resource Isolation Policy＝CSRF/XSSI/Spectre防御） https://web.dev/articles/fetch-metadata
  - stefanjudis「Forbidden headers can't be set in fetch requests」（A・Sec- は禁止ヘッダ名＝JSから設定不可） https://www.stefanjudis.com/today-i-learned/forbidden-headers-cant-be-set-in-fetch-requests/
  - mdn/browser-compat-data #19389「Safari 16.4+ support fetch metadata」（A一次・Safari搭載版） https://github.com/mdn/browser-compat-data/issues/19389
  - OWASP CheatSheetSeries #1803（A・CSRF防御にFetch Metadata追加） https://github.com/OWASP/CheatSheetSeries/issues/1803
  - 現物: loku-tuning-plugin/handoff-demo/app.mjs（collect 244-321／merge 323-／booking 429-435／ヘッダ読み 241・265／createServer 862-865＝3受け口とも Sec-Fetch-Site/Origin 未読）
- **対策案（“ブラウザ保証の来歴を鍵にする”＝api_secretのブラウザ版・採否/許可リスト値はDaiya/メイン・法的判断は見廻り・コードは触らない）**：
  - **(a) 3受け口（collect/booking/merge）で `req.headers['sec-fetch-site']` を読み、`same-origin`（＋設定した自サブドメインなら `same-site`）だけを“正規のブラウザ由来”と扱う**。Lokuは同一オリジン設計（P3/P5）ゆえ**正規客のPOSTは必ず `same-origin`**＝P35「collectを別サブへ移すな」の<u>もう一つの根拠</u>（別サブへ移すと最強値 `same-origin` を失い `same-site`/`cross-site` に落ちる）。
  - **(b) 補助として `Origin` 許可リスト**＝正規テナントのLPドメインを許可リスト化し、`Origin` が載っていなければ来歴不審へ（Sec-Fetch-Site非対応の極古ブラウザ救済のフォールバック照合）。
  - **(c) cross-site／来歴欠落（非ブラウザ・iOS16.4未満）はハードリジェクトせず、`suspect_bot` と同じく“来歴不審”隔離バケツへ回して件数を可視化**（Lokuの哲学＝GA4のように黙って消さず店主に見せる／P2隔離・P22死活監視と同じ「捨てずに数える」）。＝**iOS16.4未満の正規客を「攻撃」と断定しない天井の正直扱い**（欠落は“不審”であって“確定攻撃”ではない）。
  - **(d) booking（＝実測CVRの母数＝偽注入が最も致命的）から優先適用**。collect（滞在/視線）→ merge（結合）の順で広げる。
- **検証方法**：実機/ユニットE2E（メイン領分・1スタジオ目本番化時。P7〜P25の境界テストと同じ群で）。①`curl` で `Sec-Fetch-Site` 無し／`cross-site` の偽 `booking`／`collect` を送り、**来歴不審バケツに件数が出て実測CVRの分母/分子・因果入力に混ざらないか（負のテスト＝偽イベント注入）** ②ヘッダ欠落（iOS16.4未満相当）の正規客を**隔離のみに留め400で叩き落とさないか（正規客を殺さない）** ③正規の `same-origin` POSTが従来どおり200で通る後方互換 ④3受け口（collect/merge/booking）で来歴チェックが**P0離脱二段・P1単調増加マージ・P2 bot隔離・P20 allowlist・P21分母と二重に走らず冪等か** ⑤`Origin` 許可リストの追加/削除がテナント越境RLS・同意ゲートと矛盾しないか。
- **優先度**：**中〜高**——**booking の真正性（偽予約1件が実名台帳・因果1マスを直接動かす）**は、Lokuの最大の差別化（実名×確定的束ね）がそのまま最大の脆さ（偽1件で数字が動く）に反転する急所。実装は**ヘッダ2本を読むだけ＝数行で安価**。ただし現状は単一スタジオ本番前＝攻撃の顕在確率は低く、「安価に塞げる正しい守り」として中〜高（急ぎでないが後回しにする理由も無い）。**採否・優先度・許可リスト値・実装・QAはDaiya／メイン領分。コードは触っていない。**
- **非重複（新種判断の要）**：**P2＝挙動でbotを見抜く（是が非でも“botか人か”）／P20＝箱キーの書式・allowlist（ペイロードが整形式か）／P3・P5＝クライアント側の同一オリジン“保存”（匿名IDの寿命）**——いずれとも別レイヤー。**P26＝「そのPOSTは本当に自分のページのブラウザが出したのか（来歴/真正性）」＝トランスポート層の出所検証**で、**住宅IP＋偽装UA＋正規書式の人手スクリプト（P2の挙動/量でも P20の書式でも捕まらない相手）**を来歴（cross-site／欠落）で捕える直交の一手。GA4 MP が **api_secret（真正性）を bot filter（挙動）と別機構として制度化**していることが、機構が別物である証拠。P0〜P25 を grep し「来歴/真正性/Sec-Fetch/Origin検証」が既存種の主題に無いことを確認して新種P26（第33回 P23＝差分/合成の“既存4象限の外側”判断を継続適用）。
- **⚠️番人(qa-auditor)へ申し送り**：上の検証方法①〜⑤を境界テストに追加。特に**「curl偽イベントが来歴不審へ隔離され実測CVR/因果に混ざらない」負のテスト**と**「ヘッダ欠落の正規客を叩き落とさない」正のテスト**の両輪が要点（隔離＝捨てずに数える・正規客を殺さない、の両立）。
- **⚠️物見(intel-scout)へ申し送り**：サーバーサイドタグ（sGTM）の“本番データ基盤化”（監視/版管理/コスト統制/インシデント対応）・Meta CAPIの `event_id` dedup 標準化（重複排除率90%超が健全ライン）・first-partyリバースプロキシの“語彙回避”慣行（`e.yourdomain.com`＝analytics/tracking語を避ける）は計測技術の継続鉱脈。特に**「別サブプロキシ（広告ブロッカー回避）vs WebKitのCNAME/IP天井（P35＝7日失効）」の緊張**は業界動向として要監視＝Lokuの同一パス collect が結果的に三得（ブロッカー回避・cookie寿命・Sec-Fetch same-origin）。
- **⚠️見廻り(lp-mimawari)へ申し送り**：今回は**技術的真正性（誰が送ったか）**が主で法規制論点は薄い。`Origin` 許可リストに載せる正規テナントのドメイン管理は運用ルール（Daiya/メイン領分）。`Sec-Fetch-Site` はプライバシーでなくセキュリティ機構ゆえGDPR/個情法の直接射程外＝申し送り軽微。
- **位置づけ（テーマローテーション20手目＝第34/35回で連続“次点指名”された宿題「(a)ビート2の未踏サブ＝サーバーサイド計測／Measurement Protocol堅牢化・first-party proxy実装定石」の直行消化）**：第36回(ビート3/決断面の新しい面＝P11/reach_path追加観点)からローテーションし、ビート2の未踏サブへ。**決断面の新しい面(36)・CNAME/GPC(35)・AFP/fingerprint(32)・差分/プライバシー計測(33)・計測死活(31)には戻らず、reach_path(20/23/27/30)・交差フロンティア(P13〜P18)にも戻らない**。ビート2でも計測ツール新機能(31)/小セル(25)/イベント設計(28＝P20書式検証)/指標定義(18-19)/プライバシー計測(33)と別サブ＝**「サーバーサイド計測の真正性/来歴」は未踏サブ**。**新種P26は“受け口の来歴検証”＝P2(挙動)/P20(書式)/P3・P5(保存)と直交の新機構ゆえ新種**（seed-sprawl回避6連続を意図的に打ち切り・新機構確認の上での起種）。起源掘り＝Fetch Metadata（Sec-Fetch-*）の生（サーバーが“自ページ由来”と“悪意サイトが騙して出させた要求”を区別できずCSRF/XSSI/Spectreを許した→Referer/Originは剥がれ/偽装で不信頼・CSRFトークンは状態重→Spectre後の分離プリミティブとしてブラウザ保証の禁止ヘッダで2019登場＝Lokuのcollectが直面する「受け取った要求の出所をサーバーが知る必要」に仕様が既に回答）。

## 追加観点（2026-08-24・目付第38回巡回からの還流）

**前提**：以下は**新規P番号を起こさない**。ビート1（計測精度の敵）の外縁未踏サブ＝**バウンス（リダイレクト）追跡防御／ナビゲーショナル・トラッキング対策**（第35/36回で連続“次点指名”された宿題「(a)ビート1の未踏サブ＝ナビゲーショナル・トラッキング／webkit.org一次」の直行消化）。3ブラウザ（Safari/Firefox/Chrome）が“リダイレクトの通り道でしかないドメイン”の保存領域を全消去する防御を既定化したのを入口に、**Lokuは同一オリジン＋“関与で稼ぐ滞在”設計ゆえ二重に免疫**と現物grepで確認。**追記前に本ファイル全読＝P3/P5（同一オリジン保存＋起源クリックID非依存）・第35回P3/P5追加観点（CNAME/IPクローキングへの“別サブへ移すな”ガードレール）・P26（Sec-Fetch-Site来歴検証）のいずれとも“リダイレクト中継の分類/referrerホスト名の脆さ”は主題化されていないと確認**＝新機構（バウンス分類）だが到達面は既存P3/P5が持つ「同一オリジン/起源紐付け」ゆえ**新種を起こさず追加観点**（seed-sprawl回避7回連続・P0〜P26 grep＋全読済）。**コードは触っていない。**

### 【P3/P5 追加観点・第38回巡回（2026-08-24）／バウンス（リダイレクト）追跡防御への“同一オリジン＋関与”ガードレール＝クリック計測のリダイレクト中継ドメインをad→LP経路に挟まない／referrerホスト名を「起源の主役」にしない】新種P番号なし

- **現象（S一次＝3ブラウザが“通り道専用ドメイン”の保存を全消去）**：
  - **バウンス追跡（bounce/redirect tracking）**＝サードパーティcookieブロック＋ITPの回避策として、広告クリックが目的ページに着く前に**追跡業者ドメインを一瞬だけトップレベルで経由（bounce）させ、そこでファーストパーティcookieを読み書きして横流し**する手口（＝「サードパーティcookieを置くのと意味的に等価」と仕様が明言）。CNAMEクローキング（第35回＝DNS偽装で一人称のふり）とは**別経路の延命策**＝こちらは**リダイレクト中継**という時間軸の抜け道。
  - **WebKit（S一次）**＝あるドメインが三者コンテンツ提供者として一度も使われず純粋にナビゲーションのリダイレクトで追跡している「ファーストパーティ・バウンス追跡者」を検出し、**トップフレームのリダイレクト回数で分類**。分類ドメインが直近（ブラウザ利用の）**30日**ファーストパーティ操作もStorage Access付与も受けていなければ**全ウェブサイトデータを削除**。
  - **Chrome（Privacy Sandbox・S一次）**＝三者cookieブロック設定者向けに既定ローンチ済。**ステートフル・バウンス**（中継中に状態＝cookie/localStorage/IndexedDB等へアクセス）を内部フラグし、直近**45日**にユーザー操作が無ければ定期削除。さらに**ステートレス・バウンス**（cookieアクセス不問＝**HTTPキャッシュ**を保存手段に使う抜け道）も塞ぐよう仕様進化。
  - **Firefox（S一次）**＝Bounce Tracking Protection を**FF133**搭載（ETP Strict）、**FF145で中継ページのキャッシュアクセスも排除**しステートレス対応。Standardは既知リスト（Disconnect.me）依存で新種取りこぼし、Strictは挙動ベース分類＋定期purge。
  - **判定原理（＝免疫の根拠）**＝防御が“正規の目的地”を守る信号は**「ユーザーがそのサイトに実際に関与したか＝前面表示の時間・操作・関与量」**（仕様explainer）。SSO/決済/正規LPが消されないのはこの関与信号ゆえ。
- **現物確認（目付がgrep・過剰批判せず“既に堅い部分”を切り分け・21回超連続）＝Lokuは二重に免疫＝当たり**：
  - **(あ) 同一オリジン＝中継ドメインを持たない**：`FLUSH_ENDPOINT='/api/attn/collect'`（index.html 464行）＝同一オリジン相対パス。ad→LP経路に「クリックを一度受けて飛ばす計測用リダイレクト中継」を挟んでいない＝**そもそも“通り道専用ドメイン”を作っていない**（P3/P5・第35回で確定済のCNAME/IP免疫の“リダイレクト版”）。
  - **(い) 関与で滞在を稼ぐ＝防御が“正規”と認める信号そのものを持つ**：LPは `active_sec`（滞在秒）・最大スクロール（P6）・箱の関与（box_engagement）を測る＝**ブラウザが“通り道でなく本物の目的地”と判定する材料（前面時間・操作・関与）をLoku自身が商品として稼いでいる**。＝バウンス分類に構造的に引っかからない＝**Lokuの匿名ID保存（同一オリジンlocalStorage）はバウンス防御で消されない**。
  - **(う) referrerは補助でしかない**：現物の流入分類 `referrerHost()`（handoff-demo/app.mjs 249行）は `document.referrer` のホスト名で「参照流入/自然検索/直接」を割り（249-252行）、`sess.referrer` は**先着ワンショット**で保存（412行・2048字上限）。だがバウンス防御で中継が消え＋既定referrerポリシーが2020年以降狭まり続ける潮流ゆえ、**referrerホスト名は“起源の主役”に据えるには脆い**（起源の主役は既にP5＝クリックID非依存が受け持つ）。
- **根拠URL（S一次・egress遮断のため一部 allowed_domains 検索/GitHub explainer でS確認）**：
  - WebKit「Tracking Prevention in WebKit」（S一次・redirect/bounce分類＋30日操作床で全データ削除） https://webkit.org/tracking-prevention/
  - WebKit「Intelligent Tracking Prevention 2.0」（S一次・first-party bounce tracker検出の初出） https://webkit.org/blog/8311/intelligent-tracking-prevention-2-0/
  - Chrome Privacy Sandbox「Bounce tracking mitigations」（S一次・ステートフル+ステートレス・45日操作床・三者cookieブロック設定者へ既定） https://privacysandbox.google.com/protections/bounce-tracking-mitigations
  - Firefox Source Docs「Bounce Tracking Protection」（S一次・FF133搭載・ETP Strict・挙動分類+定期purge） https://firefox-source-docs.mozilla.org/toolkit/components/antitracking/anti-tracking/bounce-tracking-protection/index.html
  - MDN「Redirect tracking protection」（S一次・redirect tracking=bounce trackingの解説） https://developer.mozilla.org/en-US/docs/Web/Privacy/Guides/Redirect_tracking_protection
  - privacycg「nav-tracking-mitigations／bounce-tracking-mitigations explainer」（A・標準化仕様＝“関与/操作/前面時間が正規判定信号”“中継ドメインの保存を削除”） https://github.com/privacycg/nav-tracking-mitigations/blob/main/explainers/bounce-tracking-mitigations.md
  - 現物: loku-tuning-plugin/index.html 464行（`/api/attn/collect` 同一オリジン相対）・handoff-demo/app.mjs 249-252行（`referrerHost()`）・412行（`sess.referrer` 先着ワンショット保存）
- **対策案（既存P3/P5の設計はそのまま、ガードレール注記を足すだけ＝新種を起こさない・採否/実装はDaiya/メイン・コードは触らない）**：
  - **(a) 不可侵ラインを「別サブドメイン/別IPへ移すな（第35回）」に<u>「リダイレクト中継も挟むな」</u>を1行追加**：クリック計測や短縮URLのために**`go.店ドメイン` 等でクリックを一度受けてLPへ飛ばす中継**を ad→LP 経路に挟むと、その中継が Safari/Firefox/Chrome で“通り道専用”に分類され保存領域（cookie/キャッシュ）が7日〜45日で消える＝**中継に預けた紐付けが匿名IDより早く崩れ、広告経由が“direct/自然検索”に化ける**。同一オリジン直行＋LPで関与を稼ぐ現状が、CNAME防御にもバウンス防御にも同時免疫。
  - **(b) `referrerHost()`（app.mjs 249行）は referrer 欠落/中継疑いを `unknown` として立て“direct（自分で来た客）”に丸めない**：現状249-252行は referrer 空だと `entry_query` 有無で `organic_search`/（暗黙の）direct へ流れる。**referrer 欠落を「自分で来た＝direct」と確定させると、広告経由の客が自然流入に化け、店主のチャネル内訳と広告ROIが静かに過小評価**される。→ referrer 欠落は `unknown`（＝“取れなかった”を正直に立てる）とし、起源の確定は P5（クリックID非依存＝UTM/entry_query/後の名乗り）に委ねる。「取れなかった」と「直接来た」を取り違えない分母ガード（第29回P21・第34回“欠測≠ゼロ”と同思想）。
- **検証方法**：ユニット/回帰E2E（メイン/番人領分・P7〜P26の境界テストと同じ群で）。①**ad→LP経路にリダイレクト中継を挟む改修**が提案された時、Safari/iOSで中継依存の紐付けが匿名IDより早く（数日〜45日で）切れないか回帰（＝同一オリジン直行・中継なしを固定）②**referrer が空/中継名の来訪**を `referrerHost()` が `direct` に丸めず `unknown` として立てるか（負のテスト＝広告経由を自然流入に化けさせない）③同一オリジン直行のまま P5 起源紐付け（UTM/名乗り後）が後方互換で効くか④referrer先着ワンショット（412行）の挙動と非衝突か。
- **優先度**：**低〜中**——**現状は二重免疫の確認＝低**（今すぐ直す穴ではない）。**将来の“良かれと思った改修（クリック計測リダイレクト中継の挿入）”を防ぐガードレール＋referrer欠落を direct に丸めない分母ガードとして中**。実装・QA・採否はDaiya／メイン領分。**コードは触っていない。**
- **非重複（新種判断の要）**：**新種P番号なし**。P3（匿名IDの7日寿命＝同一オリジン保存）/P5（クリックID非依存の起源紐付け）の**機構はそのまま、外縁防御（バウンス/リダイレクト追跡分類）が“同一オリジンを崩すな＋中継を挟むな＋referrerに賭けるな”を裏書きする注記を足すだけ**。P0〜P26 を grep＋全読し、「バウンス/リダイレクト中継の分類」「referrerホスト名の脆さ」が既存種の機構に無いことを確認。**第35回（CNAME/IPクローキング＝DNS偽装の“別サブへ移すな”）の<u>リダイレクト版（時間軸の中継を挟むな）</u>＝同じP3/P5家族の兄弟観点で非重複**（CNAME＝空間的なホスト偽装／バウンス＝時間的な中継経由＝別経路・同結論）。第37回P26（Sec-Fetch-Site＝来歴/真正性）とも別レイヤー（あれは“誰が送ったPOSTか”、今回は“どの経路で来た来訪か＝保存が消える中継に頼るな”）。
- **⚠️番人(qa-auditor)へ申し送り**：負のテスト2点＝①**ad→LP経路にリダイレクト中継**を挟む改修が出た時、Safari/iOSで中継依存の紐付けが匿名IDより早く切れないか回帰（同一オリジン直行を固定＝第35回「同一オリジンを崩さない」テスト群に足す）②**referrer が空/中継名の来訪**を `referrerHost()` が「direct」に丸めず `unknown` として立てるか（広告経由を自然流入に化けさせない分母ガード）。
- **⚠️物見(intel-scout)へ申し送り**：ブラウザ追跡防御の外縁が“名指しリスト→挙動ベース分類”へ収束（バウンス防御＝WebKit/Chrome/Firefox-Strict／第32回AFPと同じ「名指し→挙動」転換）。CNAME(第35)→バウンス(第38)と“計測を延命する裏道”が空間（DNS偽装）→時間（リダイレクト中継）で順に潰され、潮流は一貫して「回避策でなく素の設計＝同一オリジン＋関与計測」。referrerは業界全体で“消えつつある信号”（既定ポリシーが2020以降狭まり続け・サーバーサイド/first-party回帰）＝継続鉱脈。
- **位置づけ（テーマローテーション21手目＝第35/36回で連続“次点指名”された宿題「(a)ビート1の未踏サブ＝ナビゲーショナル・トラッキング（webkit.org一次）」の直行消化）**：第37回(ビート2/サーバーサイド計測=P26)からローテーションし、ビート1の外縁未踏サブへ。**サーバーサイド計測/真正性(37)・決断面の新しい面(36)・CNAME/GPC(35)・AFP/fingerprint(32)・差分/プライバシー計測(33)・計測死活(31)には戻らず、reach_path(20/23/27/30)・交差フロンティア(P13〜P18)にも戻らない**。ビート1でもAFP(32)/CNAME/GPC(35)/consent(29)/タイマー(26)/bot(22)/beacon(18-19)/広告ブロッカー(24)/真正性(37)以外の“別サブ厳守”を満たす（バウンス/リダイレクト追跡＝未踏サブ）。**Lokuは同一オリジン＋関与計測で二重に免疫ゆえ新種P番号は起こさずP3/P5への追加観点（seed-sprawl回避7回連続・P0〜P26 grep＋全読済）。** 起源掘り＝“関与＝正統性”という判定原理（バウンス防御はリダイレクト自体でなく「状態を触りながら中継し・ユーザー無関与」を悪と絞り、逆に“前面時間・操作・関与”があれば正規の目的地/IdPと推定して保存を守る＝物差しを「保存したか」から「人が本当に関わったか」へ移した2019〜2024の転換＝Lokuが関与を一級で測ることが計測精度と“ブラウザ防御からの免疫”を同時に生む）。


## 追加の種（2026-08-25・目付第39回巡回からの還流）

**前提**：以下は実装照合表（P0-P3済）・P5・P3補遺(AFP)・P6〜P23・P25・P26・各追加観点とは**重複しない新規種P27**。テーマは第38回で連続“最有力”に名指しされたビート2の未踏サブ＝**データ保持期間／ロールアップ（生イベントは短く・集計は長く）**。現物 `purgeExpired`（handoff-demo/app.mjs 75-91行）は保持期間切れの生データを**まるごと削除**するが、消す前に“計測の形”を畳んで残すロールアップが一切無い＝**新機構（集計ロールアップの生存＋趨勢クエリの二段読み）**。**追記前に本ファイル全読（P0〜P26 grep＋全読）**し、P22（死活監視＝計測が止まっていないか）・P23（差分/合成耐性＝出力の再識別）・P20（書式/allowlist）・P1（単調増加マージ＝いつ数えるか）のいずれとも「保持期間切れで生を消す時に集計を残すか」は主題化されていないと確認＝新機構ゆえ新種P27（第37回P26・第33回P23と同じ“新機構の時だけ起種”判断＝seed-sprawl回避7連続を意図的に打ち切り）。**コードは触っていない。**

### 【P27・新規種／ビート2 データ保持期間・ロールアップ】保持期間purgeで生の計測データを消す“前に”、個人IDを持たない期間ロールアップ（面×ティア×再訪バケツ別の来訪数/予約数/箱別平均attention）へ畳んでから消し、趨勢クエリは「生が残る期間＝生／purge済み期間＝ロールアップ」の二段読みにする

- **現象（現物 grep＝“生を消すと計測の形が二度と戻らない”穴）**：
  - **purge は生をまるごと消す**：`purgeExpired(store, cutoff)`（app.mjs 75-91行）は `last_seen_at < cutoff` の **sessions／box_stats／identity／tag_fires をカスケード削除**（82-89行）。生き残るのは**付与済み friend_tags のみ**（73-74行のコメント＝「生の計測データのみ消去。友だち単位の完全削除は forget 側の責務」）。`POST /api/attn/purge`（904-914行）は `retention_days` 既定=**730日（24ヶ月・schema.sql準拠**・903行コメント）で cron 定期実行想定。
  - **効果台帳・順路は全て“生から query 時計算”**：`cause-outcomes`（1014-1031行＝因果コード別の予約率）・`change-outcomes`（1035-1053行＝baseline/treatment の visitors/booked＋delta）・per-人 `journey`・`diagnose` は**いずれも store.sessions／tag_fires／box_stats／bookings を毎回走査して集計**（例：1025行 `store.bookings.has(fid)`／1045行 `store.sessions.get(anon)`）。＝**生が purge で消えた期間は、これら台帳を二度と再計算できない**。
  - **生き残る集計に“時間軸”が無い**：`store` の Map は sessions／box_stats／identity／friend_tags／report_subscriptions／privacy_policy_urls（49-63行）＝**期間別の集計を貯める rollup 表が存在しない**。purge を越えて残る friend_tags（現在のタグ集合）・bookings（friend_id の裸のSet）は**どちらも時系列を持たない**。→ 保持期間（既定730日）を過ぎると、店主が見たい「今季 vs 2年前の来訪・予約の趨勢」「古い施策の因果答え合わせ」の**土台（計測の形）がロールアップ無しで丸ごと消え、復元不能**。
- **根拠URL（業界は“生は短く・集計は長く”を標準化＝S一次＋A）**：
  - **GA4（S一次）＝生と集計を別保持**：event-level／user-level の生データは既定2ヶ月・上限14ヶ月（GA4 360で最大50ヶ月）だが、**standard（集計）レポートは data retention 設定に関わらず独立して保持＝集計は実質恒久**。「retention 設定は explorations／funnel（生の探索）のみに効き、標準集計レポートには効かない」を公式明言。 https://support.google.com/analytics/answer/7667196 （egress遮断のため allowed_domains 検索でS内容確認）
  - **PostHog AI Observability（A）＝取込時にイベントを2コピーに分割**：full copy →`ai_events`表（**30日で削除**）／trimmed copy（model／provider／token数／cost／latency／trace ID＝**メタデータ**）→`events`表（**保持**）。「30日超の trace は残るが generations の input/output 中身は空」＝**“重い生”は短命・“集計に効くメタ”は長命**の実装形。長期に生を残したい者は自前ストレージへ batch export。 https://posthog.com/docs/ai-observability/data-retention （同上 allowed_domains 検索でA確認）
  - **業界定石（B）＝「生イベントは短く・ロールアップは長く」**：13〜25ヶ月の生データでほぼ全ユースケースは足り、**趨勢の線が要るなら集計ロールアップを長期保持**（集計はリスクが低い＝privacyもコストも軽い）。hot→cold の月次スクリプトで生をサマリ表へ畳んでからアーカイブ。 https://swetrix.com/blog/data-retention-policy-best-practices
  - **現物**: handoff-demo/app.mjs 75-91行（`purgeExpired` カスケード削除）・904-914行（`/api/attn/purge` retention_days=730）・1014-1031行（cause-outcomes）・1035-1053行（change-outcomes）・49-63行（store Map一覧＝rollup表なし）
- **対策案（コードは触らない・採否/実装はDaiya/メイン領分）**：
  - **(a) purge の“直前”に、消す期間の生を de-identified な期間ロールアップへ畳んでから消す**：`store.rollups`（新Map・**anon_id／friend_id を一切持たない**）に、`{ 期間(週 or 月) × tenant × page × 因果コード × surface(P11) × tier(P10) × visit_countバケツ(P15) }` を鍵に `{ 来訪数・予約数・箱別平均attention・タグ発火数 }` を集計して積む。`purgeExpired` は畳み終えた後にだけ生を消す（＝GA4の「集計は独立保持」／PostHogの「取込時2分割」のLoku版）。
  - **(b) 趨勢クエリを二段読みにする**：cause-outcomes／change-outcomes／journey の**期間比較・年次趨勢**は「生が残る期間＝従来どおり生から精密計算／purge済み期間＝rollup から粗く」の二段で継ぎ、**生が消えても年次比較が途切れない**ようにする。粒度の段差（生＝人単位で drill-down 可／rollup＝畳んだ軸のみ）は店主レポに正直に注記。
  - **(c) ロールアップは個人IDを持たない＝生より長く（または恒久）保持**：rollup は匿名集計ゆえ保持期間を生（730日）より長く取れる＝**生を短くしても趨勢は守れる**（privacyとコストの二得）。生の retention_days はむしろ**短縮の余地**（保持期間の最小化＝安全管理措置）。
- **正直な天井（ClickHouse の逆張りが根拠＝ロールアップは万能でない）**：ClickHouse は観測可能性で**「サンプリングもロールアップも短期保持も、AI/エージェント的な事後調査には有害＝full-fidelity で全部残せ」**と主張（retention・sampling・rollups を“3人の悪役”と呼ぶ）。＝**ロールアップは“畳んだ軸でしか後から切れない”**（生を捨てた後で「別の切り口」に drill-down はできない）。ゆえに **(i) どの軸（surface/tier/visit_count/cause）を rollup に残すかは設計判断＝畳む前に決め打ちが要る (ii) full-fidelity が要る調査は生の保持期間内でしか効かない**、を天井として明記。「安く長く残す集計」と「高く短く残す生」は役割が違う＝**両方を持つ**のが解（GA4/PostHogが実装しているのはまさに両建て）。 https://clickhouse.com/blog/three-villains-agentic-observability （egress遮断＝allowed_domains 検索で内容確認）
- **検証方法**：ユニット/回帰E2E（メイン領分・1スタジオ目本番化時＝生が最も痩せる小母数本番。P7〜P26の境界テストと同じ群で）。①`retention_days` を短く設定して purge した後、cause-outcomes／change-outcomes の**趨勢**が rollup 経由で連続して見えるか（生が消えても年次比較・古い施策の答え合わせが壊れないか）②rollup が **anon_id／friend_id を持たず**期間×軸の集計だけか（負のテスト＝rollup から個人の予約有無が復元できないか）③生が残る期間は従来どおり生から精密計算し二重計上しないか（後方互換）④friend_tags／bookings の現行 purge 挙動と冪等か⑤rollup にも **P25小セル床・P23差分床**が効くか（恒久 rollup は時間差差分の的が増える＝下記非重複）。
- **優先度**：**P27（中）**——「実名×視線×因果」の**因果の答え合わせを“時間を超えて”成立させる**土台。生を短く畳めば privacy（保持期間の最小化）にも同時に効く二得。ただし主戦場は低volume（美容/スタジオ×ローカル）＝storage逼迫は当面小＝緊急度は中。実名結合が恒久アンカーゆえ rollup 軸の後埋めは軽い。**法的可否（集計が真に匿名化され保存期間管理の対象外か・APPIの保存期間/安全管理措置）は見廻り領分**。判断はDaiya。
- **非重複（新種判断の要）**：**新種P27**（P24欠番のまま・P26の次）。P22（死活監視＝“計測が止まっていないか”というメタ層）とは別＝P27は“生を消した後に趨勢が残るか”という**保持期間の層**。P23（差分/合成耐性＝**恒久集計を時間差で引く再識別**）とは**相互作用**する＝**rollup を恒久で残すほど P23差分攻撃・P25小セルの的が時間方向に増える**ため、rollup には P25最小セル床＋P23差分床を必ず適用（＝P23/P25の“出力保護”を rollup にも継承）＝直交だが連結。P1（単調増加マージ＝1バッチ内の“いつ数えるか”）とも別＝P27は“いつ**消すか**と消す前に何を残すか”。P20（書式/allowlist＝入口）とも層が違う。**ClickHouse の「full-fidelity で残せ」とは目的が違う**（あちらはAIの事後調査／こちらは低volume店舗の privacy＋コスト＋趨勢＝両建てが解）。
- **⚠️見廻り(lp-mimawari)へ申し送り**：**保持期間の最小化と“集計は匿名化されれば保存期間管理の対象外か”はプライバシー/法規制の中核論点**＝APPIの安全管理措置・保存期間の管理、GDPRのstorage-limitation原則（個人データは必要期間を超えて保持しない／匿名化・集計データは原則対象外）。**「rollup が“個人を再識別できない匿名集計”に当たるか（＝生より長く/恒久に持ってよいか）」の法的判断は見廻り領分**。目付は機構（rollupは anon_id/friend_id を持たない期間集計・P23/P25床を継承）まで。第25回小セル×k-匿名・第33回P23差分プライバシーに続く“計測×法規制”の領分割り。
- **⚠️物見(intel-scout)へ申し送り**：業界は**warehouse-native CDP／Reverse ETL／Databricks CustomerLake（2026-06・lakehouse内蔵のAgentic CDP）**で「生は governed warehouse に置き、活性化は reverse ETL で押し出す zero-copy」へ移行＝**保持と集計を“計測ツール”から“データ基盤”へ寄せる**潮流。コストは rows×connectors×sync頻度×tools で非線形＝Lokuの主戦場（低volume）では過剰＝当面は現物の単一store＋rollupで足りる、を正直な天井として記録。retention/sampling/rollupの三択（ClickHouseの“3人の悪役”）は継続鉱脈。
- **位置づけ（テーマローテーション22手目＝第38回で連続“最有力”に名指しされた宿題「(a)ビート2の未踏サブ＝リアルタイム/ストリーミング計測の堅牢化・データ保持期間/サンプリング定石・warehouse-native計測(CDP/Reverse ETL)」の直行消化）**：第38回(ビート1/バウンス防御)からローテーションし、ビート2の未踏サブへ。**バウンス防御(38)・サーバーサイド真正性(37)・決断面の新しい面(36)・CNAME/GPC(35)・AFP(32)・差分/プライバシー計測(33)・計測死活(31)には戻らず、reach_path(20/23/27/30)・交差フロンティア(P13〜P18)にも戻らない**。ビート2でも計測ツール新機能/死活(31=P22)・小セル(25=P25)・イベント設計(28=P20)・指標定義(18-19)・プライバシー計測(33=P23)・サーバーサイド真正性(37=P26)と別サブ＝**「データ保持期間/ロールアップ」は未踏サブ**。**生イベントは短く・集計ロールアップは長く**という業界標準（GA4の生14ヶ月上限×集計恒久／PostHogの取込時2分割）を物差しに、現物 purge が“畳まず消す”穴に当たった＝新機構ゆえ新種P27。起源掘り＝OLAP/pre-aggregation（サマリ表/materialized view）の生（Express 1970→Essbase 1992→Codd 1993→materialized view→ClickHouse merge-tree/BigQuery/Snowflakeの insert-time rollup）＝**5次元×100メンバー=100億セルの“粒度の組合せ爆発”ゆえ、全粒度を永久に持つのは不可能→「よく効く軸だけ先に集計して残し、生は捨てる」pre-aggregationが必然として生まれた**＝Lokuの purge が直面する「生は重い・でも趨勢は要る」の緊張に、データ基盤史が半世紀前から答えていた。

---

## 追加観点（2026-08-26・目付第40回巡回からの還流）

**前提**：以下は**新規P番号を起こさない**。ビート3（決断面の移動）単軸で「決断面の“新しい面”＝発見面の内側化」を拾い、既存の **P11（決断面surface＝2026-07-25）** ／ **reach_path 追加観点 第2弾（ai_answer/AI予約代行）・第3弾（ig_dm）・第4弾（RwG/Google AI予約）・第5弾（tiktok＋Ask Maps日本到達）** への**追加観点（第6弾）**に留める。P11のsurface語彙と reach_path の器は既にあり、今回は**新しい発見面（Instagram Map）の reach_path 値（`ig_map`）を先回りで持てる語彙を足すだけ**＝新機構でない。第39回名指し宿題「(2)(a) ビート3の未踏サブが最有力（reach_path(20/23/27/30)でない別サブ・GBP/IGの直近未踏UI変化があれば）」を直行消化。**追記前に本ファイル全読＝reach_path 各弾（ai_answer/ig_dm/RwG/tiktok/miniapp_tab）に“地図発見面（Instagram Map）”の値が無いこと、`ig_dm`（DM会話面）と `ig_map`（地図発見面）は別の面であることを確認（P0〜P27 grep＋全読済）。コードは触っていない。** 採否・実装・QA・優先度はDaiya／メイン領分、法的/外部連携の同意は見廻り領分。

### 【P11＋P5 reach_path 追加観点 第6弾・第40回巡回（2026-08-26）／決断面の内側化が“地図の発見面（Instagram Map）”へ＝店ピン内の Call/Book CTA で予約が完結する面を reach_path=`ig_map` で正直に扱い、"地図→LP=測れる／地図内CTA完結=天井"＋"掲載漏れ=母数縮小"の二重の穴を明示】新種P番号なし

- **現象（ビート3・S＝Map存在／B→traced＝店側CTA・カテゴリ層）**：
  - **(S・Meta公式)** **Instagram Map** が Meta公式で全世界展開中（2026-08-06 米国発表／2025-10 インド展開＝製品改善）。設置場所は**DM受信箱の上部**・完全オプトイン。地図は**Apple Maps基盤**でカテゴリ絞り込みに**restaurants／cafes／beauty salons（美容室）**を持つ＝**主戦場（美容/スタジオ）ど真ん中の“ビジュアル発見面”**。
  - **(B→traced・独立多数一致／Meta公式一次は未捕捉)** ビジネス/クリエイターアカウントの**場所ピンに連絡ボタン（Call/Text/Email/Directions）＋アクションボタン（Book Now／Reserve／Order）**が出せる＝**地図の中から直接、電話・予約に飛べる**＝“LPの看板の前を通らずに予約が終わる面”。
  - **(鮮度の正直＝白)** 「地図で店を発見する検索面」は元は 2022 年の searchable map が起点で、2025 の友だち位置共有 Instagram Map（S）と 2025〜2026 の店側CTA強化（B→traced）が重なった**多層物＝2026新発明ではない**。ゆえに **Map存在=S／店側CTA層=B→traced** を分離採用し、**主戦場（美容/スタジオ×日本ローカル）の実来訪/実予約比率は未取得＝watchlist隔離**（第36回 TikTok GO と同じ扱い方）。
- **現物確認（目付がgrep・過剰批判はしない・現物読みで“既に堅い部分”を切り分け）**：(1) `POST /api/attn/booking`（app.mjs 429-435行）は `{friend_id}` のみで `store.bookings.add`＝**“どの面で決めたか”を持たない**のは P11 既特定。(2) reach_path enum（第2〜5弾＝lp/richmenu/miniapp_tab/ai_answer/ig_dm/RwG/tiktok/unknown）に**地図発見面（Instagram Map）の値が無い**＝新しい発見面の取りこぼし。(3) `ig_dm`（DM会話面＝第3弾）と `ig_map`（地図発見面＝今回）は**同じInstagramでも別の面**＝流用でなく別値。(4) ⚠️既存 `surface`（app.mjs 478-493行＝product-events/product-funnel＝自己改善画面ステップ・別名前空間・P14で確認済）とは無関係＝流用しない。
- **根拠URL（S＝Map存在／B→traced＝店側CTA層／現物＝目付grep）**：
  - Meta公式（S・本体egress遮断＝検索経由でMeta公式framing確認）: about.fb.com「Now in India, Instagram rolls out Map feature」(2025-10) https://about.fb.com/news/2025/10/now-in-india-instagram-rolls-out-map-feature-to-help-people-connect-with-friends/ ／ Instagram公式(Meta) Map発表(2025-08-06)
  - 店側CTA・カテゴリ層（B→traced・独立多数一致）: Social Media Today「Instagram Adds New Business Search Tools Within IG Maps」 https://www.socialmediatoday.com/news/instagram-adds-new-business-search-tools-within-ig-maps/627635/ ／ BrightLocal「Instagram immersive map」 https://www.brightlocal.com/blog/instagram-immersive-map/ ／ 日本＝Instagramラボ「地図検索機能」 https://www.sharecoto.co.jp/instagramlab/map-search-function
  - 現物: handoff-demo/app.mjs（booking 429-435行・surface enumはP11対策案(a)・reach_path第4/5弾は本ノート763/958行）
- **対策案（コード無変更・設計材料・採否と優先度はDaiya/メイン・法的/外部連携の同意は見廻り）**：
  - **(a) reach_path enum に `ig_map`（Instagram Map の地図発見面）を任意値で追加できる語彙を先回りで持つ**：reach_pathなし＝従来件数集計＝**後方互換**。P10 tier/P11 surface と同じMap器に相乗り＝実装は軽い（名札1個）。`ig_dm`（会話面）とは別値で持つ。
  - **(b) "地図→LP=測れる／地図内CTA完結=レコードが存在しない天井"の乖離注記を維持**（第23回 ai_answer・第36回 tiktok の“まだら計測”規律を横展開）：地図内 Book CTA で予約が終わった客は**LP来訪0**＝推測で埋めず `unknown`／「地図内完結（測れない天井）」と表示。
  - **(c) “掲載漏れ=母数縮小”の入口天井を注記**：店が位置情報・CTAを設定していないと地図に出ず**LP到達の母数そのものが縮む**（AIローカルパック掲載漏れ・第23回上段と同型の“入口が細る”穴）＝「集客が減った」でなく「発見面に載っていない」と切り分ける材料を店主レポに持てるよう先回り。
- **検証方法**：実機/ユニットE2E（メイン領分・1スタジオ目本番化時・P7〜P27の境界テストと同群・reach_path各弾のテスト群に足す）。①`reach_path=ig_map` の予約が面別台帳（P11/P17）で取れ unknown に落ちないか ②reach_pathなし既存bookingが後方互換で従来件数集計に一致するか ③地図内完結で「LP来訪0で予約だけ動く」期間を「異常」でなく「地図内完結（測れない天井）」と表示できるか（負のテスト＝正常な乖離を誤アラートしない）④product-funnelの `surface`（別名前空間）と非混線・`ig_dm` と別値で共存。
- **優先度**：**中**——Instagram Map の店側CTA層はB→traced（Meta公式一次は未捕捉）だが、**カテゴリに beauty salons を名指しで持つ＝主戦場ど真ん中**で「LP非経由の予約完結」と「掲載漏れ＝母数縮小」の二重天井が現実味。データ破損防御でなく“決断面がどこに移っても測る”定義の維持＋構造的天井の正直な明示。実装・QA・採否・優先度はメイン領分／Daiya。外部API/電話計測突合の同意設計は見廻り。
- **非重複**：**新種P番号なし**。P11（決断面surface）/reach_path第2弾(ai_answer)/第3弾(ig_dm)/第4弾(RwG)/第5弾(tiktok)の**語彙・器はそのまま、新しい発見面(ig_map)の値を先回りで足すだけ**。P0〜P27 grep＋全読済＝Instagram Map は既存機構（reach_path名札・面の内側化天井）の**信号源拡張**ゆえ新種を起こさない（第28回獲得「新機構なら新種／既存機構の拡張は追加観点」＝seed-sprawl回避を継続：36=P11/reach_path第5弾追加／37=新種P26／38=P3/P5追加／39=新種P27／40=P11/reach_path第6弾追加）。`ig_dm`(会話面)と `ig_map`(地図発見面)は別値＝二重定義でない。
- **⚠️見廻り(lp-mimawari)へ申し送り**：Instagram地図の店ピン内「Book Now/予約」CTA・Meta Business AgentのDM内予約（2026-06-03全世界提供・InstagramDM/WhatsApp/Messengerで予約取り/見込み客選別）＝**プラットフォーム内で予約が完結する面が“美容/スタジオ×日本”に届き始めた**。「地図内・DM内予約でもLP上の予約導線・特商法/景表法の表示射程は変わるか」「AIが本人に代わって予約する面の本人同意・なりすまし」＋外部突合（IG/Meta予約API・電話計測）の同意設計は法規制判断＝見廻り領分（第36回“決断面の内側化×法規制”申し送りの継続）。
- **⚠️番人(qa-auditor)へ申し送り**：reach_path enum に `ig_map` を足しても ①reach_pathなし既存bookingが従来件数集計に一致（後方互換）②面別台帳で `ig_map` が unknown に落ちず取れる ③「LP来訪0で予約だけ動く」乖離を“正常な地図内完結（測れない天井）”と表示し誤アラートしない（負のテスト）④`ig_dm`(会話面)と別値で共存＝二重定義でない——の4点をテストで固定。
- **⚠️物見(intel-scout)へ申し送り**：決断面の内側化が2026夏に「発見（IG Map/フィード）→会話（Threads/IG DM）→取引（Meta Business Agent／Book CTA）」で一本化しつつある。地図（IG Map）・AI DM（Business Agent・2026-06-03全世界）・短尺動画（TikTok GO）が同方向＝“発見の場を持つ者が取引を内側へ囲い込む”潮流の続報。Threads も Web版DM(2026-05)・Meta AI DM全世界(2026-07-27)・週3.5億通で会話面が厚みを増す。
- **位置づけ（テーマローテーション23手目＝第39回名指し宿題「(2)(a) ビート3の未踏サブが最有力＝GBP/IGの直近未踏UI変化があれば」の直行消化）**：第39回(ビート2/保持期間・ロールアップ=新種P27)からローテーションし、ビート3の決断面へ。**決断面/可視性(34)・reach_path分類(20/23/27/30)の“再耕作”でなく「新しい発見面（Instagram Map＝地図の店ピン内CTA）」という直交サブ**（第36回 tiktok＝短尺動画／今回 ig_map＝地図発見面＝別の新カテゴリ面）。保持期間/ロールアップ(39)・バウンス防御(38)・サーバーサイド真正性(37)・CNAME/GPC(35)・AFP(32)・差分/プライバシー計測(33)には戻らず、交差フロンティア(P13〜P18)にも戻らない。起源掘り＝Foursquareチェックイン(2009・SXSW)＝“場所という社会的モノ”の発明＝Instagram Mapの地図発見面の直系の起源＝reach_path語彙を先回りで拡げる(ig_map)判断の背骨（第36回 OpenTable→RwG→TikTok GO の“ループを閉じる”系譜の、発見側の起源）。

---

## 【2026-08-27・第41回巡回＝ビート1「計測精度の敵」単軸＝Safari以外の“プライバシー・ブラウザ”＝Braveファーブリング/Firefox Total Cookie Protectionへの免疫確認＋守るべきガード2点】＝新種P番号なし・P3/P5への追加観点（目付還流・コード無変更）

**前提**：以下は**新種P番号を起こさない＝既存 P3（anon_idは7日で失効しうる揮発ID前提・ITP対策）／P5（広告→LP起源・同一オリジン設計）への“追加観点”**。テーマは「ビート1＝計測精度の敵の“未踏サブ”＝Safari以外ブラウザの計測影響＝Brave farbling／Firefox Total Cookie Protection」（第34/40回で連続“次点指名”の宿題「(a)ビート1の未踏サブ＝Safari以外・farbling＝当面手薄」の直行消化）。**追記前に本ファイル全読＝P0〜P27（P24欠番）を grep し、farbling／TCP（状態分割）が既存種の機構に無いことを確認**。現物照合＝index.html 指紋API全走査で該当0件・456行 anon_id=Math.random・464行 FLUSH_ENDPOINT 同一オリジン相対＝**Lokuは既に免疫ゆえ新種でなくP3/P5への注記に留める**（第35回CNAME/GPC・第38回バウンスと同じ「免疫確認」パターンの3例目）。**コードは触っていない。** 採否・実装・QAはDaiya／メイン領分。

- **現象①（S一次＝Brave farbling）**：ファーブリング＝Braveが指紋採取に使われるAPIの出力を**人に気づかれない程度にズラす**防御。対象＝**canvas・WebGL・Web音声・plugins・UA・enumerateDevices・hardwareConcurrency**。値は**「セッション×eTLD+1（サイト単位）」ごとの決定的な種**で生成＝同じサイトは同一セッション中は同じ値／別サイトは別値／次セッションは別値（＝横断・縦断の紐付けだけを切り、機能は壊さない）。2026-08-13 v1.93でGPU情報（WebGL/WebGPU）も既定秘匿へ拡張。**重要＝`Math.random` はファーブリング対象外**（ズラされない）。
- **現象②（S一次＝Firefox Total Cookie Protection／状態分割）**：ETP Strictで既定（2022〜）。**第三者**の cookie/localStorage/IndexedDB/sessionStorage 等を**トップサイトごとの別棚に分割（double-keying）**。**効き目は「第三者コンテキスト」に限る**＝localStorage が第三者で無効化されるのは**そのドメインが既知トラッカーに分類された場合のみ**＝**一人称（トップページ）のlocalStorageは分割も削除もされない**。トラッカー分類ドメインは30日級のcookie purge対象（Safari ITP 7日と同型の“正直な揮発”）。
- **現物確認（目付がgrep・過剰批判せず“既に堅い部分”を切り分け・24回超連続）＝Lokuは二重に免疫＝当たり**：
  - (a) `index.html` を `getContext/toDataURL/AudioContext/webgl/getParameter/enumerateDevices/hardwareConcurrency/deviceMemory/WebGLRenderingContext` で全走査＝**該当0件**＝Lokuは**指紋APIを一切触らない**＝farblingが**ズラす対象が存在しない**（免疫）。
  - (b) anon_id は `'anon_'+Math.random().toString(36).slice(2,10)`（456行）＝**Math.randomはfarbling対象外**＝Brave上でも同一セッション内で安定。
  - (c) `FLUSH_ENDPOINT='/api/attn/collect'`（464行）＝**同一オリジン相対パス**＝TCPの「第三者コンテキスト」に該当せず＝一人称localStorageは無傷（P5既実装）。anon_idが受ける揮発はP3の7日天井（ITP）と同型のみ＝TCP由来の追加欠測なし。恒久アンカーは名乗り後のfriend_id（merge=P9）。
  - (d) `app.mjs` 384行の `user-agent` 読みは**既知botのUA除外（P2）専用**でIDや指紋に不使用＝BraveのUAファーブリングでUA文字列が多少ズレても影響は「bot-UA一致判定」のみ（正規客は素通り）。
- **対策案＝直すものは無い＝“守るべき現行設計”のガード2点（コードは触らない・新種P番号なし・採否はDaiya/メイン領分）**：
  - **(a) 指紋APIベースの anon_id 予備を将来も足さない**：もし「localStorage不能時のフォールバック」として canvas/audio 等の**指紋をIDに使う**と、Brave客では**その予備IDがfarblingで毎セッション化け＝“同じ人が毎回別人”＝ユニーク客が水増し**。フォールバックが要るなら `crypto.randomUUID()` 等の**非指紋乱数**に限る（Math.randomと同じくfarbling非対象）。＝P3の「無理な延命＝CNAMEクローク等はしない」の**指紋版ガード**。
  - **(b) collectは同一オリジン直行を維持**：別トラッカー系サブへ寄せる/CNAMEクロークをすると、Firefox/Braveで**トップドメイン自体がトラッカー分類**され一人称の棚まで巻き込まれうる＝TCP/ITPの一人称無傷条件を壊す。＝既存P5と一致（第35回CNAMEガードの再確認）。
- **相互参照（再種化しない）**：Brave「Aggressiveモード」（利用者が明示ONにした時だけ一人称リクエストもブロック対象）と collectパス名のフィルタ化リスクは**第24回 P24（広告ブロッカー・パス/形状での照合）で既に門番済み**＝今回は再種化せず相互参照に留める（`/api/attn/collect` の“attn/collect”語のフィルタ化常時監視はP24線89(b)(c)が担当）。
- **根拠URL（S/A）**：Brave「Fingerprinting Protections」Wiki（S一次） https://github.com/brave/brave-browser/wiki/Fingerprinting-Protections ／ Brave privacy-updates「Fingerprint randomization」 https://brave.com/privacy-updates/3-fingerprint-randomization/ ・「Fingerprinting defenses 2.0」 https://brave.com/privacy-updates/4-fingerprinting-defenses-2.0/ ／ Mozilla Hacks「Introducing State Partitioning」（S一次） https://hacks.mozilla.org/2021/02/introducing-state-partitioning/ ／ Firefox Support「Total Cookie Protection and website breakage FAQ」（S一次） https://support.mozilla.org/en-US/kb/total-cookie-protection-and-website-breakage-faq ／（現物A）index.html 指紋API全走査=0件・456行 anon_id=Math.random・464行 同一オリジン相対collect・app.mjs 384行 UA=bot除外専用。
- **検証方法**：本番Loku実データで Brave/Firefox（指紋防御・状態分割ON）流入のユニーク客が同一セッション内で水増ししないか＋将来フォールバックID実装時に指紋非依存か（メイン領分・P7〜P27の境界テスト群と同時）。**優先度＝低（現状免疫・将来設計の歯止め）**。
- **位置づけ**：第35回（CNAME/GPC）・第38回（バウンス防御）と同じ「同一オリジン＝多重防御に同時免疫」系譜の**指紋防御(farbling)＋状態分割(TCP)版**。CNAME(35・DNS偽装)→バウンス(38・リダイレクト中継)→今回(41・指紋/状態分割)と、“計測を延命する裏道/横断追跡”が順に潰される中で潮流は一貫「回避策でなく素の設計＝同一オリジン＋指紋非依存＋関与計測」。**法的可否なし（farbling/TCPは純計測技術・GPCのような尊重義務は伴わない）。** コードは触っていない。

---

## 追加観点（2026-08-28・目付第42回巡回からの還流／P1への追加観点・新種P番号は起こさない・コード無変更）

### 【P1 追加観点】値のマージは max（P1）＝CRDTのmax-register性で遅着・順不同に免疫。残る抜けは「event-time が payload に無い＝“いつ起きたか”の座標がサーバ受信時刻で刻まれ、遅着が不可視」

**前提**：以下は実装照合表（P0-P3済）・P1（単調増加マージ）・P22（死活）・P23（差分）・P27（保持期間/ロールアップ）とは**重複しない**。テーマはビート2「リアルタイム/ストリーミングの遅着(late-arriving)・順序保証」（第39回“次々点指名”のcarryover）。**新規P番号は起こさない＝P1の射程（＝遅着・順不同への耐性）そのものの深掘りゆえ P1追加観点**。コードは触っていない。

- **現象①（免疫＝当たり・過剰批判しない）**：collect（`handoff-demo/app.mjs` 364行〜）は値を全て `Math.max` でマージ＝`active_sec`（429行）・box視線 `active_view`/`engagement`/`revisits`（441-445行）。会話イベントは `event_id` 重複除去（577行）、タグ発火も重複除去（192-193行）。**＝可換(commutative)・結合的(associative)・冪等(idempotent) の3条件を満たす max-register＝CRDTの強い結果整合性**（δ-CRDT収束証明 arXiv 2006.09823・A）。よって**「起きた順」と「届いた順」が食い違っても・at-least-once配送で同じバッチが二度来ても、数字は同じ答えに収束する＝設計の当たり**。効果台帳が時間で区切らず生から毎回計算する設計（第39回P27で確認）も、この免疫を強めている（時間窓で締めないので遅着で締め後にズレる事故が起きない）。**＝Flink/Dataflow級の順序保証エンジン・ウォーターマークは足さなくてよい＝「何を足さないか」の守り（第41回系譜）。**

- **残る本物の抜け（＝P1追加観点）**：max が守るのは**値（高さ）**であって**“いつ”ではない**。
  - **(a) 時刻がサーバ受信時刻**：`last_seen_at`（431行）・`started_at`（393行）は `Date.now()`＝**processing time**。payloadに**client event-time（実際に端末で起きた時刻）が一切無い**。＝深夜に端末ロック→LINE内WKWebView凍結→翌朝フラッシュ、の来訪が「昨日の来訪」でなく「今朝の来訪」として時間帯集計に落ちる。保持期間purge（78行が `last_seen_at` を見る）も遅着で寿命が延び、消すべき期間が残る（第39回P27の裏面）。
  - **(b) 遅着が不可視**：Lokuの得意技「黙って消さず件数を見せる」（bot-report/suspect_bot）の対象に**遅着だけが入っていない**＝何時間遅れて届いたかを測る術（client_ts/flushed_at）が無い。
  - **(c) 先着＝先起きの仮定**：帰属を「最初に届いた値で固定」＝`target_id`/`change_id`/`measurement_phase`（399-401行）・流入 `entry_*`（402-411行）。遅着で順が入れ替われば後の面の名札が先に付きうる（1セッション内で施策群を差し替えない設計＝398行の意図ゆえ被害は限定的だが、event-timeがあれば“貼り直し”を証明可能）。

- **業界の裏書き（S一次）**：GA4 Measurement Protocol は遅着イベントの実時刻を `timestamp_micros` で持たせるが**72時間より古いと72時間前に強制丸め**、さらに**セッションの流入元(source/medium/campaign)を継がせるのはより厳しい24時間ルール**（Google公式・S一次）＝**「端末が実時刻を積む」＋「サーバが許容遅延の窓を持つ」の二段が世界標準**であり、Lokuの「先着ID固定」も同じ天井に直面する（実名アンカー friend_id が恒久ゆえ merge/P9 で後埋め救済できるが、後埋めも“起きた順”を知らないと精度が落ちる）。

- **対策案（採否・しきい値・実装・QAはDaiya/メイン領分。目付は数字も作らない・コードも触らない）**：
  - **(a) event-time を1〜2フィールド積む**：端末フラッシュ時に `event_ts`（実時刻）＋任意で `flushed_at` を payload に載せ、サーバは**時間帯/日次/週次の集計は event_ts で・受信管理は Date.now() で**の二本持ち。P1のmaxマージ・P27 purgeはそのまま（`last_seen_at` は受信時刻のまま運用ログとして残す）。
  - **(b) 遅着を可視化**：`受信 − event_ts` がしきい値（例：数時間）超のバッチを**黙って畳まず件数カウンタで見せる**（bot-report と同じ器）＝店主に「先週分が◯件、遅れて今週届いた」と説明可能にする＝計測の信頼担保。
  - **(c) 順序保証エンジンは足さない**：maxマージ（P1）＋`event_id` 重複除去は維持。**CRDT性で数字は既に免疫**（現象①で証明）＝ウォーターマーク/ソートキュー/exactly-once配送のような重装備は主戦場（軽量・非エンジニア運用）に不要。実装コストは(a)(b)の“時刻1点”に絞る。

- **検証方法**：同一 anon で「event_ts=昨日・受信=今日」の遅着バッチを作り、①時間帯別集計が event_ts で昨日に落ちるか（受信時刻に引きずられないか）②遅着カウンタが1件立つか③maxマージ（P1）を巻き戻さず・P27 purge境界を誤らせないか④先着帰属(399-401行)が event-time で貼り直せるか、をE2Eで確認（メイン領分・1スタジオ目本番化時・P7〜P27境界テスト群と同群）。

- **根拠URL（S/A）**：Apache Flink公式「Timely Stream Processing / Streaming Analytics」（S一次・event time/processing time/watermark/bounded out-of-orderness） https://nightlies.apache.org/flink/flink-docs-stable/docs/concepts/time/ ／ Google「The Dataflow Model」VLDB 2015（S一次・査読論文） https://dl.acm.org/doi/10.14778/2824032.2824076 ／ Google公式「Send Measurement Protocol events」（S一次・timestamp_micros 72h/engagement_time_msec） https://developers.google.com/analytics/devguides/collection/protocol/ga4/sending-events ／ Simo Ahava「Session Attribution With GA4 Measurement Protocol」（A・24hセッション帰属を一次挙動で検証） https://www.simoahava.com/analytics/session-attribution-with-ga4-measurement-protocol/ ／「Verifying Strong Eventual Consistency in δ-CRDTs」arXiv 2006.09823（A・可換/結合/冪等の収束証明） https://arxiv.org/pdf/2006.09823 ／（現物A）app.mjs 364/393/399-411/429/431/441-445/577/192-193/78行・read 2026-08-28。

- **優先度**：中〜低（**数字は免疫＝壊れていない**。“時刻のにじみ”が効くのは①週次レポートの日付境界②因果の帰属（どの週の打ち手の成果か）③保持期間purgeの境界。実名アンカーが恒久ゆえ後埋めが軽い＝実装コスト小。判断はDaiya）。

- **申し送り**：event-time保持＝“いつアクセスしたか”の保存＝APPI/保持期間(storage-limitation)論点に触れうる＝**見廻り(lp-mimawari)へ**（遅着バッファ窓の法的扱い）。「遅着・順不同バッチ」の負のテスト観点＝**番人(qa-auditor)へ**。ChatGPT Atlas撤退(8/9・OpenAI公式一次)＝AIブラウザ勢力図シグナル＝**物見(intel-scout)へ**。

- **位置づけ**：第35回(CNAME/GPC)・第38回(バウンス)・第41回(farbling/TCP)と同じ「**現物は素の設計ゆえ免疫＋残る1点を将来ガード化**」パターンの4例目。今回は「免疫の理由をCRDT性という**原理**で言語化」できたのが収穫＝免疫の範囲（値は守る/時刻は守らない）を正しく引くことが次の実装判断を軽くする。P1(値のmaxマージ)・P22(装置の死活)・P23(差分)・P27(保持/ロールアップ)と同じ“受け口の時間軸”一族だが、P1の射程（遅着耐性）の深掘りゆえ**新種を起こさずP1追加観点**（P0-P27 grep+全読で既存種の主題に含まれないこと確認・seed-sprawl回避を新機構でない確認の上で継続）。コードは触っていない。

- **【2026-11-21・第116回巡回＝自己訂正（現象(c)の精度監査）・新種P番号なし・コード無変更】流入マージの性質記述を現物に合わせて訂正＝「先着固定」と「上書き(last-write)」は現物で“混在”していた**：
  - **訂正の中身**：上の**現象(c)**は「帰属を『最初に届いた値で固定（先着固定）』＝target_id/change_id/measurement_phase（399-401行）・**流入 entry_*（402-411行）**」と記していたが、**2026-11-21に現物を再grepした結果、流入 entry_系は “先着固定” ではなく “上書き（last-write）” だった**。正しいマージ意味論は2種類に割れている：
    - **(i) 上書き＝後着が勝つ（`?? sess.*`）**：`sess.entry_query = d.entry.query ?? sess.entry_query`（app.mjs 402行）と同型で `entry_pos`/`device`/`entry_source`/`entry_medium`/`entry_campaign`（402-408行）＝**新しい値が来れば塗り替わる**。`entry_health` は query から都度算出（409行前後）。
    - **(ii) 先着固定＝最初が勝つ（`== null` ガード）**：`target_id`/`change_id`/`measurement_phase`（399-401行）・`referrer`（412行）・`lt_ad`（420行前後）・`utm`（422行前後）＝**最初に付いた値で固定し後着を無視**。
    - **(iii) 値はmax（428-430 active_sec／441-445 box視線）＝順不同・二重着信に免疫（現象①のまま不変）**。
  - **なぜズレたか（精度監査の教訓）**：現象(c)の読み（app.mjs read 2026-08-28）以降、**`entry_source`/`entry_medium`/`entry_campaign`・`lt_src`/`lt_ad`・`utm` 正規化**などフィールドが増え、流入系の代入が `== null` から `??`（上書き）主体へ分岐した＝**ノートのライン参照（402-411＝先着固定）と性質記述が現物進化で不正確化**。＝第114回（時計源「Lokuは単調時計実装済」の自己訂正）・第115回（二重着信の件数型抜け）に続く**“成熟ノートでは過去の自分の読みの精度監査が主産物”の3例目**。
  - **被害評価（過剰批判しない）**：流入文脈は**入場の1バッチで積み、同一セッション中は施策群を差し替えない**設計意図（398行）ゆえ、**各バッチが同じ起源値を運ぶ＝上書きでも先着でも最終値は一致**＝**新種の脆弱性ではない・現状は無害**。被害が顕在化するのは「**異なる起源値を持つバッチが順不同で届く**」稀な拡張時（1人が複数経路から短時間に来る設計へ進化した場合）に限る＝そのとき**先着固定フィールドは“たまたま先に着いた経路”に、上書きフィールドは“最後に着いた経路”に固定され、同じ来訪の起源が食い違う**。
  - **根拠URL（S/A）**：現象(c)の既存出典（Flink/Dataflow/GA4 MP/δ-CRDT・上記1150行）に加え、**Jepsen（Kyle Kingsbury）＝Last-Write-Wins は順不同・時計ズレで書き込みを非決定的に失う“あまり良くないCRDT”**（A一次） https://aphyr.com/posts/294-jepsen ／ Jepsen Scylla 4.2（A・時計ズレ1秒でも更新消失） https://jepsen.io/analyses/scylla-4.2-rc3 ／ Riak「Clocks Are Bad, or, Welcome to Distributed Systems」（A一次） https://riak.com/clocks-are-bad-or-welcome-to-distributed-systems/ ／（現物A）app.mjs 399-401/402-408/412/420-422/428-430行・read **2026-11-21**。
  - **対策観点（コードは触らない・判断はDaiya／メイン領分・新種P番号なし）**：(a) 設計文書に**「流入 entry_*＝上書き／referrer・utm・施策ID＝先着固定／値＝max」**と意味論を正しく併記する（現在の混在は意図的か偶発かをレビューで棚卸し）。(b) 将来マルチ接点化する際は、**順不同で“どちらの名札が勝つか”が到着順（配送）に依存**しうる点を前提化し、恒久の起源確定は **event-time 刻印（現象(c)対策(a)）＋ friend_id 後埋め（P9）** に委ねる。(c) 現状は無害ゆえ**実装優先度は低**＝“維持すべき現行設計の正確な地図”としての記録が本追記の主眼。
  - **検証方法**：現象(c)検証④の拡張＝同一 friend で「経路Aの入場バッチ」と「経路Bの後続バッチ」を**順不同で**着信させ、①referrer/utm/施策ID が先に着いた方に固定されるか②entry_* が最後に着いた方へ上書きされるか③その食い違いが journey 起源集計（causal.mjs 入力）に出るか、をE2Eで確認（メイン/番人領分・P7〜P27境界群と同群）。
  - **申し送り**：受け口の**同意記録 `consent_record.at`（app.mjs 474行）＝クライアント供給 `cr.at` が有限ならそれを採用（無ければサーバ時刻）**＝merge監査ログ（483行＝サーバ時刻・免疫）と違い“いつ同意を得たか”の法的記録が端末壁時計に依存＝**見廻り(lp-mimawari)へ**（計測でなく同意・監査の領分）。「異なる起源値の順不同着信」の負のテスト＝**番人(qa-auditor)へ**。IAB Tech Lab「Trusted Server」＝計測/配信のサーバー側回帰シグナル＝**物見(intel-scout)へ**。

  - **【2026-12-08・第122回巡回＝射程明示（第116回が「E2Eで確認」と残した宿題への“出口の1行”からの回答）・新種P番号なし・コード無変更】流入マージの食い違いは「起源の出口 `sourceLabel()` 245行」で“決定的な優先順位”に解けており、生きた穴は no-utm 時の1点に絞れる**：
    - **現物の出口（A・grep 2026-12-08）**：journey／流入起源の見え方の**唯一の出口**は `sourceLabel(sess)`（app.mjs **244-247行**）＝`const source = sess.utm?.source || sess.entry_source`（medium/campaign も同型・source 無ければ `referrer` のホスト名へ更にフォールバック 248-250行付近）。
    - **第116回の宿題への回答＝食い違いは“決定的優先順位”で解けている（証拠格上げ）**：第116回は「先着固定↔上書きの食い違いが journey 起源集計（causal.mjs 入力）に出るか E2E で確認」を宿題化。出口の **`||`** が答え＝**utm（先着固定・最初のバッチで凍結）が最優先**で、`entry_source`（上書き・last-write）が後着で塗り替わっても**出口では utm に覆い隠されて無視される**。＝曖昧な二重帰属ではなく「最初のタグを正とする」優先順位＝**設計として概ね妥当（過剰批判しない）**。第116回の「同じ来訪の起源が食い違う」懸念は**utm がある限り半分やわらぐ**。
    - **残る“生きている穴”＝no-utm 時の entry_source＝last-write-by-arrival（1点に絞れた）**：utm/広告クエリの**付かない来訪**（オーガニック・直接・リファラのみ）では `utm?.source` が無く **entry_source（上書き）へ落ちる**＝離脱flush（P0）の複数バッチが**到着順前後**（ネットワーク再順序化）で届くと、**最後に“届いた”バッチの entry_source が勝つ（＝最後に“起きた”値とは限らない・バッチに連番/論理時計が無い）**。滞在秒 `Math.max`（428-430行）は演算可換で到着順免疫だが、**起源の素朴マージは免疫でない**（起源#116 LWW＝“時計に人質”の一致点）。※**主戦場 LINE 内ブラウザは広告クエリが落ちやすく no-utm が起きやすい＝影響面は主戦場寄り**（比率は未取得・数字は作らない）。
    - **副観点＝マージ `??`／表示 `||` の“空の引き方”非対称（A・現物）**：受け口のマージは `??`（null/undefined だけ素通り・0 や空文字は“有る値”として尊重＝406-408行）なのに、出口 245行は `||`（0・空文字・false も falsy で素通り）＝**同じデータの「空の境界」が入口と出口で食い違う**＝空文字の source を“格納するが表示で捨てる”非対称が理屈上ありうる（実害限定・設計の正確な地図として記録）。起源#122（なぜ `??` は `||` と別に生まれたか）で起源地図化。
    - **根拠URL（S/A）**：現象(c)既存出典（Flink/Dataflow/GA4 MP/δ-CRDT/Jepsen/Riak・上記1150/1165行）に加え、**TC39 proposal-nullish-coalescing README（S一次・`||` は falsy 全部で素通り＝0/false の握りつぶし）** https://github.com/tc39/proposal-nullish-coalescing ／ V8「Nullish coalescing」 https://v8.dev/features/nullish-coalescing ／（現物A）app.mjs **244-247行（出口 `sourceLabel` `||`）**・402-408行（entry_* `??` 上書き）・412-422行（utm/referrer/lt_ad 先着固定）・428-430行（active_sec max）・read **2026-12-08**。
    - **対策観点（コードは触らない・判断はDaiya／メイン領分・新種P番号なし）**：(a) 設計文書に**「起源の出口は `||`＝utm 先着優先・fallback entry_source は last-write・no-utm で到着順依存／マージは `??`・表示は `||` で“空の境界”が非対称」**と正しく併記（入口と出口で“何を空とみなすか”を一致させるかはレビュー判断）。(b) 恒久の起源確定は **event-time 刻印（現象(c)対策(a)）＋ friend_id 後埋め（P9）** に委ねる方針を“出口の1行”が裏打ち。(c) 現状は無害（入場1回積み・設計意図398行）ゆえ**実装優先度は低**＝“維持すべき現行設計の正確な地図”の記録が主眼。
    - **検証方法**：現象(c)検証④の“出口版”＝**no-utm セッション**で entry_source の異なる2バッチを**順不同で**着信させ、出口 `sourceLabel()`（utm 無し経路）が**到着順で別経路に化けるか**をE2E負のテスト（番人/メイン領分・P7/P12/P15 境界群と同群）。滞在秒 `Math.max` が到着順免疫なのと対比で確認。

---

## 【2026-08-29・第43回巡回＝ビート1「計測精度の敵」単軸＝Safari以外の“プライバシー・ブラウザ”第2弾＝Firefox RFP（Resist Fingerprinting）/ FPP（Fingerprinting Protection）への免疫確認＋レターボックスの接触点1個＋守るべきガード2本】＝新種P番号なし・P8/P12（可視ゲート）＋P3/P5（指紋非依存）への追加観点（目付還流・コード無変更）

**前提**：以下は**新種P番号を起こさない＝既存 P8/P12（可視・注視ゲート＝`document.visibilityState==='visible'&&hasFocus`＋箱の coverage/centerY 判定）／P3・P5（anon_id 指紋非依存・同一オリジン設計）への“追加観点”**。テーマは「ビート1＝計測精度の敵の未踏サブ＝Safari以外ブラウザ第2弾＝Firefox の指紋対策 RFP/FPP」（第41回で Brave farbling／Firefox TCP=状態分割を扱い、第41/42回で“次点/次々点指名”された宿題(b)「Firefox RFP＝Brave farbling相当のSafari以外」の直行消化）。**追記前に本ファイル全読＝P0〜P27（P4/P24 の欠番含む）＋P35 を grep し、RFP/FPP のランダム化・偽装・レターボックスが既存種の機構に無いことを確認**。現物照合＝index.html 指紋API全走査で該当0件・唯一の寸法読みは 345行 `window.innerHeight`・456行 anon_id=Math.random・464行 同一オリジン相対＝**Lokuはほぼ免疫（接触点は letterboxing の1個のみ）ゆえ新種でなくP8/P12＋P3/P5への注記に留める**（第35回CNAME/GPC・第38回バウンス・第41回farbling・第42回event-time と同じ「免疫確認＋将来ガード」パターンの5例目。ただし**“完全免疫（0接触点）”でなく“ほぼ免疫＋決定的な微小接触点1個”は本パターン初**）。**コードは触っていない。** 採否・実装・QAはDaiya／メイン領分。

- **現象①（S一次＝Firefox FPP＝ランダム化・farbling相当）**：`privacy.fingerprintingProtection`＝canvas・フォント・ハードウェア情報を「サイト（eTLD+1）×セッション」ごとに微randomize（Braveのファーブリングと同思想）。**FF145（2025-11）で canvas ランダム化が本流出荷**（canvas 読み戻しにランダムデータを注入・セッションごとに変化）・フォント指紋防御をモバイルへ拡大・非標準フォントは描画に不使用。プライベートブラウジング等で有効化される既定寄りの防御。

- **現象②（S一次＝Firefox RFP＝標準化・偽装）**：`privacy.resistFingerprinting`＝全員を generic な同一値に見せる Tor 由来パッチ束。**タイムゾーンを UTC に固定**（bug 1330890・spoofTimezone 既定true）・**言語を en-US**・**画面解像度/UA を偽装**・canvas ノイズ・**レターボックス（後述）**。**RFPは通常のFirefoxでは既定オフ＝Torブラウザと手動ONの利用者のみ**（bug 1330882・letterboxing はTorで既定ON・Firefoxは既定オフ）。

- **現象③（S一次＝RFP レターボックス＝唯一の接触点）**：letterboxing＝ウィンドウ/画面の正確な寸法（高エントロピー指紋）を隠すため、**コンテンツ幅・高さを 200×100 のマス目に量子化し余白（灰色帯）で埋める**。**RFP有効時 `window.innerWidth`/`innerHeight` は丸めた値を返す**（`screen.width/height` も `innerWidth/innerHeight` を報告）。Torは2015〜既定、Firefoxは2019〜移植（bug 1330882/1407366）。

- **現物確認（目付がgrep・過剰批判せず“既に堅い部分”を切り分け・25回超連続）＝Lokuはほぼ免疫（接触点1個）＝当たり**：
  - (a) `index.html` を `getContext/toDataURL/AudioContext/webgl/getParameter/enumerateDevices/hardwareConcurrency/deviceMemory/Intl/DateTimeFormat/timeZone/getTimezoneOffset/screen/navigator.language/navigator.userAgent/navigator.plugins` で全走査＝**指紋API該当0件**＝**FPPのランダム化にも RFPのタイムゾーン/言語/UA/画面偽装にも、ズラす対象が存在しない**（免疫）。
  - (b) anon_id は `'anon_'+Math.random().toString(36).slice(2,10)`（456行）＝**Math.randomは指紋対策の対象外**（FPP/farbling でズラされない）。collect は `/api/attn/collect` 同一オリジン相対（464行）。
  - (c) **唯一の寸法読み＝345行 `var vh=window.innerHeight`**。これが箱の可視判定に使われる（354-362行：`interBot=Math.min(r.bottom,vh)`／`coverage=interH/(Math.min(r.height,vh)||1)`／`centerY=((interTop+interBot)/2)/vh` の注視ゾーン ZONE_LO..ZONE_HI 判定）。＝**RFP レターボックスが innerHeight を200×100に丸めると、この可視・注視ゲートが Firefox RFP/Tor 客に限り最大±100px 系統ズレしうる唯一の接触点**。
  - (d) **だが壊れない3理由**：(i) `innerHeight` を**絶対pxしきい値でなく“比率”**で使う（coverage も centerY/vh も vh で割る）＝丸めが分母分子で相殺されやすい。(ii) 丸めは**決定的（毎tick同じ値）＝ランダムに揺れない＝匿名IDや active_sec の水増しは起きない**（canvasのランダムノイズとは質が違う“静かな系統ズレ”）。(iii) RFP自体が**既定オフ＋主戦場はiOS/LINE＝WKWebView（Firefoxでない）**＝実露出ほぼゼロ。
  - (e) `app.mjs` 384行の `user-agent` 読みは既知botのUA除外（P2）専用＝RFPのUA偽装でUA文字列がズレても影響は「bot-UA一致判定」のみ（正規客は素通り・第41回と同結論）。

- **対策案＝直すものは無い＝“守るべき現行設計”のガード2本（コードは触らない・新種P番号なし・採否はDaiya/メイン領分）**：
  - **(a) 指紋APIベースの anon_id 予備を将来も足さない**：localStorage不能時のフォールバックに canvas/audio 等の**指紋をIDに使う**と、FPP/farbling で毎セッション化け＝“同じ人が毎回別人”＝ユニーク客水増し。要るなら `crypto.randomUUID()` 等の**非指紋乱数**に限る（＝第41回 Brave farbling ガードの Firefox FPP版・P3/P5 の指紋非依存ガード再確認）。
  - **(b) 可視・注視しきい値に viewport の絶対px を足さない**：注視ゾーンや可視判定を「画面上◯◯px〜◯◯px」の**絶対px**で固定すると、RFP レターボックスの200×100丸めで Firefox RFP/Tor 客**だけ**ゾーン境界が系統ズレ＝その層の engagement（読了率）＝タグ発火が偏る。**現物345-362行は既に相対比率設計ゆえ免疫＝この設計を維持するのがガード**（P8/P12 可視ゲートの追加観点）。

- **相互参照（再種化しない）**：Firefox の状態分割（TCP）と同一オリジン collect の免疫は**第41回で既に確認済**＝今回は再種化せず相互参照に留める（TCPは第三者コンテキストのみ・collect同一オリジンは無傷）。Brave farbling（第41回）と Firefox FPP は同思想ゆえ現象①は第41回の裏書き。

- **根拠URL（S/A）**：Mozilla Support「Resist Fingerprinting」 https://support.mozilla.org/en-US/kb/resist-fingerprinting （S一次・egress遮断のため検索スニペット確認）／Mozilla「Firefox's protection against fingerprinting」 https://support.mozilla.org/en-US/kb/firefox-protection-against-fingerprinting （S一次）／Bugzilla #1330882「set new windows to rounded dimensions 200×100（tor 19459・letterboxing）」 https://bugzilla.mozilla.org/show_bug.cgi?id=1330882 （S一次）／Bugzilla #1407366「(letterboxing) resistFingerprinting=true」 https://bugzilla.mozilla.org/show_bug.cgi?id=1407366 （S一次）／Bugzilla #1330890「Use UTC timezone when resistFingerprinting=true」 https://bugzilla.mozilla.org/show_bug.cgi?id=1330890 （S一次）／gHacks「Firefox gets some new fingerprint protections（FF145 canvas randomization）」 https://www.ghacks.net/2025/11/11/firefox-gets-some-new-fingerprint-protections/ （A→traced）／Fingerprint.com「Can Letterboxing Prevent Browser Fingerprinting?」 https://fingerprint.com/blog/can-letterboxing-prevent-browser-fingerprinting/ （A→traced）／（現物A）index.html 指紋API全走査=0件・345行 vh=window.innerHeight・354-362行 coverage/centerY 比率・456行 anon_id=Math.random・464行 同一オリジン相対collect・app.mjs 384行 UA=bot除外専用（grep/read・2026-08-29確認）。

- **検証方法**：本番Loku実データで Firefox RFP/Tor 流入（既定オフゆえ極少）の①指紋非依存匿名IDが同一セッション内で水増ししないか（将来フォールバックID実装時）②レターボックスで innerHeight が丸められても可視・注視ゲート（coverage/centerY 比率）が壊れず読了率＝タグ発火が層で偏らないか（メイン領分・P8/P12/P7〜P27 の境界テスト群と同群）。**優先度＝低（現状ほぼ免疫・接触点1個も決定的微小・RFP既定オフで実露出ほぼゼロ・将来設計の歯止め）**。

- **申し送り**：LINE Agent i／ミニアプリタブ Agent AI＝LINE内でAIが本人に代わって予約を取る面＝**決断面のAI内側化が主戦場LINEへ構想前進**（2026-07-02 15周年発表会）＝法規制（AI代理予約の本人同意・なりすまし・LINE内/DM内予約でのLP表示射程）は**見廻り(lp-mimawari)へ**（第36/40回申し送りの継続）。「Firefox RFP/Tor 流入」の負のテスト観点＝**番人(qa-auditor)へ**。LINE「Life on LINE with AI Agent」＝IG Map/Meta Business Agent/TikTok GO/AI予約代行と同方向の“発見→会話→取引”内側化潮流のLINE版＝**物見(intel-scout)へ**。

- **位置づけ**：第35回(CNAME/GPC)・第38回(バウンス)・第41回(farbling/TCP)・第42回(event-time)と同じ「**現物は素の設計ゆえ免疫＋残る点を将来ガード化**」パターンの5例目。今回の収穫＝**免疫には“完全免疫（0接触点＝第41回Brave）”と“ほぼ免疫＋決定的な微小接触点1個（今回RFP letterboxing）”があると分かった**＝RFPだけは他の指紋対策と違い「指紋APIでない“寸法”という、正規の可視計測が実際に使う数」を丸めるゆえ、免疫の境界に薄い接触点が初めて1個引けた。ただし比率設計＋決定的丸め＋既定オフで実害ほぼ無＝**新種を起こさずP8/P12＋P3/P5追加観点**（P0-P27＋P35 grep+全読で既存種の主題に含まれないこと確認・seed-sprawl回避を新機構でない確認の上で継続）。コードは触っていない。

---

## 【2026-08-30・第44回巡回＝ビート3「決断面の移動」＝非reach_path角度＝新種P28】決断面プラットフォームとの"計測契約"のサイレント破断検知 — 外部の決断面（GBP/Instagram/LINE）がリンク/URL仕様/APIバージョンを変えると、collectは200のまま source/reach_path の構成比が黙ってズレる＝P22の"死活監視"では見えない"生きている装置の意味ズレ"を、構成比・unknown率の分布シフト＋外部changelogアンカーで検知する（目付還流・コード無変更）

**前提**：新規種**P28**。テーマは第43回宿題(2)「必ずビート3・非reach_path角度」の直行消化＝宿題が名指しした角度②「決断面プラットフォームのAPI/リンク仕様変更で計測契約が黙って壊れる問題」。**追記前に本ファイル全読＝P0〜P27（P4/P24欠番）＋P35をgrep**し、既存種の機構に無いことを確認。特に**P22（装置の死活＝データが来ない/丸ごと拒否される）とは検知器も害の型も直交**（後述・非重複節）。**コードは触っていない。** 採否・実装・QAはDaiya／メイン領分。

**害の型（新象限）**：P20=分子の汚染／P21=分母の欠落／P2=非人間／P3=縦の連続性／P22=装置の死活（沈黙・拒否）＝いずれも「Loku内部の穴」。**P28＝"外部の決断面との計測契約"が相手都合で一方的に変わり、装置は生きたまま（collect 200・拒否ゼロ・値もクリーン）"意味のズレた構成比"を出し続ける**＝**内部でなく"境界（外部契約）"の破断**＝既存象限のどれとも直交。

- **現象（S一次×3＋A＝4つの決断面が別々に"契約は相手の時計で変わる"を実証）**：
  - **① Instagram アプリ内ブラウザは referrer ヘッダを剥がす（A・複数実装者が同一観測に収束・機構はMDN S）**：IGのアプリ内ブラウザはプライバシーのため `Referer` を送らない＝GA4/自前計測とも「IGから来た」の証跡（document.referrer）が空になり、**UTMが無ければ Direct/Unassigned へ落ちる**。回避定石＝**UTMはURL内に載るのでヘッダ剥がしを生き延びる**（IG計測ブログ群が口を揃える）。＝**referrer依存の source 判定は"相手のブラウザ仕様"に人質**。
  - **② LINE は決断面のリンク仕様・アプリ内ブラウザ仕様を点リリースで変える（S一次 LINE Developers）**：`line://` スキームと LIFF v1形式 `line.me/R/app/{liffId}` は**廃止予定（乗っ取り攻撃対策・ただし廃止日は未設定＝日付なしの宙吊り）**→現行は `https://liff.line.me/{liffId}` / `https://miniapp.line.me/{liffId}`。さらに**LINE 26.7.0 で LIFFブラウザのヘッダ仕様を変更**（最小化ボタン→閉じるボタン等）＝**決断面の"ホスト名"と"アプリ内ブラウザ挙動"が点リリースで動く**＝referrerホスト名（liff.line.me vs miniapp.line.me vs line.me/R）で面を分けている集計は、廃止・移行のたびにバケツが黙って割れる/移る。
  - **③ Meta Graph API はバージョン期限で決断面のAPI契約を切る（S一次 Meta）**：バージョンは次版の2年後に期限切れ・**期限切れ版へのリクエストは HTTP 400 Bad Request（サブコード付き）**。一部変更は"migration"として全版横断で最低90日窓（App Dashboard > Settings > Migrations）。v20は2026-09-24廃止予定。＝**外部の決断面APIから母数（IG面の予約/導線）を突合する経路は、相手のバージョン時計で黙って400化しうる**（GBP突合＝見廻り/メイン領分だが、契約破断の型は同じ）。
  - **④ GBP は公式 Change Log と Deprecation schedule（sunset-dates）を持ち、決断面リンク（予約リンク＝Place Actions API）はバージョン管理＝Q&A APIは2025-11終了（S一次 Google）**：決断面（予約ボタン等）の生成・取得APIが**明示の廃止時計**を持つ＝相手は予告して切るが、計測側が時計を見ていなければ黙って壊れる。

- **現物確認（目付がgrep＝"契約破断がどこで沈黙するか"を射抜く・過剰批判せず）**：
  - (1) **`sourceLabel(sess)`（app.mjs 244-253行）＝流入元判定の連鎖**：`utm?.source`（245行・**URL内ゆえ頑丈**）→無ければ `new URL(sess.referrer).hostname`（249-250行・"外部の決断面が決めるホスト名"に人質）→無ければ `entry_query→'organic_search'`（252行）→`'direct_or_unknown'`（253行）。**＝決断面が(あ)referrerを剥がす（IG）(い)ホスト名を変える（LINE liff→miniapp）(う)リダイレクトを噛ませると、249-250行が黙って別バケツ/'referral'/フォールスルー**＝collectは200・例外なし・値もクリーン＝**誰も気づかない構成比のズレ**。
  - (2) **reach_path enum（P11/P5追加観点 第2〜6弾＝lp/richmenu/miniapp_tab/ai_answer/ig_map/unknown）も同じ referrer/entry 由来**＝決断面のリンク仕様が変わると、該当バケツが黙って unknown へ落ちる/別バケツへ移る。
  - (3) **これはP22（装置の死活）では原理的に見えない**：collectは受信し続け（heartbeat緑）・拒否も出ない（400/404/403カウンタ動かず）＝P22の2つの検知器（沈黙・拒否件数）はどちらも無反応。**"生きている装置が意味のズレた値を出し続ける"＝P22の射程外**。
  - (4) 既存に**"source/reach_path の構成比が前週比でどう動いたか""unknown率が跳ねたか"を店主/実装者に見せるビューは無い**＝分布シフトが不可視。

- **対策案（射程を絞る・採否はDaiya/メイン判断・コードは触らない）**：
  - **① source/reach_path を"外部との版付き契約"として扱い、構成比＋unknown率を監視**：面別 source/reach_path の**構成比（前N窓比）**と**unknown/direct_or_unknown率**を店主レポに出し、**あるバケツが急に0へ潰れる／unknown率が跳ねる＝"客が減った"でなく"契約が変わった疑い"**として旗立て（P22②「黙って消さず可視化」の"意味ズレ"版）。＝スキーマドリフト検知の分布監視（Great Expectations/dbt tests/Monte Carlo "silent data downtime"）を自前 source 判定に適用。
  - **② UTM優先を"設計の背骨"として明文化＝referrerホスト名を面判定の主役にしない**：現物245行は既にUTM優先（URL内ゆえヘッダ剥がし・ホスト名変更に免疫）＝**この順序を崩さない**のがガード。決断面（LINE/IG/GBP）へ出す誘導リンクに `lt_src`/UTM を必ず載せ、**referrerホスト名は"補助"に留める**（IGのreferrer剥がしを前提に設計＝現物の m3層A `lt_src/lt_ad`→utm正規化 415-424行が既に正しい方向）。
  - **③ 外部changelogアンカーを台帳に固定**：GBP Change Log/sunset-dates・Meta App Dashboard Migrations＋版廃止時計・LINE URL scheme廃止ページ を**"計測契約の外部アンカー"としてsources/watchlistに定点登録**し、**予告された廃止日を答え合わせトリガー化**（相手が予告して切るものは、こちらが先回りできる＝P28の"人が判断する"入口）。

- **根拠URL（機構＝S/A、現物＝目付grep）**：
  - IG アプリ内ブラウザ referrer剥がし＝MDN「Referer header: privacy and security concerns」 https://developer.mozilla.org/en-US/docs/Web/Security/Referer_header:_privacy_and_security_concerns （S＝機構）／IG計測実装者の同一観測（A→traced・flyn.to/cometly/graphed が"IGはreferrerを剥がしDirect/Unassignedへ・UTMはURL内ゆえ生存"で収束）
  - LINE URL scheme廃止＝「LINE URL scheme of 'line://' is deprecated」 https://developers.line.biz/en/news/2020/03/25/line-url-scheme-deprecation/ （S一次・廃止日未設定）／LIFF release notes（26.7.0 LIFFヘッダ仕様変更） https://developers.line.biz/en/docs/liff/release-notes/ （S一次）
  - Meta Graph API 版廃止＝期限切れ版→400 Bad Request・migration 90日窓（S一次 Meta developer docs／A補強 ayrshare/singhamandeep）
  - GBP Change Log／Deprecation schedule（sunset-dates）／Place Actions API https://developers.google.com/my-business/content/change-log ／ https://developers.google.com/my-business/content/sunset-dates ／ https://developers.google.com/my-business/reference/placeactions/rest （S一次）
  - 起源＝UTM/Urchin（2002 UTM・Google2005買収→GA・URLにパラメータを載せサーバログ/referrerの限界を超える）（B→traced）
  - スキーマドリフト/data observability＝Monte Carlo "silent data downtime"（B・起源／P22と共通アンカー）／Great Expectations・dbt tests・contract testing（A/B）
  - 現物：app.mjs 244-253行 sourceLabel（UTM優先→referrer hostname→organic_search→unknown）・415-424行 lt_src/lt_ad→utm正規化・reach_path enum（本ファイル P11/P5第2〜6弾）（grep/read・2026-08-30確認）
- **検証方法**：実機E2E（メイン領分・1スタジオ目本番化時・P7〜P27境界群と同群）。①IG流入（referrer剥がし）でUTM有り→正しく`instagram`、UTM無し→`organic_search`/`unknown`に**正直に**落ち、勝手に`instagram`へ寄せないか ②LINEホスト名変更（liff→miniapp）を模した referrer で該当バケツが黙って割れず、構成比シフトが旗立つか ③unknown/direct率の分布シフト旗が**正常に静かな面（元々流入0）で誤発火しないか（負のテスト）** ④外部changelogの廃止日を答え合わせトリガーに載せた項目が、日到来時にレポで注意喚起されるか ⑤構成比監視ログに個人情報が紛れない（面ラベル・時刻・件数・率のみ）か。
- **優先度＝中**——サイレント契約破断は"率"でなく**"どの面から来たかの意味そのもの"を偽り**、店主が「効いていた面を"枯れた"と誤判断して施策を殺す／別要因の増減を面のせいにする」に直結。効くのは(1)referrer人質を設計で外す（UTM背骨）(2)構成比/unknown率の分布シフトで"契約変更"を"客減"と取り違えない(3)相手の廃止時計を先回りアンカー化。**採否・しきい値・実装・QAはDaiya／メイン領分。コードは触っていない。**
- **非重複（新種判断の核）**：**P22＝装置の死活＝"データが来ない/丸ごと拒否される"（沈黙・拒否件数）＝検知器はheartbeat＋拒否カウンタ＝"バイト届いてるか"**。**P28＝"バイトは届く・拒否も無い・値もクリーン、だが外部の決断面が契約（リンク/URL/API仕様）を変えたので意味の構成比が黙ってズレる"＝検知器は構成比/unknown率の分布シフト＋外部changelogアンカー＝"意味が今も同じか"**＝**P22と検知器も害の型も直交**（P22の背景 data observability を共有するが、P22は"silent data downtime"の"downtime（沈黙）"側、P28は"silent"の"wrong-but-flowing（流れるが誤り）"側）。**reach_path各弾（P11/P5・20/23/27/30/36/40）＝面を"分類する"／P28＝その分類が外部契約変更で黙って壊れていないかを"監視する"メタ層**＝分類器とその健全性監視は直交。P20（分子の汚染＝汚いキー）/P21（分母の欠落＝拒否した人間）とも別（P28は値はクリーン・誰も拒否されない）。P26（来歴検証＝出所が本物か）とも別（P28は出所は本物だが"面ラベルの意味"が外部都合でズレる）。**P0-P27＋P35 grep+全読で確認＝新機構ゆえ新種P28（P4/P24欠番は維持・次はP29）**。
- **⚠️申し送り**：
  - **見廻り(lp-mimawari)**：`line://`廃止は**乗っ取り攻撃対策＝セキュリティ動機**／IG referrer剥がしは**プライバシー動機**＝"決断面へ出す誘導リンクにUTM/lt_srcを載せる"設計の**匿名性・同意の線引き**（URLにどこまで載せてよいか）は見廻り/Daiya領分。
  - **番人(qa-auditor)**：上の検証①〜⑤を境界テストへ。特に**③負のテスト（静かな面での分布シフト誤発火なし）**と**①IG referrer剥がし時に勝手にinstagramへ寄せない正直ラベリング**を重視。
  - **物見(intel-scout)**：data-contract/observability専業（Trackingplan/Monte Carlo）の市場と、決断面プラットフォーム（GBP/IG/LINE）の"changelog駆動で計測が壊れる"潮流＝計測ガバナンス2026の本流＝継続鉱脈。
- **位置づけ（テーマローテーション＝第43回宿題「必ずビート3・非reach_path」直行）**：直近7回(38-44)＝ビート1×3(38,41,43)/ビート2×2(39,42)/ビート3×2(40,44)＝ビート3補充。**新種は第27回(P27・2026-08-25)以来"6回ぶり"＝間の5回(38-43)は意図的にadded-observationで抑制＝反sprawl規律を維持した上で、外部契約破断という真に直交な機構にのみP28を起こした**（P26/P27と同じ"新機構だけ新種"判断）。テーマ履歴＝farbling/TCP(41)→event-time(42)→Firefox RFP(43)→**計測契約のサイレント破断(44)**。reach_path鉱脈（面の分類）に戻らず、その健全性監視というメタ層＝非reach_path角度を厳守。コードは触っていない。

## 【2026-08-31・第45回巡回＝ビート2「計測・分析技術」単軸＝近似カウント/カーディナリティ推定（HyperLogLog）＋クッキーレス日替わりハッシュへの免疫確認＋守るべきガード3本】＝新種P番号なし・P21（人の数え方＝匿名分母）＋P9（結合）＋P15（再訪エピソード）への追加観点（目付還流・コード無変更）

**前提**：以下は**新規P番号を起こさない**。ビート2の未踏サブ「大規模計測が“安くユニークを数える”定石（近似カウント/カーディナリティ推定＝HyperLogLog／クッキーレス日替わりハッシュ）」に当たったが、**その定石はいずれもLokuの現物が持たない不便を解く発明であり、Lokuの現物（正確な集合＋持続する身元）は業界が“正確さ・1人単位が要る小規模ではEXACTを使え”と名指しする側**＝**機構が無いゆえの免疫でなく、機構が正しいがゆえの免疫**（第42回event-time＝maxマージ=CRDT性と同型）。ゆえに新種でなく**P21（第29回・同意/通知拒否の匿名分母＝“人をどう数えるか”の器）／P9（複数匿名IDの束ね）／P15（来訪エピソードを人単位で数える）への追加観点＝将来の“良かれと思った近似化改修”への歯止め注記**。追記前に本ファイル全読＝**P21（匿名分母）・P9（結合）・P15（再訪）・P27（保持ロールアップ）・P25（小セル）・P23（差分）のいずれも「ユニーク数を近似で数えるか正確に数えるか＝カーディナリティ推定の採否」は主題にしていない**ことを確認（近似カウント自体は既存種の機構に無いが、扱い＝“正確な集合を薄めない・身元を割らない”は P21/P9/P15 と同型ゆえ新種を起こさない＝第41 farbling・第42 event-time・第43 letterboxing に続く**免疫確認＝機構が正しいがゆえの免疫の第4例**）。**コードは触っていない。** 採否・優先度・実装・QAはDaiya／メイン領分。

### 【P21＋P9＋P15 追加観点・第45回巡回（2026-08-31）／計測ツール界の“安くユニークを数える”2大定石（HyperLogLog／クッキーレス日替わりハッシュ）はどちらも“人の身元”を捨てて安さを買う＝Lokuの正確な集合＋持続する身元は業界公認の正しい形＝近似化しない歯止め】新種P番号なし

- **現象（S/A＝業界の2大定石は身元を捨てることで安さを得る／業界自身が“小規模＋正確さはEXACT”と名指し）**：
  - **(1) HyperLogLog（HLL）＝身元を“メモリ”と引き換えに捨てる近似カウント（S一次）**＝Redis/ClickHouse/BigQuery が大規模ユニーク数に使う確率的データ構造。Redis実装で**常に12KB・標準誤差0.81%**（真値100万→99.2万〜100.8万）・2^64人まで。**個々のIDを一切保存せず**、ハッシュの「先頭に並ぶゼロの最長記録」だけで人数を推定（Redis公式=S／Flajolet et al 2007 誤差1.04/√m=学術S）。**決定的な限界＝HLLは「和（union）」しか正しく扱えず、「この1人が居るか（membership）」も「AとBの共通（交差）」も答えられない**（Redis/datasketch=S/A）。ClickHouse `uniq()` も同系（誤差約2%）。
  - **(2) クッキーレス日替わりハッシュ＝身元を“同意不要”と引き換えに捨てるもう一つの安いユニーク数え（A一次）**＝Plausible/Umami等が（UA＋IP＋**その日限りの塩=daily salt**）をサーバー側でハッシュして数える。**塩が毎日変わるので、7日連続で来た人は7人にカウントされる**＝「日をまたいで同じ人を追う」ことが構造的にできない。Plausible自身が公式Discussionで「同意なしに人を追うことは不可能だから」とこの限界を明言（github.com/plausible/analytics/discussions/970=A）。
  - **(3) 業界自身が「正確さ・1人単位が要る小規模はEXACTを使え」と名指し（S一次）**＝ClickHouse公式は「請求・監査・規制で正確さが要る／データが小さく正確計算が速い場合は `uniqExact()`（全IDのハッシュ集合を持つ・100%正確）を使え」、Redisは「小集合や在籍判定が要る時はSetを使え」＝**近似（HLL）は“数十億人を数えるが1人は要らない”大規模専用の妥協**で、**正確さ・1人単位が要る小規模ではEXACT（=メモリに全IDを持つ集合）が正解**という切り分けが業界標準。**Lokuはまさに「小規模（単一スタジオ=数千人）＋1人単位が命」の側。**
- **現物確認（目付がgrep・過剰批判はしない・“既に正しい部分”を切り分け）**：(1) 訪問者数は `const anons = new Set(selected.map(([anon]) => anon))`（app.mjs 268行）→`const visitors = anons.size`（315行）＝**anon_idを全部メモリに持つ正確な集合（EXACT）でカウント**。到達/同意/予約も `reachedFriends`/`consentedFriends`（271-275行・`store.identity` Map を1人ずつ走査）・`bookedFriends`（276行）＝全て正確な Set。(2) 結合（P9・merge受け口 460-482行）は `store.identity.set(d.anon_id, {friend_id, consented})`＝**「この匿名IDはこの実名客だ」を1本ずつ結ぶ＝個々のIDを保存しているからできる**＝**HLL（個々を捨てる）に替えた瞬間に不可能になる中核**。(3) 匿名IDは `anon_id='anon_'+Math.random()`（index.html 456行）を端末に保持＝**日をまたいでも同一人（ITP7日天井まで=P3）**＝クッキーレス日替わりハッシュの真逆＝これがあるからP15の再訪エピソード（3日に分けて来てから予約）を1人として数えられる。(4) ＝**現物は近似カウントの土俵の外＝数千人規模で正確な集合は数KB＝HLLの66,000倍のメモリ節約は無意味、かつHLL/日替わりハッシュは実名×視線×因果（この1人を辿る）と相容れない。**
- **根拠URL（機構＝S一次×2＋学術S、OSS実装＝A一次）**：
  - Redis「HyperLogLog」公式docs（S一次・12KB/0.81%/在籍判定はSetを使え） https://redis.io/docs/latest/develop/data-types/probabilistic/hyperloglogs/
  - Flajolet, Fusy, Gandouet, Meunier「HyperLogLog: the analysis of a near-optimal cardinality estimation algorithm」2007（S学術・誤差1.04/√m・調和平均） https://algo.inria.fr/flajolet/Publications/FlFuGaMe07.pdf
  - Flajolet & Martin「Probabilistic Counting Algorithms for Data Base Applications」1985（S学術・起源＝単一パス＋対数メモリ） https://algo.inria.fr/flajolet/Publications/src/FlMa85.pdf
  - ClickHouse `uniqExact()`（S一次・請求/監査/規制・小データで正確＝uniqExact推奨／`uniq()`=近似約2%） https://clickhouse.com/docs/en/sql-reference/aggregate-functions/reference/uniqexact
  - BigQuery HLL++（S一次・union-only・APPROX_COUNT_DISTINCT） https://cloud.google.com/bigquery/docs/reference/standard-sql/hll_functions
  - datasketch HLL（A・merge=レジスタmax・membership不可） https://ekzhu.com/datasketch/hyperloglog.html
  - Plausible「Unique visitor counter could be misleading」#970（A一次・UA+IP+日替わり塩・7日=7人・同意なしに人は追えない） https://github.com/plausible/analytics/discussions/970
  - 現物: loku-tuning-plugin/handoff-demo/app.mjs（268/271-276/315行＝正確な集合・460-482行＝merge=個々のID保存）／index.html 456行（anon_id持続）
- **対策案＝ガード（免疫を将来も守る歯止め・採否/優先度はDaiya/メイン・コードは触らない）**：
  - **(a) `anons.size`（315行）を「メモリ節約」で近似スケッチ（HLL/uniq）へ替えない**＝数千人規模で節約はほぼゼロ・誤差だけ増え、**在籍判定不可ゆえP9結合とP15再訪カウントが丸ごと壊れる（訪問者数は約1%ブレるだけで済むので“壊れた”と気づけない）三重の損**。「業界がEXACTを名指しする条件＝Lokuの条件」を明文化して誤った真似を先回りで止める。
  - **(b) 匿名ID（index.html 456行）を「同意回避」でクッキーレス日替わりハッシュへ替えない**＝日またぎで同一人が別人化＝**延べ来訪回数が水増しされ、P15の再訪→予約の道のりが全部“新規1回”に潰れる**。持続する匿名ID（7日=P3天井）＋同意ベースの実名friend_id昇格（P9）がLokuの背骨。
  - **(c) 近似/ID非保持が正しく効くのは匿名ロールアップ（P27・保持期間後にIDを捨てて趨勢だけ残す層）だけ**＝そこは**むしろIDを捨てたい**のでHLL的発想が合うが、**HLLは和のみ＝後からコホート交差ができない天井**を承知で（＝P27の射程・今回は新種化せず注記のみ・入力側の身元は同意ゲート/RLSで守り、匿名化は出力側P27/P25で行う切り分けを維持）。
- **検証方法**：ユニット/E2E（メイン領分・P7〜P28の境界テストと同群）。①訪問者数(315行)・結合(P9)・再訪(P15)が**正確な集合で数えられている回帰**＝将来HLL/近似へ替わっていないことを固定（“この1人が居るか・後で友だち追加したあの人か”を辿れる負のテスト）②匿名IDが**日をまたいで（ITP7日天井まで）同一人を保つ回帰**＝5日に分けて来た同一人が“延べ5回・1人”に束なる（クッキーレス日替わりハッシュ化していない）③既存の匿名分母（P21）・結合（P9）と二重計上せず冪等か。
- **優先度**：**低〜中**——**現状は免疫確認＝低**（今すぐ直す穴ではない・現物は既に正しい）。**将来の“良かれと思った改修（大規模ツールを真似た近似化・同意回避のハッシュ化）”を防ぐガードレールとして中**。実装・QA・採否はDaiya／メイン領分。**コードは触っていない。**
- **非重複**：**新種P番号なし**。P21（人の数え方＝匿名分母）/P9（結合）/P15（再訪エピソード）の**機構はそのまま、近似化/日替わりハッシュ化への歯止め注記を足すだけ**。P0〜P28＋P35 を grep＋全読し、近似カウント/カーディナリティ推定が既存種の機構に無いことを確認（第28回獲得「新機構なら新種／既存機構の正しさを原理で裏書き＝追加観点」＝seed-sprawl回避を維持：41=P3/P5・42=P1・43=P8/P12/P3/P5・44=新種P28・**45=P21/P9/P15追加**）。第42回event-time（maxマージ=CRDTだから正しい）と同じ**「機構が正しいがゆえの免疫」の“数え方”版**。
- **⚠️番人(qa-auditor)へ申し送り**：上の検証①〜③を境界テストへ。特に**①正確な集合を近似で薄めていない負のテスト（“この1人”を辿れる）**と**②身元を日替わりで割っていない回帰（延べ来訪が正しく1人に束なる）**の両輪。「正確な集合を近似で薄めない」「身元を日替わりで割らない」の2点をテストで固定。
- **⚠️物見(intel-scout)へ申し送り**：スケッチ一族（HyperLogLog/Bloom filter/Count-Min Sketch/t-digest/DDSketch）とwarehouse-native計測（BigQuery `APPROX_COUNT_DISTINCT`/ClickHouse `uniq()`）が「大規模計測の安さ」を握る＝業界の主流は“近似で安く”＝Lokuの差別化は**その主流の外側（正確な集合＋実名の道のり）**にある、という対比が続く鉱脈。
- **⚠️見廻り(lp-mimawari)へ申し送り**：「IDを保存せず数える」HLL/クッキーレス日替わりハッシュは**プライバシー計測の一手法**として語られる＝**Lokuの実名×視線×因果は入力側で身元を持つ設計ゆえ、匿名化は出力側（ロールアップP27/小セルP25）で行うのが正しい切り分け**。「入力側の身元保持が“売却・共有”や同意の射程にどう掛かるか（一人称分析は原則対象外だが実名データゆえ要確認）」は法規制判断＝見廻り領分（第35回GPC・第41回farbling申し送りの延長）。
- **位置づけ（テーマローテーション＝第44回宿題「(a)ビート2の未踏サブ」の直行消化）**：第44回(ビート3/決断面のサイレント破断=新種P28)からローテーションし、ビート2の未踏サブへ。**サーバサイド真正性(37)/保持ロールアップ(39)/event-time(42)以外の別サブ＝「近似カウント/カーディナリティ推定」は未踏サブ**。指標定義(18/19/21)・小セル(25)・書式P20・死活P22・差分P23・保持P27・reach_path各弾には戻らない。**新種を起こさずP21/P9/P15追加観点（免疫確認）**＝直近7回(39-45)＝ビート2×3(39,42,45)/ビート1×2(41,43)/ビート3×2(40,44)。起源掘り＝なぜ「人数を近似で数える」技術が生まれたか（1985 Flajolet-Martin＝DBが全IDを持てなかった→単一パス+対数メモリ→2007 HyperLogLog＝Lokuはその不便を持たない=土俵の外＝第42回event-time起源「素朴な解が壊れた所に発明・Lokuはその壊れる条件を持たない」と同構図）。

## 【2026-09-01・第46回巡回＝ビート1「計測精度の敵」単軸＝モバイル特有の計測欠落＝iOS 低電力モード（Low Power Mode）／背景タイマー間引きが計測に与える影響への免疫確認＋守るべきガード4本】＝新種P番号なし・P12（＋第26回追加観点）＋P0＋P3/P5への追加観点（目付還流・コード無変更）

**前提**：以下は**新規P番号を起こさない**。第45回宿題(2)(a)「モバイル特有の計測欠落＝iOS低電力モード/省データ/バックグラウンド制限がbeacon/visibility/計測タイマーに与える影響」を直行消化したが、**現物は低電力モード/タイマー間引きに対して系統誤差を持たない＝免疫**であり、その理由は**現物が滞在秒を「固定の刻み」でなく「実クロックの経過差 dt」で積む（index.html 343行）＝タイマー間引きの定石補正を既に実装している**から＝**機構が正しいがゆえの免疫**（第42回event-time=maxマージ=CRDT性・第45回EXACT集合と同型の第5例）。ゆえに新種でなく、**P12（第11回・可視復帰時の隠れ秒混入を dt クランプで塞ぐ＝タイマー凍結/間引きの器）＋第26回P12追加観点（dtクランプを「必須の芯」へ格上げ）／P0（第0回・離脱二段flush）／P3・P5（ITP/起源紐付け）への追加観点＝将来の“良かれと思った軽量化改修”への歯止め注記**。追記前に本ファイル全読＝**P12（可視復帰/凍結dt）・P0（離脱flush）・P3/P5（保存/起源）・P19（ペイロード軽量化）のいずれも「iOS低電力モード（前面での throttle・検出不可能）」「rAF相乗り回避」「Save-Data主戦場不在」を主題にしていない**が、扱い＝“実クロックで積む・rAFに乗せない・離脱残9%を天井として受ける・省データ分岐を足さない”は既存種の射程内ゆえ**新種を起こさない**（第41 farbling・第42 event-time・第43 letterboxing・第45 近似カウントに続く**免疫確認＝機構が正しいがゆえの免疫の第5例**）。**コードは触っていない。** 採否・優先度・実装・QAはDaiya／メイン領分。

### 【P12＋P0＋P3/P5 追加観点・第46回巡回（2026-09-01）／iOS 低電力モードは計測を系統的に狂わせない＝実クロックdtで積む・rAFに乗せない・離脱二段は91%上限に既に到達＝低電力局面向けの守るべきガード4本】新種P番号なし

- **現象（S/A＝低電力モード/タイマー間引きの機構＋現物が既に定石補正を実装）**：
  - **(1) iOS 低電力モード（LPM）が削るもの（S）**＝CPU/GPU性能低下・背景/discretionary処理停止・**前面でも requestAnimationFrame（rAF）を30fpsへ間引き＋全CSSアニメ抑制**（Popmotion/PixiJS 実装者A→traced）。加えて**背景タブでは setTimeout 自体が強く間引かれる**（250ms→30秒→5分超で毎分1回・Chrome 88以降/Safari同様=S）。**重要：LPMはJSから検出不可能**（実装者一致A＝Battery Status APIがフィンガープリント懸念で剥がされた歴史ゆえ電力状態は非開示）＝「LPMを検知して分岐する」防御は原理的に書けない。
  - **(2) 現物の芯＝滞在秒を“実クロックの経過差 dt”で積む（現物grep A・機構=S）**＝`tick()`（index.html 342-349行）は毎刻み `var now=Date.now(), dt=(now-lastTick)/1000; lastTick=now;` で**真に経過した壁時計の秒**を出し、`activeGate=(可視&&前面&&25秒以内に操作)`（346-348行）が開いている時だけ `totalActive+=dt`（349行）。**刻みが粗く/遅くなっても dt は正しい経過秒を測る**＝業界のタイマードリフト補正の定石「固定増分でなく performance.now()/実クロック差分で積め」を**Lokuは既に実装**。かつ**隠れている間は activeGate が閉じる**＝間引かれた「隠れ刻み」は元々加算対象外＝throttleとゲートが二重に守る。
  - **(3) 計測ループは setTimeout であって rAF ではない（現物grep A）**＝`setTimeout(tick,TICK)`（367行）＝**LPMの rAF 30fps 間引きの射程外**＝「rAFを使っていない」ことが偶然にも守り（第41回 Math.random が farbling対象外で anon_id が偶然免疫だったのと同構図）。
  - **(4) 離脱送信はモバイル約91%が業界最良ペア＝現物は既に採用（S/A）**＝`visibilitychange(hidden)＋pagehide` でモバイル約91%到達（Speedkit実測A）・現物 index.html 475-476行（P0）が既にこの最良ペア。**画面ロック→hidden は発火する（S）**＝省電力で画面を消しても離脱送信は走る（LPM＝ロックしがちな局面でも取りこぼさない）。**残る天井＝アプリ切替器（App Switcher）突入では visibilitychange が発火しない**（w3c/page-visibility #59・発火は「次の操作後」＝多くは来ない）・リンク遷移離脱でも Safari がスキップしうる＝**残り約9%はモバイル離脱ビーコンの原理的天井（全計測共通・Loku固有欠陥でない＝第42回 GA4 24h/72h天井裏書きと同型）**。
  - **(5) Save-Data／省データは主戦場に届かない（S・プラットフォーム不在の免疫）**＝`navigator.connection.saveData`/`Save-Data`ヘッダは**Chromium専用・WebKit（Safari/iOS/LINE内WKWebView）未実装**（WebKit bug 199101 open）＝主戦場iOSの省データ設定はページに信号を渡さない。現物は `navigator.connection` を参照0件（index.html全走査）＝二重に無関係。
- **現物確認（目付がgrep・過剰批判はしない・“既に正しい部分”を切り分け）**：(2)(3)(4)いずれも現物は既に定石側＝`dt=(now-lastTick)/1000`（343行・実クロック）／`if(activeGate) totalActive+=dt`（346-349行・隠れゲート）／`setTimeout(tick,TICK)`（367行・rAF非使用）／`visibilitychange(hidden)`＋`pagehide` の二段flush（475-476行・91%最良ペア）／per-box `activeView+=dt*coverage`（362行）。**接触点1個＝箱ごとの視線帰属（362行）は1刻みでサンプルゆえ、LPM/背景で刻みが粗いと速いスクロール間の帰属が滲みうる（総 active_sec は dt 実クロックで保存されるので保存されるが、箱レベルは粗くなる）＝第43回 letterboxing と同じ「ほぼ免疫＋決定的な微小接触点1個」**（P12/P8 の可視ゲート・サンプリングの“時間版”接触点）。
- **根拠URL（機構＝S一次＋実装者A/A→traced）**：
  - Chrome for Developers「Heavy throttling of chained JS timers（Chrome 88〜）」（S・背景 setTimeout の間引き） https://developer.chrome.com/blog/timer-throttling-in-chrome-88
  - MDN「Window: setTimeout()」背景タブのクランプ（S） https://developer.mozilla.org/en-US/docs/Web/API/Window/setTimeout
  - Popmotion「When iOS throttles requestAnimationFrame（LPMで30fps・検出不可）」（A→traced） https://popmotion.io/blog/20180104-when-ios-throttles-requestanimationframe/
  - PixiJS Discussion #7079「low power mode fps・LPMは検出不可」（A） https://github.com/pixijs/pixijs/discussions/7079
  - MDN「Navigator.sendBeacon（visibilitychange主・pagehideフォールバック）」（S） https://developer.mozilla.org/en-US/docs/Web/API/Navigator/sendBeacon
  - Speedkit「Unload beacon reliability（visibilitychange＋pagehide=91%）」（A・実測） https://www.speedkit.com/blog/unload-beacon-reliability-benchmarking-strategies-for-minimal-data-loss
  - w3c/page-visibility Issue #59「App Switcher で visibilitychange が発火しない・mobile hidden の曖昧さ」（S/A） https://github.com/w3c/page-visibility/issues/59
  - WebKit Bug 199101「navigator.connection.saveData 未実装（Feature Request open）」（S） https://bugs.webkit.org/show_bug.cgi?id=199101 ／ caniuse Save-Data（Chromiumのみ） https://caniuse.com/mdn-http_headers_save-data
  - 現物: loku-tuning-plugin/index.html 342-349行（dt=実クロック・activeGate）・362行（per-box activeView+=dt*coverage）・367行（setTimeout=rAF非使用）・475-476行（離脱二段flush）／navigator.connection 参照0件
- **対策案＝ガード4本（免疫を将来も守る歯止め・採否/優先度はDaiya/メイン・コードは触らない）**：
  - **(a) `active_sec` を実クロック dt（343行）から「固定増分カウンタ」へ替えない**＝LPM/背景で刻みが遅れた分だけ滞在秒が実際より短く出て、頑張って読んだ客ほど「浅い客」に誤診。第26回で「必須の芯」へ格上げした **P12(b) の dt クランプ（凍結明けの巨大 dt を頭打ち）** と対で、**「dt は実クロックで積む・上限クランプはするが下限で切り捨てない」**を明文化。
  - **(b) 計測 tick（367行）を requestAnimationFrame へ相乗りさせない**＝LPMは前面でも rAF を30fpsへ間引く＝省電力客だけ視線サンプルが半減し箱の読了率がその層で薄く出る。演出をリッチにする時も**計測の刻みは setTimeout（か実クロック）を保つ**。かつ**LPMは検出不可能ゆえ「検知して分岐」は書けない＝検出のいらない dt ベースだけが唯一頑健**（第26回「順序に依存せず必ず効くのはクランプ側」の検出不能局面への拡張）。
  - **(c) 離脱送信の残9%は原理的天井として「取りこぼす前提の冪等マージ（P1）＋店主説明」で受ける**＝visibilitychange＋pagehide は既に業界最良ペア（91%）＝これ以上の“発明”余地は小さい。画面ロック→hidden は発火するので**LPM局面はむしろ離脱送信を助ける**。「離脱は100%届く」と誤解して分母設計しない。
  - **(d) `navigator.connection.saveData` で省データ分岐を足さない**＝iOS/WebKit未実装＝undefined＝黙って no-op/例外＝主戦場でだけ挙動が割れる。省データ対応は**ペイロードを常に軽量に保つ（P19の芯）**で全客一律に受ける。
- **検証方法**：ユニット/E2E（メイン領分・P7〜P28の境界テストと同群）。①**低電力/背景で刻みが粗い時も active_sec が実クロック総経過で保存される回帰**＝固定増分化していない負のテスト（省電力客の長居が短く出ない）②**計測が rAF に相乗りしていない（setTimeout駆動）回帰**＝省電力客の箱サンプルが半減しない③**画面ロック→hidden で flush 発火／アプリ切替器では発火しない前提での冪等マージ（P1）**＝残9%を取りこぼしても巻き戻さない④**Save-Data 分岐を足していない回帰**（iOSでundefined参照しない）⑤箱ごとの視線帰属（362行）が粗い刻みでも総 active_sec を保存する（接触点の被害限定確認）。
- **優先度**：**低〜中**——**現状は免疫確認＝低**（今すぐ直す穴ではない・現物は既に正しい）。**将来の“良かれと思った軽量化改修（固定増分カウンタ化・rAF相乗り・saveData分岐）”を防ぐガードレールとして中**。実装・QA・採否はDaiya／メイン領分。**コードは触っていない。**
- **非重複**：**新種P番号なし**。P12（可視復帰/凍結dt）＋第26回P12追加観点（dtクランプ=必須の芯）／P0（離脱二段flush）／P3・P5（保存/起源）／P19（ペイロード軽量化）の**機構はそのまま、低電力モード（前面throttle・検出不可能）・rAF非相乗り・離脱残9%天井・Save-Data主戦場不在への歯止め注記を足すだけ**。P0〜P28＋P35 を grep＋全読し、iOS低電力モード/タイマー間引きが既存種の機構に無いことを確認（第28回獲得「新機構なら新種／既存機構の正しさを原理で裏書き＝追加観点」＝seed-sprawl回避を維持：41=P3/P5・42=P1・43=P8/P12/P3/P5・44=新種P28・45=P21/P9/P15・**46=P12/P0/P3/P5追加**）。第42回event-time・第45回近似カウントと同じ**「機構が正しいがゆえの免疫」の“低電力/タイマー”版（第5例）**＋箱帰属の接触点は第43回letterboxingと同じ「ほぼ免疫＋微小接触点1個」の型。
- **⚠️番人(qa-auditor)へ申し送り**：上の検証①〜⑤を境界テストへ。特に**①実クロック総経過で積む負のテスト（省電力で長居した客を短くしない）**と**③残9%を取りこぼしても巻き戻さない冪等マージ（P1）**の両輪。「実クロックで積む」「rAFに乗せない」の2点をテストで固定。
- **⚠️見廻り(lp-mimawari)へ申し送り**：電池状態（Battery Status API）はフィンガープリント懸念で剥がされた歴史＝**低電力状態を計測が“検知”する設計は避ける**のがプライバシー的にも正しい（＝ガード(b)の法規制側の裏付け・第35回GPC/第41回farbling申し送りの延長）。
- **⚠️物見(intel-scout)へ申し送り**：「低電力/省電力はWebに検出不可能で統一（iOS LPM/Android省電力/バッテリーセーバー）」＝計測ライブラリ界が**“実クロック＋イベント駆動確定＋復帰跨ぎ不信用”（web-vitals=Google公式の設計思想）**へ収束、という計測設計の本流が続く鉱脈。fetchLater（保留ビーコン）は依然WebKit未搭載＝当面 visibilitychange＋pagehide が最良ペア。
- **位置づけ（テーマローテーション＝第45回宿題「(2)(a)ビート1の未踏サブ＝モバイル特有の計測欠落＝iOS低電力モード」の直行消化）**：第45回(ビート2/近似カウント)からローテーションし、ビート1の未踏サブへ。**AFP(32)/CNAME・GPC(35)/consent(29)/タイマー(26=可視復帰dt)/bot挙動(22)/beacon(18-19)/広告ブロッカー(24)/真正性(37)/バウンス(38)/farbling・TCP(41)/Firefox RFP(43)以外の別サブ＝「iOS低電力モード/前面タイマー間引き/離脱送信のモバイル天井/Save-Data不在」は未踏サブ**（※第12/26回P12は“背景で凍る dt”＝今回は“前面でも起きうる検出不能の低電力throttle”＋“rAF非相乗り”＋“離脱91%天井”＋“Save-Data不在”の4点が新観点）。指標定義(18/19/21)・小セル(25)・書式P20・死活P22・差分P23・保持P27・reach_path各弾には戻らない。**新種を起こさずP12/P0/P3/P5追加観点（免疫確認）**＝直近7回(40-46)＝ビート1×3(41,43,46)/ビート2×2(42,45)/ビート3×2(40,44)。起源掘り＝なぜiOS低電力モードは生まれたか（2015年9月 iOS 9＝"battery anxiety"を1トグルに束ね背景/自動DL/アニメ/性能を削り最大約3時間延命→Lokuの計測は"電池を食う派手な動き"をしていない＝省電力の削減対象に載らない＝土俵の外＝第41 farbling/第45 HLL「その不便を持たない=土俵の外」の“電池”版）。

### 【P22＋P25 追加観点・第47回巡回（2026-09-02）／計測ツールのAI異常検知は"大N前提"で1スタジオの小Nでは見逃しか毎回誤発火に割れる＝現物が統計的異常検知を"持たない"のが小Nに正直な正解／率アラートは分母（出来高）でゲートせよ（業界定石）＝Lokuの小セル床＋率にn同伴が先取り】新種P番号なし
- **現象①＝GA4型異常検知は「ベイズ状態空間時系列＋90日履歴」前提**：GA4 Anomaly detection（support.google.com/analytics/answer/9517187・S一次）は Bayesian state-space モデルで「直近値の平常予測＋credible interval（平常の幅）」を作り、外れたら異常とラベル。学習に必要な履歴＝日次90日/毎時2週/毎週32週。sensitivity は「どの確率より下を異常と呼ぶか」のラベル基準（モデルの考え方自体は変えない）。＝**大量トラフィック＋長い履歴が前提**。
- **現象②＝率アラートは分母でゲートしないと少数で誤発火（業界定石）**：Anodot（anodot.com/blog/anodot-monitoring-and-alerting・A）＝「比率メトリクスは分母（出来高）を influencing factor にして低volume時のアラートを除外せよ。入れないと鳴らすべきでないアラートが filtering率90〜98%を占める」（件数はAnodot文脈値）。50%急落も分母10,000と25では意味がまるで違う。
- **根拠URL**：
  - GA4 Anomaly detection（Bayesian state-space・90日履歴・sensitivity＝確率しきい値）（S一次） https://support.google.com/analytics/answer/9517187
  - Analytify/Tatvic「GA4異常検知＝ベイズ90日/2週/32週の解説」（A→traced） https://analytify.io/how-to-set-up-ga4-anomaly-detection/
  - Anodot「率アラートは分母ゲート・filtering率90〜98%」（A・実装者） https://www.anodot.com/blog/anodot-monitoring-and-alerting/
  - 業界潮流：VictoriaMetrics Q1 2026「相対偏差＋business-aware controlsで誤検知削減」 https://victoriametrics.com/blog/victoriametrics-anomaly-detection-updates-2026-q1/ ／ PostHog alerts「絶対(has value)/相対(%)＋Signals異常調査」 https://posthog.com/docs/alerts
  - 現物: handoff-demo/app.mjs grep（anomal/z-score/baseline forecast/stddev/credible＝0件）／threshold（43-47・178/183行＝注視スコアのタグ規則）／cause-outcomes・change-outcomes（率 booked_rate/delta_pp・1058-1063行・母数0→result:'unknown'）
- **現物照合（当たり）＝Lokuは統計的異常検知を持たない設計が正解**：app.mjs を anomal/z-score/baseline forecast/stddev/credible で grep＝**統計的異常検知は0件**。ヒットする `threshold`（60/55）は「注視スコアがしきい値以上ならタグ付与」の決定的タグ規則（178/183行）＝異常検知しきい値ではない。`baseline/treatment`（1034-1063）はA/B効果台帳の決定的な予約率比較＝異常検知ではない。効果台帳は率を返すが既に母数0→`unknown`（1063行）＋率にn同伴（P23）＝**"率を単独で警報にしない"を構造的に持つ**。
- **対策案（免疫を将来も守る歯止め・採否/優先度はDaiya/メイン・コードは触らない）**：
  - **(a) 1スタジオ規模に統計的異常検知（ベイズ/z-score/90日履歴）を載せない**＝小Nでは credible interval が広すぎて見逃し、または履歴不足で学習不能に割れる。守りは「装置の死活（P22＝沈黙/拒否の件数化）＋小セル床（P25）＋率のn同伴（P23）」に集約。
  - **(b) 将来 P22死活監視に「率が急落」型アラートを足すなら、母数下限ゲート（直近の分母がN未満なら率アラートを出さない）を必須にする**＝Anodotの分母ゲートそのもの。母数1〜2の自然揺らぎ（1→2の倍化）を異常と誤報しない。
  - **(c) 率（booked_rate/delta_pp）は必ず母数nと一緒に出す・薄いセルは unknown で止める（既存P25/P23の精神を維持）**＝分母を無視した率単独警報を作らない。
- **検証方法**：ユニット/E2E（メイン領分・P7〜P28境界群と同群）。①効果台帳の率が**母数1〜2で単独警報にならない**負のテスト（分母ゲート）②統計的異常検知（z-score/ベイズ予測）を後付けしていない回帰③薄いセルが unknown で止まる回帰。
- **優先度**：**低〜中**——現状は免疫確認＝低（現物は既に正しい・持たない設計が正解）。将来の"良かれと思った自動異常検知の後付け"改修が小Nで誤報を量産するのを止める予防線。
- **非重複**：**新種P番号なし**。P22（計測の死活監視＝沈黙/拒否）＋P25（小セル床）＋P23（差分床＋率にn同伴）への追加観点。P0-P29＋P35 grep全読で「小Nでの異常検知しきい値の誤発火」が既存P22/P25/P23の射程内（出力側の正直さ・装置の死活）と確認＝新機構でなく追加観点（第46 P12/P0/P3/P5・第45 P21/P9/P15と同じ"大テーマは現物の既存種の射程判定→入れば追加観点"）。
- **⚠️番人(qa-auditor)へ申し送り**：上の検証①〜③を境界テストへ。特に**母数1〜2のセルで率アラートが鳴らない負のテスト**を P25（小セル）テスト群に足す。
- **⚠️物見(intel-scout)へ申し送り**：LINE LIFF v2.31.1（2026-10-07・LIFF URLの「?」クエリパラメータ処理変更＝S一次）＝決断面プラットフォームの仕様変更ニュース（P28の実例トリガー・UTM優先の app.mjs sourceLabel へ波及しうる）。あわせて計測ツール界の「静的しきい値→相対偏差＋出来高ゲート」潮流。
- **位置づけ（テーマローテーション＝第46回宿題「(2)(a)ビート2の未踏サブ＝計測ツールのAI異常検知の誤検知/しきい値」の直行消化）**：第46回(ビート1/低電力モード)からローテーション＝ビート1連続を避けビート2へ。サーバサイド真正性(37)/保持ロールアップ(39)/event-time(42)/近似カウント(45)以外の別サブ＝「異常検知しきい値/小N誤発火」は未踏サブ。免疫確認＝"何を足さないか"の守り（第41 Math.random非使用・第45 EXACT集合と同型）。採否/実装/QAはDaiya/メイン領分。

## 【2026-09-03・第48回巡回＝ビート3「決断面の移動」＝P28の新象限（追加観点・新種P番号なし）】決断面がLPの"外"へ完全移動＝session不在で予約/購入が計測範囲の外で決まる — Google音声AIエージェント予約・LINEビジネスプロフィール面内完結が「LPを1回も踏まない決断」を生む＝A/B効果台帳の分母から丸ごと欠落する型を、"面の外で決まったぶん"の可視化で守る（目付還流・コード無変更）

**前提**：**新種は起こさない＝第44回 P28（決断面プラットフォームとの計測契約サイレント破断）の"隣の象限"＝追加観点**。テーマは第47回宿題(2)(a)「ビート3の非reach_path別角度」の直行消化。**追記前に本ファイル全読＝P0〜P29（P4/P24欠番）＋P35をgrep**し、既存種の射程内であることを確認（第44 P28以来4回連続で新種なし＝45/46/47/48）。**コードは触っていない。** 採否・実装・QAはDaiya／メイン領分。

**P28との関係（同じ"決断面の移動"家族の別象限）**：
- **P28（第44回・既存）**＝「LPは踏むが source/reach_path のラベルが黙ってズレる」＝IG referrer剥がし／LINEリンク仕様変更／Meta API版切れ＝**装置は生きたまま（collect 200・値クリーン）意味だけズレる**＝mislabeled-but-present。
- **今回（第48回・追加観点）**＝「LPを1回も踏まない＝session自体が生まれない＝予約/購入が計測範囲の"外"で成立」＝**装置に何も届かない**＝absent-entirely。**P28の検知器（構成比・unknown率の分布シフト）では見えない（そもそもデータが来ない）**＝隣の象限。

**現象（S一次×2＝2プラットフォームが同時に"決断面をLPの外へ"）**：
- **① Google検索の agentic booking＝音声AIが客に代わって店へ電話予約（S一次 blog.google I/O 2026）**：home repair/beauty/pet care 等で「ask Google to call businesses on your behalf」を米国全ユーザーへ this summer 2026 展開。音声エージェントが価格・空きを突合し店のカレンダーへ直接予約を書き込む。＝**予約の決断がLPでなくGoogleの音声通話面で成立＝客はLPを開かない**。beauty名指し＝主戦場ど真ん中（現時点は米国のみ＝早期警報）。出典 https://blog.google/products-and-platforms/products/search/search-io-2026/
- **② LINEビジネスプロフィール＝予約の面内完結・26年以降に購入も（S一次 LINEヤフー 2025-10-24）**：「LINEで予約」等が面内完結、26年以降に商品購入機能追加予定＝**予約/購入がLINEの内側で閉じる＝主戦場フロー「広告→LP→LINE」のLPを経由しない**。出典 https://www.lycorp.co.jp/ja/news/release/019796/

**現物への影響（app.mjs／loku-attn.js＝コード無変更）**：
- `sourceLabel`（app.mjs 244-253行）は UTM→entry_source→referrerホスト名の順＝**すべて「LPに来訪したsessionがある」前提**。面の外の決断は `loku-attn.js` の `tick()` も `collect` も発火せず＝**sessionが生成されない**。
- A/B効果台帳（`cause-outcomes`/`change-outcomes`・1034-1063行）は **friend_id が baseline/treatment 群に入った人（＝LPに触れた人）の中での予約率**を返す。面の外で決まった予約は**両群のどちらにも現れない**＝分母にも分子にも入らず**丸ごと欠落**（P21分母欠落の"境界版"だが、原因は外部の決断面移動＝P28家族）。

**害の型**：店主のLINE管理画面/カレンダーでは予約が増えているのに、Lokuの「LP→予約」だけを見せると **「LPは効いていない」と誤読＝LP改善の効果が過小評価**。決断面がLP外へ移るほど「店の実予約総数」と「Loku計測予約数」の**ギャップが広がる**。

**対策案（Daiya/メイン領分の検討材料・コードは触らない）**：
- (a) Lokuの数字を**「LP経由の予約"のみ"を測っている」と設計上の境界として明示**し、店の実予約総数との**差＝"面の外で決まったぶん"を隠さず可視化**する（過小評価にしない）。＝"測れない"を認めて差分を見せる（第46 離脱9%天井・第42 event-time境界と同型の"原理的境界"の扱い）。
- (b) A/B効果台帳の出力に**「LP経由母集団の中での率」というラベルを一言添える**（`result:'unknown'` 1063行の"薄いセルは止める"精神＝P25 の隣）。
- (c) **新種は起こさず P28（契約破断監視）＋P25（小セル床）の射程で扱う**。将来 collect 側で「LP session を伴わない予約/購入イベント」を受ける場合は、既存の source/reach_path と別バケツ（例：`off_lp` / `platform_native`）で受け、既存の率計算の分母を汚さないこと（提案のみ）。

**検証方法（本番/実機・メイン領分）**：実運用で「店の実予約 ＞ Loku計測予約」の乖離を観測できるか。主戦場JPに①（Google日本上陸）②（LINE購入機能）が乗った時点が最初の実測機会。

**優先度：低〜中**（現時点で主戦場JPは①②とも未実運用＝早期警報段階。beauty名指しゆえ日本上陸時に中へ引き上げ）。

**反sprawl確認**：P0-P29＋P35 grep全読。決断面移動という象限は P28 が既に確保済＝本件は「LP来訪不在＝session不在」というP28の未記述サブ象限の追記＝新機構でなく追加観点。物見申し送り＝Google agentic booking / Reserve with Google 500社 / LINE Connect ONE は「決断面の内側化」の業界潮流。見廻り申し送り＝音声AIの"名乗り"表示・代行予約の景表法/特商法上の扱い（規制論点）。採否/実装/QAはDaiya/メイン領分。

---

## 追加の種（2026-09-04・目付第49回巡回からの還流）

**前提**：以下は**新規P番号を起こさない**。既実装 **P2（bot除外・UA＋挙動＝実装照合表で✅済み）** への**追加観点 第3弾**（第18回=抽象／第22回=同業OSS実数＋エージェンティックブラウザ命名、に続く）。今回は**第22回で名指しした脅威の"答え合わせ更新"**＝(1)ChatGPT Atlas撤退で勢力図が再編（Comet+Atlasの70%二強→Comet＋Chrome拡張型へ拡散）(2)UA層の素通り率が数字化（2026＝ルールベースUAフィルタの回避率60%超）(3)挙動層の物差しに業界の命名しきい値「Impossible Speed（人間には無理な速さ／honeypot）」が加わった、の3点で第22回を更新する。**第22回（Comet48.12%/Atlas21.33%・"高密度＋滞在0＋スクロール0"）と重複させない＝今回は"撤退による勢力図再編＋UA回避率の数字＋速すぎ側の追加"が新規。コードは触っていない。** テーマ＝第48回宿題(2)「直近8回B1×3/B2×3/B3×2＝次はビート1が最有力・bot除外の答え合わせ（第24/26/39/44/45/46/47/48で連続carryover）」の直行消化。

### 【P2への追加観点 第3弾（新種ではない）】エージェンティックブラウザ勢力図の答え合わせ更新＝Atlas撤退で"ブラウザ名で数える"道が死に、UA層の穴が数字化（回避率60%超）＝挙動層(suspect_bot)が唯一の恒久防御、かつ挙動は「止まりすぎ」だけでなく「速すぎ（Impossible Speed）」の両端で見る

- **現象①＝勢力図の答え合わせ＝ChatGPT Atlas 撤退で"二強"が崩れ、脅威はスタンドアロン・ブラウザから"普通のChromeの中の拡張"へ拡散（ビート1・S一次→traced）**：
  - **OpenAIが ChatGPT Atlas を2026-08-09に終了**（2026-07-09/10告知・ローンチから約9か月＝292日）。**Atlasのエージェント機能は"消えた"のでなく ChatGPT本体（Chrome拡張＋デスクトップのブラウザモード）へ移設**（OpenAI Help Center「Evolving Atlas into ChatGPT for browser-based agentic work」＝OpenAI公式一次。egress遮断ゆえ複数二次一致でtrace採用）。
  - **答え合わせの結論＝第22回の「Comet48.12%＋Atlas21.33%＝2製品で約70%」という"二強"像は再編**（HUMAN Security 2026年4月時点の内訳）：**Comet 48.12%／Claude Chrome Extension 17.33％／ChatGPT Agent 8.55%**＝ブラウザ型エージェントで観測トラフィックの約71%。Atlasの21%は本体（ChatGPTの拡張/デスクトップ）へ吸収されたと読める。
  - **⚠️新しい重要事実＝"エージェント・ブラウザを名前で列挙して弾く"手は死んだ**：Atlas撤退が示すのは**脅威が"専用ブラウザ"（まだしも名札で識別しうる）から"普通のChromeに載る拡張（Claude for Chrome/ChatGPTの拡張）"へ移る**流れ＝**もはや"どのブラウザか"では区別できない**（普通のChromeのUA・住宅IP・実JS実行）。＝第22回の「第1層(UA)も第2層(IP帯)も素通りし第3層＝挙動だけが最後の砦」が**さらに強く確定**（"既知エージェントブラウザ名リスト"を作る誘惑も否定）。
- **現象②＝UA層の穴が"数字"になった（ビート1・A/B→traced）**：2026時点で**高度botはルールベースUAフィルタを60%超の率で回避**（HUMAN Security脅威レポート・GA4 bot除外解説群経由）。「実ブラウザUAを偽装／住宅プロキシ経由／パッチ済みheadless Chromeで来る相手は、GA4のようなUA照合には"本物の客"として現れる」。＝第22回が「名札を偽る相手には無力」と定性で言った所に**"60%超の回避率"という数字が付いた**（Lokuの `BOT_UA_RE`＝固定約10語も同じ穴を持つ＝UA層は"素直に名乗る良性bot"止まり、が数字で裏書き）。
- **現象③＝挙動層の物差しに業界の命名しきい値が加わった（ビート1・B→traced）**：GA4/GTM実務の2026定石は**多層防御＝GA4＋サーバログ＋クライアント検知スクリプト＋スコアAPI**。挙動検知の具体的物差しとして**「Impossible Speed」＝人間には無理な短時間の操作（例：フォーム送信が1.8秒未満）を旗にする**＋**honeypot（人間に見えない隠しリンク＝踏んだら自動化）**＋**reCAPTCHA v3スコアをイベントストリームへ流す**。加えてHUMANは**エージェントの挙動＝「多数の操作を短い時間窓に圧縮＝高密度PV・フォーム連投・サイト横断」**と明記。
- **現物確認（目付がgrep・過剰批判せず"既に持つ強み"を名指し）**：
  - Loku の P2 は依然**UA入口除外（`BOT_UA_RE`・handoff-demo/app.mjs 19行）＋挙動フラグ `suspect_bot`（397行でセット・262行で計上停止・449-450行でタグ発火させず実名導線に乗せない隔離）＋`GET /api/attn/bot-report`（915-918行）で除外件数を可視化**＝第1層(UA)と第3層(挙動)を持ち、"黙って消さない"点は同業より一段誠実（＝当たり・第22回の評価を維持）。
  - **今回の新論点＝挙動層は現状"止まりすぎ側"に寄っている**：Lokuの人間らしさ入力＝`active_sec`（428-429行でmaxマージ＝P1）・箱ごと読了率・スクロール深度＝これらは**「関与のムラ・迷い・滞在」＝"止まっている/読んでいる"側の人間くささ**を測る。第22回対策案④も「高密度＋滞在0＋スクロール0」＝**"滞在0（止まりすぎ）"が主語**。だが現象③のエージェントは**"高密度・フォーム連投・速すぎ"＝逆に動きすぎ／速すぎ側**でも来る＝**「Impossible Speed（人間には無理な速さ・短時間の連打）」という上端のしきい値が挙動層に欠けている**。
- **根拠URL（S/A/B・egress遮断のため検索スニペット原文引用＋複数二次一致でtrace）**：
  - OpenAI Help Center「Evolving Atlas into ChatGPT for browser-based agentic work」（S一次・撤退と機能移設の公式）https://help.openai.com/en/articles/20001371-evolving-atlas-into-chatgpt-for-browser-based-agentic-work ／ 補強（撤退日8/9・告知7/9）MacRumors https://www.macrumors.com/2026/07/10/openais-chatgpt-atlas-browser-shutting-down/ ・Tech Edition https://www.techedt.com/chatgpt-atlas-to-shut-down-on-9-august-as-openai-moves-browser-features-into-chatgpt ・Wikipedia https://en.wikipedia.org/wiki/ChatGPT_Atlas
  - HUMAN Security「State of Agentic Traffic — April 2026」（A→traced・内訳Comet48.12%/Claude Chrome Ext17.33%/ChatGPT Agent8.55%・ブラウザ型で約71%）https://www.humansecurity.com/learn/blog/state-of-agentic-traffic-april-26/
  - UA回避率60%超（HUMAN脅威レポート経由・A/B→traced）＝GA4 bot除外解説群：Specificity「2026 Precision Audit」https://specificityinc.com/digital-marketing/how-to-identify-bot-traffic-in-google-analytics-the-2026-precision-audit/ ／ adsafee「GA4 Bot Filtering: How It Works & Where It Fails」https://adsafee.com/blog/en/google-analytics-bot-filtering/
  - Impossible Speed（<1.8秒）/honeypot/reCAPTCHA v3スコア注入（B→traced）：Specificity（上記）／reCAPTCHA v3 docs（S一次・0.0〜1.0スコア）https://developers.google.com/recaptcha/docs/v3
  - 現物: loku-tuning-plugin/handoff-demo/app.mjs 19/262/386/397/428-429/449-450/915-918行
- **対策案（射程を絞る・新種P番号は起こさない・採否はDaiya/メイン判断）**：
  - **①【第22回から継続・強化】"エージェントブラウザ名リスト"を作らない**：Atlas撤退が証明したとおり脅威はブラウザ名で列挙できない（拡張化・本体吸収で流動）。**第1層(UA)の強化は"素直に名乗る良性bot"の鮮度維持まで**に留め、**エージェント検知は挙動層に一本化**する（誤った方向＝UA/ブラウザ名の追いかけっこに労力を割かない）。
  - **②【新・本命】挙動フラグ `suspect_bot` の判定を"両端"にする**：現状の**「滞在0＋スクロール0＝止まりすぎ」**（下端）に加え、**「Impossible Speed＝短時間窓に不自然な高密度の collect/イベント＝速すぎ・詰めすぎ」**（上端）を明示条件に追加。Lokuは既に**`active_sec`（実クロック滞在）と箱別読了・スクロール深度**を持つ＝**"人間の関与にはムラ・間・迷いがある"を両端から測れる**＝速すぎ/詰めすぎ側の入力も既存データで賄える。＝**素のPV計測より、この"ふるまいで見分ける"波に構造的に強い**（reCAPTCHA v3の系譜＝起源掘り第49回）。
  - **③【任意】honeypot 的な"人間に踏まれない仕掛け"**：人間には見えない隠し要素/経路への collect を `suspect_bot` の補助信号にする案（実装の重さと主戦場LINE内WebViewでの副作用は要検討＝メイン判断）。
  - **④【第22回から継続】第2層＝クラウド/データセンターIP帯の隔離**（VPN許可リスト併用で全弾き回避）＝住宅IPで来るエージェントには効かないが、素朴なサーバ発botには効く。**IP判定は送信元IPを条件に使う＝見廻り申し送り（下記）。**
- **検証方法**：実機/ユニットE2E（メイン領分・1スタジオ目本番化時・P7〜P28の境界テスト群と同群）。①**負のテスト＝速すぎ判定で"本物のヘビー閲覧客/短時間に何度も箱を切り替える回遊客"を誤隔離しない**か（Impossible Speedのしきい値は人間の下限より十分下に置く＝reCAPTCHA v3の"binary判定は誤爆多"教訓を踏襲）②止まりすぎ（滞在0＋スクロール0）と速すぎ（高密度・短時間窓）の両端でエージェント来訪が `suspect_bot` へ隔離され `bot-report` に件数が残るか③正規のモバイル実機客（LINE→LP・迷い/間/ムラあり）が素通りするか④UA偽装エージェントが第1層を素通りしても第3層で捕まるか⑤P0離脱二段/P1単調増加(active_sec 428-429)/P2既存隔離と二重に走らず冪等か。
- **優先度：中〜低（P2のenrichment）**。エージェンティックブラウザは撤退・拡張化で"UA/IPで数える"手が完全に無効化＝**挙動層の質だけが数字の信頼度を守る**ため②は中（現状の"止まりすぎ"片端だけだと速すぎエージェントを取りこぼす）、①③④は精度refineで低〜中。実装・QA・採否・優先度はメイン領分／Daiya。
- **⚠️見廻り（lp-mimawari）へ申し送り**：④第2層のIP判定は**送信元IPアドレスを条件に使う**＝個人情報/プライバシー（IPの扱い・保存期間）の論点（第18/22回申し送りの再掲・継続）。加えて honeypot／reCAPTCHA v3スコア取得は**外部サービスへの信号送出・同意設計**が絡みうる＝可否は法規制領分。
- **⚠️物見（intel-scout）へ申し送り**：ChatGPT Atlas撤退（スタンドアロンAIブラウザ→本体吸収）＝「AIブラウザは"製品"でなく"OS/本体の機能"へ収斂する」業界潮流の一例（Claude for Chrome拡張・ChatGPTデスクトップのブラウザモードも同型）。
- **位置づけ（テーマ＝ビート1 bot除外の答え合わせ・単軸）**：第48回宿題(2)(a)を直行消化。テーマ履歴＝決断面移動(第48)→**bot除外答え合わせ(第49)**。交差フロンティア(P13〜P18)・reach_path各弾には戻らず。新種は起こさず第22回P2追加観点の"答え合わせ更新"に留める（第44回P28以来、新種なしを5回維持＝seed-sprawl規律）。起源掘りは reCAPTCHA v3（2018・関門→ふるまいの点数化）を選び、"なぜ挙動層が最後の砦か＝人間の完璧でなさ(遅さ・迷い・ムラ)が最後の署名／だが人間を真似る相手には点数方式も脆い"の歴史的根拠とした（第22回"botの自己申告"起源の続編＝名乗り→ふるまい→ふるまい模倣、の第三幕）。

### 【P1／P0／P19 追加観点・第50回巡回（2026-09-05）／計測SDKの"配送保証"＝「at-least-once（1回以上必ず届ける）＋冪等なconsumer＝実質exactly-once」がビート2の世界共通の正解＝Lokuの `Math.max` スナップショット冪等は、業界が要求する messageId 重複除去表を持たずに同じ効果を最も頑健な形で達成済み】新種P番号なし
- **現象（免疫確認＝"持つ正しさ"）**：計測SDK各社は「配送を1回だけ」を諦め、「1回以上届ける＋受け口で重複を潰す」に収斂。潰し方＝1通ごとの背番号（messageId/UUID）＋重複除去表。Segment＝messageIdで除去・**24時間**分保持／RudderStack＝messageIdで除去・**7日窓**・窓超過やサーバ増減時は保証不可（"exactly-onceを目指すが保証できない条件がある"と自認）／PostHog（OSS）＝UUID+event+timestamp+distinct_idで自動除去・"冪等が要るときはUUIDを付けよ"。設計原理＝Microsoft「Idempotent Consumer」／Brave New Geek「You Cannot Have Exactly-Once Delivery」＝**「at-least-once＋冪等consumer＝effectively exactly-once（二将軍問題ゆえ配線で1回は不可能・効果で1回を買う）」**。**Lokuは既にこの"冪等consumer"を実装済み**＝P0離脱二段flush（visibilitychange＋pagehide＝1回以上送る・index.html 461-476行）＋app.mjs受け口が `sess.active_sec=Math.max(既存,新値)`（429行）・箱別 active_view/engagement/revisits も `Math.max`（443-445行）＝**同じスナップショットが何回届いても結果不変**。**現物grep＝`messageId/uuid/dedup` は0件＝業界が"要る"と言う重複除去表（7日で期限切れ・増設で穴）を持たずに実質exactly-onceを成立＝"素朴でなく正解の先取り"（第47「持たない正しさ」＝grep 0件を意図的な設計判断へ格上げ／第45「業界公認の正しさを現物が先取り」の配送保証版）**。
- **根拠URL（S/A→traced・egress遮断ゆえ検索スニペット原文＋複数一致でtrace採用・URL保持・数字は原文表現のまま）**：
  - Segment「Handling Duplicate Data」（S一次）https://segment.com/docs/guides/duplicate-data/ ＝"deduplicate ... on the event's messageId ... stores at least 24 hours' worth of event messageIds"／"at-least-once delivery with a consumer that ignores duplicates ... effectively exactly-once"
  - RudderStack「Event Deduplication」（S一次）https://www.rudderstack.com/docs/user-guides/administrators-guide/deduplication/ ＝"ACK is missed ... it retries ... leads to event duplication"／"dedup window of 7 days"／"cannot guarantee ... when ... server nodes are scaled up or down"
  - PostHog「Ingestion warnings / capture」（S/A OSS）https://posthog.com/docs/data/ingestion-warnings ＝"same UUID, event name, timestamp, and distinct_id ... de-duplicated"／"UUID should be set when you need idempotency"
  - Snowplow JS Tracker「Configuring how events are sent」（S一次）https://docs.snowplow.io/docs/sources/trackers/javascript-trackers/web-tracker/configuring-how-events-sent/ ＝localStorageキュー・retryで at-least-once・40000バイトPOST上限・bufferSize
  - Microsoft「Idempotent Consumer」（S）https://learn.microsoft.com/en-us/azure/architecture/patterns/idempotent-consumer ／ Brave New Geek「You Cannot Have Exactly-Once Delivery」（A・実装者一次）https://bravenewgeek.com/you-cannot-have-exactly-once-delivery/
- **対策案（新種を起こさない＝P1/P0/P19 の追加観点＝"やらないことリスト"の明文化。実装・採否はDaiya/メイン領分）**：
  - **(あ)【本命ガード】collect/booking/merge の payload を"単調スナップショット"のまま保つ**＝「予約を＋1する」「操作/箱接触を1件ずつ append する」等の**増分/追記型イベントを at-least-once 経路（sendBeacon）に載せない**。載せた瞬間、再送で二重計上＝そこで初めて messageId＋重複除去表が"必須"になる（RudderStackの7日窓・増設gapという業界の脆さを輸入する羽目に）。**どうしても増分イベントが要るなら、その1本にだけ冪等キー（messageId/UUID）＋短命な重複除去表を付ける**（`Math.max` スナップショットには不要）。bookingは「人ごとに予約有無/粗ティアのスナップショット」(P10/P11)＝set/maxで冪等＝"予約イベントを1行append"設計に変えない。
  - **(い)【反射的に足さないガード】離脱直前の取りこぼし（第46回で「業界最良ペアで約91%到達・残り約9%は原理的天井」と確定）を localStorage 再送キュー（Snowplow定石）で塞ごうとしない**＝(1) ITPが script-writable storage を7日で消す(P3)＝キュー自体が揮発、(2) 貯めた古いスナップショットは `max` なら無害だが複雑さだけ増える。**9%は"直す穴"でなく"天井"として冪等マージ＋店主説明で受ける**（過小評価は「面の外/離脱ぶんを差分で見せる」第48回の型で誠実に扱う）。
  - **(う)【P19再確認】`navigator.sendBeacon` の返り値(false＝キュー溢れ/64KiB超)を見て `fetch(keepalive:true)` へフォールバック**（既存P19種）＝配送保証の観点でも「送れたか」の検知に価値。ペイロードは軽量スナップショットに保つ（Snowplowの40KB POST上限教訓）。
- **検証方法**：①**冪等回帰**＝同一スナップショットを2回 collect しても `active_sec`/箱別値が動かない（P1既存QA群と同群）。②**将来改修の番犬＝負のシナリオを赤テスト化**＝booking/操作を"増分化＋冪等キー無し"にしたら二重計上が検出される禁止テスト（境界を跨いだ瞬間に鳴る）。③再送キューを足していない（localStorage 非依存）回帰。実機/ユニットE2E＝メイン領分・1スタジオ目本番化時・P7〜P28境界群と同群。
- **優先度：中（②の"禁止テスト"は将来の踏み外し防止に効く＝安価な保険）〜低（①③は現状の冪等が既に成立）**。**コードは触っていない。**
- **位置づけ（テーマ＝ビート2 計測・分析技術・未踏サブ＝配送保証/exactly-once・単軸）**：第49回宿題(2)(a)を直行消化（直近ビート1が4/9で最厚→ビート2へローテーション）。テーマ履歴＝bot答え合わせ(第49)→**配送保証/冪等(第50)**。第44回P28以来6回連続で新種P番号を起こさず（45/46/47/48/49/50）＝規律維持。P0-P29+P35 grep全読で射程内（P1冪等マージ＋P0離脱二段＋P19 beacon返り値の追加観点）＝新機構でないため追加観点。**⚠️見廻り申し送り**：将来 localStorage 再送キューを足す場合のみ"端末保存の期間/同意"が論点化（今回は"足さない"提案ゆえ発生せず・先回りのみ）。

---

### 【P28 追加観点・第51回巡回（2026-09-06）／ビート3「決断面の移動」＝非reach_path角度＝GBP「Social Media Updates」カルーセル＝店のSNS投稿がGoogleの面の中に取り込まれる"計測が構造的に届かない決断面"＝計測契約サイレント破断(P28)の新実例】新種P番号なし
- **現象（P28新実例）**：Google が店のInstagram/Facebook/TikTok等の**最近の投稿を、GBP（Googleビジネスプロフィール）パネルの住所・電話・レビューの下にカード列（カルーセル）で自動表示**する「Social Media Updates」を展開中（2025後半開始→2026拡大・**地域/言語ごとに順次ロールアウト**）。店はネットワークを繋ぐだけで**どの投稿を出すかはGoogleが選ぶ**。決定的な点＝**Google公式ヘルプが「Googleは現時点でソーシャルメディアリンクの成果指標・クリック計測を提供しない（does not currently provide performance metrics or click tracking for social media links）」と明言**＝**カルーセル内の閲覧・クリック・そこからの来店/予約はLokuも店主も原理的に知れない計測ブラインド**。カルーセル経由の来訪は**UTMなし・referrer＝google.com（またはSNSのホスト名）**＝現物 `sourceLabel(sess)`（app.mjs 244-253行）はUTM優先（245行）→無ければreferrerホスト名（249-250行）ゆえ**"google"/"referral"に丸まる＝"Instagram経由の検討"が"Google経由"や"direct"に黙って化ける**。しかも地域展開ゆえ**source構成比が施策と無関係にじわっとズレる**＝P28（外部の決断面がリンク/仕様を変え、collect 200・拒否0・値クリーンのまま構成比が黙ってズレる）の典型＋第48回「LP外完結＝session不在＝分母欠落」の新しい入口（カルーセル→GBP予約/電話で完結）。
- **根拠URL（S一次＝Google公式ヘルプ／現象の展開規模はB業界報道→複数一致でtrace・数字は作らない）**：
  - Google Business Profile ヘルプ「Manage your social media links」（**S一次**）https://support.google.com/business/answer/13580646 ＝"add one link per platform"／"Some Business Profiles may show social media links automatically if they meet certain requirements"／**"Google does not currently provide performance metrics or click tracking for social media links"**
  - Search Engine Journal「Google Integrates Social Media Posts Into Google Business Profiles」（B→traced）https://www.searchenginejournal.com/google-integrates-social-media-posts-into-google-business-profiles/510806/
  - Search Engine Land「Google Business Profiles to let you manage your social links」（B→traced）https://searchengineland.com/google-business-profiles-to-let-you-manage-your-social-links-430766
- **対策案（新種を起こさない＝既存P28の3本＋P11/P13(c)の射程内。実装・採否はDaiya/メイン領分・コードは触っていない）**：
  - **(a)【背骨の明文化】UTM/lt_src優先を背骨として保つ**（app.mjs 245行のUTM優先・413-424行の `lt_src/lt_ad→utm` 正規化・utm明示時はutm優先の既存ロジックは正しい）＝**店が制御できる導線（GBPプロフィール→SNS→bio先のリンク等）には `lt_src` を必ず載せる**。**ただしGoogleが選ぶ投稿のリンク自体には店がUTMを差し込めない＝制御の限界を正直に記録**（referrerホスト名を主役にしない・第44回P28②）。
  - **(b)【P28検知器＝分布シフト監視】source構成比・unknown率の分布シフト監視**に、**GBPカルーセルの地域展開を外部changelogアンカーとして台帳固定**（Meta v20=2026-09-24／v26.0の47コマースendpoint一括ブロック／LIFF v2.31.1=2026-10-07 と同じ"計測契約の外部アンカー"棚）。施策外の緩やかなズレ（地域展開型）を拾えることが肝。
  - **(c)【正直な過少】Google面経由のSNSは推測で"instagram"や"organic_search"に寄せず、正直にunknown/referralで立てる**（第44回P28②正直ラベリング＋P11(c)/P13(c) off-LP unknown＝"数字を作らない"の安全側）。カルーセル→GBP予約/電話のLP外完結は**session不在＝分母欠落として正直に見せ、店の実予約総数との差分を"面の中/外で決まったぶん"として可視化**（第48回の型）。
- **検証方法（負のテスト・メイン領分）**：①**UTM無し・referrer＝google/instagram の来訪が推測で"instagram"へ寄らずunknown/referralで立つ**負のテスト（広告/SNS経由を自然流入や特定SNSに化けさせない＝"数字を作らない"の回帰）。②source構成比の分布シフト監視が**GBPカルーセル展開のような"施策外の緩やかなズレ"を拾える**か。③LP外完結（カルーセル→GBP予約/電話）を**session不在＝分母欠落として正直に見せる**（店の実予約総数との差分可視化・第48回射程）。実機/ユニットE2E＝1スタジオ目本番化時・P7〜P28境界群と同群。
- **優先度：中（早期警報＝面がどこに移っても測るという定義に直結／JP展開時期は未確定ゆえ実装は監視設計から）**。**コードは触っていない。**
- **位置づけ（テーマ＝ビート3 決断面の移動・非reach_path角度・単軸／新種を起こさない規律）**：第50回宿題(2)(a)「直近ビート2が最厚(4)＝ビート2回避・最有力ビート3の非reach_path別角度＝決断面のUI変化検知＝P28別実例」を直行消化。テーマ履歴＝配送保証(第50)→**GBP Social Media Updatesカルーセル(第51)**。**P0-P29＋P35 を grep＋全読し、新機構でなく既存P28（決断面プラットフォームとの計測契約サイレント破断）の新しい"具体例"＋P11/P13の off-LP unknown 射程内**＝**第44回P28以来7回連続で新種P番号を起こさず（45/46/47/48/49/50/51）**＝反sprawl規律を維持（reach_path各弾20/23/27/30/36/40には戻らず、その健全性監視というメタ層＝非reach_path角度を厳守）。起源＝Google Universal Search（2007・店の社会的証明まで自分の面へアグリゲートする20年重力の最新形）。採否/実装/QAはDaiya/メイン領分。

## 追加観点（2026-09-07・目付第52回巡回からの還流）

### 【P0＋P19 追加観点・第52回巡回（2026-09-07）／送信取りこぼしに“回線状態（オフライン離脱）”の軸を足す＝主戦場iOSは救済の業界標準（Background Sync API）を構造的に持てない天井＝P1部分免疫の境界を正しく引く】新種P番号なし

- **現象（S/A＝離脱送信は“電波がある前提”で組まれ・平常時でも約2割落ち・オフラインは救済不能）**：
  - **(1) sendBeaconは“撃ちっ放し”＝電波なし時の配送は仕様上ベストエフォート（S一次）**＝`navigator.sendBeacon()` は「ユーザーエージェントが送信キューに載せられたら true」を返すだけで成功/失敗コールバック無し。ペイロード上限64KiB超は false（＝P19の射程）。だが**「電波が無い時どう振る舞うか」は仕様に明記が無く実装依存**＝キューに載っても（true でも）ネット復帰しないままページ破棄で消える（MDN=S）。
  - **(2) 平常時でもモバイル離脱送信は約2割落ちる（A実測）**＝Nic Jansma（Akamai・boomerang作者）実測で**離脱系4イベント全登録＋sendBeaconでも到達≈82.9%**（残り約17〜30%は端末側で落ちる）。Speed Kit / Volument 独立実測も「beacon対応を名乗るブラウザの約30%がページ閉時に配送失敗」と同水準。モバイルの**スワイプ終了/別アプリ切替でコールバック不発**も既知。この平常欠測の上に主戦場特有の**移動中オフライン離脱**が積み増しになる。
  - **(3) 救済の業界標準（Background Sync API）はSafari/WebKit/iOS未対応＝主戦場で構造的に使えない（caniuse S）**＝オフライン失敗を**オンライン復帰まで預かって自動再送**するのが Background Sync API（Service Worker＝ページより長生きの常駐係が復帰を待ち指数バックオフで再送）。`workbox-google-analytics` は「まさに計測の欠測補填」でこれを土台に使う定石（Chrome for Developers S/A）。だが**Safari/WebKit/iOSは2026時点で未対応・実装見込みも無し**＝iOS上の全ブラウザ（Chrome for iOS含む＝全部WebKit）で使えない。
  - **(4) クライアント側は“回線状態そのもの”も主戦場iOSで盲（S）**＝`navigator.connection.saveData`／Network Information API（回線種別・省データ検知）も**Safari/iOS未対応**（Chrome/Android系のみ・MDN S）＝Lokuは離脱前に「今オフライン/回線弱」をiOSで事前検知して先撃ちする窓すら持てない。サーバ側 `Save-Data` リクエストヘッダだけが唯一届く窓。
- **現物確認（目付がgrep・過小評価も過剰評価もしない）**：(1) `flush()`（index.html 469-473行）は `navigator.sendBeacon(FLUSH_ENDPOINT, Blob)` を `try/catch` で**1回撃つのみ**・返り値未チェック（＝P19未実装の既知テンション）・online/offline/再送処理なし。(2) 撃つタイミングは `visibilitychange(hidden)`＋`pagehide`（475-476行）のみ＝**セッション途中の定期ネット送信は無い**（`tick()` 342行＝端末内カウンタ更新だけ・ネット送信しない・`setTimeout(tick,TICK=200)` 367行）。(3) ＝**「送信タイミング正・ペイロード非溢れ・なのに電波なし」のオフライン離脱はP0（いつ送るか）にもP19（溢れfallback）にも入らない射程外**。
- **免疫の境界（P1が与える“部分免疫”＝過小評価しない）**：受け口は**単調増加マージ（P1＝値は高い方を採る・冪等）**ゆえ途中スナップショットが何度飛んでも巻き戻らない。そして `visibilitychange(hidden)` は**最終離脱だけでなく毎回のタブ切替（LINEトーク切替・ホーム復帰）で発火**＝**セッション中に一度でもオンラインでタブ切替すればそのスナップショットは bank 済み＝後のオフライン離脱は“最後の差分”しか失わない**。＝完全消失は**「一度もオンライン切替せず・単一ビュー・オフライン終了」の狭い帯**に絞られる（主戦場のLP1枚完結×移動中でこそ厚くなりうる＝過信も禁物）。
- **根拠URL（機構＝S一次、実測＝A、支持表明＝S）**：
  - MDN「Navigator: sendBeacon()」（S一次・fire-and-forget/64KiB/キュー載せ true・電波なし時は非規定） https://developer.mozilla.org/en-US/docs/Web/API/Navigator/sendBeacon
  - Nic Jansma「Beaconing in Practice: An Update on Reliability and the Pending Beacon API」（A実測・4イベント登録でも到達≈82.9%） https://nicj.net/beaconing-in-practice-an-update-on-reliability-and-the-pending-beacon-api/
  - Speed Kit「Unload beacon reliability: Benchmarking strategies for minimal data loss」（A→traced） https://www.speedkit.com/blog/unload-beacon-reliability-benchmarking-strategies-for-minimal-data-loss
  - Volument「Navigator.sendBeacon() is broken」（A→traced・閉時失敗≈30%） https://volument.com/blog/sendbeacon-is-broken
  - caniuse「Background Sync API」（S・Safari/iOS未対応） https://caniuse.com/background-sync
  - Chrome for Developers「Retrying requests when back online（Workbox）」（S/A・workbox-google-analyticsが土台に使用） https://developer.chrome.com/docs/workbox/retrying-requests-when-back-online
  - MDN「NetworkInformation」（S・Safari/iOS未対応） https://developer.mozilla.org/en-US/docs/Web/API/NetworkInformation
  - MDN「Web Background Synchronization API」（S一次・deferred until stable connectivity） https://developer.mozilla.org/en-US/docs/Web/API/Background_Synchronization_API
  - 現物: loku-tuning-plugin/index.html 469-476行（sendBeacon1回・二段離脱のみ・定期送信なし）／342/367行（tick=端末内のみ）
- **対策案＝新機構でなくP0/P19/P22の射程内・“正直な天井”と“安い保険”の2本（採否/優先度はDaiya/メイン・コードは触らない）**：
  - **(a) 正直な天井の注記（最優先・コード変更ほぼ不要）**＝完全性/死活メトリクス（P22の隣）に「オフライン離脱による欠測は主戦場で構造的に一定割合存在し、単一ビュー×移動中は丸ごと欠けうる」を天井として明記＝**完全性の低下を“客減/関与低下”と誤読させない・因果（causal.mjs）入力の偏り（移動中セグメントの系統的欠測）を店主に開示**。第42回event-time/第46回離脱9%天井/第48回LP外完結と同型の「測れないを認めて差分を見せる」の回線状態版。
  - **(b) サーバ側 `Save-Data` リクエストヘッダの記録（安い保険）**＝クライアントは回線状態がiOSで盲ゆえ、collect受け口で `Save-Data` ヘッダを死活/欠測の文脈として1カウント残す（P22拒否カウンタと同じ棚）＝“省データ/低回線環境の来訪比率”の粗い窓（数字を作らず・存在の可視化のみ）。
  - **(c) 自前再送キュー（localStorage/IndexedDB）は“軽率に足さない”歯止め**＝Background SyncがiOSに無いための代替だが、**P3（ITP7日揮発）でキューごと purge されうる＋未送信ペイロード常駐は同意再燃（見廻り領分）**＝救済が救済されない入れ子構造。足すなら「揮発前提の短命バッファ＋P1冪等前提」の設計レビューが先。
- **検証方法（負のテスト・メイン領分・P7〜P28の境界テストと同群）**：①機内モード（オフライン）でLP1ビュー閲覧→アプリスワイプ終了で、**そのセッションが欠測しても後続オンライン来訪の集計/因果を汚さない**か（欠測＝ゼロで正直に立つ・他人の数字に混ざらない＝“数字を作らない”の回線状態版）②オンラインでタブ切替→その後オフライン離脱で、**P1マージにより切替時点スナップショットが残り巻き戻らない**部分免疫の回帰③`Save-Data` ヘッダ記録を足してもP0離脱二段/P1マージ/P20 allowlist/P26来歴と冪等か④自前キュー実験時は**ITP7日 purge 後に二重計上/孤児化しない**負のテスト。
- **優先度**：**中〜低**——早期警報／実装は(a)天井注記が最優先で最軽量（コードほぼ不要）・(b)は数行・(c)は要設計レビューで後回し。実装・QA・採否はDaiya／メイン領分。**コードは触っていない。**
- **非重複**：**新種P番号なし**。P0（離脱二段＝いつ送るか）/P19（返り値false→fetch fallback＝ペイロード溢れ）の**機構はそのまま、「回線状態（オフライン）」という第3の軸と、P1が与える部分免疫の境界注記を足すだけ**。P0〜P28＋P35 を grep＋全読し、「オフライン離脱/Background Sync/回線状態」が既存種の機構に無いことを確認（第28回獲得「新機構なら新種／既存機構の正しさ・射程を原理で裏書き＝追加観点」＝seed-sprawl回避を維持）。直近＝44=新種P28・45=P21/P9/P15追加・46=P12低電力追加・47=P22/P25/P23追加・48=P28別実例・49=P2追加・50=P1/P0/P19追加・51=P28別実例・**52=P0/P19追加**＝第44回P28以来**8回連続新種なし**。第42回event-time（maxマージ=CRDTだから正しい）と同じ「機構が正しいがゆえの免疫」の“回線状態”版（免疫確認第5型＝部分免疫の境界を正しく引く）。
- **⚠️番人(qa-auditor)へ申し送り**：上の検証①②③④を境界テストへ。特に**①オフライン欠測が後続オンライン来訪の集計・因果を汚さない負のテスト（欠測＝ゼロで正直に立つ）**と**②オンライン切替後のオフライン離脱でP1マージがスナップショットを保持する部分免疫の回帰**の両輪。完全性/死活メトリクスが「オフライン欠測の天井」を“客減”と取り違えず注記付きで見せるかも。
- **⚠️物見(intel-scout)へ申し送り**：業界潮流＝**離脱送信の到達率は計測業界が10年かけても8割台で頭打ち＝業界は“1発完璧”を諦め「多重化＋冪等受け口＋再送キュー」の3点セットへ**。Background Sync API（オフライン再送の標準）はPWA体験のために生まれ計測補填は副産物ゆえ、AppleがiOSに載せない＝計測目的の再送も巻き添えで不可能＝「計測のためだけの機構は主要ブラウザで後回し」の慢性的弱さの一例。次世代の Pending Beacon / fetchLater（WebKit未搭載＝watchlist）が“配送をブラウザに預ける”次の一手。
- **⚠️見廻り(lp-mimawari)へ申し送り**：オフライン救済で自前再送キュー（localStorage/IndexedDB）に未送信ペイロードを常駐させる案が出た場合、**“未送信の計測データの端末内保持”が同意設計の論点**になりうる（P3のITP7日揮発が図らずも保持期間の上限として働く側面あり）。「オフライン欠測を再送キューで埋める」判断が出た時は法規制レビュー必須（第35回GPC・第41回farblingの延長）。
- **位置づけ（テーマローテーション＝第51回宿題「(2)(a)ビート1の未踏サブ」の直行消化）**：第51回(ビート3/GBPカルーセル=P28別実例)からローテーションし、ビート1の未踏サブへ。AFP(32)/CNAME・GPC(35)/consent(29)/タイマー(26)/bot挙動(22)/beacon溢れ(18-19)/広告ブロッカー(24)/真正性(37)/バウンス(38)/farbling・TCP(41)/Firefox RFP(43)/低電力(46)/bot答え合わせ(49)以外＝**「モバイル特有の送信取りこぼしの回線状態の軸（オフライン離脱）」は未踏サブ**（P0/P19は“いつ送るか・ペイロード溢れ”で回線状態は未踏）。直近11回(42-52)＝ビート1×4(43,46,49,52)/ビート2×4(42,45,47,50)/ビート3×3(44,48,51)。起源掘り＝なぜBackground Sync APIが生まれたか（Webの送信は「ページ生存×オンライン」の二重前提→モバイルで両方壊れた→sendBeacon2014が“ページが死ぬ半分”を、Service Worker+Background Sync2015が“電波が無い半分”を担当→AppleがiOSに後者を載せず主戦場は片半分を構造的に持てない＝第42回event-time起源と同構図「素朴な前提が壊れた所に発明・Lokuの主戦場はその発明を持てない天井」）。

## 【2026-09-08・第53回巡回＝ビート2「計測・分析技術」＝OSS/CDP計測のスキーマ進化・イベントバージョニング・後方互換＝P20の"時間軸(Loku自身の版進化)"の顔（追加観点・新種P番号なし）】collect受け口が"Loku自身のLP改修(box_key語彙の追加/改名/削除)"で旧新ペイロード同居し集計が黙って割れる穴を、業界のSchemaVer/reader-writer schema/additive-only/event_versionで守る（目付還流・コード無変更）

**前提**：**新種は起こさない＝第28回 P20（入口のスキーマ検証＝box_key を宣言済み箱に照合・未知キーは (other) へ畳んで件数可視化・boxes 本数上限・任意 schema_version）への追加観点**。テーマは第52回宿題(2)(b)「ビート2 OSS計測スキーマ進化/イベントバージョニング（今回は解禁可）」の消化（(a)ビート3=決断面UI変化は新鮮なS/A主役を欠き＝IGキャプション内リンクは2026-03初出のまま全体展開なし・ビジネスプロフィール除外＝主戦場影響小＋P28は44/48/51で3回連続ゆえ「毎回同じテーマを繰り返さない」鉄則回避のため見送り）。**追記前に本ファイル全読＝P0〜P29（P4/P24欠番）＋P35をgrep**し、既存P20の射程内であることを確認（第44回P28以来9回連続で新種なし＝45/46/47/48/49/50/51/52/53）。**コードは触っていない。** 採否・実装・QA・しきい値KはDaiya／メイン領分。

### 【P20 追加観点・第53回巡回（2026-09-08）／ビート2「計測・分析技術」＝スキーマ進化の"時間軸"】collect受け口の box_key スキーマを、Loku自身がLP(index.html)を改修して箱語彙を変える時に旧新同居で黙って割れないよう、業界のスキーマ進化定石（改名しない・版番号を同梱・入口で照合し件数可視化）を運用規律として明文化する
- **現象（P20の時間軸の顔）**：第28回P20は「入口で box_key を宣言済み箱に照合せず何でも受ける＝ある瞬間のスキーマ非検証」＝**静的な穴**。今回足す観点＝**「Loku自身がLP(index.html)を改修して箱の語彙を追加/改名/削除する時、旧版SDKと新版SDKの送信が受け口に同居し、集計が黙って別キーへ割れる」＝時間軸(版の進化)の穴**。現物 `collect` 箱ループ（app.mjs 434-447行）は `if (typeof b.box_key !== 'string') continue;` の**型チェックだけ**で box_key を無検証にキー化（438行 `${anon_id}::${box_key}`）＋`boxList` 本数無上限。＝箱を `hero`→`hero_v2` に改名すると旧 `hero` の履歴が別キーとして孤児化し、レポート（宣言箱だけ読む）から新旧どちらかが黙って消える。collect 200・拒否0・値クリーンのまま集計が割れる＝P22(死活監視)の射程外（P28外部契約破断の"内部起因(自分がLPを変える)"版＝どちらも沈黙して割れる同型）。
- **根拠URL（S一次/A・確認日2026-09-08）**：
  - Snowplow「SchemaVer」https://docs.snowplow.io/docs/api-reference/iglu/common-architecture/schemaver/ ・「Versioning schemas」https://docs.snowplow.io/docs/fundamentals/schemas/versioning/ （S・major=型変更/必須追加=破壊的・patch=任意追加=後方互換・過去版を全保持）
  - Confluent「Decoupling Systems with Kafka, Schema Registry and Avro」https://www.confluent.io/blog/decoupling-systems-with-apache-kafka-schema-registry-and-avro/ （S・writer schema(書いた時)とreader schema(読む側)を分け既定値/aliasで食い違い吸収＝送信側と集計側が別々にデプロイ=旧新同居前提）
  - Segment Protocols「Schema Configuration」https://www.twilio.com/docs/segment/protocols/enforce/schema-configuration ・RudderStack「Tracking Plans」https://www.rudderstack.com/docs/data-governance/tracking-plans/ （S・宣言外イベント/プロパティをリアルタイム検証しblock/quarantine＋違反件数を可視化＝define→validate→enforce→fix）
  - GA4「Cardinality」https://support.google.com/analytics/answer/12226705 （S・高カーディナリティ=1日500超ユニーク→5万行/日超で (other) 行に畳む・原因筆頭=ユニークID/自由文字列を次元に入れること）
  - PostHog「Schema management」https://posthog.com/docs/product-analytics/schema-management （S/A・typed property groups・schemaless+任意スキーマ管理・後方互換なスキーマ変更が要）／additive-only実務 https://www.pathtoproject.com/blog/20260413-cdp-event-schema-versioning-without-breaking-activation ・ https://docs.solace.com/Schema-Registry/schema-registry-best-practices.htm （A・event_version同梱・改名でなく add new→deprecate→drop old）
  - 現物：app.mjs 434-447行 collect箱ループ（box_key型チェックのみ・無検証キー化・本数無上限）／114/215/291行 レポートが `store.boxes.filter` で宣言箱だけ読む（read側の暗黙allowlist=寛容な読み手）／66行 `purpose_version`＋146-147行 版更新で旧同意"再同意待ち"（契約の版管理は既に実装）／429/443-445行 P1単調増加マージ（冪等な読み手）（grep/read・2026-09-08確認）
- **免疫の境界（過小評価も過剰評価もしない）**：現物は既に(あ)`purpose_version`(66/146-147行)で"同意契約"を版管理＝SchemaVerの「major=破壊的なら再検証」を正しく実装／(い)レポートが宣言箱だけ引く(114/215/291行)＝Avroの"寛容な読み手(reader schema)"＋P1単調増加マージ=冪等な読み手＝**旧新ペイロード同居に強い芯を既に持つ**。漏れるのは**(1)改名した旧キーの履歴が孤児化して集計から消える (2)未知/改名キーが"何件・どれだけ"溜まったか不可視((other)畳み込みが無い) (3)boxList本数無上限**の狭い帯＝P20が名指し済みの3点そのもの。
- **対策案（新種を起こさない＝P20本体の射程内。実装・採否・しきい値KはDaiya/メイン領分・コードは触っていない）**：
  - **(a)【最優先・コード変更ほぼ不要】"箱スキーマ進化の店内ルール"を明文化**＝Loku自身がLPを改修する時は「box_key を改名/削除しない(additive-only)・新しい箱は足すだけ・やむを得ず変える時は旧を一定期間 deprecated として残す」を運用規律として文書化＝改修前後で box_stats が別キーに散らない（改修効果の誤読を根で断つ）。
  - **(b)【P20本体の件数可視化】未知/非宣言 box_key を捨てず (other) バケツへ畳んで"何件畳んだか"を残す**＝SDK版ズレ/typo/改ざんの早期発見の窓（現状は宣言箱だけ読む＝沈黙で捨てている）。`boxList` 本数に上限Kを置きMapを線形に保つ。
  - **(c)【任意の版フィールド同梱】ペイロードに任意 schema_version（or box語彙版）を載せ、載っていれば記録**＝`purpose_version` と同じ"契約に版を振る"作法を box スキーマにも延長（載せない旧SDKも後方互換で受理）。
  - **(d)【歯止め＝過剰対応の回避】重いスキーマレジストリ(Confluent/Iglu級)は持ち込まない**＝Lokuは1テナント小規模＝過剰。allowlist照合＋(other)畳み込み＋任意版フィールドの"考え方の借用"で足りる（第52回「救済策を安易に足さない」と同じ歯止め）。
- **検証方法（負のテスト・メイン領分・P7〜P28の境界テストと同群）**：①改名の負のテスト=LP改修で `hero`→`hero_v2` に改名した時、旧 `hero` の履歴が孤児化して"改修で注目度が下がった"と誤って見えないか(additive-only規律の回帰)②未知キーの可視化=`__inject__`/`pricing_typo` 等の未知 box_key が宣言箱集計(読了率/タグ発火)を汚さず (other) に畳まれ件数が出るか(負のテスト)③本数上限=`boxes` 1万本でもMap線形・purgeが暴れないか④版フィールド=schema_version を載せた/載せない両バッチが受理され版が記録されるか⑤P1単調増加/P0離脱二段/P26来歴と冪等か。優先度=中〜低((a)運用規律の明文化が最軽量・最優先)。
- **非重複**：**新種P番号なし**。P20（入口スキーマ検証=box_key allowlist照合/(other)畳み込み/本数上限/任意 schema_version）の**機構はそのまま、「Loku自身の版進化(box_key語彙の追加/改名/削除で旧新同居)」という時間軸の観点と、現物が既に持つ免疫(purpose_version=契約の版管理／宣言箱絞り=寛容な読み手／P1=冪等な読み手)の境界注記を足すだけ**。P0〜P28＋P35 を grep＋全読し、「スキーマ進化/イベントバージョニング/reader-writer schema」が既存種の機構に無く P20 の射程内であることを確認（第28回獲得「新機構なら新種／既存機構の正しさ・射程を原理で裏書き＝追加観点」＝seed-sprawl回避）。直近＝44=新種P28・45=P21/P9/P15・46=P12低電力・47=P22/P25/P23・48=P28別実例・49=P2・50=P1/P0/P19・51=P28別実例・52=P0/P19・**53=P20追加観点**＝第44回P28以来**9回連続新種なし**。第42回event-time(maxマージ=CRDT)・第50回配送保証(max=冪等consumer最頑健下位形)と同じ「機構が正しいがゆえの免疫」の"スキーマ進化"版（免疫確認第6例＝契約の版管理は有るが箱スキーマには版が無い非対称が芯）。
- **位置づけ（テーマローテーション＝第52回宿題(2)(b)ビート2未踏サブの消化・(a)B3見送りの根拠つき逸脱）**：第52回(ビート1/オフライン離脱)からローテーションし、ビート2の未踏サブ(OSS計測スキーマ進化)へ。指標定義(18/19/21)・小セル(25)・書式/カーディナリティ(P20本体28)・死活(22)・差分(23)・保持(27)・配送保証(50)・近似カウント(45)・event-time(42)以外＝「スキーマ進化/イベントバージョニング/reader-writer schema/後方互換」は未踏サブ。reach_path各弾には戻らず。直近11回(43-53)=ビート1×4(43,46,49,52)/ビート2×4(45,47,50,53)/ビート3×3(44,48,51)。起源掘り=なぜreader/writer schema分離が生まれたか(分散システムは送信側と受信側を同時更新できない→旧新の形が必ず同居→"形は1つ"の決め打ちが壊れた→Avro2009が writer/reader schema を分け既定値/aliasで吸収→Confluent Schema Registry2015が製品化＝Lokuのcollectは producer(LP各版SDK)↔consumer(app.mjs)境界+P0離脱二段で複数版同居の小型版・P1/宣言箱絞り/purpose_version で"正解の先取り"を既に持つ)。採否/実装/QAはDaiya/メイン領分。

## 【2026-09-09・第54回巡回＝ビート1「計測精度の敵」＝Google Privacy Sandbox 全面撤退（2025-10-17／Chrome 150＝2026-07完全削除）＝"ブラウザが計測を肩代わりする"未来の死＝一次データ＋サーバ側因果への回帰＝P5(UTM最優先)/P3(一次anon_id)/causal.mjs(サーバ側因果)への免疫確認＋将来ガード（追加観点・新種P番号なし）】ブラウザ提供の測定API（Attribution Reporting/Topics 等）に因果・流入の一次入力を載せない設計規律を明文化する（目付還流・コード無変更）

**前提**：**新種は起こさない＝既存 P5（流入元＝URL内UTM最優先で相手の仕様に依存しない）／P3（anon_id＝ITP7日揮発前提の一次localStorage）／causal.mjs（サーバ側の因果＝予約と独立の効果台帳）への"免疫確認＋将来ガード"の追加観点**。テーマは第53回宿題(2)(a)「B3=決断面UI変化を最有力・ただし新鮮S/A主役があるか先に実探索」の実探索を行い空振り（GBP予約統合/IG・Threads DMは P28=44/48/51で3連続実施済／reach_path各弾へ逆戻り＝「毎回同じテーマを繰り返さない」鉄則抵触）を確認した上で、事前解禁されていたビート1未踏サブ（Chrome Privacy Sandbox/Topics API の計測影響＝第51回宿題(2)(a)で候補明記）へ根拠つき逸脱（第52回で確立した逸脱ルール＝①(a)実探索で空振り確認②理由記録③次回(a)再最有力化 を遵守）。**追記前に本ファイル全読＝P0〜P29（P4/P24欠番）＋P35をgrep**し、既存 P5/P3/causal.mjs の射程内であることを確認（第44回P28以来 **10回連続**で新種なし＝45/46/47/48/49/50/51/52/53/54）。**コードは触っていない。** 採否・実装・QAはDaiya／メイン領分。

### 【P5/P3/causal.mjs 免疫確認＋将来ガード・第54回巡回（2026-09-09）／ビート1「計測精度の敵」＝計測インフラの潮流】Google が Privacy Sandbox（Topics/Protected Audience/Attribution Reporting ほか10本）を全面撤退＝"ブラウザ発の測定API"が業界から消え、計測は一次データ＋サーバ側突合へ回帰。Lokuの背骨（UTM最優先／一次anon_id／causal.mjs）はこの賭けに最初から乗っていない＝免疫。乗らなかった事実を"偶然"で終わらせず「ブラウザ提供の測定APIを因果・流入の一次入力にしない」を設計規律として明文化する

- **現象（免疫確認＋潜在ガード）**：Google の Anthony Chavez（VP Privacy Sandbox）が **2025-10-17** に、残る10本のAPI（Topics＝興味関心コホート／Protected Audience（PAAPI）＝端末内広告オークション／**Attribution Reporting API（ARA）＝広告→成約のブラウザ内匿名アトリビューション**／Private Aggregation／IP Protection／Related Website Sets／SelectURL／SDK Runtime／On-Device Personalization／Protected App Signals）の撤退を公式発表。**非推奨化は Chrome 144（2026-01）で開始、Chrome 150（2026-07）で完全削除予定**。理由＝「採用が低調（low adoption）」＋エコシステムの反発＋**2025年に Google 自身がサードパーティCookieを廃止せず残す（ユーザー選択）と決めたことで「Cookie廃止の代替」という存在理由が消滅**＋英CMA（競争監督当局）の監督撤退。存続は **CHIPS（分割Cookie）と FedCM（ログイン導線）の2本のみ**＝いずれも"計測・アトリビューションの受け皿ではない"。＝**業界が2020〜2024に last-click 代替として推した本命（ARA）が死に、計測・アトリビューションは「一次データ（実名/ログイン/同意）＋サーバ側突合」へ戻った**。これは第28回P28（決断面プラットフォームとの計測契約サイレント破断）の"ブラウザAPI版"＝もし因果を ARA に、流入興味を Topics に載せていたら Chrome 150（2026-07）で足場ごと消えて店主に見せる因果台帳が黙って暗転していた、という型。
- **根拠URL（S一次/A・確認日2026-09-09）**：
  - Google Privacy Sandbox 公式ブログ「Update on Plans for Privacy Sandbox Technologies」（Anthony Chavez・2025-10-17） https://privacysandbox.google.com/blog/update-on-plans-for-privacy-sandbox-technologies （**S一次・egress遮断でWebFetch不可→検索スニペット原文＋複数二次一致でtrace**。撤退10本／Chrome 144非推奨→Chrome 150削除／CHIPS・FedCM存続／low adoption を各二次が一致引用）
  - AdExchanger「Google Pulls The Plug On Topics, PAAPI And Other Major Privacy Sandbox APIs (As The CMA Says 'Cheerio')」 https://www.adexchanger.com/privacy/google-pulls-the-plug-on-topics-paapi-and-other-major-privacy-sandbox-apis-as-the-cma-says-cheerio/ （A・撤退10本の列挙＋規制当局撤退＋CHIPS/FedCM存続を明記）
  - SearchEngineLand「Google officially shuts down Privacy Sandbox」 https://searchengineland.com/google-officially-shuts-down-privacy-sandbox-463561 ／PPC.land「Chrome kills most Privacy Sandbox technologies after adoption fails」 https://ppc.land/chrome-kills-most-privacy-sandbox-technologies-after-adoption-fails/ ／MarTech「Google's Privacy Sandbox: What you needed to know, before its demise」 https://martech.org/googles-privacy-sandbox-what-you-need-to-know/ （B→traced・S一次と同一事実で複数一致）
  - 現物：index.html 448-457行（`loku_anon` localStorage・`ANON_TTL_DAYS`＝P3で「anon_idは7日で失効しうる揮発ID前提・Safari ITPがscript-writable storageを削除」と明記）／handoff-demo/app.mjs 245行（`sess.utm?.source || sess.entry_source`＝URL内UTM最優先＝P5）／413-417行（lt_src/lt_ad→utm正規化・utm優先）／handoff-demo/causal.mjs（サーバ側の因果＝予約と独立の効果台帳）／**grep `third-party|attribution report|topics api|privacy sandbox|gclid|fbclid` = index.html/app.mjs で0件**（2026-09-09確認）＝Privacy Sandbox 系APIへの依存なし。
- **免疫の境界（過小評価も過剰評価もしない）**：現物は既に(あ)**流入元判定を URL内 UTM 最優先**（app.mjs 245行）＝相手（ブラウザ/プラットフォーム）が変える値（Topics/クリックID/referrer）に依存しない設計＝P5の背骨／(い)**anon_id は一次localStorage で ITP7日揮発を正直に前提化**（index.html 448-457行）＝サードパーティCookie にも Sandbox にも依存しない／(う)**因果はサーバ側**（causal.mjs）＝ブラウザ提供の集計API（ARA）に因果の一次入力を預けていない＝**Privacy Sandbox 撤退に構造的に免疫**。漏れる帯は**無い**（依存していないものが消えても実害はゼロ）が、**将来リスクは有る**＝「サードパーティCookie後の計測はブラウザAPIが担う」という業界圧に押されて誰かが ARA/Topics 相当を因果・流入の一次入力に足すと、その瞬間に"相手の仕様に人質"へ後退する（P5起源=letterboxing/UTM頑丈性の思想の逆行）。＝**免疫は成立済み・守るべきは"この免疫を偶然で終わらせない設計規律"**（第46回「偶然の免疫（rAFでなくsetTimeout）はガード化して初めて将来も守れる」の計測インフラ版）。
- **対策案（新種を起こさない＝P5/P3/causal.mjs 本体の射程内。実装・採否はDaiya/メイン領分・コードは触っていない）**：
  - **(a)【最優先・コード変更ほぼ不要】"外部ブラウザ測定APIを一次入力にしない"を設計規律として明文化**＝「流入元＝URL内UTM最優先（相手が変える値=Topics/クリックID/referrer に依存しない）／因果の入力＝friend_id＋UTM＋サーバ側突合に閉じる／ブラウザ提供の測定API（Attribution Reporting/Topics/Private Aggregation 等）を因果・流入の一次入力に足さない」を文書化＝Privacy Sandbox 撤退のような"ブラウザ発の測定機構の生死"に因果台帳が揺さぶられない状態を明示的に守る。
  - **(b)【回帰の対象を明文化】causal.mjs の一次入力が外部APIに閉じていない回帰**＝因果台帳の入力が friend_id（実名恒久アンカー）＋UTM（P5）＋サーバ側突合に閉じており、外部ブラウザAPI（ARA/Topics）を参照しないことを番犬テストで固定（将来足そうとしたら鳴る＝第50回「境界を跨いだら鳴る赤テスト」の再利用）。
  - **(c)【注記＝過小評価の回避】存続する CHIPS/FedCM は"計測代替でない"を注記**＝CHIPS（分割Cookie）を将来使う場合も"計測の受け皿"ではなく同意設計の対象（見廻り領分）。「ブラウザ発の測定APIは今後も来ない＝一次データ＋サーバ側が唯一の恒久路線」を店主説明の前提に。
  - **(d)【歯止め＝過剰対応の回避】撤退を機に新機構を足さない**＝Privacy Sandbox が死んだからといって独自の代替追跡（フィンガープリント/自前クロスサイトID）へ走らない＝Lokuの一次データ設計こそが"戻り先"＝現状維持が正解（第52回「救済策を安易に足さない」の再現）。
- **検証方法（負のテスト・メイン領分・P7〜P28の境界テストと同群）**：①causal.mjs の因果入力が friend_id＋UTM＋サーバ突合に閉じ、外部ブラウザAPIを参照しない回帰（将来 ARA/Topics 相当を足したら鳴る番犬）②UTM最優先（app.mjs 245行）が Topics/クリックID の有無に一切影響されない負のテスト③anon_id（index.html 448-457行）が一次localStorageのみで発行され、サードパーティCookie/Sandbox APIに依存しない回帰④CHIPS を将来使う場合の同意ゲート（見廻り領分）を足しても P0離脱二段/P1マージ/P3揮発と冪等か。優先度＝**中〜低**（(a)規律明文化が最軽量・最優先・コードほぼ不要）。
- **非重複**：**新種P番号なし**。P5（流入元＝相手が変える値に依存しないUTM最優先）／P3（一次anon_id＝ITP7日揮発前提）／causal.mjs（サーバ側因果）の**機構はそのまま、「Google Privacy Sandbox 全面撤退＝ブラウザ発の測定APIが業界から消えた」という計測インフラの潮流に対する免疫確認と、免疫を偶然で終わらせない将来ガードの明文化を足すだけ**。P0〜P29＋P35 を grep＋全読し、「Privacy Sandbox/Attribution Reporting/Topics/ブラウザ発測定API」が既存種の機構に無く P5/P3/causal.mjs の射程内であることを確認。直近＝44=新種P28・45=P21/P9/P15・46=P12低電力・47=P22/P25/P23・48=P28別実例・49=P2・50=P1/P0/P19・51=P28別実例・52=P0/P19・53=P20追加観点・**54=P5/P3/causal.mjs 免疫確認**＝第44回P28以来 **10回連続新種なし**。第42回event-time（maxマージ=CRDT）・第50回配送保証（max=冪等consumer）・第53回スキーマ進化（reader/writer schema）と同じ「機構が正しいがゆえの免疫」の"計測インフラの潮流"版（免疫確認 第7例＝業界の10年の賭けが空振りした後の"戻り先"にLokuが最初から居る）。
- **⚠️番人(qa-auditor)へ申し送り**：上の検証①②③④を境界テストへ。特に**①causal.mjs の因果入力が外部ブラウザAPIに依存しない番犬テスト（将来 ARA/Topics 相当を因果の一次入力に足そうとしたら鳴る）**＝第50回「境界を跨いだら鳴る赤テスト」の思想の再利用。
- **⚠️物見(intel-scout)へ申し送り**：**Google Privacy Sandbox 全面撤退（2025-10-17・Chrome 150＝2026-07完全削除）＝業界の"Cookieレス後"物語が10年で一周し、first-party data が唯一の恒久資産だと確定**。広告・計測ベンダーの2026戦略はこの前提に総入れ替え中。存続は CHIPS/FedCM のみ（計測代替でない）。エージェンティックブラウザ（Comet等）と同じ「JS実行する非人間トラフィック」の系譜＝Google が計測から手を引く一方 Apple は Safari 27 に "Notify Me"（自動再訪AI）を積む＝計測の敵は減らず形を変える。
- **⚠️見廻り(lp-mimawari)へ申し送り**：Google がサードパーティCookieを"廃止せず残す（ユーザー選択）"と決めた（2025）＝**Cookie同意の論点は Sandbox 撤退で消えず継続**。存続する CHIPS（分割Cookie）を将来使う判断が出た場合、分割Cookieも同意設計の対象になりうる（第35回GPC・第41回farblingの延長）＝法規制レビュー必須。
- **位置づけ（テーマローテーション＝第53回宿題(2)(a)B3実探索→空振り→事前解禁B1へ根拠つき逸脱）**：第53回(ビート2/スキーマ進化)からローテーションし、ビート1の未踏サブへ。第53回宿題は(a)B3=決断面UI変化を最有力・「新鮮S/A主役があるか先に実探索」を条件付け。今回B3候補を実探索＝GBP（Acuity/Booksy/Calendly/Square予約統合強化・WhatsApp対応・ネイティブChat廃止＝B）／Instagram・Threads（DMピン留め・comment→DM＝B）はいずれもP28（決断面契約破断・44/48/51で3連続実施済）/reach_path各弾（探索禁止）へ逆戻りする角度＝「毎回同じテーマを繰り返さない」鉄則に抵触ゆえ見送り。事前解禁済み（第51回宿題(2)(a)で「Chrome Privacy Sandbox/Topics APIの計測影響」を候補明記）のB1未踏サブ＝AFP(32)/CNAME・GPC(35)/consent(29)/タイマー(26)/bot挙動(22)/beacon(18-19)/広告ブロッカー(24)/真正性(37)/バウンス(38)/farbling・TCP(41)/Firefox RFP(43)/低電力(46)/bot答え合わせ(49)/オフライン離脱(52)以外＝「Privacy Sandbox全面撤退＝ブラウザ発測定APIの死＝一次データ回帰」は未踏サブ。直近12回(43-54)=ビート1×5(43,46,49,52,54)/ビート2×4(45,47,50,53)/ビート3×3(44,48,51)。起源掘り=なぜ Privacy Sandbox が生まれ10年で死んだか（ITP/GDPRでサードパーティCookieが無効化→広告業界が測れなくなる恐れ→Googleが2019-2020に"ブラウザが匿名で興味推定/オークション/成果集計を肩代わりする"Sandboxを提唱→採用低調＋2025年にCookie自体を残す判断で存在理由消滅＋CMA監督撤退→2025-10撤退→計測は一次関係＋サーバ側という原点へ回帰＝Lokuは後追いでなく先読み）。採否/実装/QAはDaiya/メイン領分。

---

### 【P1 追加観点・第55回巡回（2026-09-10）／ビート2「計測・分析技術」＝レポート/ロールアップの「暦日バケツはどの時計で切るか」＝時差・カレンダー境界の集計ズレ（エッジデイ効果／DST）に対する免疫確認＋前方ガード】新種P番号なし

**現象（業界の定石とハザード）**
- 計測ツールの正解は「時刻をUTCで保存し、店主に見せる瞬間だけ店の時計へ変換する」。UTCは結合・重複除去・パーティション（日付の棚への仕分け）に安定した基準を与えるため貯蔵に使い、表示時にのみローカルへ直す（Omni / ClickHouse事例 / GA4 Time Travel）。
- GA4はレポート時計をプロパティ作成時に固定＝後から変更不可・過去データは遡って直さない（変えたければ新プロパティ or BigQuery後処理）＝「どの時計で"一日"を数えるか」は一度決めたら台帳の恒久前提。
- OSSも同構造：PostHogは時刻をUTC保存・既定UTC・プロジェクト設定で時計と週の開始日を指定、ローカライズド・タイムスタンプは非対応（Issue #25676 / #26475）。Plausibleは客の所在と独立にレポート時計・日の境目を設定可（Issue #216 / docs）。
- ハザード＝「エッジデイ効果」：深夜近くの出来事が、別時計だと前日/翌日のバケツに落ちる。1つの出来事が「起きた暦日／到着した時計帯／集計された業務日」の3つに割れうる。処方は「同じ物理時間の幅で比べる（同じカレンダー日付で比べない）」＋7〜14日以上の幅で内側の日を打ち消す。
- さらに怖い版＝DST（サマータイム）：終了日は1時間が二度来て二重計上、開始日は1時間が消えて欠測＝毎年2回、日次/時次比較に穴。ただし**日本はDST未採用＝この穴は主戦場に存在しない**（固定オフセットUTC+9のみ）。

**根拠URL**
- webeyez「GA4 Reporting Time Zone / Time Zone Guide」https://webeyez.com/insights/guides/google-analytics-reporting-time-zone-guide （S/B・レポート時計はプロパティ作成時固定・非遡及・日境界を統べる）
- nqz.ai「Shopify & GA4 Timezone Differences（edge-day effect / 物理範囲で照合）」https://nqz.ai/blog/commerce-shopify-and-ga4-timezone-differences-a-revenue-reconciliation-guide （B→traced）
- PostHog Issue #25676 / #26475（UTC保存・既定UTC・localタイムスタンプ非対応・週開始日=プロジェクト設定）https://github.com/PostHog/posthog/issues/25676 （A）
- Plausible Issue #216 / docs（レポート時計と日の境目を客の所在と独立に設定）https://github.com/plausible/analytics/issues/216 （A）
- Omni「Timestamps are hard（UTCで保存し表示時のみ変換／出来事が3つの日付に割れる）」https://omni.co/blog/database-timestamps （A）
- gunnargriese「GA4 Time Travel（UTC↔local・保存はUTC、消費時のみ変換）」https://gunnargriese.com/posts/ga4-time-travel-bridging-utc-and-local-timezones/ （B→traced）
- 起源＝Library of Congress「Whose Time is it Anyway?」「The Day of Two Noons」https://guides.loc.gov/this-month-in-business-history/november/day-of-two-noons （S・1883鉄道標準時＝瞬間と暦日の分離の起源）

**現物の判定（grep確認・第55回時点）**
- `causal.mjs`（因果の心臓）＝カレンダー日でのバケツ化なし（date/toISOString/getDate grep 0件）＝人／セッション単位の集計を物理窓で束ねる ⇒ **エッジデイ/DSTに構造的に免疫**。
- 週報の中身 `buildJourneyIntelligenceSummary`（app.mjs 640行）＝`since: now - 7*86400000`＝「今から7日ぶん」の物理的な時間の幅 ⇒ **定石（同じ物理範囲で比較）そのもの＝免疫**。
- 週報の重複防止キー `weekKey`（app.mjs 631-634行）＝`setUTCHours(0,0,0,0)`＋`setUTCDate`（UTC月曜始まり）＋`toISOString().slice(0,10)`。配信重複除去 `subscription_id:weekKey` の鍵に使用 ⇒ **UTCを"重複除去キー"に使うのは定石が推す用法（表示でなく内部鍵）＝正**。ただしJST店では「週」が実質「月曜09:00 JST起点」＝店主向けラベルとしては固定オフセットのつなぎ目（軽微）。
- 保持purge（app.mjs 909行）＝`now - days*86400000`＝転がる物理窓（カレンダー境界なし）⇒ **免疫**。
- ⇒ 免疫確認 第8型：因果・効果台帳・週報中身・purgeは物理窓集計ゆえ時差/DSTに免疫。唯一のUTC使用（weekKey）は"内部鍵"として定石通り正。危険は「今ある実装」ではなく「将来の店主向け日別/週次表示・ロールアップ追加」に限局。

**対策案（コードは触らない・採否と実装はDaiya/メイン領分）**
- (a)【最優先・最軽量】運用規律の明文化：「因果・効果台帳・週報中身は物理窓（now基準の相対ms）で束ねる＝暦日バケツを経由しない＝時差/DSTに免疫」を設計ドキュメントに固定。＝この免疫は"偶然"でなく設計として維持すべき前提。
- (b) 店主向けに「日別」「今週の予約数」「曜日別」等のカレンダー表示を将来足す時は、UTC/サーバ時計でなく**店のタイムゾーン（既定JST=UTC+9・店主設定可）で"一日"を切る**。比較は常に「同じ物理時間の幅」で行い、暦日付の直接比較を避ける（週報の since/until が既に物理窓なのを踏襲）。
- (c) 期間ロールアップ（P27）を暦日粒度で畳む場合も (b) と同じ時計で境界を引く＝raw（物理窓）とロールアップ（暦日）の二段読みで日の起点がズレない。
- (d) 週報ラベル weekKey は内部重複除去キーとしてはUTCのままで良い（変えると過去のdelivery_idと非互換）が、**店主に「◯月◯日の週」と表示する段になったらJSTに変換した週起点を見せる**（内部鍵と表示ラベルを分離）。

**検証方法（メイン/番人領分・1スタジオ目本番化時・P7〜P28実機照合と同群）**
1. 負のテスト＝JST 2026-xx-xx 00:30（＝UTC前日15:30）の予約が、店主向け"日別"表示で**前日でなく当日**に載る（暦日をJSTで切っている証拠）。
2. 週次比較が**同一物理幅（7日=7*86400000ms）**で行われ、DST等の暦補正を要しない（日本はDST無し＝そもそも補正不要を確認）。
3. `weekKey`（UTC）は配信重複除去キーとしてのみ使われ、店主表示ラベルには生UTC週起点が漏れない（内部鍵/表示の分離）。
4. P27ロールアップを足した場合、raw（物理窓）とロールアップ（暦日）の趨勢が日の起点ズレで食い違わない。
5. `causal.mjs`が引き続きカレンダー日を参照しない（将来 date bucketing を足したら鳴る番犬＝物理窓維持の回帰）。

**優先度**：低〜中（現物は免疫・実害は"将来の店主向け暦日表示/ロールアップ追加"に限局・(a)規律明文化が最軽量で最優先・日本DST無しで最悪ケースは元々不在）。反sprawl＝P0-P29+P35 grep全読、event-time（第42回=P1追加観点「いつ起きたか」）に対し本項は「その時刻を"どの暦日/どの時計"のバケツに落とすか」＝P1（時刻→集計）の姉妹面＝新機構でなくP1追加観点＝第44回P28以来11回連続新種なし（45-55）。

---

## 追加の種（2026-09-11・目付第56回巡回からの還流）

**前提**：以下は実装照合表（P0-P3済）・P5〜P28・P35とは**重複しない**が、**新種P番号は起こさない＝P0（離脱二段flush）＋P7（bfcache復帰）＋P8（先読み活性化）への追加観点**。テーマ＝ビート1「計測精度の敵」の未踏サブ＝**ページ遷移の新しい生死イベント `pageswap` / `pagereveal`（クロスドキュメント・ビュートランジション）**。反sprawl＝P0-P29+P35 grep全読＋notebook/還流ノート全文で `pageswap`/`pagereveal`/`view transition` を確認（0件＝完全に未接触の領域）。テーマローテーション＝ビート3（決断面UI変化）の井戸が4回連続枯れ（53/54/55/56の実探索で新規S/A一次無し＝GBPは二次のみP28再掲・LINE同意簡略化は既に白・TikTok/Threads/Blueskyは恒常link-in-bio解説のみ）ゆえ、逸脱ルール③の最有力(a)B3を実探索で空振り確認→次点(b)ビート1未踏サブへ正しく退避。**コードは触っていない。**

### 【P0＋P7＋P8 追加観点・第56回巡回（2026-09-11）／ページ遷移の新イベント pageswap / pagereveal への免疫確認＋「復帰計上は合図1本」の前ガード】新種P番号なし

- **現象（機構＝S・複数一次一致）**：HTML仕様に**ページ遷移の新しい2イベント**が加わった。
  - `pageswap`＝**出ていくページ（outgoing document）**で発火。ビュートランジション対象**でない**遷移（＝**クロスオリジン**＝別ドメインへの移動、または`@view-transition`規則に合わない遷移）では **`pagehide` の直前**に鳴る。対象**である**（＝同一オリジン内の遷移）時は、旧ページのスナップショットを撮り終えるまでページを隠すのを遅らせてから鳴る。**いずれの場合も `pagehide`・`visibilitychange`(hidden) はその後に必ず来る**（＝`pageswap`は“pagehideより手前に足された早めの合図”）。
  - `pagereveal`＝**入ってくるページ（incoming document）**で、初期化**または“再活性化（reactivation）”**の直後・最初の描画機会の前に発火。**新規にネットワークから読む時だけでなく、bfcache（戻る/進むの冷凍解凍）からの復帰・prerender（先読み）からの活性化でも発火する**。
  - 両イベントは「クロスドキュメント・ビュートランジション」（＝別HTML文書へのハード遷移でも滑らかな画面遷移を出す仕組み。旧新2文書はJSで通信できないため、この2イベントの発火タイミングと`sessionStorage`を介して協調する）を両ページで協調させるための合図。
  - **主戦場対応状況＝Safari 18.2・Chrome 126・Edge 126（いずれも2024年後半）で搭載済み**＝2026年現在は主要ブラウザで出揃い。**＝省データ(第46)/Background Sync(第52)のような「主戦場iOSに構造的に無い」タイプではなく、「有るが Loku が聞いていないから無害」タイプ**（免疫の質が異なる＝“非対応ゆえ非該当”でなく“依存していないゆえ免疫”＝第41 Math.random非使用・第26 dtベースと同じ「正しい設計ゆえ免疫」系統）。

- **根拠URL（機構＝S・実装者/実例＝A）**：
  - WebKit「WebKit Features in Safari 18.2」（S・pageswap/pagereveal搭載を明記・2024-12） https://webkit.org/blog/16301/webkit-features-in-safari-18-2/
  - MDN「Window: pageswap event」（S・pagehideとの発火順・PageSwapEvent.viewTransition/activation・egress遮断のため検索スニペット複数一致でtrace） https://developer.mozilla.org/en-US/docs/Web/API/Window/pageswap_event
  - Chrome for Developers「Cross-document view transitions for MPA」（S・same-origin cross-document毎発火・`pagereveal`はbfcache/prerender活性化でも発火・pageswapは非対象時pagehide直前・egress遮断のため同上trace） https://developer.chrome.com/docs/web-platform/view-transitions/cross-document
  - W3C「CSS View Transitions Module Level 2」（S・仕様） https://www.w3.org/TR/css-view-transitions-2/
  - WebKit「Two lines of Cross-Document View Transitions code …」（S・MPAでの2行導入・全ブラウザ到達） https://webkit.org/blog/16967/two-lines-of-cross-document-view-transitions-code-you-can-use-on-every-website-today/

- **現物照合（目付がgrep）**：
  - 現物 loku-attn.js（`index.html`内SDK雛形）の離脱送信は `visibilitychange`(hidden)＋`pagehide`＋`sendBeacon`（P0・475-476行）。**`pageswap`/`pagereveal` のハンドラは一切無い**（notebook・還流ノート全文grep＝0件）。
  - P7（bfcache復帰＝`pageshow`の`event.persisted`）・P8（先読み＝`document.prerendering`/`prerenderingchange`）は還流ノートに設計済み・実装は本番化時（メイン領分）。`pagereveal` はこの2つと**同じ“復帰の瞬間”に重なる第3の合図**。

- **免疫の判定と、唯一の接点**：
  - **① P0離脱送信＝構造的免疫**。Lokuは `pagehide`/`visibilitychange`(hidden) を合図にしており、`pageswap` は**それより手前に鳴るだけで pagehide は必ず後から来る**＝新イベントが増えても離脱フラッシュは無傷。かつ**主戦場の主要離脱「LP→LINE」はクロスオリジン（別ドメイン）＝ビュートランジション対象外＝`pageswap`すら絡まない**。二重に非該当。
  - **② 唯一の接点＝`pagereveal` の“復帰重複”**。`pagereveal` は bfcache復帰・prerender活性化でも発火するため、将来P7/P8を実装する際に **`pageshow`(persisted)（P7）・`prerenderingchange`（P8）と `pagereveal` を<u>別々に</u>「新ビュー計上」に使うと、1回の復帰で合図が2つ鳴り“新ビュー2件”に膨れる**（＝Plausible PR#5082が踏んだ「bfcache復帰を握り潰す（過少）」の**逆＝二重発火（過剰）**）。

- **対策案（前ガード＝実装より先に言語化・コードは触らない）**：
  - (a) **【最優先・最軽量】復帰計上の合図を1本に統一する規律を明文化**：将来P7/P8を実装する時、復帰の“新ビュー計上＋per-viewカウンタ0リセット”のトリガーは **`pageshow`(persisted) を正準（canonical）** とし（最も広く支持・bfcacheの標準合図）、`pagereveal` を**同じ計上に重ねて登録しない**（`pagereveal` を使うなら`pageshow`と排他に切り替える）。＝1回の復帰＝1回の計上を保証。
  - (b) **P0は現状維持**：離脱送信を `pageswap` へ移し替えない（`pagehide`/`visibilitychange`主が主戦場で最頑健＝第22 P0裏書き「fetch keepaliveへ安易に乗り換えない」と同型の“合図を替えない”歯止め）。`pageswap` は同一オリジン遷移でしか付加価値が無く、主戦場の主要離脱はクロスオリジンゆえ利得ゼロ。
  - (c) **将来LPを同一ドメインMPA＋ビュートランジション化する場合の回帰確認だけ用意**：滑らか遷移は“見た目”の層で、下敷きの文書生死（旧文書破棄→新文書読込）は変わらない＝「1文書遷移＝1ビュー」の等号は保たれるはず、を実機で裏取り（下記検証方法）。
  - ※ P1（単調増加マージ）は冪等ゆえ、仮に復帰pingが二度来ても active_sec/box_stats は巻き戻らないが、**“ビュー件数”そのものの二重計上は P1では吸収されない**（P1はビュー内の値のマージ・ビュー数の重複除去ではない）＝だから (a) の合図一本化が要る、が芯。採否・優先度の判断はDaiyaに委ねる。

- **検証方法（メイン/番人領分・1スタジオ目本番化時・P7〜P19実機照合と同群）**：
  1. **負のテスト＝復帰の二重計上**：LP→別ページ→「戻る」でbfcache復帰した時、`pageshow`(persisted) と `pagereveal` が両方発火しても**新ビュー計上は1件のみ**（合図一本化が効いている証拠）。
  2. **P0離脱の無傷回帰**：LP→LINE（クロスオリジン）離脱で `pageswap` が絡まず、従来どおり `visibilitychange`(hidden)＋`pagehide`＋sendBeacon で締まる。
  3. **同一ドメインMPA＋ビュートランジション時**：同一オリジンのページ間遷移で `pageswap`→（遷移）→hidden/pagehide→次ページ`pagereveal` の順で、**1遷移＝旧1ビュー締め＋新1ビュー開始**に落ち着く（ビュー数が膨れない）。
  4. **prerender活性化との衝突**：先読み（P8）から活性化した時、`prerenderingchange` と `pagereveal` の二重で初期化/計上が二度走らない。
  5. 再訪頻度（P15）・のべ来訪回（P16/P17）・因果台帳の分母が、復帰二重計上で過大にならない（1〜4の帰結の台帳側確認）。

- **優先度**：**低〜中**。現物P0は完全免疫（実害ゼロ）・危険は**未来のP7/P8実装時の二重計上に限局**＝(a)の合図一本化規律を実装前に引けば誤差は生まれる前に潰せる＝**最も安い前ガード**。反sprawl＝新機構でなくP0/P7/P8の射程に「新ライフサイクルイベント（pageswap/pagereveal）」軸を追加＝第44回P28以来12回連続新種なし（45-56）。

- **⚠️見廻り(lp-mimawari)へ申し送り**：(1) Instagram `CONFIRMED_EVENT_UPDATE` メッセージタグ廃止（2026-04-27）＝IG/Messenger自動DMがUtility Templates/Marketing Messages APIへ移行必須＝comment-to-DM予約導線（第55回watchlist）の同意/自動送信の法規制・Metaポリシー適合論点。(2) LINEミニアプリ「チャネル同意の簡略化」の粒度（user ID取得の同意はスキップ・プロフィール取得/メッセージ送信は各ミニアプリで都度同意）＝同意設計の論点。法的判断・採否はDaiya/見廻り領分。

- **⚠️番人(qa-auditor)へ申し送り**：P7/P8実装時の境界テスト群に「`pagereveal`×`pageshow`(persisted)×`prerenderingchange` の三重発火で復帰が**1件のみ**計上されるか（二重計上しないか）」を追加。同一ドメインLPを将来ビュートランジション化した場合の「1文書遷移＝1ビュー」回帰も同群で。

- **起源（origins.md 記録済）**：なぜ `pageswap`/`pagereveal` は作られたか＝**ハード遷移（別HTML文書への普通のページ移動）では旧ページのJSと新ページのJSが一切通信できない**（旧は死に新はまっさら）ため、当初 View Transitions はSPA（同一JS文脈の擬似遷移＝`document.startViewTransition`）でしか使えなかった。それを普通の複数ページサイト(MPA)へ広げるには、旧が死ぬ直前に一度喋れる窓(`pageswap`)と新が描かれる前に一度喋れる窓(`pagereveal`)が要った＝**JS接続の無い2文書を発火タイミングだけで協調させる最小の仕掛け**。無かった時代はハード遷移のたびに画面が白くフラッシュ＝「Webはアプリより野暮ったい」の一因。ITP(第4)・sendBeacon・Background Sync(第52)に続く「発明が“不便”を埋めるために生まれた」型で、今回は“ハード遷移の断絶”というWebの根っこの制約を埋める発明＝計測から見た要点は「見た目は滑らかでも下敷きの文書は依然“死んで生まれ変わる”＝pagehide/pageshowの意味は不変」。

## 追加観点（2026-09-12・目付第57回巡回からの還流／P21＋P25＋causal.mjs への追加観点・新種P番号は起こさない・コード無変更）

**前提**：以下は実装照合表（P0-P3済）・P5〜P28・P35・各追加観点とは**重複しない**が、**新種P番号は起こさない＝P21（consent拒否の匿名分母）＋P25（小セル抑制）＋causal.mjs（因果の入力純度）への追加観点**。テーマ＝ビート2「計測・分析技術」の未踏サブ＝**GA4／Googleの「モデル化コンバージョン（modeled/estimated conversions）＝欠測を機械学習で推計して見える総数に混ぜる定石」への免疫確認**。反sprawl＝P0-P29+P35 grep全読＋還流ノート全文で `modeled/modeling/estimate/impute/conversion modeling` を確認（0件＝完全に未接触の領域）。テーマローテーション＝ビート3（決断面UI変化）の井戸が5回連続枯れ（53/54/55/56/57の実探索で新規S/A一次無し＝GBPはChat終了/WhatsApp/Reserve with Googleの二次のみP28再掲・LINEは8/26同意簡略化で既に白）ゆえ、逸脱ルール③の最有力(a)B3を実探索で空振り確認→次点(b)ビート2未踏サブへ正しく退避。**コードは触っていない。** 採否・優先度・実装・QAはDaiya／メイン領分。

### 【P21＋P25＋causal.mjs 追加観点・第57回巡回（2026-09-12）／“欠測を推計で埋めない（数字を作らない）”設計の免疫確認＋前方ガード】新種P番号なし

**現象**：GA4／Google広告の「モデル化コンバージョン（コンバージョン・モデリング）」は、同意拒否・クッキー無しで**観測できなかった客の成約を、同意した客の行動パターンから機械学習で推計し、観測分と“合算”して1つの総数として表示**する。ハザードが3点で確定：
- (1) **観測分と推計分が既定で非分離**＝大半のGA4レポートで1つの総数に混ざり、“実測 vs 推計”を並べるトグルが既定に無い（clickport/prooflytics A→traced）。
- (2) **BigQuery（生書き出し）に推計分が出ない**＝ダッシュボードと生データが食い違い、その差分こそが推計の層（Google確認の引用・clickport A→traced）。
- (3) **精度の公表値が無い**＝GA4挙動モデルの精度は非公表。よく引かれる「70%回復」は2021 Google Ads blog（S一次）の広告側の数字でGA4挙動モデルの精度ではない。発動閾値も非公開（目安1日1,000アクティブ＋同意700だが正確値非公表）。

**根拠URL**：
- https://blog.google/products/marketingplatform/360/conversion-modeling-through-consent-mode-google-ads/ （S一次・「70%超回復」の出所）
- https://plausible.io/blog/consent-mode-ga4-modeled-data （A・OSS計測側の解説）
- https://clickport.io/blog/ga4-consent-mode-modeling （A→traced・非分離/BigQuery非出力/精度非公表）
- https://prooflytics.io/blog/ga4-modeled-conversions-explained （A→traced）
- https://www.searchenginejournal.com/the-conversion-setup-errors-that-break-smart-bidding/584671/ ＋ https://consently.net/blog/conversion-modeling-consent （A→traced・「モデル化データ→Consent Mode→スマート入札に供給・観測+推計の混合総数で入札が最適化を続ける」＝起源＝推計の本当の客は入札機械）

**現物の状態（免疫確認・grep根拠）**：
- `handoff-demo/app.mjs` / `handoff-demo/causal.mjs` / `index.html` に `model|modeled|estimate|impute|synthetic|fabricate` の参照は **grep 0件**＝Lokuは推計を一切足さない。
- 効果台帳の率は**必ず母数を同伴**＝`outcome_rate: visitors ? Math.round(bookedFriends.size / visitors * 10000) / 100 : null`（app.mjs 322-323行・母数0なら率でなく `null`→表示は「-」341行）／`booked_rate: r.n ? Math.round(r.booked / r.n * 100) : 0`（1028行・nを割る＝母数0で率を出さない）。
- change-outcomes は baseline/treatment を**実 friend_id の集合メンバーシップ**で数える（1042-1049行）＝観測のみ・推計なし。
- 同意拒否者は `identity{consented}`（app.mjs 51行）・`opt_out`（60行）・`profiling_opt_out`（65,198行）でタグ/プロファイリング/配信から外すが、**来訪者数（分母＝anons.size 315行）には“来たが計測拒否”として正直に残す**＝GA4が「同意拒否者の成約を推計で埋める」のと正反対＝P21（consent拒否の匿名分母）そのもの。
- 因果（causal.mjs 245行）は**物理的に観測した箱エンゲージメント**（`eng = Number(be?.[k]) || 0`・21-30行）から離脱を導出＝埋めるべき“機械”を持たない。

**免疫の型（第9型）**：「欠測を推計値(ML)で埋めて可視の総数にこっそり混ぜる」設計への免疫を、Lokuは「欠測をunknownで正直に立て・率にn同伴・因果入力は観測イベントのみ」で持つ。第54（Privacy Sandbox＝乗らなかったのは偶然でなく設計）の“捏造しない版”。**核心＝推計の本当の客はスマート入札（自動入札は完全な数がないと最適化が壊れる）であって店主ではない**＝Lokuの受け手は真実が要る店主ゆえ**埋める動機が構造的に不在**＝「数字を作らない」は禁欲でなく顧客が違うことの必然。

**守るべきガード（対策案・番犬）**：
1. **効果台帳（cause-outcomes/change-outcomes）と因果（causal.mjs）の入力は観測イベント（friend_id×視線×予約）のみ**とし推計/モデル値を混ぜない。将来 “modeled/estimated conversions” 相当を足すなら、**observed/modeled を必ず分離フラグで別表示し、可視の総数に黙って混ぜない＝混ぜた瞬間に鳴る赤テスト（禁止テスト＝番犬）**（第50配送保証・第54 Privacy Sandbox で確立した将来ガードの再利用）。
2. 同意拒否の欠測は**P21の匿名分母**で「来訪はしたが計測拒否」と正直に立て、率には必ず**P25の小セル床＋n同伴**を効かせ、推計で埋めない。
3. 店主がGA4を併用する場合の位置づけ＝**GA4は推計で膨らむ／Lokuは混ぜない観測の底値（基準線）**＝「GA4－Loku の差 ≒ 推計の層」。正直な数（Loku）が“少なく見える”理由を店主に説明できるようにする（店主教育の論点＝Daiya領分）。

**検証方法**：`model|modeled|estimate|impute|synthetic` grep 0件の回帰／率が母数0時に `null`→「-」表示で捏造率(100%等)を出さない負のテスト／同意拒否者が分母には残るが profiling には乗らない回帰／将来モデル値を足すテストブランチで「observed/modeled 非分離なら赤」の番犬。

**優先度**：低（現物は既に免疫＝grep 0件＋率にn同伴＋母数開示＋観測のみの因果。番犬の明文化が最軽量・最優先）。しきい値・実装・QA・店主向け説明の設計はDaiya／メイン領分。

- **⚠️見廻り(lp-mimawari)へ申し送り**：Consent Mode v2 の全面強制＋2026-04モデル閾値厳格化はEEA/UK中心＝**日本主戦場での同意取得の要否・「推計で埋めた数を店主レポに出すこと」自体の景表法/優良誤認の観点**はDaiya/見廻り領分の法的判断。

- **⚠️番人(qa-auditor)へ申し送り**：品質チェックに「**効果台帳・因果の入力に観測外の推計値が混ざっていないか（`model|estimate|impute` grep 0件・率にn同伴・母数0で率を出さない）**」を1項目として提案。小Nで最も暴れる箇所。

- **起源（origins.md 記録済）**：なぜ“欠測を推計で埋める（コンバージョン・モデリング）”は生まれたか＝2020年前後、①3rdクッキー廃止 ②GDPR型同意拒否 の二方向で広告の観測データに穴が開き、そのまま出すと報告上コンバージョンが急落（実際は売れているのに数字だけ落ちる）。Googleは2021年、同意客の行動から不同意客の成約を機械学習で推計して埋める仕組みを導入。なぜ“今この形”か＝単なる見栄えでなく**スマート入札（自動入札）が“完全な数”を前提に動く**から＝欠けた数では入札AIの学習が偏り広告費最適化が壊れる＝推計は**入札機械を止めないための燃料**として設計された。統計学の**欠損値補完（imputation）の広告・大N前提版**。無かった時代＝測れた分だけ出し穴は「不明」で残した。Lokuへの回答＝Lokuの因果は物理観測した実名×視線イベントだけを入力にし埋めるべき“機械”を持たない＝**補完の動機そのものが構造的に不在**＝「数字を作らない」は流行への逆張りでなく、受け手が入札AIでなく店主だから成り立つ設計の必然（第54「乗らなかったのは設計」の捏造しない版）。

## 追加観点（2026-09-13・目付第58回巡回からの還流／P0＋P19＋P22 への追加観点・新種P番号は起こさない・コード無変更）

### 【P0＋P19＋P22 追加観点・第58回巡回（2026-09-13）／iOS「低データモード（Low Data Mode）」への免疫確認＋前方ガード（第10型免疫）】新種P番号なし

**前提**：新種は起こさない＝第44回P28以来14回連続で新種なし（45〜58）。**追記前に本ファイル全読＝P0〜P29（P4/P24欠番）＋P35をgrep**し、「Low Data」既存0件・「Save-Data」9件（データセーバー一般＝別文脈）を確認。本項はP0（離脱時フラッシュ）／P19（sendBeacon返り値未使用）／P22（装置の死活＝ビーコン到着心拍）の射程内の追加観点。**コードは触っていない。** 採否・実装・QAはDaiya／メイン領分。

**現象（ビート1・S一次）**：iOS（13以降・2019）の**低データモード**は、データ節約のためシステムが**discretionary/background（急がない・自動・裏の）通信を後回し/停止**する（Background App Refresh停止・自動更新/自動再生停止・写真同期停止・ストリーム品質低下）。一方**ユーザー起点の前面タスクは優先して通す**（Apple公式サポート 102433・S一次）。開発者向けには `URLSession` の `isDiscretionary`、Network framework の `allowsConstrainedNetworkAccess`（既定true）/`allowsExpensiveNetworkAccess` で通信を「後回し可」と分類し、OSがそれを見て止める（WWDC19 Session 712・S→traced）。
**さらに**：**SafariはWebページに低データ状態を一切通知しない**＝Save-Dataヘッダ非送信・`prefers-reduced-data` 実質非対応（MDN・S／http.dev B→traced）。＝JS/CSS/サーバから「この訪問者は低データモードか」を検知する標準手段が無い（主戦場のiOS Safari/LINE内WKWebViewで信号が来ない）。

**なぜ免疫か（現物）**：loku-attn.js の送信は `navigator.sendBeacon(FLUSH_ENDPOINT,…)` のみ（index.html 473行）、発火は `visibilitychange`(hidden) 主＋`pagehide` フォールバック（475-476行）。**周期的バックグラウンド送信・keepalive fetch・Background Sync・再送キューを一切持たない**＝低データモードが止める“後回し通信”を**そもそも使っていない**。sendBeacon-at-visibilitychange は「離脱という前面操作に紐づく前面通信」＝低データモードの止める discretionary/background 区分に構造的に入らない＝**第10型免疫**（第46 低電力／第52 オフライン離脱に続く“端末状態が送信可否を裏で決める”家系の第3例で、同じ一手＝前面1発sendBeaconで効く）。

**残る穴（増幅器であって新種でない）**：
1. **P19（返り値未使用）**：現物は sendBeacon の返り値（キューに載れば true／載らねば false）を見ておらず失敗時の再送も無い。低データモードのユーザーは弱電波/データ上限近接のセルラー（＝主戦場 広告→LP→LINE の中心）に偏りやすく、悪条件で false 返却＝**黙って落ちる確率が上がる**。低データモードは“新しい穴”でなく**既存P19の当たりやすさを上げる増幅器**。
2. **原因ラベルが付かない**：Safariが低データ状態を通知しない以上、取りこぼしは「どのセッションが低データだったか特定不能＝原因不明の減り」として現れる。

**守るべきガード（番犬・現状は既に満たしている）**：
1. 送信は現状どおり**離脱時sendBeacon 1発（前面）に限定**し、周期的バックグラウンド送信・keepalive・Background Sync・重い再送キューを足さない。**足すなら**低データ/低電力/オフラインの三敵に対する取りこぼし率を計測すること（足した瞬間に低データ層で系統的に取りこぼす＝設計変更時の見張り点）。
2. **sendBeacon の返り値を見て false を数える**（P19対策の再掲）＝原因（低データ）は特定できなくても“落ちた量”は正直に可視化できる。
3. 欠測は**P22のビーコン到着心拍で全体率として見張り、個別セッションに“低データ推定フラグ”を捏造しない**（数字を作らない＝信号が来ない以上、推測でタグ付け・水増ししない）。

**検証方法**：現物grep `isDiscretionary|Background Sync|setInterval.*beacon|keepalive` が 0件の回帰／sendBeacon が false を返す条件（大ペイロード・弱電波シミュレーション）での false カウンタの負のテスト／送信経路が visibilitychange+pagehide の前面2点に限定されている回帰。

**優先度**：低（現物は既に免疫＝送信が前面1発・後回し通信ゼロ。返り値falseカウンタの明文化＝P22心拍への相乗り＝が最軽量で有用）。しきい値・実装・QAはDaiya／メイン領分。

- **根拠URL**：Apple Support「Use Low Data Mode」 https://support.apple.com/en-us/102433 （S一次・本体egress遮断＝検索経由trace・要旨確定）／WWDC19 Session 712「Advances in Networking, Part 1」 https://wwdcnotes.com/documentation/wwdc19-712-advances-in-networking-part-1/ （discretionary/allowsConstrainedNetworkAccess・S→traced）／MDN sendBeacon https://developer.mozilla.org/en-US/docs/Web/API/Navigator/sendBeacon （S・離脱時定石）／MDN Save-Data https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Save-Data ・prefers-reduced-data https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-reduced-data （Safari非対応・S）／http.dev「Save-Data」 https://http.dev/save-data （Safari not supported・B→traced）／Ctrl.blog「Safari's Beacon API problems」 https://www.ctrl.blog/entry/safari-beacon-issues.html （A・可視遷移でのみ発火）／Huli「64KiB Limitation of sendBeacon」 https://blog.huli.tw/2025/01/06/en/navigator-sendbeacon-64kib-and-source-code/ （A・false返却＝P19根拠）

- **⚠️番人(qa-auditor)へ申し送り**：品質チェックに「送信経路に後回し通信（isDiscretionary/Background Sync/周期送信/keepalive）が混ざっていないか＝端末状態（低電力/オフライン/低データ）で系統的に取りこぼさないか」＋「sendBeacon返り値のfalseカウント有無」を回帰項目として提案。

- **起源（origins.md 記録済・57件目）**：なぜ低データモードは生まれたか＝従量制/上限付きモバイル通信でアプリが裏で通信して「気づいたらギガが尽きる」不安が蔓延・従来はアプリごと手動オフで煩雑→2019 iOS13でAppleが「このネットワークでは節約」の1トグルでOSが横断的に後回し通信を止める仕組みを導入。“今この形”の理由＝OSが essential(前面)/discretionary(後回し) の線引きを一元的に持ち、アプリは isDiscretionary/allowsConstrainedNetworkAccess で分類して従う責任分担。Lokuへの回答＝OSが引いた「前面は最後まで通す／後回しは止める」の境界線上で、sendBeacon-at-visibilitychange は前面側に構造的に居る＝端末の節約設定が来ても崩れない（sendBeaconが“離脱時でも通る前面通信”として設計された歴史と同じ思想の上に乗っている）。

## 追加観点（2026-09-14・目付第59回巡回からの還流／P0＋P19＋P4＋P2 への追加観点・新種P番号は起こさない・コード無変更）

### 【P0＋P19＋P4＋P2 追加観点・第59回巡回（2026-09-14）／iOS 27・Safari 27 安定版の答え合わせ（fetchLater/Background Sync未搭載＝sendBeacon据え置き）＋Notify Me（ブラウザ自身の自動再訪）へのP2免疫確認（第11型免疫）】新種P番号なし

**前提**：新種は起こさない＝第44回P28以来**15回連続で新種なし**（45〜59）。**追記前に本ファイル全読＝P0〜P29（P4/P24欠番）＋P35をgrep**し、「Notify Me」既存0件・「fetchLater」は種としては P4（欠番・未実装トリガー）としてのみ言及を確認。本項は P0（離脱時フラッシュ）／P19（sendBeacon返り値未使用）／P4（fetchLaterへの置換検討＝WebKit実装待ちの休眠種）／P2（bot・非人間の除外）の射程内の追加観点。テーマ＝ビート1「計測精度の敵」＝**宿題の最重要持ち越し「iOS 27/Safari 27 安定版=2026-09-14=最短の答え合わせトリガー」が本日点火**。約30回続いた「版動かず据え置き」が版動でついに決着。**コードは触っていない。** 採否・実装・QAはDaiya／メイン領分。

**現象(a)・S一次（版が動いた）**：**iOS 27 / Safari 27 の安定版が本日2026-09-14に一般公開**（Apple公式リリース＝版が実際に動いた）。安定版27の新機能は customizable `<select>`／スクロールアンカリング／WebAssembly JSPI／`:heading` 等が中心（WebKit公式beta告知＝「58新機能・525修正・大半は既存機能の挙動を正しくする品質向上」）。**離脱送信の官製代替は依然ゼロ**＝
- `fetchLater()`（離脱時にブラウザが都合のいい時に確実に送る予約送信）は **Safari 27安定版でも未搭載**（caniuse／web-features-explorer＝「Chromiumは2025-04出荷済／WebKitはstandards-positions支持表明＋実装bug open」）。
- **Background Sync API も Safari 未対応が継続**（lambdatest／caniuse）／pending beacon も同様。
- ＝主戦場iOSには「離脱の瞬間に前面で1発投函する `sendBeacon`」より堅い官製の選択肢が今なお存在しない。

**現象(b)・A（機構・複数一致）**：Safari 27の目玉「**Notify Me**」（Apple Intelligenceで自然言語指定→ブラウザが定期的にページを見に行き変化を通知）が正式搭載。頻度は最短1時間〜日/週/月（実務は1日1回級に保守的）・要Apple Intelligence（iPhone 15 Pro以降）・**EU/中国は非提供＝日本（主戦場）は提供対象**。技術的な要＝**背景チェックは「生HTMLを読むだけ＝完全描画でない／JSで後から作った値は比較対象に無いことがある」＝生HTML取得であってJavaScriptの実行・描画を伴わない**（PageCrawl.io／MacRumors 複数一致）。

**なぜ免疫か（現物）**：
- (a) 離脱送信＝loku-attn.js は `navigator.sendBeacon(FLUSH_ENDPOINT,…)`（index.html 473行）＋発火は `visibilitychange`(hidden)主＋`pagehide`（475-476行）のみ＝**fetchLater/Background Sync という“後で送る官製キュー”を使っていない**＝Safariに来ていない以上、乗り換え先が無い＝**P0の現行設計を変える理由が今回も生じない**（版が動いても据え置きが正解）。
- (b) Notify Me＝Lokuの計測は loku-attn.js が**JSとして初期化→tick()で滞在/視線を積む→離脱時sendBeacon で受け口(app.mjs)へ投函**する流れ。**JSを一切動かさないNotify Meの自動再訪は初期化にも到達せず受け口へ1件も届かない**＝“人でない自動再訪”が のべ来訪回(P15/P16)・reach・分母(anons.size 315行) を水増しできない＝**P2（非人間の除外）が「除外ロジックを働かせるまでもなく、そもそも入ってこない」形で成立**＝第11型免疫（第46低電力／第52オフライン／第58低データ＝“端末状態→送信可否”家系に続く、“ブラウザの新挙動→JS非実行ゆえ計測に届かない”型）。

**Lokuの構造的優位（翻訳の核）**：サーバログ型や「HTML埋め込み1pxピクセル」型の計測なら、Notify Meの生HTML取得で**幽霊訪問が水増しされうる**のに対し、Lokuは**“JSが走って人が視線を置いた”を条件に測る**からその混入経路を持たない＝ブラウザAI時代の“非人間トラフィック増”局面で**相対的に有利**。「人が能動的に見た瞬間だけを数える」定義（実名×視線）が、ブラウザが能動的に動く時代に自動的に“非人間を弾く境界線”として働く。

**守るべきガード（番犬・現状は既に満たしている）**：
1. 離脱送信は fetchLater 等の**“未Safari実装API”へ早合点で乗り換えない**（版が動いた本日、安定版27でも未搭載を確定＝乗り換えれば主戦場iOSで離脱データが丸ごと消える）。WebKitが実装した時に初めてP4（sendBeacon→fetchLater置換検討）を再開する。
2. **計測はJS(sendBeacon)経由に一本化し、LP生HTMLに計測ピクセル(img/1px beacon)やHTML直書きのイベント送信タグを足さない**＝足すとNotify Meの生HTML取得で非人間の幽霊訪問が水増しされうる（P2の唯一の残り穴＝現状は経路を持たず免疫）。
3. sendBeacon の返り値 false を数える（P19の再掲）＝端末状態/悪条件での取りこぼし量を正直に可視化。
4. Notify Me が将来**JS実行版へ進化**した時、または**生HTML内のサブリソース(img/pixel)を取得する**ことが判明した時は P2 を再評価（watchlist継続）。

**検証方法**：現物grep `fetchLater|Background Sync|registerSync` が 0件の回帰／LP生HTMLに `<img>` 系計測ピクセル・HTML直書き送信タグが無いことの回帰／sendBeacon false カウンタの負のテスト（P19再掲）。

**優先度**：低（現物は既に免疫＝離脱はsendBeacon一本・計測はJS経由一本＝Notify Meの生HTML取得に触れる経路が無い）。しきい値・実装・QA・店主向け説明はDaiya／メイン領分。

- **根拠URL**：Apple Developer「Safari 27 Release Notes」 https://developer.apple.com/documentation/safari-release-notes/safari-27-release-notes （S一次・版動／本体はJSレンダのため検索スニペット＋二次一致でtrace）／caniuse「fetchLater」 https://caniuse.com/wf-fetchlater （A・Safari未対応）／web-features explorer「Limited availability」 https://web-platform-dx.github.io/web-features-explorer/limited-availability/ （A）／LambdaTest「Background Sync on Safari」 https://www.lambdatest.com/web-technologies/background-sync-safari （A・未対応）／wpt-interop #1069 https://github.com/web-platform-tests/interop/issues/1069 （A）／MacRumors「iOS 27: All the New Safari Features」 https://www.macrumors.com/guide/ios-27-safari/ （A・機能/機構）／MacRumors「Safari can monitor a webpage」 https://www.macrumors.com/2026/06/08/safari-monitor-webpage-notify-updates/ （A→traced・bot負荷懸念）／Macworld「macOS 27 Safari Notify Me」 https://www.macworld.com/article/3159801/my-fingers-already-love-this-macos-27-safari-feature.html （B→traced）／PageCrawl.io「Safari Notify Me: How It Works」（生HTML読み取り・JS非実行の機構＝スニペット原文／egress遮断でtrace）。

- **⚠️番人(qa-auditor)へ申し送り**：品質チェックに「計測送信がJS(sendBeacon)経由に一本化されているか＝LP生HTMLに計測ピクセル(img/1px beacon)やHTML直書き送信タグが混ざっていないか（＝Notify Me等のブラウザ自動再訪＝生HTML取得で非人間トラフィックを水増ししないか）」＋「fetchLater/Background Syncへ未実装のまま乗り換えていないこと」を回帰項目として提案。

- **⚠️見廻り(lp-mimawari)へ申し送り**：Safari 27のクリックID剥がし拡大（si/twclid/Threads）・IP層アド網遮断・CDP(Segment/Tealium)のフィンガープリント分類（第三者WebKitソース解析＝B→traced／Apple公式ノートは非明言）＝計測タグ/CDP運用の適法・ポリシー適合の論点。法的判断・採否はDaiya/見廻り領分。

- **起源（origins.md 記録済・58件目）**：なぜ「ブラウザ自身のページ監視（Notify Me）」は生まれたか＝在庫再入荷/値下げ/予約枠/チケット販売を待つ人が同じページを手で何度も再読み込みする不便（＝時間の浪費・見逃し不安）を解消するため。従来はVisualping/Distill等の監視SaaSに月額を払う層がいた（Notify Meはそれを置き換える）。“今この形”の理由＝Apple Intelligence（オンデバイス言語モデル）で「入荷したら教えて」と自然言語で監視条件を指定・変化を要約通知できるようになった＝“自然言語で頼める”が核。負荷/プライバシー配慮から**生HTMLを読むだけ・JS非実行・保守的頻度・オンデバイス**の控えめ設計を選択。Lokuへの回答＝Notify Meがあえて“JSを動かさない”設計を選んだことがLokuの盾＝Lokuは“JSが走って人が視線を置いた”を測るからこの自動再訪は入り口に届かない＝**「人の能動を軸に据えた設計は、機械の能動が増えても崩れない」**（sendBeaconが「離脱という前面操作は通す」設計だったのと同じ思想）。

## 追加観点（2026-09-15・目付第60回巡回からの還流／causal.mjs＋P25＋鉄則「数字を作らない」への追加観点・新種P番号は起こさない・コード無変更）

### 【causal.mjs＋P25＋鉄則「数字を作らない」追加観点・第60回巡回（2026-09-15）／ビート2「計測・分析技術」＝A/Bテストの“覗き見問題(peeking problem)”への免疫確認＋質的confidenceを統計的有意と偽らないガード】新種P番号なし

**前提**：本追記は**新規P番号を起こさない**。既存の `causal.mjs`（因果の入力純度・第54/57で還流）＋**P25（小セル抑制＝率にn同伴）**＋鉄則「数字を作らない」への**追加観点**。追記前に本ファイル全読＝`有意/significance/p-?value/信頼区間/peeking/逐次/sequential` を主題に持つ既存種が無いこと、および P0〜P29＋P35（P4/P24欠番）のいずれも「A/Bの仮説検定・早止め・確度の水増し」を主題化していないことを確認した。テーマは第59回宿題「次回の最有力＝B2未踏サブ（B2は第57=最後・B1が58/59で版動2連続ゆえ回避）」の直行消化。**コードは触っていない。**

**現象（業界＝S/A一次）**：伝統的な固定サンプルA/Bテストは「事前に決めたサンプル数に達するまで結果を見ない」前提でp値・有意水準が設計されている。ところが途中で覗いて“有意に見えた瞬間に止める”（＝覗き見問題 peeking / optional stopping）と、本来5%の偽陽性が**26〜40%超まで膨張**する（Evan Miller「How Not To Run An A/B Test」A＝「10回覗くと1%有意は実質5%有意」／arXiv:1512.04922 Johari-Pekelis-Walsh-Bhat「Peeking at A/B Tests / Always Valid Inference」S・KDD2017／「毎バッチ覗いてp<0.05で止めると実際は26.1%」）。業界の対処＝**逐次検定 sequential testing / always-valid inference**（Optimizely「Stats Engine」＝mSPRT＋FDR制御・Stanford共同 S/A vendor一次／GrowthBook v2.1 Sequential Testing＝anytime-valid p値・confidence sequences＋「最小メトリクス合計に達するまで結果を隠す」早覗き防止 A・OSSツール一次）。**ベイズも免疫でない**＝outcome-based optional stopping（見て止める）はベイズでも偽陽性を膨らませる（alexmolas 2025-10 A／arXiv:1602.05549 S）＝ベイズの利点は「どのサンプル数でも P(B>A) を今その瞬間の確率として解釈できる」ことであって「いつ止めても頻度論的誤り率が守られる」ことではない（“解釈可能”≠“妥当に止められる”）。小トラフィックの現実＝「1,000セッション/variant/月＋30CV/variant/月」が下限・800訪問/月では20%改善検出に4〜6か月＝低トラフィックは有意検定が届かず「質的調査（実測滞在・セッション録画・離脱アンケ）で摩擦を直せ」が定石（convert.com A）。

**現物（Loku）＝免疫の根拠**：`grep -rniE '有意|significance|p-?value|p値|信頼区間|confidence interval|統計的' index.html handoff-demo/*.mjs` ＝**0件**。`causal.mjs` の `confidence` は入力（exit_type/reached_depth/box_engagement）から**ルールで一意に決まる質的ラベル(high/medium/low)**（42-63行）＝**頻度論的な仮説検定を持たない＝途中で覗いて膨らむp値そのものが存在しない**＝**覗き見問題に構造的に免疫（第12型免疫＝“検定を持たないゆえの免疫”＝第7型「業界が賭けた機構の生死」/第11型「そもそも入ってこない」に続く新分岐＝“土俵に上がらないゆえの免疫”）**。効果台帳も観測値＋n同伴（P25小セル床）で、有意判定で早止めする設計を持たない。GrowthBookの「最小合計に達するまで隠す」ガードはLokuのP25（薄いセルは率を出さず件数だけ／率にn同伴）と同思想＝業界の先取り。

**loku-attn.js / app.mjs / causal.mjs への対策案（＝守るべきガード。実装・採否・しきい値はDaiya/メイン領分）**：
1. **質的confidenceを統計的確度に言い換えない**：店主向けUI（strategy.html等）で `causal.mjs` の `confidence`(high/medium/low) を「統計的に有意」「95%の確率で効果あり」等の頻度論的確度に化けさせない。＝業界が10年かけて捨てた“偽りの精度(false precision)”を輸入しない。small N（1スタジオ）で「有意です」と見せると、店主はまぐれ（4件に1件はノイズ）を本物と誤認して施策判断を誤る。＝confidenceは“目安のラベル”として提示。（最軽量・最優先＝運用規律の明文化のみ）
2. **将来A/B比較を足すなら覗き見を禁じる**：効果台帳をLPのvariant間比較(A/B)に使う改修をするなら、固定サンプルの覗き見（勝ってたら即止め）を禁じ、①always-valid/逐次法(mSPRT/confidence sequences)か②事前サンプル数固定＋待つ、のいずれか＋**必ずn同伴**。ベイズ P(B>A) を足す場合も「見て止める」を許すと免疫でない＝この一線を禁止テスト（番犬）で守る。
3. **観測値＋因果ラベル＋nで“断定せず示す”を維持**：業界の逐次検定“軍拡競争”に乗らず、Lokuは「勝った/負けた」を仮説検定で断定しない道（＝小Nの正解であり覗き見問題の最強免疫）を維持。

**検証方法（メイン/番人領分の回帰）**：①現物grep `有意|significance|p-?value|信頼区間|confidence interval` 0件の回帰 ②`confidence` が数値の確度でなく列挙ラベル(high/medium/low)であることの型テスト（第57「observed/modeled非分離なら赤」の番犬の隣接） ③将来A/B比較機能を足したら「固定サンプルを途中覗きで早止め」する分岐が存在すれば赤テスト ④効果台帳の率表示にn（分母）が同伴し、薄いセルは率を出さない回帰（P25）。

**優先度＝低**（現物は既に免疫。(1)の運用規律明文化が最軽量・最優先）。**コードは触っていない。** 採否・優先度・しきい値・実装・QAはDaiya／メイン領分。統計的妥当性＝計測精度の領分ゆえ法規制の申し送りなし（見廻り領分ではない）。

出典：evanmiller.org/how-not-to-run-an-ab-test.html（A）／arXiv:1512.04922・dl.acm.org/doi/10.1145/3097983.3097992（S）／support.optimizely.com Statistical analysis methods overview・optimizely.com Stats Engine story（S/A）／docs.growthbook.io/statistics/sequential（A）／alexmolas.com 2025-10-30・arXiv:1602.05549（A/S）／convert.com/blog/a-b-testing/ab-testing-stats（A）。2026-09-15確認。

## 追加観点（2026-09-16・目付第61回巡回からの還流／P7＋P0 への追加観点・新種P番号は起こさない・コード無変更）

### 【P7＋P0 追加観点・第61回巡回（2026-09-16）／ビート1「計測精度の敵」＝bfキャッシュの“適格性(eligibility)”はP7復帰計上の前提条件＝資格を落とすとP7（数え漏らし）とは逆向きの水増しへ反転】新種P番号なし

**前提**：本追記は**新規P番号を起こさない**＝第44回P28以来**17回連続で新種なし（45〜61）**。既存の **P7（bfキャッシュ復帰時の新ビュー計上＋per-viewカウンタリセット・pageshow/persisted）** と **P0（離脱時flush＝visibilitychange(hidden)＋pagehide・unload/beforeunload不使用）** への**追加観点**。追記前に本ファイル全読＝P0〜P29＋P35（P4/P24欠番）をgrepし、既存のP7は「ページが**既に**bfキャッシュ適格である前提で“復帰の瞬間(pageshow persisted)をどう数えるか”」を主題にしており、**その一段上流＝“そもそも冷凍に入れる資格(eligibility)を保てているか／資格を落とす改修を番犬で止める”は未主題**であることを確認した。テーマは第60回宿題「B3を再最有力・ただし新鮮S/A主役があるか先に実探索→空振りなら次点(b)＝ビート1未踏サブ（WebView新ライフサイクル/BFCache on iOS等）」に従い、B3実探索が7回連続枯れ（53-59＋今回）ゆえ次点(b)へ逸脱した直行消化。**コードは触っていない。** 採否・実装・QA・しきい値はDaiya／メイン領分。

**現象（機構＝S/A一次）**：ブラウザは「戻る/進む」を高速化するため離脱ページを破棄せず**丸ごと冷凍してメモリに保管（bfキャッシュ／WebKitでは Page Cache）**するが、**冷凍を許すページには“資格審査”がある**：
- **`unload`/`beforeunload` ハンドラの登録**＝desktopのChrome/Firefoxは即**失格**（冷凍しない）。**モバイルのChrome/Safariは `unload` 付きでも一応冷凍を試みる**（unloadがモバイルでは元来ほぼ不発＝壊れるリスクが低いため）＝**主戦場iOSは desktop より資格審査が緩い**が、混在するdesktop/Chromium流入では即失格＝挙動が割れる（WebKit「Page Cache II – The unload Event」S／frontendchecklist・nitropack B→traced）。
- **`Cache-Control: no-store` 応答**＝伝統的に失格。**Chromeは2025-26で「no-storeでも安全なら冷凍する」方向へ緩和**（機微データ配慮でタイムアウトを10分→**3分**に短縮・fetch/XHR応答が no-store／特定API使用なら依然失格）。**WebKit/Safariは挙動が別**（Safariは以前から no-store ページも冷凍する報告＝Apple Dev Forums 730319）＝**資格審査はブラウザごとに違う**（Chrome for Developers「Enabling bfcache for Cache-Control: no-store」S）。
- **open接続**＝**WebSocketは失格要因から緩和**（Safariは entry時に接続を切って冷凍に入れる方式へ＝WebKit standards-positions #648 S）。
- **`pagehide` は冷凍互換**＝登録しても資格を失わない（＝`unload`の正しい後継）。

**現物（Loku）＝適格性の根拠**：`grep -nE "unload|beforeunload|pagehide|visibilitychange|pageshow|Cache-Control|no-store" index.html` ＝離脱送信は **`visibilitychange`(hidden)主＋`pagehide`フォールバック＋`navigator.sendBeacon`**（index.html 461・473・475-476行）、**462行に「beforeunload/unloadはモバイルで壊滅するため使わない」と明記**＝**`unload`/`beforeunload` 不使用＝bfキャッシュ適格を維持**。`Cache-Control: no-store` は index.html にも app.mjs（handoff-demo/app.mjs）にも**0件**。持続WebSocket/EventSource等の冷凍を阻む接続も現物になし。＝**現物は既にbfキャッシュ適格**＝“戻る”は冷凍/解凍の高速パスに乗れる状態。

**なぜ重要か（P7との関係＝穴の“向き”が資格で反転する）**：
- **資格あり＋pageshow(persisted)未対応**＝“戻る”は冷凍復帰で `load`/`DOMContentLoaded` 再発火せず＝計測が**数え漏らし**（GA4も「2ページ見たのに1pv」）＝**これが既存P7が塞ぐ穴（過少）**。
- **資格なし（＝上記のどれかで失格）**＝“戻る”が**毎回フル再読み込み**＝`load`再発火＝匿名ID/tick/セッションが取り直され＝**同一人物の続き来訪が“別の新規来訪”に化けて二重計上（過剰）**＝**P7とちょうど裏表の穴**。
- ＝**適格性はP7が発火する前提条件**。資格を失うとP7の pageshow(persisted) はそもそも鳴らず、代わりに identity層（P9名寄せ）に「フル再読込＝新規initを同一人物へ再結合する」負荷が丸ごと乗る。**資格を保てば往復は冷凍で1来訪に収まり、名寄せ負荷も減る**。

**loku-attn.js / app.mjs / LP応答ヘッダ への対策案（＝守るべき番犬。実装・採否・しきい値はDaiya/メイン領分）**：
1. **`unload`/`beforeunload` を足さない**（現状466-476行は不使用＝維持）。特に「本当に離れますか？」の離脱防止ダイアログ（`beforeunload`）や `unload`での最終送信を“良かれと思って”足すと、desktop/Chromium流入で即失格＝“戻る”がフル再読込に化ける。離脱送信は現行の `pagehide`＋`visibilitychange`＋sendBeacon（冷凍互換）を維持。
2. **本番LPのHTML応答に `Cache-Control: no-store` を付けない**（現状0件＝維持）。付けると（Safari/Chromeで挙動は割れるが）冷凍タイムアウト短縮や失格の可能性＝“戻る”水増しの入口。動的LPで no-store が要る場合も、計測の観点では「冷凍資格を落とす副作用」を認識した上でDaiyaが採否判断。
3. **冷凍を阻む持続接続を計測目的で常設しない**（現状なし＝維持）。
4. **P7（pageshow/persisted復帰計上）を入れる時は“資格あり”が前提**＝適格性を先に確認してからP7を設計（資格がなければP7は永遠に鳴らず、代わりにP9名寄せで“フル再読込の新規init”を同一人物へ再結合する設計が要る）。

**検証方法（メイン/番人領分の回帰）**：①現物grep `unload|beforeunload` が離脱送信経路に**0件**の回帰（`pagehide`/`visibilitychange`のみ）②本番LPのHTML応答ヘッダに `Cache-Control: no-store` が無いことの実機確認（curl -I 等）③（P7実装時）“戻る”で bfキャッシュ復帰した往復が **1来訪**として数えられ、フル再読込による新規init＝別来訪への化けが起きない負のテスト④（Chromium流入の診断補助）`performance.getEntriesByType('navigation')[0].notRestoredReasons` で復帰不成立の理由を自己診断（**Chromium専用＝Safariでは読めない**＝主戦場は実機観察が最終審級）。

**優先度＝低**（現物は既に適格＝“既に正しい設計を将来の改修から守る番犬”。(1)(2)の運用規律明文化＝「離脱送信にunload/beforeunloadを足さない・LPをno-store化しない」が最軽量・最優先）。**コードは触っていない。** 採否・優先度・実装・QAはDaiya／メイン領分。適格性＝純・計測精度の領分ゆえ法規制の申し送りなし（見廻り領分ではない）。

- **根拠URL**：WebKit「WebKit Page Cache I – The Basics」 https://webkit.org/blog/427/webkit-page-cache-i-the-basics/ （S一次・機構）／WebKit「WebKit Page Cache II – The unload Event」 https://webkit.org/blog/516/webkit-page-cache-ii-the-unload-event/ （S一次・unloadと冷凍可否＝適格性の起源）／WebKit standards-positions #648「WebSocket BFCache integration（Disconnect on entry）」 https://github.com/WebKit/standards-positions/issues/648 （S一次・open接続の緩和）／Chrome for Developers「Enabling bfcache for Cache-Control: no-store」 https://developer.chrome.com/docs/web-platform/bfcache-ccns （S・no-store緩和/3分タイムアウト・egress遮断で検索経由trace）／Chrome for Developers「bfcache notRestoredReasons API」 https://developer.chrome.com/docs/web-platform/bfcache-notrestoredreasons （S・自己診断API）／Apple Developer Forums thread 730319（Safariが no-store でも冷凍する報告・B→traced）／jangwook.net「One listener costs you the back button: six bfcache probes」（2026・A・実装者棚卸し）／melin「visibilitychange Not Working in Safari」2026-07-01（A・P0補強）／oneuptime「Make Browser Beacons More Reliable During Navigation」2026-08-11（A・flush=チェックポイント）。2026-09-16確認。

- **⚠️番人(qa-auditor)へ申し送り**：品質チェックに「(a)LP本体HTML応答に `Cache-Control: no-store` が無いか (b)離脱送信経路に `beforeunload`/`unload` を足していないか（＝bfキャッシュ資格を落として“戻る”をフル再読込＝別来訪へ水増ししないか） (c)P7復帰計上を入れた時にP1単調増加マージと衝突せず“戻る1回＝1来訪”に収まるか」を回帰項目として提案。

- **起源（origins.md 記録済・60件目）**：なぜ `unload` は bfキャッシュの“敵”になり、その解決として `pagehide`/`pageshow(persisted)` がわざわざ発明されたのか＝古いWebの「ページの一生は load で始まり unload で終わる＝離れる＝破棄」という素朴な世界観が、bfキャッシュ（破棄せず冷凍）の登場で壊れた＝「離れるが破棄されない（また戻る）」ページで unload を鳴らすのは意味的に嘘＝ブラウザは「unloadを律儀に鳴らす（冷凍を諦める）」か「冷凍優先（unload鳴らさず）」の板挟みに（WebKit「Page Cache II – The unload Event」がこの矛盾を正面から論じた）。解決＝HTML5が `pagehide`（隠れる/冷凍される時）と `pageshow` に `event.persisted`（冷凍からの復帰か）を持たせ、「破棄」と「冷凍」を別の合図に分けた＝資格を失わずに離脱処理も復帰処理も書ける。Lokuへの回答＝現物462行「beforeunload/unloadは使わない」の選択が、実は“モバイル不発対策”と“bfキャッシュ資格維持”の一石二鳥だった＝unloadこそが bfキャッシュに意味を壊された当のイベントであり、避ける＝主戦場で最後まで測れて（pagehideは冷凍互換で鳴る）かつ“戻るが速い”資格も守れる。2026-07-18に掘った「bfキャッシュ復帰の数え直し(P7)」の起源が“戻る入口”の話だったのに対し、今回は“そもそも冷凍に入れる資格”の起源＝一段上流。「人の一生を破棄でなく一時退避で描く」設計思想は、離脱を“終了”でなく“途中経過”として扱うLokuのP1単調増加マージと同じ精神。

## 追加観点（2026-09-17・目付第62回巡回からの還流）＝ビート1「計測精度の敵＝Safari 27 クリックID剥がしリスト拡大」＝新種P番号なし・P5/P3への追加観点（コード無変更）

**前提**：Safari 27安定版（2026-09-14ローンチ）が Link Tracking Protection の剥がし対象クリックIDを拡大したことの答え合わせ（約1か月watchlist隔離→S/A2ソースで白）。以下は実装照合表（P0-P3済）・P5（クリックID剥がし）・既存P番号（P6-P29/P35）とは**重複しない、P5の脅威範囲拡大に対する免疫の再確認＋守るべきガードの明文化**。新規P番号は起こさない。コードは触っていない。

### 【P5＋P3・追加観点】Safari 27で剥がしクリックIDが増えた（twclid/si/xmt/cn/cxt）が、UTM最優先のLokuは構造的に無傷＝“クリックIDを流入元の唯一根拠にしない”を運用規律として明文化（番犬）
- **現象**：Safari 27の「リンク・トラッキング保護（Link Tracking Protection）」が、URL末尾の既知クリックIDの剥がしリストを拡大。従来 `gclid`（Google広告）/`fbclid`（Meta）/`msclkid`（MS・Safari 17=2023以降）に加え、**Safari 27で `twclid`（X/旧Twitter・Xの主要クリックID）・`si`（YouTube共有元/セッションID）・`xmt`（Threads）・`cn`・`cxt`（X）を追加**。剥がしはリンクを開く前に実行され、遷移先ページの第三者スクリプトはフルURLを読めない。
  - **剥がしが効く場面**：プライベートブラウジング＋メール/メッセージ経由リンクが**既定ON**。通常（非プライベート）ブラウジングでの全面既定化は**まだ段階導入中**で、ユーザーが「高度な追跡・フィンガープリント保護（AFP）」を全セッションへ拡張した時のみ通常モードでも剥がれる。
  - **UTMは剥がされない**：`utm_source`/`utm_medium`/`utm_campaign` 等の集計用ラベルは対象外（S/A2ソース一致で明言）。Appleの線引き＝「プラットフォームが個人を追う合言葉（クリックID）」だけを標的にし、「広告主が自分で付ける集計名札（UTM）」は残す。
  - **リストの配信機構（起源掘り・第62回）**：Appleは剥がし対象リストを Safari本体に焼き込まず、OSと独立に更新される「システムデータアセット（QUERY_PARAM.wplist）」に格納＝Safari更新なしでリストだけをホット更新。だから twclid/si/xmt の追加は「版の目玉機能」でなく“版に紐づかない防御リストの成長”として静かに配られる（イタチごっこで後手に回らない設計）。
  - **現物確認（目付が目視）**：`handoff-demo/app.mjs` の `sourceLabel`(244-253行)＝`const source = sess.utm?.source || sess.entry_source;`＝**UTMを第一根拠**にし、無ければ流入文脈(entry_source)へフォールバック。**クリックID（gclid/twclid等）を流入元判定に一切使っていない**。さらに `index.html` の loku-attn.js は**ファーストパーティ（LP自身のオリジン）**で自分のURLからUTMを読む＝「遷移先の第三者スクリプトはフルURLを読めない」制限にも非該当。＝**今回追加された剥がしパラメータはLokuの流入元ラベルに1件も影響しない＝P5免疫の再確認（脅威範囲が拡大しても露出は増えない）**。
- **根拠URL**：
  - Safari 27 Link Tracking Protection 新規パラメータ（twclid/si/xmt/cn/cxt・UTM非該当・私的/メール/メッセージ既定・AFP全セッション拡張）＝taggrs.io「Safari 27 tracking protection」（A・実装者/タグ管理ベンダ）／seresa.io「Browser Click ID Stripping」＋「Safari 27 and WooCommerce Tracking」（A・同param一致）＝**2ソース一致でA→traced**。※当環境はwebkit.org/taggrs/seresa/lapcat/mjtsai がegress遮断のため検索スニペットでtrace。
  - 機構（Link Tracking Protection / QUERY_PARAM.wplist・Safari 17以降・独立更新）＝WebKit/Apple（S）・lapcatsoftware（Jeff Johnson）/mjtsai が歴史的に一次記述（S→traced）。
  - Safari 27安定版ローンチ日＝2026-09-14（S一次announce・第59回で確定）。
- **守るべき一線（対策＝実装変更なし・運用規律の明文化）**：
  - **(1) 広告→LP導線は必ずUTMを付ける**（クリックIDだけの導線を作らない）。UTMは剥がされない＝主戦場（LINE内WKWebView=Safari系挙動／メール・メッセージ経由）でも流入元が生き残る。
  - **(2) 将来 `sourceLabel` を拡張する時も、クリックID（gclid/twclid/fbclid等）を流入元判定の“唯一の根拠”にしない**。補助的に読むのは可だが、UTM無し＋クリックID剥がれ時に流入元が“不明/direct”に落ちない設計を保つ。
  - **(3) サーバ側の実名 friend_id を恒久アンカーにする現行方針を維持**＝ブラウザ側でどの合言葉が剥がれても、友だち追加後の実名軸は影響を受けない。
  - ＝**この3点は現物が既に満たしている＝「壊れているから直せ」でなく“既に正しい設計を将来の改修から守る番犬”**（第59 Notify Me免疫・第61 bfキャッシュ適格性に続く“免疫を守る番犬化”の型）。
- **放置すると店主の数字のどこが狂うか**：もし流入元判定をUTMでなくクリックIDに頼る設計へ変えると、主戦場で**クリックIDが剥がれて流入元が“不明/direct”に落ち、実際は広告経由なのに“自然流入”に化ける**＝広告チャネルの成約が過少に見え、店主が「効いている広告」を切る誤誘導へ。現物はUTM最優先ゆえこの穴に落ちていない。
- **検証方法（メイン/番人領分）**：①`sourceLabel` にクリックIDのみ（UTM無し）のセッションを流し、流入元が entry_source へ正しくフォールバックし“direct”に潰れないか ②将来クリックID参照を足した場合に鳴る負のテスト（UTM最優先が崩れていないかの回帰）③1スタジオ目本番でSafari/LINE内流入のsource構成比が“direct過多”に偏らないか実測。
- **優先度**：**番犬（実装変更なし・運用規律の明文化・P5免疫の再確認）**。採否・優先度の判断はDaiyaに委ねる。


## 追加観点（2026-09-18・目付第63回巡回からの還流）＝ビート1「計測精度の敵」＝Safari 27「Safari MCPサーバー」＝AIエージェントが本物Safariを運転しページJSを実行する新チャネル＝新種P番号なし・P2への追加観点 第4弾（コード無変更）

**前提**：WebKit「Features in Safari 27.0」正式記事の掲載（第62回持ち越しの答え合わせ点火＝版動トリガー）で精読した結果、計測に関わる目玉は **Safari MCPサーバー** ただ1つ。以下は実装照合表（P0-P3済）・P2（bot除外＝UA `BOT_UA_RE`／挙動 `suspect_bot`）・既存P番号（P5-P29/P35）とは**重複しない、P2への追加観点 第4弾**（第18回=抽象／第22回=同業OSS実数＋エージェンティックブラウザ命名／第49回=Atlas撤退による勢力図再編＋UA回避率60%＋Impossible Speed、に続く）。**新規P番号は起こさない＝“botの見破り”という機構はP2の射程内**（第44回P28以来19回連続新種なし＝45-63）。**追記前に本ファイル全読（P0〜P29+P35 grep＋通読）**し、P2の既存3観点いずれも「AIエージェントが名乗らずに本物ブラウザを運転する」「`navigator.webdriver` を読む」は主題化していないと確認＝P2追加観点 第4弾。**コードは触っていない。** 採否・優先度・実装・QAはDaiya／メイン領分。

### 【P2 追加観点 第4弾・第63回巡回（2026-09-18）／AIエージェントが運転する“本物ブラウザ”への備え＝`navigator.webdriver` という“タダで立つ札”を拾う一手＋非WebDriver運転には挙動層が最後の砦】新種P番号なし

- **現象**：Safari 27に **Safari MCPサーバー**（AIとツールを繋ぐ共通規格MCPのサーバー）が同梱され、AIエージェント（Claude Code/Codex等）が**本物のSafariの窓**をクリック/入力/スクロール/`evaluate_javascript`（ページ内でJS実行）/DOM取得/ネットワーク監視/スクショまで操作できる（16ツール）。第59回のNotify Me（生HTMLだけ読む＝JS非実行＝“そもそも入ってこない”第11型免疫）とは**正反対の型**＝**本物のブラウザが描画しJSを実行する＝loku-attn.jsが実際に発火し sendBeacon も飛ぶ**（例えると：ロボットが本物の来店客と同じドアから入り店内を歩くので、防犯カメラには“人”として映る）。
  - **なぜ今は実害ゼロ（二重の歯止め）**：(1)これは**開発者が自分のサイトをデバッグする道具**＝Safari開発者設定で「リモート自動化と外部エージェントを許可」を**手動でON**にした端末でしか動かない＝消費者トラフィックの経路ではない＝主戦場（美容/スタジオ×日本ローカルのLP）への実来訪比率は現時点ゼロ相当。(2)Apple公式版は**隔離されたWebDriver自動化セッション**を運転＝ページから `navigator.webdriver === true` に見える＝**名乗る自動化**（胸に“自動運転中”の札）。
  - **残る監視点（将来）**：第三者製ドライバ（AppleScript経由で“ログイン済みの本物Safari”を運転する類＝例 achiya-automation/safari-mcp）は `navigator.webdriver` を**立てない**＝札を提げない＝挙動でしか見破れない。かつエージェント型ブラウザ全体は成長継続（HUMAN Security 2026-06実測：Comet47.13%/Claude Chrome拡張24%＝Atlas抜き2位/Atlas16.5%・「UA・クッキー・セッションが人間そっくりで通常の分析ツールは人と区別できない」）。**Apple公式チャネルの登場＝“実ブラウザbot”の土壌がプラットフォーム側から整い始めた早期警報。**
- **根拠URL（S/A・egress遮断のため独立2媒体以上のスニペットでtrace）**：
  - WebKit「WebKit Features for Safari 27.0」 https://webkit.org/blog/18325/webkit-features-for-safari-27-0/ （S・掲載確認・機能数58→83・計測系の追加はMCPサーバーのみ／fetchLater等の新配送APIなし）
  - WebKit「Introducing the Safari MCP server for web developers」 https://webkit.org/blog/18136/introducing-the-safari-mcp-server-for-web-developers/ （S）
  - The New Stack「Apple just turned Safari into something AI agents can control」 https://thenewstack.io/safari-mcp-platform-infrastructure/ （A・**WebDriver隔離セッションを運転**／16ツール／要開発者設定「Allow remote automation and external agents」を明言）
  - 9to5Mac 2026-09-17 https://9to5mac.com/2026/09/17/webkit-blog-breaks-down-whats-new-with-safari-27-for-developers-including-mcp-support/ （A→traced・`evaluate_javascript`でページ内JS実行／DOM・network・screenshot）
  - HUMAN Security「State of Agentic Traffic – June 2026」 https://www.humansecurity.com/learn/blog/state-of-agentic-traffic-june-2026-browser-agent-tooling-for-developers-is-catching-on-fast/ （A・勢力図／人間そっくり）
- **現物の現在地（2026-09-18 目付が確認）**：
  - `handoff-demo/app.mjs` 19行 `BOT_UA_RE = /(bot|crawler|spider|scrapy|headlesschrome|puppeteer|playwright|phantomjs|python-requests|selenium)\b|curl\/|wget\//i` ＝**素直に名乗るbotのUA最小版**。**MCP経由の“本物Safari”はUA上は普通のSafari＝この入口フィルタを素通りする**。Perplexity/GPTBot/ChatGPT-User も現状**非該当**。
  - 挙動フラグ `suspect_bot`（app.mjs 262行＝タグ発火抑止／397行＝クライアント申告受理／449-450行＝suspect_botはタグ非発火で隔離）＝二段目の砦。コメント17行が明記＝「ヘッドレス偽装は捕まらない＝SDK側の挙動フラグとの二段構え」。
  - `index.html`（loku-attn.js相当）に **`navigator.webdriver` を読む処理は存在しない（grep 0）**＝Apple公式Safari MCP（WebDriver）が立てる**安価で高信頼の自動化フラグを取りこぼしている**。
- **対策案（loku-attn.js / app.mjs・コードは触らない＝設計材料）**：
  - **(1) loku-attn.js に `navigator.webdriver` を読む“自動化フラグ”を足す**：`if (navigator.webdriver === true) { /* flush payloadに suspect_bot=true 相当を同梱 */ }`。Apple公式Safari MCP（WebDriver隔離セッション）・その他WebDriver駆動（Selenium等）はここで**名乗り**を拾える＝入口UAフィルタを補完する第3の入口シグナル。
  - **(2) UA自己申告層を `BOT_UA_RE` に追記候補**：`Perplexity`／`GPTBot`／`ChatGPT-User`／`ChatGPT` を粗い層として。名乗るエージェントだけでも入口で `bot_excluded`（bot-report）へ回して可視化（黙って消さない現行方針を維持）。
  - **(3) 非WebDriver・非名乗りの“本物ブラウザ運転”（第三者AppleScriptドライバ等）には挙動層が最後の砦**：`suspect_bot`＝Impossible Speed（人間には無理な速さ）／滞在0・スクロール0／単位時間アクション上限（既存P2の挙動観点）を維持・強化。UA・fingerprint・JS実行がすべて本物ゆえ、**挙動でしか分離できない**という前提を明文化。
  - ＝**この3点は「壊れているから直せ」でなく“計測の分母に人でない滞在を混ぜない”ための前ガード**（第59 Notify Me免疫・第61 bfキャッシュ適格性・第62 クリックID剥がしに続く“免疫を守る/穴を先に塞ぐ番犬化”の型）。
- **放置すると店主の数字のどこが狂うか**：将来この経路が消費者側に開き実ブラウザ運転の来訪が主戦場に混ざると、**滞在秒・視線・因果の入力に“人でない滞在”が算入**され、店主に見せる「注目度」「効いた導線」の分母が水増しされる（例えると：通行人カウンターに配達ロボットの往復まで“お客さん”として足し込まれる）。特に `navigator.webdriver` という**タダで立つ札を読まずに捨てている**のは最も安い防御を見送っている状態。今は露出ゼロで実害なしだが、**“札を読む”一手を先に仕込めば、露出した日にコード改修なしで弾ける**。
- **検証方法（メイン/番人領分）**：①`navigator.webdriver===true` の来訪が実名導線（タグ発火・配信対象）に乗らず bot-report へ回る負のテスト ②MCP/WebDriver駆動の実ブラウザ来訪が滞在・因果の分母に算入されない回帰 ③UA自己申告（Perplexity/GPTBot）が入口 `bot_excluded` に記録される単体テスト ④挙動層（Impossible Speed／滞在0）が非WebDriver運転を捕捉するか実機。
- **優先度**：**低〜中**（現時点の露出ゼロゆえ実害なし。だが(1)`navigator.webdriver`読み取りは**低コストで即効の前ガード**＝最優先候補。(2)UA追記は軽量。(3)挙動層は既存の延長）。採否・優先度・しきい値・実装・QAはDaiya／メイン領分。**コードは触っていない。** 法規制面（AFP全セッション拡張時のクリックID通常モード剥がし＝同意/計測）は見廻りへ申し送り済み・本種は計測精度の領分。

---

## 追加観点（2026-09-19・目付第64回巡回からの還流）＝ビート3「決断面の移動」＝LINEヤフー「Agent i」＝LINE内でAIが本人に代わって予約・購入・決済を代行する面が商用展開＝reach_path 追加観点 第7弾（コード無変更）

**前提**：以下は**新規P番号を起こさない**。ビート3（決断面の移動）を実探索し、主戦場LINEに「Agent i」＝LINE内AI予約代行が商用展開した現象を拾い、既存の **P11（決断面surface＝2026-07-25）** ／ **reach_path 追加観点 第2弾（`ai_answer`/Google AI予約）・第3弾（`ig_dm`）・第4弾（`gbp_rwg`/RwG）・第5弾（`tiktok`＋Ask Maps日本到達）・第6弾（`ig_map`）** への**追加観点（第7弾）**に留める。実装照合表（P0-P3済）・P5・P6・P7〜P19・reach_path系(第20/23/27/36/40)・小セル(第25)・P12訂正(第26)・P20〜P29/P35・P2追加観点各弾(第18/22/49/63)・causal.mjs系(第57/60)とは**重複させない**。**追記前に本ファイル全読（P0〜P29+P35 grep＋通読）**し、reach_path enum に「LINE内でAIが予約を代行し客がLPを一度も見ない/視線0で入る」LINE-nativeの値が**無い**こと（`ai_answer`/`gbp_rwg`はGoogle側・`ig_dm`はIG側・`tiktok`は短尺動画側＝いずれも周縁プラットフォーム）を確認＝**第7弾は「AI予約代行の天井」を主戦場LINEのど真ん中へ初めて据える**（Agent i自体は第41回相当の申し送りで“構想”として記録済＝今回は“構想→商用化”の版動で reach_path treatment を与える答え合わせ）。**コードは触っていない。** 採否・優先度・実装・QAはDaiya／メイン領分、法規制/外部連携の同意は見廻り領分。

### 【P11＋P5＋P2＋causal.mjs reach_path 追加観点 第7弾（新種ではない）】LINEヤフー「Agent i」＝LINE内でAIが本人に代わってミニアプリ/公式アカウントを操作し予約・購入・決済を完結する面を、reach_path `line_agent` で正直に扱い、かつ「視線0の予約」がbot隔離(P2)に誤って弾かれず・因果の入力(causal.mjs)を汚さないガードを添える

- **現象（ビート3・S一次→traced）**：LINEヤフーは AIエージェント「Agent i」を **2026-04-20 発表**（lycorp公式リリース 020366・S）、**6/5 の大型アップデートで商用始動しLINEミニアプリと統合**、この夏に法人向け「Agent i for Business／LINE OA AIモード」を**20社超のパートナーで順次**提供。核心＝**これまでLINEミニアプリは「客が自分でタップして予約・会員証・決済を操作」だったのが、Agent iは「言葉で伝えるだけ→AIが裏でミニアプリ/公式アカウントを操作して予約・購入・決済まで完結」**＝“自分で操作する道具”から“AIが裏で動かす基盤”への転換。LINE OA AIモードは公式アカウントに予約受付・購買・サポートを24時間担うAI接客を組込。
  - **周縁→主戦場への前進**：第23回で `ai_answer`（Google AI Mode/AI回答面）・第4弾 `gbp_rwg`（Reserve with Google）・第27回 `ig_dm`（Instagram comment-to-DM）・第36回 `tiktok`（TikTok GO）と、「AI・会話で予約が完結し客がLPに来ない天井」を各面で地図化してきたが、**いずれも周縁プラットフォーム**（Loku主戦場=実店舗×LINE→LPの外側）。今回はその同じ天井が**主戦場LINEのど真ん中に初着地**＝「発見→会話→取引」の内側化潮流のLINE版が構想（第41回申し送り）から商用化へ版が動いた。
  - **egress遮断下のtrace**：lycorp.co.jp/paymentnavi/beautopia等は全てegress遮断だったが、travelvoice/markezine/電子決済マガジン/ビュートピア/aismiley が**同じ固有名詞（Agent i・4/20発表・6/5商用・LINE OA AIモード・夏順次・20社超）**を独立に挙げたためA→traced（第62/63回のparam名/フラグ名trace型の再現＝数字でなく固有名詞で裏取り）。
- **現物確認（目付がgrep・過剰批判はしない・現物読みで“既に堅い部分”を切り分け）**：(1) `POST /api/attn/booking`（app.mjs 429-435行）は `{friend_id}` のみで `store.bookings.add(d.friend_id)`＝**surface も reach_path も持たない**のは P11／各弾で既特定。(2) reach_path 提案enum（`lp / richmenu / miniapp_tab / ai_answer / ig_dm / gbp_rwg / tiktok / ig_map / unknown`）は、**Google/IG/TikTokのAI・会話予約の値は持つが、「LINE内でAgent i/OA AIモードが予約を代行し客がLPを一度も見ない/視線0で入る」LINE-nativeの値が無い**。(3) ⚠️Agent i経由は**第23回 ai_answer/第4弾 gbp_rwg とは“天井の質”が微妙に異なる**：ai_answer/gbp_rwg は「LP来訪レコードがそもそも発生しない真っ暗天井」だったが、**Agent iはLINEミニアプリ（＝LIFF/webビュー）をAIが操作するため、collect受け口が発火し“レコードは生まれるが視線・滞在が0/無い”**可能性がある＝**「レコードなし天井」でなく「視線0レコード天井」**という第4の型。(4) この「視線0レコード」は**P2のbot隔離(suspect_bot=滞在0・スクロール0)の判定条件と衝突**する＝正当な実客の（AI代行）予約をbotとして弾く恐れ／逆に隔離を外すと**視線が無いのにcausal.mjsの因果分母に算入**され「この変更が効いた」が砂上に。(5) ⚠️既存の `surface`（app.mjs 478-493行＝product-events/product-funnel＝自己改善画面ステップ・別名前空間・P14で確認済）とは無関係＝流用しない。

- **対策案（reach_path 追加観点 第7弾＝新規種でない・器は既存）**：
  - **① reach_path に `line_agent` を任意で足す**：既存 enum（`lp/richmenu/miniapp_tab/ai_answer/ig_dm/gbp_rwg/tiktok/ig_map/unknown`）に **`line_agent`（Agent i／LINE OA AIモードがLINE内でAI代行して着地/予約）** を1値追加。referrer/入口文脈がLINE内AI導線 or 空で、かつ当該 friend_id のLP視線レコードが皆無/視線0のとき、推測で `lp`/`richmenu` に寄せず `line_agent`（or `unknown`）で正直にラベリング。件数率は後方互換（reach_path なし＝従来集計に一致）。
  - **②【本質・より重要】“視線0レコード”を第4の天井として扱い、P2隔離とcausal.mjs汚染の両方を塞ぐ**：Agent i予約が**滞在0/視線0で入った来訪**は、(a)**P2のbot隔離が“正当な実客の予約”をbotとして自動的に弾かない**よう、`reach_path=line_agent` が立つ予約は `suspect_bot` の滞在0・スクロール0条件から**除外/別枠**にする観点（＝botでなく「AI代行の実客」）。(b)同時に、視線0ゆえ**causal.mjsの因果入力（視線→予約）には算入しない/別軸で持つ**＝「予約は事実として数えるが、視線に基づく因果の分母には入れない」区別。＝**予約数（起きた事実）とLP視線起点の予約数（因果の入力）を分けて持つ**ことで、「予約が増えたのに視線が動かない」を“異常/計測バグ”でなく**“LINE内AI代行（視線が原理的に発生しない天井）”と店主レポに正直に注記**（第23回 ai_answer・第27回 ig_dm・第4弾 gbp_rwg と同じ「天井は正直に明示する」規律・数字は作らない）。
  - **③ 母数の縮みは注記で代替**：Agent iが普及するほど「LPを見て決める客」の母数が縮む可能性＝Loku側にレコードが発生しない/視線0になる構造的縮み。件数の可視化はできないので、**「予約実数（店主が別途LINE/Agent iダッシュボードで知る値）とLP視線起点の予約数の乖離」を“AI代行経由（測れない/視線0の天井）”として注記**する運用ラベルを持たせる。
- **根拠URL**：LINEヤフー公式リリース「Agent i」 https://www.lycorp.co.jp/ja/news/release/020366/ （S・egress遮断＝検索経由trace・4/20発表/6/5商用/LINE OA AIモード/夏順次） ／ travelvoice「今夏までに航空券手配でも」 https://www.travelvoice.jp/20260420-159650 （B→traced） ／ markezine「運用業務代行とパーソナライズ接客」 https://markezine.jp/news/detail/50691 （B→traced） ／ 電子決済マガジン「LINE公式アカウントのAIエージェント化」 https://epayments.jp/archives/54703 （B→traced） ／ ビュートピア「サービス横断で予約・購入支援」 https://www.beautopia.jp/206962/ （B→traced・美容カテゴリ＝Loku主戦場に近い媒体）
- **検証方法**：実機E2E（メイン領分・1スタジオ目本番化時・P7〜P19と同じ境界テスト群で）。①Agent i経由の予約が `reach_path=line_agent`（or 正直に unknown）で記録され、LP直来訪と切り分くか ②reach_path なしの後方互換（従来件数集計に一致）③P11/P17の面別台帳で reach_path 軸が miniapp_tab / ai_answer / ig_dm / gbp_rwg / tiktok / ig_map / **line_agent** を取れるか ④product-funnel の `surface`（別名前空間）と非混線 ⑤**視線0の line_agent 予約が P2 bot隔離(suspect_bot)に自動で弾かれない**負のテスト ⑥**視線0の line_agent 予約が causal.mjs の視線→予約の因果分母に算入されない**回帰 ⑦**“乖離注記”＝予約数だけ動きLP視線が動かない状態を「異常」でなく「LINE内AI代行（測れない/視線0の天井）」と表示できるか（負のテスト＝正常な乖離をアラートで誤検知しない）**。
- **⚠️見廻り(lp-mimawari)へ申し送り**：Agent iのAI代理予約＝本人同意・なりすまし・LINE内/DM内予約でのLP/特商法表示の射程（第36/40/41回申し送りの継続・商用化で現実味が増した）。
- **⚠️番人(qa-auditor)へ申し送り**：「予約は入るが視線データが0/無い」乖離を“計測バグ/LP不良”と誤検知しない負のテスト（Agent i・AI予約・IG DM完結・RwGの4天井で乖離が“正常”と出るか）をQA境界テストに。
- **位置づけ（テーマ転換・ビート3 決断面 単軸・久々の主役復帰）**：直近21回（43-63）はB1×11/B2×7/B3×3でB1最厚・B3が9連続空井戸（53-63）だった。今回B3を実探索し、**Agent i商用化（版動）で井戸が破れて主役に困らず**＝逸脱ルール③（B3を最有力→新鮮S/A主役があれば採用）が的中。テーマ履歴＝Safari MCP(63/B1)→**Agent i/LINE内AI予約代行(64/B3)**。交差フロンティア(P13〜P18)には戻らず。**第20/23/27/36/40回の reach_path 各弾に続く“第7弾”＝別の面（主戦場LINEのAgent i）・新論点（レコードなし天井でなく“視線0レコード天井”＝P2隔離とcausal汚染の二正面）で一段広げた**（第22/23/27回の“追加観点 第N弾”還流型をビート3で継続）。起源掘りは「なぜ客が操作するミニアプリの上にAIが操作する層が乗ったか＝スーパーアプリのプログラマブルな決断面がAI代行の前提」を選び、08-06（器）と08-09（主体交代）の間を埋めた。**新種は起こさず既存P11/P5への追加観点に留める（seed-sprawl回避・第44回P28以来20回連続新種なし＝45-64）。優先度＝中（主戦場LINEのど真ん中の穴ゆえ、周縁の各弾より現実味が高い）。採否・実装・QAはDaiya／メイン領分。コードは触っていない。**

---

## 追加観点（2026-09-20・目付第65回巡回からの還流）＝ビート2「計測・分析技術と競合の動き」＝autocapture（全クリック自動捕捉）vs 明示計測＝2026「telemetry engineering」への揺り戻し＝Lokuの明示設計が“正しい側”に居る確認（コード無変更）

**前提**：以下は**新規P番号を起こさない**。ビート2の未踏サブ＝「autocapture（Heap/PostHog系の“1回タグを置けば全クリック・全ページ遷移を自動で撮り、イベント定義は後から”方式）vs 明示計測（explicit instrumentation）」を拾い、既存の **P5（広告→LP起源のUTM明示・クリックID非依存設計）／P11（決断面surface＝booking明示イベント）／鉄則「数字を作らない」** への**追加観点**に留める。実装照合表（P0-P3済）・session/engaged/bounce の指標定義（第18/19/21）・近似カウント/標本（第45）・配送保証（第50）・スキーマ進化（第53）・event-time（第42）・異常検知/Clarity AI要約（第47）・モデル化コンバージョン（第57）・覗き見/逐次検定（第60）・ad-blocker/first-party配信（第24）とは**重複させない**（autocapture“収集アーキテクチャ”＝“全部撮って後から定義” vs “明示で測る” の軸は上記いずれとも別鉱脈）。**追記前に本ファイル全読（P0〜P29+P35 grep＋通読）**し、autocapture が既存種の主題に無い（第567行の PostHog Sessions bounce 定義中に “no-autocapture” が受動的に登場するのみ・第794行 Clarity rage/dead click は第47異常検知で既記録）ことを確認。**コードは触っていない。** 採否・優先度・実装・QAはDaiya／メイン領分。

### 【P5＋P11＋鉄則「数字を作らない」への追加観点（新種ではない）】予約(booking)・流入元(sourceLabel/UTM)・視線(tick)を将来autocapture推論に寄せない前方ガード＝Lokuの明示計測設計を守る番犬

- **現象（ビート2・A一次→traced）**：PostHog公式Docs（A一次）が autocapture の限界を明快に列挙し「**重要な行動（登録・購入・機能利用）は明示イベントで測れ**」と名指し。2026の業界潮流は「**tagging（タグ付け）→telemetry engineering（テレメトリ工学）**」＝“全部撮る”のノイズ・不確実性への揺り戻しで、重要イベントは明示へ。
  - **PostHog公式Docsの具体（A一次）**：(1)「**autocaptureは信頼できる `user_signed_up` イベントを与えない＝登録は明示追跡が必須**（アクティベーション・継続・売上の測定に不可欠）」。(2)フロントのUI文言が変わると**ドリフト**（'Add to cart' を 'Add' に変えると `Clicked button with text 'Add'` と別イベント化）＝「重要な高価値行動は明示イベントの方が**はるかに信頼できる**」。(3)「**変わりにくい最重要行動（登録・購入・機能利用）には明示イベントを足せ**」。(4)pageview自動取得は**ページ読込イベントに依存＝SPA（単一ページアプリ）では取りこぼす**（URL/referrer/UTM/スクロール深度の自動付与も同根で不安定）。(5)**遷移直前の重要イベントは `send_instantly:true`＝beaconで確実配送**せよ。
  - **起源（なぜautocaptureが生まれたか＝origins.md 64件目）**：Heap（2013）が「1回入れたら全部撮る・イベント定義は後から・過去データにも遡及」＝“撮り忘れの後悔（後から知りたいイベントは永遠に取れない）”を消すため。DOMが普遍・均一な面（全クリックにCSSセレクタ経路）＋ストレージ低廉化で「全部撮る」が経済的に成立（stacksync＝“本当の論争は哲学でなくエンジニアリング経済学”）。2010年代後半にMixpanel/Amplitudeも追随。→2026「重要イベントは明示へ」揺り戻し。
- **現物確認（目付がgrep・“既に良い設計”を切り分け）**：Lokuの計測3本柱は**すべて明示設計**で、PostHogが「明示で測れ」と名指しした3領域とちょうど重なる＝**構造免疫**。
  - **①予約**＝`POST /api/attn/booking`（app.mjs 429-435行）は**明示イベント**（汎用クリックからの推論でない）＝PostHog(1)「登録/購入は明示で」を満たす。
  - **②流入元**＝`sourceLabel`（app.mjs 245行）は**UTM最優先の明示ラベル**（auto-pageviewからの推論でない）＝PostHog(4)「SPAでのpageview/UTM取りこぼし」から免疫。
  - **③視線**＝`tick()`／box engagement（index.html）は**“注視”という単一目的の明示計測**（全DOMクリックの自動捕捉でない）＝PostHog(2)(3)のドリフト/ノイズから免疫。
  - **④遷移直前の確実配送**＝index.html 473行 `navigator.sendBeacon(FLUSH_ENDPOINT, Blob([flushPayload()],{type:'application/json'}))` on pagehide＝PostHog(5)`send_instantly` 相当を**既に満たす**（＝維持すべき良い設計）。
- **対策案（P5/P11/鉄則への追加観点＝新規種でない・“良い設計を守る番犬”）**：
  - **① 明示計測の一線を固定**：予約(booking)・流入元(sourceLabel/UTM)・視線(tick) を、将来「**汎用クリック/pageviewから自動捕捉して推論する**」autocapture方式に**楽をして寄せない**。P5（UTM最優先・クリックID非依存）とP11（bookingは明示POST）を「明示計測を維持するガードレール」として明文化。
  - **② UI文言変更ドリフトへの耐性を維持**：予約/CTAの計上を**ボタン文言やDOM構造でなく明示イベント名で**行う（現行がそう）＝ボタン文言を変えても予約が別イベント化して欠測/二重にならない。
  - **③ 遷移直前の確実配送を維持**：pagehide時 `sendBeacon` 一発（既存P0/P19）＝PostHog `send_instantly` 相当を崩さない。
  - ＝この3点は「壊れているから直せ」でなく**“計測アーキテクチャを明示のまま保つ”前ガード**（第24 first-party配信・第44 契約破断・第59 Notify Me免疫・第62 クリックID剥がしに続く“免疫/良い設計を守る番犬化”の型）。
- **根拠URL（A/B）**：PostHog Docs「Send events」 https://posthog.com/docs/getting-started/send-events （A一次・egress遮断→allowed_domains検索でtraced・“autocapture won't give you a reliable user_signed_up event”）／PostHog Docs「Autocapture」 https://posthog.com/docs/product-analytics/autocapture （A一次→traced）／PostHog Tutorials「How to capture fewer unwanted events」 https://posthog.com/tutorials/fewer-unwanted-events （A→traced）／補強 userpilot「PostHog Autocapture in 2026」 https://userpilot.com/blog/posthog-autocapture/ （B→traced）・productquant「Autocapture Setup」 https://productquant.dev/blog/posthog-autocapture-setup/ （A/B→traced）／起源 stacksync「The Origin Story of Heap」 https://www.stacksync.com/blog/the-retroactive-analyst-the-origin-story-of-heap （B→traced）・heap.io「How AutoCapture Actually Works」 https://www.heap.io/blog/how-autocapture-actually-works （A→traced）
- **放置すると店主の数字のどこが狂うか**：もし将来Lokuが「予約ボタンのクリックを自動捕捉して予約とみなす」autocapture方式に寄ると、(1)ボタン文言を変えた瞬間に予約が別イベント化して**数え落ち**（例えると：レジ係が“お会計ボタンの色”で売上を数えていて、ボタンを塗り替えた日から売上が0に見える）(2)汎用クリックのノイズが**予約数を水増し**(3)SPAでUTMが読込タイミングに依存し流入元が“direct/unknown”に化ける＝「どの広告から来たか」が壊れる。＝店主に見せる「予約数」「流入元」が両方砂上に。**今は明示設計ゆえ免疫だが、“楽なautocapture”への将来ドリフトを禁じる一線。**
- **検証方法（メイン/番人領分）**：①予約/流入元/視線が明示イベント名で計上され、UI文言・DOM構造の変更で別イベント化・欠測・二重計上しない回帰（autocaptureドリフト型の負のテスト）②pagehide時 `sendBeacon` 一発の確実配送が維持されるか ③流入元が auto-pageview 推論でなく UTM 明示を最優先し続けるか（app.mjs 245行）④将来 autocapture 的な自動収集を足す場合も、予約/購入/流入元だけは明示を必須にする設計レビュー観点。
- **⚠️番人(qa-auditor)へ申し送り**：autocaptureドリフト型の負のテスト＝booking/source/視線の明示イベントがUI文言・ボタンラベルの変更で壊れない回帰（予約ボタン文言を変えても予約計上が二重/欠測にならない）。
- **⚠️物見(intel-scout)へ申し送り**：計測業界の2026「tagging→telemetry engineering」転換＝autocapture（2013 Heap）のノイズ・不確実性問題→重要イベントは明示へ揺り戻し＝業界潮流（Mixpanel/Amplitude/PostHog/Clarityの動きと併せて）。
- **位置づけ（テーマ転換・ビート2 単軸）**：直近22回（43-64）はB1×11/B2×7/B3×4。前回64はB3（Agent i）＝今回は「B1/B3連続を避けB2未踏サブ」の宿題どおりB2へ。B2の既踏（近似カウント45/配送保証50/スキーマ53/event-time42/異常検知47/モデル化57/覗き見60/指標定義18-19-21）とは別軸＝“収集アーキテクチャ（全部撮る vs 明示）”。第24 ad-blocker/first-party・第47 Clarity異常報告とは非重複facet（reverse proxy/rage-clickは下段のみ）。**新種は起こさず既存P5/P11/鉄則への追加観点に留める（seed-sprawl回避・第44回P28以来21回連続新種なし＝45-65）。優先度＝低〜中（現物は既に明示設計で免疫＝“良い設計を守る番犬”ゆえ実害は将来ドリフト時に限局）。採否・実装・QAはDaiya／メイン領分。コードは触っていない。**

## 追加観点（2026-09-21・目付第66回巡回からの還流）＝ビート1「計測精度の敵＝主戦場LINE内アプリ内ブラウザの挙動」＝LINE 26.7.0でLIFFブラウザの離脱が「最小化(visibilitychange)」から「閉じる(pagehide)」寄りへ動いた＝P0＋P7＋P12＋P15への追加観点・新種P番号なし（コード無変更）

**前提**：以下は**新規P番号を起こさない**。ビート1（計測精度の敵）＝主戦場のLINE内LIFFブラウザ（iOS WKWebView）のライフサイクルが版で動いた答え合わせ。sources.md（measure-notebook）に「LIFF release notes＝従来のLIFFライフサイクル監視(P0/P7)とも共用」の監視点として事前登録してあったものが、LINE 26.7.0のヘッダ仕様変更で点火した。既存の **P0（離脱二段flush＝visibilitychange(hidden)＋pagehide）／P7（bfcache/復帰の新ビュー計上）／P12（可視復帰リセット）／P15（来訪エピソード＝visit_count）** への**追加観点**に留める。実装照合表（P0-P3済）・第44回P28（26.7.0を**referrerホスト名バケツ**角度で既記録＝本追加観点は**別facet＝ライフサイクル/来訪定義**で非重複）・第56回 pageswap/pagereveal（P0/P7/P8）・第61回 bfキャッシュ適格性（P7/P0）とは重複させない。**追記前に本ファイル全読（P0〜P29+P35 grep＋通読）**し、26.7.0が「ライフサイクル（一時停止 vs 終了）」「のべ来訪回の数え方」の角度では未主題化（第44回はホスト名バケツのみ）と確認＝**第44回P28以来22回連続新種なし（45-66）**。**コードは触っていない。** 採否・優先度・実装・QAはDaiya／メイン領分、法規制/同意は見廻り領分。

### 【P0＋P7＋P12＋P15 追加観点・第66回巡回（2026-09-21）／LINE 26.7.0でLIFFブラウザの離脱合図が「最小化=一時停止(visibilitychange・ページ生存)」から「閉じる=終了(pagehide・ページ破棄)」寄りへ動いた＝現物P0二段構えが両取りで離脱送信は免疫＋のべ来訪回の水増しガード】新種P番号なし

- **現象（ビート1・S一次）**：LINE Developers（S一次）＝**LINEバージョン 26.7.0 以降、LIFFブラウザ（LINE内でLPやミニアプリを表示する画面＝iOS WKWebView）のヘッダ仕様を変更**＝(1)アクションボタンのアイコンとタップ時の挙動が変更（タップでドロップダウンメニュー表示）(2)**従来の「最小化」ボタンが削除され「閉じる」ボタンに置き換え**。
  - **最小化**（LINE iOS 12.8.0＝2022導入）＝LIFFブラウザの表示を**サスペンド（一時停止）**して、その間にトークでメッセージ送信などができ、**最大化で続きから再開（レジューム）**＝**ページは生存**（WKWebViewを破棄せず背景保持＝`visibilitychange(hidden)`で一時停止・可視復帰で`visibilitychange(visible)`）。
  - **閉じる**＝ページを**終了**＝`pagehide`が鳴りページ破棄＝**再オープンは新規読み込み（新規init・新セッション）**。
  - ＝この変更で**離脱の主たる合図が visibilitychange(hidden)（一時停止）から pagehide（終了）寄りへ動いた**。
- **現物照合（免疫の芯＝離脱送信は二段構えで両取り）**：
  - index.html の**P0離脱フラッシュは二段構え**＝`document.addEventListener('visibilitychange', ()=>{ if(visibilityState==='hidden') flush(); })`（**475行・主**）＋`window.addEventListener('pagehide', flush)`（**476行・フォールバック**）。flush は `navigator.sendBeacon(FLUSH_ENDPOINT, ...)`（**473行**）。
  - ＝**最小化なら visibilitychange(hidden) が鳴り（主）、閉じるなら pagehide が鳴る（従）＝どちらの合図でも flush が発火＝離脱直前データ（active_sec・箱別視線）は sendBeacon で飛ぶ＝構造免疫**。ヘッダのボタンがどちらに変わっても不変。
  - 滞在秒 tick() は `pageVisible=(visibilityState==='visible')&&hasFocus`（346行）・active ゲート（381行）ゆえ**最小化中（hidden）は active_sec を積まない＝過大計上もしない**（GA4のengagement_timeも前面/可視のみ加算＝最小化で停止＝同思想・Thyngster A→traced）。
  - ＝**離脱送信・滞在秒は 26.7.0 で崩れない＝維持すべき良い設計**（第59 Notify Me免疫・第61 bfキャッシュ適格性・第62 クリックID剥がしに続く“版/UIが動いても崩れない土俵に立っている”型のライフサイクル版）。
- **新しく見張るべき穴＝のべ来訪回・ユニーク匿名IDの段差状の水増し（P7/P12/P15）**：
  - 最小化→復帰は**同一ページが生き続ける＝1来訪の継続**（visibilitychange visible／P12が可視復帰を担当）。閉じる→再オープンは**新規読み込み＝別来訪・別セッション・（友だち追加前なら）別匿名ID**。
  - ヘッダから最小化が消え「閉じる」が既定化した分、これまで**“最小化して戻る”客が“閉じて開き直す”に流れる**と、**visit_count（P15）・再訪率・新規/リピート比・ユニーク匿名IDが段差状に増えうる（水増し方向）**。これは active_sec を汚さない（可視ゲートは正直）が、**「何回来たか」「何人来たか」の分母を動かす**。
- **対策案（コードは触らない・番犬＝守るべき一線の明文化）**：
  1. **P0二段構えを片肺化しない前ガード**＝離脱送信を将来 `visibilitychange(hidden)` か `pagehide` の**片方だけに削らない**（主戦場「閉じる」中心での片肺化＝離脱直前データの数え落ち防止）。両方を聴き続ける番犬テスト。
  2. **来訪定義シフトの注記**＝閉じる→再オープンを**別来訪として数える**（意味的に正しい）が、26.7.0ロールアウト前後で**ダッシュボードの来訪回/ユニークに段差**が出たら「計測バグ」でなく**「LINE 26.7.0による来訪定義の実挙動シフト」**と注記＝段差を数字操作で潰さない。
  3. **P9 merge の負担増を受ける**＝友だち追加“前”に閉じて開き直すと匿名IDが2本に割れる→1 friend_idに束ねる（P9既存機構の適用範囲が広がるだけ・新機構不要）。
  4. **実機確認**＝LINE内WKWebViewで「閉じる」時に `pagehide` か `visibilitychange(hidden)` の**少なくとも一方が鳴りflush発火**するか（メイン/番人領分）。
- **放置すると（店主の数字のどこが狂うか）**：(1)離脱送信を片肺化すると「閉じる」中心の主戦場で離脱直前データが落ち、**滞在秒・視線が過少**。(2)閉じる化で来訪回・新規ユニークが**水増し**＝「同じ人の再訪」を「新しい人」と誤読＝**再訪率・新規/リピート比が狂う**。(3)その段差を「バグ」と誤認して数字を触ると**本物の来訪定義シフトを潰す**。
- **番人(qa-auditor)へ**：ライフサイクル二段構えの負のテスト（片肺化を赤にする回帰／閉じる→再オープンの別来訪カウント是非のQA／実機で合図が鳴る確認）。**物見(intel-scout)へ**：スーパーアプリのアプリ内ブラウザUIが「最小化(畳む/多重化)」→「閉じる(単純化)」へ振り子＝Agent i/ミニアプリタブ（AIが裏で操作・タブ直着地）が主役化する文脈。**見廻り(lp-mimawari)へ**：今回法規制ネタなし。
- **出典**：LINE Developers「LIFF Release notes」 https://developers.line.biz/en/docs/liff/release-notes/ （S一次・26.7.0 ヘッダ仕様変更＝最小化→閉じる・アクションボタン ドロップダウン化／egress遮断→allowed_domains検索で日英同一文言trace）／LINE Developers「Minimizing LIFF browser」 https://developers.line.biz/en/docs/liff/minimizing-liff-browser/ （S一次・最小化=サスペンド/最大化で再開・iOS 12.8.0導入→traced）／補強 Thyngster「GA4 User Engagement」 https://www.thyngster.com/unraveling-the-user-engagement-measurement-in-google-analytics-4/ （A→traced・engagement_timeは前面/可視のみ・最小化で停止）／melin「visibilitychange Not Working in Safari」 https://melin.vercel.app/blog/2026-07-01 （A→traced・最小化/タブ切替/アプリ切替では鳴る＝二段構えの必要性）／現物: index.html（P0二段 475-476行・sendBeacon 473行・可視ゲート tick 346/381行）。**新種P番号なし＝第44回P28以来22回連続（45-66）。コードは触っていない。採否・優先度・実装・QAはDaiya／メイン領分。**

## 追加観点（2026-09-22・目付第67回巡回からの還流）＝ビート3「決断面の移動」＝LINEミニアプリ「複数のLINE公式アカウント連携」9月日本先行＝実名アンカー(friend_id)がプロバイダをまたぐと枝分かれしうる＝P9への追加観点・新種P番号なし（コード無変更）

**前提**：以下は実装照合表（P0-P3済）・P5・P9（複数“匿名ID”の束ね＝実名の<u>下</u>の分裂）・P11（決断面surface）・P15（来訪エピソード）とは**重複しない追加観点**。新種P番号は起こさない＝**P9への追加観点（実名アンカー friend_id <u>そのもの</u>の分裂）**。テーマはビート3（決断面の移動）＝実探索で新鮮S一次主役（複数OA連携の9月日本先行）を回収。**第31回で同じ「複数OA連携」を"純ニュース→物見へ"と流していたが、今回は別facet＝計測角度（実名アンカー分裂）が未踏だったので本文採用**（第66回「1仕様変更は複数P種に別々の帰結」の実地再現）。**コードは触っていない。**

### 【P9への追加観点】複数OA連携時、実名アンカー friend_id はプロバイダをまたぐと同一人物でも枝分かれしうる＝「アンカーは1本」の暗黙前提を明文化する

- **現象**：LINEが「1つのミニアプリに**複数のLINE公式アカウント（OA）をひも付ける**」機能を**2026年9月・日本先行**で提供（S一次・LINE Developers）。準備は8/17のLIFF v2.30.0（「友だち追加オプション」で、どのOAを友だち追加させるかを呼び出しごとに指定・省略時は既定OA／利用条件＝LIFF SDK v2.30.0以降＋チャネルで「Use multiple accounts」有効化）。ここに計測の穴がある＝**LINEの利用者ID(userId)は「プロバイダ」ごとに別の値**で発行され、**プロバイダをまたぐと同一人物でも別ID**（S一次・LINE Developers「Get user IDs」＝「異なるプロバイダ配下のチャネル間で同一ユーザーの識別には使えない」・同一プロバイダ内ならチャネル種別が違っても同じuserId）。＝複数OAが**同一プロバイダ配下なら安全**（userId＝friend_idが一貫）だが、**別プロバイダ配下だと同じ実名客が窓口ごとに別friend_idに割れる**＝Lokuが「一生モノの背番号」と信じてきた実名アンカーが分裂する。
  - **現物確認（目付grep）**：`store.identity`（app.mjs 51行）＝`anon_id → {friend_id, consented}`。予約(`bookings` 59行)・タグ(`friend_tags` 53行)・同意・ジャーニー・CSV(104行〜)・テナント判定(152行)＝**すべて friend_id を唯一の恒久キー**にしている。`/api/attn/merge`（459-485行）＝クライアント（LIFFコールバック）が渡す `d.friend_id` を**そのまま採用**＝**どのOA/プロバイダ由来の friend_id かを区別する情報を持たない**。＝別プロバイダOAで来た同一人物は、Lokuから見ると別人になる。
  - **P9本体との非重複（追加観点の要）**：**P9本体＝実名になる<u>前</u>の匿名IDが7日揮発で割れる（実名の<b>下</b>の分裂・下から縫い上げる問題）**。**本追加観点＝実名アンカー friend_id <u>そのもの</u>が窓口(プロバイダ)ごとに割れる（実名<b>そのもの</b>の分裂・アンカーが1本という前提が崩れる問題）**。P9(a)配列後埋めは「匿名ID→1 friend_id」の縫合だが、本件は「複数 friend_id が実は同一人物」＝縫合の**上位レイヤー**。P11（surface）とも別＝面ラベルでなくアンカーの同一性の問題（ただしOA由来はreach_path/surfaceの一種としても記録可能＝下記対策(3)）。
- **根拠URL（機構＝S一次・現物＝目付grep）**：
  - LINE Developers「Use LINE Official Account（LINE MINI App）」＝複数OA連携・9月日本提供（S一次） https://developers.line.biz/en/docs/line-mini-app/service/line-mini-app-oa/
  - LINE Developers「Get user IDs」＝userIdはプロバイダごとに別値・プロバイダ跨ぎ識別不可・同一プロバイダ内は一貫（S一次） https://developers.line.biz/en/docs/messaging-api/getting-user-ids/
  - LINE Developers News 2026（LIFF v2.30.0で複数OA連携準備・9月日本提供予定・S一次） https://developers.line.biz/en/news/2026/
  - 起源（scoped/pairwise identifier＝プライバシー・バイ・デザイン）：Curity「Pairwise Subject Identifiers」 https://curity.io/docs/identity-server/profiles/token-profile/clients/pairwise-subject-identifiers/ ／ Internet2「Scoped User Identifiers」 https://spaces.at.internet2.edu/spaces/InCFederation/blog/2016/05/08/98306468/Scoped+User+Identifiers
  - 業界裏取り（決定的マッチ＋リアルタイム＋ファーストパーティ優先が2026本流＝Lokuのfriend_id思想と同家系・B）：MarTech「identity resolution and privacy」 https://martech.org/what-is-identity-resolution-and-how-are-platforms-adapting-to-privacy-changes/
  - 現物: loku-tuning-plugin/handoff-demo/app.mjs（identity 51行・merge 459-485行・bookings 59行・friend_tags 53行・buildFriendCsv 104行・tenantOfFriend 152行）
- **対策案（コード無変更・設計材料）**：
  1. **同一プロバイダで揃える運用の一線（最短ガード）**：1スタジオが複数OA（本店＋キャンペーン等）を1ミニアプリに束ねる時、**同一プロバイダ配下で揃える**とuserId＝friend_idが一貫＝実名アンカーが1本に保たれる（＝運用設計の一線・見廻り/Daiya領分）。
  2. **別プロバイダを跨ぐ場合は friend_id に「どのOA/プロバイダ由来か」の名札を持たせ、辿れない範囲は正直にラベリング（P9(b)思想）**：プロバイダ跨ぎで割れた friend_id を無理に串刺しせず、店主向けジャーニー/CSVに「別窓口で別アンカーになっている（同一人物か機械的には確定できない）」旨を明示＝過少/過剰を"正直"に見せる（数字を作らない鉄則）。串刺しは認証済み等の決定的キー（電話・メール等）が別途あるときのみ＝見廻り領分。
  3. **複数OAをreach_path/surface(P11)の一種として記録**：どのOA経由で来たかを reach_path（P11＋P5追加観点の語彙＝lp/richmenu/miniapp_tab/... に oa 区別を足す）に載せると、面別台帳で「窓口ごとの来訪/予約」が出せ、アンカー分裂を"面の違い"として可視化できる。
- **検証方法**：同一人物を模した **別プロバイダ2OA×1人** を作り、①各OA経由で別friend_idが発行されることを再現し、**再訪率・新規/リピート比・因果分母（reachedFriends 271行／booked母数 287行）が水増しにならない負のテスト**（＝"別窓口の同一人物"を"2人の新規"に丸めない回帰）②同一プロバイダ2OAなら同じfriend_idで束なる（後方互換）③同意ゲート(consented)・プロファイリング拒否・テナント越境RLSが「OA×friend_id」単位で正しく踏襲されるか（＝A窓口には同意/B窓口には未同意、があり得る）をE2Eで確認（メイン領分・1スタジオ目本番化時・P7〜P22の境界テストと同群で）。
- **放置すると（店主の数字のどこが狂うか）**：お店が複数OAを別プロバイダで運用し1ミニアプリに束ねると、(1)**同じ常連客が窓口ごとに別friend_idに割れて「2人の新規」に化ける**＝再訪率が過少・新規/リピート比が新規寄りに水増し(2)**因果の分母が膨れてCVRが薄まる**(3)予約・タグ・同意が別friend_idに分散して**1人分のカルテが2冊に割れる**。高単価・比較検討型のスタジオほど、この「窓口違いの同一人物」を取り違えると打ち手判断を誤る。
- **見廻り(lp-mimawari)へ**：複数OAをまたいで friend_id を束ねる場合、**プロバイダをまたいだ名寄せは同意・プロファイリングの射程が変わりうる**（利用者はA窓口には同意したがB窓口には未同意、がありうる）＝同意ゲートを friend_id 単位でなく「OA×friend_id」単位で踏襲すべきかの法規制論点。**番人(qa-auditor)へ**：上の検証方法①〜③を境界テストに追加（特に①の負のテスト＝別窓口の同一人物を2人の新規に丸めない）。**物見(intel-scout)へ**：2026のアイデンティティ解決は「決定的マッチ＋リアルタイム＋ファーストパーティ優先」が本流（CDP各社）＝Lokuのfriend_id思想と同家系＝業界動向として継続鉱脈／複数OA連携の純ニュース面（決断面/導線）も物見の領分。
- **出典**：上記根拠URL群。**起源＝なぜLINEの利用者IDはプロバイダごとに別値か＝事業者どうしの名寄せ談合を防ぐscoped/pairwise識別子（プライバシー・バイ・デザイン）＝壁は両刃（利用者とLokuの倫理を守る側にありつつ、お店が複数プロバイダに跨ると自分の実名アンカーを分断する天井に化ける）＝origins.md 66件目**。**新種P番号なし＝第44回P28以来23回連続（45-67）＝P9への追加観点。コードは触っていない。採否・優先度・実装・QAはDaiya／メイン領分。**

## 追加観点（2026-09-23・目付第68回巡回からの還流）＝ビート1「計測精度の敵＝主戦場のアプリ内ブラウザ(WKWebView)」＝離脱合図 visibilitychange 単独は背景化の相当割合を取りこぼす（外部実測）＝現物P0二段構えの裏付け＋主従の呼び名更新＋ハードキル残穴への低頻度ハートビート検討・新種P番号なし・コード無変更

### 【P0 追加観点・第68回巡回（2026-09-23）／アプリ内WKWebViewで `visibilitychange` 単独が「確認された背景化」の実測39%を取りこぼす＝現物P0の visibilitychange＋pagehide 両取りは免疫だが、(a)461行コメントの"主/フォールバック"の格は主戦場では逆転し co-primary、(b)両合図とも無力な離脱（アプリ強制終了/クラッシュ/電源断＝JS不実行）は二段構えでも残穴＝任意の低頻度ハートビートが唯一の上限化手段】新種P番号なし

**前提**：以下は実装照合表（P0-P3済）・P5〜P29・P35（P4/P24欠番）とは重複しない**P0への追加観点**。新種P番号は起こさない。**コードは触っていない。** テーマ選定＝前回(第67)がB3ゆえB3連続回避／B3一次トリガーMeta v20は9/24（翌日）で未点火／答え合わせ点火＝外部の新鮮な実測（GitHub実装PR）の登場でP0の主戦場妥当性を数字で裏付け直す回。

- **現象（機構＝既確定S/A／今回の新実測＝A）**：
  - 機構（既収録）：モバイルで `unload`/`beforeunload` はほぼ発火しない＝MDNは「`visibilitychange` で送り、未対応用に `pagehide` をフォールバック」を明記（S）。Speedkit（A・5,200万PV）で `visibilitychange`＋`pagehide` 併用が**91%到達**＝二段構えが定石。
  - **新実測（A・GitHub PR #13「Hand off by gesture on Facebook, and measure arrival properly」）**：iOS+Facebookのアプリ内ブラウザ実測で**`visibilitychange` リスナーが「確認された背景化」の 39% を取りこぼしていた**（143イベント・2026-09-21時点・PostHog HogQLで突合）。作者の結論＝「`visibilitychange` も `pagehide` も**どちらか単独では全部は捕まえられない**＝両方を配線した」。
  - なぜアプリ内で漏れるか：WKWebView の一生は**入れ物アプリ(LINE/FB=ホスト)が握る**＝チャット復帰/アプリ切替でホストがWebViewを一時停止/破棄・OSがホストごとサスペンド＝Web側JSが `visibilitychange` ハンドラを走らせる順番の前に実行機会を奪われうる（素のSafariより取りこぼしやすい／origins.md 67件目「埋め込みブラウザの従属」）。
- **根拠URL（S/A）**：
  - MDN `Navigator.sendBeacon`（visibilitychange主・pagehideフォールバック＝S） https://developer.mozilla.org/en-US/docs/Web/API/Navigator/sendBeacon
  - Speedkit「unload beacon reliability benchmarking」（併用91%＝A・5,200万PV） https://www.speedkit.com/blog/unload-beacon-reliability-benchmarking-strategies-for-minimal-data-loss
  - GitHub PR #13（iOS+FB WebViewで visibilitychange が背景化の39%取りこぼし・143イベント・2026-09-21＝A・小N/単一環境/AI補助の正直メモ付き） https://github.com/314-Apps/314-apps.com/pull/13
  - Apple Developer「WKWebView」（ホストアプリ埋め込み・ライフサイクルはホスト管理＝S） https://developer.apple.com/documentation/webkit/wkwebview
- **現物照合（目付grep・index.html 461-476行）**：
  - `document.addEventListener('visibilitychange', ()=>{if(document.visibilityState==='hidden')flush();})`（475行）＋ `window.addEventListener('pagehide', flush)`（476行）＝**両方を配線済**＝実測が言う"両方"を満たす＝**この実測の範囲では離脱データ欠測は免疫**。
  - `flush()`（469行）＝`navigator.sendBeacon(FLUSH_ENDPOINT, ...)`（473行）。両合図で二重に飛んでも受け口 app.mjs の**単調増加マージ(P1)**が `active_sec`/`box_stats` を巻き戻さない＝**二重着信でも冪等**。
  - 461行コメント「visibilitychange(hidden)が主・pagehideがフォールバック」＝**アプリ内ブラウザでは主従が逆転しうる（"フォールバック"のpagehideが離脱の主役）**＝呼び名の更新余地（実装は既に両取りゆえ挙動は無傷）。
- **対策案（コードは触らない／採否・N値はDaiya・メイン領分）**：
  1. **現物は両取り済＝免疫・実装変更は不要**。この追加観点の主眼は「なぜ免疫か」を外部実測で裏付け、片方頼みへの縮退を禁じる番犬化。
  2. **461行コメントの表現更新（挙動無変更・記録のみ）**：「visibilitychange＝主・pagehide＝フォールバック」→「主戦場のアプリ内WKWebViewでは両者 co-primary（visibilitychangeが背景化の実測39%を取りこぼす環境がある）」。※コメント文言もコードゆえ目付は書き換えない＝メイン領分への提案に留める。
  3. **両合図とも無力な離脱（アプリ強制終了/クラッシュ/電源断＝JSが1行も走らない）への任意の第3ベルト**＝**可視中の低頻度ハートビートflush**（例：N秒ごとに軽い要約を `sendBeacon`）で、terminal合図が1つも鳴らなくても損失を直近ハートビートからのN秒に上限化。トレードオフ＝ネットワーク/サーバ負荷増（Lokuの軽量・明示設計の逆張り）×クラッシュ耐性。＝**合図駆動（visibilitychange/pagehide）と時間駆動（ハートビート）は補完**。採否・N値・ペイロード軽量化はDaiya判断。
- **検証方法**：主戦場実機E2Eで①`visibilitychange` を人工的に抑止した離脱でも `pagehide` 経由でP0 flushが届く負のテスト（片方頼みへの縮退回帰）②（ハートビート採用時）両terminal合図を抑止しても直近ハートビートで下限保証③両合図二重着信でも `active_sec`/`box_stats` が単調増加マージ(P1)で巻き戻らない冪等回帰（メイン/番人領分・P7〜P22境界テストと同群で）。
- **放置すると（店主の数字のどこが狂うか）**：もしどこかの計測経路が `visibilitychange` 単独に頼ると、主戦場（LINE/IG内ブラウザ=iOS WKWebView）で**離脱の3〜4割で滞在・視線の最後の一区間が送られず、active_sec/スクロール到達/box視線が"途中まで"で欠ける**＝滞在が実際より短く、離脱因果（どこで離れたか）が手前にズレて見える。現物は両取りゆえ免疫だが、"片方頼み"は主戦場で静かに数字を痩せさせる。
- **申し送り**：**番人(qa-auditor)へ**＝上の検証方法①③を境界テストに追加（visibilitychange抑止でもpagehide到達／二重着信冪等）。**物見(intel-scout)へ**＝Microsoft ClarityのAI無料化（Copilot要約・AIクローラ可視化）・PostHog Replay Vision（フラストレーション数値化）・Umami MIT化＝ヒートマップ/録画/OSS計測の動向。**見廻り(lp-mimawari)へ**＝今回法規制該当なし。
- **出典**：上記根拠URL群。**起源＝なぜアプリ内ブラウザ(WKWebView)は素のSafariより離脱合図を取りこぼしやすいのか＝埋め込みブラウザの一生は入れ物アプリ(LINE/FB)の一生に従属し、ページのJSはその外側の生殺与奪を見られないから＝origins.md 67件目**。**新種P番号なし＝第44回P28以来24回連続（45-68）＝P0への追加観点。コードは触っていない。採否・優先度・実装・QAはDaiya／メイン領分。**


## 【2026-09-24・第69回巡回＝ビート3「決断面の移動」＝P28への追加観点（新種P番号なし）】P28検知器を"反応的検知"から"決断面ごとの廃止/版動カレンダー常設監視"へ格上げ — 本日Meta Graph API v20退役（失敗せず黙ってv21ルーティング＝200＋ドリフト）＋Safari 27除去リスト黙って拡張が同日点火＝"fall-forward（利用可能な最古版へ黙って落とす）"は大規模APIの業界標準作法と確認（目付還流・コード無変更）

**前提**：以下は**新規P番号を起こさない**。第44回で起こした **P28（外部の決断面プラットフォームがAPI/リンク仕様/APIバージョンを変えると、collectは200のまま source/reach_path の構成比が黙ってズレる＝P22の死活監視では見えない"生きている装置の意味ズレ"を、構成比・unknown率の分布シフト＋外部changelogアンカーで検知する種）** への**追加観点**。実装照合表（P0-P3済）・P5・P6〜P28・P35・各追加観点とは重複させない。**追記前に本ファイル全読＝P0〜P29＋P35（P4/P24欠番）をgrep**し、P28の既存記述（1195行〜＝新種P28の起種・"外部契約の破断"）に対し本追加観点が「実物トリガーの日付つき点火＋fall-forwardの業界標準確認＋検知器の常設カレンダー化」という**運用格上げ**であって新機構ではないことを確認。**コードは触っていない。** 採否・優先度・実装・QAはDaiya／メイン領分。

- **現象（機構＝S確定／本日の実物点火＝S/A→traced）**：
  - **実物①（本日9/24点火）＝Meta Graph API v20 退役**：期限後の呼び出しは4xx/5xxで即死せず、アプリが使える最古の版(=v21)へ**黙って自動ルーティング**＝**成功(200)を返しつつ返却内容が静かにズレる(API drift)**。＝P28が守る「外部プラットフォームのAPIバージョン変更で計測契約が黙って壊れる」型の**教科書どおりの実物が日付つきで到来**。第68回巡回の予告「9/24当日〜直後がP28答え合わせ最有力回」がそのまま点火。
  - **業界標準の確認（機構＝S）**：この"fall-forward（退役版→利用可能な最古の安定版へ黙って落とす）"は**Meta固有でなく大規模APIの標準作法**。Shopify＝退役版を「最古の利用可能な安定版」へfall-forward、Klaviyo＝退役リビジョンを「次に古いリビジョンの挙動」で応答、と公式Docsに明記。＝**「動いているから大丈夫(200)」が計測にとって最も危ない失敗形**という急所を業界の実装が裏書き＝P28検知器の設計思想の正しさが実装で確認された。
  - **実物②（同日点火）＝Safari 27 が除去パラメータリストを黙って拡張**：iOS27(9/14公開)で通常モードLTP既定化は未実施だが、**除去対象にThreads `xmt`/YouTube `si`/X `twclid,cn,cxt` を黙って追加**（従来gclid/fbclid/msclkid）。**公式リリースノートはこの変更に無言**＝WebKitオープンソース精読で判明。＋Safari 27はLinkedIn/BingをIP遮断。＝**ブラウザ側でも"仕様が黙って動き、流入元ラベルが静かにズレうる"P28/P5型が同日多発**。
- **根拠URL（S/A）**：
  - Meta Graph API changelog（v20.0 Available Until 2026-09-24＝S） https://developers.facebook.com/docs/graph-api/changelog/
  - Shopify「About API versioning」（退役版はfall-forward＝S） https://shopify.dev/docs/api/usage/versioning
  - Klaviyo「API versioning and deprecation policy」（退役リビジョンは次に古い版で応答＝S） https://developers.klaviyo.com/en/docs/api_versioning_and_deprecation_policy
  - dev.to/flarecanary（v20→v21沈黙ルーティング＝200＋drift・A→traced） https://dev.to/flarecanary/metas-graph-api-v20-expires-september-24-your-calls-wont-fail-theyll-quietly-start-running-v21-2m2a
  - TAGGRS「Safari 27 tracking protection」（除去リストにThreads/YouTube/X追加・公式ノート無言・WebKitソース精読＝A→traced） https://taggrs.io/safari-27-tracking-protection/
  - Seresa（utm系はLTP除去対象外＝A） https://seresa.io/seed/data-loss-recovery/does-safari-strip-utm-parameters-2026
- **現物照合（目付grep）**：
  - `*.mjs`/`*.js`/`handoff-demo`/`index.html` に `graph.facebook`/`/v20`/`/v21`/`fbclid` 参照＝**0件**＝Loku現物はMeta Graph APIを一切叩いていない＝**Meta v20沈黙DGの直接被害はゼロ＝P28免疫継続**。
  - `app.mjs` 245-247行＝`sess.utm?.source || sess.entry_source`（流入元はutm最優先）＝**utm系はSafari LTPの除去対象外**ゆえ、今回のSafari除去リスト拡張でも流入元ラベルは無傷＝**P5免疫継続**。
  - ＝2つの実物点火はいずれも**現物には直接刺さらない**が、P28が守る「一般型の被害」（将来Lokuがプラットフォーム/ブラウザ由来のIDやAPIに依存を持った瞬間、装置は生きたまま意味のズレた構成比を出し続ける）の**実在性を日付つきで実証**した。
- **対策案（コードは触らない／採否・実装はDaiya・メイン領分）**：
  1. **現物はGraph API非依存・utm最優先＝両実物とも免疫・実装変更は不要**。この追加観点の主眼は**P28検知器の運用格上げ**。
  2. **P28の"外部changelogアンカー"を、反応的検知から「決断面ごとの廃止/版動カレンダー常設監視」へ格上げ**＝Lokuが読む決断面（GBP/Instagram/LINE の reach_path/source）＋ブラウザ(Safari除去リスト)＋広告プラットフォーム(Meta)の**次版動日を台帳化し、退役日前後に構成比/unknown率の分布シフトを待ち構える**（"気づく"でなく"待ち構える"）。
  3. **各面のサイクル目安を注記**：Meta ≈6か月版動（次版動でattribution window/Pixel→Dataset API移行の余波も監視）／Safari 除去リストは版ごと・**公式ノート無言ゆえソース精読が必要**（"公式が黙ってる=不変"ではない）／LINE LIFF v2.31.1=10/7（"?"処理修正＝source構成比の"良い段差"）。
  4. **退役日を跨いだ構成比の段差は「計測バグ」でなく「外部版動由来」と注記**＝数字で潰さない（P28の芯＝生きている装置の意味ズレを"直して"消さない）。
- **検証方法**：ユニット/E2E（メイン領分・P22/P28境界テストと同群）。①外部版動（API退役日・除去リスト拡張）を跨いだ時にsource/reach_path構成比・unknown率の"段差"が**警報として上がり、「計測バグ」と自動で潰されない**負のテスト②退役日を跨いだ構成比シフトを**"外部版動由来"と分類**できる回帰③維持された廃止カレンダー（Meta/Safari/LIFF等の版動日）に警報をアンカーする回帰。
- **放置すると（店主の数字のどこが狂うか）**：現状は免疫（Graph API非依存・utm最優先）。だが将来Lokuがプラットフォーム/ブラウザ由来のID・APIに依存を持てば、退役日を境に**装置は生きたまま（collect 200・拒否ゼロ・値もクリーン）"意味のズレた流入元/成果の構成比"を出し続ける**＝店主に見せる「どの広告/面が効いたか」が"壊れた"と分からないまま静かに狂う（P22の死活監視では原理的に見えない＝P28の射程）。
- **申し送り**：**番人(qa-auditor)へ**＝外部版動を跨いだ時の構成比/unknown率の段差警報＋"外部版動由来"分類の回帰（P28常設カレンダー版）。**物見(intel-scout)へ**＝"失敗させず沈黙で古い版に落とす(fall-forward)"が業界標準（Meta/Shopify/Klaviyo）＝"動いているから大丈夫"が最も危ないという計測横断の潮流／Microsoft Clarity Copilot(LLM)搭載・AI Bot Activity可視化／GA4 AIダッシュボード自動生成／Umami MIT化。**見廻り(lp-mimawari)へ**＝今回法規制該当なし。
- **出典**：上記根拠URL群。**起源＝なぜAPIは"失敗させず黙って古い版に落とす(fall-forward)"設計が生まれたのか＝数百万の連携を一夜で壊す恐怖より「動き続けるが静かにズレる」を選び、ドリフト検知の責任がプラットフォームから連携者(計測する側)へ移った＝これがP28の存在理由＝origins.md 68件目**。**新種P番号なし＝第44回P28以来25回連続（45-69）＝P28への追加観点（検知器の常設カレンダー化）。コードは触っていない。採否・優先度・実装・QAはDaiya／メイン領分。**


## 【2026-09-25・第70回巡回＝ビート2「計測・分析技術と競合の動き」＝P2への追加観点 第4弾（新種P番号なし）】クライアント計測はJSを実行しない相手を原理的に数えられない＝AIクローラ(GPTBot/ClaudeBot/PerplexityBot)は collect に来ない＝来訪/予約分母には構造的免疫だが bot-report は「JS実行suspectの割合」に限定表記する一線 — Microsoft Clarity が2026年サーバ/CDNログ層を新設＝ベンダーもクライアント計測の盲点を認めた（目付還流・コード無変更）

**前提**：以下は**新規P番号を起こさない**。既実装 **P2（bot除外・UA＋挙動＝実装照合表で✅済み）** への**追加観点 第4弾**。第18回「P2追加観点（クラウドIP・アクション上限を抽象で提示）」・第22回「第2弾（実数つき既定値＋エージェンティックブラウザ）」・第49回「第3弾（挙動層を止まりすぎ＋速すぎのImpossible Speed両端に）」とは**重複させない**＝今回は**「JS実行ゲートという計測面の境界そのもの＝非JSクローラは誤分類ではなく“不在”／bot-reportが返せるのはJS実行suspectのみ」という別facet**。追記前に本ファイル全読＝P0〜P29＋P35（P4/P24欠番）をgrep済。**コードは触っていない。** 採否・優先度・実装・QAはDaiya／メイン領分。テーマ転換＝直近B2(65)/B1(66)/B3(67)/B1(68)/B3(69)からローテーションし、B3連続とB1直近を避けてビート2（計測・分析技術と競合の動き）へ明確に舵。

- **現象（機構＝A→traced／ベンダー動き＝S一次→traced）＝クライアント計測の“見えない層”**：
  - **AIクローラは生HTMLを1回読んで去る＝JSを実行しない**：GPTBot/ClaudeBot/PerplexityBot は「単一HTTPリクエストで返ったHTMLを読み、JSは実行せず、再試行もしない」。**GPTBotは全リクエストの約11.5%・ClaudeBotは約23.84%でJSファイルを取得するが実行しない**（＝ダウンロードはするが走らせない）。**5億超のGPTBot取得を調べてJS実行の痕跡ゼロ**（Vercel/Oncrawl独立研究）。JSレンダリングまでするのはGooglebotと（AIの中では）Geminiのみで、他の主要AIクローラは生HTMLしか見ない。
  - **ベンダーの裏書き＝Microsoft Clarity がサーバログ層を新設**：Clarity（クライアント側JSのヒートマップ/セッション録画ツール）は2026年に **Bot Activity** を新設し、**自分のJSタグでなく“接続したCDNのサーバログ”**（Fastly/Amazon CloudFront/Cloudflare/Azure Front Door/Akamai）でAIボットのオペレータ・AIリクエスト比率・パス別・**robots.txt違反（2026-06-23告知・Ihab Rizk）**を可視化＝**「自分のJSタグでは非JSボットが測れない」ことをツール側が構造として認め、別レイヤー（サーバログ）を足した**。SEO/GEOでも「AIボットはサーバ/CDNログでしか見えない＝ログ解析がAI時代の最も正直な診断」に収束。
- **現物確認（目付がgrep・当たりを認める）**：
  - Loku の P2 は **UA入口除外（`BOT_UA_RE` app.mjs 19行）＋挙動フラグ `suspect_bot`（397行・タグ発火させず実名導線に乗せない隔離＝262/449-450行）＋`GET /api/attn/bot-report`（915-922行）で除外/隔離件数を可視化**（GA4は黙って消すが、うちは件数を店主に見せる＝信頼の担保）。
  - **決定的な構造事実＝P2のUA照合も挙動フラグも“すべて collect の下流”**：collect（`/api/attn/collect`）は **loku-attn.js が動いて初めて叩かれる**＝**Lokuは構造上“JSを実行したトラフィック”しか見ない**。＝**GPTBot等の純フェッチ型AIクローラは loku-attn.js が発火しない＝collect を一度も叩かない＝Lokuのデータに誤って“人間”として混ざるのですらなく、そもそもレコードが存在しない（＝不在）**。
  - 帰結①＝**来訪数・滞在・因果・予約の分母は汚れない＝JS実行ゲートが黙って弾く“自動免疫”**（エージェンティックブラウザ＝本物のJS実行＝第22/41/63回は挙動層が最後の砦で要るが、非JSクローラはそもそも入口に来ない＝別レイヤー）。素のピクセル計測(PVだけ)よりLokuの“関与を測る”設計が非JSクローラ流入に構造的に強いことの再確認。
  - 帰結②＝**bot-report(915-922行)が返せるのは「JSを実行した“疑わしい訪問”の割合」だけ**（`excluded_count`＝UA除外・`suspect_count`＝挙動隔離）。**GPTBot等の非JSクローラのサーバ負荷・AI引用露出は原理的に映らない**。補足＝`BOT_UA_RE`(19行)はUAに"bot"等を含む相手を弾く設計だが、非JSクローラはそもそも collect に来ないため**この入口UAフィルタは非JSクローラに対しては実質的に空振り**（意味を持つのは"JSを実行しつつbot UAを名乗る"稀なケース）＝**非JSクローラを弾いているのはUAフィルタでなくJS実行ゲート（沈黙の上流）**。
- **根拠URL（S/A一次・egress遮断は検索/独立記述でtraced）**：
  - digitalapplied「Server Logs: Finding the AI Agents That GA4 Can't See」（AIクローラJS非実行・サーバログのみ＝A→traced） https://www.digitalapplied.com/blog/server-log-ai-agent-detection-beyond-ga4-2026
  - Plausible「Client side vs server side analytics: the gap in data」（A） https://plausible.io/blog/server-log-analysis
  - Similarweb「Log File Analysis: Track AI Bots & Fix Crawl Gaps」（A→traced） https://aisearch.similarweb.com/blog/log-file-analysis/
  - wislr「48 Days of Server Logs（GPTBot 11.5%/ClaudeBot 23.84%・取得すれど非実行）」（A→traced） https://www.wislr.com/articles/ai-bot-behavior-log-analysis/
  - Microsoft Clarity Blog「See AI Bot Activity with Clarity」「Clarity Now Surfaces Robots.txt Violations in Bot Analytics（2026-06-23）」（S一次・egress遮断→SEJ 580446 でtraced） https://clarity.microsoft.com/blog/ai-bot-activity-in-clarity/ ／ https://www.searchenginejournal.com/microsoft-clarity-now-flags-bots-that-ignore-robots-txt/580446/
  - seobro「Do AI crawlers execute JavaScript?（実測値）」（A→traced） https://seobro.com/blog/do-ai-crawlers-execute-javascript/
  - 現物: loku-tuning-plugin/handoff-demo/app.mjs 19/262/397/449-450/915-922行
- **対策案（射程を絞る・新種P番号は起こさない・採否はDaiya/メイン判断）**：
  - **(a) bot-reportのラベル正直化**：`bot-report` の見出し/店主表示を **「JSを実行した“疑わしい訪問”の割合」に限定表記**し、「全ボットトラフィック」と読ませない（数字は作らない・限定表記のみ）。
  - **(b) “測れない層”への正直な注記**：店主が「AIにサイトを食われてないか／AI検索露出は」を問うたとき、**“クライアント計測の外＝サーバ/CDNログ領分”と正直に返す**注記を効果台帳/ダッシュボードに持つ（P9/第23回「辿れない天井は推測で埋めず正直にラベリング」と同型）。
  - **(c) 将来サーバ/CDNログ突合を足すなら別レイヤーとして**（Clarity型＝クライアント計測と独立の“もう一つの目”。ただしIP/ログ保存の可否は見廻り領分＝下記申し送り）。
- **検証方法**：実機/ユニットE2E（メイン領分・1スタジオ目本番化時・P7〜P22と同じ境界テスト群で）。①**負のテスト＝非JSクローラのHTML取得（JS非実行）で collect が1件も増えず来訪/予約分母が動かない**こと（＝JS実行ゲートによる自動免疫の確認）②bot-reportが“JS実行suspectのみ”と明示され店主が全体像と誤読しないラベルになっているか③（サーバログ突合を足す場合のみ）別レイヤーとしてクライアント集計を汚さないか。
- **優先度**：**低〜中（データ破損防御でなく“正直な説明”のenrichment）**。分母は既に構造免疫ゆえ緊急度は低いが、店主への説明の正直さ（見えている数字＝全部ではない）を担保する土台。実装・QA・採否・優先度はメイン領分／Daiya。
- **⚠️見廻り（lp-mimawari）へ申し送り**：サーバ/CDNログでのボットIP・UA記録／robots.txt違反の可視化は、**ログにどこまで記録・保存してよいか（IP等の扱い・保存期間）**の法規制論点があり得る＝可否・保存設計の線引きは法規制領分（第22回クラウドIP申し送りと同系統・継続）。
- **位置づけ（テーマ転換・ビート2 単軸）**：直近B2(65)/B1(66)/B3(67)/B1(68)/B3(69)からローテーションし、B3連続とB1直近を避けてビート2へ。テーマ履歴＝autocapture(65)→LIFF最小化(66)→複数OA(67)→WKWebView 39%(68)→P28カレンダー(69)→AIクローラJS非実行/計測面境界(70)。起源掘りは「なぜAIクローラはJSを実行しない設計で生まれたか＝数十億ページを安く速く舐めるためGoogleの重いレンダリング基盤を捨て、その副作用でJS計測に映らない存在になった＝計測の前提(JS=可視)が割れた起源」（origins 69件目）とし、P2自動免疫の“なぜ”とbot-report限界の“なぜ”を同一の一点で根拠づけた。**新種は起こさず既存P2への追加観点に留める（seed-sprawl回避）。**

## 【2026-09-26・第71回巡回＝ビート3「決断面の移動の偵察」＝P11（reach_path/surface）への追加観点 第8弾（新種P番号なし）】スマホの“ウォレット（Apple Wallet/Google Wallet）のパス”が再来店の決断面として整い始めた＝UTMを持たない再訪導線＝ウォレット由来の再訪を黙って「不明/直接」に溶かさない前方ガード（目付還流・コード無変更）

- **現象（ビート3・パス基盤=Apple/Google公式 S一次→traced／iOS 27・I/O 2026 具体=A→traced）**：再来店（リテンション）のきっかけ面が **LP・LINE の外＝OS標準のウォレット（お財布アプリ）のロック画面** へ移り始めた。
  - **Apple Wallet「パスを作成（Create a Pass）」（iOS 27・9/14配信）**：QR/バーコードのカメラ読み取り or 手入力で**誰でもパスを自作**（Standard/Membership/Event の3テンプレ／パス下部に最大2つのタップ操作＝道案内・ポイント残高等）。ただし**“自作パス”は位置情報通知の基盤を持たない＝近接/位置連動通知（relevant-location・ロック画面浮上）は開発者(PassKit)発行の“公式パス”のみ**。加えて**「Tap to Share」**＝レジ端末にiPhoneをかざし会員情報/連絡先を渡す機能も新設。
  - **Google Wallet「近接パス（Nearby Passes）」がGoogleマップ連携＝地点上限撤廃（I/O 2026・5/22）**：従来**1パス10地点まで**だった“近づいたら通知”のジオフェンスを、Googleマップの店舗識別で**枠を消費せず全店有効化**＝多店舗の会員証パスが全店の来店客のロック画面に浮く再訪導線が実務レベルに。
  - **共通の構図**：公式ロイヤルティ/メンバーシップパスは**ロック画面浮上・パス上タップ操作・位置連動通知**で「また来て」を運ぶ＝**広告→LP→LINE という主戦場の“外側”に、実名客の再訪を促す面がもう1枚できる**。
- **現物確認（目付がgrep）**：`handoff-demo/app.mjs` の `sourceLabel`（244-250行）は **`utm→entry_source→referrer(ホスト名)→その他`** の順で流入元を決める。**ウォレットのパスから開かれたLPはUTMが付かず・LINE参照元も無い**ことが多い（ウォレット起動リンクは参照元が空/アプリ由来になりがち）＝**「参照元(referral)」か「不明/直接」に落ちる**。reach surface（P11＝Where軸＝“どの面で決断/再訪が起きたか”）に **`wallet_pass` の枠は無い**（既存の面＝utm/LINE/referrer中心＝第64回 `line_agent`＝Agent i・第67回 LINEミニアプリタブに続く“決断面の外側化”の第3の面がOS標準ウォレット）。
- **根拠URL（S/A一次・egress遮断は検索/独立記述でtraced）**：
  - Apple Developer「Loyalty Passes」（S一次） https://developer.apple.com/wallet/loyalty-passes/
  - Google Wallet「Release notes（Google for Developers・近接/位置通知規定）」（S一次） https://developers.google.com/wallet/docs/release-notes
  - WalletWallet「Google Wallet at I/O 2026 and Apple Wallet in iOS 27（近接パスのGoogleマップ化＝10地点上限撤廃・iOS 27 Create a Pass/Tap to Share）」（A→traced） https://www.walletwallet.dev/blog/google-wallet-io-2026-and-ios-27-wallet/
  - The Next Web「iOS 27 lets users create custom Wallet passes（自作パスは位置情報通知の基盤を持たない＝公式パスのみ）」（A→traced） https://thenextweb.com/news/apple-ios-27-wallet-custom-passes-create
  - MacRumors「iOS 27 Wallet App Gets 7 New Features」（A→traced） https://www.macrumors.com/guide/ios-27-wallet/
  - crm.com「Digital Passes: How Apple & Google Wallets Are Becoming the New Loyalty Cards」（A→traced・忘れられた会員証/ロック画面浮上の沿革＝起源掘り根拠） https://www.crm.com/digital-passes-how-apple-google-wallets-are-becoming-the-new-loyalty-cards/
  - 現物: loku-tuning-plugin/handoff-demo/app.mjs 244-250行（sourceLabel＝utm→entry_source→referrer→その他）
- **対策案（射程を絞る・新種P番号は起こさない・採否はDaiya/メイン判断）**：
  - **(a) reach surface に `wallet_pass` を見込む**：将来ウォレットパスのリンクに `utm_source=wallet`（さらに必要なら `wallet_apple`/`wallet_google`）を付けて発行する運用を前提に、付いていないウォレット由来を **「不明」でなく“ウォレット由来（きっかけ詳細不明）”とラベリング**できる余地を `sourceLabel`/reach 集計側に持つ（UTM最優先の現行設計はそのまま＝utmが付けば正しく拾える）。
  - **(b) 辿れないきっかけは推測で埋めず正直に表示**（第23/70回「辿れない天井/相手は推測で埋めず正直にラベリング」と同型・鉄則「数字を作らない」）。
  - **(c) のべ来訪回(P15)/再訪率が動いた時、その増分の“きっかけ”が空欄化（unknown一括溶け）していないかを見張る**＝reach mix の unknown が静かに膨らむのを再来店施策の効果消失と読み違えない／逆に「不明増加＝計測バグ」と誤読して実在の再訪導線を潰さない。
- **検証方法**：実機/ユニットE2E（メイン領分・1スタジオ目本番化時・P7〜P28と同じ境界テスト群で）。①**負のテスト＝UTMも参照元も無い再訪が「不明」に一括で溶けず、ウォレット系ラベルに振り分けられる**（＝reach mix の unknown が静かに膨らまない）②ウォレットパスのリンクに `utm_source=wallet` を付けた場合に `sourceLabel` が正しく最優先で拾う回帰③のべ来訪回/再訪率の増分に“きっかけ”ラベルが伴う（空欄の山を作らない）。
- **優先度**：**低〜中（早期警報）**。**1スタジオ目（YUKIさん）はまだウォレットのパスを運用していない前提＝“導入されたら効く”前方ガード**。データ破損防御でなく「再来店のきっかけの可視化」enrichment＝ウォレット面の効き目を正直に切り分ける土台。実装・QA・採否・優先度はメイン領分／Daiya。
- **重複回避**：第7弾(`line_agent`＝Agent i・第64回)・LINEミニアプリタブ(第67回・reach surface)とは重複させず＝今回は**「OS標準ウォレットのロック画面という LP/LINE の外側の再訪面」**という別facet。新種は起こさず既存P11への追加観点に留める（seed-sprawl回避・第44回P28以来27回連続 新種なし=45-71）。
- **起源掘り（origins 70件目）**：「なぜウォレットのパスに近接/位置連動通知が生まれたか＝“引き出しで忘れられた会員証”を正しい場所・時刻に本人の目の前へ自分から現れさせるため＝再訪トリガーが“測れるクリック(UTM付きLINE/メール)”から“OSが握るロック画面イベント(UTMなし)”へ移った」＝上段の穴の“なぜ”そのもの＝第70回「AIクローラはJS非実行ゆえ最初から視界の外」と同構図（計測の前提が面の移動で片側だけ欠ける）。
- **⚠️見廻り（lp-mimawari）へ申し送り**：ウォレットパスの**近接/位置連動通知は位置情報の取得・利用同意**の論点があり得る＝店がパスを発行し位置通知を使う場合の**同意取得・プライバシー表示・保存の可否**は法規制領分（第22回クラウドIP・第70回ログ保存申し送りと同系統・継続）。

## 追加の種（2026-09-27・目付第72回巡回からの還流）

**前提**：以下は**新規P番号を起こさない**。ビート1（計測精度の敵＝主戦場のアプリ内ブラウザ）を実探索し、OS/ブラウザの**タイマー間引き（省電力モードの間引き＋背景タブの節電間引き）に、Lokuの滞在秒の時計 `tick()` が耐えるか**の答え合わせ。既存の **P12（可視復帰の時計＝隠れていた秒の混入を塞ぐ・lastTickリセット／dtクランプ・第11回）／P0（離脱二段flush）／P7（bfcache復帰）** への**追加観点**に留める。実装照合表（P0-P3済）・P5〜P29・P35・reach_path各弾・P12本体(第11回)・P12訂正(第26回=復帰直後タップの例外)・第66回LIFFライフサイクル(P0/P7/P12/P15)・第68回P0(WKWebView 39%)とは**重複させない**＝今回は**「OS節電機構（省電力モード＝毎秒30回=33ms頭打ち／背景タブ強間引き＝毎分1回）という別facetからの“間引き耐性の裏書き”＋TICK下限とdt方式の明文ガード」**。**追記前に本ファイル全読（P0〜P29+P35 grep＋通読）**し、P12既存記述は「可視復帰時のdt混入・dtクランプ」までで**「省電力モードの30fps頭打ち下限」「TICKを下げると間引き圏に入る」「dt方式を固定値加算に最適化すると耐性が壊れる」の3点は未主題化**と確認＝新機構ではなくP12への追加観点（第44回P28以来28回連続 新種なし＝45-72）。**コードは触っていない。** 採否・優先度・実装・QAはDaiya／メイン領分。

### 【P12 追加観点・第72回巡回（2026-09-27）／OSタイマー間引き耐性の裏書き＋2つの回帰ガード（TICK下限・dt方式）】新種P番号なし

- **現象（機構＝S一次）**：ブラウザ/OSは2つの層でJSタイマー（`setTimeout`/`setInterval`/`requestAnimationFrame`）を間引く。
  - **(層1) 省電力モード（iOS Low Power Mode）**：WebKitが rAF と **DOMタイマーを「毎秒30回（30fps）＝最短でも約33ms間隔」に頭打ち**する（WebKit Bugzilla #168837「rAFを30fpsに」／#169213「DOMタイマーを30fpsに」＝S一次）。＝これは**「速すぎる時計を遅くする」上限規制**＝33msより長い間隔で動く時計は**一度も制限に触れない**。
  - **(層2) 背景タブ（隠れたタブ）の強間引き**：Chrome 88（2021-01）で、ページが**5分以上隠れ・タイマー連鎖5回以上・30秒以上静か**なら `setTimeout` は**毎分1回**まで間引かれる（近年は"読み込み済みで隠れたら10秒後"へ前倒しの動き）。通常の隠れタブでも**毎秒1回**へ。予算制（budget＝背景タイマーに秒予算を配り使い切ると停止・毎秒0.01秒回復）で実装（Chrome for Developers＝S一次）。

- **現物確認（当たり＝過剰批判はしない・現物grepで"既に堅い側"を切り分け＝第70/71と同型の"Lokuは正しい側"パターン）**：現物 `tick()`（index.html）は3点とも間引き耐性の"堅い側"に居る。
  - **(1) 刻み幅 `TICK=200`ms（289行）＝毎秒5回**＝省電力の頭打ち下限（33ms＝毎秒30回）より"のんびり"＝**層1の間引き圏の外**（200ms > 33ms）。省電力モード中でも刻みは遅くならない。
  - **(2) 経過秒は `dt=(now-lastTick)/1000`（343行）＝"今の時刻−前回の時刻"の実時計差**＝刻みが飛んでも**次の刻みで飛んだ分を正しく取り戻す（self-heal）**。もし固定値加算（`totalActive+=0.2`）だったら間引かれた瞬間に過少計測で狂うが、現物は実時計差ゆえ**間引きに帳尻が合う**。
  - **(3) `activeGate=(document.visibilityState==='visible' && hasFocus && now-lastActivity<IDLE_MS)`（346-348行）**＝**隠れたタブでは秒を積まない**＝層2（背景タブ強間引き）が発動する状況では"そもそも数えていない"＝間引きは無害。＋IDLE_MS=25000ms（25s）が凍結明けの巨大dtの上限（P12本体の既確認）。
  - ＝**層1は「刻みが下限より大」ゆえ非該当・層2は「隠れたら数えない可視ゲート」ゆえ無害・共通の芯は「実時計dt」ゆえself-heal**＝三重に堅い。

- **他種との非重複（実装照合の要）**：**P12本体（第11回）**＝可視復帰時のdt混入＋dtクランプ`Math.min(dt,TICK/1000*2)`／本追加観点＝**OS節電機構という別facetからの間引き耐性の裏書き＋「TICK下限33ms」「dt方式（固定値加算にしない）」の明文ガード**（P12本体は"復帰の1回の巨大dt"を、本件は"間引き全般への構造耐性と将来改悪の防止"を主題）。**P12訂正（第26回）**＝復帰直後タップがゲートをリセットする例外、とも別角度。**P0/P7**＝離脱・bfcacheの生死イベント、とはレイヤーが別。

- **根拠URL（機構=S一次、沿革=A、現物=目付grep）**：
  - WebKit Bugzilla #168837「[iOS] Throttle requestAnimationFrame to 30fps in low power mode」（S一次）https://bugs.webkit.org/show_bug.cgi?id=168837
  - WebKit Bugzilla #169213「[iOS] Throttle DOM timers to 30fps in low power mode」（S一次）https://bugs.webkit.org/show_bug.cgi?id=169213
  - Chrome for Developers「Heavy throttling of chained JS timers（Chrome 88〜・毎分1回の発動条件・予算制0.01s/s・二大濫用=広告更新と計測）」（S一次）https://developer.chrome.com/blog/timer-throttling-in-chrome-88
  - MDN「Window: setTimeout()（背景タブのクランプ規定）」（S一次）https://developer.mozilla.org/en-US/docs/Web/API/Window/setTimeout
  - Nolan Lawson「Why do browsers throttle JavaScript timers?（2025・ブラウザエンジニアの沿革整理）」（A）https://nolanlawson.com/2025/08/31/why-do-browsers-throttle-javascript-timers/
  - 現物: index.html 289行（`TICK=200,IDLE_MS=25000`）・342-349行（`tick()`／`dt=(now-lastTick)/1000; lastTick=now; if(activeGate) totalActive+=dt`／可視ゲート346-348）・362行（box `activeView+=dt*coverage`）

- **対策案（コード無変更・設計材料＝"今すぐの実装"ではなく"境界の数字と地雷の場所を台帳に残す"回）**：
  - **(あ) 回帰ガード：刻み幅 `TICK` を約33ms（30fps）未満へ下げない**。それ未満だと省電力モードの間引き圏に入り、省電力ユーザー（電池残量が少ない客＝外出中・長時間利用ほど多い＝主戦場と重なる）だけ刻みが飛ぶ。現状200msは安全側だが、"軽量化/高精度化"の名目で下げる改修を赤にする。
  - **(い) 回帰ガード：滞在秒は必ず実時計差 `dt` で足す・固定値(+0.2)加算に"最適化"しない**。固定値加算に変えると間引きのたびに過少計測＝ヒートタグ(HEAT_TH=60)が鳴りにくくなりホットリード取り逃し。
  - **(う) （任意）省電力モード実機テストの追加**：iOS Low Power Mode ON で滞在秒/読了度が通常モードと一致することを確認（層1非該当の実証）。

- **検証方法**：実機/ユニットE2E（メイン領分・1スタジオ目本番化時・P12/P7/P0のライフサイクル境界テスト群と同じ群で）。①**省電力モードON＋15秒閲覧で `active_sec` が実時間どおり出る**（層1非該当の実証）②**背景化中（タブ隠れ）は秒が積まれない・戻ってから再開**（層2＋可視ゲートの確認・P12本体テストと共用）③`TICK`を33ms未満へ下げる改修が回帰で赤になる④`dt`方式を固定値加算へ変える改修が回帰で赤になる⑤P1(単調増加マージ)と衝突せず途中flushが飛んでも巻き戻らない。

- **優先度**：**低**——防御的リファインですらなく**"現状は堅い側"の裏書き＋将来改悪ガードの台帳化**。現物 `tick()` は既に(1)TICK=200>33ms (2)実時計dt (3)可視ゲート の三重で間引きに耐える。実装は不要、要るのは"境界の数字(33ms)とdt方式を消さない"というガードの明文化のみ。判断はDaiya。

- **位置づけ**：第70回「AIクローラはJS非実行ゆえ最初から視界の外＝構造免疫」・第71回「スクロールpassive listener＝定石の正しい側」に続く**"Lokuは敵の土俵に乗らない設計"の3例目**。今回の敵＝OSのタイマー間引き＝Lokuは"間引きと戦う(Web Worker常駐で背景でも数え続ける)"のでなく"間引きに正しく譲る(隠れたら止め・実時計dtで積む)"＝ブラウザが取り締まった「背景で回り続ける計測」をそもそもやっていない。起源掘り（origins 71件目）＝「なぜブラウザは背景/省電力でタイマーを間引くのか＝電池を食う裏方の時計＝その筆頭が広告更新と計測スクリプト」＝Lokuの可視ゲート＋実時計dt設計が"生き残る作法"を最初から満たしている裏書き。

- **⚠️番人（qa-auditor）へ申し送り**：上記(あ)TICK下限33ms・(い)dt方式（固定値加算にしない）を回帰テストの明示項目に。＋省電力モード実機（iOS Low Power Mode ON）での滞在秒E2Eをライフサイクル境界群に追加。
- **⚠️物見（intel-scout）へ申し送り**：Web Worker常駐でタイマー間引きを回避する"背景計測"の潮流（隠れタブでも数え続ける方式）＝業界一般ニュースとして。Lokuはこれをやらないのがむしろ正解、の文脈つきで。

## 追加の種（2026-09-28・目付第73回巡回からの還流）

**前提**：以下は**新規P番号を起こさない**。ビート2（計測・分析技術と競合の動き）を実探索し、**GA4がAI経由来訪を独立の既定チャネル「AI Assistant」に格上げした（medium=ai-assistant・分類ロジック2026-05-13投入/全展開06-07）**中で、現物の流入元判定 `sourceLabel`（app.mjs 244-250行）に **AI経由の受け皿が無い**穴を確認。既存の **P11（reach surface＝Where軸＝どの面で決断/来訪が起きたか）／P5（起源＝クリックID非依存の流入元保存）** への**追加観点 第9弾**（第7弾=line_agent＝第64回／第8弾=wallet_pass＝第71回に続く）。実装照合表（P0-P3済）・P5〜P28・reach_path各弾（第1〜8弾）・962行「GA4 AI Assistantローカル実数」の言及とは**重複させない**＝962行は"来ているのに測れない(dark ceiling)"の例示としてのGA4言及で、本件は**「AIが実際にクリックを送った時、その参照元分類が生ホスト名/不明に溶ける＝チャネル分類(taxonomy)の層」**という別facet。**追記前に本ファイル全読（P0〜P28+reach_path各弾 grep＋962行確認）**し非重複を確認＝新機構ではなくP11/P5への追加観点（第44回P28以来29回連続 新種なし＝45-73）。**コードは触っていない。** 採否・優先度・実装・QAはDaiya／メイン領分。

### 【P11/P5 追加観点・第73回巡回（2026-09-28）／reach surface に `ai_assistant` を見込む前方ガード＋GA4を反面教師にした維持規律（reach_path 第9弾）】新種P番号なし

- **現象（機構＝GA4仕様 S一次／日付・5ソース・除外＝複数独立媒体 A→traced）**：GA4が既定チャネルグループに **AI Assistant** を新設。参照元が認定AIアシスタントに一致すると **`medium=ai-assistant` を自動付与**しReferralから分離（設定不要）。**分類ロジックは2026-05-13投入・全プロパティ展開は2026-06-07**。
  - **認定される5ソース＝ChatGPT / Gemini / DeepSeek / Copilot / Grok**。**Claude・Perplexityは対象外（依然Referral行き）／Google自身のAI Overviews・AI Modeは「オーガニック検索」扱い（AI Assistantに入れない）**。
  - **そしてAI流入の大半はそもそも参照元を持たない**（答えの中で完結＝クリック無し＝dark ceiling／クリックが起きても参照元欠落で直接・不明へ）＝チャネル分類で拾えるのは"参照元が残ってクリックが来た薄いスライス"のみ。

- **現物確認（当たり＝過剰批判はしない・現物grepで"受け皿の有無"を切り分け）**：`handoff-demo/app.mjs` の `sourceLabel()`（244-250行）は **`utm?.source || entry_source` → 無ければ `new URL(referrer).hostname` → 失敗で `'referral'`**。
  - ＝**参照元が `chatgpt.com` なら文字列「chatgpt.com」を生のまま返す**（AI経由という括りにならない）／UTMも参照元も無ければ上位判定で「不明・直接」へ。reach surface（P11＝Where軸）に **`ai_assistant` の枠は無い**（第64回 `line_agent`・第67回 ミニアプリタブ・第71回 `wallet_pass` に続く"決断/来訪面の外側化"で、まだ受け皿の無い面）。
  - UTM最優先の現行設計は正しい（UTMが付けば正しく拾う）＝穴は"UTMも付かずAIドメインから来た click-through"のスライス。

- **他種との非重複（実装照合の要）**：**第7弾 `line_agent`（第64回）**＝AIが操作＝collect発火するが視線0レコード（P2/causal二正面）／**第8弾 `wallet_pass`（第71回）**＝UTMなしの再訪がロック画面から（Where軸の穴）／**本第9弾 `ai_assistant`**＝**AIが実際にクリックを送った時、その参照元がAIドメインで"推薦元"が生ホスト名/不明に溶ける**（由来分類=taxonomyの層）。962行「GA4 AI Assistantローカル実数」＝"来ているのに測れない(dark ceiling)"例示、とは別facet（本件は"来てクリックした分の由来分類")。P5本体（クリックID非依存の流入元保存）とはレイヤーが別（P5=保存の堅牢化／本件=分類ラベルの拡充）。

- **根拠URL（機構=S一次、日付/5ソース/除外=A→traced、現物=目付grep）**：
  - Google「[GA4] 既定のチャネルグループ（Default Channel Group）」（S一次・ai-assistant medium/認定ソース定義）https://support.google.com/analytics/answer/9756891
  - Search Engine Journal「Google Analytics Adds AI Assistant As Default Channel Group」（A→traced・5/13投入/6/7全展開/5ソース/設定不要）https://www.searchenginejournal.com/google-analytics-adds-ai-assistant-as-default-channel-group/574974/
  - weekerp「GA4 AI Assistants Channel: What ai-assistant Tracks and Misses」（A→traced・Claude/Perplexity除外/AI Overviews/AI Mode→Organic）https://weekerp.com/en/blog/ga4-ai-assistant-channel-what-it-tracks-and-misses
  - nicelookingdata「AI Traffic in GA4: How ChatGPT, Perplexity, Gemini & Google AI Mode Referrals Actually Show Up」（A→traced・大半は参照元なし）https://www.nicelookingdata.com/blog/ga4-ai-traffic-chatgpt-referrals
  - 現物: handoff-demo/app.mjs 244-250行（`sourceLabel`＝utm→entry_source→referrer.hostname→'referral'）

- **対策案（コード無変更・設計材料＝enrichment＋維持規律。採否・優先度はDaiya/メイン）**：
  - **(a) reach surface に `ai_assistant` を見込む前方ガード**：参照元が既知AIドメイン（`chatgpt.com` / `gemini.google.com` / `copilot.microsoft.com` / `grok.com` / `deepseek.com`、**＋GA4が落とす `claude.ai` / `perplexity.ai` も忘れず**）にマッチしたら `ai_assistant`（可能なら `ai_assistant_<vendor>`）とラベリングできる余地を `sourceLabel`／reach集計側に持つ（UTM最優先の現行はそのまま）。＝第8弾 wallet_pass と同じ"1段足すだけ"のenrichment型。
  - **(b) ドメイン表は固定でなく"維持前提"**：GA4の5ドメイン限定・Claude/Perplexity/AI Mode取りこぼしを**反面教師**に、AIの銘柄入替（ChatGPT Atlas撤退＝第69回既記録）・新AI登場・ドメイン変更を**廃止/版動カレンダー（P28）に載せて見張る**。固定表は静かに古びて"AI経由"を過少計上する。
  - **(c) 辿れないAI流入は推測で埋めず正直に**：参照元なしのAI流入は「不明（AI経由の可能性含む）」に留め、"AI経由"と確定できるのは参照元が残った click-through slice のみ、と店主に切り分ける（鉄則「数字を作らない」・第23/70/71回と同型）。

- **検証方法**：実機/ユニットE2E（メイン領分・1スタジオ目本番化時・P11/P5/reach_path境界テスト群で）。①**負のテスト＝参照元が既知AIドメインの来訪が生ホスト名でバラけず/不明に溶けず `ai_assistant` に振り分けられる**②UTM付きAI流入はUTMを最優先で拾う回帰③**ドメインallowlistが古びた（新AI/ドメイン変更）時に取りこぼしが増える負のテスト**④reach mix の unknown/referral が静かに膨らんでAI面の効き目が消えない／逆に「不明増加=計測バグ」と誤読して実在AI導線を潰さない。

- **優先度**：**低〜中（早期警報＋enrichment）**。**1スタジオ目（YUKIさん）はまだAI経由流入が主でない前提＝"来たら効く"前方ガード**。データ破損防御でなく「AIに推薦されて来た実客の可視化」enrichment＝AI面の効き目を正直に切り分ける土台。GA4が業界標準として網を1枚足した節目＝Lokuも受け皿＋維持規律＋正直さの3点を一組で。実装・QA・採否・優先度はメイン領分／Daiya。

- **位置づけ**：第64回 `line_agent`（AIが操作＝視線0）・第67回 ミニアプリタブ・第71回 `wallet_pass`（ロック画面再訪）に続く**"reach surfaceの未受け皿な面"の家系の第9弾**。今回の面＝**AIが実際にクリックを送った時の由来分類**（＝dark ceiling＝来訪0とも、AIクローラJS非実行＝bot とも別）。起源掘り（origins 72件目）＝「なぜ計測はsource/mediumで分類し、なぜAIに新チャネルを足したか＝"参照元ホスト名=推薦元"の20年物(Urchin 2005)の等号がAIで崩れたから」＝上段の穴の"なぜ"そのもの。GAですら不完全＝Lokuも「網を足す＋維持前提＋辿れない分は正直に不明」を一組で持つのが正解。

- **⚠️番人（qa-auditor）へ申し送り**：上記(a)既知AIドメイン→ai_assistantラベリングの回帰テスト＋reach mix の unknown/referral が静かに膨らむ番犬（AI経由の溶け込み検知）＋(b)allowlistが古びた時の取りこぼし負のテスト。
- **⚠️物見（intel-scout）へ申し送り**：GA4「AI Assistant」既定チャネル追加（5/13・6/7）＝AI経由来訪の計測が業界標準化した節目＝業界一般ニュースとして。＋Clarityの「AIボット可視化」・PostHogのセッション録画タッチ座標マスキングも計測ツール界の潮流として。

## 追加観点（2026-09-29・目付第74回巡回からの還流）＝ビート1「計測精度の敵」＝iCloud Private Relay（Safariの本当のIPを隠す中継）＝Lokuは<code>IP</code>非使用ゆえborn免疫、ただし将来のP2「IP帯遮断/回数上限」の逆噴射ガード＝P2への追加観点 第5弾・新種P番号なし（コード無変更）

**前提**：以下は**新規P番号を起こさない**。ビート1（計測精度の敵）の未踏サブ＝**IP層（クライアントIPの秘匿）**を初めて調べ、**既存 P2（bot除外・UA＋挙動）＋第18回で候補にした P2拡張(b)「クラウドプロバイダIP帯遮断」・(d)「1来訪あたりアクション上限」への“逆噴射ガード”**として記録する。**追記前に本ファイル全読＝P0〜P29（P4/P24欠番）＋P35をgrep**し、既存種の機構に無い&P2拡張(第18/22/49/63)と重複しないことを確認（第18は「クラウド/DCのIPを弾く”攻め”の穴」＝本件は「Apple中継の相席IPに乗った“実客”を弾いてしまう”守り”の穴」＝鏡像の非重複）。**コードは触っていない。** 採否・実装・QAはDaiya／メイン領分、法規制/IPの扱いは見廻り領分。**新種P番号なし＝第44回P28以来30回連続（45-74）。**

### 【P2 への追加観点 第5弾（新種ではない）】将来 P2拡張(b)クラウドIP帯遮断・(d)1来訪あたりアクション上限を実装する“なら”、Appleの iCloud Private Relay 出口IP（公開feed）を白リスト化し、相席IPを踏まえて回数上限はIP単位で数えない
- **前提**：P2（bot除外）は**実装照合表で✅済み**（UA入口除外 `BOT_UA_RE`＝app.mjs 19行＋`suspect_bot` 挙動フラグ＋`bot-report` 件数可視化）。現物のbot判定は **`BOT_UA_RE.test(req.headers['user-agent'])`（app.mjs 384-385行）＝UA文字列（自己申告の名札）のみ**を見ており、**送信元IPも位置も判定材料にしていない**（grep確認・collect受け口はサーバ側でIP参照なし）。これは**新種でなく、既実装P2＋第18回P2拡張候補への“逆噴射（false-positive）ガード”**。
- **現象／根拠（S/A→traced）**：**iCloud Private Relay（IPR）** は iCloud+加入者の **Safari** の通信を Apple＋第三者パートナーの **2段（2026・iOS19で3段）の中継**を通し、**本当のIPアドレスを隠す**。
  - (1) **複数の実客が同じ中継“出口IP”を相席で使う**＝IP評判スコア/IPで人を数えるのがほぼ無意味（Fingerprint A）。
  - (2) IPからの位置推定は**市区町村レベル止まり**（広域設定なら国/時間帯のみ・geoplugin A）。
  - (3) Appleは**中継の出口IP一覧（egress IP feed）を公開**＝サーバ側は「これはIPR経由」と識別可能（Apple Developer S）。
  - (4) ⚠️**IPRは Safari限定**で、**アプリ内ブラウザ(WKWebView)・他社ブラウザは対象外**＝**Lokuの主戦場 LINE内ブラウザ(LIFF＝WKWebView)はIPRを通らず実回線IPそのまま**（Macworld/Apple Community B→traced）。＝この穴は「GBP/検索から素のSafariでLPに来る」導線側に限られる。
  - Apple Support「iCloud Private Relay」: https://support.apple.com/guide/icloud/icloud-private-relay-mm8010d8daf3/icloud （S・egress遮断→traced）
  - Apple Developer「Prepare your network for iCloud Private Relay（egress IP feed）」: https://developer.apple.com/icloud/prepare-your-network-for-icloud-private-relay/ （S・同）
  - Fingerprint「Detect iCloud Private Relay Traffic」: https://fingerprint.com/blog/icloud-private-relay-detection/ （A・相席IP=評判無意味/検知法）／geoplugin「IPR & IP Geolocation 2026」: https://www.geoplugin.com/resources/icloud-private-relay-and-ip-geolocation-what-breaks-and-how-to-adapt/ （A・市区町村止まり）
- **対策案（コード無変更・設計材料）**：
  1. **今は何もしなくてよい（免疫の明文化）**：現物はIPを判定に使わない＝IPRがIP評判/IP位置を壊してもLokuの計測は不変（born免疫）。＝「IPを追跡/判定に使う設計だけがIPRに削られる」＝Lokuは土俵の外（第70 JS非実行／第72 タイマー間引きに続く「敵の土俵に乗らない」設計の4例目）。
  2. **将来 P2拡張(b)「クラウド/DCのIP帯を弾く」を足す“なら”の一線**：Appleの**IPR出口IP（公開feed）を必ず白リスト化**する（＝IPRの出口はデータセンター的IPに見えるが、そこに乗っているのは**iCloud+を使う本物のSafari iOS実客**＝上位機種/優良客層に多い）。白リスト無しにクラウドIP帯遮断を掛けると、**実客を丸ごとbot隔離する逆噴射**。
  3. **将来 P2拡張(d)「1来訪あたりアクション上限」を足す“なら”の一線**：**回数上限はIP単位で数えない**（IPRの相席IPは複数の別人が同居＝IPで束ねると別人の実客を1人に丸めて過剰に絞る）。**匿名ID/friend_id単位**で数える。
  4. **IP-geo（店舗地域推定）にIPを使わない現状維持**：IPRは市区町村止まり＝IP-geoは不正確。Lokuは friend_id/明示信号で地域を持つ設計＝IP-geoに依存しない（現状維持でよい）。
- **検証方法**：（P2拡張を実装する場合のみ）①**Apple中継IPからのSafari iOS実客が `suspect_bot` に隔離されない**負のテスト（IPR egress feedの1IPを模擬）②**相席IPで別人の実客が「回数上限」で1人に丸められない**回帰（回数の分母がIPでなく匿名ID/friend_id）③主戦場LINE内(WKWebView)はIPR非対象＝実回線IPで従来どおり動く後方互換。メイン/番人領分・1スタジオ目本番化時・P7〜P22の境界テストと同群で。
- **放置すると（店主の数字のどこが狂うか）**：**現状は狂わない（免疫）**。ただし将来IP帯遮断/回数上限をIPR無配慮で入れると、(1)iCloud+のSafari iOS実客が一斉にbot隔離＝**「一部の優良客が急に消えた」を“客減”と誤読**(2)相席IPの回数上限で**別人の実客が1人扱いされ来訪/予約が過少**(3)結果、因果(causal.mjs)の分母が実態とズレる。高単価・比較検討型スタジオほどiOS上位機種客の取りこぼしは打ち手判断を誤らせる。
- **見廻り(lp-mimawari)へ**：IPの出口を条件に使う（弾く/白リスト化する）設計＝**IPアドレスの扱い（個人情報/プライバシー）**の線引きは法規制領分＝可否・設計の一線を確認。**番人(qa-auditor)へ**：上記検証①〜③（特に①②の逆噴射・負のテスト）を境界テストに追加。**物見(intel-scout)へ**：IPR iOS19の3段化＝プライバシー中継の潮流／IPが“消せない最後のクッキー”として規制対象化した流れは業界動向として。
- **出典**：上記根拠URL群。**起源＝なぜIPRが生まれたか＝IPアドレスは客が消せない“最後のクッキー”として、ITP/クッキー規制後も追跡の受け皿に残った→Appleが2中継(2026/iOS19で3段)で「誰か(IP)」と「何を見たか(DNS/宛先)」を機械的に分離＝IPを身元から切り離す＝origins.md 73件目**。**Lokuは実名+本人が押した予約+視線という“客が能動的に差し出した一次データ”だけで測る＝移動する敵(cookie→クリックID→FP→IP)の外側に最初から立つ。新種P番号なし＝第44回P28以来30回連続（45-74）＝P2への追加観点 第5弾。コードは触っていない。採否・優先度・実装・QAはDaiya／メイン領分。**

## 【2026-09-30・第75回巡回＝ビート1/P28実物トリガー点火（答え合わせ主導）＝P28への追加観点（新種P番号なし）】LIFF v2.31.1 が予告日(10/7)より早く・予告内容(「?」処理変更)と別の「セキュリティ修正」で本日リリース＝v2.20.0〜2.31.0 一括deprecated＋CDN edge自動更新でドリフト既発 — 追跡中の版動トリガーが「予告日・予告内容を鵜呑みにできない」形で点火（目付還流・コード無変更）

**前提**：以下は**新規P番号を起こさない**＝第44回P28以来**31回連続で新種なし（45〜75）**。第44回で起こした **P28（外部の決断面プラットフォームがAPI/リンク仕様/SDKバージョンを黙って変えると、collectは200のまま source/reach_path の構成比・unknown率が黙ってズレる＝P22死活監視では見えない“生きている装置の意味ズレ”を、構成比・unknown率の分布シフト＋外部changelogアンカーで検知する種）** への**追加観点**。第69回で足した「P28検知器を“反応的検知”から“決断面ごとの廃止/版動カレンダー常設監視”へ格上げ」の**実運用での初の実物点火＝主戦場SDK（LIFF）版で**。**追記前に本ファイル全読＝P0〜P29＋P35（P4/P24欠番）をgrep**し、既存のLIFF v2.31.1言及（1319行=物見申し送り「10/7・?処理変更」／1411行=P28検知器の外部アンカー棚に「LIFF v2.31.1=2026-10-07」／1961行=各面サイクル注記「LIFF v2.31.1=10/7の?処理修正」）がいずれも**「予告時点の情報（10/7・お化粧の?→&修正）」**であり、本追加観点は**「実物トリガーが予告と違う日付・違う内容（前倒し9/30・セキュリティ修正・一括deprecated・CDN自動更新）で点火した“答え合わせ結果”＋そこから出る運用規律の更新」**という別facetで非重複であることを確認。**コードは触っていない。** 採否・優先度・実装・QA・しきい値はDaiya／メイン領分。

### 【P28 への追加観点（新種ではない）】版動トリガーは「予告日・予告内容」を鵜呑みにできない＝実点火日で再登録し、CDN自動更新は“操作なしで既にドリフト済み”前提で読む

- **現象（S一次・生リリースノート原文をcurlで突き合わせ確定）**：
  - LINE Developers公式が **2026-09-30** 付で **LIFF v2.31.1** を公開。「潜在的なセキュリティ影響のある不具合を修正した（We've fixed an issue with potential security implications）」。
  - 「この問題は、**作り込まれた（crafted）クエリパラメータを含むURLでLIFFアプリが外部ブラウザ（external browser）で開かれた時に発生**する」「**LIFF SDKの内部処理を変更してセキュリティを強化した。LIFFアプリの機能に変更はない（There are no changes to LIFF app functionality）**」。
  - **v2.20.0〜v2.31.0 を同日 deprecated**（"LIFF v2.20.0 - v2.31.0 have been deprecated ... update to LIFF v2.31.1 immediately"）。**CDN edge path（`https://static.line-scdn.net/liff/edge/2/sdk.js` および `…/edge/versions/…`）の利用者は自動でv2.31.1へ更新済み（automatically updated / No additional action is required）**。CDN固定path・npm（`@line/liff`）の利用者は手動更新が必要。
  - **予告との差＝答え合わせの核心**：本ノート1319/1411/1961行で追跡していた v2.31.1 は「**2026-10-07・LIFF URLの「?」をクエリ値内でそのまま復元（?→&置換の廃止）というお化粧修正**」の予告だった。実物は **(a)予告日より約1週間早い9/30 (b)内容が別＝セキュリティ修正（crafted query parameter対策の内部処理変更） (c)波及が大きい＝v2.20.0〜2.31.0一括deprecated (d)CDN edgeは自動更新済み** ＝**「日付も中身も予告と一致しなかった」**。テーマ（LIFF URLのクエリパラメータの扱い）だけは地続き。
- **なぜP28の追加観点で新種でないか**：本件は「外部プラットフォームがSDKの内部処理を黙って変え、機能変更なし（＝200のまま）と告知し、うちのクエリ由来入力の通り方が版境界でズレうる」＝**P28の定義そのもの**。第69回で「廃止/版動カレンダー常設監視」へ格上げ済みの検知器が、**初めて主戦場SDK（LIFF）で実物トリガーとして点火した**回。新機構ではなく運用規律の更新。
- **現物との突き合わせ（現物読み・過剰批判はしない）**：
  - Lokuの流入元判定は `sourceLabel`（`app.mjs` 244-250行）＋入力取り込み（同 402-425行＝`entry_query`/`entry_source`/`entry_medium`/`utm`/`lt_src`/`lt_ad`/`referrer`）。これらは**着地URLのクエリを一次入力**にする。UTM優先ロジック（415-419行＝utm明示があればlt_src/lt_adより優先）は既に堅い（当たり）。
  - クエリが「LIFFの窓枠→外部ブラウザ/LP」へ渡る途中の通り方を握るのが**LIFF SDKのバージョン**。今回“内部処理を変更”＝その通り方が2.31.0→2.31.1境界で黙って変わりうる＝`sourceLabel`入力のドリフト源。**ただし主戦場のLINE内（LIFFブラウザ＝WKWebView）で開く分と「外部ブラウザで開かれた時」の挙動は別**＝今回の修正は明示的に「external browserで開かれた時」の話ゆえ、**射程は「LIFF URLが外部ブラウザに落ちる導線」に正直に限定**（主戦場LINE内WKWebView常用分への影響は不明＝推測で膨らませない・第35/36の“主戦場に届くかで膨らませない”継続）。
  - Lokuは`loku-attn.js`/`@line/liff`のどのCDN経路かは本番設定次第＝**edge pathなら本日自動でドリフト既発、固定path/npmなら据え置き**＝「版タグを記録していないと、いつ通り方が変わったか事後に辿れない」。
- **根拠URL（S/A）**：
  - LINE Developers「LIFF v2.31.1 released」2026-09-30（S一次） https://developers.line.biz/en/news/2026/09/30/release-liff-2-31-1/
  - LIFF Release notes（S一次・v2.31.1/2.31.0/2.30.0・deprecated一覧） https://developers.line.biz/en/docs/liff/release-notes/
  - 原文突き合わせ（GitHubミラー・raw markdown＝egress制限下でLINEドメイン不達のためcurlで裏取り） https://raw.githubusercontent.com/line/line-developers-docs-source/main/docs/en/docs/liff/release-notes/index.html.md
- **対策案（現物免疫寄り・番犬型／採否・実装・QA・しきい値はDaiya／メイン領分）**：
  1. **廃止/版動カレンダーを「予告日」でなく「実点火日」で再登録**：LIFF v2.31.1 の棚（1411行）を「2026-10-07予告」→「**2026-09-30実点火・セキュリティ修正・v2.20.0〜2.31.0一括deprecated・CDN edge自動更新**」に更新。教訓＝**外部changelogアンカーは“予告”を仮置きしつつ、当日に一次で実点火を再確認して上書きする**（予告日・予告内容の両方が動きうる）。
  2. **版境界の分布シフトを負のテストで“計測バグ”に自動分類させない**：LIFF版更新日を跨いだ source/utm 構成比・unknown率の段差を、施策効果でも計測バグでもなく**「外部SDK版動由来」**に分類する回帰（P28本体の検知器の適用）。
  3. **edge自動更新前提の版タグ記録**：本番のLIFF読み込み経路（edge/固定/npm）と実効版を来訪ログにスタンプし、「いつ通り方が変わったか」を事後に辿れるようにする（優先度中）。
  4. **クエリ欠落/変形の正直ラベリング**：crafted query対策でクエリが無害化/削除された結果 `lt_src`/`utm` が欠けても、推測で「不明/直接」に溶かさず**件数を可視化**（P20 (other)畳み込み・第23/70の“辿れない分は正直に不明”と同型）。
- **検証方法**：実機/ユニットE2E（メイン領分・1スタジオ目本番化時。P7〜P28の境界テスト群で）。①クエリ付きLIFF URL（UTM＋lt_src）を **v2.31.0とv2.31.1で再生**し、外部ブラウザ着地時の `entry_query`/`utm`/`lt_src` 入力が**版境界で段差を作るか／作るなら“外部版動由来”として検知バケツに出るか（負のテスト＝段差を施策効果/計測バグに誤読しない）** ②crafted query（細工クエリ）を送っても**受け口が落ちず（400連発せず）・実測CVR分母/因果入力に混ざらないか** ③正規の同一オリジンPOSTが従来どおり200で通る後方互換 ④LINE内WKWebView常用（外部ブラウザに落ちない）導線は挙動不変か ⑤版タグ記録がテナント越境RLS・同意ゲートと矛盾しないか。P0離脱二段・P1単調増加マージ・P2 bot隔離・P20 allowlist・P28分布シフトとの二重処理でも冪等。
- **優先度**：**中〜高**（現物は入力を防御的に取り込むが、**主戦場SDKの版が本日CDNで自動更新済み＝“操作なしでドリフト既発”**の構造リスクが実点火した）。**新種P番号なし＝P28への追加観点（第44回P28以来31回連続 45-75）。コードは触っていない。採否・優先度・実装・QAはDaiya／メイン領分。**
- **⚠️見廻り(lp-mimawari)へ申し送り**：**LINE MINI App Policy が 2026-10-14 に改定（2026-09-14告知）**＝規約/ポリシー変更＝法規制寄り＝見廻りの領分。

### 【P28 追加観点・第77回巡回（2026-10-02）／ビート1・答え合わせ主導＝LIFF 10/7変更の“中身”判明＝射程を「外部ブラウザのみ（第75回）」から「主戦場＝LINEアプリ内（LIFFブラウザ）」へ更新】新種P番号なし
- **現象（P28の射程更新・第75回の“不明”を解消）**：第75回は9/30の **LIFF v2.31.1＝セキュリティ修正＝「外部ブラウザで開かれた時」の crafted query 対策** を実点火として記録し、**主戦場（LINE内＝LIFFブラウザ＝WKWebView）常用分への影響は「不明＝膨らませない」**と明記して保留した。今回その保留が解けた＝**予告されていた「2026-10-07のクエリ『?』処理変更」は、外部ブラウザではなく“LIFFブラウザ（＝アプリ内＝主戦場）で開かれた時”の挙動変更**と判明。中身＝(a)**LIFF URLのクエリパラメータ値を「二次リダイレクトURL（secondary redirect URL）」へ復元する**／(b)**クエリパラメータ値の中の「?」を、これまでのように「&」へ置換しなくなる**。**適用条件＝「LIFFブラウザで開いた時」のみ変わり、「外部ブラウザで開いた時」は不変**＝第75回の9/30修正（外部ブラウザ）とは**別の層・逆の射程**。
- **Lokuへの効き（現物）**：`app.mjs` の着地URLクエリ取込（第75回記録＝402-425行＝`entry_query`/`utm`/`lt_src`）と `sourceLabel`（244-253行・245行utm最優先）は、**主戦場LINE内で開かれたLIFF URLのクエリ文字列を一次入力**にしている。10/7を境に**LIFFブラウザが「?」の通し方（&置換の有無）と二次リダイレクトへのクエリ復元を変える**＝同じ導線でも**版境界の前後で `entry_query` の見え方／`utm`・`lt_src` の抽出結果が段差を作りうる**。第75回の射程（外部ブラウザ着地導線）に、**今回は主戦場のアプリ内導線が正直に加わる**。
- **⚠️版番号は未確定（数字を作らない）**：検索インデックス2パスのうち一方は「v2.31.2 以降で変わる」、他方は「v2.31.1 で」と**食い違い**。9/30の v2.31.1 はセキュリティ修正（外部）で確定ゆえ、10/7のLIFFブラウザ側変更は**別リリース（v2.31.2 が有力）**と読めるが、**一次ドメイン（developers.line.biz）はegress遮断・GitHubミラーraw markdownは当該記述が未反映（stale）で裏取り不達**＝**版番号は未確定のまま“実点火日=2026-10-07・適用=LIFFブラウザ・中身=「?」非&置換＋二次リダイレクト復元”だけを確定事実として記録**（第75回獲得「予告は仮置き→実点火で上書き」「一次もミラーも塞がれた時は検索2パス一致＋既裏取り整合で“中身”を本文採用／数字＝版番号は確定できるまで作らない」を適用）。
- **対策案（既存P28の3本の射程内・コードは触っていない・採否/実装/QA/しきい値はDaiya/メイン領分）**：
  1. **1411行/1319行の棚を「射程＝外部ブラウザ」から「射程＝LIFFブラウザ（主戦場）＋外部ブラウザの2系統」へ更新**し、**10/7を主戦場側の実点火日として再登録**（版番号は「v2.31.2有力・未確定」と注記）。
  2. **10/7の版境界を跨いだ `entry_query`/`utm`/`lt_src` の抽出段差を「外部SDK版動由来」に自動分類する負のテスト**（P28本体検知器の適用・主戦場アプリ内導線に拡張）＝施策効果でも計測バグでも“直接/不明”への溶かしでもなく、版動由来と注記。
  3. **実効LIFF版タグの来訪スタンプ**（第75回対策3の継続）を**主戦場アプリ内導線でも必須化**＝「いつ主戦場のクエリの通り方が変わったか」を事後に辿れるように。
- **検証方法**：実機/ユニットE2E（メイン領分・1スタジオ目本番化時・P7〜P28境界群）。①クエリ付きLIFF URL（UTM＋lt_src＋値に「?」を含む細工済み）を**LIFFブラウザ（アプリ内）で v2.31.0 と v2.31.1/2.31.2 相当で再生**し、二次リダイレクト後の `entry_query`/`utm`/`lt_src` 入力が**版境界で段差を作るか／作るなら“外部版動由来”検知バケツに出るか（負のテスト）** ②「?」を含むクエリ値が「&」非置換になった結果 `utm` が**複数パラメータに割れて誤抽出されないか**（入れ子URL問題の回帰） ③外部ブラウザ着地導線（第75回E2E）は**今回の変更対象外ゆえ不変**を確認（2系統の射程分離） ④P20 (other)畳み込み・P28分布シフトと二重処理でも冪等。
- **優先度**：**中〜高**（第75回より射程が主戦場アプリ内へ広がった＝主戦場の流入元ラベル入力が版境界で動きうる構造リスク。ただし現物は入力を防御的に取り込む側ゆえ“据え置き免疫＋版動答え合わせ待ち受け”が芯）。**新種P番号なし＝P28への追加観点（第44回P28以来32回連続 45-77）。コードは触っていない。採否・優先度・実装・QAはDaiya／メイン領分。**
- **根拠URL（S/A）**：
  - LINE Developers「LIFF Release notes」（S一次・egress遮断→検索インデックス2パス一致で“中身”本文採用） https://developers.line.biz/en/docs/liff/release-notes/
  - GitHubミラー raw（当セッションでは10/7記述未反映＝stale確認のため記録） https://raw.githubusercontent.com/line/line-developers-docs-source/main/docs/en/docs/liff/release-notes/index.html.md
- **⚠️番人(qa-auditor)へ申し送り**：10/7の版境界を跨いだ主戦場アプリ内導線の `entry_query`/`utm`/`lt_src` 段差を「外部SDK版動由来」に分類する回帰＋「?」非&置換による utm 誤割れの入れ子URL回帰を境界テスト群へ。

## 【2026-10-03・第78回巡回＝ビート2「計測・分析技術と競合の動き」＝OSS計測の堅牢化テク＝P2への追加観点 第6弾（新種P番号なし）】Plausible公開の「bot/スパム除外=4層モデル」を参照枠として明文化＝現物は「第1層UA（BOT_UA_RE）＋第4層挙動（suspect_bot）の二段構え」＝公開受け口特有の第2層（スパム参照元）・第3層（DC-IP帯）を同一オリジン設計ゆえ安全に省いた版（目付還流・コード無変更）

**前提**：以下は**新規P番号を起こさない**＝第44回P28以来**新種なしを継続（45〜78）**。第6回で起こした **P2（bot/自動化アクセスを計測から隔離し、黙殺せず件数を可視化する＝bot-report）** への**追加観点 第6弾**。既存のP2追加観点＝第2弾（第22回・挙動層suspect_botが最後の砦）／第4弾（第63回 `navigator.webdriver`＝WebDriver運転は札が立つ・第70回 JS非実行crawlerは collect に来ない＝分母に構造免疫だがbot-reportは「JS実行suspectの割合」限定）／第5弾（第74回・将来IP帯遮断を足す“なら”Apple iCloud Private Relay出口IPを白リスト化）とは**重複しない**＝本弾は「それら点在する観測を“業界の4層モデル”という1枚の参照枠に束ね、Lokuが第2層・第3層を**持たないのが設計である根拠**を同一オリジン性から明文化する」facet。**追記前に本ファイル全読＝P0〜P29＋P35（P4/P24/P25欠番）をgrep**し、第22/63/70/74のP2言及と非重複を確認。**コードは触っていない。** 採否・優先度・実装・QA・しきい値はDaiya／メイン領分。

### 【P2 への追加観点 第6弾（新種ではない）】bot除外の業界定石=4層（UA／スパム参照元ドメイン／データセンターIP帯／挙動パターン）。現物は第1層＋第4層の二段構えで、第2・第3層は「外から叩ける公開受け口」特有＝同一オリジンのクライアントビーコンには刺さる経路が無く、安全に省ける

- **現象（A・ベンダ一次ドキュメント／egress遮断→検索2パス＋Plausible公式X/LinkedIn/比較記事で独立に裏取れた範囲のみ採用）**：
  - OSSアクセス解析 Plausible が「Bot and spam traffic filtering」で、人間でないアクセスを弾く仕組みを**4層**で明文化：
    1. **User-Agent（名乗り）フィルタ**＝自己申告のUA文字列で既知bot/crawlerを弾く。
    2. **スパム参照元（referrer spam）ドメイン名簿**＝既知の“偽の紹介元”ドメインを弾く。
    3. **データセンターIP帯**＝bot常用のクラウドIP**約3.2万レンジ**を弾く。
    4. **トラフィック・パターン検知**＝独自アルゴリズムで“人間らしくない動き”を弾く。
  - Plausibleは「**静的名簿“だけ”に頼らず、新手の自動化が出るたびに検知を更新する**」と明言。公表値＝「**月あたり約40億件のbot来訪を除外**」「**2023年2月以降 約14億件の偽PVを遮断**」「さらにJSを実行しない分はそもそも計測に来ない」。※いずれも**Plausible自身の公表値＝“彼らの主張”として引用**し、Lokuの実測/効果には使わない（鉄則＝主張を代作しない）。
  - 業界構造の補助線（A）＝**自己ホスト（self-host）版は検知が弱くなる**＝第2層・第3層は「本家が集めて毎日維持する名簿」に依存し、自前運用では名簿更新が止まりやすい（＝名簿依存の層は“維持前提”でしか効かない）。GA4は3種のbotシナリオを**すべて正規トラフィックとして記録**（Plausible検証記事）＝「黙殺する側（GA4）」と「件数を可視化する側（Loku＝bot-report）」の対比。
- **なぜP2の追加観点で新種でないか**：bot/自動化アクセスの隔離はP2の定義そのもの。新機構ではなく、**第22/63/70/74で点在していたP2観測を“4層モデル”という参照枠に束ね、第2・第3層を持たない設計根拠を明文化する運用整理**＝P2の射程更新。
- **現物との突き合わせ（現物読み・`app.mjs` grep・過剰批判はしない）**：
  - **第1層＝UA名乗り**：`BOT_UA_RE`（19行＝`bot|crawler|spider|scrapy|headlesschrome|puppeteer|playwright|phantomjs|python-requests|selenium` ＋ `curl/`・`wget/`）。385行で入口除外し、**黙って消さず `store.bot_excluded` に記録**（61行）→ `GET /api/attn/bot-report`（917行〜）で**可視化**（除外件数・直近10件・suspect件数）。GA4の黙殺と対照的＝“店主への信頼担保”。19行コメントが既に「**ヘッドレス偽装はUAで捕まらない＝SDK側の挙動フラグ(suspect_bot)との二段構え**」と明記済（当たり）。
  - **第4層＝挙動パターン**：`suspect_bot`（SDK側が立てるフラグ）。262行＝`sess.suspect_bot` なら `countable()` が `false`／397行＝collectで受領しセッションに固定／449行＝タグ発火させず**配信対象から隔離**し因果の入力（causal.mjs分母）も汚さない。＝**滞在0・スクロール0の“人間らしくない動き”を受け止める最後の砦**。
  - **第2層（スパム参照元）・第3層（DC-IP帯）＝持たない＝これは設計**：GA4/Plausibleは**外から誰でも叩ける公開の受け口**（GAのMeasurement Protocol等）を持つため、偽装受信を第2・第3層で弾く必要がある。Lokuの `collect` は**同一オリジンで“ページが実際に開いた時だけ鳴る”クライアントビーコン**＝外から偽の参照元/IPを注入する経路がそもそも無い（ゴーストスパムが構造的に成立しない＝origins 77件目で裏書き）。ゆえに**第2・第3層を持たないのは穴ではなく、公開受け口を持たない設計の当然の帰結**。
  - **残る点検点**：(a) 第1層の**UA名簿は時間で古びる**＝JSを実行する偽装bot（ヘッドレス/エージェント型ブラウザ）は第1層をすり抜け、**第4層だけが受け止める**＝第4層を弱めると来訪数・予約分母・因果入力にbotが混ざり“実客の数”が水増し。(b) `sourceLabel`（244-250行）は `referrer.hostname` を流入元のフォールバックにする（249行）＝**将来うっかり“外から叩ける公開受け口”を足すと、偽の参照元（ゴーストスパム）が流入元ラベルを汚す**経路が開く＝同一オリジン維持が第2層の代わりの守り。
- **根拠URL（A／egress遮断→検索2パス＋独立複数一致で採用）**：
  - Plausible「Bot and spam traffic filtering」 https://plausible.io/docs/bot-traffic-filtering
  - Plausible「Google Analytics counts bots as real traffic」（GA4との対比検証） https://plausible.io/blog/testing-bot-traffic-filtering-google-analytics
  - Plausible公式X（UA/DC-IP/パターンの層説明・14億件） https://x.com/PlausibleHQ/status/1816447266208485510
  - 現物：`loku-tuning-plugin/app.mjs`（19/61/262/385/397/449/249/917行・grep確認）
- **対策案（現物免疫寄り・番犬型／採否・実装・QA・しきい値はDaiya／メイン領分）**：
  1. **第4層（挙動）を“最後の砦”として明文化し弱体化させない回帰**：`suspect_bot` の countable/タグ隔離/因果除外（262/449行）を落とすと、UA名簿をすり抜けたJS実行偽装botが分母に混ざる＝この三点の隔離を赤にするユニット/E2E（優先度 高）。
  2. **同一オリジン `collect` の維持を設計規律として明文化**：外から叩ける公開サーバ受け口を足す“なら”、第2層（スパム参照元ドメイン名簿）＋第3層（DC-IP帯）が必須化し、かつ `referrer.hostname` フォールバック（249行）を**無認証のまま流入元に採用しない**（Sec-Fetch等の真正性ゲート＝P26と同群）。足さない限りは**born免疫**（優先度 中・設計レビュー観点）。
  3. **bot-report の表記規律（第70回の継続）**：可視化する除外数は「**UAで入口除外した数（bot_excluded）**」と「**JS実行suspectの挙動フラグ数（suspect_bot）**」を分けて表示＝「全bot数」と誤読させない（JS非実行botは来ないので数えられない＝第70回 P2第4弾の一線を本参照枠でも維持）。
- **検証方法**：実機/ユニットE2E（メイン領分・1スタジオ目本番化時。P2境界テスト群で）。①`suspect_bot=true` セッションが countable=false・タグ非発火・因果分母非算入の三点を満たす負のテスト ②既知bot UA（Googlebot/HeadlessChrome/curl）が385行で除外され bot_excluded に可視化される後方互換 ③UA名簿に無いがJSを実行する偽装bot（滞在0/スクロール0）が第4層で suspect に落ちる ④正規の同一オリジンPOSTが従来どおり200で通る ⑤`referrer.hostname` フォールバックが偽参照元で汚れないこと（公開受け口を足さない限り経路なしを確認）。P0離脱二段・P20 allowlist・P28分布シフトと二重処理でも冪等。
- **優先度**：**中**（現物は第1層＋第4層の二段構えで既に堅く、第2・第3層の不在は同一オリジン設計ゆえborn免疫。実務上の要は「第4層を弱めない」番犬と「公開受け口を足す時の前方ガード」）。**新種P番号なし＝P2への追加観点 第6弾（第44回P28以来 新種なし継続 45〜78）。コードは触っていない。採否・優先度・実装・QAはDaiya／メイン領分。**

---

## 【P11 追加観点（第80回・2026-10-10）＝決断面は“移動”だけでなく“廃止”もされる＝LINE VOOM 9/30 日本終了が日付つき実例】
**新種P番号ではない＝P11（決断面surface＝Where）への追加観点。第44回P28以来の「新種なし」継続（45〜80）。コードは触っていない。採否・優先度・実装・QAはDaiya／メイン領分。**

- **現象**：P11は「決断がどの“面”で着地したか（Where）」を booking に粗タグで持たせる種。その射程は従来「面の<b>移動</b>（GBPがチャット/電話を畳む・LINEがリッチメニュー/ミニアプリへ・Instagramがbio→DM/予約）」を前提にしていた。今回、決断面が<b>日付を区切って“廃止”される</b>第3の様態を確認＝**LINE VOOM が 2026-09-30 11時（日本）で終了**（LY Corp公式・告知2026-07-15）。公式アカウント側も「VOOMに投稿」機能=8月下旬廃止／分析タブVOOMメニュー=9/16削除／VOOM広告配信=終了、と段階撤去済。面は「ショッピング」タブへ置換。
  - 例えると：商店街の掲示板コーナー（VOOM）が丸ごと撤去され、同じ一等地に新しい売り場（ショッピング）が建った。昨日まで配っていたチラシの投函口が、ある日消える。
- **根拠URL（S/A）**：
  - LY Corp（LINEヤフー）公式ニュース（S一次）：https://www.lycbiz.com/jp/news/line-official-account/20260715/ （VOOM 9/30終了・OA機能段階撤去の日程）
  - 背景の二次（B→traced）：Impress Watch https://www.watch.impress.co.jp/docs/news/2125447.html （9/30 11時・2025/9来の「VOOMタブ→ショッピングタブ」方針・ショッピングタブ2026/9正式リリース）
- **loku-attn.js / app.mjs への対策案（P11の拡張・新フィールドは起こさない）**：
  - P11で booking に持たせる「決断面（surface）タグ」に、面の**状態（active / retired=廃止）と廃止日**を注記レイヤーとして併記できる設計にしておく（値ではなく分類注記）。将来ある店が VOOM 相当の面を接点に使っていた場合、9/30以降その面の数字が0になるのを、**「流入ゼロ（＝施策が効かなくなった）」でなく「面の消滅（＝プラットフォームが畳んだ）」と区別**して店主に示せるようにする。
  - これは P11 の priority 記述「面ブラインドのままだと『決断が減った』と『決断面が移った』を店主が区別できない」に、**第3の様態＝『決断面が廃止された』と日付アンカー（9/30）**を足すもの。P13（Where×Who＝ジャーニー）とも二重計上しない（P13は“順路の線”、本件は“面の生死の注記”）。
- **検証方法**：実機/ユニット（メイン領分・1スタジオ目本番化時。P11/P13の面境界テスト群で）。①surface=retired（廃止日付き）の面に紐づく期間の数字が、ダッシュボード上で「流入ゼロ」でなく「面の消滅」として区別表示されること ②現1スタジオ目（YUKIさん・ピラティス）はVOOMを接点に使っていない前提ゆえ、retired注記が既存の active 面集計を汚さない（冪等）後方互換。
- **優先度**：**中**（Loku定義「面がどこに移っても測る」の裏側＝“面が畳まれる”への備え。現1スタジオ目は実害限定ゆえ今は設計メモ＋物見/見廻り申し送り止まり。日付アンカー＝2026-09-30を記録に残すのが本追記の主眼）。**判断はDaiya。**

## 追加の種（2026-10-11・目付第81回巡回からの還流）

**前提**：以下は**新規P番号を起こさない**。既存の **P0（離脱二段フラッシュ）・P19（sendBeacon返り値チェック＋fetch keepaliveフォールバック）・P24（同一オリジン＝広告ブロッカー免疫）・P26（受け口の来歴検証 Sec-Fetch-Site/Origin）** への**追加観点（前方ガード）**。鉄則どおり答え合わせ主導が4回続いた反動でビート1（計測精度の敵）を探索主役に戻し、離脱送信の“沈黙ドロップ”の未踏サブを掘った副産物として記録する。**実装照合表（P0-P3済）・P19・P24・P26 とは重複しない「送信側ブラウザの関所（CSP connect-src）」という新切り口**。コードは触っていない。

### 【P0／P19／P24／P26 への追加観点・第81回巡回（2026-10-11）／CSP `connect-src` が離脱送信(sendBeacon)を“沈黙で”止めうる＝P19の返り値フォールバックでも救えない第3の沈黙ドロップ経路】新種P番号なし

- **現象（機構＝MDN一次・S）**：CSP（Content-Security-Policy＝そのページ自身がHTTPヘッダ/metaで宣言する「読み込み元・送信先の許可一覧」。例えると：店が玄関に貼る“出入り許可リストの掲示”）の **`connect-src` ディレクティブは `fetch()`／XMLHttpRequest／WebSocket／EventSource／`Navigator.sendBeacon()` を一括で統制**する（MDN明記）。送り先オリジンが許可一覧に無ければブラウザはその接続を**拒否**する。`connect-src` が未指定なら `default-src` にフォールバックする（＝`default-src` だけ厳しく書いても sendBeacon は巻き添えで止まる）。
- **“沈黙”の正体（実装者レポ＝A）**：スクリプト自体は別 host から正常に読めてしまうので、**ページ読み込み時は平穏に見え、イベントを送る段になって初めて一件ずつ静かに拒否**される（metricswave の典型例＝「script loads, page looks calm, then every event is silently refused」）。ブラウザのコンソールには CSP 違反メッセージ（どのディレクティブが止めたか）が出るが、**JS側は例外を受け取らない**。
- **リダイレクトの罠（実装者レポ＝A）**：CSP は**最終的にリダイレクトした先のURLにも再適用**される（yblebon/ufc PR#4＝allowlist 済み host が別 host へ転送すると、そこで再び止まる）。＝受け口は**同一オリジンで・転送を挟まない**のが唯一安全。
- **根拠URL**：
  - MDN `CSP: connect-src`（S・一次）: https://developer.mozilla.org/docs/Web/HTTP/Headers/Content-Security-Policy/connect-src
  - MDN `Navigator.sendBeacon()`（S・一次／「載らないと false を返す（例外でなく）」）: https://developer.mozilla.org/docs/Web/API/Navigator/sendBeacon
  - metricswave「Content Security Policy for Your Analytics Script」（A・実装者）: https://metricswave.com/blog/content-security-policy-for-analytics-scripts
  - yblebon/ufc PR#4（CSP は最終リダイレクト先に再適用・A）: https://github.com/yblebon/ufc/pull/4
- **Loku現物との突合（確認＝2026-10-11）**：
  - 本番送り先は `FLUSH_ENDPOINT='/api/attn/collect'`（**相対・同一オリジン**／index.html 463-464行）＝CSP的には最善姿勢で、店主LPの `connect-src` に **`'self'`** が入っていれば離脱はがきは通る。これは P24（同一オリジン＝広告ブロッカー免疫）の“同一オリジンの配当”が**CSPにも効く**ことを意味する。
  - 離脱送信は `try{navigator.sendBeacon(FLUSH_ENDPOINT,…)}catch(e){}`（index.html 473行）で**例外は握りつぶすが返り値(false)を見ていない**。**CSPブロックは例外でなく `false` を返す**ので、この `catch` は素通り＝現状は完全に沈黙で落ちる。
  - **⚠️最重要の非重複メモ**：P19（返り値 false → `fetch(keepalive)` フォールバック）は「満杯/64KiB超/キュー溢れ」の false を救う設計だが、**CSPブロックの false は救えない**。sendBeacon も fetch も**同じ `connect-src` の関所を通る**ため、CSP がその送り先を許可していなければ**両方とも同じ理由で止まる**＝CSPブロックは P19 の守備範囲“外”の**別クラスの失敗**。P19 実装時は「満杯 false」と「CSP false」を**区別してログ**し、CSP false はコード側で救えない旨（＝設置時の設定問題）を実装照合メモに残すのが要。
  - **向きの非重複（関所は2方向）**：CSP `connect-src` は「はがきが玄関を**出てよいか**（送信側ブラウザの許可）」、**P26 の `Sec-Fetch-Site`／`Origin` 検証**は「はがきが**正しい玄関から来たか**（受信側サーバの来歴検証）」＝**向きが逆で補完関係**。P26 を足しても CSP の送信許可は別問題として残る（逆も同じ）。
- **対策案（現物免疫寄り・前方ガード／採否・実装・QA・しきい値はDaiya／メイン領分）**：
  1. **同一オリジン相対パスの維持を“CSP最善姿勢”として明文化**：`/api/attn/collect`（および booking/merge）を**同一オリジン・無リダイレクト**に保つ限り、店主LPが `connect-src 'self'`（または `default-src 'self'`）さえ持っていれば通る。別 host の収集エンドポイントへ移す“なら”、全店主LPの CSP に明示追加が必要になり沈黙ドロップ面が一気に広がる＝同一オリジン設計の配当を手放さない番犬（優先度 中・設計レビュー観点）。
  2. **オンボーディング時チェック（前方ガード）**：1スタジオ目本番化（店主LPへ loku-attn.js 設置）時に、**店主LPが CSP を貼っているか・`connect-src`（無ければ `default-src`）に Loku collect オリジンが含まれるか**を確認。CMS/セキュリティプラグイン由来の厳しめ CSP が `'self'` を書き忘れていると、**同一オリジンですら離脱はがきが沈黙で落ちる**。
  3. **診断の明文化**：離脱送信が落ちた疑いがある時は**ブラウザのコンソールの CSP 違反メッセージ**（止めたディレクティブ名が出る）を一次証拠にする。「設置したのに数字が薄い／一部端末だけ妙に少ない」は CSP ブロックの典型徴候。
- **検証方法**：実機/ユニットE2E（番人/メイン領分・1スタジオ目本番化時。P0離脱二段・P19返り値・P26来歴検証の境界テスト群で）。①店主LPに `connect-src 'self'` を含むCSPを置き、同一オリジン `/api/attn/collect` への離脱 sendBeacon が通る後方互換 ②`connect-src` から `'self'` を外した**負のテスト**で、離脱はがきが沈黙ドロップし（例外は飛ばない）・コンソールに CSP 違反が出ることを確認 ③P19 実装時、CSP ブロックの false 時に `fetch(keepalive)` フォールバックも**同じ理由で失敗**することを確認し、満杯 false（フォールバックが効く）と区別してログ ④受け口が同一オリジン相対のまま・リダイレクトを挟まないことの回帰（挟むと CSP が最終URLに再適用）。P0離脱二段・P1冪等マージと二重処理でも巻き戻らないこと。
- **優先度**：**中**（現物は同一オリジン相対パス設計ゆえ多くの店主LPで免疫。実務上の要は「同一オリジン・無リダイレクトの維持」と「厳しめCSPを貼る店主LPのオンボーディング時チェック」＝設置時の設定問題として前方で潰す）。**新種P番号なし＝P0/P19/P24/P26 への追加観点（第44回P28以来 新種なし継続 45〜81）。コードは触っていない。採否・優先度・実装・QAはDaiya／メイン領分。**

## 追加観点（2026-10-13・目付第83回巡回からの還流）＝ビート2「計測・分析技術」＝ブラウザが「ソフトナビゲーション（SPAの擬似ページ遷移）」を検知する新API（Chrome 実験中）＝自動ページビュー計測の弱点をブラウザ側から正す動き＝Lokuは単一文書LP＋UTM明示でborn免疫・唯一の穴「店主LPのSPA化」への前ガード＝P7/P8/P15への追加観点・新種P番号なし（コード無変更）

**前提**：以下は**新規P番号を起こさない**。ビート2の未踏サブ＝「ソフトナビゲーション（soft navigation＝同じHTML文書のまま URL と表示内容だけが切り替わる擬似ページ遷移＝SPAの肝）を**ブラウザ自身が検知する新API**（WICG仕様・Chrome origin trial）」を拾い、既存の **P7（bfcache/復帰の新ビュー計上・pageshow/persisted）／P8（先読み prerender 活性化までの初期化遅延）／P15（来訪エピソード＝visit_count を人単位で数える）** への**追加観点（将来ガード）**に留める。実装照合表（P0-P3済）・**第56回 pageswap/pagereveal（＝クロスドキュメント＝別HTML文書“をまたぐ”遷移の合図／P0/P7/P8）**・**第65回 autocapture（＝SPAでPV/UTM取りこぼし→Lokuは明示設計で免疫）**・第61回 bfキャッシュ適格性（P7/P0）とは**重複させない**。**追記前に本ファイル全読（P0〜P29＋P35 grep＋通読）**し、`soft nav`/`SPA`/`pushState`/`history`/`popstate`/`single-page`/`router` が既存種の主題に無いこと（第56は “クロスドキュメント＝別文書への遷移”＝ハード遷移側／第65は “収集アーキテクチャ autocapture vs 明示” の軸／第6回P7補遺で Plausible PR#5082 の SPA 重複防止ガードが bfcache を握り潰したバグに触れるのみ）を確認＝**今回は「同一文書内 same-document のソフトナビを“1遷移”として扱う新機構」という未接触の facet**。**コードは触っていない。** 採否・優先度・実装・QAはDaiya／メイン領分。

### 【P7／P8／P15 への追加観点・第83回巡回（2026-10-13）／ブラウザのソフトナビゲーション検知API＝自動PV計測の弱点をブラウザ側から正す＝Lokuは単一文書LP＋UTM明示でborn免疫・唯一の穴は店主LPのSPA化】新種P番号なし

- **現象（機構＝WICG標準化一次 S→traced・複数独立二次が3条件で一致）**：ソフトナビゲーション(soft navigation)＝**ページを本当に再読み込みせず（文書は同じまま）URLと表示内容だけが切り替わる擬似的なページ移動**（SPA＝Single Page App の中核挙動）。従来、計測スクリプトもブラウザの Performance API も**フレームワーク（React/Vue等）が起こすこの遷移を「新しいページ」と認識できず**、速度指標(LCP/INP/CLS)やページビューが**最初のハード読み込みに累積**していた（例えると：デパートの入口カウンターだけが人数を数え、客が各階へ移動しても来店記録は全員「1階入口」のまま）。これを**ブラウザ側の共通信号で正す**のが Soft Navigations Detection API。
  - **検知ヒューリスティック＝3条件そろって初めて1遷移**：(ⅰ)ユーザー操作(クリック等)→(ⅱ)DOM変更＋描画(paint)→(ⅲ)`history` によるURL更新。**操作なしのURL変更だけ（絞り込み・タブ・並べ替え・モーダル）は数えない**。設計は**精度優先（precision over recall）＝見逃し側に倒す**（誤検知より取りこぼしを許容）。検知エントリは**専用のナビゲーション識別子**を持ち、URLが変わった後でも計測値を正しいルートへ結び直せる。
  - **PostHog（計測OSS）の2026対応（A・集約リリース情報）**：この Chrome 実験APIを土台に、**SPAの速度指標が“最初の読み込み”に積み上がって膨らむ問題への修正**（ルート切替ごとに計測窓をリセット・UTM等をフラグ付きイベントに保持）を提供（既定オフ）。版番号(1.411.0前後)・日付は集約値ゆえA止まり。
- **鮮度の正直メモ（数字を作らない）**：Chrome のバージョン表記は**二次で食い違う**（「Chrome 139 初登場」説と「最終 origin trial は Chrome 147〜149」説の両方）＝**どちらも Chrome 公式リリースノートで未確認（当環境は developer.chrome.com が egress 遮断＝DNS不達・MDNも同様）**。本追記は**機構（3条件・ナビゲーション識別子・精度優先）**のみ採用し、**版番号は確定扱いにしない**。安定版化「2026年後半見込み」も未確認。
- **根拠URL（S/A）**：
  - WICG「Soft Navigations」仕様リポジトリ（S・標準化一次／3条件ヒューリスティック・精度優先）: https://github.com/WICG/soft-navigations
  - developer.chrome.com「Soft Navigations origin trial」（S一次・当環境 egress 遮断＝DNS不達ゆえ直踏み不可・二次でtrace）
  - SALT.agency「Why the Soft Navigations API Enables Better SPA Core Web Vitals Auditing」（A→traced・interaction+DOM+history の3条件・navigation id で LCP/INP/CLS を再帰属）: https://salt.agency/blog/why-the-soft-navigations-api-enables-better-spa-core-web-vitals-auditing/
  - Coralogix「Soft navigations: The future of seamless browsing」（A→traced）: https://coralogix.com/blog/soft-navigations-the-future-of-seamless-browsing/
  - uxify「New Soft Navigations origin trial」（B→traced・Chrome 147–149 説）: https://uxify.com/blog/post/new-soft-navigations-origin-trial
  - PostHog posthog-js リリース（A・集約 newreleases.io/releases.sh＝「spa web vitals … soft navigation option / utm params preserved on flagged events」）
- **Loku現物との突合（確認＝2026-10-13・過小評価も過剰評価もしない）**：
  - 主戦場LPは**1枚の静的HTML文書**（index.html・クライアントルータ無し・`history.pushState`/`popstate` の使用0件＝grep確認）＝**そもそもソフトナビが発火しない土俵**。
  - 滞在計測は**自動ページビューでなく「箱ごとの滞在・視線」を実クロック(dt)で積む**（index.html 342行 tick / 343行 dt）＝auto-pageview非依存。
  - 流入元は `sourceLabel()`（app.mjs 244-246行）で **`sess.utm?.source || sess.entry_source` ＝UTM最優先の“明示ラベル”**（auto-pageviewからの推論でない）。entry_query/entry_pos/entry_health もセッション単位で明示捕捉（app.mjs 105/118-119行）。
  - ＝**「ソフトナビで自動PVが膨らむ／UTMが読込タイミングに依存して direct/unknown に化ける」という今回の病気に Loku は構造的に免疫（第65回 autocapture の結論を2026新機構 Soft Navigations API で再確認＝“機構が正しいがゆえの免疫”の系列）**。
- **唯一の穴＝対策案（前方ガード・コード無変更・将来SPA化時のレビュー観点／採否・実装・QAはDaiya／メイン領分）**：**店主LPが将来SPA（1ページ内でルーティングする作り）だった場合のみ**、loku-attn.js の「LPは1文書＝anon_id と流入を**初期化時に1回だけ読む**」前提(index.html 460行 `var anonId=getAnonId()`／流入の初回読み)が、ソフトナビで静かにズレうる。前ガードとして——
  1. **来訪エピソード(P15)の跨ぎ無害化**：ソフトナビで loku-attn.js が再初期化されない前提下で、**1回の来訪中にルートを跨いでも「別の来訪(visit_count+1)」にしない**こと（P15の30分無操作ギャップ閾値＝第19回追加観点はそのまま。ソフトナビはギャップでないので新エピソードを立てない）。
  2. **流入/anon_idの初回固定の整合**：初期化1回読み(index.html 460行)が**ソフトナビ後のURL変化で上書きされない**こと（＝初回UTMを保持＝app.mjsの先着帰属 399-411行＝第42回event-time追加観点と同じ“先着＝先起き”の器）。
  3. **自前の仮想PV二重計上の禁止**：将来「ソフトナビを自前で監視して仮想PVを撃つ」設計に寄る“なら”、第6回P7補遺で記録した **Plausible PR#5082 型のバグ（SPA重複防止ガードが bfcache 復帰まで握り潰す）**を踏まないよう、SPA判定(ソフトナビ)とbfcache復帰(P7 pageshow/persisted)を**切り分ける**こと。ブラウザの検知エントリ(navigation id)が使えるなら自前推定でなくそれに合わせる。
- **検証方法**：SPA化した負のシナリオで（番人/メイン領分・1スタジオ目本番化時・P7/P8/P15境界テスト群で）、①1来訪中のルート跨ぎが P15 来訪回を水増ししない ②流入ラベルがソフトナビ後も初回UTMを保持する（先着帰属を貼り替えない）③box計測がルート切替で巻き戻らない（P1 maxマージ）④自前仮想PVを足す場合は bfcache復帰(P7)を握り潰さない（Plausible PR#5082 型の負のテスト）。現状の単一文書LPでは①〜④いずれも発生せず（免疫）を後方互換として確認。
- **優先度**：**低（将来ガード）**。現状の単一文書LPではソフトナビ不発火ゆえ実害なし＝今は設計メモ＋番人への「LPがSPAか単一文書かの確認」申し送り止まり。**新種P番号なし＝P7/P8/P15 への追加観点（第44回P28以来 新種なし継続 45〜83）。コードは触っていない。** 起源（origins.md #83 記録済）＝なぜソフトナビ検知APIが生まれたか＝#56 pageswap/pagereveal（クロスドキュメント＝別文書をまたぐ遷移）の“同一文書版”の対。**判断はDaiya。**


---

## 追加観点（2026-10-15・目付第85回巡回からの還流）＝Safari 26.2 CHIPS復活＝クロスサイト状態がCHIPS一本へ収束・Lokuはborn免疫（P3/P5/P24・第41 TCP・第54 Privacy Sandbox の追加観点・新種P番号なし・コード無変更）

**前提**：以下は**新規P番号を起こさない**。既存の P3（anon_id 7日揮発前提・ITP）・P5（クリックID非依存reach-path/同一オリジン）・P24（同一オリジン=広告ブロッカー免疫）、および第41回（Firefox状態分割TCP＝一人称localStorageは分割対象外）・第54回（Privacy Sandbox撤退＝存続はCHIPS/FedCMのみ）の**追加観点＝将来ガードの束ね直し**。実装照合表（P0-P3済）・P5・P6-P29・P35 とは重複させない。コードは触っていない（採否と実装はDaiya／メイン領分）。

### 現象（S→traced＝Safariが分割Cookie(CHIPS)を26.2で復活・三大ブラウザが収束）
- **CHIPS（分割Cookie）＝Cookieを「置いた業者オリジン × 今開いているトップページのオリジン」で二重施錠（double-keying）する仕組み**。同じ埋め込み業者のCookieでも、A店で置いた札はA店でしか読めずB店へ持ち越せない＝クロスサイト名寄せ（追跡）を機構ごと断つ。使うには `Partitioned` + `SameSite=None` + `Secure` の**3属性が全部必須**（未宣言のクロスサイトCookieは設定/読取とも拒否）。
- **Safariの経緯＝18.4搭載→18.5で重大バグ（未分割Cookie拒否機構の不備）で全停止→26.2で opt-in 復活**（約1年の空白）。対応版＝Chrome/Edge 114・Firefox 141・**Safari 26.2**＝**三大ブラウザが「クロスサイト状態の受け皿＝CHIPS一本」へ収束**。第54回で掘った「Privacy Sandbox撤退後に存続するのはCHIPS/FedCMの2本だけ」を、Safari自力採用が裏打ち。
- **⚠️B→traced（本文採用せず・一次未到達）**：CHIPS Cookie（`Partitioned;SameSite=None;Secure`）が**多段クロスサイトリダイレクト（元トップサイトへ戻る往復でも）で落ち、OAuth/OIDCログインを壊す**WebKitバグ（bug 306194・filed 2026-01-24・Safari 26.2 iOS/macOS再現・open）が2検索経路で一致。一次 bugs.webkit.org は当環境DNS遮断で未到達＝**機構のみ記録・版/状態は確定しない**。「リダイレクト往復でストレージが黙って落ちうる」はreach_path（広告→LP→LINEの多段）の監視点。

### 現物との突き合わせ（Lokuはborn免疫）
- **anon_id＝同一オリジンの一人称localStorage**：`index.html` 448-457行＝`loku_anon` を同一オリジンのlocalStorageに格納（`ANON_TTL_DAYS` で7日揮発前提＝P3）。＝**クロスサイトCookieでも分割Cookieでもない**＝CHIPSの3属性要件も double-keying も**そもそも非該当**（第41回TCPで確認済「一人称localStorageは分割対象外」の再確認）。
- **流入起源＝URL内UTMを直載せ**：`handoff-demo/app.mjs` 244-246行（`sess.utm?.source || sess.entry_source`）・413-417行（lt_src/lt_ad→utm正規化）＝起源は**URLクエリで運ぶ**＝Cookie（分割も非分割も）に起源を預けていない（P5）。
- **collect受け口＝同一オリジン相対**：`FLUSH_ENDPOINT='/api/attn/collect'`（464行）＝クロスサイト文脈に該当せず（P24）。
- **恒久アンカー＝名乗り後のfriend_id**（merge=P9）＝LINE実名＝Cookie寿命と無関係。
- **grep確認（2026-10-15）**：index.html / app.mjs に `document.cookie` 0件・クロスサイトCookie依存 0件＝**CHIPSが載ろうが落ちようが、3属性を揃えようが、Lokuの来訪・滞在・起源の測り方は不変**。

### 対策案＝“維持すべき現行設計”のガード観点（コードは触らない・採否はDaiya／メイン領分・新種P番号は起こさない）
- (a)【優先度 低・将来ガード】**reach_path（広告→LP→LINE）の起源を、将来もクロスサイト/分割Cookieへ載せ替えない**。CHIPSは①1年停止の前科（18.5→26.1）②3属性が1つ欠けると黙って無効③多段リダイレクトで落ちる疑い（bug 306194・B）＝**起源を運ぶ器として不安定**。現行のURL担送UTM＋一人称localStorage＋friend_idアンカーを規律として維持する（これがborn免疫の実体）。
- (b)【優先度 低・監視】オンボーディングで店主LPに**埋め込み部材（チャット窓・地図・サポートウィジェット等）を足す場合**、その部材が分割Cookieのバグ（リダイレクト落ち）やCHIPS非対応ブラウザで挙動が揺れても、**Lokuの計測（anon_id/collect）は別レイヤーで独立**であることをオンボーディング前方チェックの分類アンカーに（＝「埋め込み部材の不調」と「Loku計測の不調」を取り違えない）。法規制・同意面（分割でも“業者がCookieを置く”事実は残る）は見廻り領分。
- (c)【検証方法・番人/メイン領分】1スタジオ目実機（iOS Safari / LINE内WKWebView）で、**広告→LP→LINEの多段リダイレクト往復後に anon_id（loku_anon）と URL内UTM が維持されるか**の負のテスト。bug 306194 は分割Cookieの話でLokuは非依存だが、「リダイレクト往復でストレージが黙って落ちる」現象自体の実機確認は reach_path 精度の回帰として有用。

### 根拠URL（S/A）
- WebKit「WebKit Features for Safari 26.2」 https://webkit.org/blog/17640/webkit-features-for-safari-26-2/ （S・CHIPS opt-in復活・3属性・egress遮断→検索trace＋Apple Developer Forums #790578「18.5停止」＋commit note独立一致）
- Google「Cookies Having Independent Partitioned State (CHIPS)」 https://privacysandbox.google.com/3pcd/chips （S・double-keying機構・対応版 Chrome/Edge114・Firefox141・Safari26.2・埋め込み用途例）
- MDN「Partitioned cookies (CHIPS)」 https://developer.mozilla.org/docs/Web/Privacy/Privacy_sandbox/Partitioned_cookies （S・double-keying・設計意図）
- IETF draft-cutler-httpbis-partitioned-cookies（2022-11・S仕様一次・起源）
- （B→traced・本文採用せず）WebKit bug 306194 ＝多段リダイレクトでCHIPS落ち/OAuth破壊（一次 bugs.webkit.org DNS遮断で未到達・2経路一致で機構のみ記録）
- （現物A）index.html 448-457行 `loku_anon` 同一オリジンlocalStorage・464行 同一オリジン相対collect／app.mjs 244-246・413-417行 URL内UTM最優先／grep `document.cookie`=0件（2026-10-15確認）

**番人(qa-auditor)へ**：reach_path多段リダイレクト往復後の anon_id/UTM 維持の負のテスト（iOS Safari/LINE内WKWebView実機）。**見廻り(lp-mimawari)へ**：将来CHIPS/埋め込み部材採用時の同意・プライバシー通知の整理（分割でも業者Cookie設置の事実は残る）。

## 追加観点（2026-10-16・目付第86回巡回からの還流）＝離脱送信の次世代が fetchLater 1本へ収束（PendingBeacon廃止）だがChrome GA未確定＋Safari未搭載＝sendBeacon二段(P0)据え置きが2026-10も正解（P0／P4／P19 追加観点・新種P番号なし・コード無変更）

**前提**：新種は起こさない＝第44回P28以来 **42回連続で新種なし（45〜86）**。追記前に本ファイル全読＝P0〜P29（P4/P24欠番扱い）＋P35をgrepし、「fetchLater」4件・「PendingBeacon」1件・P4言及（第59回=iOS27/Safari27未搭載の答え合わせ）を確認。本項は P0（離脱時フラッシュ）／P4（fetchLaterへの置換検討＝WebKit実装待ちの休眠種）／P19（sendBeacon返り値未使用）の射程内の追加観点＝第59回エントリの**鮮度更新＋候補収束の明文化**。テーマ＝ビート1「計測精度の敵」探索主役（第85=B1 CHIPS収束に続きB1継続・ただし軸は離脱送信APIへ振替）。**コードは触っていない。** 採否・実装・QAはDaiya／メイン領分。

### 現象（S→traced＝離脱送信の次世代が fetchLater へ一本化・ただし本番未到達）
- **PendingBeacon（保留ビーコンAPI）が正式に「Deprecated（廃止）＝FetchLater APIへ置換」とChromium一次docに明記**。長く PendingBeacon と fetchLater の2案だった離脱送信の次世代が、**候補1本（fetchLater）へ収束**（第85回CHIPS収束=クロスサイト状態の受け皿が1本へ、と同型の“収束を問う”読み筋の離脱送信版）。
- **fetchLater は Chrome では搭載済み**：自ノート sources.md が 2026-07-13 に chromestatus(S) 経由で **Chrome 135・2025-04 出荷** を確認済。※今回 googlesource の実験doc(HEAD)は「experimental・not enabled by default（既定OFF）」と**古い記述のまま**だったが、これは出荷前の **stale実験doc** であり「未搭載」の証拠ではない（鮮度を偽らない＝自ノートの既確認を優先・数字は作らない）。blink-dev「Intent to Ship」は出荷目標 **134→実際は135** ・Gecko positive・**WebKit supportive**。
- **Safari は fetchLater を実装していない**（標準ポジション "supportive"＝賛意表明止まり＝搭載ではない）＝**主戦場の未搭載が核**。Background Sync も Safari 未対応継続（第52/59回既出）。
- ＝**ブラウザ横断で本番投入できる離脱送信は依然 sendBeacon 一本**（Chromeは載っても主戦場Safariが未搭載ゆえ横断の最小公倍数はsendBeacon）。第59回「iOS27/Safari27でも未搭載」の“ないことの確認”を、**候補収束（PendingBeacon正式廃止でfetchLater一本化）**という新情報で更新＝Safari未搭載の通算9度目相当の据え置き確認。

### 現物との突き合わせ（Lokuは現行P0が正解・乗り換え先が無い）
- 離脱送信＝loku-attn.js は `navigator.sendBeacon(FLUSH_ENDPOINT,…)`（index.html 473行）＋発火=`visibilitychange`(hidden)主＋`pagehide`（475-476行）の**二段構え（P0）**。
- fetchLater/Background Sync という“後でブラウザが送る官製キュー”は**使っていない**＝主戦場（LINE内WKWebView／iOS Safari）に来ていない以上、**乗り換え先が物理的に存在しない**＝P0の現行設計を変える理由が今回も生じない。
- sendBeacon返り値は未使用（P19＝成否検知未装備）だが、離脱文脈で代替送信手段が無い以上、検知しても打ち手が無い＝P19は「返り値を見て何をするか」が本番化の前提（第81回CSP沈黙ドロップ＝P19フォールバックでも救えない第3の沈黙ドロップと同群）。

### 対策案＝“維持すべき現行設計”のガード観点（コードは触らない・採否はDaiya／メイン領分・新種P番号なし）
1. **fetchLater へ移行を検討するなら「Safari（主戦場）での実装を一次で確認してから」**＝“WebKit supportive（賛意表明）”を“搭載”と誤読しない。賛意≠搭載＝第59回の「standards-positions支持＋実装bug open」の線が今回も継続（優先 中・休眠種P4のまま）。
2. **移行時も二段発火（visibilitychange＋pagehide）を回帰で残す**＝fetchLater は離脱イベントに依存せずブラウザが送る設計だが、(a)Safari非搭載端末のフォールバック (b)fetchLater が鳴る前の確実な1発、として sendBeacon 二段を落とさない（優先 高＝P0の片肺化防止）。
3. **「fetchLater が出たらしい」の二次情報だけでP0を差し替えない運用規律**＝Chromeは載っても**主戦場Safariが未搭載である限り sendBeacon が横断の最小公倍数**＝Safari一次搭載を取るまで現行据え置き（優先 高・最軽量＝“変えない”判断の明文化）。なお実験docのstale記述を「未搭載」と早合点しない（自ノートの搭載済み確認を優先）。

### 検証方法（番人/メイン領分）
- 離脱E2E＝iOS Safari/LINE内WKWebWiewで「タブ閉じ/アプリ切替/バックグラウンド化」時に sendBeacon が最低1発届く回帰（P0二段の両肺確認）。
- 将来回帰＝もし fetchLater を足す改修が来た場合、「fetchLater 失敗/非搭載時に sendBeacon へ必ずフォールバックする」負のテスト（二段を落とさない保証）。
- reach_path多段（広告→LP→LINE）で anon_id/UTM が往復維持されるか（CHIPS 306194 の“多段で状態が黙って落ちる”のLoku非Cookie版の同型リスク確認・番人へ申し送り済）。

### 根拠URL（S/A・当環境はchromestatus/googlesource.comがDNS遮断=ENOTFOUNDゆえ検索エンジン取得分を独立経路として扱う・一次自力到達は不可）
- Chromium fetch-later.md 実験doc（S一次）: https://chromium.googlesource.com/chromium/src/+/HEAD/docs/experiments/fetch-later.md （「PendingBeacon=Deprecated, replaced by FetchLater」「experimental from Chrome 121・not enabled by default」）
- blink-dev「Intent to Ship: fetchLater API」（S一次）: https://groups.google.com/a/chromium.org/g/blink-dev/c/Nd8Y3BVEoDs （Shipping on desktop 134／Android 134・Gecko positive・WebKit supportive）
- Chrome for Developers「The fetchLater API Origin Trial」（S）: https://developer.chrome.com/blog/fetch-later-api-origin-trial （OT from Chrome 121）
- 既出参照：第59回エントリ（2026-09-14・iOS27/Safari27 fetchLater未搭載）／第52回（Background Sync＝Nic Jansma 到達率≈82.9%実測・A）／MDN sendBeacon（S）
- 確認日 2026-10-16（目付第86回巡回）

## 追加観点（2026-10-17・目付第87回巡回からの還流）＝OSS計測の「人の識別」が推測(IP＋UA)→宣言(distinct_id)へ収束＝Lokuの friend_id/anon_id 明示識別が業界の戻り先・born免疫（P9／P13／P3 の追加観点・新種P番号なし・コード無変更）

**前提**：新種は起こさない＝第44回P28以来 **43回連続で新種なし（45〜87）**。追記前に本ファイル全読＝P0〜P29（P4/P24欠番扱い）＋P35をgrepし、既存の P9（識別mergeの孤児問題＝merge時点の単一anon_idしか結ばない）・P13（面またぎジャーニーの確定的vs推測的ID結合）・P3（anon_id 7日揮発＝恒久キーはfriend_id）に識別の論点が集約済みと確認。「data-distinct-id」「v3.4.0」「separate sessions」「明示宣言」は本ファイル0件＝重複なし。本項は**既存結論（Lokuは宣言的・確定的識別＝friend_id恒久キー）を2026新機構で再確認する“書く還流の最軽量型”**（第85/86と同型＝既存P群の束ね直し・新機構での免疫再確認）。テーマ＝ビート2「計測・分析技術」探索主役（第86回宿題①「B1 2連続ゆえB3/B2へ振る／B3空振り時はB2」を直行消化＝B3実探索空振り→B2へ）。**コードは触っていない。** 採否・実装・QAはDaiya／メイン領分。

### 現象（2026のOSS計測2社の一次リリースノート＝A）
- **Umami v3.4.0（2026-09-17・GitHub release＝A）**：(a)トラッカーの **`data-distinct-id` 属性で訪問者の身元を宣言**できる機構を追加（「Set a visitor identity through the tracker `data-distinct-id` attribute」）。(b)修正として **「Identified visitors sharing an IP address and user agent now receive separate sessions by distinct ID」**＝**同一IP＆同一UAでも distinct_id が違えば別セッションに分ける**と明記＝**推測束ね（IP＋UA）より宣言(distinct_id)を優先すると実装で態度表明**。
- **Umami v3.3.0（2026-08-12・同）**：「Session identity stitching（識別された時点で過去の匿名セッションを束ねる）」＝Lokuの merge 後埋め（app.mjs 350行）と同型思想。
- **PostHog posthog-js 1.426.0（2026-09-03・GitHub release＝A→traced）**：`identify()` 呼び出しで **distinct_id を必須パラメータ化**（従来は省略可＝“いつのまにか匿名のまま”を許容していた）＝「束ねるならサイトが明示的にIDを名乗れ」方向。
- **読み筋＝収束（第85 CHIPS／第86 fetchLater の識別版）**：クロスサイトCookie規制・CGNAT・プライバシー機能でIP＋UA推測が崩れた結果、OSS計測の“人の識別”は**「宣言的（サイトが名札を渡す）」側へ収束**。広告界が逆に「確定的をあきらめ推測へ」堕ちた道（起源#113）の**裏返し**で、計測ツール側はいま“宣言”へ戻っている。

### 根拠URL（A＝実装者一次レポ／S＝docs）
- Umami Releases（A）: https://github.com/umami-software/umami/releases （v3.4.0 2026-09-17＝`data-distinct-id`＋「同一IP＆UAでも distinct_id 別なら別セッション」／v3.3.0 2026-08-12＝session identity stitching／v3.1.0 2026-04-16＝distinct_id をフィルタ/指標ディメンジョン化）
- PostHog posthog-js 1.426.0（A→traced）: https://newreleases.io/project/github/PostHog/posthog-js/release/posthog-js@1.426.0 （identify で distinct_id 必須化・2026-09-03）
- PostHog identity/alias docs（S）: https://posthog.com/docs/product-analytics/identify
- 既出参照：P9（merge孤児問題）／P13（確定的vs推測的・PostHog Session Attribution＝推測モデルで面を繋ぐ／Lokuは確定的friend_idで1本）／P3（anon_id 7日揮発＝恒久キーはfriend_id）／起源#113（確定的vs推測的ID結合の起源）
- 確認日 2026-10-17（目付第87回巡回）

### 観点（P9／P13／P3 の追加観点＝維持すべき現行設計のガード・コードは触らない）
- **(観点1・P9/P13)＝Lokuの識別は“宣言的かつ確定的”でOSS収束先と一致**：friend_id（LINE友だち追加＝本人の行為の確定的アンカー）＋anon_id（一人称localStorageの明示ID）＝サイトが名札を持つ宣言的識別。Umami/PostHog が2026に“推測を捨て宣言へ”寄せた動きは、Lokuの識別設計が**業界の戻り先と一致**していることの再確認（第85 CHIPS=クロスサイト状態の受け皿の収束／第86 fetchLater=離脱送信の収束 に続く“識別の受け皿”の収束）。→ **追加実装は不要**。P9の merge（app.mjs 324-357）・P13の journey（373-401）の確定的結合設計をそのまま維持するのが正解。
- **(観点2・P9 設計規律ガード)＝将来も「IP＋UAで人を補完束ねする」推測識別を足さない**：共用WiFi/共用端末（同一IP・同一UA）で**別人の複数来訪が1人に潰れる**（来訪者数 過少・因果の分母ズレ）。逆に端末が割れると1人が複数人に膨らむ。**Umami v3.4.0 がわざわざ distinct_id を IP＋UA に優先させた理由そのもの**＝Lokuに「IP+UA補完を足したい」誘惑が将来来ても、それは潰れ/膨らみを招くゆえ禁じる。Lokuは明示 friend_id/anon_id ゆえ**born免疫**。
- **(観点3・P3 恒久キー再確認)＝宣言的識別の恒久キーは friend_id に置き、anon_id 揮発(P3)に再訪判定を依存させない**：OSSが distinct_id を“宣言”で持つのと同様、Lokuの恒久アンカーは merge 後の friend_id（既存P3/P9の結論）。anon_id は7日揮発前提ゆえ再訪の主軸にしない＝P9 orphan回避・P3 の既存結論の新機構での再確認。
- **(観点4・コンプラ連動＝見廻り申し送り)**：推測的な「人の束ね」は**同意ゲート無しだとGDPR等で否定されつつある**（P13業界物差し）＝宣言的識別(friend_id)＋同意記録(consent)の組は精度でも法規制でも“正しい側”。採否判断はしない＝背景情報として見廻りへ。

### 検証方法（番人/メイン領分）
- **共用IP＋共用端末で別人が潰れない負のテスト**：同一IP・同一UA・**異なる friend_id/anon_id** の複数来訪（YUKIさんスタジオの受付共用タブレット想定）を作り、①来訪者数が別人として分離されるか、②cause-outcomes/change-outcomes の因果の分母が潰れないか、③もし将来「IP+UA補完束ね」を足すなら別人が1人に潰れる負のテストで検出できるか、をE2E確認（P9/P13群・1スタジオ目本番化時）。
- **宣言的識別の後方互換**：friend_id 未結合（anon_idのみ）の匿名来訪が、従来どおり孤児化せず merge 時に後埋めされるか（P9の既存回帰＝anon_ids配列対応の設計レビューと同群）。
- 一次監視：Umami/PostHog の識別まわりの次版（distinct_id の扱いがさらに宣言寄りへ進むか）を定点。WebKit「Features for Safari 27/28」の版状態（Safari 27 リリース状態の二次食い違いの決着）。

### 優先度
**低（将来ガード＝維持すべき現行設計の再確認）**。現状の friend_id/anon_id 明示識別は既にOSS収束先と一致＝追加実装なし。価値は「IP+UA推測補完を足さない」設計規律の明文化＋業界収束との一致の裏書き。**判断はDaiya。**

## 追加観点（2026-10-18・目付第88回巡回からの還流）＝ビート1「計測精度の敵」＝Safari 27 がAIエージェント操縦口（MCPサーバ）を標準搭載＝“JS実行し人に見える”自動トラフィックという新種＝起源#70（非JSクローラ＝見えない）の裏返し＝P2 への追加観点 第7弾・新種P番号なし（コード無変更）

### 現象（S/A→traced＝Safari 27 標準搭載のMCPサーバ）
Safari 27（正式版・2026-09中旬出荷）に **Apple純正のMCPサーバが標準搭載**された（WebKit公式blog「Features for Safari 27.0」・9to5Mac 2026-09-17）。MCP=Model Context Protocol（2024〜2026のAI連携標準規格）。有効化は `Safari＞設定＞開発＞「リモートオートメーションと外部エージェントを許可」`で、AIエージェント（Claude等）が **実際のSafariウィンドウを操縦し、DOM・ネットワーク通信・スクリーンショット・コンソールを読める**。ローカル完結・外部通信なし・opt-in（既定オフ）。
→ **起源#70「AIクローラ（ChatGPT/Perplexity等）はJSを実行しない＝計測ビーコンに映らない見えない敵」の裏返し**：MCPエージェントは**実Safariを動かす＝JSを実行する＝loku-attn.js の `tick()` が発火する**。しかも**UAは素のSafari**＝`selenium`/`headlesschrome` のような自動化の目印が付かない。
→ 読み筋＝第85-87の「収束」の逆＝**AIトラフィックは“非JS=見えない(#70)”↔“JS実行=人に見える(#88)”へ分岐(divergence)＝UA一本の判定では足りない**という前方警報。

### 現物との突き合わせ（二段構えの後段が効く＝設計は正しい）
- 入口フィルタ `BOT_UA_RE`（handoff-demo/app.mjs **19行**・UA文字列のみ：`bot|crawler|spider|scrapy|headlesschrome|puppeteer|playwright|phantomjs|python-requests|selenium` + `curl/|wget/`）は、**“名乗る自動化”のUAを弾く**が、**Apple純正MCPの実Safari操縦はUAが素のSafari＝ここを通り抜ける**。
- これは現物 **17行コメント**「※ヘッドレス偽装は捕まらない＝SDK側の挙動フラグ(suspect_bot)との二段構え」が**最初から想定していた実例**＝後段 `suspect_bot`（**262行**：suspect_botセッションは tick false／**397行**：d.suspect_bot===true で立てる／**449行**：suspect_botはタグ発火させない＝実名導線・配信対象に乗せない）こそがこの新種への唯一の守り。
- `bot-report`（**915-922行**：UA入口除外数 `bot_excluded` ＋挙動suspect数を可視化＝黙って消さず件数を見せる）があるので、万一の混入も“見える化”される設計。
- **第78 Plausible 4層モデル対応**：第1層UA（`BOT_UA_RE`）＝素UAゆえすり抜け／第2層スパム参照元・第3層DC-IP帯＝同一オリジン設計ゆえ省略（第78明文化）／**第4層挙動（`suspect_bot`）＝この新種を捕まえる層**。

### 対策案＝“維持すべき現行設計”のガード観点（コードは触らない・採否はDaiya/メイン領分・新種P番号は起こさない）
- 現状の二段構え（UA入口＋挙動後段）は**この新種に対して設計として正しい**＝変更不要。
- 将来 agentic-browser（実ブラウザ+MCP操縦）が主戦場（広告→LP→LINE）で増えたら、`suspect_bot` の判定材料に“操縦痕跡”系signal（例：WebDriver/automation系のnavigatorフラグ、人間らしからぬ入力タイミング/無カーソル移動）を足すか**検討**＝ただし現状は**デスクトップSafari限定・主戦場のLINE内WebView(WKWebView)に非搭載・opt-in＝主戦場非到達**ゆえ**優先度=低（前方ガードの明文化どまり）**。
- Lokuは確定的識別（friend_id＝LINE友だち追加という本人の行為）を持つゆえ、人に見えるエージェントが混ざっても**“本人の行為”を伴わない限り実名導線に乗らない**＝因果の芯は守られる（P9/P13の裏書き）。

### 検証方法（番人/メイン領分）
実Safari+MCP（`リモートオートメーションと外部エージェントを許可`オン）でLPを踏ませ、(a)`BOT_UA_RE`をすり抜けるか（素UA確認）(b)`suspect_bot`が立つか（挙動フラグ）(c)bot-report/attnにどう映るか（視線・滞在に混ざるか）の負のテスト。主戦場WebViewへMCP/操縦口が降りたら優先度を昇格。

### 根拠URL（S/A・当環境はwebkit.org DNS遮断=ENOTFOUNDゆえ検索/報道取得を独立trace経路として扱う）
- WebKit Blog「WebKit Features for Safari 27.0」 https://webkit.org/blog/18325/webkit-features-for-safari-27-0/ （S→traced）
- 9to5Mac 2026-09-17「WebKit blog breaks down what's new with Safari 27 for developers, including MCP support」 https://9to5mac.com/2026/09/17/webkit-blog-breaks-down-whats-new-with-safari-27-for-developers-including-mcp-support/ （B→traced・設定経路/権限/ローカル完結）
- 起源既出：#70（AIクローラはJS非実行＝見えない）・#113（確定的vs推測的ID）・#87（計測の宣言回帰）
- 現物：handoff-demo/app.mjs `BOT_UA_RE` 19行・17行コメント・`suspect_bot` 262/397/449行・bot-report 915-922行

### 優先度
**低（前方ガードの明文化どまり・現状は主戦場非到達）**。第44回P28以来 **新種P番号なしを 45〜88 継続**（既存二段構えの新機構での再確認＝第85/86/87と同型の“書く還流・最軽量型＝追加観点1本”）。昇格トリガー＝agentic-browser操縦口がLINE内WebView/モバイルSafariへ降りること。

## 追加観点（2026-10-19・目付第89回巡回からの還流）＝ビート2「計測・分析技術」＝計測ツール自身が「AIが問い合わせる窓口（MCPサーバ）」を生やす（PostHog公式MCP）＝効果台帳の“出口”が機械速度でクエリされうる時代＝P23（差分・合成攻撃耐性）の脅威アクター更新・新種P番号なし（コード無変更）

**前提**：以下は**新種P番号を起こさない＝既存 P23（出力側の再識別 第2層＝差分・合成攻撃耐性・差分床/率丸め/時間解像度/ε予算）への“脅威アクター更新”の追加観点**。テーマは第88回宿題①の未踏サブ「計測のMCP/AI連携窓口」。**追記前に本ファイル全読＝P23が差分攻撃/leave-one-out/QuerySnout/Ads Data Hub difference checks/DP ε予算を既に保持と確認＝重複でなく“誰がその差分クエリを撃つか”の更新**（P0〜P29＋P35 grep・seed-sprawl回避）。**コードは触っていない。** 採否・時期・しきい値はDaiya／メイン領分、匿名性の法的判断は見廻り領分。

### 【P23 脅威アクター更新・第89回巡回（2026-10-19）／分析ツールがMCPで“効果台帳をAIが関数で叩く窓口”を公式提供し始めた＝P23の差分クエリの実行者が「ゆっくりな人」→「機械速度のAIエージェント＋自動攻撃探索」へ＝人の遅さに頼ったガードは前提が崩れる】新種P番号なし

- **現象（S→traced＝分析の“出口”がMCP化へ収束）**：
  - **(1) PostHog が公式MCPサーバを提供（S→traced）**＝PostHog Docs「Build insights with MCP」「MCP FAQ」が明記＝**trends/funnels/retention/HogQL（自由なSQL）＋feature flags/error tracking/experiments/CDP/surveys を“関数で呼べる道具”として任意のMCPクライアント（Cursor/Windsurf/Claude Code/VS Code）に公開**。読みだけでなく**dashboard/insight/flag の作成・更新・削除**まで。無料（呼んでもPostHog課金は増えない）・OAuth認証・ホスト先 mcp.posthog.com/mcp（EUは mcp-eu.posthog.com/mcp）。当環境 posthog.com DNS遮断(ENOTFOUND)ゆえ検索スニペット経由trace（第86「検索/報道の本文取得は一次trace経路」の運用）。
  - **(2) Plausible/Umami もコミュニティ製MCPで追随（B）**＝Plausible Analytics MCP Server（read-only・サイト一覧/統計クエリ/リアルタイム訪問者）／mikusnuz/umami-mcp（非公式66ツール・API v2）＝**「分析をAIに開く」は公式/非公式の濃淡はあれ各社同時進行＝収束の方向**。第88回（Safari MCP＝ブラウザ＝計測の入口をAIが操縦）の“出口（分析＝効果台帳をAIが問い合わせる）”側の裏返しの対＝**計測パイプライン両端のMCP化**。
  - **(3) P23の脅威アクターがこれで一段鋭くなる**＝P23は元から「店主/台帳を引ける第三者が**時間差で何度も効果台帳を引く**→1人違いの2枚の引き算で個人の予約有無が漏れる（差分攻撃/leave-one-out）」を想定済み（P23現象(1)Ads Data Hub difference checks≈50・(2)DP ε予算・QuerySnout引用）。**PostHog型の分析MCPは、その“何度も引く”を「ゆっくりな人の手」でなく「AIエージェントの機械速度＋自動攻撃パターン探索」で武装化しうる前例**＝**P23が暗黙に頼っていた“人は遅い/クエリ回数は自然に少ない”という前提が崩れる**（QuerySnout＝クエリベース系への自動攻撃発見研究はP23が既に引用＝その自動化がMCPで誰でも手に入る時代）。
- **根拠URL（PostHog公式S→traced・コミュニティ製B）**：
  - PostHog Docs「Build insights with MCP」（S→traced・trends/funnels/retention/HogQL・任意MCPクライアント） https://posthog.com/docs/product-analytics/build-insights-mcp
  - PostHog Docs「MCP FAQ and advanced setup」（S→traced・flags/analytics/error tracking/experiments/SQL/CDP/surveys を関数ツール公開・無料・OAuth・mcp.posthog.com/mcp／EU mcp-eu.posthog.com/mcp） https://posthog.com/docs/model-context-protocol/faq
  - Plausible Analytics MCP Server（B・コミュニティ製read-only） https://glama.ai/mcp/servers/lb7xeaxnng
  - mikusnuz/umami-mcp（B・非公式66ツール） https://enterprisedna.co/directories/mcp/mikusnuz-umami-mcp
  - 現物: loku-tuning-plugin/handoff-demo/app.mjs（cause-outcomes 1014行=生 n/booked_rate 返却1028／change-outcomes 1035行=baseline/treatment 生 visitors/booked と delta_pp 返却1054-1058＝差分クエリそのもの・いずれも素のGET＝MCP非公開）＋dashboard-design（Loku本体MCP=mcp__Loku__=broadcasts/scenarios/friends=配信/CRM側のみ・効果台帳は非公開）
- **現物との突き合わせ（Lokuの非対称＝born免疫＋“開く前に守りを決める”余地）**：
  - **Lokuの効果台帳（cause-outcomes/change-outcomes）は素のGET＝MCP非公開**＝AIエージェントが機械速度で差分連打する窓口は**今は無い＝分析“読み”側はborn免疫**。
  - **Loku本体の既存MCP（mcp__Loku__・Bearer lk_）は broadcasts/scenarios/friends＝配信/CRM側**＝“送る・束ねる・管理する”側であって“注視度の効果台帳”を公開していない＝**配信側MCP(有)×分析側MCP(無)の非対称**。
  - ゆえに**Lokuには“開く前に守りを決める”珍しい余地が残る**（PostHogは開いてから守る順）＝効果台帳をMCP/AI窓口に開く設計判断が来た“その瞬間”にP23を前提条件に据えればよい。
- **対策案（コードは触らない・採否/時期/しきい値はDaiya/メイン領分・匿名性の法的判断は見廻り領分）**：
  - **(a) 効果台帳をMCP/AI窓口に開く日が来たら、P23の差分床・率丸め・時間解像度を“そのクエリ層で先に”敷く**＝「人はゆっくりクリックする」前提で守らない。具体＝P23対策(a)率＋粗いバケツ丸め／(b)差分クエリ(change-outcomes)に一般集計より高い母数床（両群床未満→delta非開示）／(c)同一クエリの時間解像度を粗く（日次スナップショット/キャッシュ）＝**機械速度の連打でも“1人増減の前後2枚”を観測させない**。
  - **(b) MCP窓口は特にレート制限＋クエリ合成予算（ε／1アクター1日あたり回数上限）を“人間UIより厳しく”**＝機械は人の数千倍速く引けるため、P23対策(d)の「クエリ合成予算ε」は人間UIでは任意だったがMCP公開時は実質必須寄りへ（上級・本格DP・採否はDaiya/見廻り）。
  - **(c) 開かない/人間UI限定ならborn免疫継続**＝“開く前に守りを決める”時間的優位を活かし、開く価値（AIにレポートを喋らせる利便）と差分耐性コストを天秤にかけるのはDaiya。
  - **優先度＝前方ガードの明文化どまり（現状MCP非公開ゆえ実害ゼロ・born免疫）**。P23本体の優先度（中〜高）は不変。
- **検証方法（番人/メイン領分）**：P23の既存境界テスト①〜⑤に「**効果台帳を機械速度で連打＋1人（friend）増減の前後差を自動探索（QuerySnout型）**」シナリオを足す＝①cause-outcomes を機械速度で「1人 friend 追加＋予約」の前後2回引き、n=4→5・booked=2→3 の差から個人の予約有無が読めないか（負のテスト・人の手でなく連打で）②change-outcomes の両群が床 k 未満で delta_pp が非開示になるか③同一クエリ連打で時間解像度が粗い（同じスナップショットを返す）か④（MCP公開を想定する場合のみ）1アクターのクエリ回数上限/ε予算が効くか＝差分床/率丸め/時間解像度が“人の遅さ”に頼らず成立するか。実機/ユニットE2E＝メイン領分・1スタジオ目本番化時（小母数で台帳が最も痩せる＝P7〜P23の境界テストと同じ群で）。
- **非重複（新種P番号なし＝P23の脅威アクター更新）**：**P23＝出力側の再識別 第2層（クエリ間の合成・差分・再クエリ）**の主題は不変。今回足すのは**「その差分クエリを“誰が・どの速度で”撃つか」という脅威モデルの一変数（攻撃者＝人→機械速度のAIエージェント＋自動探索）の更新**＝新機構(分析MCP)はP23の守り対象(差分床/率丸め/時間解像度/ε予算)を**変えず、その必要性を機械速度で裏書きする**。P0〜P29＋P35 を grep し「分析MCP/機械速度の差分クエリ」が既存種の主題に無いこと＝P23の脅威モデル更新が正しい受け皿であることを確認（第44 P28以来 45〜89 新種なし継続＝第85/86/87/88と同型の“書く還流・最軽量型＝追加観点1本”）。
- **⚠️見廻り(lp-mimawari)へ申し送り**：効果台帳をMCP/AIに開く設計判断が来た場合、「何回引かれても個人が復元されない＝匿名」と言える水準（差分床/ノイズ/予算）をどこに置けば GDPR/個情法の“匿名加工情報”線引きを満たすか＝P23既出申し送りの延長。**分析MCP公開が“繰り返し/差分クエリで実質再識別”の現実的トリガーになりうる**（従来は人の遅さで事実上ガードされていた）。
- **⚠️番人(qa-auditor)へ申し送り**：上の検証方法①〜④を境界テストに追加＝特に「**効果台帳を機械速度で連打し1人増減の前後差を自動探索**」する負のテスト。配信側MCP(mcp__Loku__)と分析側GET(cause/change-outcomes)は分けて扱う（前者は既存・後者はMCP非公開＝born免疫の現状を回帰で固定）。
- **⚠️物見(intel-scout)へ申し送り**：計測ツールが「AIが問い合わせる窓口（MCPサーバ）」を生やす収束（PostHog公式・Plausible/Umami非公式）＝第88回Safari MCP（入口）と対で「AIが計測土台を触る」潮流の出口側＝計測・分析技術の継続鉱脈。分析MCPに差分プライバシー/クエリ予算を組み込む動き（PostHog/Snowflake DP）はP23の業界側アンカーとして追う価値。
- **位置づけ（第88回宿題①未踏サブ「計測のMCP/AI連携窓口」の消化）**：第88回(ビート1/Safari MCP=入口)からローテーションしビート2(計測のMCP化=出口)へ。**第88(入口)↔第89(出口)で「計測をMCPでAIに開放する」1軸の両端を2巡で対にして埋めた**（起源#88↔#89の裏返しの対）。P23(差分/合成)・AFP/fingerprint・計測死活(P22)には戻らず、既存P23の脅威アクター更新として新種を起こさず追記（seed-sprawl回避のP0〜P29+P35 grep済）。

## 追加観点（2026-10-20・目付第90回巡回からの還流）＝ビート1「計測精度の敵」＝AIエージェント勢力図の総入れ替え＝Perplexity Comet退潮・Meta「Muse」が首位（クラウドVMで本物のブラウザを動かす大衆AI＝データセンターIP発＋素UA＋JS実行）＝P2 への追加観点 第8弾・新種P番号なし（コード無変更）

**前提**：以下は**新種P番号を起こさない＝既実装 P2（bot/エージェント除外・UA入口 `BOT_UA_RE`＋挙動 `suspect_bot`＋`bot-report` 可視化＝実装照合表で✅済み）への“脅威名簿の更新＋新しい形”の追加観点 第8弾**（第18=第1弾/第22=第2弾/…/第88=Safari MCP 第7弾 に続く）。テーマは第89回宿題①の「今回B2ゆえ次はB1」＝ビート1（計測精度の敵）を答え合わせ主導で巡回し、数週間待っていた HUMAN 月次9月版が点火＝AIエージェント経由トラフィックの勢力図が総入れ替えした現象を拾った。**追記前に本ファイル全読（P0〜P29＋P35 grep＋通読）**し、既存 P2追加観点（第18=クラウドIP帯/アクション上限の抽象提示・第22=3層bot検知＋Comet48.12%/Atlas21.33%の名簿・第88=Safari MCP）とは**重複させない**＝今回足すのは**(1)名簿の鮮度更新（Comet/Atlas→Muse）(2)新しい形＝クラウドVM/データセンター発の“本物ブラウザ”JSエージェント＝第22のComet(家庭回線IP)とは住所が逆で、第18/22で“提案だけ”だったクラウドIP帯の隔離（第2層）が最有力相手を名指しできる段階になった、という優先度の更新**。**コードは触っていない。** 採否・優先度・実装・QAはDaiya／メイン領分。

### 【P2追加観点 第8弾（新種ではない）】AIエージェントの勢力図がComet→Museへ総入れ替え＝脅威名簿の鮮度切れ＋新しい形（クラウドVM/DC-IP発の本物ブラウザ）＝第18/22で提案したクラウドIP帯の隔離（第2層）がいま最も効く相手を名指しできる

- **現象（A→traced＝HUMAN月次9月版の版動＋DataDome別ベンダ方向一致）**：
  - **(1) 勢力図の総入れ替え（A→traced）**＝HUMAN Security 月次9月版（10/5公表・数週間待った版動がついに点火）＝観測AIエージェント経由トラフィック構成比で **Meta Muse 40.3%（首位）／ChatGPT Agent 28.6%／Perplexity Comet 9.4%**（Comet は8月40.7%から急落＝4〜8月首位から3位へ）。別ベンダ DataDome 四半期版（Help Net Security 10/19報）も同方向＝エージェント型流量 8月12.5M→9月58.2Mリクエスト・Muse 公開9日で19.5M・Comet 7→9月で約65%減＝**2社一致でtrace**。当環境 humansecurity.com は DNS遮断(ENOTFOUND・第84来恒久事情)ゆえ本文未取得＝二次要約＋別ベンダ方向一致でtrace（第86「検索/報道の本文取得は一次trace経路」運用）。精密%はHUMAN一次未確認ゆえ「10/5報の要約が報じた値」扱い・方向を採用。
  - **(2) Muse の形（B・機構）**＝Meta が 2026-09-08 公開した個人用AIエージェント＝利用者ごと隔離の**クラウド仮想マシン「Muse Secure VM」の中で専用ブラウザを動かし**予約/フォーム入力/購入を代行（別途 Sentinel が各アクション評価・機微操作は本人確認・決済は Stripe Link の使い捨てカード）＝公開3週で首位＝**大衆化**。＝**データセンターIP発＋素UA＋JS実行**の“本物のブラウザ”トラフィック。
  - **(3) 第88回（Safari 27 MCP＝ブラウザをAIが操縦する機構）の“量”の裏取り**＝「JS実行し・UAは素のブラウザで・人に見えるAIトラフィック」（第88で機構を一次確認）が、第90で**主戦場級の規模（Muse 40.3%首位）に到達した一次寄りの証拠**＝脅威が「ありうる」から「現に来ている」へ格上げ。
  - **(4) 名簿の鮮度切れ**＝本ノート第22回（610行）の名簿「Perplexity Comet 48.12%/ChatGPT Atlas 21.33%・HUMAN 2026-04・いずれも利用者PCの家庭回線IP＋素UA＋JS実行」は**半年でほぼ全入れ替え**（Atlas 8/9終了・Comet退潮・新首位 Muse）＝第22の「第2層IPでは捕まえにくい・第3層挙動だけが最後の砦」という結論は **Comet（家庭回線）には今も正だが、新首位 Muse（クラウドVM＝DC-IP）には“第2層IPが刺さる”**＝守りの効く層が形で変わる。
- **根拠URL（HUMAN一次URL存在・DNS遮断で本文未取得→二次＋別ベンダ方向一致でtrace）**：
  - HUMAN Security「Is Meta's Muse the first Mass-Market AI Agent? / meta-muse-agentic-traffic」（A→traced・一次URL存在確認・DNS遮断で本文未取得） https://www.humansecurity.com/learn/blog/meta-muse-agentic-traffic/
  - aboutchromebooks「AI Browser Statistics 2026」（B・9月%の二次要約＝Muse 40.3%/ChatGPT Agent 28.6%/Comet 9.4%・Comet 8月40.7%） https://www.aboutchromebooks.com/ai-browser-statistics-arc-dia-comet/
  - Help Net Security 2026-10-19「Half the AI bot traffic … comes from Meta」（B→DataDome四半期版・8月12.5M→9月58.2M・Muse 9日で19.5M・Comet 約65%減） https://www.helpnetsecurity.com/2026/10/19/datadome-ai-agent-traffic-report/
  - eesel.ai「What is Meta Muse」／letsdatascience（B・Muse Secure VM＝クラウドVM・9/8公開・Sentinel・Stripe Link） https://www.eesel.ai/blog/meta-muse-agent
  - 現物: loku-tuning-plugin/handoff-demo/app.mjs（`BOT_UA_RE` 19行＝UA入口除外・第1層／`suspect_bot` 262/385/397行＝挙動フラグ・第3層／`bot-report` 可視化＝「黙って消さない」／**第2層＝クラウド/データセンターIP帯の遮断は1本も持たない**＝P2はUA＋挙動のみ・IP層なし＝本ノート597行で既記）
- **現物との突き合わせ（Lokuの二段構えは効くが、Muse型は第2層IPが最も刺さる）**：
  - **第1層 UA（`BOT_UA_RE`）**＝Muse/Comet とも素のブラウザUAを名乗れば**素通り**（第22回で既確認＝エージェンティックブラウザは“普通のブラウザの名札”）。
  - **第3層 挙動（`suspect_bot`＝スクロール0/マウス0/全box一瞬in/active_sec≒0）**＝Muse が高密度・滞在0・スクロール0で動けば立つ＝**最後の砦は効く**（第22回結論は不変）。ただし Muse は「本物のブラウザで人の操作をなぞる」ため、ゆっくり自然に閲覧する設定だと挙動フラグが立たない静かな混入がありうる。
  - **第2層 IP（未実装）＝ここが今回の肝**＝Comet（第22＝利用者PCの家庭回線IP）は第2層で捕まえにくかったが、**Muse はクラウドVM＝データセンターIP発**＝主戦場（LINE→LP・モバイル実機）の正規客はモバイルキャリア/家庭回線＝**DC-IPからの collect はほぼ確実に自動化**＝第18/22で“提案だけ”だったクラウドIP帯の隔離が、いまや**最有力相手（新首位 Muse）を名指しできる段階**。＝大衆化で“住所が捕まえやすい側”へ寄り、第2層の費用対効果が上がった。
- **対策案（コードは触らない・採否/優先度/しきい値はDaiya/メイン領分）**：
  - **(a) 第2層＝クラウド/データセンターIP帯の隔離（第18/22の提案を優先度↑で再掲）**：app.mjs collect で送信元IPが主要クラウド帯（AWS/Azure/GCP/DO/Oracle＋Metaのエージェント実行帯）なら `suspect_bot` 相当で隔離。**全弾きでなく `bot-report` に載せて可視化**（現状の `suspect_bot` 思想＝「黙って消さない」を踏襲）。Plausible は約32,000帯を既定除外（本ノート593行）＝遮断リストの実数ある定石。
  - **(b) 負のテスト前提＝誤隔離回避が必須**：企業VPN/商用VPN経由の“本物客”がDC-IP判定で誤隔離されないよう、**データセンター遮断リスト＋VPN許可CIDRの併用**（2026定石・本ノート613行で既述＝全弾きは危険）。
  - **(c) アクション上限**：1匿名IDが短時間に不自然な回数 collect を叩く上限（1来訪あたりアクション数）＝機械速度の連打を“叩く回数”で捕まえる補助。
  - **(d) 名簿の鮮度維持を運用に組み込む**：本ノートの「エージェンティックブラウザ名簿」（第22＝Comet/Atlas）は固有名ゆえ腐る＝**HUMAN/DataDome 月次の版動が来たら名簿を洗い替える**（第8弾で Comet/Atlas→Muse に更新済）。守りの機構（UA＋挙動＋IP＋回数）は不変・名簿だけ更新。
  - **優先度＝(a)クラウドIP帯の隔離が“最有力相手を名指しできる”段階になったため、第18/22の抽象提案より現実味が一段上がった**（ただし現状 Loku は実害の実測なし＝born側＝Daiya判断）。P2本体の優先度は不変。
- **検証方法（番人/メイン領分・1スタジオ目本番化時・P7〜P23と同じ境界テスト群で）**：①DC-IP帯（クラウド＋Metaエージェント帯）から素UA・JS実行で来る collect が `suspect_bot` 隔離され `bot-report` に残るか ②**負のテスト＝企業VPN/商用VPN経由の本物客がDC-IP判定で誤隔離されないか／正規ヘビー閲覧客がアクション上限で誤切断されないか**（遮断リスト＋許可CIDR併用） ③Muse型「本物ブラウザで人の操作をなぞる」低速・自然閲覧シナリオで第3層 `suspect_bot` が立たない静かな混入がどれだけあるか（挙動フラグの感度＝迷い/止まり/ムラの有無） ④名簿更新後（Comet/Atlas→Muse）に回帰で旧名簿前提のテストが壊れないか。
- **非重複（新種P番号なし＝P2の名簿更新＋形の追加）**：**P2＝bot/エージェント除外（UA＋挙動＋可視化）**の主題は不変。今回足すのは**(1)脅威名簿の顔ぶれ更新（Comet/Atlas→Muse＝第89の“速度更新”に続く“顔ぶれ更新”型）(2)新しい形（クラウドVM/DC-IP発の本物ブラウザ）が第18/22の提案（第2層クラウドIP隔離）の優先度を上げる、という優先度の更新**＝新機構(Muse)はP2の守り対象(UA/挙動/IP/回数)を**変えず、第2層IPの必要性を“最有力相手の住所”で裏書きする**。P0〜P29＋P35 を grep し「Muse/クラウドVM発の本物ブラウザ/HUMAN月次9月版」が既存種の主題に無いこと＝P2の名簿更新＋形追加が正しい受け皿であることを確認（第44 P28以来 45〜90 新種なし継続＝第85/86/87/88/89と同型の“書く還流・最軽量型＝追加観点1本”）。
- **⚠️番人(qa-auditor)へ申し送り**：上の検証方法①〜④を境界テストに追加＝特に「**データセンターIPから素UA＋JS実行で来る本物ブラウザ（Muse型）**」シナリオと「VPN本物客の誤隔離の負のテスト」。配信側MCP(mcp__Loku__)と分析側GET(cause/change-outcomes)の区別（第89）はそのまま。
- **⚠️物見(intel-scout)へ申し送り**：HUMAN月次9月版（Comet退潮・Meta Muse首位）＋DataDome四半期版＝AIブラウザ勢力図の総入れ替え＝業界本流ニュース。AIエージェントの“動く場所”が端末(Comet)→クラウドVM(Muse)へ移る潮流＋AIブラウザ賭けの不発（Atlas 8/9終了）は計測・競合動向の継続鉱脈。HUMAN/DataDome 月次は「量」の定点として追う価値（機構×量の対）。
- **位置づけ（第89回宿題①「次はB1かB3／B3空振りなら実探索先行」の消化）**：第89回(ビート2/計測のMCP化=出口)からローテーションしビート1(計測精度の敵)へ。B3実探索（GBP/IG/TikTok/LINE）は7度目空振り→B1へ。**第88(Safari MCP=機構)↔第90(HUMAN月次=量)で「JS実行し人に見えるAIトラフィック」の“機構”と“量”を対で埋めた**（起源#88/#89に続き、AIトラフィックの軸が「見える/見えない」×「端末/クラウド」の2×2へ立体化）。P23(差分/合成)・AFP/fingerprint・計測死活(P22)・reach_path系には戻らず、既存P2の名簿更新＋形追加として新種を起こさず追記（seed-sprawl回避のP0〜P29+P35 grep済）。

---

## 追加観点（2026-10-21・目付第91回巡回からの還流）＝ビート2「計測・分析技術」＝bot除外の“第2層（データセンターIP帯の遮断）”の実装定石＝第90回で名指しした Muse 型相手（クラウドVM/DC-IP発・素UA・JS実行）の“捕まえ方”＝P2への追加観点 第9弾（新種P番号なし・コード無変更）

**前提**：以下は**新規P番号を起こさない**＝第44回P28以来**新種なしを継続（45〜91）**。第6回で起こした **P2（bot/自動化アクセスを計測から隔離し、黙殺せず件数を可視化する＝bot-report）** への**追加観点 第9弾**。既存のP2追加観点＝第2弾（第22回・挙動層 `suspect_bot` が最後の砦）／第4弾（第63回 `navigator.webdriver`／第70回 JS非実行crawlerは collect に来ない）／第5弾（第74回・将来IP帯遮断を足す“なら”Apple iCloud Private Relay 出口IPを白リスト化）／第6弾（第78回・bot除外の業界4層モデル＝UA／スパム参照元／DC-IP帯／挙動。現物は第1層＋第4層で第2・第3層は同一オリジン設計ゆえ安全に省くと“根拠”を明文化＝**why**）／第7弾（第88回・Safari 27 MCP＝JS実行し人に見える自動トラフィック）／第8弾（第90回・勢力図総入れ替え＝Comet退潮・Meta Muse 首位＝クラウドVM/DC-IP発＝第18/22で提案したクラウドIP帯隔離の“**相手**”を名指し）とは**重複しない**＝本弾は「第8弾で名指しした相手（Muse型）を実際に捕まえる**第2層の“作り方（how＝実装定石）”**を、ベンダ実装docs/OSS/実装者一次で具体化する」facet。第6弾が「持たない根拠（why）」、第8弾が「相手の顔ぶれ（who）」、本第9弾が「入れる“なら”の設計図（how）」。**追記前に本ファイル全読＝P0〜P29＋P35（P4/P24/P25欠番）をgrep**し、第22/63/70/74/78/88/90のP2言及と非重複を確認。**コードは触っていない。** 採否・優先度・実装・QA・しきい値はDaiya／メイン領分。

### 【P2 への追加観点 第9弾（新種ではない）】データセンターIP帯の遮断は「名簿（自動DL＋サーバ側キャッシュ＋取得失敗時フォールバック）＋VPN許可CIDR（全弾き回避）＋正規botはFCrDNS/公開レンジで許可」が実装定石。IP単独は“一次通過”に過ぎず（CGNAT/回線切替/住宅プロキシで腐る）、第4層の挙動が最後の砦という多段は不変

- **現象（A・ベンダ実装docs／OSS／実装者一次。egress遮断→検索経由で独立複数一致の範囲のみ採用）**：
  - **反bot業界は“クラウドの住所”を既定で高リスク扱いにする**＝クラウド事業者のネットワーク（ASN/IP帯=CIDR）は公開ゆえ、**データセンターIP帯の遮断リスト（名簿）**を持ち、そこ発の通信を既定で疑わしいと採点する。これが Muse（クラウドVM発）のような“本物ブラウザだが人でない来訪”を弾く**第2層**。
  - **名簿の運用定石**（Clickport bot-management docs・A）＝名簿は**サーバ側に自動ダウンロード＆キャッシュし、取得失敗時は前回キャッシュへフォールバック**（配信元が落ちても守りが止まらない）。必須の対＝**VPN許可CIDR（allowlist）の併用**＝VPN越しの実客を“データセンター発”と誤認して全弾きしない**逆噴射ガード**。
  - **自己ホストOSS**＝`ufw-bots`（DC-IP名簿＋ufw/iptablesスクリプト・2026-02更新・A）＝名簿＋スクリプト型の最小構成。
  - **IP単独は“一次通過（粗いふるい）”に過ぎない**（sgcWebSockets 2026.6・A）＝CGNATの相席・スマホ↔WiFi切替・住宅プロキシ（residential proxy）でIPは腐り、巧妙なbotはそこへ隠れる＝**第2層で粗く落とし、最後は挙動で切る多段が定石**。多信号版は「既知bot IP帯＋データセンター/ホスティング検知＋FCrDNS＋DNSBL評判」を束ねる。
  - **“弾く（bad）”の対＝正規botの“通す（good）”検証**（Google Search 公式docs・S）＝**FCrDNS（逆引きでホスト名が `googlebot.com`/`google.com`/`googleusercontent.com` 等で終わるか→順引きで元IPに戻るかの二段）**。**PTR（逆引き）単独は詐称可能**（誰でも自分のPTRを googlebot 風にできる）＝順引き一致でなりすましを落とす。大量時はDNS照合でなく公開IPレンジ名簿（`googlebot.json`／特殊クローラは `special-crawlers.json`）照合でよい。
  - ※数字（Plausible 3.2万DC-IPレンジ＝第78弾引用／Meta-ExternalAgent 13.1%＝9月Cloudflare二次）は**出典の主張としてのみ引用し、Lokuの実測/効果には使わない**（鉄則＝主張を代作しない）。
- **なぜP2の追加観点で新種でないか**：bot/自動化アクセスの隔離はP2の定義そのもの。新機構ではなく、**第8弾で名指しした相手（Muse型＝DC-IP発）を捕まえる第2層の“実装定石（how）”を具体化**するもの＝P2の射程の実装側更新（第6弾=why／第8弾=who／第9弾=how の三点セットが揃う）。
- **現物との突き合わせ（現物読み・`app.mjs` grep・過剰批判はしない）**：
  - **bot判定は第1層UA＋第4層挙動のみ・IP/ASN/CIDRは一切不使用**：`BOT_UA_RE`（19行＝`bot|crawler|spider|scrapy|headlesschrome|puppeteer|playwright|phantomjs|python-requests|selenium` ＋ `curl/`・`wget/`・385行で入口除外）＋ `suspect_bot`（262行 countable=false／397行 collect受領／449行 タグ非発火で配信・因果分母から隔離）。grep で `ipaddr|cidr|asn|datacenter|remoteAddress|x-forwarded` 等は**0件**＝IP非使用を再確認（第74回 watchlist「`BOT_UA_RE`はUA文字列のみ＝IP非使用ゆえborn免疫」と整合）。
  - **第2層（DC-IP帯）を持たないのは設計**（第78弾で明文化済）＝`collect` は同一オリジンで“ページが実際に開いた時だけ鳴るクライアントビーコン”＝外から偽IP/偽参照元を注入する経路が無い。**ただし Muse 型（素UA＋JS実行）は第1層（素UAで素通り）・第4層（JS実行で滞在>0・スクロール>0なら人間らしく振る舞える）を“すり抜けうる唯一の穴”**＝第2層（住所）を足して初めて確実に隔離できる相手。
  - **IP非依存ゆえ正規botの誤遮断もゼロ**＝正規クローラはJSを実行せず collect に来ない（起源#70）＝良い住所の確証（FCrDNS）すら不要な born 免疫。将来第2層を入れる“なら”、FCrDNS/公開レンジ許可を**省くと**クラウド発の正規サービス/将来の正規エージェントを誤遮断しかねない前ガード。
- **根拠URL（S/A・当環境はegress遮断ゆえ検索経由・独立複数一致で採用）**：
  - Clickport「Bot Management」（名簿の自動DL/キャッシュ/失敗時フォールバック・VPN許可CIDR）… https://clickport.io/docs/bot-management （A）
  - sgcWebSockets 2026.6 Firewall Bot Detection（既知bot IP帯＋DC検知＋FCrDNS＋DNSBL／IP共有・ローテ・住宅プロキシの限界）… https://www.esegece.com/community/blog/sgcwebsockets-firewall-bot-detection/ （A）
  - `ufw-bots`（DC-IP名簿＋ufw/iptables・2026-02）… https://awesome.ecosyste.ms/projects/github.com%2Fbrahma-dev%2Fufw-bots （A）
  - Google Search Central「Verify Googlebot and other Google crawlers」（FCrDNS手順・PTR単独は詐称可・IPレンジ名簿）… https://developers.google.com/search/docs/crawling-indexing/verifying-googlebot （S）
  - Google「Verify requests from Google crawlers and fetchers」（`googlebot.json`/`special-crawlers.json`）… https://developers.google.com/crawling/docs/crawlers-fetchers/verify-google-requests （S）
  - Queue-it「Data center IP blocking」… https://www.queue-it.com/blog/data-center-ip-blocking （B→traced）
  - 現物：`loku-tuning-plugin/handoff-demo/app.mjs`（19/262/385/397/449行・IP非使用をgrep確認）
- **対策案＝“維持すべき現行設計”のガード観点＋将来第2層を入れる“なら”の設計図（コードは触らない・採否・実装・QA・しきい値はDaiya／メイン領分・新種P番号は起こさない）**：
  1. **第4層（挙動）を“最後の砦”として弱体化させない回帰**（第6弾からの継続）：`suspect_bot` の countable/タグ隔離/因果除外（262/449行）を落とすと、UA名簿も住所名簿もすり抜けた Muse 型（素UA＋JS実行で挙動が人間らしい）が分母に混ざる＝この三点の隔離を赤にするユニット/E2E（優先度 高）。
  2. **将来 第2層（DC-IP遮断）を入れる“なら”の設計図**（優先度 中・設計レビュー観点・足さない限りは born 免疫）：(a)名簿は**サーバ側で自動更新＋取得失敗時は前回キャッシュへフォールバック**（名簿が切れても守りが止まらない）(b)**VPN許可CIDR＋Apple iCloud Private Relay 出口IP（公開feed＝第5弾）を allowlist 併用**して実客の全弾きを回避(c)**DC遮断（bad）とFCrDNS/公開レンジ許可（good）は対で入れる**＝良い住所の確証を省かない(d)回数上限はIP単位で数えない（相席IP対策＝第5弾）。
  3. **IP単独に依存しない多段の明文化**：IPは“一次通過”＝CGNAT/回線切替/住宅プロキシで腐る＝住所で粗く落として最後は挙動（第4層）で切る、を設計規律として残す（“住所で人を数えない”＝friend_id恒久キー設計=起源#87/#113 と同じ知恵の弾く側版）。
- **検証方法（番人/メイン領分・1スタジオ目本番化時。P2境界テスト群で）**：①`suspect_bot=true` が countable=false・タグ非発火・因果分母非算入の三点を満たす負のテスト（第6弾継続）②既知bot UA が385行で除外され bot_excluded に可視化される後方互換 ③**DC-IP発の“素UA＋JS実行（滞在>0/スクロール>0）”の疑似来訪が第1層・第4層をすり抜ける**ことを再現し、**第2層（住所名簿）を入れた時のみ落ちる**ことの回帰 ④VPN許可CIDR/Private Relay 出口IPの実客が第2層で誤遮断されない負のテスト ⑤FCrDNS許可が正規botを通し、PTRだけ詐称した偽Googlebotを順引き不一致で落とす ⑥正規の同一オリジンPOSTが従来どおり200で通る。P0離脱二段・P20 allowlist・P28分布シフトと二重処理でも冪等。
- **優先度**：**中**（現物は第1層＋第4層の二段構えで既に堅く、第2層の不在は同一オリジン設計ゆえ born 免疫。ただし Muse 型＝素UA＋JS実行は第1/4層をすり抜けうる唯一の穴＝第2層を入れる“なら”の設計図が本弾で揃った）。**新種P番号なし＝P2への追加観点 第9弾（第44回P28以来 新種なし継続 45〜91）。コードは触っていない。採否・優先度・実装・QAはDaiya／メイン領分。**

## 【2026-10-22・第92回巡回＝ビート1「計測精度の敵」＝住宅プロキシ（borrowed home IP）＝第91回「第2層＝DC-IP帯遮断」の“裏”＝P2への追加観点 第10弾（新種P番号なし・45〜92継続）（目付還流・コード無変更）】

**前提**：以下は**新規P番号を起こさない**。第91回（P2追加観点 第9弾＝クラウド/データセンターIP帯の遮断“作り方”＝遮断リスト自動DL＋キャッシュ＋フォールバック＋VPN許可CIDR＋FCrDNS）への**“裏”の追加観点**。第9弾が「DC-IPをどう弾くか（how）」だったのに対し、第10弾は「**DC-IPでは弾けない住宅プロキシに対し、なぜ挙動（第4層）が本命か／第2層を“住宅まで”広げてはいけない境界**（裏と境界）」。実装照合表（P0–P3済）・P5〜P23・第9弾とは重複させない。既存の「住宅IPには効かない」1行注記（線1378）を2026検知定石で具体化する更新。**コードは触っていない。**

### 【P2 への追加観点 第10弾（裏＝住宅プロキシ・新種ではない）】“住所（IP）で弾く”には構造的な抜け穴（住宅プロキシ）があり、最後に残る本命は第4層の挙動（suspect_bot）＝第2層を住宅回線まで広げると主戦場の正規客を誤遮断する

- **現象（業界の2026検知定石・A/B→traced）**：
  - **IPで弾くのはやめろ**＝Cloudflare は住宅プロキシ検知で「IPブロックは住宅ネットワークの正規ユーザーを誤ブロックするから採らない」と明言。CGNAT（1つの公開IPを近所の多世帯で共有）が追い打ち＝IP単位の遮断は本物客を巻き込む。
  - **ASN種別照合が最も効く単発ルール**＝そのIPが「業者（ホスティング/データセンター）」か「一般消費者ISP」かを外部DBで引く照合は**リクエストヘッダーで詐称できない**。ただし**住宅プロキシは消費者ISP側ASNなので、ASN種別だけでは落ちない**＝第2層の限界。
  - **本命＝1個のIPでなく“1本ずつのリクエスト”を多信号で採点**＝ネットワーク層の不一致＋TCP/TLSスタック指紋＋HTTPヘッダー整合＋セッション挙動を束ね、いきなり遮断でなく段階的に（速度制限→チャレンジ→遮断）。Cloudflare v8 は **IPごとでなくリクエストごと**に採点（botがIPを高速に回すため・展開時に毎時1,700万件の新規“住宅IP”を観測）。
- **現物との突き合わせ（grep再確認）**：app.mjs の bot 判定は **第1層UA（`BOT_UA_RE` 19行）＋第4層の挙動フラグ（`suspect_bot` 262/397/449行）のみ・IP/ASN/CIDR/remoteAddress/x-forwarded 非使用**（`grep -E "ipaddr|cidr|asn|datacenter|remoteAddress|x-forwarded|proxy|residential"` が bot ロジックに0件）。＝住宅プロキシ型エージェント（素UA＋本物ブラウザ＋JS実行＋家庭/モバイル回線のIP）は、第1層UAを素通りし、**仮に第91回の第2層（DC-IP遮断）を足しても“住宅回線なので落ちない”**。**残る唯一の砦は第4層の挙動（`suspect_bot`）**。業界の本命が「IPで弾くな・挙動と指紋で採点しろ」である以上、**Loku が元々“挙動で隔離”しかしていないのは抜け穴でなく業界本命と一致**。かつ17行コメント「ヘッドレス偽装はUAで捕まらない＝`suspect_bot`との二段構え」が、住宅プロキシ／素UAの相手を**設計段階で先回り**していた（第88回の“設計者コメントが新機構を先回り”＝免疫確認の最上級の再演）。
- **対策案（コード無変更・設計材料）**：第91回の第9弾（第2層＝DC-IP遮断）を“もし”入れる場合の**境界を明確化**する。
  - **① 第2層はデータセンターIP限定（住宅/モバイルは除外）＋ASN種別照合で**＝主戦場「広告→LP→LINE」の正規客はモバイルキャリア/家庭回線＝**まさに住宅/モバイルIP**。第2層を“住宅まで”広げると本物の見込み客を bot 扱いで誤遮断する。Plausible/Cloudflare の定石どおり **DC/ホスティングASNだけ**を対象にし、**全弾きでなく `bot-report` に載せて可視化**（現状 `suspect_bot` 思想を踏襲）。
  - **② 第4層（`suspect_bot`）を弱めない／省かない**＝「botは第2層で弾ける」と思い込んで挙動フラグを緩めると、住宅プロキシ越しのAI来訪が“本物の来店客”として滞在秒・スクロール・因果（causal.mjs）に混入し、店主に見せる「見込み客の熱」が水増しされる。**住宅プロキシ型は第4層でしか落ちない**＝挙動が本命。
  - **③ IP単独は“粗いふるい（一次通過）”に過ぎない**（第9弾の規律の継続）＝CGNAT相席/回線切替/住宅プロキシでIPは腐る。第2層は粗く落とすだけ、確定は第4層挙動＋`friend_id`（本人の名乗り）に委ねる。
- **検証方法**：実機E2E（メイン領分・1スタジオ目本番化時・第91回の第2層負のテスト群に追加）。①住宅プロキシ越しの素UA＋本物ブラウザが第1/第2層を素通りし第4層 `suspect_bot` でのみ `bot-report` に落ちるか（挙動＝滞在0/スクロール0/高密度で隔離・迷い/止まり/ムラのある本物客は素通り）②主戦場の正規客（モバイルキャリア/家庭回線＝住宅IP）が第2層で誤遮断されないか（DC-IP限定の確認）③第2層を足しても第4層の判定率が落ちない回帰。
- **見廻り（lp-mimawari）申し送り**：送信元IP/ASN を条件に使う守りは**個人情報・同意の論点**を伴う（住宅IP＝個人回線・proxyware の同意不透明さ・FBI注意喚起の文脈）。第2層採否は法規制面の確認が要る領分。

- **根拠URL**：blog.cloudflare.com/residential-proxy-bot-detection-using-machine-learning/（A・IPで弾くな/per-request採点/毎時1,700万新規住宅IP）／dev.to wantsvibes（B→traced・CGNAT/ASN種別）／spur.us 住宅プロキシ検知（B→traced・ASN所有＋挙動）／fbi.gov 2026 alert（S・proxyware＝端末の出口ノード化）。

## 【2026-10-23・第93回巡回＝ビート2「計測・分析技術」＝TLS握手の指紋（JA4）＝第91回「DC-IP帯遮断」も第92回「住宅プロキシの住所借り」もすり抜ける相手に残る“IPを超える手がかり”＝P2への追加観点 第11弾（新種P番号なし・45〜93継続）（目付還流・コード無変更）】

**前提**：以下は**新規P番号を起こさない**。第91回（第9弾＝DC-IP遮断の“作り方”how）・第92回（第10弾＝住宅プロキシの“裏と境界”）への続きで、第11弾は「**DC-IPでも住宅IPでも落ちない相手に残る“IPを超える手がかり”＝TLS握手の指紋（JA4）**」という**別の層（ネットワーク/TLS指紋）**の追加観点。追記前に本ファイルを全読し、`grep -niE "ja3|ja4|tls指紋|tls fingerprint|handshake|clienthello"` が **bot除外文脈に0件**（既存の「指紋」は第350行＝probabilistic デバイス指紋（クロスチャネル帰属の文脈）／第1109行〜＝Brave farbling＝クライアント側JS指紋APIの免疫確認 の2つだけ＝いずれも層が別）を確認した。実装照合表（P0–P3済）・P5〜P23・第2〜10弾とは重複させない。**コードは触っていない。** 採否・優先度・実装・QA・しきい値はDaiya／メイン領分。

### 【P2 への追加観点 第11弾（IPを超える手がかり＝TLS握手の指紋JA4・新種ではない）】“住所（IP）では落ちない相手（住宅プロキシ／素UA＋本物ブラウザ）”に残る物差しは「握手の癖（JA4）」＝ただし計算はTLS終端（CDN/エッジ）でのみ可能で現物Nodeは自力で持てず、入れる“なら”の芯は「信頼エッジのヘッダーのみ／欠落≠bot／単独で遮断しない・本命は第4層挙動」

- **現象（業界の2026定石・S一次＋A/B→traced）**：
  - **JA4とは**＝接続の最初のTLS握手（`ClientHello`）で、クライアントが「使える暗号の一覧・拡張・対応プロトコル」をどう並べて送るかを短い指紋文字列にしたもの。並びは**ブラウザ/TLSライブラリの作りで決まりユーザーが選べない＝UA文字列のように自由に書き換えられない＝住所（IP）を借りても変わらない**。JA3（Salesforce 2017）が元祖→**Chrome 110（2023初）が拡張順をランダム化**（ossification防止）で壊れ（同じブラウザが毎回別JA3）→**FoxIO が2023年9月に“並べ替えてからhash”するJA4**を出しランダム化に強くした（SHA-256・先頭に読めるプロトコル情報・QUICカバー）。
  - **用途（Cloudflare公式）**＝JA4は**リクエストごとに計算**され custom ruleで **block/challenge/skip**。Signals Intelligence で1つのJA4につき**ブラウザ由来割合・既知bot由来割合・使用ネットワーク数・サイト数**が見え、Workers/originのMLに流せる。**Bot Managementがskipの要求では値が“欠落”しうる（＝欠落≠bot）**。
  - **計算場所（AWS公式ほか）**＝JA4は**TLSを終端する層でのみ計算可能**＝CDN/WAF/LB（AWSはCloudFront・ALB・web ACLログから・**握手に十分な情報がある要求だけ**計算）／`nginx` の `ngx_http_ja4_module`／HAProxy／Envoy／Zeek・Suricata（ミラー）。**originアプリへは要求ヘッダーで渡す**（例：bunny は `CDN-JA4`）。JA4ファミリー＝JA4(TLS)/JA4H(HTTP)/JA4S(server)/JA4T(TCP)。
  - **OSS計測の分担**＝PostHog（公式bot doc）はクライアントJSブロック＋クエリ時分類で**TLS/JA4やproxy/VPN判定はネイティブに無く第三者頼み**／Plausible高度botフィルタは有料クラウド側／Umamiは組み込みbotフィルタの記述なし（`CLIENT_IP_HEADER` のみ）。＝**「アプリ単体はUA＋挙動／ネットワーク層指紋はエッジ」という分担が業界標準**。
- **現物との突き合わせ（grep再確認）**：`app.mjs` のbot判定は**第1層UA（`BOT_UA_RE` 19行）＋第4層の挙動フラグ（`suspect_bot` 262/397/449行）のみ**。`grep -niE "ja3|ja4|tls|fingerprint|clienthello"` は**0件**＝**TLS握手指紋は現物に不在**。かつ `app.mjs` 384行は要求の `user-agent` だけ読む Nodeサーバ＝**TLS握手は手前のエッジが終端済みゆえ、Node自身はJA4を原理的に見られない**。＝住宅プロキシ型（素UA＋本物ブラウザ＝第1層UA素通り・第92回で「住宅IPゆえ仮の第2層も素通り」と確定）に対し、JA4は「UAは書き換えられても握手の癖は書き換えにくい」**ネットワーク層の追加シグナル＝第4層挙動を補強する“第2.5層”**になりうる。ただし**前提＝JA4を吐くCDN/エッジを `collect` の前に置くこと**（今の構成に無ければ使えない＝設計の種どまり）。＝**OSS計測の標準構成と同じ分担＝born健全（“足りない”のではなく“層が違う”）**。
- **対策案（コード無変更・設計材料）**：JA4を“もし”入れる場合の芯＝
  - **① 信頼できるエッジのヘッダーからのみ読む・クライアント詐称コピーを端で剥がす**＝`collect` が外から直接叩ける経路だと、クライアントが `CDN-JA4` を自分で詐称して“本物ブラウザ”に化け隔離をすり抜ける。エッジで上書き/strip した上で、信頼エッジ由来の要求でのみ採用。
  - **② JA4欠落＝botではない**＝握手情報不足でJA4が欠落しうる（AWS明記）。欠落を一律botに落とすと握手が特殊な本物客を数字から消す。
  - **③ 単独で遮断しない・本命は第4層挙動**＝同じJA4を何百万の本物ブラウザが共有（Signals Intelligenceが per-JA4 の「ブラウザ割合/bot割合」を出すのは“指紋は共有される”前提だから）。JA4はあくまで `suspect_bot` の採点に効く**一票**＝hard-blockしない。
  - **④ Nodeアプリ内で無理にTLS/IP判定を足さない**＝TLS終端の手前にいないのでJA4は取れず、`x-forwarded-for` 等の詐称可能ヘッダーをIP判定に使うと偽装される＝“偽の安心”で本命の挙動から目をそらす。JA4が要るなら**エッジ（CDN/nginx/ALB）で計算→信頼ヘッダーでoriginへ**の経路一択。
- **検証方法**：実機E2E（メイン領分・1スタジオ目本番化時・第91/92回の第2層負のテスト群に追加）。①クライアントが `CDN-JA4` 詐称ヘッダーを送っても信頼エッジ由来でなければ無視される（端で剥がす）②JA4欠落の本物客がbot扱いされない③同じJA4を共有する正規ブラウザ群が単独ルールで一括遮断されない（第4層挙動と併せた採点か）④JA4を足しても第4層 `suspect_bot` の判定率が落ちない回帰。
- **見廻り（lp-mimawari）申し送り**：TLS指紋/ネットワーク層識別は「指紋＝ある種の識別子」＝**個人データ・同意の論点**を伴いうる（第92回の住宅IP＝個人回線の論点の延長）。JA4採否は法規制面の確認が要る領分。
- **根拠URL（S/A・当環境はegress遮断ゆえ検索経由・Cloudflare/AWSは公式doc記載を採用）**：
  - Cloudflare Docs「JA3/JA4 fingerprint」（S一次・custom ruleでblock/challenge/skip・skip時欠落）… https://developers.cloudflare.com/bots/additional-configurations/ja3-ja4-fingerprint/
  - Cloudflare Docs「Signals Intelligence」（S一次・per-JA4のブラウザ/bot割合・ネットワーク数/サイト数・Workers/origin ML）… https://developers.cloudflare.com/bots/concepts/signals-intelligence/
  - Cloudflare blog「JA4 Signals」（S・JA3の限界/QUIC非対応/randomization）… https://blog.cloudflare.com/ja4-signals/
  - AWS WAF「JA4Fingerprint」（S一次・CloudFront/ALB・web ACLログ・十分な握手情報がある時だけ計算）… https://docs.aws.amazon.com/waf/latest/APIReference/API_JA4Fingerprint.html
  - bunny.net「JA4 Fingerprinting」（A・`CDN-JA4` ヘッダーでoriginへ・一信号として扱え）… https://bunny.net/docs/cdn/security/ja4-fingerprinting
  - PostHog Docs「Bot and traffic detection」（S・クライアントJSブロック＋クエリ時分類・TLS/proxyネイティブ非対応／DNS遮断＝検索経由trace）… https://posthog.com/docs/web-analytics/bot-detection
  - FoxIO JA4+（一次仕様・未到達＝版/日付は二次複数一致でtrace）… https://github.com/FoxIO-LLC/ja4
  - 現物：`loku-tuning-plugin/handoff-demo/app.mjs`（19/262/384/397/449行・ja3/ja4/tls/fingerprint 0件をgrep確認）
- **優先度**：**低〜中**（現物は第1層UA＋第4層挙動で既に堅く、JA4不在は「Node単体＝TLS終端の手前にいない」ゆえの“層違い”でborn健全＝OSS計測と同じ分担。JA4は**JA4を吐くエッジを前に置く設計判断が出た時だけ**の“第2.5層”候補で、入れても本命は第4層挙動の補助一票）。**新種P番号なし＝P2への追加観点 第11弾（第44回P28以来 新種なし継続 45〜93）。コードは触っていない。**

## 【2026-10-24・第94回巡回＝ビート1「計測精度の敵」へ回し戻し＝離脱計測（P0）の“手前”の盲点＝`location.replace()` リダイレクトはiOS Safariで離脱イベントを一切鳴らさない＝P0への追加観点（新種P番号なし・コード無変更）（目付還流）】

### 【P0 への追加観点（新種ではない・遷移の種類そのものが離脱イベントを消す）】`window.location.replace()` はiOS Safariで `pagehide`/`unload`/`visibilitychange` を1つも発火しない＝P0二段構えの“手前”に空く穴

**前提**：以下は**新規P番号を起こさない**。既存の **P0（離脱時フラッシュ＝`visibilitychange(hidden)`主＋`pagehide`フォールバック・`index.html` 461-476行）** への**追加観点＝将来ガード**。P0既存・P7（bfcache復帰 pageshow/persisted）・P8（prerender活性化遅延）・第56回（pageswap/pagereveal＝クロスドキュメント遷移の合図）は**いずれも「どのライフサイクルイベントを聞くか」**の話。今回は**「特定の“遷移の種類”＝`location.replace` が、そのイベント自体を鳴らさない」**という**手前の層**の観点。**追記前に本ファイル全読**し、`grep -niE "location\.replace|location\.assign|replaceState|履歴置換"` が **0件**（現物SDKも不使用）を確認した。実装照合表（P0-P3済）・P5〜P23・P2追加観点第2〜11弾とは重複させない。**コードは触っていない。** 採否・LP設計指針化・優先度・QAはDaiya／メイン領分。

- **現象（WebKit一次）**：WebKit Bugzilla #275702＝「iOS Safariでは `window.location.replace` による遷移が、ページのライフサイクルイベント（`pagehide`／`unload`／`visibilitychange`）を何ひとつ発火しないように見える」。**デスクトップSafariでは `pagehide`+`visibilitychange`+`unload` が鳴り、iPhone Safariでも `replace` 以外の遷移方法では鳴る**＝**`location.replace` だけがiOSで例外的に“無音”**。報告者の期待は「`replace` 後に `pagehide` が鳴るべき」。
- **裏取り（実装者A）**：計測実装者の技術記事 ctrl.blog「Safari's Beacon API problems」も、Safari（mac/iOS）はページ離脱時に `visibilitychange` を鳴らさないことがあり離脱送信は `pagehide` を使え、と警告＝「離脱の合図はSafariで取りこぼしやすい」という独立裏打ち。
- **現物との突き合わせ（grep確認）**：Lokuの離脱送信は `index.html` 461-476行＝`visibilitychange(hidden)`主＋`pagehide`フォールバック＋`sendBeacon`＋800ms間引き。**現物SDKは `location.replace` を一切使っていない**（`index.html`/`handoff-demo/app.mjs` grep＝離脱系の `location.replace` 0件・`app.mjs` 99行の `.replace` はCSVエスケープで無関係）＝**Loku自身のコードはこの穴を踏まないborn免疫**。
- **ではどこが穴か**：穴は**計測スクリプト（loku-attn.js）が載る“店主のLP”／“LP→LINE誘導の中間ページ”側**にある。実店舗LPの「タップでLINEを開く」ボタンや、広告→LP→LINE誘導の中間ページが **JSの `location.replace()`** でLINEへ飛ばす作りだと、iOS Safari（主戦場）では離脱flushの二段が両方とも鳴らず＝**そのビューの `active_sec`・スクロール・エンゲージメントが最後の瞬間に送られないまま消える**。

**対策案（コードは触らない・採否はDaiya/メイン領分・新種P番号は起こさない）**
1. **LP→LINEの遷移は `<a href>` の通常遷移か、サーバ側302リダイレクトを優先**＝どちらも本物の遷移としてブラウザが `pagehide` を正常に鳴らす（＝P0が効く）。
2. **どうしても `location.replace` を使うなら、呼ぶ直前に明示的に `flush()` を一発撃ってから遷移**（P0のflushを“イベント頼み”でなく“手動一発”で先回りさせる）。
3. 店主LP作成ガイドラインに「離脱直前にLINE等へ飛ばす中間ページはJS `location.replace` を避ける／使うなら明示flush前置」を1行入れる（LP設計の指針＝メイン領分）。

**検証方法（番人/メイン領分）**：P0実機E2Eの負のテストに「`location.replace` 経由の離脱」を1ケース追加＝①店主LPが中間ページで `location.replace` を使う想定で、iOS Safari/LINE内WKWebViewで離脱flushが落ちないか（落ちるなら明示flush前置の回帰）②`<a href>`／サーバ302遷移では `pagehide` 経由でflushが届くか。1スタジオ目本番化時にP0/P7/P8の境界群と同時に。

**根拠URL（S/A・当環境は bugs.webkit.org／developer.mozilla.org とも DNS遮断=ENOTFOUNDゆえ検索/報道取得を独立trace経路として扱う）**
- WebKit Bugzilla #275702「location.replace emits no page lifecycle events on iOS Safari」(S一次→traced・3検索で本文一致・fixed状態は一次未到達＝open前提) … https://bugs.webkit.org/show_bug.cgi?id=275702
- ctrl.blog「Safari's Beacon API problems」(A実装者→traced・Safariは離脱時 visibilitychange を鳴らさないことがある→pagehide推奨) … https://www.ctrl.blog/entry/safari-beacon-issues.html
- MDN「Location: replace()」(S一次・履歴に新エントリを作らず現在のを置換) … https://developer.mozilla.org/en-US/docs/Web/API/Location/replace
- 現物：`loku-tuning-plugin/index.html` 461-476行（P0 flush）／`handoff-demo/app.mjs`（location.replace 0件をgrep確認）

**優先度**：**中**（現物はborn免疫だが、穴が“店主LP/導線の作り方”側にあり、落ちるのが「LINEへ進んだ＝最も関心が高い群」＝逆相関バイアスで優良導線を誤判定しうる＝影響の“質”が悪い。実装は軽い＝LP設計指針＋明示flush前置）。**新種P番号なし＝P0への追加観点（第44回P28以来 新種なし継続 45〜94）。コードは触っていない。**

## 【2026-10-25・第95回巡回＝ビート2「計測・分析技術」へ振り戻し＝なぜLokuは `IntersectionObserver`（画面に出たかを測るブラウザ標準API）を使わないのか＝P8／P12 への追加観点（設計判断の明文化・新種P番号なし・コード無変更）（目付還流）】

**前提**：以下は**新規P番号を起こさない**＝第44回P28以来の新種なし継続（45〜95）。既存の **P8（可視・注視ゲート＝`document.visibilityState==='visible'&&hasFocus`＋箱の coverage/centerY 判定）／P12（可視復帰の時計取り直し＝放置タブ水増し防御）** への**追加観点＝設計判断の裏書き**。テーマは第94回宿題#1「第94はB1（location.replace/P0）主役ゆえ次はB2へ」に従いビート2（計測・分析技術）へ振り戻し、「“画面に出たか”を測るブラウザ標準API＝`IntersectionObserver` を、Lokuがなぜ使わず自前の重い `tick()` ループを採るのか」という設計根拠を一次（MDN/web.dev）で明文化する。**追記前に本ファイル全読＝P0〜P29＋P35（P4/P24/P25欠番）を grep し、`IntersectionObserver` が本ファイルに0件**（＝標準APIを名指しで「なぜ使わないか」を記したノートは未存在）を確認。4ゲートの機構自体（line13・P12・P8）とは別物＝「機構の説明」でなく「標準代替APIを採らない根拠」という未接触facet。第87回起源（MRCビューアビリティ＝“何を見られたと数えるか”の基準・現物 COVER_GATE=0.5 の祖先）とも別レイヤー（基準↔それを安く測る道具API）。**コードは触っていない。** 採否・リファクタ判断・優先度・QAはDaiya／メイン領分。

### 【P8／P12 への追加観点・第95回巡回（2026-10-25）／`IntersectionObserver` は“幾何（画面に何%出たか）”しか返せず4ゲートを一つも表現できない＝Lokuが標準APIを捨てて `tick()`＋`getBoundingClientRect()` の重い自前方式を採るのは“読んだ”を守る意図的な設計＝「軽量化でIO単体へ素朴に置換」は計測の意味を壊す歯止め】新種P番号なし

- **現象（S/A→traced＝標準APIの返すもの/返せないもの）**：
  - `IntersectionObserver` は「ある要素がビューポートにどれだけ重なったか」を**非同期・メインスレッド非ブロッキング**で通知するブラウザ標準API。`IntersectionObserverEntry.time`（重なり変化時刻のDOMHighResTimeStamp）で**「入った時刻」と「出た時刻」の差＝“画面に出ていた秒数”は算出できる**。`threshold`（例：50%以上重なったら通知）で“どれだけ出たら数えるか”も指定できる（MRCの50%基準もここで表現可能）。
  - **だがIOが知っているのは“幾何（画面に出ているか）”だけ**＝(a)そのタブが前面か・ウィンドウにフォーカスがあるか／(b)客が操作中か放置か／(c)ゆっくり読んでいるか猛スクロールで通過中か——**いずれも関知しない**。裏タブ放置・猛スクロール通過・上の空でも、幾何的に画面内なら「出ている」と数える。
- **現物確認（目付がgrep＋読み・過剰批判はしない・“既に正しい部分”を切り分け）**：
  - **`index.html` grep＝`IntersectionObserver` 0件**＝Lokuは標準のビューアビリティAPIを**意図的に使っていない**。代わりに `tick()`（index.html 342-367行＝`TICK=200`ms の自前ループ）で毎回 `getBoundingClientRect()` を読み、箱の `activeView` を**「`coverage>=COVER_GATE`（0.5＝幾何）」かつ「`activeGate`（`visibilityState==='visible'&&hasFocus`＝可視前面／`now-lastActivity<IDLE_MS`＝25秒無操作停止）」かつ「`slow`（`velSmooth<VEL_STOP`＝650・低速スクロール）」かつ「中央ゾーン（`ZONE_LO=0.12`〜`ZONE_HI=0.90`）」の4条件が全部そろった時だけ**加算（356-362行・289行に定数）。＝**IOの「幾何1条件」に対し、Lokuは「幾何＋前面＋操作＋低速＋中央」の多段ゲート**。
  - ＝Lokuが標準APIをあえて使わないのは“知らなかった/手抜き”ではなく、**「見た」と「読んだ」を分けるための意図的設計**。IOは軽く正確だが幾何しか返せないため、乗り換えると engagement（読了率）＝温度感タグ発火の分子が「画面に出た＝読んだ」に退化する。現行 `tick()`＋`getBoundingClientRect()` は毎tickにレイアウト計算を強いる“重い道”だが、その重さと引き換えに4ゲートを表現できている。
- **対策案＝“維持すべき現行設計”のガード観点（コードは触らない・採否はDaiya／メイン領分・新種P番号は起こさない）**：
  - **(a) 歯止めの明文化**：**将来“軽量化/省電力”目的で `IntersectionObserver` 単体へ素朴に置き換えると、裏タブ放置・猛スクロール通過・25秒無操作・上の空の客まで「読んだ」に混ざり、engagement が一律水増し→素通り客が「検討度が高い」と誤タグ付け→店主の初回メッセージ空振り**（P12＝旧Universal Analyticsの放置タブ込み滞在水増しと同型）。
  - **(b) 乗り換える“なら”の設計図**（優先度 低・足さない限り現行で健全）：IOは**幾何層だけ**に使い（off-main-thread/getBoundingClientRectの毎tick reflow を軽減できる利点は本物）、**4ゲートのうち行動側（前面/操作/低速/中央ゾーン）は従来どおりアプリ側で判定して AND を取る**＝「IOで幾何、ゲートは据え置き」のハイブリッドならengagementの意味を壊さない。**IO単体への全面置換は不可**。
  - **(c) 恒久教訓**：**標準APIが肩代わりできるのは“幾何”まで＝計測の“行動ゲート（前面/操作/低速/中央）”はアプリ側の責務**。便利な標準APIがあるほど「とりあえずIOで」で済ませて行動ゲートを忘れる実装が増える＝Lokuの重い自前方式は“最適化で削る対象”でなく“守るべき資産”。
- **検証方法（番人/メイン領分・1スタジオ目本番化時・P8/P12/P7の境界テスト群で）**：①裏タブ放置/猛スクロール通過/25秒無操作の疑似来訪で `activeView` が加算されない負のテスト（現行 `tick()` で守られていること）②もし将来IO導入時は「幾何＋前面＋操作＋低速＋中央」の全ゲート通過時のみ加算される後方互換③P12の可視復帰リセットと二重に働かないか。
- **根拠URL（S/A・当環境は developer.mozilla.org／web.dev とも DNS遮断=ENOTFOUNDゆえ検索経由trace・複数検索で本文一致確認）**：
  - MDN「Intersection Observer API」 https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API （S一次→traced・非同期/宣言的/threshold/メインスレッド非ブロッキング）
  - MDN「IntersectionObserverEntry: time property」 https://developer.mozilla.org/en-US/docs/Web/API/IntersectionObserverEntry/time （S一次→traced・重なり変化時刻＝入退場差で可視秒算出）
  - web.dev「IntersectionObserver is coming」 https://web.dev/articles/intersectionobserver （A→traced・毎スクロールtickで測り直す旧習をなくしメインスレッド負荷を下げる＝発明の動機）
  - 現物: loku-tuning-plugin/index.html 289行（`COVER_GATE=0.5,ZONE_LO=0.12,ZONE_HI=0.90,VEL_STOP=650,IDLE_MS=25000,TICK=200`）・342-367行（`tick()` 4ゲート＝IO不使用の自前ループ）・`IntersectionObserver` grep 0件（2026-10-25確認）
- **優先度**：**低**（現物は4ゲートで既に堅く、IO不使用は“読んだ”を守る意図的設計＝born健全。本弾は将来のIO置換事故を防ぐ“設計歯止めの明文化”）。**新種P番号なし＝P8／P12への追加観点（第44回P28以来 新種なし継続 45〜95）。コードは触っていない。採否・優先度・実装・QAはDaiya／メイン領分。**
- **非重複メモ**：`IntersectionObserver` 本ファイル0件（grep確認）＝名指しの「なぜ使わないか」ノートは未存在。4ゲート機構の説明（line13・P8・P12）とは別＝「標準代替APIを採らない根拠」。第87回起源（MRCビューアビリティ＝基準）とも別レイヤー（基準↔測る道具API）。※Web Bot Auth（Google agent.bot.goog・第95回答え合わせ宿題#3）は**還流を書かない判断**＝P2/P23名簿は第8〜11弾で厚く、署名検証はエッジの仕事・現状は設計の種どまり・本命は第4層挙動＝既存射程内（第94回「書かない還流も正解」の継続）。

---

## 追加観点（2026-10-26・目付第96回巡回からの還流）＝ビート1「計測精度の敵」＝SPAの“ソフトナビ”は離脱イベント（pagehide/visibilitychange）を鳴らさず離脱フラッシュ（P0）に“ビューの切れ目＝送信点”が存在しない＋その検知手段 Navigation API（navigateイベント）が主戦場 iOS Safari 26.2＋へ到達（2026-01 Baseline）＝P0 への追加観点・新種P番号なし（コード無変更）

**前提**：以下は**新規P番号を起こさない**。ビート1「計測精度の敵」＝離脱計測(P0)の未接触facetを拾い、既存の **P0（離脱二段 visibilitychange(hidden)主/pagehideフォールバック）** への**追加観点（将来ガード）**に留める。**追記前に本ファイル全読**し、第83回ノート（2026-10-13・Soft Navigations Detection API＝P7/P8/P15）・第94回ノート（2026-10-24・`location.replace` 無音＝P0）・第95回ノート（IO不使用＝P8/P12）と**重複させない**ことを確認：**第83は「自動PV膨張/UTM化け＝数え方（P7/P8/P15）」の面**／**第94は「`location.replace` という遷移の“種類”が離脱イベントを消す（P0の手前）」**／**今回は「SPAソフトナビでは離脱イベントの発火前提そのものが無い＝P0の送信点が存在しない（別facet）」＋「検知手段 Navigation API の iOS主戦場到達という前提更新」**。**コードは触っていない。** 採否・優先度・実装・QAはDaiya／メイン領分。

### 【P0 への追加観点・第96回巡回（2026-10-26）／SPAソフトナビには離脱フラッシュの送信点が無い＝Lokuは単一文書LPでborn免疫・穴は店主LPのSPA化時のみ・検知手段は Navigation API が iOS 26.2＋到達で“実装可能な選択肢”へ格上げ】新種P番号なし

- **現象（機構＝標準の仕組み／A実装者・ベンダ一次で明文）**：`pagehide`・`visibilitychange(hidden)` は**「文書が隠れる/破棄される」瞬間に鳴る退場センサー**。SPAのソフトナビ（`history.pushState`/`replaceState`/`popstate` による同一文書内のルート切替）は**文書を再読み込みしない（同じ文書のままURL/表示だけ差し替え）**＝**離脱イベントは1つも鳴らない**。＝**Lokuの離脱二段(P0)は「客が本当に文書を離れる/タブ背面化」には今まで通り効くが、「1文書内でビューA→Bへソフトナビした時」には一度も鳴らない**。第94回「`location.replace` が離脱イベントを消す」はP0の“手前”の穴だったが、今回は**同じP0の「ビューの切れ目＝送信点がそもそも存在しない」別の穴**。
- **現物との突き合わせ（Lokuはborn免疫）**：主戦場LPは**1枚の静的HTML文書**（index.html・クライアントルータ無し）。**`pushState`/`replaceState`/`popstate`/`hashchange`/`Navigation` API 使用いずれも0件（grep確認・2026-10-26）**＝ソフトナビが発火しない土俵。かつ滞在計測は**離脱フラッシュ非依存の `tick()`（342-367行・200msごとの実クロック積み）**＝P1（受け口の単調増加マージ）とあわせ**文書が切れなくても箱の滞在値は失われず巻き戻らない**。＝**今回の病気に構造的に免疫**。穴は**店主LPがSPA（フレームワーク製の多ビュー構成）だった場合のみ**。
- **前提更新（検知手段が主戦場に到達）**：**Navigation API（`navigate`イベント）が Safari/iOS 26.2（2025-12出荷）で対応・2026-01に Baseline Newly Available 入り**（caniuse S一次／InfoQ 2026-05 A）。`navigate` は**同一文書内のURL変更（pushState・戻る/進む）を1箇所のリスナーで受け取れ**、`navigateEvent.hashChange` で**ページ内アンカー移動を除外**できる。従来この検知はChrome専用＝iOS主戦場では自前の history監視の継ぎ接ぎしか無かったが、**いまLINEアプリ内ブラウザのエンジン（WKWebView＝OSのWebKit）の新しめiOS端末で素で使える**。＝第83ノートの「Chrome専用の将来ガード」が**iOS到達で“実装可能な選択肢”へ格上げ**。限界＝クロスオリジン/クロス文書は横取り(intercept)不可（イベントは鳴る）・**旧iOS(26.2未満)は非対応＝history監視＋popstateのフォールバックが要る**。
- **根拠URL（S/A）**：
  - One Dollar Stats「SPA tracking」（A→traced・クライアント側ナビは新HTML文書を読み込まずvisibilitychangeを起こさない＝自前でhistory.pushState/popstateを監視）: https://docs.onedollarstats.com/spa
  - Fliplet Analytics「SPA」（A→traced・history.pushState/replaceStateを上書きしpopstate/hashchangeを聴く＝旧習の実物）: https://developers.fliplet.com/API/fliplet-analytics-spa
  - Philip Walton（Google・web-vitals作者）「How We Track Pageviews Is All Wrong」（A→traced・visibilitychangeが信頼できる離脱信号・SPAは遷移ごとに手動でPVを数える要）: https://philipwalton.com/articles/how-we-track-pageviews-is-all-wrong/
  - Chrome for Developers「Modern client-side routing: the Navigation API」（S一次→traced・navigateイベント/hashChangeフラグ/intercept/クロスオリジン不可）: https://developer.chrome.com/docs/web-platform/navigation-api
  - caniuse「Navigation API」（S一次→traced・Safari/iOS 26.1以前非対応・26.2以降対応）: https://caniuse.com/mdn-api_navigation
  - InfoQ（2026-05）「Navigation API … Baseline Newly Available」（A→traced・2026-01に主要ブラウザで利用可能）: https://www.infoq.com/news/2026/05/navigation-api-browser/
  - 現物: loku-tuning-plugin/index.html 342-367行（`tick()` 離脱非依存の実クロック積み）・475-476行（P0離脱二段）・history系grep 0件（当環境は developer.chrome.com／developer.mozilla.org／bugs.webkit.org とも DNS遮断＝検索経由trace・複数独立ソースで機構/到達状況一致確認）
- **対策案＝前方ガード（コード無変更・将来SPA店主LP対応時のレビュー観点／採否・実装・QAはDaiya/メイン領分）**：店主LPがSPAで**かつ「ビュー単位の読了スナップショットを残したい」設計へ寄る場合のみ**——
  1. **離脱イベント待ちにしない**：ビュー境界の送信点を**Navigation API `navigate`（`hashChange` 除外）**に置く（対応iOS/Chrome）。P0の離脱二段は**本当の離脱/タブ背面化**用に温存（二重の役割を混ぜない）。
  2. **非対応端末のフォールバック**：旧iOS(26.2未満)は `history.pushState`/`replaceState` の自前監視＋`popstate` の二段。第6回P7補遺の **Plausible PR#5082型バグ（SPA重複防止ガードが bfcache復帰を握り潰す）**を踏まないよう、ソフトナビ検知と bfcache復帰(P7 pageshow/persisted)を**切り分ける**。
  3. **第83の P7/P8/P15 ガードと併走**：ビュー跨ぎを「別来訪(P15)」にしない・初回UTM/anon_idの先着固定を保持（第83ノート参照・重複記述しない）。
- **検証方法**：将来SPA化の負のシナリオで（番人/メイン領分・1スタジオ目本番化時・P0/P7/P8/P15境界テスト群で）①疑似ソフトナビで `pagehide`/`visibilitychange` リスナーが発火しないこと（＝離脱頼み設計が静かに穴になる再現）②Navigation API 対応端末では `navigate`（hashChange除外）、非対応では history監視＋popstate のフォールバックで、ビュー単位スナップショットが過不足なく送られる後方互換③box滞在がビュー切替で巻き戻らない（P1 maxマージ）。現状の単一文書LPでは①〜③いずれも発生せず（免疫）を後方互換として確認。
- **優先度**：**低（将来ガード）**。現状の単一文書LPではソフトナビ不発火＋離脱非依存の実クロック積みゆえ実害なし＝今は設計メモ＋番人への「LPがSPAか単一文書かの確認／対応iOSは navigate が使える前提の共有」申し送り止まり。**新種P番号なし＝P0 への追加観点（第44回P28以来 新種なし継続 45〜96）。コードは触っていない。** 起源（origins.md #95件目・通し96回 記録済）＝なぜ Navigation API は pushState/popstate があるのにわざわざ生まれたか。**判断はDaiya。**

## 追加観点（2026-10-27・目付第97回巡回からの還流）＝ビート2「計測・分析技術」＝SPAの“画面別の速度/体感”を測る Soft Navigations（navigationId）が experimental→<u>正式出荷</u>（Chrome 151／web-vitals v6／CrUX実験指標）＝第83の“将来ガード”の版動更新／ただし Chrome・Edge専用＝主戦場 iOS/WebKit 未到達＝第96（Navigation API=navigate が iOS到達）とは逆の到達非対称＝P7／P8 への追加観点・新種P番号なし（コード無変更）

**前提**：以下は**新規P番号を起こさない**＝第44回P28以来の新種なし継続（45〜97）。既存の **P7（bfcache/復帰の新ビュー計上・pageshow/persisted）／P8（先読み prerender 活性化までの初期化遅延）** と、**第83回ノート（2026-10-13・Soft Navigations <u>Detection</u> API＝experimental・将来ガード＝P7/P8/P15 の“数え方”）／第96回ノート（2026-10-26・Navigation API=`navigate` の iOS 26.2＋到達＝P0 の“送信点/routing側”）** への**追加観点（版動更新＋到達の非対称）**に留める。**追記前に本ファイル全読**し、`web-vitals`／`navigationId`／`CrUX`／`soft nav` の既存言及（線672〜677＝web-vitals の“復帰境界を信用しない”設計＝P12文脈／線2244〜2263＝第83 Soft Navigations Detection API＝P7/P8/P15）と**重複させない**ことを確認：**第83は「Detection API の<u>存在</u>＝experimental・自動PV膨張/UTM化けの数え方（P7/P8/P15）」／第96は「<u>navigate</u> イベント＝切れ目を掴む側（routing）が iOS到達・P0送信点」／今回は「掴んだ切れ目で<u>速度/体感を測る</u>側（Soft Navigations CWV＝navigationId／web-vitals v6／CrUX）が<u>出荷された</u>＋それが Chrome/Edge専用＝iOS主戦場に来ていない非対称」**という、版動＋到達層の別facet。**コードは触っていない。** 採否・優先度・実装・QA・しきい値はDaiya／メイン領分。

### 【P7／P8 への追加観点・第97回巡回（2026-10-27）／Soft Navigations CWV（navigationId＝遷移ごとの速度割り直し）は Chrome 151/web-vitals v6 で出荷されたが Chrome・Edge専用＝iOS主戦場に来ていない＝SPA店主LPのper-view計測は navigate 境界＋自前tick()で割るべきで web-vitals ソフトナビCWVに頼ると iOS客ぶんが“ページ全体合算”に化ける】新種P番号なし

- **現象（版が動いた＝experimental→出荷／S一次→traced＋A実装者一致）**：ブラウザの体感速度計測に**遷移ごとの通し番号 `navigationId`** が入り、速度指標（LCP＝最大の中身が出るまで／INP＝操作への反応／CLS＝レイアウトのガタつき）を**本物の読み込みもSPAの擬似遷移も“1遷移＝1画面”単位で割り直せる**ようになった（例えると：デパートの“体感アンケート”が、来店1回ぶき1枚しか集計できなかったのが、客が各階へ移るたび「その階ぶきの1枚」に割り直せる形へ）。第83回時点では「Chromeで実験中（origin trial）・将来ガード」だったが、今回**版が動いて出荷**：**Chrome 151安定版（2026-07-28）が `soft-navigation`/`interaction-contentful-paint` の新 PerformanceObserver エントリを追加／計測の定番ライブラリ `web-vitals` v6.0.0（2026-07-21）が「ブラウザ対応時はソフトナビ指標も測る」を追加（v6.0.1=07-27 で PerformanceObserver 非対応環境のエラー防止・v6.1.0=08-05 で LCP帰属バッファ）／CrUX（Googleの体感速度DB）が 2026-10-13 にソフトナビ込みの LCP/INP/CLS を<u>実験指標</u>として公開（正式昇格は2027-05目標・それまで検索順位用の正式スコアは不変）**。
- **決定的な限界＝到達ブラウザ（第96との逆の非対称）**：Soft Navigations CWV（soft-navigation エントリ／web-vitals v6 のソフトナビ機能）は**Chrome 151＋／Edge 151＋のみ＝Safari／iOS／WebKit には今日時点で来ていない**（Calibre・開発者docs）。＝**主戦場（LINE内WebView＝iOS WKWebView）ではこの“画面別に速度/体感を割る”機能が丸ごと存在しない**。これは第96回で確認した **Navigation API（`navigate` イベント＝切れ目を<u>掴む</u>側/routing）が iOS 26.2＋へ到達済**とは**逆の非対称**＝「切れ目を掴む側はiOSへ来たが、掴んだ切れ目で速度を測る側（CWV）はiOSへ来ていない」。
- **現物との突き合わせ（Lokuはborn免疫）**：主戦場LPは**1枚の静的HTML文書**（index.html）＝ソフトナビを起こさない土俵。かつ滞在・読了は**CWV/web-vitals 非依存の自前 `tick()`（342-367行・200msごとの実クロック積み）**＝`navigationId`/soft-navigation エントリに一切依存しない（`grep -niE "web-vitals|navigationId|soft.?navigation|PerformanceObserver|LCP|INP|CLS"` が計測ロジックに0件・2026-10-27確認）。＝**この新機構に依存していない＝born免疫**。穴は**店主LPが将来SPA化し「画面別の体感速度／読了を測りたい」設計へ寄った場合のみ**。
- **根拠URL（S/A）**：
  - developer.chrome.com「Measuring soft navigations / soft navigations docs」（S一次→traced・Chrome 151 で soft-navigation/interaction-contentful-paint エントリ・navigationId・CrUX実験指標・当環境 DNS遮断ゆえ検索スニペットでtrace）: https://developer.chrome.com/docs/web-platform/soft-navigations
  - GoogleChrome/web-vitals CHANGELOG（A→traced・v6.0.0=2026-07-21 Soft Navigation support／v6.0.1=07-27／v6.1.0=08-05／includeProcessedEventEntries 既定 false 化）: https://raw.githubusercontent.com/GoogleChrome/web-vitals/main/CHANGELOG.md
  - csswizardry「Native SPA metrics have arrived」（2026-08・A）: https://csswizardry.com/2026/08/web-perf-wednesday-003-native-spa-metrics-have-arrived/
  - salt.agency「Why the Soft Navigations API Enables Better SPA CWV Auditing」（A→traced・各遷移に一意 navigationId・LCP/INP/CLS を再帰属）: https://salt.agency/blog/why-the-soft-navigations-api-enables-better-spa-core-web-vitals-auditing/
  - relevantaudience「Chrome adds soft-nav CWV to CrUX」（2026-10-13・A→traced・正式昇格2027-05目標・Search Consoleは昇格後に切替）: https://www.relevantaudience.com/seo/chrome-crux-experimental-soft-navigation-core-web-vitals/
  - Calibre changelog「Soft navigations」（A・ブラウザ対応=Chrome 151+/Edge 151+＝field data限定）: https://calibreapp.com/changelog/archive/2026/07-soft-navigations
  - PostHog posthog-js 1.411.0（2026-08-04・A→traced・`capture_performance:{__preview_web_vitals_soft_navs:true}` でソフトナビ単位に計測窓を仕切り直す＝stable web-vitals 6.x をpin・Chrome実験API依存ゆえプレビュー扱い）
  - 現物: loku-tuning-plugin/index.html 342-367行（`tick()` 実クロック積み・CWV非依存）・web-vitals/navigationId 系 grep 0件
- **対策案＝前方ガード（コード無変更・将来SPA店主LP対応時のレビュー観点／採否・実装・QAはDaiya/メイン領分）**：店主LPがSPAで**かつ「画面別（per-view）の体感速度／読了を測りたい」設計へ寄る場合のみ**——
  1. **per-view の“割り方”は navigate 境界＋自前 tick() を主に**：第96回で確認した通り **Navigation API `navigate`（`hashChange` 除外）は iOS 26.2＋へ到達済**＝ビュー境界を主戦場でも素で掴める。画面別の滞在/読了は**自前 `tick()` を navigate 境界で仕切り直す**方式で割る（CWV非依存＝端末差が出ない）。
  2. **web-vitals のソフトナビCWVを“per-view計測の土台”にしない**：soft-navigation エントリ／web-vitals v6 のソフトナビ機能は**Chrome/Edge専用＝iOS主戦場で機能しない**。これを画面別の読了/体感の主軸に据えると**Android/PC客は画面別に割れ、iOS客（主戦場の大半）だけ割れず“ページ全体合算”に化ける＝端末で物差しが違うまだら集計**。CWVは**速度のモニタ用途（補助）**に留め、店主に見せる画面別の成績表の母数には混ぜない。
  3. **第83/第96ガードと併走（重複記述しない）**：ビュー跨ぎを「別来訪(P15)」にしない・初回UTM/anon_idの先着固定を保持（第83）／P0離脱二段は本当の離脱/タブ背面化用に温存（第96）。
- **検証方法**：将来SPA化の負のシナリオで（番人/メイン領分・1スタジオ目本番化時・P0/P7/P8/P15境界テスト群で）①Chrome/Edge では soft-navigation エントリで画面別CWVが割れるが、**iOS Safari/WKWebView では soft-navigation エントリが出ず web-vitals ソフトナビ機能が無効＝画面別が“ページ全体合算”へ落ちる**ことの再現（端末差のまだら集計が起きる負のテスト）②`navigate`＋自前 tick() で割った画面別の滞在/読了は iOS/Chrome とも端末差なく揃うこと③現状の単一文書LPでは①②いずれも発生せず（CWV非依存で免疫）を後方互換として確認。
- **優先度**：**低（将来ガード・版動更新）**。現状の単一文書LP＋CWV非依存の自前 tick() ゆえ実害なし＝今は設計メモ＋番人への「LPがSPAか単一文書かの確認／per-view計測は navigate＋tick() で割る・web-vitals ソフトナビCWVはiOSで割れない前提の共有」申し送り止まり。**新種P番号なし＝P7／P8 への追加観点（第44回P28以来 新種なし継続 45〜97）。コードは触っていない。** 起源（origins.md #96件目・通し97回 記録）＝なぜ navigationId（1ページの数え方の振り直し）が要るようになったか＝「1読み込み＝1ページ＝成績1組」の最古の前提がSPAで壊れたから。**判断はDaiya。**


## 追加観点（2026-10-28・目付第98回巡回からの還流）＝ビート1「計測精度の敵」＝INP（Interaction to Next Paint）は“操作の反応の速さ”を測るCore Web Vitalであって滞在/読了/関与を測らない＋フィールド値の源 CrUX は Chrome専用＝主戦場 iOS Safari/LINE内WebView に構造的不在＝P12／P6／P8 への追加観点・新種P番号なし（コード無変更）

**前提**：以下は**新規P番号を起こさない**＝第44回P28以来の新種なし継続（45〜97）。既存の **P12（可視復帰の時計取り直し＝放置タブ水増し防御・`active_sec` の芯）／P6（到達最大スクロール深度 `max_scroll_pct`）／P8（可視・注視ゲート）** への**追加観点＝設計判断の裏書き（将来ガード）**に留める。テーマは第97回宿題#1「第97はB2（Soft Navigations CWV）主役ゆえ次はB1（計測精度の敵）へ」に従いビート1へ振り戻し、未踏サブ候補(c)「INP（Interaction to Next Paint）が離脱/滞在計測に与える影響」（第87回から宿題候補に挙がり続けた未踏の鉱脈）を直撃。**追記前に本ファイル全読**し、`INP`／`interaction to next paint`／`CrUX` の既存言及と**重複させない**ことを確認：**`INP`（メトリクス名としての独立項目）は本ファイル0件（grep確認・`fid`/`friend_id` の "FID" 誤検出を除く）／`CrUX` は第97回ノート（線2627前提・Soft Navigations CWV＝navigationId の文脈）でのみ既出＝INPを「応答性CWVであって関与ではない」「CrUX=Chrome専用で主戦場iOS構造的不在」として記したノートは未存在**。第95回ノート（IO=幾何しか返せず4ゲート不可＝標準APIを採らない根拠）・第97回ノート（Soft Nav CWV＝遷移別に“速度”を割る・出荷×iOS未到達）とは別facet＝**第95は「標準APIが“読んだ”を測れない」／第97は「CWVが“遷移別の速度”を測る・iOS未到達」／今回は「CWVの1項目 INP が“操作の反応の速さ（応答性）”を測るのみで“読んだ/留まった（関与）”を1秒も測らない＋その土台 CrUX が Chrome専用で主戦場iOSに1件も入らない二重の構造的不在」**。**コードは触っていない。** 採否・リファクタ判断・優先度・QAはDaiya／メイン領分。

### 【P12／P6／P8 への追加観点・第98回巡回（2026-10-28）／INP（応答性CWV）は“読んだ/留まった”を測らない＝Lokuの `active_sec`(P12)／`max_scroll_pct`(P6)／4ゲート `tick()` と直交・CrUX=Chrome専用でiOS主戦場に構造的不在＝「CWVが良い＝良いLP」の混同と「INPで主戦場LPの体感を評価」の空集合を同時に塞ぐ設計歯止め】新種P番号なし

- **現象（何者か）**：INP（Interaction to Next Paint）は Google の Core Web Vital の1つで、**2024-03-12 に FID（First Input Delay）を正式に置き換えた**。測るのは **click/tap/keyboard 操作の「入力→次の描画」までの遅延**（input delay＋processing＋presentation）を来訪全体で観測し、**最悪の操作の値（外れ値除く）を代表値として報告**する＝good ≤200ms／改善要 200〜500ms／poor >500ms（実ユーザのフィールド値の75パーセンタイル）。**つまりINPは「操作が速く反応したか（応答性・responsiveness）」を測るのであって、「客が読んだ／留まった／検討した（関与・engagement／滞在）」は1秒も測らない**。さらに**INPのフィールド値の唯一の公開源は CrUX（Chrome User Experience Report）＝Chrome専用**：対象は Windows/mac/ChromeOS/Linux のデスクトップChrome と Android Chrome（使用統計ON・履歴同期・パスフレーズ無しの条件下）のみで、**iOS版Chrome・Android WebView・Edge等Chromium系・Safari・Firefox は一切寄与しない**。＝**Lokuの主戦場（広告→LP→LINE のトラフィックの大半＝iOS Safari／LINE内WKWebView）は、そもそもCrUXに1件も入らず、INPのフィールド値が構造的に存在しない**（例えると：INPは「店の自動ドアが客の手にどれだけ早く反応して開いたか」を測る物差しで、「客が店内で何分商品を眺めたか＝買う気」は測らない。しかもその“反応速度の記録”を取っているのは Google印のレジ（Chrome）だけで、主戦場で大多数を占める Apple印のレジ（iOS Safari）の客は記録に一切残らない）。
- **現物確認（目付がgrep・2026-10-28）＝Lokuは滞在/読了を自前計測＝CWV非依存**：`index.html`・`handoff-demo/app.mjs` に **`web-vitals`／`INP`／`PerformanceObserver`／`event-timing`／`first-input` の依存は0件**（grep確認）＝**LokuのengagementはCWV/INPに一切依存していない**。滞在/読了の芯は `index.html` の自前 `tick()`（`TICK=200`ms・289行）で、`active=(document.visibilityState==='visible')&&hasFocus&&(Date.now()-lastActivity<IDLE_MS)`（381行・`IDLE_MS=25000`）の**4ゲート（可視＋前面＋非アイドル25秒＋速度/被覆 `COVER_GATE=0.5`/`VEL_STOP=650`）**を通った時だけ実クロック `dt` を積み、`active_sec`（466行）として送る。読了は `max_scroll_pct`（P6）。＝**「操作の反応の速さ（INP）」ではなく「実際に見て留まった秒（active_sec）」を測る設計＝INPとは測る対象そのものが直交**。
- **根拠URL**：
  - INP定義・FID置換（2024-03-12）・good≤200ms＝Google一次（developers.google「Introducing INP」/ web.dev「INP」・当環境DNS遮断ゆえ検索スニペットでtrace）https://developers.google.cn/search/blog/2023/05/introducing-inp ／ https://web.dev/articles/inp （S→traced）
  - CrUX=Chrome専用・iOS/WebView/Edge/Safari/Firefox除外＝Google一次（developer.chrome.com「Overview of CrUX」methodology・DNS遮断ゆえtrace）https://developer.chrome.com/docs/crux/about （S→traced）／ 独立整理：https://debugbear.com/blog/firefox-safari-web-vitals （A→traced）
  - 現物：loku-tuning-plugin/index.html（`tick()` 342行・`TICK=200`/`IDLE_MS=25000` 289行・4ゲート 381行・`active_sec` 466行）・handoff-demo/app.mjs（web-vitals/INP/PerformanceObserver grep 0件）
- **対策案（将来ガード＝採否はDaiya/メイン領分）**：
  - **(a) 混同の歯止めの明文化**：店主/実装者/レポートの用語整理で **「INP（および CWV 全般）は“入口のもたつき対策＝応答性”であって、Lokuの engagement／読了／検討度の KPI ではない」** を1行の注記として持つ。SEO/Google 筋から「INPを良くして」と来た時に、**それをLokuの関与KPI（`active_sec`/`max_scroll_pct`/4ゲート）と取り違えて“CWV満点＝良いLP”と誤読しない**ための用語ガード（第95回「IO単体へ素朴置換＝計測の意味を壊す」歯止めと同群＝“標準/CWV系メトリクスに関与計測を肩代わりさせない”）。
  - **(b) 主戦場不在の明示**：仮に将来「店主LPのINP/CWVを監視したい」要望が出ても、**主戦場（iOS Safari/LINE内WebView）はCrUXに寄与しない＝INPのフィールド値が構造的に存在しない**ため、INPで主戦場LPの体感を評価するのは**主戦場では空集合**と先に釘を刺す（＝第97 Soft Nav CWV「Chrome/Edge専用でiOS未到達」と同じ“測る側CWVがiOSに来ない”非対称の別メトリクス版）。ラボ計測（WebPageTest等の合成）でINPを参考値に使うのは可だが**フィールドKPIには据えない**。
- **検証方法（番人/メイン領分・1スタジオ目本番化時・P12/P6/P8 の境界テスト群で）**：①`active_sec` が INP/CWV のAPI（`PerformanceObserver`/`event-timing`）を一切参照せず自前 `tick()` だけで積まれる回帰（現行の設計が守られていること・CWV依存の混入防止）②「操作が速い（INP good）が滞在ゼロ＝素通り」の疑似来訪で `active_sec`≈0・4ゲートが加算しない負のテスト（応答性と関与が独立に出ること）③レポート/ダッシュボードで INP 等 CWV 値を出す段があれば「応答性＝入口の速さ」ラベルを付け engagement 指標と別セクションに分離（誤読防止）。
- **優先度**：**低**（現物は web-vitals/INP 非依存で既にborn免疫＝応答性と関与が直交する設計・主戦場はCrUX非参加でINP不在。本弾は「CWVが良い＝良いLP」の混同と「INPで主戦場評価」の空集合という**2つの誤読を先回りで塞ぐ設計歯止めの明文化**）。**新種P番号なし＝P12／P6／P8への追加観点（第44回P28以来 新種なし継続 45〜97）。コードは触っていない。採否・優先度・実装・QAはDaiya／メイン領分。**
- **非重複メモ**：`INP`（メトリクス名の独立項目）は本ファイル0件（grep確認）＝名指しの「INPは関与を測らない/CrUX=Chrome専用でiOS不在」ノートは未存在。第95回（`IntersectionObserver`＝幾何しか返せず4ゲート表現不可＝標準APIを採らない根拠）・第97回（Soft Navigations CWV＝navigationId で“速度”を遷移別に割る・出荷×iOS未到達）とは別facet＝**第95＝標準APIが“読んだ”を測れない／第97＝CWVが“遷移別の速度”を測る・iOS未到達／今回＝CWVの1項目INPが“操作の反応の速さ”を測るのみで“関与”を測らない＋CrUX=Chrome専用で主戦場iOS構造的不在**。第97の `CrUX` 言及（Soft Nav 文脈）とも別＝今回は「CrUXの対象ブラウザの偏り（Chrome専用）が主戦場iOSを丸ごと落とす」という CrUX の“母集団の穴”facet。


## 追加観点（2026-10-31・目付第101回巡回からの還流）＝ビート2「計測・分析技術」＝OSS計測3社（PostHog/Plausible/Umami）の既定「履歴(History API)の変化＝1ページビュー」は、SPA化した店主LPで(穴1)装飾的 pushState を幽霊PVに過剰計上し(穴2)OSS式の滞在時間＝“次の送信イベントまでの間隔”ゆえ離脱面を0計上する＝P7（ビュー境界）への追加観点・新種P番号なし（コード無変更）

**前提**：以下は**新規P番号を起こさない**＝第44回P28以来の新種なし継続（45〜100）。既存の **P7（bfcache復帰＝“戻る操作での再読込”時の新ビュー計上／per-viewカウンタのリセット）** への**追加観点＝将来ガード（店主LPがSPA化した時の設計メモ）**に留める。テーマは第100回宿題#1「第100はB1（iOS離脱ceiling）主役ゆえ次はB2（計測・分析技術）へ／B2未踏サブ候補(b)＝OSS計測(PostHog/Plausible/Umami)の最新Changelogで“ソフトナビ/SPA per-view”実装定石が自前 tick() とどう違うか」に従いビート2へ。**追記前に本ファイル全読＋grep**（`history`／`pushState`／`history_change`／`soft nav`／`per-view`／`pageview`／`PostHog`／`Plausible`／`Umami`）し、**P6（max_scroll_pct）/P7（bfcache復帰）/P8（先読み幽霊PV）/P15（来訪エピソード）/第97回ノート（per-view は navigate＋tick() で割る・web-vitals ソフトナビCWVはiOS未到達）と重複させないことを確認**：**既存は「bfcache復帰のビュー計上（P7）」「CWVが画面別速度をiOSで割れない（第97）」が中心で、『OSS既定 history_change=1PV が(穴1)装飾的pushStateを幽霊PVに過剰計上し(穴2)離脱面を0計上する』という“数える既定そのものの2つの穴”は未収録**。第97回ノート（CWVの到達＝iOSで割れない）とは別facet＝**第97＝“測る側CWV”がiOSに来ない／今回＝“数える既定（history_change=1PV）”が装飾pushStateを過剰計上＋滞在が離脱面を0計上**。**コードは触っていない。** 採否・リファクタ判断・優先度・QAはDaiya／メイン領分。

### 【P7 への追加観点・第101回巡回（2026-10-31）／OSS計測の既定「履歴変化＝1PV」は装飾的pushStateを幽霊PVに過剰計上し離脱面を0計上する＝SPA化店主LP対応時は「真のビュー変化だけ数えるゲート(P7)」＋「数える(P7)と質を測る(tick 4ゲート)の分離」が要る＝現物の単一LPはborn非該当（免疫）】新種P番号なし

- **現象（何者か）＝OSS計測3社は「履歴(History API)の変化＝新しい1ページビュー」を既定で自動発火する“数える側”の定石**：
  - **PostHog**＝公式SPAチュートリアルが**既定 `capture_pageview: 'history_change'`（defaults 2026-01-30）＝ブラウザ履歴API（`pushState`/`replaceState`/`popstate`）の変化を捉えて `$pageview` を自動発火**と明記。**旧既定は「最初のロードだけ・SPA遷移は手動設定が要る」**だった＝**“SPAは履歴変化＝1PVが既定”へ業界が舵を切った版動**（軽量版 posthog-js-lite も `captureHistoryEvents` で同挙動）。
  - **Umami**＝公式ガイドが**トラッカーが History API を常時監視し SPA ページビューを自動送信**・ハッシュも既定で追跡し `data-exclude-hash="true"` で除外可。
  - **Plausible**＝**`pushState` ルータは自動対応**、**ハッシュ(`#`)ルータだけは別スクリプト `script.hash.js` を載せ `hashchange` で発火**（公式docs「Hash-based routing」）。
  - ＝3社とも「URL/履歴が変わる＝新ビュー」を数えるのが現代標準（例えると：新型レジは“お客さんが別の売り場へ移った回数”を自動で1件ずつ記帳する既定になった）。
- **現物確認（目付がgrep・2026-10-31）＝現物の単一LPはborn非該当（免疫）**：現物の施術LP（`index.html`）は**単一ドキュメントのLP＝ページ内で履歴(`pushState`/`replaceState`/`popstate`)を一切動かさない**（`tick()` 342-367行＝箱ごとの `getBoundingClientRect` を `TICK=200`ms で読むだけ・`history`/`pushState`/`popstate` の発火も購読も grep 0件）。＝**OSS式「履歴変化＝1PV」の自動カウントは現物ではそもそも起きない＝幽霊PVを born で拾わない**（第96回「単一文書LPでborn免疫」の再確認）。本弾は**将来“店主LPがSPA化”した時のガード**。
- **＝新規facet＝OSS既定「履歴変化＝1PV」の2つの穴（SPA化店主LP対応時）**：
  - **(穴1) 装飾的 pushState の幽霊PV過剰計上**：`history_change` 既定は「見た目だけ変える `pushState`」（商品フィルタ・タブUI・モーダル開閉・無限スクロールのURL書換え）まで新ビューに数える＝**閲覧ページ数・直帰率を実態より歪める**（第8回P8の“先読み幽霊PV”とは別系統の過剰計上）。
  - **(穴2) OSS式の滞在時間は「次の送信イベントまでの間隔」ゆえ離脱面を0計上**：Plausible は**次ページ遷移/タブ切替のたびにエンゲージメントイベントを送って区切る**（公式docs・スクロール深度は1-100%連続）＝滞在の正体は「このビューに来てから次イベントまでの間隔」＝**最後のビュー＝離脱面（主戦場では「LINEへ進む直前」）に“次”が無く構造的に0計上**（PostHog は滞在/スクロールを素では持たず自前カスタムイベントが要る）。←起源 origins.md #100件目（なぜ滞在時間は離脱面を測れないか＝間隔推計の構造的欠落）。
- **根拠URL**：
  - PostHog「Tracking pageviews in single-page apps (SPA)」（S/A・公式docs／既定 `capture_pageview:'history_change'`・defaults 2026-01-30・History APIでSPA遷移を自動捕捉・滞在/スクロールはカスタムイベント）https://posthog.com/docs/tutorials/spa
  - posthog-js-lite README（A・`captureHistoryEvents` が pushState/replaceState/popstate を `$pageview` 化）https://www.npmjs.com/package/posthog-js-lite
  - Umami「Track a single-page application」（S/A・公式docs／History API監視で自動・hash既定追跡・`data-exclude-hash`）https://docs.umami.is/docs/guides/track-single-page-apps
  - Plausible「Hash-based routing」（S/A・公式docs／pushStateは自動・hashは `script.hash.js`+`hashchange`）https://plausible.io/docs/hash-based-routing ／「metrics-definitions（engagementイベント＝次ページ遷移/タブ切替ごと）」https://plausible.io/docs/metrics-definitions ／「Scroll depth」https://plausible.io/docs/scroll-depth
  - 現物：loku-tuning-plugin/index.html（`tick()` 342-367行＝`getBoundingClientRect` 4ゲート `activeView`・`flush()` 469-476行＝離脱二段 sendBeacon・472行「冪等前提」コメント=P1マージ・history/pushState/popstate grep 0件）
- **対策案（将来ガード＝採否はDaiya/メイン領分）**：
  - **(a) 数える境界は「真のビュー変化だけ」をゲートする**：店主LPがSPA化する時、OSS既定 `history_change` を素で載せず、**P7 の `pageshow`/`event.persisted` のビュー境界判定を“本当に別画面へ移った時だけ新ビューを数えるゲート”として設計**し、**装飾的 `pushState`（フィルタ/タブ/モーダル）を新ビューから除外**（例＝遷移前後の主要コンテンツ識別子/ルートパスが変わった時だけ計上）。bfcache復帰（P7既存）と装飾pushStateを切り分ける。
  - **(b) 「数える(P7)」と「質を測る(tick 4ゲート)」を別レイヤーとして分離**：OSSは「何画面見たか（数える）」が得意、Lokuは「1画面の中身の質（前面×操作×低速×中央の4ゲートで読了）」が強み＝SPA化対応時も**ビュー境界はOSS定石を借り、各ビューの滞在/読了は自前 `tick()` を境界で仕切り直す方式を維持**（第97回ノート「per-view は navigate＋tick() で割る」と併走・重複記述しない）。
  - **(c) 離脱面0計上の回避を維持**：OSS式の「次イベント間隔」滞在へ素朴に置き換えない＝**離脱面（LINEへ進む直前）は `tick()` 端末内連続積算＋離脱ビーコン(P0)で0計上を構造的に回避している設計資産を、SPA化後も P7 ビュー境界と噛み合わせて守る**（起源#100＝P0が要る根拠）。
- **検証方法（番人/メイン領分・1スタジオ目本番化時・P7/P8/P15 境界テスト群で）**：①装飾的 `pushState`（フィルタ/タブ切替）で幽霊PVが増えない負のテスト（真のビュー変化だけ計上されること）②離脱面（最後のビュー）の `active_sec` が0でなく `tick()` 積算値で `flush()` 経由で届く正のテスト③P7ビュー境界の切替が P1単調増加マージと衝突して過去ビュー値を巻き戻さない冪等回帰④現状の単一文書LPでは①②③いずれも発生せず（history非使用でborn非該当＝免疫）を後方互換として確認。
- **優先度**：**低（将来ガード・版動更新）**。現状の単一文書LPは history を動かさずborn非該当＝実害なし＝今は設計メモ＋番人への「LPがSPAか単一文書かの確認／SPA化時は P7 で“真のビュー変化だけ数える”＋数える(P7)と質を測る(tick)の分離／OSS既定 history_change の装飾pushState過剰計上に注意」申し送り止まり。**新種P番号なし＝P7 への追加観点（第44回P28以来 新種なし継続 45〜100）。コードは触っていない。採否・優先度・実装・QAはDaiya／メイン領分。** 起源（origins.md #100件目・通し101回 記録）＝なぜ滞在時間は離脱面を測れず間隔推計が0計上するか＝従来は「次PV時刻−このPV時刻」で推計し離脱ページに“次”が無いから＝P0（離脱フラッシュ）が存在する根拠。**判断はDaiya。**
- **非重複メモ**：`history_change`／`OSS既定 1PV` は本ファイル未収録（grep確認）。P6（max_scroll_pct＝Plausible v3.0 sd）・P7（bfcache復帰のビュー計上）・P8（先読み幽霊PV）・P15（来訪エピソード＝Plausible visits）・第97回ノート（per-view は navigate＋tick()・CWVはiOS未到達）とは別facet＝**今回＝“数える既定（history_change=1PV）そのもの”が(穴1)装飾pushStateを過剰計上＋(穴2)離脱面を0計上する＝P7ビュー境界を“真のビュー変化ゲート”として設計し『数える(P7)と質を測る(tick)』を分離せよ**。

---

## 【2026-11-01・第102回巡回＝ビート1「計測精度の敵」＝iOS低電力モードは「前面でも」setTimeoutを約30%間引く（WebKit Bug 272156・S）＝第46回「前面setTimeoutは射程外」前提の一次訂正＋速度較正ズレの新facet】＝新種P番号なし・P12への精緻化（第26回/第46回/第48回に続く還流型）・コード無変更

**前提**：以下は**新規P番号を起こさない**。第101回宿題#1(a)「iOS低電力モード/タイマー間引きが計測に与える影響」を直行消化。第46回(2026-09-01)はこのテーマを「免疫確認」として扱い、その根拠の1つに **(3)「計測ループは `setTimeout` であって rAF ではない＝低電力モード(LPM)の rAF 30fps 間引きの<u>射程外</u>」** を挙げていた（＝前面では `setTimeout` は無傷、間引くのは背景タブのみ、という前提）。今回 **WebKit Bug 272156（S・公式一次）により、前面のLPMでも `setInterval`/`setTimeout` 自体が約30%間引かれる**と判明＝**第46回の前提(3)が一次で崩れた**。よって新種でなく、**P12（可視復帰/凍結dtの器）＋第46回P12追加観点（LPM免疫確認の4本）への“前提訂正＋射程拡大”の追記**。追記前に本ファイル全読＝P12本体・第46回追加観点（LPM）・P0/P3/P5・P19 と重複させず、第46回の結論の一点（前面setTimeout射程外）を訂正する差分として記録。**コードは触っていない。** 採否・優先度・実装・QAはDaiya／メイン領分。

### 【P12 精緻化・第102回巡回（2026-11-01）／iOS低電力モードは前面でも計測タイマーを約30%間引く＝第46回「前面射程外」前提を訂正＝総active_secの免疫(dt積算)は不変だが“箱ごと視線帰属”の穴が前面閲覧中にも開く＋速度較正ズレの新facet】新種P番号なし

- **現象（S/A＝LPM前面間引きの一次＋現物grep）**：
  - **(1) 前面LPMでsetTimeout/setIntervalが約30%遅延（S・新一次）**＝WebKit Bugzilla Bug 272156（2024-04-04起票・報告者Fuwei Chin・Safari 17/iOS 17対象・現在も `NEW` 未修正）＝「`setInterval` average delay is larger than expected when it runs in Low Power Mode or in iframe」。**LPM ON時（またはiframe内）、平均遅延が要求値より約30%大きい**（例：66.67ms要求→実測約89ms）。通常時のモバイルSafariは非常に正確、という対比つき。**LPMはユーザーが前面で見ている最中でも効く設定**＝第46回の「間引くのは背景のみ・前面setTimeoutは射程外」は誤りで、**前面でも `tick()` の200msループ(TICK=200)が約260msへ伸びる**。
  - **(1-補) サーマル/LPMでDOMタイマー30ms整列（A）**＝WebKitには別途「サーマル緩和(thermal mitigation)または低電力モード時にDOMタイマーを30ms粒度に揃える」コミット（bug 260931系）も存在＝低電力でタイマーを粗くする仕組みが複数重なる。
  - **(2) 現物の総active_secは今も無傷（現物grep・機構=S／第46回(2)の再確認）**＝`tick()`（index.html 342-343行）は `var now=Date.now(), dt=(now-lastTick)/1000; lastTick=now;` で実クロック経過秒を出し、349行 `if(activeGate) totalActive+=dt`。**刻みが約30%伸びても dt は正しい経過秒を測る**＝タイマードリフト補正の定石を既に実装＝**この免疫は今回も健在**（Bug 272156はむしろこの設計が正しい根拠を強める）。
  - **(3) 接触点の射程拡大（現物grep＋Bug 272156）**＝第46回は「箱ごと視線帰属(362行 `activeView+=dt*coverage`)が1刻みサンプルゆえ、LPM/背景で刻みが粗いと滲む＝決定的な微小接触点1個」と名指し。**今回の訂正で、この穴は背景時だけでなくLPM客が前面で普通に読んでいる最中にも開く**＝発火条件が「背景時のみ」→「LPMの全閲覧」へ拡大。
  - **(4) 新facet＝速度較正のズレ（現物grep A）**＝スクロール速度は329行 `vel=Math.abs(y-lastY)/(TICK/1000)`＝**移動量をハードコードした200ms(TICK)で割る**。なめらか化は344行 `velSmooth=velSmooth*0.6+vel*0.4`＝**1刻みごとに1回**減衰。「ゆっくり＝熟読(slow=velSmooth<VEL_STOP・350行)」判定と箱ごと視線加算(360-363行・`activeGate&&slow`ゲート)がこの速度に依存。LPMで刻みが約260 msへ伸びると、(ア)速度の分母が実時間とズレる(329行が固定200ms前提)＋(イ)velSmoothの実時間減衰が遅くなる(刻み基準)＝**「読む速さの判定」そのものがLPM前面で狂う**＝第46回の「サンプルが粗い(粒度)」とは別facetの“較正(calibration)のズレ”。

- **現物確認（目付がgrep・既に正しい部分と穴を切り分け）**：免疫＝343行(dt実クロック)・349行(隠れ/非アイドルゲート)・367行(`setTimeout(tick,TICK)`・rAF非使用でrAF 30fps間引きは依然射程外)・475-476行相当(P0二段flush)。**訂正点＝第46回(3)「前面setTimeoutはLPM射程外」は誤り（Bug 272156）**。**穴＝(3)箱ごと視線帰属の射程がLPM前面に拡大＋(4)速度較正ズレ**＝いずれも総active_secでなく「箱ごとengagement＝視線の質・ヒート/タグ発火(HEAT_TH)」を歪める＝実名×視線の“視線の質”が来訪者の電池状態で変わる。causal.mjsの入力品質が端末状態で汚れる。

- **根拠URL（S/A）**：
  - WebKit Bugzilla Bug 272156「setInterval average delay is larger than expected when it runs in Low Power Mode or in iframe」（S・NEW未修正・Safari17/iOS17・約30%・66.67ms→89ms）https://bugs.webkit.org/show_bug.cgi?id=272156 （egress遮断ゆえ検索スニペット経由trace・本文一致を複数検索で確認）
  - 関連：WebKit Bug 215745「Throttling requestAnimationFrame to 30 FPS in low power mode on iOS 14」（A・LPMのrAF 30fps・第46回既収）／bug 260931系 サーマル/LPMで30ms整列（A）

- **対策案（将来ガード＝採否はDaiya/メイン領分）**：
  - **(a) 速度の分母を実dtにする**：329行 `/(TICK/1000)` を、スクロール発生時刻の実経過で割る（または tick内で実dt基準に速度を再正規化）＝LPMで刻みが伸びても「読む速さ」の判定が較正を保つ。
  - **(b) velSmoothの減衰を実時間基準にする**：344行の固定係数(0.6/0.4)を、実dtに応じた時定数へ（刻み回数でなく経過秒でならす）＝LPM前面で「熟読移行の遅れ」を防ぐ。
  - **(c) 設計メモとして保持**：総active_secは無傷ゆえ全体は壊れない。(a)(b)は「箱ごと視線の質」をLPM客でも通常客と揃えるための較正ガード＝良かれと思った軽量化改修で340-363行の時間基準をいじる際の歯止め注記。
- **検証方法（番人/メイン領分・1スタジオ目本番化時）**：①低電力モードON実機でLP閲覧→箱ごとengagement/ヒートが通常端末と許容差内か（負のテスト＝電池状態でヒートが変わらないこと）②スクロールを止めてからの「熟読(slow)移行」までの実時間がLPM/通常で揃うか③総active_secがLPMでも実クロックで正しく積まれる後方互換（免疫の回帰）。
- **優先度**：**低〜中（既存種精緻化・将来ガード）**。総active_secは免疫＝実害は「箱ごと視線の質」のLPM客でのブレに限局。今は設計メモ＋番人申し送り止まり。**新種P番号なし＝P12への精緻化（第44回P28以来 新種なし継続）。コードは触っていない。採否・優先度・実装・QAはDaiya／メイン領分。** 起源（origins.md #101件目・通し102回 記録）＝なぜsetTimeoutは「約」なのか＝タイマー合体(timer coalescing)。
- **非重複メモ**：Bug 272156 は本ファイル未収録（grep確認＝0件）。第46回P12追加観点（LPM免疫確認4本）とは**第46回の結論(3)「前面setTimeout射程外」を一次で訂正する差分**＝重複でなく前提訂正＋射程拡大＋速度較正ズレの新facet。P0(離脱flush)・P7(bfcache)・P8(先読み)・P19(ペイロード)とは別facet。


## 追加観点（2026-11-02・目付第103回巡回からの還流）＝ビート2「計測・分析技術と競合の動き」＝ヒートマップ/セッションリプレイ競合（Clarity Copilot／Hotjar→Contentsquare Sense AI／Ptengine AIヒートマップ）が2026に揃って「AIが録画/ヒートマップを要約」へ舵＝だが要約の“材料”＝セッションリプレイ（画面録画）は主戦場のLINE内WebView(WKWebView)で既定マスク/除外・クロスオリジン埋め込みで既定非記録＝Lokuの同一オリジン一次tick()は録画捕捉に非依存＝P24（同一オリジン=広告ブロッカー免疫）への追加観点・新種P番号なし（コード無変更）

**前提**：以下は**新規P番号を起こさない**＝第44回P28以来の新種なし継続（45〜103）。既存の **P24（同一オリジン配信＝広告ブロッカー免疫＝外部トラッカードメインを呼ばずEasyListのドメイン照合に非該当・index.html 464/469-473行／参考節 線76-90）** への**追加観点＝“維持すべき現行の良い設計”のガード**に留める。テーマは第102回宿題#1「第102はB1（低電力モード）主役ゆえ次はB2／B2未踏サブ候補(a)Clarity/Ptengine/HotjarのAI要約・セッションリプレイ新機能2026の“測る側の定石”」を直撃。**追記前に本ファイル全読＝P0〜P29＋P35 grep**し、`セッションリプレイ/session replay/rrweb/Clarity/Hotjar/Contentsquare/ヒートマップ/WKWebView/recordCrossOriginIframes` の既存言及と**重複させない**ことを確認：**第47回（線794＝Clarity CopilotがセッションリプレイをAI自動要約＝AI機能そのものを“計測の死活監視/異常検知P22”として記録）／第65回（線1834＝autocapture vs 明示計測・rage/dead clickは第47で既記録）／第70回（線1969＝Clarityがサーバ/CDNログ層を新設＝クライアントJSで非JSボットは測れない）／第24回（線76-90＝広告ブロッカーのコンテンツブロッカーはWKWebViewで無効＋ファーストパーティ同一オリジン配信）とは別facet**＝今回の新facetは**「録画の“捕捉そのもの”が主戦場（LINE内WebView／クロスオリジン埋め込み）で既定欠落し、AI要約の母集団が主戦場を外す」＝測る側AIが賢くなるほど材料欠落の非対称が目立つ**という点（第47=AI要約機能の存在／今回=その要約が食う材料の主戦場欠落）。**コードは触っていない。** 採否・優先度・実装・QAはDaiya／メイン領分。

### 【P24 への追加観点・第103回巡回（2026-11-02）／ヒートマップ・セッションリプレイ競合のAI要約は“画面録画”を材料にするが主戦場のWKWebView/クロスオリジンで既定欠落＝Lokuの同一オリジン一次tick()は録画捕捉に非依存で主戦場でも測れる＝P24（広告ブロッカー免疫）の“セッションリプレイ版”＝測る対象（録画=どこを触ったか／Loku=実名×視線×箱ごと読了）も届く範囲（録画=主戦場で欠落／Loku=主戦場で素通り）も二重に違う born 免疫】新種P番号なし

- **現象（何者か・測る側の2026の動き）**：ヒートマップ/セッションリプレイ勢が揃って「AIが録画/ヒートマップを要約」へ舵を切った。
  - Microsoft Clarity＝CopilotがセッションリプレイとヒートマップをAI自動要約（“全録画を見なくていい”が売り・learn.microsoft.com S一次）。
  - Hotjar＝Contentsquareへ統合、RecordingsがSession Replays＋AI要約（Sense AI）＋エラー/速度モニタ＋MCP接続へ（hotjar.com S一次）。
  - Ptengine（Ptmind・日本）＝「AIヒートマップ」事前登録開始＝ヒートマップとページ構成をAIが読み改善を自動言語化。
  - **だが要約の“材料”＝セッションリプレイ（画面の録画＝お客がどこで立ち止まり迷ったかを後から見返す防犯カメラ的仕組み）は、主戦場で構造的に録れない**：
    - **(1) LINE内WebView（WKWebView）で既定マスク/除外**：モバイル録画SDKは `WKWebView` の中身を既定で画像マスク or 除外（Sprig＝既定でWKWebView中身を未捕捉／Splunk Observability＝WKWebViewは既定sensitiveクラス／Datadog＝`<canvas>` はWebView内で非記録・OffscreenCanvas/transferControlToOffscreenも非記録）。
    - **(2) 外部埋め込み（クロスオリジンiframe）は既定“非記録”**：録画OSS定番 rrweb は `recordCrossOriginIframes` 既定 `false`＝別ドメイン枠の中は同サイズの“空プレースホルダ”で代替（rrweb guide S/A）。Cloudflare Browser Run・Screeb docsも「クロスオリジンiframeの中身は記録されない」と同結論。
  - ＝測る側AIは「録れた画面」だけを材料にする。主戦場（広告→LP→LINEの大半＝iOSのLINE内WebView）はその材料が既定で欠けるため、**AIがいくら賢くなっても要約の母集団が主戦場を外す**（＝第97 Soft Nav CWV／第98 INP・CrUX／第99 CrUX の「測る側がiOSに来ない」非対称の“録画版”）。
- **現物との突き合わせ（目付がgrep・2026-11-02）＝Lokuは録画SDK/外部トラッカー非依存の同一オリジン一次計測**：`index.html` の計測は**現物LPの中で動く同一オリジンの `tick()`（342行・`TICK=200`ms）＋同一オリジンの受け口 `FLUSH_ENDPOINT='/api/attn/collect'`（464行・相対パス）＋離脱は `sendBeacon`（469-473行）**。録画SDK（rrweb系）も外部トラッカードメインも一切使わない（grep＝`rrweb`/`session replay`/`recordCrossOriginIframes` は現物0件）。＝**「画面を外から録れるか（WebViewをキャプチャできるか）」に一切左右されず、箱ごとの読了（関与）を主戦場のiOS LINE内WebViewでも素で測れる**。防犯カメラを外から置くのでなく“店の中の人が来店ノートを付ける”形＝カメラが店内（WebView）を映せるかに非依存。
- **根拠URL（S/A・当環境はegress広く遮断＝検索/報道取得を独立trace経路として扱う・本文一致を複数検索で確認してから採用）**：
  - Sprig「Mobile Replay — WKWebViewは既定で未捕捉（画像化で回避・録画recorderのメインスレッド使用量監視で閾値超過なら録画終了）」A→traced: https://docs.sprig.com/docs/support-privacy-and-technical/technical-considerations/mobile-replay-privacy-performance
  - Splunk Observability「Record iOS sessions — UITextView/UITextField/WKWebViewは既定sensitive・WKWebView録画するなら表示サイト内の機微要素をすべてsensitive指定せよ」A→traced: https://help.splunk.com/splunk-observability-cloud/monitor-end-user-experience/real-user-monitoring/replay-user-sessions/record-ios-sessions
  - Datadog「Mobile Session Replay troubleshooting — `<canvas>` はcanvas recording有効時のみ・ただしモバイルSDK経由のWebView内ではcanvas recording非対応・OffscreenCanvas/transferControlToOffscreenは非記録／browser docs=クロスオリジンはcanvasをtaintしピクセル読めず」A→traced: https://docs.datadoghq.com/session_replay/mobile/troubleshooting/
  - rrweb guide「`recordCrossOriginIframes` 既定false・ブロックされた内容は同サイズのプレースホルダで再生／クラス制御 `.rr-mask`（テキスト）`.rr-ignore`（入力）」S/A→traced: https://github.com/rrweb-io/rrweb/blob/master/guide.md
  - Cloudflare Browser Run「session-recording — クロスオリジンiframe要素内のコンテンツは記録されない・同一オリジンiframeは通常どおり記録」S→traced: https://developers.cloudflare.com/browser-run/features/session-recording/
  - Screeb「cross-origin-limitations — クロスオリジンiframe内コンテンツはブラウザがフレーム間アクセスを遮断ゆえ録画されない・対策はコンテンツのあるページ側にタグを置く」A→traced: https://developers.screeb.app/sdk-browser/cross-origin-limitations
  - Microsoft Clarity Copilot overview（Session Insights/Grouped Session Insights/ヒートマップ要約・“生成AIは誤りうるので録画と照合せよ”の注記つき）S→traced: https://learn.microsoft.com/en-us/clarity/copilot/overview
  - Hotjar→Contentsquare「Recordings are now Session Replays in Contentsquare（AI要約・エラー検知・最大20倍のセッション容量）」S→traced: https://www.hotjar.com/product/recordings
  - 現物：loku-tuning-plugin/index.html（`tick()` 342行・`TICK=200` 289行・`FLUSH_ENDPOINT='/api/attn/collect'` 464行・`sendBeacon` 469-473行・rrweb/session replay grep 0件）
- **対策案＝“維持すべき現行設計”のガード（コード無変更・採否はDaiya/メイン領分・新種P番号は起こさない）**：
  - **(a) 「録画AI要約でLoku関与を代替しない」用語ガード**：店主/レポート/比較資料で「Clarity/HotjarのAIが“全部見て要約”＝網羅的」と誤認しないための1行注記＝**録画は主戦場iOS LINE内WebViewを既定で欠く（マスク/プレースホルダ）＝非代表サンプル**であり、Lokuの関与（`active_sec`/箱ごと読了）とは測る対象（録画=どこを触ったか／Loku=実名×視線×読了）も届く範囲も直交。これは第95回「IO単体へ素朴置換＝計測の意味を壊す」・第97/98回「CWV/INPで主戦場を評価＝空集合」と同群の“測る側ツールに関与計測を肩代わりさせない”歯止めの録画版。
  - **(b) 比較時は“主戦場欠落”を先に共有**：仮に録画ツールのAI要約とLoku数字を併置する段が出ても、**主戦場（iOS LINE内WebView／クロスオリジン埋め込み）の録画は構造的に空**という前提を先に釘刺し＝「録画AI要約はPC/Android中心の非・主戦場サンプルの要約」と明示。
- **検証方法（番人/メイン領分・1スタジオ目本番化時・P24境界テスト群で）**：①`tick()`/`flush()` が録画SDK（rrweb系）や外部トラッカードメインを一切参照せず同一オリジン受け口だけで積まれる回帰（現行設計の後方互換）②主戦場相当（iOS Safari/LINE内WKWebView）で `active_sec`/箱ごと読了が素で積まれる（＝録画キャプチャの可否に非依存）ことの再現③録画ツール併用時に「WebView内がマスク/プレースホルダで空」になる負のシナリオをLoku計測が受けないことの確認。
- **優先度**：**低**（現物は録画SDK非依存の同一オリジン一次計測で既にborn免疫＝P24の“セッションリプレイ版”。本弾は「録画AI要約でLoku関与を代替しない／比較時は録画が主戦場iOSを欠く前提を共有」の2つの誤読を先回りで塞ぐ設計歯止めの明文化）。**新種P番号なし＝P24への追加観点（第44回P28以来 新種なし継続 45〜103）。コードは触っていない。採否・優先度・実装・QAはDaiya／メイン領分。** 起源（origins.md #102件目・通し103回 記録）＝なぜセッションリプレイに「AI要約」が付いたか＝録画本数が“見きれる量”を超えた不便をLLMで畳むため＝Lokuのtick()は最初から「人が録画を見る」前提を採らず数値の積算に畳む設計ゆえ“見きれない録画”問題が born 非発生。**判断はDaiya。**

---

## 【P0 補強・新種P番号なし】`freeze`/`resume` は Chromium系専用でWebKit未実装＝iOSで取り得る離脱hookの上限は `visibilitychange`(hidden)＋`pagehide` の二段（目付第104回巡回・2026-11-03・コード無変更）

**前提**：以下は実装照合表（P0-P3済）・P7（bfcache `pageshow`/`event.persisted`）・P12（可視復帰の時計 dt）とは**重複しない**、**P0（離脱時フラッシュ）の“到達(reach)軸”の明文化＝新種P番号は起こさない（第44回P28以来 新種なし継続 45〜104）**。テーマはビート1「計測精度の敵」＝ページのライフサイクル hook のiOS到達。**コードは触っていない。**

- **現象（＝取りこぼしの“無い穴”を一次で確定）**：ページのライフサイクルには「背景化で眠らせる(freeze)→戻して起こす(resume)」という省電力の遷移があり、Chrome系はその直前に鳴る `freeze` イベントを「離脱直前にもう一回送る最後のチャンス」として使える。**だがこの `freeze`/`resume` は Chromium系ブラウザ専用で、WebKit（＝iOSの全ブラウザ・主戦場のLINE内WKWebViewの土台）は本体を実装していない**（WebKitソースには `onfreeze`/`onresume`/`wasDiscarded` の定義=IDLが `LayoutTests/imported/w3c/web-platform-tests` 配下に**テスト用として自動生成で取り込まれているだけ**で、出荷された実装ではない）。例えると：閉店間際の「最後のアナウンス設備」はChromeという店にしか無く、iPhoneの店には設計図が図面棚にあるだけで設備は一台も建っていない。
  - ＝**iOSで離脱直前に“確実に鳴る”合図は `visibilitychange`(hidden) と `pagehide` の2つが上限**。`freeze` という“もう一段早い”合図は主戦場に**構造的に存在しない**。
  - ＝**現物 loku-attn.js（index.html内SDK雛形 475-476行）の flush() は、`visibilitychange`(hidden) 主＋`pagehide` フォールバックの二段構え（sendBeacon）で、`freeze`/`resume` には一切依存していない**＝WebKitが実際に鳴らす合図“だけ”で組まれている（grep＝`freeze`/`onfreeze`/`document.wasDiscarded` は現物0件・依存なし）。
- **他種との非重複（実装照合の要）**：
  - **P0** は「離脱時に**どのイベントで**送るか（visibilitychange+pagehide の二段を使う）」の実装種。本補強はその**上に**「**それ以上に早い hook（freeze）は iOS に無い**＝二段は“好ましい選択”ではなく**取り得る上限（天井）**であって“不足”ではない」という**到達(reach)軸の確定**を足す＝P0の脅威範囲の格上げであって別実装ではない。
  - **P7**（bfcache `pageshow`/`event.persisted`＝戻る入口）・**P12**（同一ページのままの可視トグルの時計）も、いずれも**WebKitが実際に鳴らす合図**（`pageshow`/`visibilitychange`）の上に組まれており、**鳴らない `freeze`/`resume` には依存していない**＝今回の確定は既存3種（P0/P7/P12）の設計選択が“到達する合図だけで構成されている”ことの裏書きでもある。
- **根拠URL（S/A・当環境はegress広く遮断＝検索/報道取得を独立trace経路として扱う・本文一致を複数検索で確認してから採用）**：
  - web.dev「Back/forward cache」（S・Google公式／`freeze`・`resume` は Chromium-based browsers のみ・bfcacheの合図は `pagehide`/`pageshow`＝Safariもbfcacheを持つと明記・403のため検索traceで本文一致確認）https://web.dev/articles/bfcache
  - WebKitソース `page-lifecycle.idl`（S・`onfreeze`/`onresume`/`wasDiscarded` が `LayoutTests/imported/w3c/web-platform-tests/interfaces` 配下＝W3C Page Lifecycle specからの自動生成テスト用IDLであり実装ではない）https://webkit.googlesource.com/WebKit/+/00fcff39e9f7a9d1839a0c19073d27c20ad3fcda/LayoutTests/imported/w3c/web-platform-tests/interfaces/page-lifecycle.idl
  - MDN `Navigator.sendBeacon` / `visibilitychange`（S・「最も確実なのは visibilitychange、未対応用に pagehide をフォールバック、unload/beforeunload はモバイルで壊滅的」＝本補強の“二段が上限”と整合）https://developer.mozilla.org/docs/Web/API/Navigator/sendBeacon
  - Chrome公式「Page Lifecycle API」（S・`freeze`=背景タブのメモリ/CPU/電池/通信の過積載対策として“退場前の最終コール”／ただし「多くの状況で発火せず完全に信頼できない・状態保存は visibilitychange でやれ」＝生まれた瞬間から保険の保険）https://developer.chrome.com/blog/page-lifecycle-api/
  - 現物：loku-tuning-plugin/index.html（flush() 469-473行・`visibilitychange`(hidden)→flush 475行・`pagehide`→flush 476行・`freeze`/`onfreeze`/`wasDiscarded` grep 0件）
- **対策案＝“維持すべき現行設計”のガード（コード無変更・採否はDaiya/メイン領分・新種P番号は起こさない）**：
  - **(a) 「iOSでは `freeze` が無い」を離脱送信の恒久前提に据える**：将来 loku-attn.js の離脱送信を拡張する際、「iOSでも `freeze` で最後にもう一回送れるはず」という期待で `document.addEventListener('freeze', flush)` を足しても、**主戦場では永遠に発火しない**（＝足しても害は無いが益も無い“死にコード”）。**離脱直前の送信は `visibilitychange`(hidden)＋`pagehide` の二段が iOS の上限**という前提を崩さない。
  - **(b) 到達(reach)軸での born 免疫の明文化**：第103回で「測る側ツールの射程は“対象の直交（何を測るか）”＋“捕捉の到達（主戦場で録れるか）”の2軸で切る」と獲得した枠の**離脱送信版**＝`freeze` は「対象（離脱直前の送信合図）は正しいが、**到達(reach)軸でiOSに来ない**」hook。Lokuのflush()は到達する合図だけで組まれているため、この非到達の影響を受けない。
- **検証方法（番人/メイン領分・1スタジオ目本番化時・P0/P7/P12のライフサイクル境界テスト群で）**：①LINE内WKWebViewで「LP閲覧中にホーム/アプリ切替→復帰」を往復させ、離脱flushが `visibilitychange`(hidden) で鳴り `active_sec`/箱ごと読了が途中値で保存されること（＝`freeze` 非依存でも取りこぼさない）②仮に `freeze` リスナが将来混入しても iOS では無反応で、P0の二段送信が従来どおり機能すること（死にコードの無害性）③P7（bfcache復帰）・P12（可視復帰リセット）が同一往復で `freeze` 非発火を前提に正しく走ること。
- **優先度**：**低**（現物は `freeze` 非依存の二段flushで既にborn免疫＝P0の“到達軸”補強）。**新種P番号なし＝P0への追加観点（第44回P28以来 新種なし継続 45〜104）。コードは触っていない。採否・優先度・実装・QAはDaiya／メイン領分。** 起源（origins.md #103件目・通し104回 記録）＝なぜ `freeze` イベントが生まれたか＝Chromeの「1ブラウザに多タブ過積載（メモリ/CPU/電池/通信）」を畳むための“退場前の最終コール”として設計されたが、Chrome自身が「信頼するな・状態保存は visibilitychange で」と言う保険の保険。iOSはタブでなくアプリ（プロセス）ごと一時停止する方式ゆえ同じ過積載を抱えず、WebKitはテスト用IDLだけ取り込んで本体を作らなかった＝**Lokuのflush()は「iOSはページを黙って一時停止する」不便に対し、WebKitが実際に鳴らす合図だけで組み、鳴らない freeze には最初から頼らない**設計（他者のwhy→自分のwhy 第86/100/101/103に続く5例目）。**判断はDaiya。**

### 【P6 追加観点・第105回巡回（2026-11-04）／ビート2「計測・分析技術」＝業界のスクロール読了は“離脱イベント（$pageleave）に乗せてページ1枚の最大率を1回だけ”記録する定石（PostHog公式で第2ベンダ確証）＝第104回で確定したiOS離脱hook天井の弱点を直撃＝P6の「定期送信にも同梱」を“あってもよい”から“主戦場の生命線”へ格上げ】新種P番号なし

- **非重複の明示**：既存P6（`max_scroll_pct` を第一級シグナルに・2026-07-16・Plausible v3.0 由来）とは重複させない。P6は「スクロール最大率をLokuに加える」こと自体が種。本追加観点は**(a) 第2ベンダ（PostHog）で“scroll-on-exit”が業界定石だと確証**、**(b) 離脱イベント依存の脆さの一次証拠を獲得**、**(c) P6対策案の「flush／定期送信の payload に同梱」の一文を、第104回の到達(reach)確定と結んで“主戦場iOSの生命線”へ格上げ**——の3点。コードは触っていない（追記のみ）。

- **現象（業界定石の中身・一次）**：
  - **PostHog**：スクロール深度を `$prev_pageview_max_content_percentage`（＝そのページで到達した最大スクロール率）という**単一スカラ**で自動収集し、**`$pageleave`（ページ離脱）イベントの一部として**集める（autocapture ON時）。PostHog公式の健全性チェックは「30日ぶんの `$pageleave` にスクロールデータが1件も無ければ毎日警告」＝**“空になる事故”が現実に起きる前提の設計**。さらに別の公式ページで「`$pageleave` が欠落すると**直帰率・滞在時間・スクロール深度が同時に壊れる**」と明記＝スクロール読了は離脱の合図が鳴って初めて記録される＝**離脱が鳴らなければ丸ごと消える**。
  - **GA4（素の拡張計測）**：スクロールは `percent_scrolled=90` の1イベントのみ＝「最後まで読んだか」のほぼ1ビット（25/50/75%はGTM自作要・複数二次が一致＝B）。
  - **＝業界の“読了の測り方”は「ページ1枚あたり最大率を・離脱の瞬間に1回だけ」が共通形**。スクロール最大率が「ユーザーがスクロールをやめて離れて初めて確定する走り続ける最大値」ゆえ、逐次送ると通信過多＝「最大値を覚えて退場コールに相乗りで1回送る」のが経済的、という起源（第105回 origins #104）から自然にそうなる。

- **第104回との接続（今回の核）**：前回（第104回）で**「iOSで確実に鳴る離脱hookは `visibilitychange`(hidden)+`pagehide` の2段が天井（`freeze` はWebKit未実装＝足しようがない）」**を一次確定した。その**“天井であり、しかもApp切替（W3C#59）/OS強制終了では落ちうる”hook**に、業界はスクロール読了・滞在時間・直帰を全部ぶら下げている。＝**業界の“離脱イベントに測定を賭ける”形は、主戦場iOSで最も脆い一点に全荷重をかけている**。これは第103（録画AI要約が主戦場で欠落）・第104（freeze未到達）に続く非対称の第5例＝今回は**“記録タイミングの非対称”**（連続 vs 離脱1発）。

- **Lokuの現物（P6の現物確認で既出・再掲）**：`index.html` の `tick()` は `window.scrollY` を「スクロール“速度”＝読んでいる/流し読みの判定ゲート」にしか使わず、per-box の engagement/activeView を**200msごとに連続測定**する。業界の「ページ1枚の最大スクロール%」とは**粒度が違う**（箱ごと vs ページ全体の1スカラ）。かつ `max_scroll_pct` 自体は現物に未保持（＝P6が本物の抜けである点は不変）。

- **根拠URL**：
  - PostHog Docs「Scroll-depth tracking disabled（health check）」（S・公式／`$prev_pageview_max_content_percentage` を `$pageleave` で収集・30日空なら警告）https://posthog.com/docs/health-checks/scroll-depth
  - PostHog Docs「Missing pageleave events」（S・公式／`$pageleave` 欠落で直帰率・滞在時間・スクロール深度が同時に壊れる）https://posthog.com/docs/health-checks/pageleave-events
  - （参照・第104回一次）web.dev「Back/forward cache」＝freeze/resumeはChromium系のみ／WebKitソース page-lifecycle.idl が imported/web-platform-tests 配下＝テスト用IDLのみ＝iOS未実装
  - MDN Navigator.sendBeacon（S・visibilitychange主＋pagehide fallback／mobileのunload/beforeunloadは壊滅的）https://developer.mozilla.org/docs/Web/API/Navigator/sendBeacon
  - （下段・B）GA4 Enhanced Measurement のスクロール90%1発は複数の二次解説が一致（本文不採用・watchlist扱い）

- **対策案（P6の設計線の明確化＝実装変更は伴わない追記）**：
  - **P6を実装する際は、業界の「離脱時flushに1回だけ `max_scroll_pct` を載せる」方式を踏襲しない**こと。`loku-attn.js` の scroll ハンドラ内で `maxScrollPct = Math.max(maxScrollPct, …)` を**連続更新**し、**定期送信（離脱を待たない途中経過）の payload に毎回同梱**する。離脱時flush（P0）はあくまで“締め”であって“唯一の記録機会”にしない。app.mjs collect 側は P1 の単調増加マージ（`Math.max`）でそのまま受けられる＝受け口の新規ロジック不要。
  - ＝**「鳴らない可能性のある合図（離脱hook）に、測定の全データを賭けない」**（第104回で言語化した設計規律）の scroll 読了版。離脱が鳴らなくても直近の定期送信ぶんが既に届いていて穴が塞がる。
  - 採否・優先度の判断はDaiyaに委ねる（目付は数字を作らない・コードを触らない）。

- **検証方法**：実機E2E（メイン領分・1スタジオ目本番化時）。①LINE内WKWebViewで「LPを途中までスクロール→App切替（離脱flush不発火を誘発）」を作り、**直近の定期送信ぶんで `max_scroll_pct` の到達値が既に届いており欠測しない**ことを確認（第104のfreeze非発火・P12可視復帰・P7 bfcache と同じ往復群で実施可）。②スクロール不要の短ページで0でなく到達値が保存されるか（Plausibleが踏んだ境界）。③P1の単調増加マージで途中flushが飛んでも巻き戻らないこと。

- **優先度**：**P6の設計線確認＋格上げ**（新規実装なし・既存P6の対策案の一文を“主戦場の生命線”として明記する裏書き。判断はDaiya）。

---

## 追加観点（2026-11-05・目付第106回巡回からの還流）＝ビート1「計測精度の敵」＝現物インベントリ＝Lokuのどのシグナルが“離脱1発”に賭けているかを現物grepで棚卸し＝全シグナル（active_sec＋箱ごとactive_view/engagement/revisits）が離脱flush経由・定期送信は現物に不在＝第105回「定期送信同梱でborn免疫」を現物に即して精緻化＝P0／P1／P6 への追加観点・新種P番号なし（コード無変更）

### 【P0／P1／P6 への追加観点・第106回巡回（2026-11-05）／現物インベントリ＝Lokuデモ版は「測った全シグナルが離脱イベント1発に相乗り」／“定期送信”は現物にまだ無い（P6の将来推奨）／現状の守りは「離脱（背景化）のたびのスナップショット＋P1単調増加マージ」＝W3C#59で残る欠測の穴を「一度も背景化しない前面セッションの強制終了」の一点に絞り込み】新種P番号なし

**前提**：以下は実装照合表（P0-P3済）・P6（`max_scroll_pct`・2026-07-16）・第105回P6追加観点（scroll-on-exit定石の格上げ・2026-11-04）とは**重複しない**、**P0（離脱時フラッシュ）・P1（単調増加マージ）・P6（定期送信同梱の設計線）の“現物インベントリによる精緻化”＝新種P番号は起こさない（第44回P28以来 新種なし継続 45〜105）**。テーマはビート1「計測精度の敵」＝前回宿題#1(a)「P0 flush対象フィールド×定期送信対象フィールドのgrep」を直撃。**コードは触っていない（追記のみ）。**

**⚠️本追加観点は“自分の過去結論の精緻化（答え合わせの一種）”を含む**：第101/第105回で「Lokuの**連続tick＋定期送信**は離脱欠落にborn免疫」と書いたが、現物grepの結論は**「“定期送信（`setInterval`による途中経過送信）”はまだ現物に無い＝P6の将来推奨であって実装済みではない」**。免疫の**芯（累積を貯めて巻き戻さない）は正しい**が、その**手段は「定期送信」ではなく「離脱イベントのたびのスナップショット＋単調増加マージ（P1）」**だった。第102回の恒久メモ(i)「免疫の“芯”と“前提/手段”を分けて検証せよ」を今回も踏んだ。

- **現象（現物grepのインベントリ＝一次）**：
  - **送信経路は1本だけ**：`index.html` を grep すると、サーバ送信命令（`navigator.sendBeacon`）は `flush()` 内の**1箇所のみ（473行）**。その `flush()` を呼ぶのは `visibilitychange`(hidden)（475行）と `pagehide`（476行）の**離脱イベントのみ**。`setInterval`・ハートビート・定期送信の類は**現物に0件**（grep確認）。
  - **`tick()` は送らない**：200msごとの `tick()`（342-367行）は箱ごとの読了・滞在秒を計算し `render()` で画面表示を更新するだけで、サーバには送らない。実際に送られるのは離脱時の `flush()` が集めた**累積スナップショット**＝`flushPayload()`（465-468行）の `anon_id`／`page_slug`／**`active_sec`（累積滞在秒）**／箱ごとの **`active_view`・`engagement`・`revisits`**。
  - **＝測った全シグナルが「離脱1発」という1つのカゴに乗っている**：滞在秒・箱ごと読了・再訪、どれも定期送信では飛ばず、離脱flushだけが唯一の送信機会。
  - **唯一の保険＝単調増加マージ（P1）**：受け口 `app.mjs` は届いた値を `Math.max(前回, 今回)` で大きい方へ寄せてマージ（`active_sec` 429行・box_statsの `active_view`/`engagement`/`revisits` 443-445行）。コメントも「離脱時フラッシュ(P0)で複数バッチが届く前提」と明記（426行）。＝**離脱のたびに（＝背景化するたびに）スナップショットが飛べば、そのつど累積が“貯金”され巻き戻らない**。

- **W3C#59 による“残る穴”の絞り込み（一次）**：W3C Page Visibility issue #59（S・公式リポジトリ・2022-07-18アーカイブ）のブラウザ別発火一覧＝**「アプリ切替（背景化）＝Switch apps」は Chrome/Firefox/Safari すべて ✅ 発火／「アプリスイッチャーから“閉じる（タブ終了）”は Chrome・Safari ともに ❌ 発火せず（Firefoxのみ✅）」**。2020-01 WGで「隠れ状態にスイッチャー突入も含める」案が出たが動画再生継続等の反論で**未採択・仕様変更なし**。
  - ＝**背景化（アプリ切替）では `visibilitychange`(hidden) が主戦場Safariでも確実に鳴る**＝LINE内ブラウザ越しにアプリを切り替えた客は `flush()` が鳴ってスナップショットが貯まる（P1で保全）。
  - ＝**離脱hookの二段（visibilitychange+pagehide）は“冗長”でなく“分担”**（背景化＝visibilitychange／通常離脱＝pagehide）。両方が同時に無反応になるのは**「一度も背景化せずにプロセスごと強制終了（着信/メモリ不足/クラッシュ）された前面セッション」の一点だけ**。
  - 根拠＝起源（origins.md #105件目/通し106回）：iOSは一時停止中アプリを**無通知で終了してよい**契約（`applicationWillTerminate` は suspended アプリでは呼ばれない・Apple Developer Forums/Xamarin実証・A）＝**確実にコードが走る最後の点は「背景化の瞬間」であって「終了の瞬間」ではない**。この“一度も背景化しない前面強制終了”はまさにOSが「無言で終了してよい」と決めた領域ゆえ、離脱hookでは原理的に塞げない。

- **他種との非重複（実装照合の要）**：
  - **P0**（離脱時flush＝どのイベントで送るか）：本追加観点は「P0が**唯一の送信機会**になっている現状を現物で確定し、二段hookの“分担”をW3C#59で裏付ける」精緻化。第104回P0補強（freeze未実装＝二段が天井）に「二段は冗長でなく分担／残る穴は非背景化強制終了の一点」を足す。
  - **P1**（単調増加マージ）：本追加観点は「P1が**現状唯一の“丸ごと欠測”緩和策**として機能している（離脱のたびのスナップショットを貯める）」ことを現物で確定＝P1の役割を“二重計上の吸収”から“離脱欠落の緩和”へ格上げして明記。
  - **P6**（`max_scroll_pct`・第105回の「定期送信同梱＝主戦場の生命線」）：第105回は **scroll読了（max_scroll_pct）** に限った話だったが、本追加観点は**全シグナル（active_sec/箱ごと読了）に一般化**＝「長時間ストレート読了セッションほど背景化せず、離脱1発への賭け金が大きい」＝P6の「離脱を待たない定期送信」推奨は max_scroll_pct だけでなく**累積系シグナル全体に効く**。重複ではなく適用範囲の一般化。

- **根拠URL（S/A・当環境はegress広く遮断＝検索/報道取得を独立trace経路として扱う・本文一致を複数検索で確認してから採用）**：
  - 現物（A）：loku-tuning-plugin/index.html（`flush()` 469-473行／`visibilitychange`→flush 475行／`pagehide`→flush 476行／`tick()` 342-367行＝送信なし／`setInterval` grep 0件／`flushPayload()` 465-468行）・handoff-demo/app.mjs（`Math.max` 単調増加マージ 429・443-445行／「複数バッチ前提」コメント 426行）
  - W3C Page Visibility issue #59（S・W3C公式／背景化は鳴る/アプリスイッチャー終了は鳴らない・2020-01 WG合意未採択・2022-07-18アーカイブ）https://github.com/w3c/page-visibility/issues/59
  - MDN `Navigator.sendBeacon`（S・visibilitychange主＋pagehideフォールバック・モバイルのunload/beforeunloadは壊滅的）https://developer.mozilla.org/docs/Web/API/Navigator/sendBeacon
  - Apple Developer Forums「applicationWillTerminate not called」（A・一時停止中アプリでは呼ばれない）https://developer.apple.com/forums/thread/763147 ／ Microsoft Learn Xamarin iOSライフサイクル（S・「WillTerminate は既に背景で一時停止済のため呼ばれない」）
  - ※ctrl.blog「Safari's Beacon API problems」（A・2026更新／iOS Safariは離脱でvisibilitychangeを鳴らさずpagehideが要る）は本環境で `www.ctrl.blog` がDNS遮断（ENOTFOUND）＝検索スニペット止まり・本文直取り不可。セッションのネットワーク許可で一次が取れる。

- **対策案＝“維持すべき現行設計”のガード＋将来拡張の設計線（コード無変更・採否はDaiya/メイン領分・新種P番号は起こさない）**：
  - **(a) 現状の守りの正しい言語化**：Lokuの離脱欠落への現状の守りは**「離脱（背景化）のたびのスナップショット（P0の二段hook）＋単調増加マージ（P1）」**であって「定期送信」ではない。この2つが組み合わさっている限り、**背景化を1回でも経たセッションは読了が保全される**。この設計は壊さない（P0二段hook・P1 maxマージを維持）。
  - **(b) 残る穴を塞ぐ唯一の手段＝離脱を待たない定期送信（P6推奨の一般化）**：「一度も背景化しない前面セッションの強制終了」で丸ごと0計上になる穴は、**`setInterval` 等で滞在中に累積スナップショットを定期送信**すれば「直近の定期送信ぶんまでは残る」に縮む。第105回で max_scroll_pct に限って言った推奨を、**active_sec・箱ごと読了を含む累積系シグナル全体**に適用する。P1のmaxマージにそのまま乗る＝受け口の新規ロジック不要。ただし定期送信は通信量・電池（第102回 iOS低電力モードのタイマー間引き）とのトレードオフ＝**間隔の設計判断はDaiya**。
  - **(c) 「鳴らない可能性のある合図に測定の全データを賭けない」（第104回で言語化した設計規律）の“全シグナル版”**：scroll読了だけでなく、長時間ストレート読了で積み上がる active_sec/箱ごと読了こそ、離脱1発への賭け金が最大になる＝定期送信の恩恵が最も大きいのはこの群。

- **検証方法（番人/メイン領分・1スタジオ目本番化時・P0/P1/P6/P7/P12のライフサイクル境界テスト群で）**：①LINE内WKWebViewで「LPを一度も背景化せず前面のまま読了→アプリ強制終了（プロセスkill）」を作り、**スナップショットが0枚＝読了まるごと欠測**になることを実機で可視化（＝穴の存在確認）。②同じ読了を「途中で1回アプリ切替（背景化）→復帰→最後まで読了→強制終了」に変え、**背景化時の `visibilitychange` flushでその時点までの累積がP1で保全**されることを確認（＝現状の守りの効き確認）。③仮に定期送信（P6推奨）を足した場合、①の穴が「直近定期送信ぶんまでは残る」に縮むこと＋P1で巻き戻らないことを確認。

- **優先度**：**P0/P1/P6の設計線の現物確定＋精緻化**（新規実装なし・現物インベントリによる既存記述の訂正と適用範囲一般化）。**新種P番号なし＝P0／P1／P6への追加観点（第44回P28以来 新種なし継続 45〜105）。コードは触っていない。採否・優先度・実装・QAはDaiya／メイン領分。** 起源（origins.md #105件目・通し106回 記録）＝なぜモバイルOSは「閉じる瞬間」にアプリのコードを走らせない設計にしたのか＝一時停止中アプリは無通知で終了してよい契約ゆえ、確実にコードが走る最後の点は「背景化の瞬間」＝離脱hookが本質的に「鳴らないことがある」ものである根っこ。**判断はDaiya。**

---

## 追加観点（2026-11-07・目付第107回巡回からの還流）＝ビート2「計測・分析技術と競合の動き」＝セッションリプレイOSS最大手 rrweb の記録既定 `maskAllInputs:false`（入力欄の中身を既定で記録・例外はパスワード欄のみ）を公式guideで一次確認＝録画勢は入力“内容”を既定で捕捉する／Lokuの `tick()` は入力欄の value を一切読まない（keydownは「操作があった」合図のみ）＝P24（同一オリジン=広告ブロッカー免疫／第103回=録画の“捕捉範囲”免疫）への追加観点＝新facet「入力内容を録らない＝データ最小化born免疫」＋鮮度「rrweb本体→@rrweb/record へ deprecation」・新種P番号なし（コード無変更）

**前提**：以下は**新規P番号を起こさない**＝第44回P28以来の新種なし継続（45〜106）。既存の **P24（同一オリジン配信＝広告ブロッカー免疫・index.html 464/469-473行／参考節 線76-90）＋第103回P24追加観点（録画の“捕捉そのもの”が主戦場WKWebView/クロスオリジンで既定欠落＝Lokuの同一オリジン一次tick()は録画捕捉に非依存）** への**追加観点＝“維持すべき現行の良い設計”のガード**に留める。テーマは第106回宿題#1「今回B1主役ゆえ次はB2／B2未踏サブ候補(c)OSS録画rrwebの2026版 recordCrossOriginIframes/マスク既定の版動（第103鮮度）」の消化。**追記前に本ファイル全読＝P0〜P29＋P35 grep**し、`maskAllInputs/入力内容/入力/mask/マスク/パスワード/データ最小化/deprecat/@rrweb` の既存言及と**重複させない**ことを確認：**第103回P24追加観点（線2730〜）は `recordCrossOriginIframes:false` と `.rr-mask`(テキスト)/`.rr-ignore`(入力) クラスの“存在”には触れたが、(i)`maskAllInputs:false` が<u>既定値</u>である（＝入力内容は既定で記録される／opt-inで初めてマスク）こと、(ii)`input[type=password]` だけが既定で例外的に伏せ字になること、(iii)`rrweb` 本体パッケージが deprecated で `@rrweb/record`/`@rrweb/replay` へ世代交代したこと、の3点は未記録**＝今回の新facet。かつ第103回が扱ったのは「録画が主戦場で<u>捕捉できない</u>（範囲の欠落）」だったのに対し、今回は「録画が<u>捕捉しすぎる</u>（入力内容まで既定で録る）＝Lokuはその階級ごと不在」という**反対側のfacet（過小捕捉↔過剰捕捉）**＝非重複。**コードは触っていない。** 採否・優先度・実装・QAはDaiya／メイン領分。

### 【P24 への追加観点・第107回巡回（2026-11-07）／rrweb既定 `maskAllInputs:false`＝録画勢は入力内容を既定で捕捉するが、Lokuの `tick()` は入力欄の value を一切読まない＝“データ最小化”という別軸のborn免疫（第103=捕捉範囲の免疫／今回=捕捉内容の免疫）＋rrweb本体 deprecation の鮮度】新種P番号なし

- **現象（測る側OSSの既定・一次）**：
  - rrweb 公式guide（A・実装者一次・GitHub raw で直取り成功）の記録オプション表＝**`maskAllInputs` の既定値は `false`**（＝「入力欄に打った中身を `*` に伏せ字<u>する</u>」のは opt-in＝**既定では入力内容をそのまま記録する**）。例外として **`input[type="password"]` だけは既定で伏せ字**される＝「原則ぜんぶ録る／最悪の漏れ（パスワード）だけ最初から塞ぐ」という“記録の完全性優先”の既定思想。
  - 同じ表で **`recordCrossOriginIframes` の既定値も `false`**（別オリジンの埋め込みiframeは各子iframeにrrwebを注入しないと録れない）＝第103回で押さえた「クロスオリジン既定非記録」をguideの既定値として再確認。
  - **鮮度の新事実**：公式guideは **`rrweb` パッケージを deprecated（非推奨）** と明記し、新規プロジェクトは **`@rrweb/record`／`@rrweb/replay`（または `@rrweb/all`）** を使えと誘導＝録画OSSの土台が世代交代期。後継の2026版での既定値（`maskAllInputs:false`/`recordCrossOriginIframes:false`）踏襲は検索・型定義で一致を見たが、`@rrweb/record` の2026一次（npm README/ソース）は当環境で直取り未達＝**要継続観測**（版動あれば次回watchlist）。

- **現物照合（A・born免疫の根拠）**：loku-tuning-plugin/index.html 全走査＝
  - 入力系イベントは `['scroll','mousemove','touchstart','touchmove','keydown','wheel','pointerdown']` を **`markActivity`（「操作があった」合図＝`lastActivity=now` 更新）にしか使わない**（326行）＝**`keydown` は拾うが、打たれた<u>キーの中身／入力欄の `value` は一切読まない</u>**。
  - `tick()`（342-367行）が積むのは `active_sec`（滞在秒）＋箱ごとの可視・注視・読了のみ＝**テキスト内容・入力値は一切ペイロードに乗らない**（`flushPayload()` 465-468行）。
  - ページ内の `<input>` は同意チェックボックス `consentChk`（140行）1個のみ＝テキスト入力欄そのものが存在しない。
  - ＝**Lokuは「録画勢が入力内容を既定で録ってしまう（＝マスク設定の付け忘れで個人情報を記録する）」というプライバシー事故の階級に、そもそも入ってこない＝データ最小化がborn**。

- **他種との非重複（実装照合の要）**：
  - **P24本体（広告ブロッカー免疫＝同一オリジン配信）／第103回P24追加観点（録画の捕捉<u>範囲</u>が主戦場で欠落）**：今回は同じP24系だが**軸が反対＝「捕捉<u>内容</u>（入力中身）を既定で録りすぎる」側**＝第103は“過小捕捉（主戦場で録れない）”、今回は“過剰捕捉（入力内容まで録る）”＝両facetでLokuは免疫（同一オリジンtickは録画非依存＋入力value非参照）。
  - **P21（consent拒否の匿名分母）／鉄則「数字を作らない」**：P21/鉄則は“誰を/何を数えるか”＝今回は“何を<u>記録・保存</u>するか（入力内容）”＝別層（計上でなく保持内容の最小化）。
  - **P20（box_key allowlist＝入口の書式検証）**：P20は「送られてきたキーの書式/許可リスト」＝今回は「そもそも入力内容を送らない（クライアント側で捕捉しない）」＝入口より手前（捕捉段）。非重複。

- **根拠URL（S/A・当環境はegress広く遮断＝一次直取り可の窓はgithub.com／本文一致を複数検索で確認してから採用）**：
  - rrweb 公式guide（A・GitHub raw で直取り成功）：`maskAllInputs` 既定 false／`recordCrossOriginIframes` 既定 false／`input[type=password]` は既定マスク／`rrweb` パッケージ deprecated→`@rrweb/record`。https://github.com/rrweb-io/rrweb/blob/master/guide.md （raw: https://raw.githubusercontent.com/rrweb-io/rrweb/HEAD/guide.md ）
  - 現物（A）：loku-tuning-plugin/index.html（326行 markActivity 対象イベント＝keydownは合図のみ／342-367行 tick＝入力value非参照／465-468行 flushPayload＝内容非同梱／140行 唯一の input=consentChk）

- **対策案＝“維持すべき現行設計”のガード（コード無変更・採否はDaiya/メイン領分・新種P番号なし）**：
  - **(a) 現状の守りの言語化**：Lokuが入力内容を録らないのは偶然でなく設計＝`tick()` は視線・滞在・読了という「関与の量」だけを測り、「入力した<u>中身</u>」は測定対象外。この設計（入力value非参照）を壊さない＝将来どんなシグナルを足すときも「入力欄の中身は読まない」を既定線に置く。
  - **(b) 録画ツール併用時の用語ガード（第103回(a)の入力内容版）**：店が Clarity/Hotjar 等の録画を併用する場合、「録画＝網羅的」でないことに加え「録画OSSは入力内容を既定で録りうる（マスク設定が要る）」＝**Lokuの数字は入力内容を持たないので、再識別・内容漏えいのリスクをLoku側は負わない**ことを比較資料で1行明記（店のプライバシー負債を Loku に紐づけない）。
  - **(c) 鮮度の継続観測**：`rrweb`→`@rrweb/record` 世代交代で後継の既定値が変わったら（例：将来 `maskAllInputs` 既定が true 化＝業界のプライバシー既定強化）、業界の“記録の既定思想”の転換点として watchlist 追跡（Lokuの born免疫は不変だが、業界潮流として物見/下段材料）。

- **検証方法（番人/メイン領分・1スタジオ目本番化時・P24境界テスト群で）**：①`flush()` のペイロードに**入力欄の value・テキスト内容が一切含まれない**ことの回帰（録画SDK併用の有無に関わらず）。②テキスト入力欄を持つLP（問い合わせフォーム等）を将来載せた場合でも、`tick()` が `keydown` を合図としてのみ使い**打鍵内容を記録しない**ことの再現。③録画ツール（rrweb系）を同一ページに同居させた負のシナリオで、Lokuの collect ペイロードが録画データと**混ざらず・入力内容を持たない**ことの確認。

- **優先度**：**維持ガード＋鮮度観測**（新規実装なし・現行設計の良さの言語化と業界鮮度の記録）。**新種P番号なし＝P24への追加観点（第44回P28以来 新種なし継続 45〜106）。コードは触っていない。採否・優先度・実装・QAはDaiya／メイン領分。** 起源（origins.md #106件目・通し107回 記録）＝なぜ計測業界は推定値を観測値と合算して見せ分けないのか（受け手が入札AI＝不確実性を扱えない機械だから）＝Lokuの受け手は人間ゆえ分けられる＝鉄則「数字を作らない」の構造的裏付け。**判断はDaiya。**

---

## 追加観点（2026-11-09・目付第108回巡回からの還流）＝ビート1「計測精度の敵」＝bfcache（戻る/進むキャッシュ）に“冷凍”されている間、ブラウザは JavaScript のタイマーを止める（`setTimeout`/`setInterval` は凍結中に走らない）という一次を押さえた＝これにより P7（bfcache復帰ハンドル）が挙げた「復帰で古い active_sec が二重計上」懸念のうち<u>滞在秒(active_sec)の水増し</u>は、長い往復では現物の無操作ゲート(25秒)＋凍結中タイマー停止の二重でborn免疫＝残る実リスクは「短い往復(<25秒)での凍結秒の漏れ込み」に絞り込まれ、その塞ぎ(`lastTick`リセット)は P7 の `pageshow`(persisted) ハンドラ側に置くべき＝P7とP12の“継ぎ目”を一次で確定・新種P番号なし（コード無変更）

**前提**：以下は**新規P番号を起こさない**＝第44回P28以来の新種なし継続（45〜107）。既存の **P7（bfcache復帰時に新ビュー計上＋per-viewカウンタのリセット・線200〜213）** と **P12（タブ/アプリの可視トグルで“隠れていた秒”が active_sec に混入するのを塞ぐ＝可視復帰時に `lastTick` リセット・線324〜337）** への**追加観点＝両種の“継ぎ目”の確定**に留める。テーマは第107回宿題#1「今回B2主役ゆえ次はB1／B1未踏サブ候補(d)bfcache復帰(pageshow persisted)時のtick/flush二重計上の現物境界（P7の精緻化）」の消化。**追記前に本ファイル全読＝P0〜P29＋P35 grep**し、`pageshow/bfcache/persisted/復帰/P7/P12/frozen/冷凍/タイマー` の既存言及と**重複させない**ことを確認：**P7（線200〜213）は「復帰で何もしないと(1)再訪まるごと未計測・(2)古いカウンタ(active_sec・エンゲージメント・max_scroll_pct)がそのまま復帰して二重計上」と<u>active_sec を二重計上リスクに含めて</u>記していたが、(i)<u>冷凍中はタイマーが止まる</u>＝凍結中は tick() 自体が走らず active_sec は積まれない、(ii)解凍直後の大 dt は現物の無操作ゲート(IDLE_MS=25秒)が長い往復では弾く＝active_sec の水増しは<u>既にborn免疫</u>、(iii)残る穴は“短い往復(<25秒)”に限られ、その塞ぎは P12 の可視復帰リセットではなく P7 の `pageshow` ハンドラが担うべき、の3点は未記録**＝今回の新facet。P12（線324〜337）は「同一ページのままの可視トグルの時計」に限定し線327で「P7の pageshow/persisted はタブ/アプリ切替では発火しない」とだけ切り分けていたが、**その“逆向き”＝<u>bfcache復帰では visibilitychange(visible) が正規の合図ではない</u>ゆえ P12 の塞ぎ(475行の hidden時flush に visible時reset を足す案)が bfcache往復を取りこぼす、という継ぎ目は未記録**＝今回確定。**コードは触っていない。** 採否・優先度・実装・QAはDaiya／メイン領分。

### 【P7＋P12 への追加観点・第108回巡回（2026-11-09）／bfcache“冷凍”中はタイマーが止まる＝active_sec の凍結秒水増しは長い往復でborn免疫・残る穴は短い往復(<25秒)のみ＝`lastTick`リセットは P7 の `pageshow`(persisted) ハンドラ側に置く】新種P番号なし

- **現象（ページライフサイクルの一次・測る側の前提）**：
  - **bfcache に“冷凍”されている間、ブラウザは実行中の JavaScript を凍結する＝保留中のタイマー（`setTimeout`/`setInterval`）や未解決の Promise・fetch コールバックは<u>走らない</u>**（例えると：控室で一時停止にされた客の“体内時計”も一緒に止まる＝止まっている間は秒を刻まない）。Chrome の Page Lifecycle（frozen 状態）と web.dev「Back/forward cache」が規定＝「frozen 状態では JS タイマーと fetch コールバックは実行されない」「ブラウザは bfcache 中のページの保留タイマー・未解決 Promise を一時停止する」。
  - 復帰は `pageshow` の `event.persisted===true` が合図（load/DOMContentLoaded は再発火しない＝P7既出）。**復帰した瞬間に、凍結中に止まっていたタイマーが再開し、“凍結していた時間ぶん”が一気に経過したように見える**（最初の1刻みの経過時間 dt が「往復に費やした実時間」を丸ごと含む）。

- **現物照合（A・born免疫と残穴の切り分けの根拠）**：loku-tuning-plugin/index.html `tick()`（342-349行）＝
  - `var now=Date.now(), dt=(now-lastTick)/1000; lastTick=now;`（343行）＝毎刻み「前回からの経過」を dt として出す。**冷凍中は 367行の `setTimeout(tick,TICK)` が止まる＝tick() が走らない＝凍結中は active_sec は1秒も積まれない**（＝凍結＝加算停止がborn）。
  - 解凍直後の1刻みは `dt ≈ 往復に費やした実時間`（例：15秒戻って見比べて進むと dt≈15）。ここで加算ゲート＝`pageVisible=(visibilityState==='visible'&&hasFocus)`（346行）＆`notIdle=(now-lastActivity)<IDLE_MS`（347行／IDLE_MS=25秒）＝`activeGate` 真の時だけ `totalActive+=dt`（348-349行）。
    - **長い往復（凍結＋凍結直前の無操作 ≥ 25秒）**：`now-lastActivity ≥ 25秒` → `notIdle=false` → `activeGate=false` → **凍結ぶんの大 dt は加算されない＝born免疫**。これは P12 が可視トグルで塞ごうとしている水増しと<u>同じ無操作ゲート</u>が、bfcache 往復でも自動で効いている、ということ。
    - **短い往復（凍結＋凍結直前の無操作 < 25秒。例：スクロール中にサッと戻る→10秒見比べ→進んで復帰）**：`now-lastActivity ≈ 10秒 < 25秒` → `notIdle=true` ＆ 復帰ページは可視・前面 → `activeGate=true` → **凍結ぶんの dt(≈10秒) が `totalActive` に混入**＝“戻って他ページを見ていた/席を外していた秒”が「このLPを読んでいた秒」に加算されうる（1往復あたり最大 ~25秒弱）。
  - ＝P7 が「復帰で active_sec が二重計上」と一括りにした懸念は、**実際には“長い往復＝免疫／短い往復＝漏れ”に割れる**。漏れる側は P12 が可視トグルで言った穴と<u>同種（隠れていた秒の混入）</u>だが、**合図が visibilitychange でなく pageshow(persisted)** である点が違う。
  - **flush の二重送信は別途 P1 で免疫**：bfcache に“入る”時は現物の `pagehide`→flush（476行）が鳴り、受け口 app.mjs の単調増加マージ（P1）が後続スナップショットの巻き戻しを防ぐ＝往復で複数回 flush しても active_sec/読了は巻き戻らない（P7既出・ここは不変）。今回の新点は**“送信の重複”でなく“同一セッション内の滞在秒の中身（凍結秒の混入）”**。

- **他種との非重複（実装照合の要）**：
  - **P7（bfcache復帰の新ビュー計上＋per-viewカウンタリセット・209行提案）**：P7の提案は「session/view_id 切替＋per-viewカウンタを0リセット」だが、**`lastTick` の取り直し（時計リセット）には触れていない**＝今回の追加点は「P7の `pageshow` ハンドラは、ビュー境界の数え直しに加えて<u>時計(`lastTick`)の取り直しも担うべき</u>（短い往復の凍結秒漏れを塞ぐため）」。かつ P7 が active_sec を「二重計上」側に入れていた記述を**“長い往復は免疫・短い往復のみ漏れ”に精緻化**。
  - **P12（可視トグルの時計・335行(a)案＝visibilitychange の visible 側で `lastTick=Date.now()`）**：P12の塞ぎは **visibilitychange(visible)** を合図にする＝**同一ページのまま見え方だけ変わる往復**が対象。**bfcache 復帰はナビゲーション履歴の往復で、正規の合図は `pageshow`(persisted) ＝visibilitychange(visible) の発火は保証されない**（＝P12の可視復帰リセットだけでは bfcache 短往復を取りこぼす）。ゆえに**時計リセットを2経路（可視トグル＝P12／bfcache復帰＝P7）に分けて置く必要がある**＝これが P7とP12の“継ぎ目”。実装時は「同一往復で P7 のリセットと P12 のリセットが二重に走らないこと」だけ確認（P12の327行メモの裏返し）。
  - **P8（prerender活性化ゲート）／P0（離脱flush）**：いずれも別レイヤー（入口の先読み／出口の送信）＝今回は「戻る入口での<u>時計の扱い</u>」＝非重複。

- **根拠URL（S/A・当環境はvendor docが広くDNS遮断＝web.dev/MDN/webkit.org/html.spec.whatwg.org いずれも ENOTFOUND確認＝一次“文言”は複数検索の相互一致で確認してから採用・直フェッチ可の窓は github.com 系のみ）**：
  - Chrome Page Lifecycle API（S・Google公式／frozen 状態で JS タイマー・fetch コールバックは走らない）https://developer.chrome.com/blog/page-lifecycle-api ※当環境DNS遮断＝検索経由で一次文言確認
  - web.dev「Back/forward cache」（S・Google公式／bfcache 中はページの保留タイマー・未解決 Promise を一時停止／pagehide は unload が鳴る全ケース＋bfcache入場でも鳴る／persisted はキャッシュ“意図”の合図／iOS は全ブラウザが WebKit＝Safari 同挙動）https://web.dev/articles/bfcache ※当環境DNS遮断＝検索経由で一次文言確認
  - WebKit Bugzilla #314237（A/S・2026-05-06報告・2026-05 main コミット／SuspendedPageProxy を同一プロセスの bfcache 各エントリ間で共有する変更）＝WebKit が2026年も bfcache を能動保守している鮮度アンカー https://bugs.webkit.org/show_bug.cgi?id=314237 ※当環境DNS遮断＝検索経由
  - 現物（A）：loku-tuning-plugin/index.html（`tick()` 342-349行＝`dt=(now-lastTick)/1000; lastTick=now` と加算ゲート／346-348行 可視・無操作ゲート／367行 `setTimeout(tick,TICK)`＝凍結で停止／475-476行 visibilitychange(hidden)+pagehide flush＝可視復帰/pageshowハンドラは無し）・handoff-demo/app.mjs（P1 単調増加マージ）

- **対策案＝“継ぎ目”の設計線（コード無変更・採否はDaiya/メイン領分・新種P番号なし）**：
  - **(a) P7 の `pageshow`(persisted) ハンドラに「時計の取り直し」を含める**：P7が将来入れる `window.addEventListener('pageshow', e=>{ if(e.persisted){ /*新ビュー*/ } })` の中で、per-viewカウンタ0リセット（P7既存提案）に加えて **`lastTick=Date.now();`（必要なら `vel`/`velSmooth`=0）** も実行＝**短い往復の凍結秒が復帰直後の dt として active_sec に混入するのを塞ぐ**。P12が可視トグルで足す1行(335行(a))の bfcache 版＝「隠れていた間を dt に入れない」を2経路で揃える。
  - **(b) 現状の守りの正しい言語化（過剰不安の抑制）**：**長い往復（≥25秒）での凍結秒水増しは、現物の無操作ゲート(347-348行)が既に弾く＝born免疫**＝ここは新規実装不要。P7の「復帰でactive_sec二重計上」は<u>短い往復に限った話</u>と読み替える＝メインターミナルが塞ぐべき面を「短往復の時計リセット」1点に絞れる（実装コスト最小化）。
  - **(c) per-boxカウンタ側は別＝P7本来の宿題のまま**：active_sec と違い、箱ごとエンゲージメント/revisits/max_scroll_pct は無操作ゲートで弾かれない“累積値”＝**復帰で新ビューにするなら 0 リセットが要る**（P7の209行提案どおり）＝ここは今回の免疫の対象外＝P7のビュー境界判断（session刷新かview連番か）は引き続きDaiya判断。

- **検証方法（番人/メイン領分・1スタジオ目本番化時・P0/P1/P7/P12のライフサイクル境界テスト群で）**：①主戦場 LINE内WKWebView/iOS Safari で「LPをスクロール中に<u>サッと戻る→別ページを10秒見る→進んで復帰</u>（短い往復）」を作り、復帰後の `active_sec` に**その10秒が混入していないか**を実機確認（＝短往復の穴の存在確認）。②同じ往復を「<u>30秒以上</u>別ページ滞在→復帰」（長い往復）に変え、無操作ゲート(25秒)で**凍結秒が弾かれる（active_sec が増えない）**ことを確認（＝現状の守りの効き確認）。③P7の `pageshow` ハンドラ（時計＋カウンタのリセット）を仮に足した場合、①の穴が消え、かつ P12 の可視復帰リセットと**同一往復で二重に走らない**こと＋P1で過去ビューが巻き戻らないことを確認。④bfcache 復帰時に visibilitychange(visible) が鳴るか否かを実機で観測し、**pageshow(persisted) を時計リセットの正規合図として扱う**判断の裏取り（鳴っても鳴らなくても pageshow 側に置けば安全）。

- **優先度**：**P7（bfcache復帰ハンドル）の精緻化＋P12（可視時計）との継ぎ目確定**（新規実装なし・既存2種の適用範囲の切り分けと“時計リセットの置き場所”の設計線）。**新種P番号なし＝P7＋P12への追加観点（第44回P28以来 新種なし継続 45〜107）。コードは触っていない。採否・優先度・実装・QAはDaiya／メイン領分。** 起源（origins.md #107件目・通し108回 記録）＝なぜ「タブ切替で戻った(visibility)」と「戻るボタンで戻った(bfcache navigation)」は同じ“戻ってきた”なのに別の合図なのか＝一方は「文書は生きたまま見え方だけ変わる(可視性)」、他方は「文書が退避/復帰する(ナビゲーション履歴)」という別次元の状態変化で、Webは両者を混同させないため別API(visibilitychange/pageshow+persisted)に分けた＝その分離こそが計測実装者に「復帰処理を2箇所に書く」継ぎ目(P7とP12の谷間)を生んだ根っこ。**判断はDaiya。**

---

## 追加観点（2026-11-10・目付第109回巡回からの還流）＝ビート2「計測・分析技術と競合の動き」＝iOS 26 の新描画“Liquid Glass”がセッションリプレイのマスキング(目隠し)を壊し、Sentry/PostHog/Mixpanel の3ベンダが揃ってiOSの録画を自動オフ/安全封鎖（PII漏れ防止）＝Lokuは画面も入力値も録らない(never-capture)ゆえ伏せ字にすべき中身を持たず壊れようがない＝P24（同一オリジン=録画勢への免疫）への追加観点 第3facet・新種P番号なし（コード無変更）

**前提**：以下は**新規P番号を起こさない**＝第44回P28以来の新種なし継続（45〜108）。既存の **P24（同一オリジン配信＝広告ブロッカー免疫／録画勢への免疫＝外部トラッカー/録画SDK非依存・index.html 464/469-473行）** への**追加観点＝“維持すべき現行の良い設計(never-capture)”のガード**に留める。テーマは第108回宿題#1「第108はB1主役ゆえ次はB2／B2未踏候補(a)PostHog/Plausible/Umami等OSS計測の2026 Q4新機能から盗める堅牢化テク（github.com経由=到達可）」を直撃＝探索主役がPostHog/Sentry/Mixpanelの iOS セッションリプレイ変更履歴に着地。**追記前に本ファイル全読＝P0〜P29＋P35 grep**し、`Liquid Glass/liquid glass/fail closed/8.57.0/Sentry/マスキング崩壊` の既存言及0件を確認、かつ**第103回（線2734＝録画の“捕捉範囲”が主戦場WKWebView/クロスオリジンで既定欠落＝過小捕捉免疫）／第107回（線2862＝rrweb `maskAllInputs:false`＝録画勢が入力“内容”を過剰捕捉・Lokuは入力value非参照＝過剰捕捉免疫）とは別facet**であることを確認：**今回の新facet＝「マスキング(目隠し)そのものがOSの描画層に依存するため、iOS 26 Liquid Glass の描画更新で“目隠しが黙って壊れる(信頼性の崩壊)”＝第103=過小/第107=過剰に続く“目隠しの信頼性”という第3軸」**。**コードは触っていない。** 採否・優先度・実装・QAはDaiya／メイン領分。

### 【P24 への追加観点 第3facet・第109回巡回（2026-11-10）／iOS 26 Liquid Glass がセッションリプレイのマスキングを壊し3ベンダがiOS録画を自動オフ/安全封鎖＝“録ってから隠す(record-then-redact)”方式の描画層依存の脆さが主戦場で露呈＝Lokuの“録らない(never-capture)”は伏せ字にすべき中身が無く壊れようがない＝P24免疫の第3軸(信頼性)】新種P番号なし

- **現象（何者か・測る側の2026秋の事件・一次）**：セッションリプレイ（画面録画ツール）各社のマスキング（機微を伏せ字にする目隠し）が、**iOS 26 の新描画“Liquid Glass”で一斉に壊れた**。
  - **Sentry Cocoa（A・実装者一次／GitHub CHANGELOG直取り成功）**＝`8.57.0`「`Session replay is now automatically disabled in environments with unreliable masking to prevent PII leaks (#6389)`」＝目隠しが不確実な環境では**PII漏れ防止のため録画を自動無効化**。原因＝`potential masking issues introduced by Apple's Liquid Glass rendering changes in iOS 26.0`（Xcode 26 ビルド×iOS 26 実行で view が正しくマスクされない）。override=`options.experimental.enableSessionReplayInUnreliableEnvironment`。**`9.12.0` で redaction 対応やり直し＝再有効化（override撤去）**。URL: https://github.com/getsentry/sentry-cocoa/blob/main/CHANGELOG.md
  - **PostHog（A・一次changelog・検索経由＝posthog.com本体DNS遮断）**＝「Safer iOS replay masking」2026-10-29（Client Libraries Team）＝iOS 録画で**より多くの描画経路を既定で隠す側に倒した**（マスク対象がすり抜ける確率を下げる）。URL: https://posthog.com/changelog
  - **Mixpanel（A・GitHub）**＝同不具合で Xcode 26/iOS 26 ビルドの録画を一旦停止→`v1.2.1` で対応・フラグで再有効化。URL: https://github.com/mixpanel/mixpanel-ios-session-replay-package
  - ＝**主戦場(iOS 26)のど真ん中で、録画が約1世代ぶん「止まった/漏れ得た」**。目隠しが壊れた根っこ＝マスキングは「描画される一つ一つの部品を見て機微を描画の瞬間に塗りつぶす」＝**OS側の描画内部構造に強く依存**ゆえ、Appleが画面描画を作り替えると同じコードでも“塗り残し”が黙って発生する（第105回起源「OSの設計契約」と同型＝Web/計測の1段下のOS層が前提を一方的に変える）。
- **現物との突き合わせ（目付がgrep・2026-11-10）＝Lokuは録画SDK非依存・画面も入力値も録らない(never-capture)**：`index.html` の計測は**同一オリジンの `tick()`（342行・`TICK=200`ms）＝「どの箱を何秒読んだか」という数字だけ**を出す。`keydown` 等は“操作があった合図”(`markActivity`・326行)に使うのみで**入力欄の `value` は一切読まない**。grep＝`rrweb`/`session replay`/マスキング系は現物0件。受け口 `FLUSH_ENDPOINT='/api/attn/collect'`（464行・同一オリジン相対）＝外部録画SaaSへ送らない。＝**伏せ字にすべき中身を最初から1件も捕捉しない＝隠す工程が無い＝隠し損ないも無い＝OSの描画が変わっても漏れない・止める必要もない**。
- **非重複（第103/第107との別facet）**：
  - **第103回（過小捕捉）**＝録画の“捕捉<u>範囲</u>”が主戦場WKWebView/クロスオリジンで既定欠落＝AI要約の母集団が主戦場を外す。
  - **第107回（過剰捕捉）**＝rrweb `maskAllInputs:false`＝録画勢が入力“<u>内容</u>”を既定で録りすぎる＝Lokuは入力value非参照＝データ最小化免疫。
  - **今回（信頼性）**＝目隠し<u>そのもの</u>がOS描画層に依存し、OS更新(Liquid Glass)で黙って壊れ、ベンダが録画を撤退させる＝**“過小/過剰”に続く第3軸＝「目隠しの信頼性＝OS描画依存の脆さ」**。Lokuのnever-captureは3軸すべてにborn免疫。
- **対策案（コードは触らない・新規実装なし）**：
  - **(維持ガード)** 現行の**同一オリジン・録画非依存・画面/入力値 非捕捉**設計を維持すべき根拠が1つ増えた＝「主戦場で計測を止めずに続けられる堅牢性の配当」。データ最小化は建前でなく堅牢性の設計判断。
  - **(将来の併用時ガード)** もし将来 Loku が録画ツール（Clarity/Hotjar/PostHog等）を併用・連携するなら、録画データは**主戦場iOSで「録れていない期間」「マスキング崩壊で提供停止した期間」が虫食い**＝それを Loku の読了秒と並べて店主に見せると**iOSの客ほど“録画で裏が取れない”非対称**が生じる。役割分離＝「録画は補助・主戦場の正は Loku の読了秒／録画の欠測・崩壊期間を数字の信頼区間に添える」。
- **検証方法**：番人(qa-auditor)領分＝実機E2E（iOS 26 LINE内WKWebView）で「collectペイロードに画面内容・入力欄 `value` が一切乗らないこと（録画SDK非依存・`keydown` は合図のみ）」をレグレッションガード＝**OS描画が変わっても Loku は機微を捕捉しない**を境界テスト化。
- **優先度**：**低〜中**（現物はnever-capture設計ゆえborn免疫＝新規実装なし。実務上の要は「録画ツール併用を安易に増やさない／併用するなら主戦場iOSの録画欠測・崩壊を数字に添える」という設計・オンボーディング方針）。**新種P番号なし＝第44回P28以来 新種なし継続（45〜108）。コードは触っていない。採否・優先度・実装・QAはDaiya／メイン領分。** 法規制（録画のPII/同意）は見廻り領分。


## 追加観点（2026-11-11・目付第110回巡回からの還流）＝ビート1「計測精度の敵」＝離脱 `sendBeacon` の `application/json` ペイロードは「CORS安全リスト外」＝クロスオリジン送信時に事前確認(preflight)が要り、ページ消滅時にレンダラが片付けられて事前確認が未完→本送信が静かに落ちる／Lokuは本番 `FLUSH_ENDPOINT` が相対パス `/api/attn/collect`＝同一オリジンゆえ事前確認が規格上発生せずborn免疫＝P19（新規種／離脱時送信）への追加観点・新種P番号なし（コード無変更）

- **既存P19との関係（非重複の別facet）**：既存P19（第18回巡回・本ファイル485行〜）は `sendBeacon` が **(1)保持中ビーコンの合計バイト超過／(2)1本が64KiB超** の時に例外でなく返り値 `false` を返す＝それを見て `fetch(keepalive:true)` へフォールバックすべき、という**「キュー溢れ/サイズ超過」facet**。今回は**別facet＝「Content-Type と CORS（送り先オリジン）」facet**。追記前に `preflight`/`safelist`/`CORS`/`Content-Type`/`application/json`/`text/plain`/`同一オリジン` で全read＋grepし、既存はバイト上限・返り値のみでContent-Type/CORS/preflightには未言及を確認（第107回恒久メモ(iv)=seed-sprawl回避＝前回が触れなかった別facetに限定）。

- **現象（一次の事実）**：CORSで「事前確認(preflight)なしに送ってよい」単純リクエストのContent-Typeは **`application/x-www-form-urlencoded` / `multipart/form-data` / `text/plain` の3種だけ**（MDN「CORS-safelisted request header」＝Fetch仕様・S／`raw.githubusercontent.com/mdn/content/main/files/en-us/glossary/cors-safelisted_request_header/index.md` から直取りで原典3語を確認）。**`application/json` はこの3種に入らない**＝クロスオリジンに送る時は本送信の前に `OPTIONS`（preflight）を1往復投げる決まり。この事前確認は**描画プロセス（レンダラ）の中で走る**ため、**ページが消える離脱時はレンダラが先に片付けられ、事前確認が終わる前にプロセスが無くなる＝本送信が永遠に出ない**（Chromium開発者説明・A／Chromiumは「Intent to Temporarily Remove: sendBeacon() with a Blob whose type is not CORS-safelisted」＝安全リスト外Blob型beaconの一時撤去意向まで出した・blink-dev・A／WebKitも `LayoutTests/.../beacon/cors/cors-preflight-blob-failure.html`・`crossorigin-arraybufferview-no-preflight.html` でこの挙動を持つ・S）。なおMDNの `sendBeacon` 本体ページは「HTTP POSTで送る」「64KiB上限・`false`返り」までしか書かず**Content-Type/CORS/preflightには一切触れない**＝実装者の盲点になりやすい（本体ページも直取りして“書いていない”ことを確認）。

- **根拠URL**：
  - MDN「CORS-safelisted request header」（Content-Type安全リスト3種・application/json非該当＝preflight要）＝S：https://raw.githubusercontent.com/mdn/content/main/files/en-us/glossary/cors-safelisted_request_header/index.md （原典・直取り成功）／ 公開面 https://developer.mozilla.org/en-US/docs/Glossary/CORS-safelisted_request_header
  - MDN「Navigator: sendBeacon()」（64KiB・false・POST・Content-Type/CORS記載なし）＝S：https://raw.githubusercontent.com/mdn/content/main/files/en-us/web/api/navigator/sendbeacon/index.md
  - Chromium blink-dev「Intent to Temporarily Remove: sendBeacon() with a Blob whose type is not CORS-safelisted」＝A（preflightはレンダラで走りunloadで殺され得る／groups.google.com はセッションDNS遮断＝検索相互一致で確認）：https://groups.google.com/a/chromium.org/g/blink-dev/c/dAfYF2gauw4
  - WebKit LayoutTests（beacon CORS preflight 挙動）＝S（webkit.googlesource.com はセッションDNS遮断＝検索index上でpath確認）：LayoutTests/imported/w3c/web-platform-tests/beacon/beacon-cors.sub.window.js ／ LayoutTests/http/wpt/beacon/cors/cors-preflight-blob-failure.html
  - 現物（A）：loku-tuning-plugin/index.html `flush()`（473行＝`navigator.sendBeacon(FLUSH_ENDPOINT, new Blob([flushPayload()],{type:'application/json'}))`）・`FLUSH_ENDPOINT` 既定（464行コメント＝本番は相対パス `/api/attn/collect`・デモは `null`＝非送信）／ handoff-demo/app.mjs collect（364行・同一オリジンJSON受け）。

- **現物との突き合わせ＝Lokuのborn免疫**：Lokuの `flush()` は確かに `application/json` のBlobを使うが、**本番 `FLUSH_ENDPOINT` の既定は相対パス `/api/attn/collect`＝必ず同一オリジン**＝**クロスオリジンでないため preflight は規格上起こりようがない**＝`application/json` でも離脱ビーコンは前さばき無しに1発で届く。**`application/json` を使っていても安全なのは「送り先が自分と同じドメインだから」の一点に効いている**。しかも**「集約先を同一オリジン(1st-party・相対パス)に保つ」という1つの条件が同時に3つを守る**＝(i)この離脱ビーコンのpreflight回避（本件）／(ii)匿名ID `anon_id` がITPの“3rd-partyストレージ7日削除”を受けない（**P3**）／(iii)`referrer`・起源パラメータの入力が保たれる（**P5**）＝**単一条件の多重防御**（本ファイル157行「P3補遺＝デバイス個性を識別に使わない＝P3+P5同時防御」と同型の“1条件×複数防御”）。

- **対策案（コードは触っていない・採否と優先度はDaiya/メイン領分）**：
  - **(a) 同一オリジン集約の維持＝既定の正着**：`FLUSH_ENDPOINT` を相対パス（同一オリジン）に保つ限り、`application/json` のままで preflight は発生しない＝現状維持が最善。新規実装は不要（＝“同一オリジンを崩さない”設計ガード）。これはP3（ITP 7日削除回避）・P5（起源入力保持）と同時に効く単一条件。
  - **(b) クロスオリジン集約が将来不可避な場合のみ**（例：スタジオ横断の共通集約ドメイン `collect.loku.jp` へ絶対URLで送る構成）：離脱ビーコンの本文を **`text/plain` のBlobでJSON文字列として送る**（`new Blob([flushPayload()],{type:'text/plain'})`＝安全リスト＝preflight無し）＋サーバ側で `JSON.parse`。あるいは受け口側で `OPTIONS` に正しいCORSヘッダ（`Access-Control-Allow-Origin`/`-Methods`/`-Headers`）を返す設計を前提化するが、**離脱時はpreflight自体が落ち得るため `text/plain` 回避の方が主戦場で堅い**。
  - **(c) 既存P19のフォールバック（`fetch(keepalive:true)`）もクロスオリジンなら正しいCORS必須**＝P19(a)の `fetch` 経路にも同じ preflight 論点が付く（Content-Type を `text/plain` にするか、サーバのCORS前提化）。

- **検証方法（メインターミナル領分・1スタジオ目本番化時）**：iOS 26 の LINE内WKWebView／モバイルSafari で、`FLUSH_ENDPOINT` が **(a)同一オリジン相対パス時** と **(b)仮に絶対URL（別ドメイン）時** の離脱ビーコン到達率を、受け口のネットワークログ（collect の着弾数 vs 離脱イベント数）で実測比較＝(b)で到達率が落ちるなら preflight ドロップの実証＝`text/plain` 化で回復するかを併せて確認。**数字は実測で出す＝ここで作らない**。

- **優先度**：**現行の同一オリジン集約が維持される限り実装不要（＝P19への“Content-Type/オリジンを崩さない”ガード）**。スタジオ横断の共通集約ドメイン等でクロスオリジン送信を検討する局面が来た時のみ「中」（`text/plain` 化 or CORS前提化）。判断はDaiya。


## 追加観点（2026-11-12・目付第111回巡回からの還流）＝ビート2「計測・分析技術と競合の動き」＝計測ツール大手PostHogの“推奨の安全な入れ方(secure install)”は計測スクリプト(ローダー)に `SHA-384` のSubresource Integrity(中身の指紋)を留めること＝業界は“計測スクリプトの改ざん(供給網攻撃)”まで守り始めた＝計測スクリプトは「差し替わると下流(因果・レポート)が全部まとめて狂う最上流の1枚」＝Lokuのデモは `<script>` 直書き(index.html 285行)で“差し替わる外部ファイルが無い”born免疫・本番 `loku-attn.js`(447行で本番SDK化明記)は同一オリジン＋(任意で)SRI指紋留めの維持が肝＝P24（同一オリジン＝広告ブロッカー/録画勢への免疫）への追加観点 第4軸「配信物の改ざん耐性（供給網）」・新種P番号なし（コード無変更）

### 【P24 への追加観点 第4軸・第111回巡回（2026-11-12）／計測スクリプトのSubresource Integrity(SRI指紋留め)＝業界(PostHog公式security doc=A)は計測ローダーに `sha384` 指紋を貼る“安全な入れ方”を推奨＝「計測スクリプトという最上流の1枚が途中で差し替えられない保証」＝P24の広告ブロッカー免疫(第24)・録画勢免疫(第103過小/第107過剰/第109信頼性)とは別軸＝配信物そのものの完全性／Lokuのデモ直書きは“差し替わる外部ファイルが無い”最上位免疫・本番loku-attn.jsは同一オリジン＋指紋留めの維持】新種P番号なし

**前提**：以下は**新規P番号を起こさない**＝第44回P28以来の新種なし継続（45〜110）。既存の **P24（同一オリジン配信＝広告ブロッカー免疫／録画勢への免疫＝外部トラッカー/録画SDK非依存・index.html 464/469-473行）** への**追加観点＝“維持すべき現行の良い設計(配信物の完全性)”のガード**に留める。テーマは第110回宿題#1「第110はB1主役ゆえ次はB2／B2未踏サブ候補(a)PostHog/Plausible/Umami等OSS計測の2026 Q4新機能から盗める堅牢化テク（github.com経由=到達可・各SDK CHANGELOG/releases）」を直撃＝探索主役がPostHog公式の“安全な入れ方(secure install)”＝計測ローダーへのSRI指紋留めに着地。**追記前に本ファイル全読＝P0〜P29＋P35 grep**し、`integrity/subresource/SRI/改ざん/tamper/供給網/supply` の既存言及を確認：**P20（線712-727＝collectの“未知box_keyのPOST改ざん”を入口で門番＝“汚いキー”の問題）／P81相当（線2220-2240＝CSP `connect-src` が離脱送信を止める＝“送信経路”の問題）／P24既存（広告ブロッカー＝外部ドメイン呼ばない・録画＝画面/入力を録らない）のいずれにも「計測スクリプト（配信物）そのものが途中で差し替えられない完全性」は無い別軸**であることを確認：**今回の新軸＝「スクリプト配信物の完全性（供給網でローダーが改ざんされない保証）」＝第24=外部を呼ばない/第103-109=録らない、に続く“P24の第4軸”**。**コードは触っていない。** 採否・優先度・実装・QAはDaiya／メイン領分。

- **一次（業界の“安全な入れ方”）**：
  - **PostHog公式「Securely install the JavaScript SDK」（A・実装者一次／posthog.com DNS遮断ゆえ検索結果の原典引用で確認）**＝検証済みの特定リリースをダウンロード→ローカルで `openssl` により `sha384` ダイジェストを計算→ローダーが動的に作る `<script>` に `p.integrity = "sha384-<SHA384_BASE64_DIGEST>"` と `p.crossOrigin = "anonymous"` を設定し、**バージョン固定パス `/static/1.444.0/array.js`** を読む。注意2点＝(i)ファイルが正当更新されたら指紋も貼り替えないと読めなくなる／(ii)だから“更新を止めるな”＝指紋固定がセキュリティ修正の到達を妨げないよう運用せよ。URL: https://posthog.com/docs/libraries/js/security
  - **W3C「Subresource Integrity Level 2」WD `WD-sri-2-20260318`（S・2026-03-18／www.w3.org DNS遮断＝検索相互一致）**＝ブラウザは `sha256`/`sha384`/`sha512` の3種すべて対応を要求。URL: https://www.w3.org/TR/2026/WD-sri-2-20260318/
  - **MDN「integrity 属性」（S・developer.mozilla.org DNS遮断＝検索相互一致）**＝対応は `sha256`/`sha384`/`sha512`・後ろほど強い。整合性不一致ならブラウザは実行を拒否。クロスオリジン取得には `crossorigin` が要る。URL: https://developer.mozilla.org/docs/Web/HTML/Reference/Attributes/integrity
- **なぜ重要か（計測土台の芯）**：計測スクリプトは**全ページで一番上流を走る1枚**＝ここが差し替われば、**受け口(app.mjs)には“見た目はきれいな嘘”（宣言済みの正しいキーで偽の値）が届き、下流の因果(causal.mjs)・レポートまで静かに汚れる**。これは目付の存在理由「入力の計測が狂えば因果もレポートも砂上」の**スクリプト版**。しかも**P20では弾けない**＝P20は“未宣言キーのPOST”を門番するが、改ざんスクリプトは“正しいキーで偽の値”を送る別経路。
- **現物照合（2026-11-12・目付grep）**：
  - **デモ版＝計測ロジック（`tick()`/`flush()`/箱判定）は `index.html` 285行の `<script>` に直書き**＝**外部 `src=` で取りに行く計測ファイルが無い＝“途中で差し替わる1枚”が存在しない**（SRIは外部取得リソースのみ対象＝直書きは対象外＝攻撃面ごと不在＝最上位の免疫）。
  - **本番＝`index.html` 447行「本番SDK(loku-attn.js)化の要点」と明記**＝本番では外部の1st-partyファイルになる。送り先 `FLUSH_ENDPOINT` は相対パス `/api/attn/collect`＝同一オリジン（P24の芯）。
- **対策案（コードは触らない・現象→対策の記述のみ）**：
  - **(a) デモの直書き（index.html 285行）は最上位免疫＝維持**（“外部ファイルにしない”が最も堅い）。
  - **(b) 本番 `loku-attn.js` は同一オリジンの固定パスで配る。第三者/共有CDNに置く構成なら `integrity="sha384-…"` ＋ `crossorigin` を貼る＝“更新時は指紋も貼り替える”運用込み**（PostHog注意＝指紋固定がセキュリティ修正の到達を妨げないよう更新を止めない）。
  - **(c) SRIは外部取得リソースのみ対象＝直書きは対象外＝“そもそも外部ファイルにしない／しても1st-party＋指紋”が最も堅い**。
- **検証方法**：本番 `loku-attn.js` の配信元が(i)同一オリジン固定パスか(ii)指紋留めがあるかを**オンボーディング時チェック**に入れ、**CDN/ホスト変更の構成レビューで“指紋の貼り替え漏れ＝スクリプトが読めなくなる／留めが外れる”を番犬化**（実装・QAはメイン領分）。
- **優先度**：**低〜中**＝デモ直書きなら**実装不要（“配信物の完全性”ガード）**。本番の外部配信/CDN化を検討する時のみ中。**新種P番号なし＝P24への追加観点 第4軸（第44回P28以来 新種なし継続 45〜110）。コードは触っていない。採否・優先度・実装・QAはDaiya／メイン領分。**

## 追加観点（2026-11-14・目付第112回巡回からの還流）＝ビート1「計測精度の敵（プライバシーによるID持続の制限）」＝Safari/WebKit 27 が“メール名寄せインフラ(identity resolution)”への通信を<ドメイン層で>遮断＝P5/P3/P9への追加観点・新種P番号なし（コード無変更）

**前提**：WebKit公式ブログ「Blocking Identity Resolution Infrastructure」（2026-10-19・John Wilander/Charlie Wolfe/Matthew Finkel）の答え合わせ。以下は実装照合表（P0-P3済）・P5（LTP＝URLクリックID剥がし）・P9（merge／identity stitching）・既存P番号（P6-P29/P35）とは**重複しない、P5/P3/P9への追加観点＝“第三者 identity-resolution インフラ非依存”を急所条件として明文化＋店主後付け時の監視点**。**新規P番号は起こさない＝第44回P28以来の新種なしを継続（45〜111）。追記前に本ファイル全読（P0〜P29＋P35 grep＋identity resolution/名寄せ/Safari 27 既出箇所を確認）し、第62/69（LTP＝URL印削り）・第9回P9（merge層）・第67（複数OA friend_id）のいずれとも機構が別層であることを確認。** コードは触っていない。採否・優先度・実装・QAはDaiya／メイン領分。

### 【P5／P3／P9・追加観点】ブラウザが“メール→持続ID”の第三者名寄せ業者への通信をドメイン層で遮断＝Lokuの一人称ID完結はborn免疫＝「第三者CDP/メール名寄せを後付けしない」を急所条件（番犬）として明文化
- **現象**：Safari/WebKit 27（iOS/iPadOS/macOS/visionOS 27）が、**ログイン/メルマガ登録で集めたメールアドレスを“サイトをまたいで持続する追跡ID”に変換する第三者 identity-resolution インフラ業者への通信を、ドメイン単位で遮断**する（例えると：別々の店で書いた会員カードを裏で1枚の共通名簿に突き合わせる“名寄せ業者”への配線そのものを、店の壁の中で切る）。WebKit は背景を「クロスサイトCookieは6年前に全面遮断・名寄せはそのCookie後の抜け道」と位置づけ＝**ITP→P3（anon_id揮発）、LTP→P5（URLクリックID剥がし）に続く“サイト越えに人を束ねる手段をブラウザが一枚ずつ剥がす”一本の潮流の最新手**。
  - **重要＝別層の確認**：第62/69回で扱った **Link Tracking Protection（P5）は「URL末尾のクリックID（gclid/fbclid/twclid/si/xmt/cn/cxt）を剥がす」=URLの印削り**。今回は**「業者サーバーへの通信をドメインで断つ」=ネットワーク層の遮断**＝別機構。第9回P9（Lokuの merge層の orphan 匿名ID＝自前の名寄せの抜け）とも別＝今回は**第三者(外部)名寄せインフラへの非依存**の話。
  - **現物確認（当たり）**：Lokuの識別は**(1)端末内 `localStorage` の自前 `anon_id`（index.html SDK雛形 `getAnonId()`・P3＝TTL7日揮発前提）(2)LINE友だち追加後の `friend_id`（app.mjs identity Map・P9＝恒久キー）**のみ。**来訪者のメールアドレスを第三者名寄せ業者（LiveRamp RampID 等）へ送る導線は現物に存在しない**（index.html に email/identity-vendor 送信 grep 0件・唯一の input は consentChk 140行）＝**この遮断で壊れる計測行が1行も無い＝born免疫**。かつ「決定的マッチ＋リアルタイム＋ファーストパーティ優先」の2026名寄せ本流（第67回で確認）と `friend_id` 思想が同家系＝**ブラウザが第三者名寄せを潰すほどLokuの一人称完結の相対優位が上がる**。
- **根拠URL**：WebKit Blog「Blocking Identity Resolution Infrastructure」2026-10-19（S・webkit.orgはDNS遮断ゆえ直取り未達／mjtsai.com・helpnetsecurity.com(10/21)・ppc.land・Relevant Audience・CyberInsider の5独立源で日付/著者/中核主張が相互一致＝**A→traced**） https://mjtsai.com/blog/?p=53607 ／ https://www.helpnetsecurity.com/2026/10/21/apple-safari-tracking-protection/ ／ WebKit Bugzilla bug 307853/324771（対象ドメイン adsrvr.org/rlcdn.com/pippio.com 等は二次・一次直取り未達） https://bugs.webkit.org/show_bug.cgi?id=324771
- **対策案（コードは触らない・提案のみ）**：
  - (a)**現状維持が正着**＝Lokuは一人称ID完結ゆえ追加実装不要（この遮断に対しborn免疫）。
  - (b)**急所条件の明文化（番犬）**＝「**Lokuの計測/帰属に第三者 identity-resolution/メール名寄せ(enhanced conversions の email-match・CDP の identity graph)を“失った帰属の回収”目的で後付けしない**」を構成変更レビューの一発判定条件に追加（既存の急所3条件＝(1)同一オリジン集約(2)端末個性を識別に使わない(3)never-capture に続く**第4条件＝(4)サイト越え名寄せ(第三者)に依存しない＝一人称ID固定**）。
  - (c)**監視点（店主が後付けした場合）**＝店主が別途CDP/メール名寄せを導入している場合、主戦場iOS(Safari/WebKit 27)で**その業者への通信が黙って切られ突合率が静かにゼロへ寄る**＝店主は「広告成果が急落した」と**実需の変化と誤読**しうる。Lokuの一人称計測を**“動かない基準線”**として提示し、その誤読を剥がす。
- **検証方法**：(1)本番オンボーディング/構成変更レビューで「第三者 identity-resolution/メール名寄せベンダーへの送信導線が無いか」を番犬チェック（負のテスト＝あってはならない）。(2)決断面(surface)別・流入元別の到達/突合率を定点し、**特定経路だけの急減が“導線断/遮断”か“実需変化”か**を切り分ける検知器を用意。(3)W-112a（WebKitブロックリストの動的化・対象ドメイン確定）の一次(bugzilla/webkit.org許可時)追跡。
- **優先度**：**実装は不要（born免疫）／(b)の急所条件明文化は中（構成変更レビューの番犬項目として常設価値）**。P5/P3/P9への追加観点・新種P番号なし（45〜111継続）・目付第112回巡回からの還流・コード無変更。

## 追加観点（2026-11-19・目付第114回巡回からの還流）＝ビート1「計測精度の敵（時計源の信頼性）」＝滞在秒 `active_sec` を刻む `tick()` の経過秒 `dt` は `Date.now()`（壁時計）で測る＝NTP自動補正/手動変更/夏時間で可視中でも時刻がジャンプすると `dt` が負or膨張しうる／業界定石は単調時計 `performance.now()`で測れ＝P12（可視復帰の時計）＋第46回(2)（LPM=実クロックdtで積む）への追加観点＝**自己訂正**（新種P番号なし・コード無変更）

### 【P12＋第46回(2)への追加観点＝訂正／`dt` の計測は `Date.now()`=壁時計であって単調時計 `performance.now()` ではない＝第46回「Lokuは単調時計の定石を実装済」は厳密には不正確＝残る穴=壁時計ジャンプ(NTP/手動/夏時間)で可視中でもdtが負/膨張】新種P番号なし

**前提**：以下は**新規P番号を起こさない**＝第44回P28以来の新種なし継続（45〜113）。本件は既存ノートの**自己訂正（誤報訂正）**＝第113回で確立した「成熟ノートの主産物は新種P番号より“答え合わせの質と誤報訂正”」の実践。**追記前に本ファイル全読＝`performance.now`/`monotonic`/`Date.now`/`時計`/`dt` を grep し、以下の既存種と非重複を確認**：
- **P12（第11回・可視復帰の時計＝line 325付近）**＝タブ/アプリを離れて戻る境目で `lastTick` を取り直す＝**可視トグル(visibilitychange)に紐づく**凍結秒の混入。
- **第26回 P12追加観点（line 665-673付近）**＝巨大 `dt` のクランプ(`dt=Math.min(…)`)/異常dtゲートを「保険」から「芯」へ格上げ＝ただし**(a)設計材料で未実装 (b)`Math.min` は“負のdt”を止めない (c)背景凍結/間引き前提の発想**。
- **第46回(2)（line 1267/1273付近）**＝iOS低電力モード/背景タイマー間引きへの免疫確認。ここで「業界のタイマードリフト補正の定石『固定増分でなく `performance.now()`/実クロック差分で積め』を**Lokuは既に実装**」と記した＝**本件が訂正する当の記述**。
- **P1追加観点(event-time・line 1130付近)**＝「どの時刻を payload に保存するか(event-time vs processing-time)」＝本件の「経過の“測り方”(壁時計vs単調時計)」とは別facet。

いずれも**「可視のまま・凍結もしていないのに、時計そのものが時刻合わせで前後にジャンプして `dt` が狂う」経路は拾っていない**＝本件は**既存種の“訂正＋残る1点の明示”**。**コードは触っていない。** 採否・優先度・実装・QAはDaiya／メイン領分。

- **現象（S一次＋現物grep A）**：
  - **(1) 現物は経過秒を壁時計 `Date.now()` の差で積む（現物grep A）**＝`tick()`（index.html 342-349行）は `var now=Date.now(), dt=(now-lastTick)/1000; lastTick=now;`＝「固定増分でなく実際に経過した時刻差で積む」半分は正しい（当たり＝第46回の指摘どおり）。**だが使っている時計は `Date.now()`＝壁時計**（例えると：壁掛けのカレンダー時計。誰かが針を合わせ直せば進みも戻りもする）。`lastTick=Date.now()`（323行）・`markActivity`/`anon_id`/`flush` も全て `Date.now()`（grep確認）。
  - **(2) `Date.now()` は時刻調整の影響を受ける（S一次 MDN/W3C）**＝MDN「`Date.now()` may have been impacted by system and user clock adjustments, clock skew, etc.」／W3C High Resolution Time「2回の `Date.now()` の差で出した経過時間は、途中で時計が調整されると**マイナスになりうる**（unsafe current time can decrease）」。対して `performance.now()` は**単調時計**（例えると：押した瞬間から絶対に巻き戻らないストップウォッチ）＝MDN「its current time never decreases and isn't subject to adjustments」＝固定起点(time origin)から数え・減らず・調整免疫。
  - **(3) 主戦場スマホは時刻ジャンプが日常（機構S）**＝NTP自動補正・手動時刻変更・夏時間(DST)切替・「日付と時刻を自動設定」トグルのON/OFF＝いずれも壁時計を前後に飛ばす。**前に飛べば `dt` が膨張（滞在水増し）／後ろに戻れば `dt` が負（`totalActive+=dt` で滞在が目減り）**。`tick()` 343行に `dt` の下限/上限ガードは無い（grep 0件）＝第26回で提案したクランプも未実装。しかも**可視トグルも凍結も伴わない**ため P12（復帰リセット）も第46回（throttle）も発火せず素通りする。
- **なぜ重要か（計測土台の芯）**：`active_sec`・箱の `activeView+=dt*coverage`（362行）＝**全スタジオの滞在/視線の土台の物差し**。時計ジャンプを跨いだ来訪だけ秒数が静かに狂い、**どの来訪で起きたか区別できない**＝店主に見せる「平均滞在/この箱を◯秒見た」が個別に汚れ、下流の因果(causal.mjs)の入力(熱心さ)が歪む。頻度は低いが「起きても気づけない」のが怖い（目付の存在理由「入力が狂えば因果もレポートも砂上」の時計版）。
- **根拠URL（S/A）**：
  - MDN「Performance: now() method」（S・developer.mozilla.org はDNS遮断ゆえ raw.githubusercontent.com/mdn ミラーで一次確認）＝「its current time never decreases and isn't subject to adjustments」「`Date.now()` may have been impacted by system and user clock adjustments, clock skew」 https://raw.githubusercontent.com/mdn/content/main/files/en-us/web/api/performance/now/index.md
  - W3C「High Resolution Time」（S・www.w3.org はDNS遮断＝検索相互一致で確認）＝単調時計は減らない/調整免疫・`Date.now()` 差は負になりうる https://www.w3.org/TR/hr-time-3/
  - Chrome for Developers「When milliseconds are not enough: performance.now()」（A）＝性能計測は単調時計で https://developer.chrome.com/blog/when-milliseconds-are-not-enough-performance-now
  - 現物（A・grep 2026-11-19）：index.html 322-323行（`lastTick=Date.now()`）・342-349行（`dt=(now-lastTick)/1000`・ガードなし）・362行（`activeView+=dt*coverage`）・367行（`setTimeout(tick,TICK)`）。
- **対策案（コードは触らない・提案のみ・採否と優先度はDaiya/メイン領分）**：
  - **(a) `dt` を単調時計で積む（源流の修正）**＝`tick()` の `now` を `performance.now()` に変える（`lastTick`/`markActivity` の“経過を測る用途”も単調側へ）。**カレンダー時刻として保存したい値（`anon_id` の `at`・`started_at`・`last_seen_at`）は `Date.now()` のまま**＝「長さは単調時計・人に見せる時刻は壁時計」とW3C定石どおり二枚に割る。
  - **(b) 当面の軽いガード（単調化しない場合の保険）**＝`var dt=(now-lastTick)/1000; if(dt<0||dt>CLAMP) dt=0;`（負や巨大な `dt` はその刻みを無加算にし `lastTick` だけ取り直す）＝第26回「異常dtゲート」を**負値側にも拡張**（`Math.min` だけでは負を止められない点の補完）。
  - **(c) どちらも P12（可視復帰リセット）・P7（bfcache復帰）と同一往復で二重に走らないことだけ確認**（第46回・P12本体の非重複メモを踏襲）。
- **検証方法（番人/メイン領分・1スタジオ目本番化時・P7/P12境界テスト群で）**：①来訪中に端末時刻を**(i)数分戻す(ii)数分進める(iii)夏時間切替**を注入し、`active_sec` が負/異常膨張にならないか（単調時計 or ガードで吸収されるか）②正常時（時計無変更）に `performance.now()` 化しても従来の `active_sec` と一致するか（回帰）③箱の `activeView`(362行)も同様に保護されるか④`Date.now()` を使い続ける保存値（カレンダー時刻）に影響が出ていないか。**数字は実測で出す＝ここで作らない。**
- **優先度**：**低〜中**＝頻度は低いが「起きても検知不能」ゆえ土台の信頼性として中。**(a)は数行の置換・(b)は1行**＝実装は軽い。判断はDaiya。
- **位置づけ**：第35(CNAME)・第41(farbling)・第42(event-time)・第46(LPM)と続く「同一オリジン/素の設計ゆえ免疫＋残る1点をガード」系譜の中で、**本件は珍しく“免疫でなく本物の穴”＝しかも自分の過去ノート(第46回)の自己評価の訂正**。起源掘り#113（なぜ単調時計が作られたか）と対：発明が解いた「壁時計は時刻調整で壊れる」問題を、Lokuは今も `Date.now()` で素手で持っている。**新種P番号なし（45〜113継続）・目付第114回巡回からの還流・コード無変更。**

---

## 追加観点（2026-11-20・目付第115回巡回からの還流）＝ビート1・2「計測精度の敵（離脱時送信の冪等性）」＝離脱flushは `visibilitychange(hidden)`＋`pagehide` の二重発火で**同一バッチが二度着信**しうる／**値型は P1 の max/先着/既存チェックで冪等＝鍵無しで effectively-once＝免疫**・**唯一の抜け＝append/件数型 `bot_excluded.push`（app.mjs 386）が二重発火で件数水増し**＝P1（単調増加マージ）への追加観点（新種P番号なし・コード無変更）

### 【P1への追加観点＝二重着信(duplicate arrival)の“値/件数”切り分け／P1は値を鍵無しで冪等化＝免疫・件数型フィールドだけ射程外】新種P番号なし

**前提**：以下は**新規P番号を起こさない**＝第44回P28以来の新種なし継続（45〜115）。本件は既存種 **P0（離脱flush実装）・P1（単調増加マージ）・P2（bot除外）** の**射程の精密化と“残る1点”の明示**。**追記前に本ファイル全読＝`二重`/`重複`/`idempot`/`冪等`/`dedup`/`batch_id`/`event_id`/`visibilitychange.*pagehide`/`bot_excluded` を grep し、以下の既存種と非重複を確認**：
- **P0（離脱flush・line 21-28付近）**＝`visibilitychange(hidden)`＋`pagehide` の二段実装を提案し、line 28 に「`flush()` は冪等に（同一 `anon_id` で複数回来る前提）」と**送信側の意図**を記載。**だが“受け口のどのフィールドが冪等でどれが非冪等か”の切り分けは未記載**＝本件はその補完。
- **P1（単調増加マージ・実装済）**＝「後着の**途中スナップショット（小さい“値”）**が確定値を巻き戻さないよう `Math.max`」＝**異なる中身のバッチ**を守る種。本件は「**同一の中身のバッチが同一遷移で二度来る**」側＝P1の“もう一つの効能（値の冪等化）”の明文化＋その射程外の件数型を指摘。
- **P2（bot除外・実装済）**＝UA/挙動でbotを弾き `bot_excluded` に記録し件数可視化。**本件はその `bot_excluded.push` が“二重着信で水増しする非冪等経路”である点**＝P2の実装の副作用の指摘（bot判定ロジック自体はP2のまま・非重複）。
- **P19（sendBeacon返り値/64KiB・line 483付近）**＝送信の成否/サイズ。本件は成否でなく「成功が二度起きた時の受け口の挙動」＝別facet。

いずれも**「同一バッチの二度着信で、値は守られるが件数型だけ水増しする」切り分けは未記載**＝本件は既存種の射程精密化。**コードは触っていない。** 採否・優先度・実装・QAはDaiya／メイン領分。

- **現象（S一次＋A実装者レポ＋現物grep A）**：
  - **(1) 二重発火は仕様どおり起きる（S）**＝現物 index.html 475-476行は `document.addEventListener('visibilitychange',()=>{if(document.visibilityState==='hidden')flush();})` と `window.addEventListener('pagehide',flush)` の**両方**を同じ `flush()`（465-473行＝`navigator.sendBeacon(FLUSH_ENDPOINT, Blob[application/json])`）に繋ぐ（grep確認）。MDN一次＝「`visibilitychange` は `pagehide` の**後に**delivered／最も確実なのは `visibilitychange` で送り `pagehide` をフォールバックに足すこと／`pagehide` はモバイルで確実に発火しない」。**スマホでアプリ切替→終了の典型フローでは両方鳴る＝同一ペイロードが二度 `sendBeacon` される**（＝二重着信）。
  - **(2) 値型フィールドは P1 等で冪等＝免疫（現物grep A）**＝受け口 app.mjs collect は：`active_sec = Math.max(sess.active_sec||0, d.active_sec)`（429行）／box_stats の `active_view/engagement/revisits` も全て `Math.max`（443-445行）／`entry_*`・`referrer`・`target_id`・`change_id`・`utm`・`lt_ad` は `== null` ガードで**先着優先**（399-412/421-424行）／タグ発火は `recordFires`→既存チェック(`exists`)してから push（193行）。**同一バッチが二度届いても全フィールドが“同じ値で上書き/既にあるので足さない”＝結果不変＝実質 exactly-once（effectively-once-on-values）**。しかも**idempotency key（`batch_id`/`event_id`）を使わず**、`Math.max` という**演算自体が冪等**な性質で達成（CRDT的）＝鍵台帳が要らない綺麗な設計。
  - **(3) 唯一の抜け＝append/件数型（現物grep A）**＝`if (BOT_UA_RE.test(ua)) { store.bot_excluded.push({reason:'bot_ua', ua, page_slug, at:Date.now()}); return send(200,{ok:true,excluded:'bot_ua'}); }`（385-388行）＝**bot UAを弾いた記録を届いた回数だけ1行 push**し、max統合に乗らず return。**botが離脱時に二重ビーコンを撃つと `bot_excluded` の件数が2倍**になりうる。これは因果/レポートの“値”ではなく、**コメント383行「GA4は黙って消すがうちは件数を可視化＝店主への信頼の担保」のそのカウンタ**＝水増しで信頼演出が過大表示。
- **なぜ重要か**：Lokuの主役データ（滞在秒・視線）は**born免疫＝これは強い安心材料として店主に言える**（“二度届いても数字は動きません”）。一方 `bot_excluded` は「数字の正確さで売る」商品の**信頼カウンタ**ゆえ、水増しは実害小でも筋として放置しづらい。目付の存在理由「入力の件数まで含めて信用できるか」の一例。
- **根拠URL（S/A）**：
  - MDN「Navigator: sendBeacon()」（S・developer.mozilla.org は今回DNS遮断＝検索相互一致で確認）＝「the `visibilitychange` event … is delivered after the `pagehide` event」「most reliable: send in `visibilitychange`, add `pagehide` as a fallback」「`pagehide` is not reliably triggered, especially on mobile」 https://developer.mozilla.org/en-US/docs/Web/API/Navigator/sendBeacon
  - oneuptime「Make Browser Beacons More Reliable During Navigation」2026-08-11（A・実装者レポ・oneuptime.com は今回DNS遮断＝検索一致で確認）＝「the collector should accept a duplicate batch without storing duplicate metrics／deduplication key: tenant + batchId／never send the same batch with Fetch after Beacon returns true」 https://oneuptime.com/blog/post/2026-08-11-browser-beacons-navigation-reliability/view
  - 現物（A・grep 2026-11-20）：index.html 461-476行（P0 flush＝sendBeacon・visibilitychange+pagehide 二重配線・800ms間引きの土台あり）・app.mjs 385-388行（`bot_excluded.push`＋return＝非冪等）・429/443-445行（`Math.max`＝鍵無し冪等）・399-412/421-424行（先着優先）・193行（タグ既存チェック）。
- **対策案（コードは触らない・提案のみ・採否と優先度はDaiya/メイン領分）**：
  - **(a) 送信側に「1遷移1送信」の見張りフラグ（最小・推奨の第一候補）**＝`flush()` の先頭で「直近送信からNms（例：数百ms）以内なら無送信」の間引き（現物は既に800ms間引きの土台を持つ＝その延長で二重発火の一方を落とす）。※ただし `visibilitychange(hidden)` と `pagehide` は離脱の瞬間に近接するため、フラグは「送った」記録だけで足り、タイマー不要。
  - **(b) 受け口の件数型フィールドに `batch_id` 重複排除（確実だが台帳が要る）**＝SDKが1回の離脱で1つの `batch_id` を払い（二重発火でも同じ `batch_id`）、受け口は `bot_excluded`（および将来の append/件数型）で**同一 `batch_id` の二度目を捨てる**。値型(max/先着)は**鍵不要のまま現状維持**でよい＝鍵は“数える系”にだけ付ける最小適用。
  - **(c) どちらを採っても値型マージ（P1）とは独立**＝値は現状で既に免疫ゆえ改修不要。本件の対策は**件数型の水増しだけ**を対象にすればよい（過剰改修を避ける切り分け）。
- **検証方法（番人/メイン領分・1スタジオ目本番化時・P7/P12境界テスト群で）**：①**同一遷移で `visibilitychange(hidden)`→`pagehide` を順に発火**させ collect が二度叩かれる状況を作り、(i) `active_sec`・box stats が**二重計上されない**（P1免疫の回帰確認）、(ii) **bot UAセッションで `bot_excluded` 件数が2倍にならないか**（唯一の抜けの実証）②対策(a)適用後に離脱データが**落ちない**こと（間引きしすぎて本送信まで消さない）③対策(b)適用時、正常な複数バッチ（異なる中身・P1が守る側）を `batch_id` 違いとして**潰さない**こと（値の巻き戻し防止と両立）。**数字は実測で出す＝ここで作らない。**
- **優先度**：**低〜中**＝値（主役データ）は免疫ゆえ緊急でないが、信頼カウンタの正確さとして中。**(a)は数行**＝実装は軽い。判断はDaiya。
- **位置づけ**：P0（離脱の実装）・P1（値の冪等マージ）が敷いた土台の上で、**「二度来ても値は壊れないが件数だけ膨らむ」という“あと一箇所”**を起源掘り#114（exactly-once断念→冪等受け口）の視点で照らした回。第114回（時計源）に続き**起源掘りが免疫確認で終わらず本物の抜けを射抜いた2回連続**。**新種P番号なし（45〜115継続）・目付第115回巡回からの還流・コード無変更。**

## 追加観点（2026-11-22・目付第117回巡回からの還流）＝ビート3「決断面の移動（LINE内の意思決定UI）」＝LINEの「LIFF SDK版キル（11/24・v2.20.0〜v2.31.0）」を P28（決断面プラットフォームとの計測契約サイレント破断）の**具体トリガー**として台帳化＝“面の消灯”を実需変化と取り違えないための番犬・新種P番号なし（コード無変更）

### 【P28 への追加観点・第117回巡回（2026-11-22）／LIFF SDK版キル（予告された廃止日）＝P28対策③「予告された廃止日を答え合わせトリガー化」の実例＝旧版ピン留めの決断面（LIFF/ミニアプリ）が“開けなくなる”と面別成約が落ちる＝第48回P28家族の「absent-entirely（来ない）」象限の“版キル起因”サブ】新種P番号なし

- **現象（S一次＝LINE公式docs原典を直読／A＝現物grep）**：
  - LINE公式 **LIFF versioning policy 原典**（`raw.githubusercontent.com/line/line-developers-docs-source/main/docs/en/docs/liff/versioning-policy/index.html.md` をWebFetchで**直読成功**＝第112回来DNS遮断だった本体機序をrawミラーで清潔一次化）に、廃止版の挙動が明文：**「A LIFF app that uses the discontinued LIFF SDK cannot be opened.」（廃止されたLIFF SDKを使うLIFFアプリは開けなくなる）**。
  - LINE公式 **release notes 原典**（同rawミラー直読）＝**「A cross-site scripting (XSS) vulnerability was identified in LIFF v2.20.0 - v2.31.0 … we plan to restrict the use of older versions of the LIFF SDK (v2.20.0 - v2.31.0) around November 24, 2026.」**／最新 **v2.32.0（2026-11-09）**・修正 v2.31.1 以降（CVE-2026-112148 DOM-based XSS）。
  - **誰が消灯するかの腑分け（一次）**：versioning policy は **CDNエッジパス（`/edge/2/`＝メジャーのみ指定）＝自動で最新へ上がる**／**CDN固定パス（`/edge/versions/2.31.0/`＝パッチ番号で固定）＝自動更新されず旧版にピン留めのまま（"You can continue to use the specified PATCH version as long as you don't update the LIFF app."）** と明記。＝**11/24で“開けなくなる”のは「脆弱な旧パッチにピン留めしたLIFF面」だけ**。エッジパス運用の面は既に v2.32.0 で無事。
  - **現物の立ち位置（A・grep 2026-11-22）**：Lokuの計測ロジックは **LIFF SDK 非依存**（`@line/liff`/`liff.init`/`liff.getVersion` 参照0件を再確認＝第112回来の born免疫）。主戦場は LINE内ブラウザ（WKWebView）ゆえ版キルは**概ね間接的**。効くのは**店主側がLIFF/ミニアプリで決断面（リッチメニュー予約・ミニアプリ決済等）を作っている場合**に限る。
  - **例えると**：店の予約端末が“2.31.0という古い型番の部品”で固定されている店だけが、11/24の部品製造中止でその端末が動かなくなる。最新機に自動更新している店（エッジパス）は無傷。だが計測台帳から見ると「その店のLINE予約面経由の予約だけ、11/24前後に理由不明で急減」として現れる。

- **P28（既存）との非重複＝別象限の具体トリガー**：
  - **P28（第44回・既存）＝mislabeled-but-present（流れるが誤り）**＝外部の決断面がリンク/URL/API仕様を変え、collectは200のまま source/reach_path の**構成比が黙ってズレる**（既存LIFF例＝**10/07のクエリ「?」処理変更**＝意味がズレるが流れる）。
  - **本件（版キル）＝absent-entirely（来ない）**＝旧版ピン留め面が**丸ごと開かず、その面経由のイベントがそもそも発生しない**＝**第48回「P28家族の absent-entirely 象限（LP来訪不在＝session不在）」の“版キル起因”という未記述サブ**。P28検知器（構成比・unknown率の分布シフト）では見えづらく、**面別到達の“前週比の急落”**として現れる。
  - ＝**新機構ではない**。P28対策③「外部changelogアンカーを台帳に固定＝予告された廃止日を答え合わせトリガー化」＋第48回の absent 象限に、**具体トリガー「LIFF版キル（11/24）」を1件固定するだけ**。45〜117の**新種P番号なし**を維持。

- **対策案（コードは触らない・現象→対策の記述のみ・判断とQAはDaiya/メイン領分）**：
  - **(a) 外部changelogアンカーに「LINE LIFF版キル日（2026-11-24頃・前倒し注記あり）」を登録**し、**予告日を答え合わせトリガー化**（P28対策③の実践）。店主の各決断面が **LIFF面か否か・LIFF面ならCDNパスがエッジか固定（ピン留め版）か**を事前に台帳化しておくと、消灯時の切り分けが速い。
  - **(b) 面別到達の“前週比の急落”が LINE系の面（`line_richmenu`/`line_miniapp` 等）に集中し、かつ外部アンカー（版キル日）と時期が一致**したら、**「実需減」より先に「プラットフォーム版キル＝面の消灯」仮説を当てる**（番犬・提案のみ）。
  - **(c) 将来 collect が LIFF/ミニアプリ面のイベントを受けるなら、既存 source/reach_path と別バケツ（第48回提案 `off_lp`/`platform_native` と同系）で受け、既存の率計算の分母を汚さない**（面の消灯で分母が歪まないように）。
- **検証方法（番人/メイン領分・11/22〜26の実機定点）**：①主戦場 LINE内WKWebブラウザで**旧版ピン留めのLIFF/ミニアプリ面が「開けなくなる（cannot be opened）」挙動**を実機確認②**エッジパス面（v2.32.0）は無事**の回帰③面別台帳で「落ちたのはどの面か」が可視化され、**版キル日と時期一致**で実需減と切り分くか。**数字は実測で出す＝ここで作らない。**
- **優先度**：**中**＝Loku自身はLIFF非依存でborn免疫だが、**店主の面構成の“解釈の敵”**として中（11/24という時限が目前・予告ゆえ先回り可能）。
- **位置づけ**：P28（第44回・決断面との契約破断）＋第48回（absent-entirely象限）が敷いた土台に、**“版キル”という最も強制的な契約変更**を具体トリガーとして固定した回。起源掘り#117（なぜセキュリティ対応は“直す”だけでなく“古い版を殺す”二段構えか＝更新率に委ねられない群れ安全＝床が提供元の安全時計で動く）が、**P28の「予告された廃止日を先回りする」動機に根拠を供給**。**新種P番号なし（45〜117継続）・目付第117回巡回からの還流・コード無変更。**

## 追加観点（2026-12-02・目付第119回巡回からの還流）＝ビート1「計測精度の敵（主戦場Web実行環境の能力差）」＝第52回「Background Sync＝主戦場で使えない天井」を<u>LINE公式一次で裏打ち＋射程拡張</u>＝P0／P19 への追加観点・新種P番号なし（コード無変更）

**前提**：**新種は起こさない＝第52回（P0＋P19追加観点・2026-09-07「オフライン離脱の救済標準＝Background Sync API が Safari/WebKit/iOS で使えない＝主戦場で構造的に持てない天井」）への<u>証拠格上げ＋射程拡張</u>**。テーマは第118回宿題1(b)「公式 `differences-between-liff-browser-and-external-browser` 原典（rawミラー安定パスで直読できる見込み・次回まず当たる）で『LINE内vs外部ブラウザ差』」の直撃消化（＝W-108bの最後のBfacetのクローズ）。**追記前に本ファイル全読＋`grep -niE "service.?worker|background.?sync"` を実施し、第52回（1431-1460行）が Background Sync/Service Worker の「オフライン再送」facet を既にカバー済であることを確認**＝本件は重複でなく「(1)根拠を caniuse（B寄り）→LINE公式提供元のS一次へ格上げ (2)射程を Background Sync だけ→Service Worker 層全体へ拡張」の追加観点。**第44回P28以来の新種なしを継続（45〜119）。コードは触っていない。** 採否・優先度・実装・QAはDaiya／メイン領分。

### 【P0／P19 への追加観点・第119回巡回（2026-12-02）／主戦場（LINE内＝LIFFブラウザ＝WKWebView）は Service Worker を“そもそも持たない”＝第52回の Background Sync 天井の<u>土台ごと不在</u>が LINE自身の公式一次で裏取り＝SWを土台にする計測/配送強化すべてが主戦場で無効】新種P番号なし

- **現象（S一次＝LINE公式が“差”を明文化）**：
  - **(1) LINE公式「LIFFブラウザと外部ブラウザの差」原典（S一次・rawミラー安定パス直読成功）**＝「**The LIFF browser doesn't support some of the web technologies supported by external browsers.**」。名指しの非対応＝**theme-color メタタグ／download属性／ホーム画面に追加(A2HS)／Service Worker**。それ以外のWeb技術は「**WKWebView(Apple) と Android WebView の挙動に従う**」＝素のSafari/Chromeでなく“アプリ内ブラウザ”の能力に縛られる。
  - **(2) ＝第52回「Background Sync が主戦場で使えない」の<u>根（Service Worker層）ごと不在</u>を公式で裏取り**：Background Sync は Service Worker（ページより長生きの常駐係）の上でしか動かない＝**その常駐係が主戦場に最初から居ない**＝「オフラインで落ちた離脱ビーコンを後で自動再送する」業界定石は主戦場で構造的に不可能。第52回は根拠が **caniuse（Background Sync API Safari/iOS未対応・B寄りの横断表）** だったが、今回 **LINE自身（プラットフォーム提供元）の公式ドキュメントが「主戦場そのものの LIFFブラウザが Service Worker 非対応」と明言＝S一次に格上げ**。
  - **(3) WebKit 側の一次痕跡も継続不在**：WebKit `bug 206741`「WKWebView support for Service Workers」は **status NEW（未実装・要望のまま）**／Apple 開発者フォーラムの Apple 回答＝「現状のAPIでは iOS WKWebView で Service Worker を明示サポートする supported な方法は無い・**web browser entitlement** があるアプリは別・**App-Bound Domains** が代替路だが上限あり」（A→traced／bugzilla本体はDNS遮断で検索trace）。
- **現物確認（目付がgrep・過小評価も過剰評価もしない）**：`grep -rniE "serviceworker|service worker|navigator\.serviceworker|theme-color|download=|createShortcut|addToHomeScreen|a2hs|@line/liff|liff\." index.html handoff-demo/app.mjs` ＝**計測核（index.html＝tick()／app.mjs＝collect）に 0件**。`@line/liff` 参照は `dashboard-design/`（b-layer-verify.html・liff-test.html＝検証/設計用）のみで**計測核でない**。＝**Lokuの計測は「LIFFブラウザが持たない機能」に一切依存していない＝born免疫**。現状の離脱送信（同一オリジン `sendBeacon`＋`visibilitychange`/`pagehide` 二段・第104/110）は **Service Worker を必要としない＝薄い主戦場でも素直に動く最小構成**。
- **免疫の境界（第52回からの更新＝射程の拡張）**：第52回は天井を「**オフライン離脱の再送（Background Sync）**」に限定して引いた。今回の公式差分は、天井を **「Service Worker を土台にする計測/配送強化<u>すべて</u>」** へ広げる＝(a)Background Sync によるオフライン再送（第52回）に加え、(b)**SW による fetch 横取り/バッチ送信/再送キュー**、(c)**PWA的な LP のオフラインキャッシュ**、(d)**SW 経由の Push 等**も**主戦場では無効**。＝「素のSafari/Chromeで堅くした計測強化が、客の大半が居るLINE内で黙って無効」という**逆相関の穴**の母集団が Background Sync 以外にも広がる。ただし**Lokuは現状どれにも非依存＝born免疫は不変**（穴は将来SW依存の強化を足した“なら”に限る）。
- **根拠URL（S一次＝LINE公式／A＝Apple/WebKit・確認日2026-12-02）**：
  - LINE公式「The differences between the LIFF browser and external browser」原典（S一次・rawミラー直読成功・Service Worker/A2HS/download/theme-color 非対応・以降WKWebView挙動） https://raw.githubusercontent.com/line/line-developers-docs-source/main/docs/en/docs/liff/differences-between-liff-browser-and-external-browser/index.html.md
  - Apple Developer Forums「ServiceWorker Support in iOS WKWebView」（A→traced・Apple回答＝web browser entitlement／App-Bound Domains 門番） https://developer.apple.com/forums/thread/773539
  - WebKit Bugzilla `bug 206741`「WKWebView support for Service Workers」（B→traced・status NEW・本体DNS遮断ゆえ検索trace） https://bugs.webkit.org/show_bug.cgi?id=206741
  - 第52回の既存根拠（継続）：caniuse「Background Sync API」（Safari/iOS未対応） https://caniuse.com/background-sync ／ MDN「Web Background Synchronization API」 https://developer.mozilla.org/en-US/docs/Web/API/Background_Synchronization_API
  - 現物：loku-tuning-plugin/index.html・handoff-demo/app.mjs（serviceWorker/theme-color/download/@line/liff grep 0件＝2026-12-02確認）／dashboard-design/*.html（@line/liff は検証用HTMLのみ＝計測核外）
- **対策案（新機構でなく第52回種の射程内。実装・採否・優先度はDaiya/メイン領分・コードは触っていない）**：
  - **(a)【最優先・コード変更ほぼ不要】第52回「オフライン欠測の天井注記」に“公式裏取り＋射程拡張”を1行添える**＝「主戦場はService Worker層ごと不在（LINE公式 differences 原典＝S）ゆえ、**SWを土台にする計測/配送強化（Background Sync再送・SWバッチ・PWAオフラインキャッシュ）は主戦場で一律無効**」を完全性/死活メトリクスの注記に明記＝**“素のブラウザで堅くした＝主戦場でも堅い”の誤読を根で断つ**。
  - **(b)【歯止め】将来 Loku/店主LPに計測強化を足す時の設計レビュー観点**＝「**その強化は Service Worker/A2HS/download/theme-color 等“LIFFブラウザが持たない機能”に依存していないか**」を事前チェックリスト化（主戦場で黙って無効＝開発環境の素ブラウザでは再現せず気づけない罠の予防）。現状の同一オリジン＋二段離脱＋単調 tick() は**この罠を踏まない最小構成**であることを設計線として明記。
- **検証方法（負のテスト・番人/メイン領分・P0/P19/P7〜P28境界群と同群）**：①主戦場 LINE内（LIFF）ブラウザで、**店主LPに Service Worker 登録／A2HS／download属性／theme-color 依存の導線が紛れていないか**の実機確認（紛れていれば主戦場で黙って効かない負のテスト）②第52回の既存検証（オフライン離脱欠測が後続オンライン来訪の集計/因果を汚さない・P1マージの部分免疫）はそのまま有効③将来SW依存の再送キュー等を足す“なら”、**主戦場では無効化される前提で“正直な天井”として欠測を見せる**か（数字を作らない）。**数字は実測で出す＝ここで作らない。**
- **優先度**：**中〜低**＝Loku現状はborn免疫で実害ゼロ・早期警報／(a)注記が最優先で最軽量（第52回注記に1行追加）・(b)は設計レビュー観点の文書化。実装・QA・採否はDaiya／メイン領分。**コードは触っていない。**
- **非重複（実装照合の要）**：**新種P番号なし**。第52回（P0＋P19追加観点＝Background Sync オフライン天井）の**機構はそのまま、「根拠を caniuse→LINE公式S一次へ格上げ」＋「射程を Background Sync だけ→Service Worker 層全体へ拡張」の2点だけを足す**。P0〜P29＋P35 を grep＋全読し、「Service Worker 層全体の主戦場不在」が第52回の Background Sync facet の延長であることを確認（第28回獲得「既存機構の正しさ・射程を原理で裏書き＝追加観点」）。直近の還流型＝第114/115/116（自己訂正）・第117（P28追加）・第118（還流なし＝予測的中）に続き、**第119＝既存種(第52回)の証拠格上げ＋射程拡張**＝第44回P28以来**新種なし継続（45〜119）**。
- **⚠️番人（qa-auditor）へ申し送り**：上の検証①＝**店主LPに SW/A2HS/download/theme-color 依存の導線が無いか**の実機確認を境界テストへ。特に「素のSafariでは動くが主戦場LINE内で黙って無効」という**環境差バグは開発環境で再現しない**ゆえ、実機（LINE内WKWebブラウザ）での負のテストが要。
- **⚠️物見（intel-scout）へ申し送り**：業界潮流＝**「計測のための強力なWeb機能（Service Worker/Background Sync等）は“本物のブラウザ”にだけ渡され、アプリ内ブラウザ（主戦場）には意図的に渡されない」**＝主戦場は構造的に“機能の薄い”Web実行環境＝計測は常に最小公倍数の能力集合を下限に設計する、という第52回以来の天井が**プラットフォーム提供元（LINE）自身の公式ドキュメントで裏取りされた**（第104=freeze/resume不在・第68=離脱合図取りこぼし・第52=Background Sync不在と同族）。
- **位置づけ（テーマ＝ビート1「主戦場Web実行環境の能力差」＝第118回宿題1(b)の直行消化＝W-108bクローズ）**：第118回が予告した公式 `differences-between-liff-browser-and-external-browser` 原典を rawミラー安定パス（main branch／`docs/en/docs/liff/<topic>/index.html.md`）で直読に成功＝W-108bの最後のBfacet（LINE内vs外部ブラウザ差）をS化しつつ、その差の正体（Service Worker不在）が第52回天井の土台裏取りだった、という**答え合わせ型の還流**。起源掘り#119（なぜアプリ内ブラウザWKWebViewは素のブラウザより機能を“わざわざ削って”提供するのか＝埋め込みWebの安全・資源・ストア枠のための意図的削減）が、**第52回「なぜBackground Syncが生まれたか＝発明の理由」に対する「なぜ主戦場はそれを持てないか＝削る側の理由」の根拠を供給**。採否/実装/QAはDaiya／メイン領分。

## 追加観点（2026-12-07・目付第121回巡回からの還流）＝ビート3「決断面の移動（GBP の意思決定UI）」＝Google が GBP プロフィールへ“店主の置いていない予約／Book Online ボタン”を認可パートナー由来で<u>opt-out 自動差し込み・自動更新</u>し、一部が壊れて 500 を返す＝P28（決断面の計測契約サイレント破断）への追加観点・新種P番号なし（コード無変更）

**前提**：以下は**新規P番号を起こさない**。既存 **P28（第44回・決断面プラットフォームとの計測契約サイレント破断）** と、その家族である**第48回「absent-entirely 象限」**・**第117回「LIFF 版キル＝absent-entirely の版キル起因トリガー」**、および **P11（決断面 surface）／reach_path 追加観点（第20回=ミニアプリタブ・第23回=AI回答面 ai_answer）** への**追加観点**。追記前に本ファイルを全読し `grep -niE "gbp|google business|予約リンク|reach_path|book online|maps/reserve|認可パートナー|自動表示|absent-entirely|opt-out|500"` を実施＝P11（面ブラインド）・reach_path（到達路）・P28（契約破断）・第48回（absent 象限）・第117回（版キル）は既収録だが、**「店主主体でなくプラットフォーム主体で“面が勝手に注入され・別経路へ逸れ・壊れて消える”(present-but-broken / rerouted)」という facet は未記述**であることを確認。**第44回P28以来の新種なしを継続（45〜120）。コードは触っていない。** 採否・優先度・実装・QAは Daiya／メイン領分。

### 【P28 への追加観点・第121回（2026-12-07）／決断面の第3の破断の形＝「面が勝手に現れて壊れる／別経路へ逸らす（opt-out 自動注入）」＝店主の操作なしにプラットフォームが決断面を出し入れする】新種P番号なし

- **現象（機序＝S→traced＝Google 公式ヘルプ／実害＝B→traced＝2026-11 実務報）**：
  - **(機序・S→traced)** Google ビジネス プロフィール（GBP）のヘルプは「特定サービスへのリンクは、あなたのビジネスと**認可提携した第三者プロバイダ**が提供・更新し、**Google 検索／マップのプロフィールに自動で表示されうる**」と明記。別ヘルプでリンクは「**404／403／500／503 等のエラーコードを返してはならない**」と規定。＝**予約という決断面（客が「ここで予約する」と決めるボタン）を、店主の操作なしにプラットフォーム＋認可パートナーが出し入れできる構造**が公式に裏取り済。
  - **(実害・B→traced・2026-11)** (a) 自動追加が拡大し付いた予約リンクの一部が**壊れて 500 エラー**（Search Engine Roundtable／Optimixed）／(b) サイトの「お問い合わせ（Contact）ページ」を Booking Link 欄に入れただけで**Book Online ボタンが発火**／(c) Facebook Messenger の `m.me` リンクまで自動追加／(d) **opt-in でなく opt-out**（店主が外さない限り付く・Thumbtack 2025 同型）。**実害の数値・展開範囲・日本到達は未取得＝数字は作らない。**
- **現物確認（目付が grep・過小/過剰評価しない）**：`POST /api/attn/booking`（`handoff-demo/app.mjs` 429-435行）は `{friend_id}` のみ受けて `store.bookings.add(d.friend_id)`＝**“どの面で決めたか（surface）／どの経路で来たか（reach_path）”を持たない“決断面ブラインド”**（P11・第20/23回で既特定）。GBP API 連携／自動リンク追従の導線は collect に **0件＝Loku 自身は born 免疫**。危ういのは**店主の“面の解釈”**。
- **P28 家族の中での位置（＝未記述 facet の特定）**：
  - **第44回 P28（既存）＝mislabeled-but-present（流れるが誤る）**＝面はあるが source/reach_path の構成比が黙ってズレる。
  - **第48回／第117回（既存）＝absent-entirely（来ない）**＝旧版ピン留め面が版キルで丸ごと開かず、その面経由イベントがそもそも発生しない。
  - **本件（第121回・新 facet）＝present-but-broken / rerouted（勝手に現れて壊れる／逸らす）**＝**店主が置いていない面が、認可パートナー由来で opt-out 注入され、(i) 別経路（Google `maps/reserve` 等）へ客を逸らして LP 非経由にする、(ii) 壊れて 500 を返し起きたはずの予約を消す**。＝**主体がプラットフォーム側**（従来の2形は「店主の面が外部仕様変更で誤る/消える」＝起点が仕様変更。本件は「店主が触っていない面を外部が能動的に差し込む」＝起点が注入）。
- **根拠URL（確認日 2026-12-07）**：
  - Google Business Profile Help「Manage your local business links」（S→traced・認可パートナー由来リンクの自動表示・`support.google.com` は本日 DNS 遮断で検索trace） https://support.google.com/business/answer/6218037
  - Google Business Profile Help「Add a booking link」（リンクは 404/403/500/503 を返してはならない・S→traced） https://support.google.com/business/answer/13769188
  - Search Engine Roundtable「Google Adding Booking Links To Business Profiles Automatically?」2026-11（B→traced・500 破断/Contact ページで発火） https://www.seroundtable.com/google-business-profiles-adding-booking-links-42477.html
  - Sterling Sky「Google Business Profile Booking Link Issue」（B→traced・本体 DNS 遮断で検索trace） https://www.sterlingsky.ca/google-business-profile-booking-link-issue/
  - 現物：`loku-tuning-plugin/handoff-demo/app.mjs` 429-435行（booking＝面/経路なし）／reach_path 既存観点（第20回 miniapp_tab・第23回 ai_answer）
- **対策案（新機構でなく P28／reach_path 既存種の射程内。実装・採否・優先度は Daiya／メイン領分・コードは触っていない）**：
  - **(a)【番犬】外部 changelog アンカーに「GBP 予約リンク＝opt-out 自動注入・認可パートナー更新・壊れうる(500)」を登録**し、**面別到達（`reach_path=gbp` 等）の前週比急落を「実需減」より先に「プラットフォームの面注入/破断/逸らし」仮説で当てる**（第117回 P28対策③「予告廃止日を答え合わせトリガー化」の“注入版”）。店主の各決断面が **GBP 自動注入面か・その行き先が自店 LP か外部(maps/reserve)か** を事前台帳化しておくと切り分けが速い。
  - **(b)【正直な天井】`reach_path=gbp` 経由で LP 来訪を伴わない予約は推測で埋めず unknown 相当で見せる**（第23/36回 AI 予約天井＝「一度も Loku に触れない構造的天井」の見切りを踏襲）＝自動注入ボタンが外部完結/別経路だと台帳に現れない点を“異常”でなく“測れない天井”と注記。
- **検証方法（負のテスト・番人/メイン領分・P0/P19/P7〜P28 境界群と同群）**：①GBP 自動注入ボタンが**500 を返す/別経路(maps/reserve)へ逸らす**群を作り、**「実需減」と丸めず「面注入/破断」と切り分く**か（負のテスト）②`reach_path=gbp` 経由で LP 非経由の予約が**unknown 相当で正直に**出て、件数率の分母を汚さないか ③既存 booking（面/経路なし）の後方互換。**数字は実測で出す＝ここで作らない。**
- **優先度**：**中**＝Loku 自身は GBP 非依存で born 免疫だが、**店主の“面の解釈の敵”**として中（opt-out ゆえ店主が気づかず・壊れると予約が静かに消える）。実装・QA・採否は Daiya／メイン領分。**コードは触っていない。**
- **非重複（実装照合の要）**：**新種P番号なし**。P28（第44回）＋第48回（absent 象限）＋第117回（版キル・absent トリガー）＋P11／reach_path（第20/23回）を grep＋全読し、本件が**「present-but-broken / rerouted＝プラットフォーム主体の opt-out 面注入」という未記述 facet のみ**の追加であることを確認。直近の還流型＝第117（P28 具体トリガー追加）・第119（第52回の証拠格上げ）に連なる**“具体トリガー台帳化”型**＝第44回P28以来**新種なし継続（45〜121）**。
- **⚠️見廻り（lp-mimawari）へ申し送り**：GBP が**認可第三者プロバイダ由来の予約リンクを opt-out で自動差し込み**＝予約データが**店主の知らない第三者経路**を通りうる＝同意/特商法/景表（誰が予約の受け皿か・個人情報の流れ）の論点。
- **⚠️番人（qa-auditor）へ申し送り**：**GBP 自動注入ボタンが 500 を返す/別経路へ逸らす群**を「実需減」と丸めない負のテスト＝`reach_path=gbp/unknown` の「台帳に現れない/壊れて消える」天井を境界テストへ。
- **⚠️物見（intel-scout）へ申し送り**：**「プラットフォームが事業者プロフィールを opt-out で自動キュレートする」**（GBP 予約リンク注入）と**「遮断名簿が固定→遠隔私的リストへ」**（WebKit 27.3・本巡回下段）は、いずれも**支配レバーが“提供元の手元・不可視”へ移る**同方向の潮流（起源#117 版キルの同族）。
- **位置づけ（テーマ＝ビート3「決断面の移動」＝宿題#1「B3 の新鮮 S/A 主役」の直撃消化）**：直近 B1(117-119=LIFF)・B2(120=Umami) が続いたため**3回ぶりに B3（決断面）へローテーション**（鉄則「同テーマを繰り返さない」）。宿題 W-113a の答え合わせを主役化＝機序は S→traced で本文採用・実害は B→traced で watchlist 隔離。起源掘り#121（なぜ遮断リストは固定名簿→遠隔私的リストへ移るか＝速さと不透明さのトレードオフ・支配レバーが提供元の手元へ）が、**#117「床が提供元の安全時計で動く」と同型で「面/名簿の支配が店主・第三者の見えない所へ移る」潮流**の根拠を供給。採否/実装/QA は Daiya／メイン領分。**新種P番号なし（45〜121継続）・コード無変更。**

## 追加観点（2026-12-09・目付第123回巡回からの還流）＝ビート1「bot混入」＝AIフェッチの再分類＝既出 `ChatGPT-User` は“弾くノイズ”でなく「人起点・需要相関」の中間種／広告LP専用 `OAI-AdsBot`（ノート未収録）を特定＝P2（bot除外）への追加観点・新種P番号なし（コード無変更）

**前提**：以下は**新規P番号を起こさない**。既存 **P2（bot/クローラを collect 受け口で除外＝UA＋挙動）** と、その家族である **line502（自律LLMクローラ GPTBot/ClaudeBot/Perplexity/CCBot は JS 非実行ゆえ loku-attn.js を踏まず born 免疫）・line610（JS 実行エージェンティックブラウザ Comet/Atlas＝住宅IP＋普通UA＋JS実行＝第3層 `suspect_bot` が最後の砦）・line1816/1821（`BOT_UA_RE` は `Perplexity/GPTBot/ChatGPT-User` を現状非該当＝UA自己申告層へ追記候補）・line1996〜2016（非JSボットは自分のJSタグで測れずサーバ/CDNログ層で可視化＝Microsoft Clarity Bot Activity・robots.txt“違反”の可視化）**、および **reach_path=ai_answer 族（第20/23回）** への**追加観点**。追記前に本ファイルを全読し `grep -niE "chatgpt-user|oai-adsbot|perplexity-user|claude-user|人起点|user.?triggered|robots\.txt|born"` を実施＝**(i) `ChatGPT-User` の“命名”と (ii) 非JSボットのサーバーログ可視化・robots.txt“違反”可視化は既収録**だが、**(a) 人起点フェッチを「自律クローラと別クラス＝需要サイン」として読み直す再分類／(b) `OAI-AdsBot`（広告LP点検・2026-04-21公式追加）＝0件／(c) robots.txt“違反(ignore)”でなく“定義上の適用除外(exempt)”という区別、の3点は未記述**であることを確認。**第44回P28以来の新種なしを継続（45〜122）。コードは触っていない。** 採否・優先度・実装・QAは Daiya／メイン領分。

### 【P2 への追加観点・第123回（2026-12-09）／AIフェッチの3分類と「人起点＝需要相関クラス」＝弾くより正しく読む／広告LP専用 `OAI-AdsBot` の特定】新種P番号なし

- **現象（機序＝S→traced＝OpenAI 公式botドキュメント／量＝B＝ベンダーブログ・隔離）**：
  - **(S→traced) AIアクセスの3分類**：(1)**自律クローラ** `GPTBot`（学習）・`OAI-SearchBot`（検索インデックス）＝機械が自分の判断で巡る／(2)**JS実行エージェンティックブラウザ** Comet/Atlas（line610既出）／(3)**人起点フェッチ** `ChatGPT-User`・`Claude-User`・`Perplexity-User`＝**「人が“このページ開いて”とAIに頼んだ瞬間」にAIが1枚だけ取りに行く**。OpenAI公式は `ChatGPT-User` を「**自動的にWebをクロールするためのものではない（is not used for crawling the web in an automatic fashion）・ユーザーがChatGPT等にそのページを開くよう頼んだ時に動く**」と定義。＝(1)と同じく**非JSだが、(2)と同じく“背後に生身の見込み客がいる”中間種**＝**ノイズでなく「今この人が店をAIに訊いた」需要サイン**。
  - **(S→traced) `OAI-AdsBot`（2026-04-21 に公式ドキュメントへ追加・ノート未収録）**：「**ChatGPTに広告として出稿されたLP（landing pages submitted as ads）を点検する**」専用bot＝**Lokuの主戦場“広告→LP→LINE”のLPを広告審査の都合で自動で踏む**新クラス。
  - **(S→traced) robots.txt の扱い**：OpenAIは **2025-12-09 の改訂で `ChatGPT-User` から「robots.txt に従う」文言を削除**＝**「リクエストの主体は人」ゆえ robots.txt の対象外(exempt)**という立場（＝ブラウザが robots.txt を見ないのと同じ構図）。**これは既存 line1996 の Clarity「robots.txt“違反(ignore)”の可視化」とは別facet**（違反者でなく、定義上の適用除外者）。
  - **(B・隔離) 量/シェア**：`ChatGPT-User` が人起点エージェント活動の過半、等の数値はベンダーブログ間で出所バラバラ（72.3% vs 13,100req/日 など非整合）＝**watchlist 隔離・数字は作らない**。日本・美容スタジオLPへの到達実比率は未取得。
- **現物確認（目付が grep・過小/過剰評価しない）**：(1) 計測核は `index.html` の inline `<script>`（本番 同一オリジン loku-attn.js）＝**JS非実行の(1)(3)は `tick()`（342行）も `flush()`→collect（469-476行）も踏まない＝born免疫**（line502の結論が人起点フェッチにも及ぶ）。(2) `BOT_UA_RE`（`handoff-demo/app.mjs` 19行）は `ChatGPT-User` を**現状非該当**（line1816既出）。(3) ＝**Lokuの計測核（collect）は汚れない＝因果/レポートの数字は直接は狂わない**。姿を見せるのは**Webサーバ生ログの `GET index.html` 行だけ**。
- **対策案（新機構でなく P2／サーバーログ節／reach_path 既存種の射程内。実装・採否・優先度は Daiya／メイン領分・コードは触っていない）**：
  - **(a)【分類＝弾くより読む】人起点フェッチ(`ChatGPT-User`/`Claude-User`/`Perplexity-User`)を UA で“自律クローラ”と**別ラベル**にし、「bot_excluded」と一緒くたにせず「ai_fetch_demand（需要サイン候補）」として件数だけ可視化**（黙って消さない現行方針を維持・line1821の“弾くUA追記候補”を“分けて数える”へ一段進める）。これは **reach_path=ai_answer（第23回）の“前兆”＝来訪より先に立つAI経由需要の早期サイン**として物見/ダッシュボードで読める。
  - **(b)【広告LP直撃の隔離】`OAI-AdsBot`（＋将来の各社 ad-review bot）のUAを「広告からの来訪」に混ぜない**＝将来サーバーサイドで広告流入や hit を数える場合、広告審査フェッチを“見込み客の来訪”に加算すると **CVR（予約÷来訪）の分母が水増しされ実力を過小評価**。隔離カウンタ（`ad_review_fetch`）で可視化。
  - **(c)【robots.txt は Loku の除外レバーでない点の明記】**：人起点フェッチは robots.txt で止まらず（exempt）、かつ **Loku は計測する側＝クロールを門前で止める立場にない**ゆえ、守りは **UA分類（上記a/b）＋（将来の）サーバーログ層（line1996 Clarity節）** に置く。robots.txt に依存した“止める”設計を立てない。
- **検証方法（負のテスト・番人/メイン領分・P2/P20/P26 境界群と同群）**：①`User-Agent: ChatGPT-User/1.0`・`OAI-AdsBot`・`Perplexity-User` で index.html を GET しても **collect は 0 件（born免疫の後方互換）**／②将来サーバーサイドで hit/広告流入を数える場合、これらUAが **`ai_fetch_demand`/`ad_review_fetch` 隔離カウンタに入り、来訪・CVR分母に混ざらない**か（負のテスト＝偽来訪注入）／③人起点フェッチを隔離しても**黙って消さず件数が残る**か（現行方針）。**数字は実測で出す＝ここで作らない。**
- **優先度**：**中〜低**＝Lokuは計測核born免疫ゆえ現状の数字は汚れない（低）。ただし**`OAI-AdsBot` が主戦場“広告→LP”を名指しで踏む**点と、将来サーバーサイド計測を足した時の分母汚染リスク、および**需要サインとして読み得る価値**ゆえ中。実装・QA・採否は Daiya／メイン領分。**コードは触っていない。**
- **非重複（実装照合の要）**：**新種P番号なし**。P2＋line502（自律クローラborn免疫）＋line610（エージェンティックブラウザ）＋line1816/1821（`ChatGPT-User` の命名＝弾くUA候補）＋line1996〜2016（非JSボットのサーバーログ/robots.txt違反可視化＝Clarity）＋reach_path=ai_answer（第20/23回）を grep＋全読。**追加は3点のみ＝(a)人起点を“需要サイン”として自律クローラと別ラベル化／(b) `OAI-AdsBot`（ノート0件・広告LP直撃）／(c) robots.txt“違反”でなく“定義上の適用除外”という区別**。既出の命名・サーバーログ節・born免疫結論は重複させない。第44回P28以来**新種なし継続（45〜123）**。
- **⚠️物見（intel-scout）へ申し送り**：AI referral/fetch traffic 研究（ahrefs/Matomo/Contentsquare 2026＝「非JSフェッチはJS解析に不可視・サーバログのみ」）と **`OAI-AdsBot`（広告LP点検・2026-04-21公式追加）** は業界動向の継続鉱脈。**「AI fetch は需要の早期サイン」＝reach_path=ai_answer の前兆**として監視価値。
- **⚠️見廻り（lp-mimawari）へ申し送り**：人起点フェッチ（`ChatGPT-User`等）が robots.txt 対象外＝「主体は人」という立場ゆえ、**同意・規制の名宛人が誰か（AI事業者か・頼んだ人か）／ログにUA/IPをどこまで記録・保存してよいか**の法規制論点があり得る（第22回クラウドIP・line2016 と同系統）。可否は法規制領分。
- **⚠️番人（qa-auditor）へ申し送り**：将来サーバーサイド計測/hit集計を足す場合、`OAI-AdsBot`/`ChatGPT-User` 等のUAを「来訪」から隔離する負のテスト（広告LP点検fetchでCVR分母が膨らまないか）を P2 テスト群へ。
- **位置づけ（テーマ＝ビート1「bot混入」＝宿題#1(a)「ビート1の新鮮S/A主役」の消化）**：直近 B3(121=GBP)・B2(122=流入マージ) が続いたため**ビート1へローテーション**（鉄則「同テーマを繰り返さない」）。離脱送信(P0/P19/line1443)系は飽和ゆえ避け、**bot混入のうち“人起点フェッチ＝需要相関クラス”という未開拓facet**へ。既出の `ChatGPT-User` 命名・サーバーログ節を**重複させず“3点だけ”足す**還流（第117/119/121と同じ“既存家族の未埋め象限1つに絞る”型）。起源掘り#123（なぜ robots.txt は自律クローラに効き人の代理フェッチには定義の隙間で効かないか）が本観点の「止める設計を robots.txt に置かない」根拠を供給。採否/実装/QA は Daiya／メイン領分。**新種P番号なし（45〜123継続）・コード無変更。**

## 追加観点（2026-12-11・目付第124回巡回からの還流）＝ビート2「計測・分析技術」＝Plausible が polling→`ResizeObserver` でスクロール深度計測の“計測スクリプト由来の強制リフロー”を除去＝第95回 P8/P12「`IntersectionObserver` 非採用の設計判断」への証拠格上げ・新種P番号なし（コード無変更）

**前提**：以下は**新規P番号を起こさない**＝第44回P28以来の新種なし継続（45〜124）。既存 **第95回（2026-10-25）P8/P12 追加観点ブロック（本ファイル 2595-2615行＝「`IntersectionObserver` 単体への素朴置換は4ゲートを壊す／乗り換えるなら“IOで幾何・ゲートは据え置き”のハイブリッド／`getBoundingClientRect` 毎tick reflow 軽減の利点は本物」）** への**追加観点＝実装実例による証拠格上げ**。追記前に本ファイルを全読し `grep -niE "resizeobserver|intersectionobserver|getBoundingClientRect|reflow|リフロー|polling|ポーリング"` を実施＝**`ResizeObserver` は本ファイル0件**（＝ツール使い分けの観点は未記述）・**第95回で `IntersectionObserver`/`getBoundingClientRect`/毎tick reflow は既収録**であることを確認。本件の新規性は**「実在の計測ライブラリ（Plausible）が、まさに polling→observer 移行を『計測スクリプト由来の強制リフロー除去』の明文で出荷方針に乗せた＝第95回(b)予測の答え合わせ」＋「道具の使い分け（可視=IntersectionObserver／文書高さ=ResizeObserver）の明示」の2点のみ**。新種の脆弱性ではない（誇張しない）。**コードは触っていない。** 採否・リファクタ判断・優先度・QAは Daiya／メイン領分。

### 【第95回 P8/P12 への追加観点・第124回（2026-12-11）／Plausible の polling→`ResizeObserver` 出荷方針が「計測スクリプト自身の強制リフロー除去」を外部実装で裏書き＝現物 `tick()` 353行 `getBoundingClientRect()` 毎tick reflow の射程を明示】新種P番号なし

- **現象（A・GitHub一次）**：Plausible Analytics の `CHANGELOG.md`「Unreleased › Changed」に逐語で **"Use ResizeObserver instead of polling in tracker for scroll depth. Removes forced reflows caused by the tracker script."**（＝スクロール深度はトラッカーでポーリングをやめ `ResizeObserver` を使う／トラッカースクリプトが起こしていた強制リフローを除去する）。同「Fixed」に **"Fixed issue with all non-interactive events being counted as interactive"**（直帰/エンゲージ算定の整合）。直近リリースは v3.2.0（2026-01-16）＝本件は**まだ出荷前（Unreleased）の方針**。＝**実在の計測ライブラリが「計測スクリプトがページを重くする（強制リフロー）」を自ら問題視し polling→observer へ移す**実装実例。
- **機序（S/A→traced・第95回で裏取り済／MDN・web.dev）**：`getBoundingClientRect()` は、直前にDOM/スタイルが無効化されていれば**レイアウトを同期的に確定（forced synchronous layout＝強制リフロー）させてから**値を返す。これを**一定間隔ループで全要素ぶん読む（ポーリング）**と毎回リフローが走り、低速端末でカクつき（jank）・CPU/電池消費を生む（＝第95回 origins「`IntersectionObserver` 誕生＝スクロール毎 `getBoundingClientRect` reflow を解消」の土台）。
- **現物確認（目付が目視・過小/過剰評価しない）**：現物 `tick()`（`index.html` 342-368行・`TICK=200`ms の自前ループ・289行）は、毎tickで全箱（現物LPは8箱）に対し `var r=b.el.getBoundingClientRect();`（353行）を読み、交差（`coverage>=COVER_GATE`）・中央ゾーン判定に使う＝**Plausible がちょうど消したのと同型の“毎tick強制リフロー源”**。＝**ここは masking（録画）と違い born 免疫ではない**（Loku は録画コードは0件だが、`getBoundingClientRect` 毎tick は現に持つ）。ただし**第95回の結論どおり、この重さは“4ゲート（幾何＋前面＋操作＋低速＋中央）を1tickで表現する”ための意図的トレードオフ**＝素朴な `IntersectionObserver` 全面置換は計測の意味を壊す。
- **対策案（第95回(b)ハイブリッド設計の再掲＋道具使い分けの明示。実装・採否・優先度は Daiya／メイン領分・コードは触っていない）**：
  - **(a)【証拠格上げ】第95回(b)「乗り換えるなら IO は幾何層だけに使い・4ゲートの行動側はアプリ側で維持して AND」**＝この設計図に、**Plausible の実装実例という外部裏付けが付いた**（“観測者への移行で計測スクリプト由来の reflow を消す”は机上論でなく出荷方針）。
  - **(b)【道具の使い分け＝新規の明示点】**：移行する“なら”、**「画面に出たか＝交差」は `IntersectionObserver`**（現物 `tick()` の coverage/中央ゾーンの幾何層）、**「ページ全体の高さが変わったか＝寸法」は `ResizeObserver`**（Plausible がスクロール深度に選んだのはこちら＝深度%は文書総高さに依存し画像/フォント遅延読み込みで伸びる＝“交差”でなく“寸法変化”）。**現物は現状スクロール深度%を測らない（P6の抜け＝`max_scroll_pct` 未保持）ので `ResizeObserver` は不要だが、P6（第18/22回系）を実装する“なら”ツールは tick ループでの `scrollHeight` ポーリングでなく `ResizeObserver`＝文書高さをポーリングせずに拾う**、という道具選択の根拠。
  - **(c)【歯止め再掲】**：`IntersectionObserver` 単体への全面置換は不可（前面/操作/低速/中央ゾーンの行動ゲートが消え engagement が「画面に出た＝読んだ」へ退化＝P12 旧UA放置タブ水増しと同型）。
- **検証方法（負のテスト・番人/メイン領分・P7/P8/P12 境界群と同群）**：①長尺LP＋**CPU 4〜6倍スロットリング（型落ちiOS相当）**で Chrome DevTools Performance を録り、1セッションあたりの「Recalculate Style／Layout（forced reflow）」回数と `tick()` のメインスレッド占有を実測／②同条件で `active_sec`・読了率が“計測ループの重さ”で押し下げられていないか（観測者効果の有無＝計測ループを間引いた版との比較）／③IO/ResizeObserver ハイブリッドへ試作した場合、4ゲート（幾何＋前面＋操作＋低速＋中央）の engagement 値が現行と一致するか（意味を壊さない回帰）。**数字は実測で出す＝ここで作らない。**
- **優先度**：**低**＝現物は健全に動作中で、第95回どおり現行 `tick()` 方式は意図的設計。ただし**主戦場（型落ちiPhone／LINE内WKWebView）での観測者効果＝端末相関バイアスの実在リスク**ゆえ、将来の省電力/軽量化リファクタ時の“歯止め＋道具使い分け”として台帳化。実装・QA・採否は Daiya／メイン領分。**コードは触っていない。**
- **非重複（実装照合の要）**：**新種P番号なし**。第95回 P8/P12 ブロック（2595-2615行）＋origins「`IntersectionObserver` 誕生」＋P6（`max_scroll_pct` の抜け）を grep＋全読。**追加は2点のみ＝(a) Plausible の polling→ResizeObserver 出荷方針による第95回(b)の証拠格上げ／(b) 可視=IntersectionObserver・文書高さ=ResizeObserver の道具使い分けの明示**。第95回の機構説明・ハイブリッド設計・IO非採用根拠は重複させない。第44回P28以来**新種なし継続（45〜124）**。
- **⚠️番人（qa-auditor）へ申し送り**：現物 `tick()`＋`getBoundingClientRect()` 毎tick（8箱×200ms）の**強制リフロー実測の負のテスト**＝低速CPUスロットリング下で DevTools Performance の「Recalculate Style／Layout」回数を測り、観測者効果が `active_sec`/読了率を押し下げないか確認（上記検証方法①②）。
- **⚠️物見（intel-scout）へ申し送り**：OSS計測（Plausible/Umami/PostHog）の**計測スクリプト堅牢化テク**（polling→observer、強制リフロー除去、非対話イベントの整合）は github.com releases/CHANGELOG が健在窓ゆえ裏取り確実な継続鉱脈。
- **位置づけ（テーマ＝ビート2「計測・分析技術」＝宿題#1(a)「B1(123)の次ゆえ B2 の新鮮S/A主役」の消化）**：録画マスキング（118/120/122/123 連続＝飽和）は主役化せず下段どまりにし、**“計測スクリプト堅牢化テク（polling→observer）”という未マップfacet**を主役化。既出の第95回設計判断を**重複させず“2点だけ”足す**還流（第117/119/121/123と同じ“既存家族の未埋め象限に絞る＋証拠格上げ”型）。起源掘り#124（なぜ `ResizeObserver` が `IntersectionObserver` と別に要るか＝「交差」と「寸法変化」の別欠落）が、本観点の「道具の使い分け」の why を供給。採否/実装/QA は Daiya／メイン領分。**新種P番号なし（45〜124継続）・コード無変更。**

## 追加観点（2026-12-12・目付第125回巡回からの還流）＝ビート3「決断面の移動」＝LINE「同意の簡素化」が openid だけだと同意画面＝友だち追加プロンプトごと消える／2026-01-08以降の新チャネルは既定常時ON＝merge が当てにする「LIFF同意画面が出る」前提が新チャネルで崩れうる・新種P番号なし・コード無変更

### 【P11への追加観点・第125回巡回（2026-12-12）／決断面（同意/友だち追加画面）そのものの“出現可否”という前提条件＝merge の obtained_by/method と friend_id 結合は「LIFF同意画面が出る」という外部構成に乗っている】新種P番号なし

**前提**：以下は実装照合表（P0-P3済）・P5〜P35ほか・P9への追加観点（第67回＝複数OAで friend_id がプロバイダ跨ぎに分裂＝アンカーの分裂）・P11（決断面surface＝予約/問い合わせが“どの面”で起きたか）とは**重複しない P11への追加観点**。新種P番号は起こさない（45〜125継続）。テーマ選定＝直近 B2(122,124)・B1(123) ゆえビート3へローテーション／録画マスキング・bot自律クローラは飽和ゆえ回避（宿題#1(a)「B3優先・LIFF友だち追加同意画面が merge/consent 導線に効くかの現物照合」の消化）。**コードは触っていない。**

- **現象**：LINE MINIアプリの**「チャネル同意の簡素化（channel consent simplification）」**は**利用者ID取得権限（`openid` スコープ）だけ**を対象に同意画面を省く機能（S一次・LINE Developers／本体 developers.line.biz はDNS遮断ゆえ検索snippetで逐語traced）。
  - **逐語trace①**：Scope 欄に `openid` だけを指定した状態でこの機能を有効化すると、**認証画面（verification screen）とチャネル同意画面（channel consent screen）が表示されず**、結果として「友だち追加オプション（add friend option）」で友だち追加を促せない（“you can't prompt users to add friends using the add friend option”）。
  - **逐語trace②（回避策）**：LINE公式が “We recommend specifying scopes other than openid in the Scope section and displaying the verification screen.” ＝**`openid` 以外のスコープも1つ要求して認証画面を出すことを推奨**。
  - **逐語trace③（既定ON）**：**2026-01-08以降に作成したチャネルは「チャネル同意の簡素化」がコンソール設定なしで常時有効**（JA docs trace）＝新規チャネルほど誰も選ばずにこの構成に入る。認定プロバイダのチャネルでは友だち追加オプションは既定ON。
  - 併せて **`liff_prompt_bot_id`（LIFF URL/パーマネントリンクに付与し同意画面に出すOAを basic/premium ID で切替・要LIFF v2.32.0）が2026-11-09に再開**（2026-09-15 一時停止から）＝第67回 P9家族の“表示側レバー”。**切替先は許可リストに事前登録が必要＝最大1,000件（既定OA含む・審査なし即時反映）／複数OA利用はチャネルのサービス提供地域=「日本」が要件**（raw原典で確認・S）。`bot_prompt` は normal（同意画面内）/aggressive（同意後の別画面）。※LINE Login OAuth 側の等価は `prompt_bot_id`。
  - **現物確認（目付grep）**：`POST /api/attn/merge`（app.mjs 459-493行）は LINE友だち追加の LIFFコールバックから `anon_id`/`friend_id`/`consented`/`consent_record`（`obtained_by`／`method:'liff_optin'`／467-475行）を受け取り `store.identity.set(anon→{friend_id,consented,...})`（482行）で匿名来訪を実名客に結ぶ。この受け口は**「友だち追加＝同意画面が出て、そこで利用者が友だちになった」ことを前提に `method:'liff_optin'` と記録**する。`consentedFriends`（270-276行）は因果エンジン/実測CVRの分母。
- **P9追加観点・P11本体との非重複（追加観点の要）**：**P9追加観点（第67回）＝実名アンカー friend_id が“プロバイダ跨ぎで割れる”（結合先が分裂）**。**P11本体＝予約/問い合わせが“どの面で起きたか”の surface 軸（booking/journey に面ラベルが無い）**。**本追加観点＝決断面（同意/友だち追加画面）“そのものの出現可否”＝結合イベント（merge）が構成次第で発火しない**＝P11本体が「merge の obtained_by/method は当たり」と据えた点（305行）への**前提条件の1行追加**（＝“その決断面は構成次第で出ない”）。liff_prompt_bot_id は P9家族の“表示側レバー”として明記（新語彙は増やさない）。
- **根拠URL（機構＝S→traced・現物＝目付grep）**：
  - LINE Developers「チャネル同意の簡素化」（openid 限定・画面省略・2026-01-08以降既定ON＝S→traced） https://developers.line.biz/ja/docs/line-mini-app/develop/channel-consent-simplification/
  - LINE Developers「友だち追加オプション」（`liff_prompt_bot_id`・許可リスト最大1,000件/審査なし即時/日本地域要件・`bot_prompt` normal/aggressive・要LIFF v2.32.0＝**公式docsソースのGitHub rawミラーで原典直読=清潔一次S**） https://raw.githubusercontent.com/line/line-developers-docs-source/main/docs/en/docs/line-mini-app/service/add-friend-option/index.html.md （表示用 https://developers.line.biz/ja/docs/line-mini-app/service/add-friend-option/ ）
  - LINE Developers News 2026（LIFF v2.32.0・2026-11-09・表示OA切替の再開／v2.20.0〜v2.31.0 XSS→旧版制限 around 2026-11-24＝S→traced） https://developers.line.biz/ja/news/2026/
  - 現物: loku-tuning-plugin/handoff-demo/app.mjs（merge 459-493行・identity 51行・consent_record 467-482行・consentedFriends 270-276行・tenantOfFriend 152-159行）
- **対策案（コード無変更・設計材料）**：
  1. **Loku LIFF のスコープに `openid` 以外を1つ含めて認証画面を出す（LINE公式回避策・運用の一線）**：2026-01-08以降作成のチャネルで simplification が既定ONでも、`profile` 等を併せて要求すれば認証/同意画面＝友だち追加プロンプトが出る＝merge の発火前提を保てる（スコープ設計＝Daiya／見廻り領分）。または `liff.requestFriendship()`（v2.28.0〜・テンプレ属性 v2.30.0）を代替導線にする（ただし同意由来の記録は `liff_optin` と別物＝記録設計は見廻り領分）。
  2. **`consent_record` の obtained_by/method が実際の画面出現と整合するかの監査観点**：同意画面が出ない構成だと `obtained_by:'店舗のLIFF同意画面'`／`method:'liff_optin'`（467-475行）が実態と食い違う＝「出たことになっている作り話」になりうる。記録の真正性は APPI31条“確認・記録義務”に直結（見廻り申し送り）。
  3. **liff_prompt_bot_id ↔ テナント対応の整合**：1チャネルで複数OA（別スタジオ）を束ねる運用では、`liff_prompt_bot_id` が店舗とずれる/未指定で既定OAに落ちると anon→friend が別テナントOAに結合＝`tenantOfFriend()`（152行）/RLS相当の結合先がずれる（P9家族の“表示側”の実害）。
- **検証方法**：①simplification ON×`openid`のみのチャネルで**友だち追加プロンプトが出ないことを再現**、②その時 `/api/attn/merge` が発火せず `consentedFriends`（因果分母・270-276行）が痩せる**負のテスト**（＝「来訪はあるのにCVR/友だちが増えない」を“客足減”と誤認しない回帰）、③`liff_prompt_bot_id` を別OAへ向けた時に**別テナントへ結合しないテナント越境回帰**（tenantOfFriend 152行）、④`openid` 以外スコープ併用時に認証/同意画面が出て merge が従来どおり発火するか（後方互換）をE2Eで確認（メイン/番人領分・1スタジオ目本番化時・P7〜P35境界テストと同群）。
- **放置すると（店主の数字のどこが狂うか）**：2026-01-08以降作成の新スタジオチャネルで LIFF が `openid` だけを要求していると、(1)**友だち追加プロンプトが出ない→来訪はあるのに友だち化（LINEで追客できる実名客）が増えない**＝`consentedFriends`（実測CVRの分母・因果の母数）が痩せ「来訪多・CVR異常低」と誤表示、(2)原因が「客足」か「同意画面が消えた構成」か**区別できず打ち手を誤る**、(3)複数OA×liff_prompt_bot_id のずれ/未指定で**別テナント台帳に来訪者が紛れ込む**。高単価・比較検討型スタジオほど影響大。
- **見廻り(lp-mimawari)へ**：同意記録の由来（obtained_by/method）が同意画面の出現に依存＝APPI31条の確認・記録義務の論点／`requestFriendship()` 代替導線の同意由来記録。**番人(qa-auditor)へ**：上記検証方法①〜④を境界テストに追加（特に②の負のテストと③のテナント越境回帰）。**物見(intel-scout)へ**：「同意画面を省く」摩擦削減トレンド（LINE simplification／Google Consent Mode／ワンタップ同意）＝決断面設計の業界動向。
- **非重複（実装照合の要）**：**新種P番号なし**。P9追加観点（第67回・1910行）＋P11本体（298-318行）＋merge（459-493行）を grep＋全読。**追加は“決断面そのものの出現可否という前提条件”1点のみ**＝P9（結合先の分裂）・P11（surface ラベル）とは別facet。第44回P28以来**新種なし継続（45〜125）**。**コードは触っていない。採否・優先度・実装・QA は Daiya／メイン領分。**
- **出典**：上記根拠URL群。**起源＝なぜ「同意画面を省く機能（simplification）」が生まれたか＝同意画面は「法的に要る関門」と「転換を削る摩擦」の二律背反の産物で、最軽量の権限（openid）に限って関門を撤去し摩擦ゼロ入場を実現した＝origins.md #125件目**（origins #247「同意モード／cookieless ping＝分母を守る」との対＝片や分母を守り片や摩擦を消す／両刃＝友だち追加という決断面も一緒に消える）。

## 追加観点（2026-12-14・目付第126回巡回からの還流）＝ビート2「計測・分析技術」＝PostHog の計測SDK(posthog-js)が離脱 `sendBeacon` の“戻り値を見て黙って落とさない”を実装出荷＝**P19（第18回の設計図だけの種）の答え合わせ＝証拠格上げ**＋**処方訂正**（keepaliveフォールバックは容量拒否では無駄）＋P0前ガード（本文型）・新種P番号なし（コード無変更）

**前提**：新種は起こさない＝第44回P28以来 **新種なし継続（45〜126）**。追記前に本ファイル全読＝P0〜P19/P35 を grep し、既存 **P19（485-496行＝離脱 sendBeacon の返り値 false を見て fetch keepalive へフォールバック＋ペイロード軽量化）** と **P0裏書き（182-191行＝sendBeacon 主を維持し keepalive へ安易に乗り換えない）** に論点が集約済みと確認。「posthog-js」「1.400.0」「quota rejection」「CORS preflight」「application/json 同一オリジン born免疫」は本ファイル0件＝重複なし。本項は**既存 P19 を外部の実在実装で答え合わせ＝証拠格上げする“書く還流の最軽量型”（第124回Plausible・第86/87と同型）＋処方の訂正**。テーマ＝ビート2（録画マスキング118-123飽和・bot自律クローラ123飽和を避け「計測スクリプトの送信トランスポート内部実装」という別レイヤーへ）。**コードは触っていない。** 採否・実装・QAはDaiya／メイン領分。

### 現象（A一次＝posthog-js CHANGELOG 逐語・証拠格上げ）
- **posthog-js v1.400.0（2026-07-14・PR #4140・A）逐語**：“Handle `sendBeacon` quota rejections instead of silently dropping events. A beacon rejected by the browser (over the page's shared ~64KiB in-flight keepalive quota) is now split in half and re-sent recursively so the batch delivers as far as the quota allows; a rejected payload that cannot be split falls back to a non-keepalive fetch and logs a warning. **Previously the boolean return of `sendBeacon` was ignored and an over-quota unload batch was lost with no signal.**”
  - ＝**第18回で立てた P19（戻り値 false＝キュー溢れ/64KiB超で黙って落ちる→拾い直す）を、業界大手の計測SDKが現実に実装出荷**した＝**P19は“うちの設計図だけの予測”から“外部実装による答え合わせ”へ格上げ**（第124回 Plausible ResizeObserver と同型＝**新発見ではなく証拠格上げ**・誇張しない）。
- **posthog-js v1.431.7（2026-09-14・PR #4937・A）逐語**：“Avoid fetch keepalive quota failures when multiple event requests are in flight.” ＝**同じ“予算の奪い合い”が現実の障害**として継続している裏書き。
- **posthog-js v1.399.4（2026-07-14・PR #4139・A）逐語**（本文型facet）：“Encode uncompressed `sendBeacon` bodies as base64 form data so the beacon keeps a CORS-simple content type. Previously an uncompressed unload beacon was sent as `application/json`, which forces a CORS preflight — a preflight cannot complete while the page unloads, so on cross-origin hosts the browser silently dropped the POST and the final batch of events was lost.” ／ **v1.450.1（2026-11-17・PR #5735）**＝“Send base64 beacon bodies as bare `text/plain` so /i/v0/e/ accepts page-unload events when gzip compression is disabled or unavailable.”
- **鮮度の正直メモ**：これらは 2026-07〜（直近 v1.450.1=2026-11）＝“今月の新作”ではなく、今回の横断探索で初めて拾えた**積み残しの答え合わせ**。鮮度を偽らない。

### 現物との突き合わせ（P19の穴は現存・本文型は同一オリジンで born 免疫）
- 離脱フラッシュ `flush()`（index.html 461-476行）＝`visibilitychange(hidden)`主＋`pagehide`（475-476行）の二段（P0実装済）で `try{ navigator.sendBeacon(FLUSH_ENDPOINT, new Blob([flushPayload()],{type:'application/json'})); }catch(e){}`（473行）。**例外(catch)しか見ておらず戻り値 false を無視**＝PostHog が今回塞いだ「黙って落ちる」穴を**うちはまだ持つ**（P19現存）。ただし `flushPayload()` はサロンLPの箱約10個＝**64KiB上限に遠く発火はまれ**（脆弱性でなく予防接種レベル）。
- 本文は `{type:'application/json'}`（473行）＝**PostHogが危険と判定した型そのもの**。だが `FLUSH_ENDPOINT='/api/attn/collect'`（464行・相対パス＝**同一オリジン**）＝クロスオリジンでないので **preflight 不要＝「黙って落ちる」罠に born 免疫**（同一オリジンPOSTにpreflightは発生しない）。免疫は「collect が同一オリジンである限り」の条件付き。

### 対策案＝P19の処方訂正＋P0前ガード（コードは触らない・採否はDaiya／メイン領分・新種P番号なし）
1. **【P19処方訂正・優先 中】** 既存 P19（492行）の「false 時は `fetch(keepalive:true)` へフォールバック」は**容量拒否では同一の ~64KiB 予算を共有するため無駄**（ノート493行が既に気づいていた点を PostHog 実装が裏書き）。正しい処方は **(a)バッチ/ペイロードを分割して入る分だけ届ける (b)割れない時だけ非keepalive の素 `fetch`＋警告ログ (c)そもそも `flushPayload()` を軽量に保ち 64KiB を踏まない**。＝**P0裏書き（keepalive へ安易に乗り換えない）とも整合**＝keepalive は“予算の別枠”でなく“同じ予算”ゆえ逃げ場にならない。
2. **【P0前ガード・優先 低（同一オリジン維持なら不要）】** 将来 collect を**計測専用サブドメイン/CDN（別オリジン）へ移す**なら、離脱ビーコン本文を `application/json` から **CORS-simple な型（`text/plain`／base64 form-data）**へ替える（posthog-js v1.399.4/v1.450.1 の裏書き）。同一オリジンを保つ限り現行どおりで可（現行設計の裏書き）。
3. **【同居の相互汚染ガード・優先 低】** ~64KiB 予算は**ページ共有**（起源#126）＝1ページに他社計測タグを同居させると離脱バッチが予算を奪い合い先着勝ち／後発が黙って落ちる（WHATWG Fetch #1816）。Lokuは**自前 inline script 1本・サードパーティ計測タグ非同居**ゆえ born 免疫（第95回「非同居」設計の離脱送信版）＝**「他社タグを同じページの離脱送信に足さない」運用規律**を明文化。

### 検証方法（番人/メイン領分）
- ①`flushPayload()` を意図的に 64KiB 超へ膨らませた時／送信中ビーコンのキュー満杯時に `sendBeacon` が false を返す再現、②戻り値チェック導入時のフォールバックが **keepalive ではなく「分割/非keepalive」**で欠測しないか、③フォールバック二重着信でも単調増加マージ(P1)で active_sec/box_stats が巻き戻らないか、④LINE内WKWebView/モバイルSafari で離脱二段(P0)と二重に走っても冪等か。⑤（前ガード）collect を別オリジン化した仮定で `application/json` 本文が preflight 不成立で離脱バッチを落とさないかの負のテスト。第124回持ち越し＝`getBoundingClientRect()` 毎tick の reflow 実測（CPUスロットリング下 DevTools Performance）も本番化時に。

### 根拠URL（A＝実装者一次／S＝仕様）
- posthog-js browser CHANGELOG（A一次・逐語DL）: https://raw.githubusercontent.com/PostHog/posthog-js/main/packages/browser/CHANGELOG.md （v1.400.0=PR #4140／v1.431.7=PR #4937／v1.399.4=PR #4139／v1.450.1=PR #5735）
- PR #4140: https://github.com/PostHog/posthog-js/pull/4140 ／ PR #4139: https://github.com/PostHog/posthog-js/pull/4139
- Huli「The 64KiB Limitation of navigator.sendBeacon」（A・Chromium/WebKitソース解析・既出・489行）: https://blog.huli.tw/2025/01/06/en/navigator-sendbeacon-64kib-and-source-code/
- WHATWG Fetch #1816（keepalive 予算のページ共有と第三者競合の議論・S）: https://github.com/whatwg/fetch/issues/1816 ／ Mozilla bug 1871378（keepalive 本文64KB制限・S）: https://bugzilla.mozilla.org/show_bug.cgi?id=1871378
- MDN `Navigator.sendBeacon`（S・既出）: https://developer.mozilla.org/en-US/docs/Web/API/Navigator/sendBeacon
- 既出参照：P19（485-496行）／P0裏書き（182-191行）／origins #110（application/json→preflight・既掘り）／origins.md #126件目（なぜ sendBeacon と fetch keepalive は同じ ~64KiB 予算を束ねて共有するか）
- 確認日 2026-12-14（目付第126回巡回）

### 優先度
**P19処方訂正＝中**（現状 box 約10個で発火はまれだが「黙って落ちる」は欠測した事実すらログに残らない型＝box増/フィールド増で将来顕在化＝データ破損の予防接種。処方は「分割/非keepalive」が正）。**P0前ガード＝低**（同一オリジン維持なら不要）。**同居汚染ガード＝低**（非同居設計で born 免疫・運用規律の明文化）。**新種P番号なし（45〜126継続）＝既存 P19/P0 への追加観点1本（証拠格上げ＋処方訂正）**。判断はDaiya。

---

## 追加の種（2026-12-17・目付第127回巡回からの還流）

**前提**：以下は実装照合表（P0-P3済）・P5〜P35・および既存の全追加観点とは**重複しない**が、**新種P番号は起こさない＝P19（離脱時 `sendBeacon` 堅牢化）/ P0（離脱二段flush）への追加観点「順序づけ(ordering)」facet ＋ P11（決断面surface）/ P2（人起点AIフェッチの需要サイン別ラベル・第123回）への追加観点「AI流入面」**。テーマ＝定点観測 W-126a（posthog-js 離脱送信堅牢化の後続版）の答え合わせ＋ビート3ローテ試行（広告ブロッカー＝既掘り決着済み・Instagram＝井戸枯れゆえ主役化せず）。**コードは触っていない。**

### 【P19／P0 追加観点・新種P番号なし】離脱時に複数ペイロードを積むなら「因果コアを先に送る」順序を固定する＝予算逼迫下の唯一のレバーは submit 順（posthog-js #6210 の答え合わせ）

- **現象（答え合わせ＝W-126aの後続・A一次逐語）**：posthog-js **v1.463.0（2026-12-16・PR #6210）**が **"Send queued analytics events before replay batches on page unload, including when ingestion URLs are rewritten."** を出荷。意味＝第126回で確定した「`sendBeacon`／`fetch(keepalive)` は1ページで同じ ~64KiB の離脱時送信予算を束ねて共有」の**続き**＝**重くてかさばる録画(session replay)を先に送ると予算を食い尽くし、肝心の小さな分析イベント（滞在・視線・CV）が落ちる**→だから**「分析イベントを録画バッチより先に積む」順序づけ**で守る。
  - 例えると：閉店間際のポストが1つで預かれる総量に上限があり、**分厚いアルバム（録画）を先に突っ込むと一番大事な報告ハガキ（分析）が入らず床に落ちる**→「ハガキを先に、アルバムは後」で投函する。
- **第126回からの位置づけ（誇張しない）**：第126回は「false を見て拾い直す／予算は共有」まで（＝**量**の話＝証拠格上げ＋処方訂正）。今回 #6210 は「同じ逼迫予算を**どの順で**使うか」＝**順序づけ(ordering)の未マップfacet**。「分割 or 非keepalive（第126回の訂正処方）」＋「重要ペイロードを先に送る（今回）」の**2段で“予算逼迫下の守り”が揃った**。新発見ではなく W-126a 定点の答え合わせ。
- **現物との突き合わせ（目付が目視）**：現物 `flush()`（index.html 461-476行）が離脱時に送るのは**単一の小さなJSON1本だけ**（`anon_id`＋箱ごとの active_view/engagement/revisits＝465-468行）で、**録画(rrweb/session replay)は非同梱**（grep 0件）。＝**「録画がかさばって分析イベントを押し出す」事故は構造的に起きない＝born免疫**。PostHog が #6210 で守った障害を、Lokuは**“そもそも重い同居荷物を積まない”設計**で最初から回避。
- **他種との非重複（実装照合の要）**：**P19＝戻り値 false を見て拾い直す（量＝第126回の分割/非keepalive処方）**／**P0＝離脱を visibilitychange+pagehide の二段で送る（どのイベントで送るか）**とは別レイヤー。本追加観点＝**「複数ペイロードを同居させる場合の送る“順番”」**＝P19/P0 家族の順序づけfacet。
- **対策案＝“維持すべき現行設計”のガード（コード無変更・採否はDaiya/メイン領分・新種P番号なし）**：
  - **(a) 単一JSON1本の離脱フラッシュを維持する**：現状 flush は因果コア1本のみ＝予算に余裕があり born 免疫。**ノーアクションでよい＝予防の明文化**。
  - **(b) 将来 flush に複数ペイロード型（録画断片・大量イベント・base64画像等）を足すなら、因果コア（`active_sec`・箱ごと読了）を録画や大物より“先に”submit する順序を固定する**。優先度(priority)はブラウザが付けてくれない（origins #127）＝**submit 順が唯一のレバー**。
  - **(c) 条件付きborn免疫の境界を明記（第126回teaching(c)）**：この免疫は**「離脱フラッシュに重い同居荷物を積まない間だけ」**。崩れたら #6210 の順序づけが効いてくる。
- **検証方法（番人/メイン領分・P0/P19境界テスト群で）**：①flush に複数ペイロードを足した仮定で、64KiB到達時に**因果コアが録画/大物より先に届くか**（順序の固定）②静かに落ちた時に**欠測の事実がログに残るか**（#6210 以前は no signal で落ちていた型）③フォールバック二重着信でも単調増加マージ(P1)で巻き戻らないか。
- **根拠URL（A一次）**：posthog-js browser CHANGELOG（raw・逐語DL）https://raw.githubusercontent.com/PostHog/posthog-js/main/packages/browser/CHANGELOG.md （v1.463.0=PR #6210／2026-12-16）／PR #6210 https://github.com/PostHog/posthog-js/pull/6210 ／既出参照：P19（485-496行）・P0裏書き（182-191行）・origins.md #126件目（予算の束ね）・#127件目（なぜ優先度が無く submit 順が唯一のレバーか）／現物：index.html flush 461-476行・rrweb grep 0件／確認日 2026-12-17。
- **優先度**：**低**（現状は単一JSON1本で born 免疫＝ノーアクション＝予防の明文化）。**新種P番号なし＝P19/P0 への追加観点「順序づけ」1本（45〜127継続）。コードは触っていない。採否・優先度・実装・QAはDaiya／メイン領分。**

### 【P11／P2 追加観点・新種P番号なし】「AIアシスタント起点」を流入ラベルの一区分として予約する（Plausible が GA4 に続き第2ベンダで「AI Assistants」チャネルを実装＝第123回の証拠格上げ）

- **現象（A一次逐語・第2ベンダ確証）**：OSS計測 **Plausible** が最新 CHANGELOG（Unreleased・raw一次）に **"New \"AI Assistants\" acquisition channel + improved recognized sources database"** を追加＝ChatGPT/Claude/Perplexity/Gemini/Copilot 経由の来訪を**一級の流入チャネル**として束ね、organic search/social 等と横並び比較。GA4 の「AI Assistant」既定チャネル（2026-05-13・既掘り）に続く**第2ベンダ**。
- **第123回との接続（証拠格上げ・新発見でない）**：第123回で「人起点AIフェッチ（ChatGPT-User/Perplexity-User）＝“今この人が店をAIに訊いた”需要サイン（弾くより正しく分類して読む）」と結論。今回は**その需要を“流入の一級チャネル”として束ねる器**を GA4 に続き Plausible（OSS一次A）も実装＝**AI経由来訪の一級計測が業界標準化**の節目。
- **現物との突き合わせ**：Lokuの流入ラベルの唯一の出口 `sourceLabel()`（app.mjs 244-247行＝`sess.utm?.source || sess.entry_source`）。AI経由来訪は `entry_source` 空／direct／リファラのみに落ちやすい。
- **対策案＝設計の余地の記録（コード無変更・採否はDaiya/メイン領分・新種P番号なし）**：
  - **(a)** `sourceLabel()`／entry 層に「AIアシスタント起点」の粗いラベル区分（例：`ai-assistant`）を**予約する余地**を記録＝決断/流入の起点面が検索→AIへ移っても「どの面から来た実名客か」を取りこぼさない（P11決断面surface／P2人起点需要サインへの追加観点）。
  - **(b) リファラ消失の注意**：モバイルのAIアプリは `referer` を落とすものが多く**AI経由来訪は構造的に過少計上されやすい**（Matomo等が明記）＝「AIチャネルの数字が小さい＝影響が小さい」と早合点しない。
- **検証方法（番人/メイン領分）**：本番で「`entry_source` 空／direct が不自然に厚い」偏りが出たら**AI経由の過少計上**を疑う切り分け（実数・精度は本番Loku実データ待ち＝数字は作らない）。
- **根拠URL（A一次／補強）**：Plausible CHANGELOG（raw・逐語DL）https://raw.githubusercontent.com/plausible/analytics/master/CHANGELOG.md （Unreleased「AI Assistants acquisition channel」）／Plausible「track AI traffic」 https://plausible.io/track-ai-traffic ／Matomo「AI chatbot traffic guide 2026」（リファラ消失・B→traced） https://matomo.org/blog/2026/07/ai-chatbot-traffic-guide-for-web-analytics-in-2026/ ／既出参照：第123回 P2追加観点（人起点AIフェッチ）／現物 app.mjs 244-247行／確認日 2026-12-17。
- **優先度**：**低**（Plausible分は Unreleased＝未リリース＝業界が器を作り始めた段階。Lokuに今すぐ必須の実装ではない＝流入ラベルの拡張余地の記録）。**新種P番号なし＝P11/P2 への追加観点1本（45〜127継続）。コードは触っていない。採否・優先度・実装・QAはDaiya／メイン領分。**


## 追加観点（2026-12-18・目付第128回巡回からの還流）＝ビート2「計測スクリプトの送信トランスポート内部実装」＝OSS計測 Umami の計測スクリプトが離脱送信に `sendBeacon` を使わず `fetch(keepalive:true)` を“主送信”に据えている＝**P19（第18回の設計図だけの種／離脱 sendBeacon 堅牢化）の第2の実在実装による証拠格上げ**＋クライアント側「送ってから遷移する」順序づけ（Umami holdNavigation）・新種P番号なし（コード無変更）

**前提**：新種は起こさない＝第44回P28以来 **新種なし継続（45〜128）**。追記前に本ファイル全読＝P0〜P29＋P35、および既存の全追加観点（#110 preflight／#126 posthog-js #4140 返り値・分割処方／#127 posthog-js #6210 順序づけ）を grep し、既存 **P19（485-496行＝離脱 sendBeacon の返り値 false→fetch keepalive フォールバック＋ペイロード軽量化）** / **#126（3257-3290＝posthog-js v1.400.0 の答え合わせ＝証拠格上げ＋処方訂正）** / **#127（3294-3311＝posthog-js #6210 の“送る順”）** に論点が集約済みと確認。「Umami」「fetch(keepalive) を主送信」「カスタムヘッダ不可」「応答本文を読む」「holdNavigation」は本ファイル0件＝重複なし。本項は**既存 P19 を“第2の外部実在実装（Umami）”で答え合わせする証拠格上げ（第124回Plausible・第126回posthogと同型＝書く還流の最軽量型）＋「そもそもどの送信手段を選ぶか」という未マップ facet の明文化**。テーマ＝ビート2（録画マスキング118-123飽和・bot自律クローラ123飽和・離脱送信の“機序再発見”飽和を避け「計測スクリプトの送信トランスポート内部実装の別OSS」という別レイヤーへ＝宿題1(a)=第124/126鉱脈の続き）。**コードは触っていない。** 採否・実装・QAはDaiya／メイン領分。

### 現象（答え合わせ＝A一次・raw ソース直読）
- **Umami tracker `src/tracker/index.ts`（最新 v3.5.1・トラッカーは v3.3.0 で TypeScript 化）**＝送信関数 `send()` は `const res = await fetch(endpoint, { keepalive:true, method:'POST', body: JSON.stringify({type,payload}), headers:{ 'Content-Type':'application/json', 'x-umami-website-id':…, 'x-umami-hostname':…, 'x-umami-cache':… }, credentials })`（509-521行）＝**全送信が `fetch(keepalive)` 一本で `sendBeacon` を一度も使っていない**。送信後 `const data = await res.json(); if(data){ disabled=!!data.disabled; cache=data.cache; }`（524-528行）＝**サーバの応答本文で次挙動（停止/キャッシュ）を変える**。
- **sendBeacon を外す構造的理由が2つソースから読める**：(1)**カスタムヘッダ**（`x-umami-website-id`/`x-umami-hostname`/`x-umami-cache`）を付けている＝`sendBeacon` は本文の Content-Type しか指定できず**任意リクエストヘッダを貼れない**（MDN・S）。(2)**応答本文を読む**（`disabled`/`cache` フラグ）＝`sendBeacon` は**同期の真偽値しか返さず応答が戻らない**。＝「ヘッダが要る or 応答が要る」SDKは離脱送信から sendBeacon を構造的に外さざるを得ない。
- **クライアント側の順序づけ（holdNavigation・460-473行）**：同一タブのリンククリックは `e.preventDefault()` →`setTimeout(() => location.href = href)` で「`send()` の keepalive fetch を先に走らせてから遷移」（コメント `// setTimeout lets send() start its keepalive fetch first.`）＝第127回 posthog #6210 の“ペイロードの送る順”の**クライアント起点版（送ってから移動する）**。
- **誇張しない線引き**：posthog（第126回）は sendBeacon を**残す**（割れたら分割→最後に非keepalive fetch）、Umami は sendBeacon を**外す**（最初から fetch keepalive）＝**両社でやり方は割れる**。共通点は「`sendBeacon` の**見えない真偽値**に頼らず送信の成否を見える化する」志向。＝**新発見でなく W-126a 鉱脈の第2ベンダ裏書き（証拠格上げ）**。

### 現物との突き合わせ（P19の“撃ちっ放し”は現存・ただし現物要件では born 免疫）
- 離脱フラッシュ `flush()`（index.html 461-476行）＝`try{ navigator.sendBeacon(FLUSH_ENDPOINT, new Blob([flushPayload()],{type:'application/json'})); }catch(e){}`（473行）＝**例外(catch)しか見ず、戻り値も応答も見ない“撃ちっ放し”**（P19現存＝第126回で確認済）。
- Umami が sendBeacon を外した2理由は現物に**今は当てはまらない**＝(1)現物の離脱ビーコンは**カスタムヘッダ不要**（同一オリジン `/api/attn/collect` へ application/json 1本）(2)**応答不要**（サーバからの停止/サンプリング指示を受け取らない一方向送信）＝**sendBeacon で十分（born 免疫）**。P19 の処方の“向き”として外部実装の実例が2つ揃った（posthog=分割／Umami=fetch切替）。

### 対策案＝P19/P0 への追加観点（コードは触らない・採否はDaiya／メイン領分・新種P番号なし）
1. **【条件付き born 免疫の境界を明記・優先 低】** 現物が sendBeacon で十分なのは**「離脱ビーコンにヘッダを付けない／サーバ応答を読まない間だけ」**。崩れる瞬間＝(a)**テナント識別やトークンをヘッダで渡す**要件(b)**サーバ側サンプリング/停止フラグをクライアントへ返す**要件。そのどちらかが出たら `sendBeacon` は構造的に不可能＝`fetch(keepalive:true)` へ移すしかない（Umami が実例）。
2. **【移行時のガード・優先 低〜中】** keepalive fetch へ移す“なら”、**戻り値/応答を無視する“撃ちっ放し”に戻さない**＝`await fetch` の成否/HTTPステータスを見て、落ちた事実を次バッチにピギーバックで1カウント運ぶ（P22 死活監視と同群）。かつ keepalive は sendBeacon と**同じ ~64KiB 予算を共有**（#126）ゆえ「fetch に替えたから予算が別枠」は誤り＝軽量維持は不変。
3. **【複数ペイロード同居時の順序＝#127 のクライアント版】** 将来 flush で複数回 send する設計になったら、Umami の holdNavigation（送ってから遷移）同様に**因果コアの送信ディスパッチを遷移/他送信より先に**固定する。

### 検証方法（負のテスト・番人/メイン領分・P0/P19/P7〜P28 境界群と同群）
- ①flush にヘッダ付与 or 応答読みを要した仮定で、`sendBeacon` では実現不可→`fetch(keepalive)` へ移す負のテスト（移行後も戻り値/応答を見ない“撃ちっ放し”に戻らないか）。②keepalive へ替えても ~64KiB 予算が別枠にならないことの再確認（軽量維持）。③同一タブ遷移で「送信ディスパッチ→遷移」の順序が保たれ離脱直前データが落ちないか。④フォールバック/二重着信でも単調増加マージ(P1)で active_sec/box_stats が巻き戻らないか。**数字は実測で出す＝ここで作らない。**

### 根拠URL（A一次）
- Umami tracker 原典ソース（raw・直読）：https://raw.githubusercontent.com/umami-software/umami/master/src/tracker/index.ts （send() 509-530行・holdNavigation 460-473行・lifecycle visibilitychange+pagehide 752-765行）／版=package.json v3.5.1（https://raw.githubusercontent.com/umami-software/umami/master/package.json ）
- 機構（sendBeacon は任意リクエストヘッダ不可・同期真偽値のみで応答なし）＝MDN `Navigator.sendBeacon`（S）
- 既出参照：P19（485-496行）／#110（application/json→preflight）／#126（posthog-js #4140＝返り値・分割処方）／#127（posthog-js #6210＝順序づけ）／origins.md #5（sendBeacon 誕生）・#86（fetchLater）・#126（~64KiB 予算の束ね）・#127（優先度なし=submit順）・#128（なぜ fetch keepalive は sendBeacon と別に要るか＝本巡回で追記）／現物：index.html flush 461-476行・rrweb grep 0件
- 確認日 2026-12-18（目付第128回巡回）

### 優先度まとめ
**条件付き免疫の境界明記＝低**（現状はヘッダ/応答不要の同一オリジン小JSON1本で born 免疫＝ノーアクション＝予防の明文化）。**移行時ガード＝低〜中**（将来ヘッダ/応答要件が出た時のみ顕在化）。**新種P番号なし＝P19/P0 への追加観点「送信手段の選択＝fetch(keepalive) を据える第2実在実装＋holdNavigation 順序」1本（45〜128継続）。コードは触っていない。採否・優先度・実装・QAはDaiya／メイン領分。**

---

## 追加観点（2026-12-19・目付第129回巡回からの還流）＝ビート3「決断面の移動（LINEミニアプリのガバナンス）」＝認証済みミニアプリの“審査ゲートの非対称”＝帰属面（連携OA/スコープ/友だち追加/同意簡素化）は再審査ゲートで守られるが、計測スクリプトが載るエンドポイントURLだけは審査を待たず即時差し替え可＝P28（決断面プラットフォームとの計測契約サイレント破断）の未マップfacet・新種P番号なし（コード無変更）

**前提**：以下は実装照合表（P0-P3済）・P5・P6・P7・P8・P9・P10・P11（決断面surface）・P12・P13・P14・…・P28（決断面プラットフォームとの計測契約サイレント破断・第44原種／第51 GBPカルーセル／第117 LIFF版キル／第121 opt-out自動注入）とは**重複しない**。新種P番号は起こさない＝**P28 への追加観点1本**（“外部契約の変更しやすさ＝ガバナンスの濃淡”という監視メタ層の新facet）。**コードは触っていない。** 採否・実装・QA・優先度はDaiya／メイン領分。追記前に本ファイル全読＋P28系（第44/51/117/121）をgrepし、既存の“具体例”とも検知器とも別facetであることを確認。

### 【P28 への追加観点・第129回巡回（2026-12-19）／認証済みミニアプリの審査ゲートの非対称＝帰属面は再審査で守られ変更が“審査submission”として露出するが、エンドポイントURL（計測面）だけは無ゲートで即時差し替え可＝「計測面サイレント差し替え」リスク】新種P番号なし

- **現象（S一次＝LINE公式docs原典 raw 直読）**：LINE「認証済みMINI App 更新時の再審査（update-service）」の**再審査必要項目一覧**に、Lokuの帰属（friend_id）を左右する設定がまとまって入る＝**連携LINE公式アカウント（Linked LINE Official Account）／スコープ（Scopes）／友だち追加オプション（Add friend option）／同意簡素化（Channel consent simplification）**（ほかチャネル名・アイコン・プライバシーポリシーURL 等）。
  - **逐語trace①（即時反映）**：同じ表の**エンドポイントURL（Endpoint URL for Published）**には注記(*2)＝“When you update the endpoint URL for Published, the updated URL takes effect **immediately**, regardless of the review status.”＝**公開ページURLは審査状態に関係なく即時切替**。
  - **逐語trace②（一時差し替えは再審査不要）**：別節“A re-review isn't required if you temporarily change the endpoint URL ... for a legitimate reason, such as system maintenance or a service outage, and then revert.”＝**メンテ目的の一時差し替え→復帰は再審査すら不要**。
  - **逐語trace③（同意簡素化の地域/作成日限定）**：同意簡素化(*1)は“can be updated only for LINE MINI App channels in Japan that were created before January 8, 2026.”＝**日本・2026-01-08以前作成チャネル限定**（第125facetを再審査ルール側から再確認＝主戦場＝日本に直結）。
  - **非対称の核**：「審査済み（verified）」が凍結するのは**“身元・導線メタデータ”**であって**“お客が実際に開くページの中身（エンドポイント本体）”ではない**。帰属面（friend_idを生む同意/友だち追加/連携OA/スコープ）＝**審査ゲートあり＝黙って変わらない＝警告窓あり**。計測面（loku-attn.js が走り `/api/attn/collect` が飛ぶエンドポイント本体）＝**審査ゲートなし＝黙って差し替え可＝警告窓なし**。

- **現物との突き合わせ（目付がgrep・過剰批判しない）**：
  - (1) 因果/実測CVRの分母 `consentedFriends`（app.mjs 270-276行＝`id.consented` ゲートで束ねる）と、その土台 `merge`／`obtained_by`／`method:'liff_optin'`（334-335行）は、すべて**「ミニアプリの同意/友だち追加の面がどう構成されているか」という外部設定に乗っている**。今回の確定＝**その帰属面の変更は再審査を通る＝“黙っては”動かない**＝Lokuにとってむしろ堅い（第125で心配した同意簡素化/スコープ変更が“審査submission”として露出）。
  - (2) 一方、計測スクリプトが載る**エンドポイントURLは無ゲートで即時差し替え可**＝「計測が落ちる」入口はここ。現物の離脱flush（index.html 461-476行）も、そのエンドポイントで走る前提＝**ページ本体が差し替わって loku-attn.js を載せ忘れれば、collect 以前に“計測核そのもの”が消える**。
  - (3) ＝**P28の既存象限（値はクリーン・拒否ゼロのまま構成比が黙ってズレる）とは別の、より素朴な破断**＝“計測スクリプトごと面から消える”（ただし collect 200 すら出ない＝P22死活の隣接だが、トリガーが「外部プラットフォームの無ゲートな面差し替え」である点でP28の監視メタ層に属する）。

- **対策案＝P28 への追加観点（コードは触らない・採否はDaiya／メイン領分・新種P番号なし）**：
  - **(a)【外部アンカー台帳に“再審査submission”を足す（P28③の実装）】** 帰属面（連携OA/スコープ/友だち追加/同意簡素化）の変更は**再審査という“予告される変更イベント”**として露出する＝P28③「予告された廃止日を答え合わせトリガー化」と同型で、**店主/導線側が再審査に出した事実を計測契約の外部アンカーとして台帳登録**し、その前後で friend_id 帰属の構成比シフトを監視できる（黙って変わらないぶん先回りできる）。
  - **(b)【計測面サイレント差し替えの番犬＝ドロップ・トゥ・ゼロの切り分け注記】** 計測シグナルの**急なゼロ落ち**を“実需減（客が減った）”と結論する前に、**「エンドポイントURL差し替え／メンテ一時差し替えで loku-attn.js が落ちた・別ページを指した」可能性を先に切り分ける**完全性/死活注記（P22の隣）。帰属面と違い審査の警告窓が無いぶん“黙って”起きる＝第51/第48の「面の消灯を実需変化と取り違えない」番犬の“計測スクリプト消灯”版。
  - **(c)【正直な天井】** 認証済み＝測る面も固定、という思い込みを捨て、**帰属面（審査ゲートあり）と計測面（審査ゲートなし）を別物として監視**することを完全性メトリクスに明記（数字は作らない・存在の可視化のみ）。

- **検証方法（負のテスト・番人/メイン領分・P22/P28境界群と同群）**：①エンドポイントURLを loku-attn.js 無しのページへ差し替えた仮定で、**計測ゼロ落ちが“実需減”と誤表示されず“計測面消灯”として切り分けられるか**（死活/完全性の負のテスト）。②帰属面（連携OA/スコープ）変更＝再審査submission を外部アンカー台帳に登録し、前後の friend_id 帰属構成比シフトを拾えるか。③同意簡素化の日本/2026-01-08作成日限定が1スタジオ目の実チャネルに該当するかの確認（メイン領分）。**数字は実測で出す＝ここで作らない。**

- **根拠URL（S一次＝LINE公式docs原典 raw 直読／確認日 2026-12-19）**：
  - update-service（再審査一覧表・エンドポイントURL即時反映*2・一時差し替えは再審査不要・同意簡素化*1は日本/2026-01-08以前限定）：https://raw.githubusercontent.com/line/line-developers-docs-source/main/docs/en/docs/line-mini-app/service/update-service/index.html.md
  - add-friend-option（友だち追加オプションは認証画面/同意画面に表示・認証プロバイダは既定ON）：https://raw.githubusercontent.com/line/line-developers-docs-source/main/docs/en/docs/line-mini-app/service/add-friend-option/index.html.md
  - 既出参照：P28（第44原種 1214-1252行）・第51（GBPカルーセル 1424-1436行）・第117（LIFF版キル）・第121（opt-out自動注入）／現物：handoff-demo/app.mjs 270-276行（consentedFriends=分母）・334-335行（obtained_by/method）・index.html 461-476行（flush）／origins.md #129（なぜ審査済みでもエンドポイントは即時差し替え可か）

### 優先度まとめ
**外部アンカー台帳への“再審査submission”追加＝低〜中**（帰属面が審査ゲートで守られている＝先回りできる＝P28③の素直な実装）。**計測面サイレント差し替えの番犬（ドロップ・トゥ・ゼロの切り分け注記）＝中**（審査の警告窓が無いぶん“黙って”起きる・ゼロ落ちを実需減と誤読すると改善判断を根こそぎ誤らせる）。**正直な天井の明記＝低**（運用規律の明文化）。**新種P番号なし＝P28 への追加観点「審査ゲートの非対称＝帰属面は再審査で守られ計測面だけ無ゲート即時差し替え可」1本（45〜129継続）。コードは触っていない。採否・優先度・実装・QAはDaiya／メイン領分。**

## 追加観点（2026-12-20・目付第130回巡回からの還流）＝ビート2「計測スクリプトの観測“側”内部実装（宿題1(b)）」＝OSS計測 Umami の自作CWV収集ロジック（tracker source v3.5.1 逐語直読・A一次）が実装する「離脱の瞬間に手元の未配信エントリを `takeRecords()` で浚ってから送る」規律＝P0（離脱時フラッシュ）の未マップ象限「送る“直前”に積み残しを確定する」への追加観点・新種P番号なし（45〜130継続）・コード無変更

**前提**：以下は実装照合表（P0-P3済）・P5・P6（max_scroll_pct）・P7・P8・P9〜P18（軸の交差）・P19（離脱sendBeacon返り値→fetch keepalive フォールバック）・…・P28（決断面サイレント破断）とは**重複しない**。新種P番号は起こさない＝**P0 への追加観点1本**（P0＝離脱時フラッシュの“送る仕組み”＝二段発火＋sendBeacon を入れた既実装種に対し、今回は“送る**直前**に手元の未計上分を確定(fold)してから serialize する”という別象限）。**コードは触っていない。** 採否・実装・QA・優先度はDaiya／メイン領分。追記前に本ファイル全読＋`takeRecords`/`積み残`/`最後のtick`/`trailing`/`flush前` をgrepし未マップを確認（line 2583=`location.replace`でflush丸ごと落ちる＝別facet／line 3216=getBoundingClientRect ポーリングのreflux/jank＝別facet）。

### 【P0 への追加観点・第130回巡回（2026-12-20）／離脱 flush は直近 tick() スナップショットを送るだけで「最後の tick() から離脱までの未 tick 分（最大1 TICK=200ms の active_sec＋その窓の箱 in-view 遷移）」を取りこぼす＝Umami の離脱時 `takeRecords()`（手元を浚ってから送る）の自前tick版を flush() 冒頭に1回置く】新種P番号なし

- **現象（A一次＝実装者ソース逐語＋現物grep・2026-12-20確認）**：OSS計測 Umami のトラッカー原典 `src/tracker/index.ts`（現行master＝package v3.5.1）の CWV 収集は、離脱トリガ（`visibilitychange(hidden)`＋`pagehide`＋`prerenderingchange`・いずれも capture）で `sendPerformance()` を呼び、**その内部で `computeInp()`→`inpObserver.takeRecords()`（687-692行）＝「ブラウザが記録済みだが、まだ非同期コールバックに渡していない操作エントリ」を同期で引き出して確定してから** `send()` する（753-764行）。＝**「送る直前に、まだ手元に溜まっていてレジに回っていない伝票を全部かき集めてから清算する」**規律。
  - **現物の抜け（index.html・目付grep）**：Loku の `flush()`（461-476行）は `flushPayload()`（465-467行）＝**直近 `tick()`（342-367行）が書いた `totalActive`／箱カウンタのスナップショットをそのまま sendBeacon で送る**だけ。`tick()` は `setTimeout(tick,TICK)`（367行・TICK=200ms・289行）で回るが、**離脱（hidden）で `flush()` は即走る一方、保留中の次 `tick()` は背景タブのタイマー凍結で二度と走らない**（WKWebView の JS 完全凍結＝既マップ）。＝**最後の `tick()` から離脱までの最大 200ms ぶんの `active_sec` と、その窓で初めて視界に入った箱の `revisits`/`activeView` が離脱ペイロードに乗らない**（＝“未 tick 分の積み残し”）。
  - **非重複（実装照合の要）**：**P0＝離脱時フラッシュの“送る仕組み”（visibilitychange+pagehide の二段発火＋sendBeacon・実装済✅）**／**P12＝可視復帰時に dt をクランプ（戻ってきた時に隠れていた秒を混入させない＝“時計の精度”）**／**P19＝sendBeacon が false を返したら fetch keepalive（“送信の成否の回収”）**。今回の追加観点＝**“送る**直前**に、まだ `tick()` に畳まれていない末尾スライスを一度だけ確定(fold)してから serialize する”（計上の完全性）**＝P0/P12/P19 のいずれとも別レイヤー。P12 は「隠れていた秒を**入れない**」＝過大計上の防止／今回は「実際に起きた末尾の滞在/視認を**落とさない**」＝過小計上の防止＝**符号が逆の別象限**。line 2583（`location.replace` で flush 自体が落ちる）とも別（あちらは flush 不発・こちらは flush は走るが中身が末尾分欠け）。

- **対策案（コードは触らない・採否はDaiya／メイン領分・新種P番号なし）**：
  - **(a)【flush() 冒頭に“末尾スライス確定”を1回置く】** `flush()` が `flushPayload()` を呼ぶ前に、**最後の `tick()` 以降の経過分（`now - lastTick` ぶんの `active_sec` と、現在の `getBoundingClientRect()` による箱 in-view 状態）を一度だけ畳み込む**（＝tick() の計上ロジックの“末尾1回版”を flush 直前に同期実行）。Umami の `takeRecords()`＝「非同期コールバックの次の一巡を待たず、手元の未配信分を同期で引き出す」の自前tick版。
  - **(b)【二重計上を避けるガード】** 末尾スライス確定は**離脱往復で1回だけ**（`flush()` は既に 800ms デバウンス済・476行）＝二段発火(visibilitychange→pagehide)で末尾 fold が二度走らないよう、`lastTick` を fold 時に更新して冪等に保つ（受け口は単調増加マージ P1 なので多重送信自体は巻き戻らないが、末尾 fold の二重加算だけは送信前に閉じる）。
  - **(c)【正直な天井＝量は小さい】** 取りこぼし量は**最大1 TICK=200ms ぶん**＝セッション全体では小さい。ただし**“CTAまでスクロールして離脱した＝最も関心が高い瞬間”で起きやすい**（離脱＝tick 間隔の途中で起きるのが常）ため、**取りこぼす方向に系統的バイアス（優良導線＝LINE へ進む直前の群の過小評価）**。数字は作らない（実損失量＝未取得で空欄・実測で出す）。

- **検証方法（負のテスト・番人/メイン領分）**：①**「箱Xにスクロールで入った直後（次 tick() の前）に即 `visibilitychange:hidden`」を E2E で起こし、離脱ペイロードの `boxes[X].revisits`/`active_view` と `active_sec` に末尾スライスが含まれるか**（現状は含まれない＝回帰の基準）。②二段発火（visibilitychange→pagehide）で末尾 fold が二重加算されないか（冪等テスト）。③背景タブ凍結の実機（iOS/LINE内WKWebView）で、タブ切替直前の末尾 200ms が計上されるか。P0/P12/P19 の境界群と同時に、1スタジオ目本番化時に。

- **根拠URL（A一次＝実装者ソース逐語／確認日 2026-12-20）**：
  - Umami tracker source（`sendPerformance()`/`computeInp()`/`takeRecords()` 687-692・753-764行・離脱トリガ3種 capture）：https://raw.githubusercontent.com/umami-software/umami/master/src/tracker/index.ts
  - Umami 公式docs「Monitor Core Web Vitals」（S・CWVは v3.1.0 新機能）：https://docs.umami.is/docs/guides/monitor-web-vitals
  - origins.md #130（なぜ PerformanceObserver に `buffered:true`＝過去を遡る と `takeRecords()`＝手元を浚う の2つの逃げ道が要るか＝観測者は被観測の両端に居合わせられない）
  - 現物：index.html `flush()`461-476・`flushPayload()`465-467・`tick()`342-367・`setTimeout(tick,TICK)`367・TICK=200ms(289行)／既出参照：P0（二段発火＋sendBeacon・実装済）・P12（可視復帰の時計クランプ）・P19（sendBeacon返り値→fetch keepalive）

### 優先度まとめ
**flush() 冒頭の“末尾スライス確定(fold)”＝低〜中**（取りこぼし量は最大1 TICK=200ms＝量は小／ただし離脱直前＝最も関心が高い瞬間で起きやすく、優良導線を系統的に過小評価する＝影響の“質”が悪い・実装は軽い）。**二重計上ガード＝付随（必須）**。**正直な天井の明記＝低**（運用規律）。**新種P番号なし＝P0 への追加観点「離脱 flush の“送る直前の積み残し確定”＝Umami takeRecords の自前tick版」1本（45〜130継続）。コードは触っていない。採否・優先度・実装・QAはDaiya／メイン領分。**

### 【P21 への追加観点・第131回巡回（2026-12-21）／第35回GPC早期警報の“発火”＝GPC が WebKit/Safari 27 に実装＝とくにアプリ内ブラウザ(WKWebView)の per-app API で主戦場(LINE内)に Sec-GPC が届く経路が開通＝優先度を第35回の自己定義どおり 低→中へ昇格】新種P番号なし

**前提**：以下は**新規P番号を起こさない＝第29回 P21（同意/通知を拒否した来訪を匿名の分母として1件数え拒否率を店主に見せる）／第35回 P21追加観点（GPC早期警報＝将来 collect に Sec-GPC:1 が届いたら P21 の新しい拒否信号源として流し込む準備）への“答え合わせ＋昇格”**。第35回(2026-08-21)の当該ノートは優先度を明文で「**低（2027のSafari/Chrome搭載まで）→搭載確認で中**」と自己定義していた。本日その「搭載確認」が成立したので昇格を執行し、第35回が想定していなかった**主戦場経路（WKWebView per-app API）**を1点足す。**追記前に本ファイルの GPC/Sec-GPC/P21 既存記述（933-952行の第35回ノート）を全読し、重複でなく「答え合わせ＋新経路＋優先度昇格」であることを確認。コードは触っていない。** 採否・実装・QAはDaiya／メイン領分、GPC尊重の法的義務判断は見廻り(lp-mimawari)領分。

- **現象（答え合わせ＝早期警報の発火）**：第35回で「GPCは Firefox/Brave のみ・Safari＝主戦場未搭載・加州AB566が2027-01までに全ブラウザ搭載義務化＝約5か月後に届きうる」と早期警報を立てていた。**それが WebKit/Safari 27 に実装された**：
  - **WebKit公式ブログ「Global Privacy Control (GPC) WebKit API」2026-11-18（S→traced・webkit.org/blog/18646）**。
  - **アプリ内ブラウザ(WKWebView)の per-app API＝新プロパティ `WKWebpagePreferences.globalPrivacyControlEnabled`（iOS/iPadOS/macOS/visionOS 27.0+・既定 `NO`/false・S→traced Apple開発doc）**。ナビゲーション判定デリゲートが返す preferences に `YES` を立てると**その画面遷移だけ**GPCに参加＝`Sec-GPC:1`＋`navigator.globalPrivacyControl=true` が**メインフレーム・サブフレーム・サブリソース**に効く。各アプリが自分のコードで明示的にONにして初めて付く。
  - **Safari 本体の利用者スイッチ＝27.3（2026-12-14・既定OFF・A→traced 独立多数一致）**。このスイッチは「Safari だけ」を覆い、アプリ内ブラウザは上記 per-app API 側の管轄。
  - 機構（`Sec-GPC:1`＋`navigator.globalPrivacyControl`）は W3C GPC仕様・MDN＝S（第35回で既出）。範囲は「売却・共有」限定＝一人称の内部計測は原則対象外（第35回確定・不変）。
- **なぜこれが“主戦場の肝”か（第35回が未分離の新facet）**：第35回は「Safari の設定」を想定していた。だが実体の中心は **WKWebView の per-app API**。**Loku の主戦場＝LINE アプリ内ブラウザはこの WKWebView**＝LINE等のホストアプリが `globalPrivacyControlEnabled=YES` を立てれば、そのアプリ内ブラウザで開いた LP の `loku-attn.js`（計測）と `/api/attn/collect`（受け口）に `Sec-GPC:1`＋`navigator.globalPrivacyControl=true` が届く経路が開通した。**従来「アプリ内ブラウザにGPCは絶対来ない」という静かな前提に乗れていたのが崩れ始めた**（既定OFFゆえ“今日黙って切り替わる”わけではない＝早期警報の発火であって事故報ではない）。
- **現物確認（目付がgrep）**：
  - `index.html`：`FLUSH_ENDPOINT='/api/attn/collect'`（463-464行・本番設定）・送信は `navigator.sendBeacon`（473行）。**`navigator.globalPrivacyControl` も `Sec-GPC` も読まない**＝クライアント側は GPC非参照（born 免疫の素地）。
  - `handoff-demo/app.mjs` collect ハンドラ（364行 `POST /api/attn/collect`）：**既に `req.headers` を読む**（`x-tenant-id`＝355行・`user-agent`＝384行）が **`sec-gpc` は未読**＝GPC付き来訪は現状「ただの来訪」として処理される。
- **対策案（第35回の器 P21 をそのまま流用・新しい拒否信号源＝GPC を足す／新種を起こさない・採否/実装はDaiya/メイン・法的判断は見廻り・コードは触らない）**：
  - **(a) app.mjs collect で `sec-gpc` ヘッダを1つ読む**＝既に `req.headers` を読んでいる355/384行のすぐ隣＝足し場所は軽い。`req.headers['sec-gpc']==='1'` を「GPC拒否フラグ」として記録（クライアント側 `navigator.globalPrivacyControl` を payload に1 bit 載せて二重化しても良いが、サーバーヘッダが偽装不可能で確実）。
  - **(b) GPC付き来訪を P21 の匿名分母で1件・GPC率に反映**＝弾かず・黙って落とさず・1カウント（第29回P21「拒否を数字にして分母を守る」の信号源拡張）。アプリ内ブラウザ(WKWebView)経由のGPCも同じ器で受ける。
  - **(c) GPCを法的に尊重する義務が及ぶか／実名×視線×因果の内部計測が“売却・共有”に当たるか（一人称分析は原則対象外だが実名データゆえ要確認）は見廻り判断**＝目付は機構（ヘッダーがアプリ内ブラウザ経由で collect に届く経路が開通した）と早期警報の発火まで。
- **検証方法**：ユニット/E2E（メイン領分・P21の同意拒否テスト群に足す）。①`Sec-GPC:1` ヘッダ付き（**アプリ内ブラウザ風リクエストを含む**）来訪を collect に投げ、**黙って落とさず匿名分母で1件計上され GPC率に反映されるか**（負のテスト＝“来訪減”に丸めない）②GPC率が上がっても「来訪減・予約率上昇」と誤読しない分母ガードが効くか③既存 P21 の同意拒否カウント（require_notice 403 等）と二重計上せず冪等か。
- **優先度**：**低→中へ昇格（執行）**。第35回ノートが「低（2027搭載まで）→搭載確認で中」と自己定義し、本日 WebKit/Safari 27 搭載＋主戦場経路(WKWebView per-app)開通で**その昇格トリガーが成立**。ただし既定OFF＝即時の実害ではない＝“中”は「準備を前倒しせよ」であって「今すぐ直せ」ではない。実装・QA・採否はDaiya／メイン領分。**コードは触っていない。**
- **非重複**：**新種P番号なし**。P21（同意/通知拒否の匿名分母）の**機構をそのまま流用し、(1)GPCが主戦場に“実装された”答え合わせ (2)第35回が未分離だった WKWebView per-app 経路 (3)優先度の昇格執行 の3点だけを足す注記**。45〜131 新種なし継続。第35回ノート（933-952行）とは「将来の準備」→「搭載確認による昇格＋新経路」で別フェーズ。
- **⚠️見廻り(lp-mimawari)へ申し送り**：第35回GPC申し送りの格上げ＝(a)加州AB566（2027-01までに全ブラウザGPC搭載義務化）の進捗、(b)実名×視線×因果の内部計測が“売却・共有”に当たるか、(c)CCPA/CPRA＋コロラド/コネチカット等の「GPC尊重」州法要求。WebKit搭載で「約5か月後」の警報が現実化。
- **⚠️番人(qa-auditor)へ申し送り**：上の検証方法①〜③（とくに**アプリ内ブラウザ経由の `Sec-GPC:1` を黙って落とさない負テスト**）を P21 テスト群に追加。
- **位置づけ（テーマローテーション＝第130回(ビート2/P0 CWV takeRecords)からローテ・直近B2が4回=124/126/128/130ゆえビート1へ）**：ビート1「計測精度の敵」の外縁＝プライバシー信号 GPC の主戦場到達。**第35回(CNAME/GPC・P3/P5/P21追加観点)の“予測/準備どまり”の種が、実在実装の出現で答え合わせ＝昇格**（第124/126/128/130 で確立した「予測/設計図どまりの既掘き facet に実在実装が出たら＝答え合わせ＝証拠格上げ・誇張せず明記」規律を、送信/観測でなく“プライバシー信号”レイヤーで適用）。起源掘り=origins.md #131（なぜアプリ内ブラウザのGPCは per-app 手動・既定OFFか＝アプリ内ブラウザには利用者の意思を預かるUIが無くOSは拒否の有無を知りようがない＝#120名乗りの真正性・#123 robots.txt適用範囲と別軸「意思がアプリ↔Web境界を越えられるか」）。数字は作らない（GPC率・日本到達・LINEが per-app でONにするか＝未取得で空欄）。コード無変更＝実装とQAはメイン領分。

---

## 【P20 追加観点・第132回巡回 2026-12-22】"交差 ≠ 実際に見られた"＝getBoundingClientRect ベタ読みの `coverage>=0.5` は幾何矩形到達どまりで、遮蔽/透明の箱も可視と数える（新種P番号を起こさない）

**前提**：以下は**新規P番号を起こさない**。ビート2（観測機構＝"可視"の読み方）単軸で、宿題 W-130a（Umami の観測側 observer 方式）を答え合わせした副産物として、既存の **P20（`COVER_GATE=0.5`＝MRC/IABビューアビリティ50%×1秒の現物根拠・第20回）** の未精緻facet＝「可視判定が幾何学的交差どまりで"実際に見られた（非遮蔽・不透明）"を保証しない」上限を1点だけ精緻化する注記。P6（max_scroll_pct＝どこまでスクロールしたか）・P12（可視復帰の時計＝隠れ秒のdt）とは別レイヤー（本件は"矩形が視界に入った＝見た、と数える前提"の精緻化）。**コードは触っていない。**

- **現象**：`index.html` の `tick()`（342行・`TICK=200`ms間隔）が毎回、全箱で `var r=b.el.getBoundingClientRect()`（353行）→ 視界との重なり `coverage=interH/(Math.min(r.height,vh)||1)`（355-356行）→ `var nowIn=coverage>=COVER_GATE`（357行・`COVER_GATE=0.5`＝289行）で可視判定。これは幾何学的に「箱の矩形が viewport 矩形に0.5以上重なったか」だけを見ており、**(1) 他要素による遮蔽（sticky header・クッキー同意バナー・モーダル/オーバーレイが箱を覆う）、(2) CSS による不可視化（`opacity:0`・`visibility:hidden`・`transform`・`filter`）を一切考慮しない**。→ 覆われた/透明な箱でも、矩形さえ視界に入れば `nowIn=true` となり、active_sec と engagement（読了率）に積まれうる（例えると：棚の前に立て看板が被さって商品が見えないのに「お客はこの棚の前に0.5秒以上立った＝この商品に興味あり」と記録してしまう）。

- **現物確認（当たり＝過剰批判しない・既に堅い部分を切り分け）**：(1) `coverage` の幾何計算**自体は同期で正確**＝"矩形がどれだけ重なったか"は正しく出ている＝機能バグではない。(2) 可視ゲート（`document.visibilityState==='visible' && hasFocus`・346行）＋25秒無操作ゲート（347行）＋低速スクロールゲート＋中央ゾーン（`ZONE_LO=0.12`/`ZONE_HI=0.90`・289行）の4ゲートで"裏タブ/放置/高速素通り/画面端かすり"は既に弾いている＝**残る穴は「前面・低速・中央で、しかし遮蔽/透明ゆえ実際には見えていない箱」に限定**＝大穴ではなく"見た前提"の精緻化。

- **根拠URL**：
  - W3C Intersection Observer 仕様（S一次） https://www.w3.org/TR/intersection-observer/ ＝可視性計算は "computationally intensive"・threshold 配列で段階通知。
  - IntersectionObserver v2 `isVisible`（S→traced・web.dev／本環境 web.dev・MDN は DNS遮断ゆえ WebSearch snippet 逐語trace） https://web.dev/articles/intersectionobserver-v2 ＝**v1 は遮蔽や CSS 変形を検知不能・「交差は要素が見えたことを示さない」。v2 で `isVisible` が追加されたが仕様上 false negative を許容（本当に見えていても false になりうる）**。
  - IntersectionObserver = reflow なしの getBoundingClientRect（A・実装者 dev.to/toruskit） https://dev.to/toruskit/how-to-get-element-bounds-without-forcing-a-reflow-65i ＝IOコールバックは非同期ゆえ `entry.boundingClientRect` が読取時点のスクロール位置とズレうる。
  - Umami tracker 原典 raw直読（A一次・本セッション） https://raw.githubusercontent.com/umami-software/umami/master/src/tracker/index.ts ＝OSS定番pageview計測は observer が PerformanceObserver(Web Vitals) だけ＝**要素可視を測るモデルが無い**＝Loku の箱別視線に対応する OSS 観測コードは存在しない（井戸が別＝heatmap/LPO 層）。
  - Plausible 0.4.5 ResizeObserver 化（A・W-124確定・2026-05-05） https://github.com/plausible/tracker ＝業界は幾何読取を polling→observer へ移す潮流。

- **対策案（コードは触らない・採否と優先度はDaiya/メイン領分）**：
  - **(a)【本線＝安く効く】読了率(engagement)の"意味"を「視界矩形到達」と正直に明示する**：ドキュメント/店主向け説明で「読了率＝その箱が画面の50%以上に入り、低速・前面・中央で滞在した時間の指標。遮蔽や透明での"実際に見えたか"までは保証しない」と定義を一段おろす。→ **"網膜到達"と誤読させない**のが最優先で、これは1行の定義精緻化＝コード不要・最も安い。
  - **(b)【将来のリファイン候補・精度ではない】observer への機構移行**：もし将来 per-tick の getBoundingClientRect 読取の CPU/電池コストを下げたくなったら、IntersectionObserver で"交差の enter/exit＋intersectionRatio"を取り、tick ループは dwell秒の積算に専念させる（Plausible の polling→ResizeObserver 移行に倣う）。**ただし精度改善ではなく CPU/電池のリファイン**＝遮蔽盲点は IO v1 では直らず（v2 `isVisible` でも不完全）・IO非同期ゆえ位置がズレうる＝"丸ごと置換"は不可、幾何読取だけの置換。緊急でない。
  - **(c)【遮蔽を本気で見るなら最先端でも不完全】**：IntersectionObserver v2 `isVisible` が遮蔽/CSS変形を一応見るが仕様上 false negative を許容＝「本当に見えていても見えていないと数える」逆振れが起きうる＝**遮蔽検知は業界最先端でも天井がある**。だから Loku で遮蔽を完全に潰すより、(a) の定義明示＋(d) の負テストで"既知の上限"として扱うのが現実的。

- **検証方法**：実機E2E（メイン領分・1スタジオ目本番化時・P7〜P19 等の境界テスト群と同じ回で）。①**遮蔽負テスト**＝sticky header/クッキー同意バナー/オーバーレイで箱を覆った状態で、その箱が engagement(読了率)に乗らない（or 現状は乗る＝"既知の業界共通上限"であることを明示的に記録）。②`opacity:0`/`visibility:hidden` の箱が engagement に乗らないこと。③主戦場 LINE内WKWebView で N 箱を 200ms 周期で getBoundingClientRect ベタ読みした時の強制レイアウト/long-task の発生量（機構移行(b)の要否判断材料・数字はメインが測る＝目付は作らない）。④①②が IntersectionObserver v1 でも検知不能＝API選択では越えられない天井であることの確認。

- **優先度**：**低**。遮蔽/透明の誤計上は、4ゲートで最悪ケースを既に絞った上の"見た前提"の精緻化で、しかも遮蔽検知は IO v2 でも仕様上不完全＝**"直す"より"読了率は『視界矩形到達』であって『網膜到達』ではない"と定義を正直に明示する**のが筋（(a) が本線）。機構の observer 移行(b)は CPU/電池のリファインで精度改善ではない＝緊急でない。判断はDaiya。

- **非重複（実装照合の要）**：**新種P番号なし**。P20（`COVER_GATE=0.5`＝ビューアビリティ閾値の現物根拠）に「閾値を満たしても遮蔽/透明なら"実際には見えていない"＝交差≠網膜到達」の未精緻facet を1点足すのみ。P6（max_scroll_pct＝どこまでスクロールしたか＝到達距離）・P12（可視復帰の時計＝隠れ秒のdt＝時間精度）とは別レイヤー（本件は"矩形が視界に入った＝見た、と数える前提"そのもの）。W-130a 答え合わせ（Umami＝要素可視observer無し）で"盗む相手は OSS定番pageviewでなく IntersectionObserver canonical＋Plausible ResizeObserver"と比較軸を確定した副産物。45〜132 新種なし継続。**コードは触っていない。**

- **⚠️番人(qa-auditor)へ申し送り**：上の検証方法①〜④（とくに**遮蔽負テスト＝覆われた箱/透明な箱を"読了"に数えない**、および"IO v1 でも検知不能＝天井"の明示）を P20/engagement テスト群に追加。
- **⚠️物見(intel-scout)へ申し送り**：OSS定番pageview計測(Umami/Plausible 素)は「Web Vitals＋scroll depth%」止まりで"どの要素が見られたか"は測らない＝heatmap/LPO(Clarity/Hotjar)の領分という役割分担。＋AI Assistant チャネルの一級化(GA4/Plausible/Clarity/Matomo 横断・referrer/UTM のサーバ側分類)。
- **位置づけ（テーマローテーション）**：第131回(ビート1/GPC)からローテし、宿題 W-130a(ビート2/OSS観測機構)を消化。起源掘り=origins.md #132（なぜ IntersectionObserver はわざわざ作られたか＝getBoundingClientRect をスクロールごとに同期で呼ぶ強制リフローを、非同期・バッチの"交差通知"に置換する発明／P20 で掘った MRC/IABビューアビリティの"閾値で見られたかを数える"思想の技術史的な続き）。数字は作らない。コード無変更＝実装とQAはメイン領分。

## 追加観点（2026-12-23・目付第133回巡回からの還流）＝ビート3「決断面の移動」＝発見面（決断面の一歩手前）の“表示の著者”がプラットフォームへ移った＝LINE 26.18.0 で認証済ミニアプリの検索表示が「名前のみ→名前＋カテゴリ＋紹介文＋認証バッジ」になり、その表示文を店主でなくLINEヤフーがチャネル説明から設定＝P28（決断面プラットフォームとの計測契約サイレント破断）の“発見面AI-curation”未マップfacet・新種P番号なし（コード無変更）

**前提**：以下は実装照合表（P0-P3済）・P5（起源クリックID非依存化）・P6・P7・P8・P9（人の束ね）・P10・**P11（決断面surface）**・P12・P13（P9×P11を面で交差）・P14・…・**P28（決断面プラットフォームとの計測契約サイレント破断・第44原種／第51 GBPカルーセル／第117 LIFF版キル／第121 opt-out自動注入／第129 審査ゲート非対称）**とは**重複しない**。新種P番号は起こさない＝**P28 への追加観点1本**（“発見面＝決断面の一歩手前＝の表示文をプラットフォームが生成・順次反映する変更イベント”を外部アンカー台帳に含める、という監視メタ層の新facet）。**コードは触っていない。** 採否・実装・QA・優先度はDaiya／メイン領分。追記前に本ファイル全読＋`discovery`/`発見面`/`検索表示`/`26.18`/`紹介文`/`entry_query` をgrepし、既存の P11（決断面surface・302-305行）／P13（P9×P11交差・348-359行）／第129 P28追加観点（3359-3389行＝審査ゲート非対称・外部アンカー台帳に再審査submissionを足す）と**別facet**であることを確認（既存は「決断面そのもの」「審査済み帰属面の変更イベント」まで。今回は「その“手前”の発見面の表示を、店主が設定せずプラットフォームが生成・順次反映する」という funnel-TOP の構成を黙って変える変更イベント＝未マップ）。

### 【P28 への追加観点・第133回巡回（2026-12-23）／発見面AI-curation変更イベントを外部アンカー台帳に含める＝26.18.0型「プラットフォームが検索表示を店主に代わって設定・順次反映」が来訪者プールの構成を段差状に黙って変える】新種P番号なし

- **現象（根拠URL）**：LINEバージョン26.18.0以降、日本のユーザーが認証済ミニアプリを［トーク］/［ミニアプリ］タブで検索した際の表示が「アプリ名のみ」→「アプリ名＋カテゴリ＋紹介文＋認証（サービス）バッジ」に変わり、**開発者側の追加設定は不要・表示文はLINEヤフーがチャネル説明等をもとに設定**（LINE Developers ニュース・本体 developers.line.biz はDNS遮断で公式News逐語trace＝S→traced）。raw原典で裏取れた範囲（clean-S）＝認証済は名前の横に認証バッジ表示（`discover/ui-components`）・チャネル名/チャネル説明が各ユーザー向け画面の素材（`develop/configure-console`）。
  - 出典: https://developers.line.biz/ja/news/tags/line-mini-app/1/ ／ https://raw.githubusercontent.com/line/line-developers-docs-source/master/docs/ja/docs/line-mini-app/discover/ui-components/index.html.md ／ .../develop/configure-console/index.html.md
  - ※「カテゴリはAIが判定／紹介文はAIがチャネル説明から生成・上限21文字」は WebSearch snippet（公式docs＋二次コラム混在）には出たが raw原典md未確認＝**B→traced（数字=21文字は確定扱いしない・watchlist W-129b隔離）**。本項の還流は「表示にカテゴリ＋紹介文＋バッジが増え、表示文をプラットフォームが設定・順次反映」までを根拠に置く。

- **なぜ P28 family か（既存象限との差）**：P28 の既存は「決断面そのもの」の変化（カルーセル/LIFF版キル/予約リンクopt-out自動注入/審査ゲート非対称）。今回は**決断面の“一歩手前＝発見面”**で、かつ**変更の著者が店主でなくプラットフォーム（素材＝チャネル説明から生成）**。＝店主は設定もしていない表示で来訪者が“ふるい分けられ”、入ってくるプールの構成（意図・質・量）が**段差状に黙って変わる**。loku-attn.js/collect は無傷（born免疫）だが、**因果の入力（entry構成・intent）に未観測の上流変数が1つ増える**。

- **対策案＝P28 への追加観点（コードは触らない・採否はDaiya／メイン領分・新種P番号なし）**：
  - **(a)【外部アンカー台帳に“発見面プラットフォーム告知”を足す（P28③＝第129の素直な拡張）】** 第129回で入れた「帰属面の再審査submissionを外部アンカー台帳に登録し前後の構成比シフトを監視」の器を、**発見面のプラットフォーム告知イベント（LINEバージョン/26.18.0型・GBP予約制御変更日型）にも広げる**＝台帳に「変更日・面・告知URL」を1行置き、`entry_query`/`reach_path`（app.mjs 283-288行・第119回で“タブ/検索経由は entry_query 空になりやすい”と既マップ）の構成シフトを**その外部アンカー日でセグメント**できる余地を記録。黙って変わるぶん、印さえ置けば前後差の誤帰属を切り分けられる。
  - **(b)【正直な天井の明記】** 各来訪者が「検索結果で実際に何を見たか」はLINEの内側で店主が観測できない＝**per-来訪の表示データは作らない**。できるのは**タイムラインに“発見面変更日”マーカーを置く**ことまで（P20「交差≠網膜到達＝直すより定義を正直に明示」と同じ筋）。26.18.0は「順次反映」＝発火日が点でなく帯になる点も台帳に注記。

- **検証方法（負のテスト・番人/メイン領分・P11/P13/P28境界群と同群）**：①外部アンカー台帳に発見面変更日（26.18.0型）を登録し、前後で `entry_query`/`reach_path` の構成（空率・クエリ分布・タブ発見比）が**段差を持つか**を拾えるか。②その段差を“LP改修の成果/季節要因”と**誤帰属せず“発見面プラットフォーム変更”として切り分けられるか**（解釈回帰の負テスト）。③1スタジオ目が認証済ミニアプリで日本対象なら、26.18.0前後で検索流入の見え方が変わったかを本番観察（メイン領分）。**数字は実測で出す＝ここで作らない。**

- **既出参照**：P11（決断面surface 302-305行）・P13（P9×P11交差 348-359行・reach_path=ミニアプリタブ発見経由 539行）・第129 P28追加観点（3359-3389行＝外部アンカー台帳に再審査submission）／現物：handoff-demo/app.mjs 283-288行（entry_query/entry_pos/device）・429-435行（booking＝面ブラインド）／origins.md #133（なぜ検索表示の紹介文・カテゴリを開発者でなくプラットフォームが設定するか）。

- **優先度**：**低〜中**。発見面の構成シフトは“黙って起きる”ぶん誤帰属すると改善判断を根こそぎ誤らせる（＝外部アンカー台帳の価値は中）が、器そのものは第129で入れた台帳の素直な拡張＝実装は軽い（＝低）。正直な天井の明記は運用規律（低）。**新種P番号なし＝P28 への追加観点「発見面AI-curation変更イベントを外部アンカー台帳に含める」1本（45〜133継続）。コードは触っていない。採否・優先度・実装・QAはDaiya／メイン領分。**

- **⚠️見廻り(lp-mimawari)へ申し送り**：GBP 第三者予約プロバイダの自動注入／opt-out・AI Mode/Ask MapsのAI電話予約＝予約表示・第三者予約の責任分界／景表法・特商法の予約表示観点（店主が設定していない予約面が生える＝表示責任の所在）。
- **⚠️物見(intel-scout)へ申し送り**：Reserve with Google→Actions Center 改称・Geo→Travel 移管／LSA予約パートナー20→500超／Instagram キャプションリンク（Meta Verified 有料枠）＝業界ニュース一般。
- **位置づけ（テーマローテーション）**：第132回(ビート2/observer)・第131回(ビート1/GPC)からローテし、宿題 W-129a（LINE認証済ミニアプリ日本discovery）・W-121a（GBP予約opt-out）を消化。起源掘り=origins.md #133。数字は作らない。コード無変更＝実装とQAはメイン領分。

---

## 追加観点（2026-12-24・目付第134回巡回からの還流）＝ビート2「計測・分析技術＝OSS計測 Matomo（4ベンダ目）の内部実装を raw 直読」＝(A)要素可視モデル＝P20 への追加観点／(B)離脱送信トランスポート＝P19 への追加観点。いずれも**新種 P 番号は起こさない**（45〜134 継続）。**コードは触っていない。**採否・優先度・実装・QA は Daiya／メイン領分。追記前に本ファイル全読＋`Matomo`/`isVisible`/`isOrWasNodeInViewport`/`Image`/`fetchLater`/`P19`/`P20` を grep し、第132回 P20 追加観点（3395-3471行＝交差≠網膜到達・Umami=要素可視observer無し）／第126-128回 P19/P0（posthog/Umami 離脱送信）と**別facet**（今回は Matomo=要素可視を測る OSS の実在ピア・CSS 可視前段・画像ピクセル GET フォールバック）であることを確認済。

### 【P20 への追加観点・第134回巡回（2026-12-24）／要素可視を測る OSS の実在ピア＝Matomo も getBoundingClientRect 幾何（IntersectionObserver 不使用）＝Loku tick() 設計の証拠格上げ＋Matomo は CSS 可視の前段 isVisible を持つ（Loku tick() に無い）】新種 P 番号なし

- **現象（根拠URL）**：OSS計測 Matomo の tracker 原典 `js/piwik.js`（5.x-dev・raw.githubusercontent 到達可=HTTP 200・A一次）を直読。(1) Matomo は「コンテンツトラッキング（content impression＝どのコンテンツ箱が見えたか）」機能を持ち、可視判定 `isOrWasNodeInViewport(node)` は `node.getBoundingClientRect()` の矩形と viewport の重なりで決める（＋`rect.top<0`＝スクロールで上に抜けた箱は見たと見なす近道）。(2) ファイル内 `IntersectionObserver` は **0件**＝Matomo も幾何ベタ読み（Loku tick() 353行 getBoundingClientRect と同型）。(3) ただし Matomo のフル判定は `isNodeVisible = isVisible(node) && isOrWasNodeInViewport(node)`（piwik.js 1869-1874行）＝**まず CSS 可視（display:none/visibility:hidden 等でないか）を見てから幾何**。docs（S→traced）＝可視モード `trackVisibleContentImpressions` が既定推奨（全送信 `trackAllContentImpressions` もある）。
  - 出典: https://raw.githubusercontent.com/matomo-org/matomo/5.x-dev/js/piwik.js ／ https://matomo.org/faq/reports/track-content-impressions-and-interactions-clicks/ ／ https://developer.matomo.org/guides/content-tracking
- **なぜ P20 facet か（既存象限との差）**：第132回 P20 追加観点は「Umami は要素可視を測るモデルを持たない＝盗む相手は IntersectionObserver canonical＋Plausible ResizeObserver」と比較軸を張り替えた。今回は**要素可視を測る OSS の実在ピア（Matomo）が見つかった**＝(a) Matomo も `getBoundingClientRect` 幾何を選ぶ＝Loku tick() の "幾何ベタ読み" は我流でなく OSS の定石＝**設計の証拠格上げ**。(b) ただし Matomo は **CSS 可視の前段（isVisible）**を足しており、Loku tick()（342-357行）は幾何だけで CSS 可視の前段が無い。
- **Loku 現物との対応（born 免疫の線引き）**：`index.html` tick() 353-357行＝`var r=b.el.getBoundingClientRect()`→`coverage=interH/(Math.min(r.height,vh)||1)`→`nowIn=coverage>=COVER_GATE(0.5)`。`display:none` は矩形がゼロで coverage=0＝**Loku も自動的に除外（born 免疫）**。だが `visibility:hidden`／`opacity:0` は矩形が残る＝**今の Loku は数えてしまう**（Matomo は isVisible で除外）。遮蔽（sticky/バナー/オーバーレイが上に覆い被さる）は**Matomo でも検知しない**＝第132回で確定した「交差≠網膜到達」の天井は**業界共通**（IO v2 isVisible でも仕様上 false negative 許容）。
- **対策案（コードは触らない・採否と優先度は Daiya/メイン領分・新種 P 番号なし）**：
  - **(a)【本線＝第132回と同じ・最も安い】** 読了率(engagement)の定義を「視界矩形到達であって網膜到達ではない」と正直に明示（第132回 (a) を再掲・不変）。
  - **(b)【安い前段の実在ピアが見つかった】** 将来 `visibility:hidden`／`opacity:0` の箱を除くなら、Matomo の `isVisible` 相当の**軽い CSS 可視前段**を可視判定の手前に置く案（getComputedStyle の visibility/opacity 判定＝遮蔽は見ない=天井は不変）。第132回 (b) の "observer 機構移行は CPU/電池リファインで精度でない" とは別＝こちらは**精度側の安い前段**。ただし per-tick で getComputedStyle を全箱に呼ぶとコスト＝enter/exit 時のみ等の設計はメイン領分。緊急でない。
- **検証方法**：実機 E2E（メイン/番人領分）。①`visibility:hidden`／`opacity:0` の箱が engagement に乗らない負テスト（現状は乗る＝"既知の上限" として記録 or (b) で除く）。②`display:none` の箱は乗らない（born 免疫の確認）。③遮蔽（オーバーレイ）の箱は Matomo でも IO v1 でも検知不能＝天井であることの確認。**数字はメインが測る＝目付は作らない。**
- **非重複（実装照合の要）**：**新種 P 番号なし**。P20（COVER_GATE=0.5＝ビューアビリティ閾値の現物根拠・第20回）への追加観点＝「要素可視を測る OSS(Matomo)も幾何を選ぶ＝Loku 設計の証拠格上げ」＋「Matomo は CSS 可視の前段を持つ＝Loku に無い安い前段の実在ピア」の2点。第132回 P20 追加観点（Umami=observer 無し）とは別facet（井戸が別＝Matomo は要素可視を測る層を持つ）。45〜134 新種なし継続。**コードは触っていない。**

### 【P19 への追加観点・第134回巡回（2026-12-24）／Matomo の離脱送信三段フォールバック（XHR→sendBeacon→Image(1×1) GET）＝4ベンダ目の答え合わせ＝証拠格上げ／Chrome 公式＝Loku の flush(visibilitychange 主＋sendBeacon) は既にベストプラクティス整合＝born 免疫の再確認・Matomo のピクセル GET は真似しない】新種 P 番号なし

- **現象（根拠URL）**：Matomo `js/piwik.js`（A一次 raw）＝通常は **XMLHttpRequest** が主、ページ離脱中（`isPageUnloading`＝`beforeunload` で立てるフラグ・507-509行）になった瞬間だけ **sendBeacon** に切替（`sendXmlHttpRequest` 3034行以下・3039/3054/3074/3095行で isPageUnloading 判定）。さらに最後の砦に **`new Image(1,1)` の GET ピクセル**（2958行）。既定で sendBeacon を使う（Matomo 4 以降・`alwaysUseSendBeacon`）設定も docs 確認。一方 **Chrome 公式**（developer.chrome.com full-session-analytics・MDN sendBeacon・W3C Beacon・S→traced）＝「離脱の合図は **visibilitychange(hidden) を主に**・とくにモバイルでは unload/beforeunload/pagehide が発火しないことが多い」「**unload 系ハンドラと unload 時のピクセル送信は bfcache を壊す・モバイルで不確実**」「新 API **`fetchLater()` が最も確実**・ポリフィルは sendBeacon/fetch keepalive に落ちる」。
  - 出典: https://raw.githubusercontent.com/matomo-org/matomo/5.x-dev/js/piwik.js ／ https://developer.chrome.com/docs/modern-web-guidance/guides/performance/full-session-analytics ／ https://developer.mozilla.org/docs/Web/API/Navigator/sendBeacon ／ https://www.w3.org/TR/beacon/
- **なぜ P19/P0 facet か（証拠格上げ・新発見でない）**：離脱送信は PostHog（第126/127）・Umami（第128/132）・Plausible（第124）に続く**4ベンダ目の raw 実装確認**＝P19（離脱 sendBeacon の堅牢化）/P0（二段発火＋sendBeacon）家族の**答え合わせ＝証拠格上げ**。誇張しない＝新 P 番号は起こさない。
- **Loku 現物との対応（born 免疫の再確認）**：`index.html` flush() 461-476行＝**コメントで明示的に「beforeunload/unload はモバイルで壊滅するため使わない」**（461-462行）とし、**visibilitychange(hidden) を主・pagehide をフォールバック**に sendBeacon 送信（475-476行）。＝Matomo の beforeunload＋ピクセル経路は Loku が**意図して捨てた古い型**で、Loku の flush() は**Chrome/MDN の現行定石（visibilitychange 主）に既に整合**＝主戦場（LINE アプリ内 WKWebView/iOS）で最も確実な組み合わせを既に選んでいる（born 免疫の再確認）。**Matomo の Image(1×1) GET を真似する必要はない**（Chrome 曰くモバイルで不確実＋bfcache 害＝主戦場で逆効果）。
- **残る穴は P19 のみ（不変）**：flush() 473行は `navigator.sendBeacon(...)` を try/catch で呼ぶが**戻り値（false＝64KiB 超/キュー溢れで黙って落ちた合図）を見ていない**＝P19 の穴は現存（第18/126回確定・箱約10個で発火はまれ・FLUSH_ENDPOINT は同一オリジンゆえ #126 の CORS preflight 罠には born 免疫）。本日の還流で**穴の数は増えない**＝むしろ設計の正しさが4ベンダ目で裏打ちされた。
- **対策案（コードは触らない・新種 P 番号なし）**：
  - **(a)** 現行 flush() 設計（visibilitychange 主＋sendBeacon・beforeunload/pixel 不採用）を**ベストプラクティス整合として明文化**＝"なぜピクセル GET を持たないか" の設計根拠を docs 化（Matomo の古い型を真似しない判断の記録）。
  - **(b)【監視メモ】** `fetchLater()` が Chrome で「最も確実」とされ始めた＝将来 sendBeacon の上位互換になりうる。**OSS 計測（PostHog/Matomo 等）が fetchLater() を採用するか**を watchlist 定点に追加（採用が出れば P19/P0 の次世代選択肢・現状は sendBeacon が主戦場の最適で不変）。
  - **(c)** P19 本体（戻り値を見て分割/非keepalive フォールバック）は第126回の処方のまま不変（採否は Daiya）。
- **検証方法**：実機 E2E（メイン/番人領分）＝①主戦場 LINE 内 WKWebView で visibilitychange(hidden) で flush が発火し collect に届くか（pagehide 非発火でも visibilitychange で救えるか）。②箱増時に sendBeacon 戻り値 false が起きるか（P19 発火条件）。**数字はメインが測る。**
- **非重複（実装照合の要）**：**新種 P 番号なし**。P19（sendBeacon 戻り値→fetch keepalive/分割・第18/126回）/P0（二段発火＋sendBeacon・実装済✅）への追加観点＝「4ベンダ目 Matomo の三段フォールバックで答え合わせ＝証拠格上げ」＋「Chrome 公式で Loku の flush 設計がベストプラクティス整合と再確認＝born 免疫」＋「fetchLater() 監視メモ」。45〜134 新種なし継続。**コードは触っていない。**

- **⚠️番人(qa-auditor)へ申し送り**：engagement 負テストに「`visibility:hidden`／`opacity:0` の箱が読了に乗らない（or 現状は乗る＝天井と記録）」を追加（P20・Matomo isVisible 相当の CSS 可視前段が Loku に無い確認）。離脱送信は主戦場 LINE 内 WKWebView で visibilitychange(hidden) 発火→collect 到達の正テスト（P19/P0）。
- **⚠️物見(intel-scout)へ申し送り**：OSS 計測の "層" の地図＝Umami/Plausible 素＝Web Vitals＋scroll depth% 止まり（要素可視を測らない）／**Matomo＝content impression で要素可視を測る（heatmap/LPO 寄りの機能を本体に持つ＝4ベンダ目で "要素可視を測る OSS" の実在ピアが確定）**。＋AI 流入の一級チャネル化（GA4 5/13・Matomo 5.5.0・Plausible 横断・サーバ側 referrer/UTM 分類）。
- **位置づけ（テーマローテーション）**：第133回(ビート3/発見面)からローテし、ビート2「OSS計測の内部実装」の4ベンダ目 Matomo を raw 直読（直近 B2=124/126/128/130/132 の鉱脈の続き・新 OSS）。起源掘り=origins.md #134（なぜ 1×1 画像ピクセル GET が計測最古の送信手段か・なぜ今も最後の砦として残るか）。数字は作らない。コード無変更＝実装とQAはメイン領分。

---

## 追加観点（2026-12-25・目付第135回巡回からの還流）＝ビート3「決断面の移動」＝発見面（検索・Daily top trends）が「店主の行動」でなく「プラットフォームの時計」で開く＝検索有効化＝Reflected+30日の第31日9:00 JST(±1〜2h)で自動ON／更新の自動公開＝Approved+30日 同時刻＝P28（決断面プラットフォームとの計測契約サイレント破断）の“時刻トリガー”未マップfacet・新種P番号なし（コード無変更）

**前提**：以下は実装照合表（P0-P3済）・P5・P6・P7・P8・P9（人の束ね）・P10・**P11（決断面surface）**・P12・P13・…・**P28（決断面プラットフォームとの計測契約サイレント破断・第44原種／第51 GBPカルーセル／第117 LIFF版キル／第121 opt-out自動注入／第129 審査ゲート非対称／第133 発見面AI-curation表示文の著者移動）**とは**重複しない**。新種P番号は起こさない＝**P28 への追加観点1本**。追記前に本ファイル全読＋`Search enable`/`第31日`/`自動ON`/`Reflected`/`発見面`/`時刻トリガ`/`検索有効化` を grep し未マップを確認（dup 0件＝唯一のヒットは無関係な著者名 "Billy Grace"）。第129 P28追加観点（審査submission＝変更に再審査が要る“イベント”）・第133 P28追加観点（発見面の表示文の“内容”変更イベント＝誰が書くか）とは**別facet**＝今回は「発見面が開く“時刻”＝店主の無為をプラットフォームが“同意”と読んでクロックで実行する既定値」＝**時刻トリガーのwhen**。**コードは触っていない。** 採否・実装・QA・優先度は Daiya／メイン領分。

### 【P28 への追加観点・第135回巡回（2026-12-25）／プラットフォームの時計で発見面が自動ONになるイベント（検索有効化＝Reflected+30日の第31日9:00 JST／更新の自動公開＝Approved+30日 同時刻）を外部アンカー台帳に“日付付き”で含める＝来訪者プールに検索由来チャネルが段差状に黙って注ぎ始める上流スイッチ】新種P番号なし

- **現象（根拠URL＝clean-S・LINE 公式 docs 原典 raw 逐語直読）**：
  - (1) **Reflected ≠ 検索可能**：認証済ミニアプリは審査通過で status が "Approved"→即 "Reflected" になるが、**LINE 内で検索はまだ有効化されていない**＝利用者は検索できない。検索を開くにはコンソール「Review request」タブの **「Search enable」ボタン**を押す。
  - (2) **押さなければ自動ON**：「**Reflected になってから30日間（土日祝を含む）Search enable を有効化しなければ、第31日の午前9時(JST)に検索が自動で有効化される**」。例＝8月1日 Reflected → 8月31日 9:00 自動有効化。別注記＝「**第31日 9:00 JST の自動変更には1〜2時間の遅延があり得る**」。
  - (3) **有効化後は status が "Not yet reviewed" へ戻る**（設定変更・再申請可／ただし再審査通過＋Publish changes まで公開中アプリへ無影響）。
  - (4) **更新フローも同じ“時計”**：「"Approved" から30日間『Publish changes』を押さなければ、第31日 9:00 JST に変更が自動で公開に反映される」＝店主が何もしなくても**溜めた変更が時計で勝手に公開される**。
  - 出典: https://raw.githubusercontent.com/line/line-developers-docs-source/master/docs/en/docs/line-mini-app/submit/submission-guide/index.html.md （公開ページ＝ https://developers.line.biz/en/docs/line-mini-app/submit/submission-guide/ ＝本体接続遮断ゆえ raw 原典で裏取り＝clean-S）
- **なぜ P28 facet か（既存象限との差）**：第129 P28追加観点＝「帰属を決める設定の変更は再審査submissionとして露出する（＝予告される変更イベント）」。第133 P28追加観点＝「発見面の表示文の**内容**をプラットフォームが生成・順次反映する（＝誰が書くか＝著者）」。今回#135＝「発見面が**開く“時刻”**をプラットフォームの既定（grace-then-default-on）が握る（＝いつ開くか＝無為の既定解釈のクロック）」＝**別軸**。第44 P28原種「決断面がプラットフォーム都合で黙って変わる」の“発見面の点火タイミング”版。
- **Loku 現物との対応（born 免疫の線引き）**：`index.html` の計測スクリプト（`tick()` 342-357行／`flush()` 461-476行）・受け口 `collect` は**無傷**＝来た客を一人称・同一オリジンで素直に数えるだけ（born 免疫）。崩れるのは**因果コア `causal.mjs` の“入力の素性”**＝検索由来（オーガニック発見）流入の**立ち上がり“日”**が店主の意思決定でなく**プラットフォームの時計（Reflected+30日の第31日9:00 JST・±1〜2h／手動なら操作日）**で決まる＝来訪者プールに検索チャネルが**段差状に・予告なく**注ぎ始める見えない上流スイッチが1本増える。
- **対策案（コードは触らない・採否と優先度は Daiya/メイン領分・新種P番号なし）**：
  - **(a)【本線】** 因果の before/after 境界に**「検索有効化日・更新自動公開日」を外部アンカーとして必ず重ねる**。日付は本番から取得＝手動有効化なら操作日、放置なら Reflected+30日（第31日 9:00 JST・±1〜2h）。第129で入れた「外部アンカー台帳」「予告された変更イベントを答え合わせトリガー化」の素直な拡張＝**“時刻トリガー”エントリ型を台帳に足す**（内容変更=第133・再審査=第129 と並ぶ3つ目の型）。
  - **(b)** 第133の発見面AI-curation（Daily top trends 欄＝AI がチャネル説明からカテゴリ割当・紹介文生成・日本限定＝console-guide 原典 raw で clean-S 確定）と**同じ台帳**に載せる＝発見面は「表示文(誰が書くか)」と「点火時刻(いつ開くか)」の両方がプラットフォーム側。
- **検証方法（メイン/番人領分）**：1スタジオ目の実ミニアプリで ①検索を手動有効化したか／第31日自動ONだったか・その**日付**を本番で取得（数字・日付は目付が作らない）。②検索由来流入の立ち上がり日と直近の施策日（LP改修・広告出稿）のズレを E2E で確認＝近傍施策への誤帰属が起きうるかの負テスト。③更新の自動公開（Approved+30日）で表示/導線が店主の記憶と違う日に切り替わっていないか。
- **非重複（実装照合の要）**：**新種P番号なし**。P28（決断面プラットフォームとの計測契約サイレント破断）への追加観点＝「発見面が開く“時刻”＝店主の無為をプラットフォームが既定で解釈するクロックを外部アンカー台帳に日付付きで含める」1点のみ。第129（審査submission＝変更の露出）・第133（表示文の著者＝内容変更）とは別facet（今回は点火“時刻”のwhen）。45〜135 新種なし継続。**コードは触っていない。**

- **⚠️見廻り(lp-mimawari)へ申し送り**：発見面の表示をプラットフォームAIが生成（Daily top trends 欄＝店主でなく LINE の AI がチャネル説明からカテゴリ・紹介文を生成・日本限定）＝店主が書いていない表示文の**表示責任の所在**（景表法・特商法）。検索自動ON＝店主が意図しない露出の開始も同系。GBP 予約表示は既出（継続）。
- **⚠️番人(qa-auditor)へ申し送り**：1スタジオ目の**実検索有効化日（手動か第31日自動か）・Daily top trends 欄掲載有無**を本番確認し、因果の before/after 境界に重ねる E2E（検索由来流入段差の近傍施策への誤帰属の負テスト）。
- **⚠️物見(intel-scout)へ申し送り**："発見・流入の面をプラットフォームAIが握る"横断潮流＝LINE（検索/Daily top trends の AI 生成・検索自動ON）／AI Assistants チャネル化（GA4・Matomo・Plausible）／GBP Actions Center 改称／Safari 27.3(12/14) google.com cookie 上限緩和／`fetchLater()` 台頭（OSS 採用はまだ）。
- **位置づけ（テーマローテーション）**：第134回(ビート2/OSS計測 Matomo)からローテし、ビート3「決断面の移動」の繰越 W-129b（AI 生成＝clean-S 確定）＋新 W-135a（検索有効化の時刻ガバナンス）を消化。起源掘り=origins.md #135（なぜプラットフォームは発見面を grace-then-default-on にするか＝GPC 第131 の“既定の向きの鏡”）。数字は作らない。コード無変更＝実装とQAはメイン領分。

---

## 追加観点（2026-12-26・目付第136回巡回からの還流）＝ビート2「計測・分析技術」＝離脱送信の次世代定石 `fetchLater()` の答え合わせ（繰越 W-134a）＝WebKit 実装バグが OPEN→RESOLVED/FIXED（Nightly 着地）へ前進・ただし Safari/iOS 未出荷＝主戦場未達ゆえ休眠種 P4 継続＋640KiB 予算メモ・新種P番号なし（コード無変更）

**前提**：以下は実装照合表（P0-P3済）・**P0（離脱時フラッシュ＝visibilitychange(hidden)主＋pagehide・実装済✅）**・**P4（欠番・sendBeacon→fetchLater 置換検討＝WebKit 実装待ちの休眠種・第59回で「Safari 27 安定版未搭載＝据え置き」確定）**・**P19（sendBeacon 戻り値→fetch keepalive/分割・第18/126回）**・P20・P21・P28…とは**重複しない**。新種P番号は起こさない＝**P4／P19／P0 への追加観点1本**（fetchLater 答え合わせの状態前進＋640KiB 予算メモ）。追記前に本ファイル全読＋`fetchLater`／`P4`／`284347`／`640`／`監視メモ` を grep し、第59回（P0+P19+P4+P2・「WebKit は standards-positions 支持＋実装 bug **open**」1690行）／第134回（P19・「fetchLater() 監視メモ(b)＝OSS が採用するか watchlist 定点に追加」）と**別facet**（＝今回は「実装 bug が open→RESOLVED/FIXED へ前進」という状態の答え合わせ＋「640KiB 予算が #126 の罠を将来緩和する」乗り換え時メモ）であることを確認。**コードは触っていない。** 採否・実装・QA・優先度は Daiya／メイン領分。

### 【P4／P19／P0 への追加観点・第136回巡回（2026-12-26）／`fetchLater()` 答え合わせ＝WebKit 実装バグ #284347 が「open」→「RESOLVED/FIXED」（WebKit Nightly 着地）へ前進・ただし Safari/iOS 安定版・Tech Preview は未出荷＝主戦場未達ゆえ休眠種 P4 継続（早合点で乗り換えない）＋乗り換え時メモ＝fetchLater の 640KiB/文書 予算は #126 の ~64KiB 束ね予算の罠を将来緩和する】新種P番号なし

- **現象（根拠URL）**：
  - (1) **ブラウザ対応（S→traced・本体接続遮断で検索 trace）**：`fetchLater()` は **Chrome 135（2025-04-01 出荷）**以降で動くが、**Firefox 未対応（〜151）・Safari/iOS は Tech Preview 含め未対応（〜27）＝Baseline 入りしていない**（MDN「limited availability」）。＝**主戦場（iOS／LINE内WKWebView＝WebKit エンジン）では今も使えない**。
  - (2) **前進＝WebKit 実装バグが RESOLVED/FIXED へ**：第59回（2026-09-14）ノートは「WebKit は standards-positions で支持表明＋実装 bug **open**」と記録。本日検索では **WebKit standards-positions #85＝Support（closed）／Mozilla #703＝positive**、かつ **bugs.webkit.org #284347 が「RESOLVED/FIXED」（WebKit Nightly・P2）**＝**「支持表明だけ」→「エンジンに着地（Nightly）」へ一段前進**。ただし **利用者が触れる Safari/iOS（安定版・Tech Preview）には未出荷**。
  - (3) **OSS 計測は未採用（clean-A・raw 原典 grep 実証＝0件）**：PostHog posthog-js browser CHANGELOG（最新 **v1.467.13／2026-12-24**）・Matomo piwik.js（5.x-dev・8,175行）とも `fetchLater` 分岐は **0 件**＝両者とも離脱送信は sendBeacon＋fetch keepalive（PostHog）／XHR→sendBeacon→Image(1×1)GET（Matomo・第134回）のまま。
  - (4) **中身（clean-S・WICG explainer raw 逐語／S→traced・MDN）**：`fetchLater()` は「ページが生きている間にビーコンを**事前登録**し、Document の unload/非表示/bfキャッシュ入り、または `activateAfter` のタイムアウトでブラウザが送る」＝**離脱の“合図”を自分で捕まえる必要がない**。WICG 動機＝「**ページのライフサイクルにビーコンを送る“理想的な瞬間”が存在しない**・pagehide/visibilitychange はモバイルで問題がある」。予算は **640KiB/文書（512 top＋128 共有）**＝sendBeacon/fetch keepalive の **~64KiB 束ね予算（起源#126）**の約10倍。
  - 出典: https://caniuse.com/mdn-api_window_fetchlater ／ https://github.com/WebKit/standards-positions/issues/85 ／ https://bugs.webkit.org/show_bug.cgi?id=284347 （本体 curl 000=接続遮断・RESOLVED は検索 trace・断定しない） ／ https://raw.githubusercontent.com/WICG/pending-beacon/main/README.md ／ https://raw.githubusercontent.com/PostHog/posthog-js/main/packages/browser/CHANGELOG.md ／ https://raw.githubusercontent.com/matomo-org/matomo/5.x-dev/js/piwik.js
- **なぜ P4／P19／P0 facet か（既存との差・答え合わせ＝誇張しない）**：第59回 P4＝「Safari 27 安定版 fetchLater 未搭載＝sendBeacon 据え置き（bug open）」。第134回 P19＝「fetchLater() 監視メモ＝OSS が採用するか watchlist 定点に追加」。今回#136＝**(a) 実装 bug が open→RESOLVED/FIXED（Nightly 着地）へ前進したという“状態の答え合わせ”**＋**(b) 640KiB 予算が #126 の罠を将来緩和するという“乗り換え時メモ”**＝**新発見でなく版・状態の前進を記録**（新種 P 番号なし）。
- **Loku 現物との対応（born 免疫の線引き）**：`index.html` flush() 461-476行＝**visibilitychange(hidden) 主＋pagehide フォールバック**で `navigator.sendBeacon`（`fetchLater`・`keepalive` 不使用・FLUSH_ENDPOINT は相対=同一オリジン）。現物 grep `fetchLater` ＝**0 件**。Loku のペイロードは**単一同一オリジン JSON（箱 約10個）**＝64KiB をはるかに下回る＝**#126 の予算の罠には born 免疫**（640KiB の恩恵は“量”としては不要）。
- **対策案（コードは触らない・採否と優先度は Daiya/メイン領分・新種P番号なし）**：
  - **(a)【休眠継続・不変】** 離脱送信は `fetchLater()` 等の**“Safari 未出荷API”へ早合点で乗り換えない**（乗り換えれば主戦場 iOS で離脱データが丸ごと消える）。**P4 の再開トリガー＝「WebKit が Safari 安定版/Tech Preview に `fetchLater()` を出荷」**（＝第35回 GPC 早期警報と同じ“条件節を書いて発火を待つ”型）。本日は「Nightly 着地」までで**出荷ではない**＝休眠継続。
  - **(b)【乗り換え時メモ】** WebKit が出荷したら、Loku が `fetchLater()` へ移る価値は**“容量（640KiB）”でなく“撃つ瞬間の確実性（合図非依存）”の側**にある＝現行 flush は今も visibilitychange/pagehide という**モバイルで鳴り損なう合図に依存**（第68回=visibilitychange 単独で実測39%取りこぼし／第106回=OS はアプリ終了時にコードを走らせない／P0 末尾スライス=W-130b）。`fetchLater()` の「生きているうちに予約＝合図が鳴らなくても送る」モデルはこの構造的取りこぼしの解＝**P0 末尾スライス取りこぼしへの次世代選択肢**として台帳に明記。
  - **(c)** P19 本体（sendBeacon 戻り値を見て分割/非keepalive フォールバック）は第126回処方のまま不変（採否は Daiya・Loku は同一オリジン JSON ゆえ発火はまれ）。
- **検証方法（メイン/番人領分）**：①現物 grep `fetchLater|Background Sync|registerSync` が **0件**の回帰（未搭載API前提の実装になっていないこと）。②主戦場 LINE 内 WKWebView で `visibilitychange(hidden)` → flush → `collect` 到達の正テスト（pagehide 非発火でも救えるか）。③WebKit が Safari に `fetchLater()` を出荷したら P4 再開＝E2E で合図非依存の離脱送信を比較（取りこぼし率低下の実量＝**数字はメインが測る・目付は作らない**）。
- **非重複（実装照合の要）**：**新種P番号なし**。P4（sendBeacon→fetchLater 置換検討・休眠種）／P19（sendBeacon 堅牢化）／P0（二段発火＋sendBeacon・実装済✅）への追加観点＝「fetchLater 答え合わせ（bug open→RESOLVED/FIXED・Nightly 着地だが Safari 未出荷）＋OSS 未採用（raw 0件）＋640KiB 予算が #126 の罠を将来緩和する乗り換え時メモ」。第59回（bug open）・第134回（fetchLater 監視メモ）とは別facet（状態の前進＋予算メモ）。45〜136 新種なし継続。**コードは触っていない。**

- **⚠️番人(qa-auditor)へ申し送り**：離脱送信の正テスト＝主戦場 LINE 内 WKWebView で `visibilitychange(hidden)` 発火→`collect` 到達（pagehide 非発火でも救えるか）。**`fetchLater()` は Safari 未搭載＝E2E で `window.fetchLater` が undefined を前提に「未搭載API前提の実装になっていない」ことの回帰**（現物 grep `fetchLater` 0件の回帰）。P0 末尾スライス取りこぼし（W-130b）の実損失量は実データで（数字はメインが測る）。
- **⚠️物見(intel-scout)へ申し送り**：「計測のためだけの機構は主要ブラウザ（とくに主戦場 WebKit）で後回し／サーバ側で間に合わせる」という業界の慢性構造＝`fetchLater()`（WebKit Nightly 着地だが Safari 未出荷）／Background Sync（iOS 非搭載・第52回）／AI Assistants チャネル化（GA4・Matomo・Plausible＝サーバ側 referrer/UTM 分類）。離脱送信APIの“預け方”進化史（同期XHR→sendBeacon→fetchLater）は origins.md #136 に記録。
- **位置づけ（テーマローテーション）**：第135回(ビート3/決断面=LINE 発見面の時刻ガバナンス)からローテし、ビート2「計測・分析技術」の繰越 W-134a（`fetchLater()` 答え合わせ・B2 第一候補）＋ W-134b（Matomo content impression 再評価=scroll+任意タイマー・clean-A）を消化。起源掘り=origins.md #136（なぜ離脱予算は飛び込み sendBeacon では ~64KiB・予約 fetchLater では 640KiB か＝起源#126 の“符号の鏡”）。数字は作らない。コード無変更＝実装とQAはメイン領分。

---

## 追加観点（2026-12-27・目付第137回巡回からの還流）＝ビート1「計測精度の敵（主戦場）」＝離脱送信の世代交代が主戦場エンジン WebKit の試験版に乗った＝Safari Technology Preview 258（macOS）で `unload` イベントが「削除」され、同リリースで `fetchLater()` が「追加」された（繰越 W-136a 答え合わせ）＝(A)P4（sendBeacon→fetchLater 置換検討・休眠種）の段差を更新／(B)P0（離脱時 flush＝unload 不使用）の born 免疫を WebKit 公式削除が裏打ち／(C)P19（離脱送信トランスポート据え置き）。いずれも**新種 P 番号は起こさない**（45〜137 継続）。**コードは触っていない。** 採否・優先度・実装・QA は Daiya／メイン領分。追記前に本ファイル全読＋`unload`／`fetchLater`／`P0`／`P4`／`284347`／`STP`／`Technology Preview` を grep し、第136回（P4/P19/P0・1690行群＝「bug RESOLVED/FIXED＝Nightly 着地だが Safari/iOS 安定版・TP 未出荷」3566行）／第60回系（P0・bfキャッシュ適格と unload 不使用・origin #60）と**別facet**（＝今回は「TP macOS 出荷＝段差の“次の一段”」＋「unload の WebKit 公式削除＝born 免疫の外部裏打ち」）であることを確認済。

### 【P0／P4／P19 への追加観点・第137回巡回（2026-12-27）／W-136a 答え合わせ＝`fetchLater()` が Safari Technology Preview 258（macOS）に出荷・同リリースで `unload` イベントが削除＝離脱送信の世代交代が主戦場エンジン（WebKit）の試験版に到達・ただし安定版 Safari 27.3／iOS・WKWebView（主戦場）には未到達ゆえ休眠種 P4 は継続（iOS 到達まで乗り換えない）＋`unload` 公式削除が現物 flush() の unload 不使用設計（462行）の born 免疫を裏打ち】新種P番号なし

- **現象（答え合わせ＝clean-S・Apple 公式リリースノート原典 `.md` を WebFetch 直読・逐語）**：
  - (1) **`fetchLater()` が Safari Technology Preview 258（macOS）に出荷**＝STP 258 Release Notes の **Web API › New Features** に「Added support for the `fetchLater()` API and `FetchLaterResult`.（326776@main）」。Overview＝「available for download for macOS Golden Gate and macOS Tahoe」＝**macOS 用の試験版のみ・iOS/iPadOS 対象外**。第136回「WebKit 実装バグ #284347＝RESOLVED/FIXED（Nightly 着地）」から**「TP 出荷(macOS)」へ一段前進**。
  - (2) **`unload` イベントが削除**＝同 STP 258 の **Web API › Deprecations** に「Removed support for the `unload` event.（326144@main）（191974522）」＝WebKit が `unload` を非推奨に留めず**撤去**（macOS 試験版）。
  - (3) **安定版・iOS は未到達（原典直読で確認）**＝**Safari 27.3 Release Notes（2026-12-14 リリース・iOS 27.3／iPadOS 27.3／macOS 含む）に `unload` 削除も `fetchLater()` 追加も記載なし**＝**主戦場（iOS/WKWebView）未達**。caniuse/web-features-explorer も Safari・iOS は fetchLater「未対応」のまま（bug #284347 リンク）。
  - 根拠URL（clean-S・原典直読）：STP 258＝ https://developer.apple.com/documentation/safari-technology-preview-release-notes/stp-release-258 ／ Safari 27.3＝ https://developer.apple.com/documentation/safari-release-notes/safari-27_3-release-notes （2026-12-27 WebFetch 200 到達確認）。ブラウザ対応＝S→traced：caniuse `mdn-api_window_fetchlater`／web-features-explorer `fetchlater`。業界潮流＝S→traced：developer.chrome.com「Deprecating the unload event」（Chrome 廃止完了・visibilitychange 推奨）。

- **段差で読む（第136回 teaching の継続＝"どの段階まで進んだか"を読む）**：`fetchLater()` の到達＝**Chrome 135 出荷(2025)→WebKit 支持表明→実装バグ RESOLVED/FIXED＝Nightly 着地(#136)→<STP 258＝Tech Preview 出荷・macOS(#137 本日)>→[安定版 Safari 未]→[iOS/WKWebView=主戦場 未]**。W-136a 発火条件「WebKit が Safari 安定版/TP に出荷」は**"TP(macOS)"で一部成立・"主戦場(iOS)"は未成立**。`unload` 削除も同じく**TP macOS のみ・安定版/iOS 未到達**＝WebKit の方向は確定（試験版に載った）が主戦場降下はこれから。

- **現物との突き合わせ（Loku＝born 免疫の根拠）**：`index.html` flush() 461-476行＝**visibilitychange(hidden) 主＋pagehide フォールバック＋`navigator.sendBeacon`**。**462行に「beforeunload/unload はモバイルで壊滅するため使わない」と明記**＝現物 grep `unload`／`fetchLater` ＝離脱経路に**0件**。→(a) `unload` の WebKit 公式削除は、Loku が既に `unload` 不使用である設計を**外部から裏打ち**（"避けていた"が"そもそも消える"へ）＝回帰項目「離脱経路に unload/beforeunload を足さない」の根拠が機構（モバイル不発）＋公式方針（WebKit 削除）の二本立てに。(b) `unload` 不使用は bfキャッシュ適格の維持でもある（origin #60）＝P7（bfキャッシュ復帰計上）の前提「Loku が冷凍適格を保てている」を外部からさらに強める。(c) `fetchLater()` は主戦場 iOS 未搭載ゆえ Loku は sendBeacon 据え置きが正解（#136 と同じ・OSS も未採用）。

- **対策案＝P0／P4／P19 への追加観点（コードは触らない・採否は Daiya／メイン領分・新種P番号なし）**：
  - **(a)【P4・休眠継続・不変】** 離脱送信を `fetchLater()` 等の**"iOS 未出荷API"へ早合点で乗り換えない**（乗り換えれば主戦場 iOS で離脱データが丸ごと消える）。**P4 の再開トリガーを段差で精緻化＝「WebKit が Safari 安定版、さらに iOS/WKWebView に `fetchLater()` を出荷」まで待つ**（TP macOS は"前触れ"として段差記録・発火ではない）。第35回 GPC 早期警報と同じ"条件節を書いて発火を待つ"型。
  - **(b)【P0・born 免疫の裏打ち・運用規律の明文化】** 離脱送信は現行の `visibilitychange(hidden)`＋`pagehide`＋`sendBeacon`（unload/beforeunload 不使用）を維持＝WebKit が `unload` を削除する方向と整合。将来 iOS に削除が降りても Loku は無変更で生存＝"先回りできていた"ことを台帳に明記。
  - **(c)【乗り換え時メモ・不変】** 将来 iOS/WKWebView が `fetchLater()` を出荷したら、Loku が移る価値は**"容量(640KiB／#126 born 免疫)"でなく"撃つ瞬間の確実性（合図非依存）"の側**＝現行 flush は visibilitychange/pagehide という**モバイルで鳴り損なう合図に依存**（第68回=visibilitychange 単独で実測39%取りこぼし／第106回=OS はアプリ終了時にコードを走らせない／P0 末尾スライス=W-130b）＝`fetchLater()` の"生きているうちに予約"モデルはこの構造的取りこぼしの解。

- **検証方法（メイン/番人領分の回帰）**：①現物 grep `unload|beforeunload` が離脱経路に**0件**の回帰（`pagehide`/`visibilitychange` のみ）。②現物 grep `fetchLater|Background Sync|registerSync` が**0件**の回帰（iOS 未搭載API前提の実装になっていないこと）。③主戦場 LINE 内 WKWebView で `visibilitychange(hidden)`→flush→`collect` 到達の正テスト（pagehide 非発火でも救えるか）。④WebKit が iOS/WKWebView に `fetchLater()` を出荷したら P4 再開＝E2E で合図非依存の離脱送信を比較（取りこぼし率低下の実量＝**数字はメインが測る・目付は作らない**）。

- **根拠URL（clean-S＝原典直読）**：Safari Technology Preview 258 Release Notes（`unload` 削除＋`fetchLater()` 追加が同居） https://developer.apple.com/documentation/safari-technology-preview-release-notes/stp-release-258 ／ Safari 27.3 Release Notes（安定版・両方の記載なし＝未到達を確認） https://developer.apple.com/documentation/safari-release-notes/safari-27_3-release-notes ／ 業界潮流（S→traced）：developer.chrome.com「Deprecating the unload event」。起源＝origins.md #137（なぜ `unload` は非推奨に留まらず削除まで進むか＝代替が出揃ってはじめて廃止できる＝起源#60 の縦掘り・終着点）。

- **非重複（実装照合の要）**：**新種P番号なし**。P4（sendBeacon→fetchLater 置換検討・休眠種）／P0（二段発火＋sendBeacon・unload 不使用・実装済✅）／P19（sendBeacon 堅牢化）への追加観点＝「W-136a 答え合わせ＝fetchLater が STP 258(macOS TP)出荷＝段差の次の一段・ただし iOS 未達ゆえ P4 休眠継続＋unload の WebKit 公式削除が born 免疫を裏打ち」。第136回（bug RESOLVED/Nightly 着地・TP 未出荷）とは別facet（TP macOS 出荷＝次の段＋unload 削除）。第60回系（pagehide 発明・bfキャッシュ適格）とも別facet（今回は unload"削除"の段階）。45〜137 新種なし継続。**コードは触っていない。**

- **⚠️番人(qa-auditor)へ申し送り**：離脱送信回帰に「unload/beforeunload を離脱経路に足さない」を**WebKit 公式削除（STP 258）という新根拠付き**で明記（モバイル不発＋公式方針の二本立て）。`fetchLater()` は iOS/WKWebView=主戦場 未搭載＝E2E で `window.fetchLater` が undefined を前提に「未搭載API前提の実装になっていない」ことの回帰（現物 grep `fetchLater` 0件の回帰）。主戦場 LINE 内 WKWebView で visibilitychange(hidden)→collect 到達の正テスト。P0 末尾スライス取りこぼし（W-130b）の実損失量は実データで（数字はメインが測る）。

- **⚠️物見(intel-scout)へ申し送り**：WebKit が STP 258 で離脱送信の"世代交代"を宣言＝最古の `unload` 削除と最新の `fetchLater()` 追加が同じリリースに同居＝業界の離脱送信APIが「イベント依存（unload→pagehide→visibilitychange）」から「予約（fetchLater）」へ。Chrome は `unload` 廃止完了済み＝主要2エンジン同方向。離脱送信APIの"預け方"進化史は origins.md #5/#126/#136/#137 に記録。

- **位置づけ（テーマローテーション）**：第136回(ビート2/計測技術=`fetchLater()` 答え合わせ=W-134a)からローテし、ビート1「計測精度の敵（主戦場）」=離脱送信の世代交代（繰越 W-136a 答え合わせ）を消化。B1 は第131回(GPC)以来5巡回ぶり。起源掘り=origins.md #137（なぜ `unload` は削除まで進むか＝代替が出揃ってはじめて廃止できる＝#60 の縦掘り・終着点）。数字・日付は作らない（iOS 削除日・fetchLater iOS 出荷日＝未取得で空欄）。コード無変更＝実装とQAはメイン領分。

## 追加観点（2026-12-28・目付第138回巡回からの還流）＝ビート3「決断面の移動」＝第23回(ai_answer)・第4弾(RwG/gbp_rwg/母数欠落)の“答え合わせ＝証拠格上げ”＝「夏に全米展開」と早期警報した AI予約代行が Loku 主戦場=日本に着地＋施術系+AI自動電話の米国出荷(既定オプトイン)＝新種P番号なし（コード無変更）

**前提**：以下は**新規P番号を起こさない**。既存の P11（決断面 surface）・P5（reach_path）・第2弾(`ai_answer`)・第3弾(`ig_dm`)・**第4弾(`gbp_rwg`/RwG/母数欠落)** の**証拠格上げ（答え合わせ）**であり、実装照合表（P0-P3済）・P0〜P28 のどれとも新種として重複させない。**追記前に本ファイルの第23回(ai_answer・622-634行付近)・第4弾(RwG/gbp_rwg・761-777行付近)を再読し、`Ask Maps`/`AI Mode`/`Reserve with Google`/`gbp_rwg`/`agentic` を grep して既マップを確認済**＝今回は「新しい観点」でなく**「予測(Google I/O 2026=夏に全米展開)が実装で裏打ちされた段階前進＝自市場(日本)への着地＋施術系+AI自動電話の実出荷」の答え合わせ**を記録する（目付 learnings 第138「飽和テーマは新種でなく証拠格上げに畳む」）。**コードは触っていない。** 採否・実装・QA・優先度・外部API突合は Daiya／メイン／見廻り領分。格付けは**全て B（Google一次 blog.google/support.google.com/developers.google.com は本セッションのネットワーク許可外で ENOTFOUND・403 connect_rejected を実証＝WebSearch スニペット trace・数字/日付はスニペット準拠で目付は作らない）**。

### 【第23/第4弾 証拠格上げ・第138回巡回（2026-12-28）／AI予約代行が主戦場=日本に着地＋施術系+AI自動電話の米国出荷(既定オプトイン)＝外部アンカー台帳に載せる確定日付と pending トリガーの供給＋gbp_rwg「真っ暗天井」の電話facet】新種P番号なし

- **答え合わせ（段階前進・B・スニペット trace）**：第23回は `ai_answer`、第4弾は RwG/`gbp_rwg` を **Google I/O 2026（2026-05-19）の「夏に全米展開」という予測ベース**で還流していた。本日その**実装・日本着地**を確認＝予測が裏打ちされた。
  - **(a) AIモード・レストラン予約＝日本解禁 2026-11-06**（ぐるなび・一休・ebica 連携）。フロー＝AIが複数予約サイトの空席を横断確認→候補提示→**客が予約ページへ遷移して自分で確定**（＝第4弾 `gbp_rwg` の「Google内完結」の手前段＝“AIが候補を絞り、確定だけ外部ページ”のハンドオフ型。真っ暗天井の一歩手前＝来訪はするが entry_query/referrer は Google系AI面 or 空＝入口ブラインド拡大）。
  - **(b) Ask Maps（マップに相談）＝日本提供 2026-08-06**（基本機能・食品注文/ホテルはパートナー側完結）。
  - **(c) Ask Maps 施術/サービス予約＋AI自動電話＝米国先行 2026-11-16・日本未達**（美容/ペットケア/自動車/住宅修理＝ピラティスの隣）。**本人に代わってAIが店へ電話**し空き枠を確認。**店は既定オプトイン**（Business Profile を持つだけで対象）・**Business Profile から随時オプトアウト可**・**選定ロジックは非公開**。
- **現物確認（目付が grep・過剰批判しない）**：第4弾で特定済の `POST /api/attn/booking`（app.mjs 429-435行＝`{friend_id}` のみ・surface/reach_path 無し）・reach_path enum（`lp/richmenu/miniapp_tab/ai_answer/ig_dm/gbp_rwg/unknown`）は不変。本日の新事実は**その enum にも注記にも無い“電話facet”**＝**(c)のAI自動電話による予約は、Google の AI がかけた電話として店に着信→店が受電→予約成立**ゆえ、デジタル痕跡が**一切残らない**（referrer すら無い＝`gbp_rwg` の「LPレコードが存在しない真っ暗天井」より更に暗い＝**通常の電話予約と区別不能**）。しかも**既定オプトイン**ゆえ店主の意思と無関係に黙って始まる。
- **追加観点（新種P番号なし・第4弾の未埋め象限に1点・採否はDaiya/メイン）**：
  - **① 外部アンカー台帳に“確定日付”を供給する（第4弾②「正直な注記」の発火トリガー化）**：第4弾で入れた「予約実数とLP来訪起点予約数の乖離を“異常”でなく“AI経由（測れない天井）”と注記」の運用ラベルに、**実際の外部アンカー日付**を載せられるようになった＝(a)AIモード・レストラン予約 日本=2026-11-06／(b)Ask Maps 日本=2026-08-06。causal.mjs の before/after 境界にこれらを外部アンカーとして重ね、近傍施策（LP改修・季節要因）への誤帰属を切り分ける余地を記録。**日付はスニペット準拠・本番の実影響日はメイン領分・数字は作らない。**
  - **② pending トリガー（W-138a）を台帳に先回り登録する**：**Ask Maps 施術/AI自動電話の“日本到達日”**は未達（米国先行）＝**到達が確認できたら台帳に「AI電話 日本到達日」を登録**する欄を先に用意（第35 GPC/W-136a と同じ“条件節を書いて発火を待つ”型）。既定オプトインゆえ**店主は開始日を知らない**＝印が無いと予約増を「集客成功/失敗」と誤読する。
  - **③ gbp_rwg「真っ暗天井」に電話facet を1点追記**：reach_path の `gbp_rwg`（Google内完結・LPレコード無し）の説明に、**「AIのかけた電話経由の予約＝通常の電話予約と区別不能・referrer すら無い・既定ONで黙って始まる」を“最も暗い天井”の実例**として注記（新しい enum 値は足さない＝`gbp_rwg` or `unknown` で正直にラベリングのまま・件数率は後方互換）。
- **非重複（実装照合の要）**：**新種P番号なし**。第23回(`ai_answer`＝AI回答面からLP着地)・第27回(`ig_dm`)・第4弾(`gbp_rwg`＝RwG/Google内完結)の**証拠格上げ**＝「予測→日本着地（日付確定）＋施術系+AI自動電話の米国出荷（既定オプトイン）＋電話facet」の3点のみ。45〜138 新種なし継続。**コードは触っていない。**
- **根拠URL（B・一次全未達＝ENOTFOUND/403 実証・WebSearch スニペット trace）**：
  - Ask Maps 日本＝blog.google/intl/ja-jp/products/connect-communicate/japanese-ask-maps（一次・ENOTFOUND 未達）／9to5google 2026-08-06 https://9to5google.com/2026/08/06/google-ask-maps-global/
  - AIモード・レストラン予約 日本解禁 2026-11-06＝jetstream https://jetstream.blog/2026/11/06/google-search-ai-mode-restaurant-booking-japan-rollout/ ／ smartwatchlife（ぐるなび・一休・ebica）https://www.smartwatchlife.jp/88905/
  - Ask Maps 施術/AI自動電話 米国 2026-11-16・既定オプトイン＝ghacks 2026-11-17 https://www.ghacks.net/2026/11/17/google-maps-ask-maps-can-now-call-businesses-and-book-appointments-for-you/ ／ Search Engine Journal https://www.searchenginejournal.com/google-ask-maps-appointments-business-calls/597678/ ／ support.google.com/business/answer/7690269（automated calls/opt-out・403 未達）
  - RwG/Actions Center local-services＋conversion tracking＝developers.google.com/actions-center/verticals/local-services（403 未達・第4弾で既出）
  - 現物＝app.mjs 429-435行（booking＝面/到達路ブラインド）・283-288行（entry_query/entry_pos）／measurement-hardening-notes 第23回(ai_answer)・第4弾(gbp_rwg)／origins.md #138（なぜ AI電話は店を既定オプトインで始めるか＝consent-by-presence）。
- **優先度**：**中**（第4弾の優先度を据え置きつつ“自市場=日本に着地した”ぶん監視価値が上がる）。器は第4弾で入れた外部アンカー台帳＋正直な注記の素直な拡張＝実装は軽い。**新種P番号なし＝第23/第4弾への証拠格上げ（確定日付＋pending トリガー W-138a＋電話facet）1本（45〜138継続）。コードは触っていない。採否・優先度・実装・QA・外部API突合は Daiya／メイン／見廻り領分。**

## 追加観点（2026-12-29・目付第139回巡回からの還流）＝ビート2「計測・分析技術」＝第123回「AIフェッチの3分類」の証拠格上げ＝一流OSS計測SDK PostHog が bot名簿に「AIクローラ＋人起点フェッチ」を用途別に明示ブロック（本日 clean-A raw）／現物 `BOT_UA_RE` の catch/miss 実測マトリクス＋JS実行の例外 `Google-NotebookLM`・新種P番号なし（コード無変更）

**前提**：以下は**新規P番号を起こさない**＝第44回P28以来の新種なし継続（45〜139）。既存 **P2（bot/クローラを collect 受け口で除外＝UA＋挙動）** と、とりわけ **第123回（2026-12-09）「AIフェッチの3分類＝人起点フェッチ(`ChatGPT-User`/`Claude-User`/`Perplexity-User`)は“弾くノイズ”でなく需要相関の中間種／`OAI-AdsBot`／robots.txt exempt」ブロック（本ファイル上部・第123回還流）** への**追加観点＝実装実例による証拠格上げ**。追記前に本ファイルを全読し `grep -niE "chatgpt-user|claude-user|perplexity-user|mistralai|user.?triggered|notebooklm|DEFAULT_BLOCKED|posthog"` を実施＝**(i) `ChatGPT-User` の人起点＝需要サイン再分類・(ii) `OAI-AdsBot`・(iii) robots.txt exempt は第123回で既収録**だが、**(a) 一流OSS計測SDK（PostHog）が共有bot名簿に「AIクローラ＋人起点フェッチ」を用途別に明示ブロックとして codify した実コード実例（本日2026-12-29・clean-A raw）／(b) 本日時点の正確なUA語彙（`claude-searchbot`/`mistralai-index`/`mistralai-training`/`mistralai-user`/`oai-searchbot` を含む完全列挙）／(c) 現物 `BOT_UA_RE` の catch/miss 実測マトリクス／(d) JS実行の例外 `Google-NotebookLM`（人起点フェッチも一枚岩でない）、の4点は未記述**であることを確認。**コードは触っていない。** 採否・優先度・実装・QAは Daiya／メイン領分。

### 【P2 への追加観点・第139回（2026-12-29）／第123回「AIフェッチ再分類」の証拠格上げ＝競合実コード codify＋UA語彙の確定＋現物 catch/miss 実測＋NotebookLM 例外】新種P番号なし

- **現象①（clean-A＝原典raw直読）＝一流OSS計測SDK が本日 codify**：posthog-js の `CHANGELOG.md` が `v1.467.13`（2026-12-24）→**`v1.467.16`（本日2026-12-29）**へ前進。うち **#6403**「Recognize Claude, Perplexity and Mistral crawlers and **user-triggered fetchers** in bot detection.」。共有名簿 `packages/core/src/utils/bot-detection.ts` の `DEFAULT_BLOCKED_UA_STRS` に逐語で **`// AI crawlers and user-triggered fetchers`** の節が立ち、**クローラ**（`gptbot`/`oai-searchbot`/`perplexitybot`/`claudebot`/`claude-searchbot`/`mistralai-index`/`mistralai-training`）と**人起点フェッチ**（`chatgpt-user`/`perplexity-user`/`claude-user`/`mistralai-user`）を**同じ名簿に並べて除外**。＝第123回が **OpenAI 公式botドキュメントの“読み”** で立てた「AIフェッチの3分類」が、**競合の実コード（出荷された分類器のUA名簿）という外部実装で裏打ち**された（＝机上論でなく定石化）。
  - 補強（A→traced）：PostHog Docs「Bot and traffic detection」＝人起点フェッチを `ai_assistant`（real-time, user-facing AI）という**独立クラス**に置く（＝第123回「別クラス＝需要サイン」と整合・“黙って一緒くたに消さない”方向）。
- **現象②（目付が node で実測）＝現物 `BOT_UA_RE` の catch/miss マトリクス**：`handoff-demo/app.mjs` 19行 `BOT_UA_RE = /(bot|crawler|spider|scrapy|headlesschrome|puppeteer|playwright|phantomjs|python-requests|selenium)\b|curl\/|wget\//i` に PostHog の新語彙を当てた実測＝
  - **CAUGHT（汎用 `bot` 語で取りこぼさない）**：`gptbot`／`oai-searchbot`／`perplexitybot`／`claudebot`／`claude-searchbot`（いずれも末尾 `bot` が `\b` 境界で合致）。
  - **MISS（"bot" の語を含まず素通り）**：**`chatgpt-user`／`claude-user`／`perplexity-user`／`mistralai-user`（人起点フェッチ4種）＋`mistralai-index`／`mistralai-training`**。
  - ＝第123回 line1816/1821「`ChatGPT-User` は現状非該当」を**完全な欠落リストに拡張**（＝第123回(a)「人起点を別ラベルで数える」を実装する時に足すべきUAの実体）。
- **現象③（A→traced・複数独立実測の大勢）＝JS実行の地図は人起点フェッチで割れる**：server-log 実測（RESONEO 2026-01・Vercel/MERJ・late-2026 Tygart 22.5万行）で `ChatGPT-User`/`Claude-User`/`Perplexity-User` は**生HTMLを1回取るだけでJS非実行**が大勢＝**loku-attn.js の `tick()`/`flush()`→collect を踏まない＝計測核 born 免疫**（第70回・origin#70 の結論が人起点フェッチにも及ぶ再確認）。**ただし例外＝`Google-NotebookLM` は利用者指定URLに対し“完全な headless ブラウザ”として描画する**報告＝**人起点フェッチも一枚岩でない**＝描画する型は collect に到達しうる。
- **現物確認（目付grep・過小/過剰評価しない）**：(1) 計測核は `index.html` の inline `<script>`（本番 同一オリジン loku-attn.js）＝JS非実行の人起点フェッチは `tick()`(342行)も `flush()`→collect(469-476行)も踏まず **born 免疫**。(2) `BOT_UA_RE`(19行) は上記 MISS 群を素通り（現象②）。(3) 現状 collect は汚れない（JS非実行ゆえ不在）＝**因果/レポートの数字は直接は狂わない**。姿を見せるのはWebサーバ生ログの `GET index.html` 行だけ（第123回結論の再確認）。
- **対策案（新機構でなく P2／第123回(a)(b)の名簿を本日語彙で更新。実装・採否・優先度は Daiya／メイン領分・コードは触っていない）**：
  - **(a)【名簿の実体を確定】**第123回(a)「人起点フェッチを `ai_fetch_demand`（需要サイン候補）として自律クローラと別ラベルで件数可視化（黙って消さない）」を実装する“なら”、照合語彙は本日時点で **`chatgpt-user`/`claude-user`/`perplexity-user`/`mistralai-user`（人起点）＋`gptbot`/`oai-searchbot`/`perplexitybot`/`claudebot`/`claude-searchbot`/`mistralai-index`/`mistralai-training`（自律）**（PostHog 共有名簿 clean-A に準拠・大文字小文字無視）。入口で“分けて数える”＝line1821「弾くUA追記候補」を“用途別に数える”へ一段進める。
  - **(b)【描画する人起点フェッチの最後の砦は挙動層】**`Google-NotebookLM` のような**描画する（JS実行する）人起点フェッチ**は UA 名簿（上記a）を素通りしても collect に到達しうる＝守りは第3層 `suspect_bot`（滞在0/スクロール0/高密度＝line610既出）。UA分類は入口の粗い網、挙動が最後の砦、の二段を維持（第123回・line610の再確認）。
- **検証方法（負のテスト・番人/メイン領分・P2/第123回群と同群）**：①`User-Agent: ChatGPT-User/1.0`・`Claude-User`・`MistralAI-User`・`MistralAI-Index` で index.html を GET しても **collect は 0 件（born免疫の後方互換）**／②将来サーバーサイドhit集計を足す場合、これらUAが `ai_fetch_demand`（人起点）/`crawler`（自律）隔離カウンタに分かれて入り**来訪・CVR分母に混ざらない**か／③`Google-NotebookLM` 風の描画フェッチ（headless・JS実行）を注入し、UA名簿を素通りしても **`suspect_bot`（滞在0/スクロール0）で隔離され実名導線・因果分母に乗らない**か。**数字は実測で出す＝ここで作らない。**
- **優先度**：**中〜低**＝Lokuは計測核born免疫ゆえ現状の数字は汚れない（低）。ただし**(a)将来サーバーサイド計測を足した時の分母汚染リスク、(b)描画する人起点フェッチ（NotebookLM系）の増加、(c)需要サインとして読み得る価値**ゆえ中。実装・QA・採否は Daiya／メイン領分。**コードは触っていない。**
- **非重複（実装照合の要）**：**新種P番号なし**。P2＋第123回ブロック（AIフェッチ3分類・OAI-AdsBot・robots.txt exempt）＋line502（自律クローラborn免疫）＋line610（エージェンティックブラウザ＝挙動層）＋line1816/1821（`ChatGPT-User` 命名＝弾くUA候補）を grep＋全読。**追加は4点のみ＝(a) PostHog が本日 codify した実コード実例（第123回の“読み”の証拠格上げ）／(b) 本日時点の完全UA語彙（`claude-searchbot`/`mistralai-index/training/user`/`oai-searchbot` を含む）／(c) 現物 `BOT_UA_RE` の catch/miss 実測マトリクス／(d) JS実行の例外 `Google-NotebookLM`**。第123回の3分類・命名・robots.txt exempt は重複させない。第44回P28以来**新種なし継続（45〜139）**。
- **⚠️物見（intel-scout）へ申し送り**：AIアクセスの「JS実行か否か」地図が人起点フェッチで割れ始めた（`*-user`＝生HTML大勢／`NotebookLM`＝描画）＝AI referral/fetch 研究の継続鉱脈。OSS計測 CHANGELOG raw（posthog-js/matomo/plausible）は接続遮断の迂回窓として裏取り確実。
- **⚠️番人（qa-auditor）へ申し送り**：上記検証方法①〜③を P2 テスト群へ（特に③の NotebookLM 風描画フェッチの挙動層隔離の負のテスト）。
- **位置づけ（テーマ＝ビート2「計測・分析技術」＝宿題#1「B3(138)の次ゆえ B1/B2 から B2」の消化）**：離脱送信(P0/P19)系は飽和ゆえ主役化せず、**OSS計測SDKのbot分類器という“計測堅牢化テク”facet**を主役化。既出の第123回を**重複させず“4点だけ”足す**還流（第117/119/121/123/124と同じ“既存家族の未埋め象限に絞る＋証拠格上げ”型）。起源掘り#139（なぜAIベンダーは自分のアクセスを用途別UA名に割って名乗るか＝名前=用途別の許可スイッチ）が本観点の「弾くより用途で読み分ける」根拠を供給。採否/実装/QA は Daiya／メイン領分。**新種P番号なし（45〜139継続）・コード無変更。**

## 追加観点（2026-12-30・目付第140回巡回からの還流）＝ビート1「計測精度の敵（主戦場）」＝SPAソフトナビの離脱送信点欠落（第96回/#96）に対し、検知手段 Navigation API の **precommit（コミット前）ハンドラ＋`NavigationTransition.to` が安定版 Safari 27.3＝iOS 27.3（主戦場）に出荷**＝“退場ビューの最後を正確に掴む”iOSで使えるフックが1つ増えた＝P0／P7／P8 への追加観点・新種P番号なし（コード無変更）

**前提**：新規P番号を起こさない＝第44回P28以来 **新種なし継続（45〜140）**。**追記前に本ファイル全読**し、第83回ノート（2026-10-13・Soft Navigations Detection API＝P7/P8/P15）・**第96回ノート（2026-10-26・SPAソフトナビには離脱フラッシュ(P0)の送信点が無い＋検知手段 Navigation API `navigate` イベントの iOS 26.2 到達）**・第94回（`location.replace` 無音＝P0）と**重複させない**ことを確認：**第96は「`navigate` イベント（＝移り“始めた”合図）が iOS 26.2 に到達し“実装可能な選択肢”へ」**／**今回#140は「その一段精密な precommit ハンドラ（＝退場ビューが“コミット確定する前＝まだ古い画面が生きている最後の一瞬”に割り込めるフック）＋`NavigationTransition.to`（遷移先URLをコミット前に取得）が、安定版 Safari 27.3＝iOS 27.3 stable に実際に出荷された到達イベント」**＝第96の鮮度更新＋“退場の瞬間を `intercept` より正確に掴む版”への格上げ。**コードは触っていない。** 採否・優先度・実装・QAはDaiya／メイン領分。

### 【P0／P7／P8 への追加観点・第140回巡回（2026-12-30）／Navigation API precommit ハンドラが iOS 27.3 stable に出荷＝ソフトナビ退場ビューの“最後の一瞬”フラッシュ点が主戦場で使える・Lokuは単一文書LPでborn免疫・穴は店主LPのSPA化時のみ・互換表は16日ラグで Apple 原典が先行】新種P番号なし

- **現象（機構＝clean-S 原典 .md 直読）**：Apple「Safari 27.3 Release Notes」（Released December 14, 2026／available for iOS 27.3, iPadOS 27.3, visionOS 27.3, macOS 27.3…＝**主戦場 iOS に出荷される安定版**）の「Navigation API › New Features」＝逐語「**Added support for intercepting a navigation with a precommit handler.**（184893603）」「**Added support for the `to` property on `NavigationTransition`.**（184792753）」。precommit ハンドラ＝**同一文書内の擬似遷移（ソフトナビ）が“確定(commit)する前”に割り込んで処理を走らせる仕組み**（WPT では `soft-navigation-heuristics/.../navigation-api-precommit-handler` として置かれる＝ソフトナビ検知の正式フック）。例えると：客が次の階へ移る**一歩手前で呼び止めて**「今の階の滞在票をここで必ず出してから行って」と渡す窓口＝従来の `navigate` イベント（移り“始めた”合図）より、**まだ古い画面（退場ビュー）が生きている最後の一瞬**を掴める。
- **現物との突き合わせ（Lokuはborn免疫）**：主戦場LPは**1枚の静的HTML文書**（index.html・クライアントルータ無し・`pushState`/`replaceState`/`popstate`/`hashchange`/Navigation API 使用いずれも 0 件＝grep確認・2026-12-30）＝ソフトナビが発火しない土俵。滞在計測は離脱フラッシュ非依存の `tick()`（200msごとの実クロック積み）＋P1（単調増加マージ）＝文書が切れなくても箱の滞在値は失われず巻き戻らない＝**今回の病気に構造的に免疫**。穴は**店主LPがSPA（フレームワーク製の多ビュー構成）だった場合のみ**。
- **鮮度の決定打（原典が互換表に先行）**：InfoQ（2026-05）は「Navigation API は 2026-01 に Safari 26.2 で Baseline 入りだが **Safari は precommitHandler を欠く**」と記録＝本日まで MDN 互換データ／caniuse（wf-navigation-precommit-handlers）／web-features-explorer はいずれも **Safari 非対応表示**。だが **Apple 自身の 27.3 notes が「Added support」と明記**＝**原典が二次互換表より16日先行して“出荷済”**＝鮮度を偽らず原典を優先。
- **根拠URL**：Apple「Safari 27.3 Release Notes › Navigation API › New Features」 https://developer.apple.com/documentation/safari-release-notes/safari-27_3-release-notes （S一次・.md 直読・WebFetch 200／precommit handler・`NavigationTransition.to` を逐語確認）／InfoQ 2026-05「Navigation API … Baseline」 https://www.infoq.com/news/2026/05/navigation-api-browser/ （A→traced・SafariはprecommitHandlerを欠くと記録＝原典が追い越した証拠）／MDN「NavigationPrecommitController」 https://developer.mozilla.org/en-US/docs/Web/API/NavigationPrecommitController ・caniuse「wf-navigation-precommit-handlers」 https://caniuse.com/wf-navigation-precommit-handlers ・web-features-explorer「navigation-precommit-handlers」（本日いずれも Safari 非対応表示＝ラグ）／WPT `soft-navigation-heuristics/.../navigation-api-precommit-handler`（precommit＝ソフトナビ検知フック）。現物：index.html（`pushState`/`popstate`/Navigation 0件＝単一文書LP）。
- **対策案（前方ガード・コード無変更・将来SPA化時のレビュー観点／採否・実装・QAはDaiya／メイン領分）**：**店主LPが将来SPA化した場合のみ**——
  1. **退場ビューの送信点を precommit に置く**：ソフトナビのビュー境界で、**precommit ハンドラ（iOS 27.3+／Chrome/Firefox 対応）で退場ビューの読了スナップショットを `sendBeacon` フラッシュ**＝`navigate` の `intercept` 内（＝コミット進行中/後）より早く“古い画面が生きている最後の一瞬”に送れる。P0の離脱二段（`visibilitychange`/`pagehide`）は**本当の離脱/タブ背面化**用に温存（役割を混ぜない）。
  2. **非対応端末のフォールバック**：旧iOS(27.3未満)は第96ノートどおり `navigate` イベント（`hashChange` 除外）、さらに旧(26.2未満)は `history.pushState`/`replaceState` 自前監視＋`popstate` の段構え。第6回P7補遺の **Plausible PR#5082 型バグ（SPA重複防止ガードが bfcache 復帰を握り潰す）**を踏まないよう、ソフトナビ検知と bfcache 復帰(P7 pageshow/persisted)を**切り分ける**。
  3. **二重計上の禁止**：precommit とブラウザ検知エントリ（navigation id）を使い、自前の仮想PV推定を足さない（P15 来訪エピソードをソフトナビで水増ししない＝30分ギャップ閾値はそのまま）。
- **検証方法（番人/メイン領分・1スタジオ目本番化時・P0/P7/P8/P15境界テスト群で）**：①疑似ソフトナビで precommit ハンドラが退場ビュー送信を走らせ、退場ビューの読了スナップショットが過不足なく届く（iOS 27.3+ 実機）②非対応端末で `navigate`/popstate フォールバックが後方互換で同じ結果を出す③box滞在がビュー切替で巻き戻らない（P1 maxマージ）④現状の単一文書LPでは①〜③いずれも発生せず（born免疫）を後方互換として確認。**数字は実測で出す＝ここで作らない。**
- **優先度**：**低（将来ガード）**。現状の単一文書LPではソフトナビ不発火ゆえ実害なし＝今は設計メモ＋番人への「LPがSPAか単一文書かの確認」申し送り止まり。意味は「主戦場 iOS で precommit という“退場の最後を正確に掴むフック”が使えるようになった」という前提更新。
- **非重複（実装照合の要）**：**新種P番号なし**。第83回（Soft Navigations Detection API＝数え方 P7/P8/P15）・**第96回（`navigate` イベントの iOS 26.2 到達＝P0送信点）**・第94回（`location.replace` 無音＝P0手前）と grep＋全読で非重複を確認。**追加は1点のみ＝「precommit ハンドラ＋`NavigationTransition.to` が安定版 Safari 27.3＝iOS 27.3 stable に出荷＝第96の `navigate` 案を“退場の最後を掴む precommit”へ精密化・互換表16日ラグ」**。第96の `navigate`/`intercept`・iOS 26.2 到達は重複させない。第44回P28以来**新種なし継続（45〜140）**。
- **位置づけ（テーマ＝ビート1「計測精度の敵（主戦場）」＝宿題#1「B2(139)の次ゆえ B1/B3 から B1」の消化・繰越 W-137a 答え合わせ主導）**：本日の主役は W-137a（`fetchLater`/`unload`削除 が安定版 27.3=iOS に未達＝休眠種P4継続・乗り換えない）だが、**同じ 27.3 notes の隣の棚**で precommit ハンドラが主戦場到達＝第96の未埋め象限（“退場の最後を掴む”iOS フック）を1点だけ埋める還流（第117/121/123/124/139 と同じ“既存家族の未埋め象限に絞る＋到達イベントの証拠格上げ”型）。起源掘り#140（なぜ主戦場は新APIを常に最後に受け取るか＝iOSに Safari Technology Preview が無い＝先取り窓が戦場にだけ構造的に無い）が「STP掲載＝早期警報／安定版 .md 掲載＝初めて主戦場到達」を厳密に分ける根拠を供給。採否/実装/QA は Daiya／メイン領分。**新種P番号なし（45〜140継続）・コード無変更。**
