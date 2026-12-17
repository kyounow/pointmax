# 📋 週次マスタ同期: 要レビュー項目

(自動生成 2026-12-17。merge 前に項目を確認してください。)

## サマリ
- 要レビュー: 35 件
- ソース別: epos-tamaru-market=8, jcb-jpoint=4, smbc-vpoint-up=23
- 主な理由: idCollision=7, missingStoreBody=4, missingProgramBody=2, lowConfidence=22

## 項目 (理由別)

### 🟠 missingStoreBody (store 本体なし membership) (4 件)
理由: membership 提案だが、参照先 store 本体が seed 未存在 + 同 run の auto 候補にも無い (例: category cap で deferred された場合)。そのまま auto-merge すると孤児 membership (店名解決できない、UI で店舗未表示) が seed に残るため降格。store 本体を手動キュレートで追加するか、次回 cron で store 側が auto 化されるのを待つ。

<details><summary>展開</summary>

#### `mem-def49f342f` — `addRecord/memberships` from `epos-tamaru-market`
- 内容: `programId="prog-epos-tamaru-6x", storeId="aliexpress"`
- confidence: 0.90
- 評価: `evidenceQuote="AliExpress エポスポイント 6 倍"`
- 対応案: 取り込むなら `npm run sync:approve -- mem-def49f342f`、不要なら無視

#### `mem-43ff49eebe` — `addRecord/memberships` from `epos-tamaru-market`
- 内容: `programId="prog-epos-tamaru-7x", storeId="shein"`
- confidence: 0.90
- 評価: `evidenceQuote="SHEIN エポスポイント 7 倍"`
- 対応案: 取り込むなら `npm run sync:approve -- mem-43ff49eebe`、不要なら無視

#### `mem-9ad4afae83` — `addRecord/memberships` from `epos-tamaru-market`
- 内容: `programId="prog-epos-tamaru-10x", storeId="expedia"`
- confidence: 0.90
- 評価: `evidenceQuote="【海外・国内ホテル】旅行予約のエクスペディア エポスポイント 10 倍"`
- 対応案: 取り込むなら `npm run sync:approve -- mem-9ad4afae83`、不要なら無視

#### `mem-81447a2757` — `addRecord/memberships` from `epos-tamaru-market`
- 内容: `programId="prog-epos-tamaru-25x", storeId="yofukukan-aoyama"`
- confidence: 0.90
- 評価: `evidenceQuote="洋服の青山オンラインストア エポスポイント 25 倍"`
- 対応案: 取り込むなら `npm run sync:approve -- mem-81447a2757`、不要なら無視

</details>

### 🟠 missingProgramBody (program 本体なし membership) (2 件)
理由: membership 提案だが、参照先 program 本体が seed 未存在 + 同 run の auto 候補にも無い (proposePrograms は新規 program に必ず idCollision を付けるため、program 本体は同 run では auto に上がらず needsReview に行く)。そのまま membership だけ auto-merge すると BenefitProgram が無く還元計算できない孤児が seed に残るため降格。program 本体側の needsReview を先に承認 → 手動で seed に program 追加 → 次回 cron で membership 側も自動的に通る運用。

<details><summary>展開</summary>

#### `mem-41f36cda16` — `addRecord/memberships` from `jcb-jpoint-partners`
- 内容: `programId="prog-jcb-jpoint-5x", storeId="aoki"`
- confidence: 0.90
- 評価: `evidenceQuote="AOKI 5倍"`
- 対応案: 取り込むなら `npm run sync:approve -- mem-41f36cda16`、不要なら無視

#### `mem-124ff47776` — `addRecord/memberships` from `jcb-jpoint-partners`
- 内容: `programId="prog-jcb-jpoint-gold-5x", storeId="aoki"`
- confidence: 0.90
- 評価: `evidenceQuote="AOKI 5倍"`
- 対応案: 取り込むなら `npm run sync:approve -- mem-124ff47776`、不要なら無視

</details>

### 🟡 lowConfidence (22 件)
理由: Gemini の評価で confidence < 0.9。エビデンス不明瞭・推測混入の疑い。

<details><summary>展開</summary>

#### `mem-650917c0da` — `addRecord/memberships` from `smbc-vpoint-up`
- 内容: `programId="prog-smbc-touch-conveni", storeId="seicomart"`
- confidence: 0.81
- 評価: `evidenceQuote="セイコーマート、セブン‐イレブン、ポプラ、ミニストップ、ローソン、マクドナルドなど"`
- 対応案: 取り込むなら `npm run sync:approve -- mem-650917c0da`、不要なら無視

#### `mem-3a8935449a` — `addRecord/memberships` from `smbc-vpoint-up`
- 内容: `programId="prog-smbc-touch-conveni", storeId="conv-7eleven"`
- confidence: 0.81
- 評価: `evidenceQuote="セイコーマート、セブン‐イレブン、ポプラ、ミニストップ、ローソン、マクドナルドなど"`
- 対応案: 取り込むなら `npm run sync:approve -- mem-3a8935449a`、不要なら無視

#### `mem-91e17377bb` — `addRecord/memberships` from `smbc-vpoint-up`
- 内容: `programId="prog-smbc-touch-conveni", storeId="poplar"`
- confidence: 0.81
- 評価: `evidenceQuote="セイコーマート、セブン‐イレブン、ポプラ、ミニストップ、ローソン、マクドナルドなど"`
- 対応案: 取り込むなら `npm run sync:approve -- mem-91e17377bb`、不要なら無視

#### `mem-843cab8b35` — `addRecord/memberships` from `smbc-vpoint-up`
- 内容: `programId="prog-smbc-touch-conveni", storeId="conv-ministop"`
- confidence: 0.81
- 評価: `evidenceQuote="セイコーマート、セブン‐イレブン、ポプラ、ミニストップ、ローソン、マクドナルドなど"`
- 対応案: 取り込むなら `npm run sync:approve -- mem-843cab8b35`、不要なら無視

#### `mem-e5cf7a9170` — `addRecord/memberships` from `smbc-vpoint-up`
- 内容: `programId="prog-smbc-touch-conveni", storeId="conv-lawson"`
- confidence: 0.81
- 評価: `evidenceQuote="セイコーマート、セブン‐イレブン、ポプラ、ミニストップ、ローソン、マクドナルドなど"`
- 対応案: 取り込むなら `npm run sync:approve -- mem-e5cf7a9170`、不要なら無視

#### `mem-9bd4684150` — `addRecord/memberships` from `smbc-vpoint-up`
- 内容: `programId="prog-smbc-touch-conveni", storeId="mcdonalds"`
- confidence: 0.81
- 評価: `evidenceQuote="セイコーマート、セブン‐イレブン、ポプラ、ミニストップ、ローソン、マクドナルドなど"`
- 対応案: 取り込むなら `npm run sync:approve -- mem-9bd4684150`、不要なら無視

#### `mem-61856cad45` — `addRecord/memberships` from `smbc-vpoint-up`
- 内容: `programId="prog-smbc-touch-conveni", storeId="mos-burger"`
- confidence: 0.81
- 評価: `evidenceQuote="モスバーガー、ケンタッキーフライドチキン、吉野家など"`
- 対応案: 取り込むなら `npm run sync:approve -- mem-61856cad45`、不要なら無視

#### `mem-905d4d2986` — `addRecord/memberships` from `smbc-vpoint-up`
- 内容: `programId="prog-smbc-touch-conveni", storeId="kfc"`
- confidence: 0.81
- 評価: `evidenceQuote="モスバーガー、ケンタッキーフライドチキン、吉野家など"`
- 対応案: 取り込むなら `npm run sync:approve -- mem-905d4d2986`、不要なら無視

#### `mem-3c0be52c15` — `addRecord/memberships` from `smbc-vpoint-up`
- 内容: `programId="prog-smbc-touch-conveni", storeId="yoshinoya"`
- confidence: 0.81
- 評価: `evidenceQuote="モスバーガー、ケンタッキーフライドチキン、吉野家など"`
- 対応案: 取り込むなら `npm run sync:approve -- mem-3c0be52c15`、不要なら無視

#### `mem-8d9aea54d1` — `addRecord/memberships` from `smbc-vpoint-up`
- 内容: `programId="prog-smbc-touch-conveni", storeId="saizeriya"`
- confidence: 0.81
- 評価: `evidenceQuote="サイゼリヤ、ガスト、バーミヤン、しゃぶ葉、ジョナサン、夢庵など"`
- 対応案: 取り込むなら `npm run sync:approve -- mem-8d9aea54d1`、不要なら無視

#### `mem-ef27914a6d` — `addRecord/memberships` from `smbc-vpoint-up`
- 内容: `programId="prog-smbc-touch-conveni", storeId="gusto"`
- confidence: 0.81
- 評価: `evidenceQuote="サイゼリヤ、ガスト、バーミヤン、しゃぶ葉、ジョナサン、夢庵など"`
- 対応案: 取り込むなら `npm run sync:approve -- mem-ef27914a6d`、不要なら無視

#### `mem-7d9069b0cc` — `addRecord/memberships` from `smbc-vpoint-up`
- 内容: `programId="prog-smbc-touch-conveni", storeId="bamiyan"`
- confidence: 0.81
- 評価: `evidenceQuote="サイゼリヤ、ガスト、バーミヤン、しゃぶ葉、ジョナサン、夢庵など"`
- 対応案: 取り込むなら `npm run sync:approve -- mem-7d9069b0cc`、不要なら無視

#### `mem-c3eb20121b` — `addRecord/memberships` from `smbc-vpoint-up`
- 内容: `programId="prog-smbc-touch-conveni", storeId="shabuyo"`
- confidence: 0.81
- 評価: `evidenceQuote="サイゼリヤ、ガスト、バーミヤン、しゃぶ葉、ジョナサン、夢庵など"`
- 対応案: 取り込むなら `npm run sync:approve -- mem-c3eb20121b`、不要なら無視

#### `mem-de9b25f141` — `addRecord/memberships` from `smbc-vpoint-up`
- 内容: `programId="prog-smbc-touch-conveni", storeId="jonathan"`
- confidence: 0.81
- 評価: `evidenceQuote="サイゼリヤ、ガスト、バーミヤン、しゃぶ葉、ジョナサン、夢庵など"`
- 対応案: 取り込むなら `npm run sync:approve -- mem-de9b25f141`、不要なら無視

#### `mem-0ee6235cc2` — `addRecord/memberships` from `smbc-vpoint-up`
- 内容: `programId="prog-smbc-touch-conveni", storeId="yumetoan"`
- confidence: 0.81
- 評価: `evidenceQuote="サイゼリヤ、ガスト、バーミヤン、しゃぶ葉、ジョナサン、夢庵など"`
- 対応案: 取り込むなら `npm run sync:approve -- mem-0ee6235cc2`、不要なら無視

#### `mem-88645ac65c` — `addRecord/memberships` from `smbc-vpoint-up`
- 内容: `programId="prog-smbc-touch-conveni", storeId="sukiya"`
- confidence: 0.81
- 評価: `evidenceQuote="すき家、はま寿司、ココスなど"`
- 対応案: 取り込むなら `npm run sync:approve -- mem-88645ac65c`、不要なら無視

#### `mem-bb8ada1ce3` — `addRecord/memberships` from `smbc-vpoint-up`
- 内容: `programId="prog-smbc-touch-conveni", storeId="hamazushi"`
- confidence: 0.81
- 評価: `evidenceQuote="すき家、はま寿司、ココスなど"`
- 対応案: 取り込むなら `npm run sync:approve -- mem-bb8ada1ce3`、不要なら無視

#### `mem-58c7266464` — `addRecord/memberships` from `smbc-vpoint-up`
- 内容: `programId="prog-smbc-touch-conveni", storeId="cocos"`
- confidence: 0.81
- 評価: `evidenceQuote="すき家、はま寿司、ココスなど"`
- 対応案: 取り込むなら `npm run sync:approve -- mem-58c7266464`、不要なら無視

#### `mem-e2ca122828` — `addRecord/memberships` from `smbc-vpoint-up`
- 内容: `programId="prog-smbc-touch-conveni", storeId="starbucks"`
- confidence: 0.81
- 評価: `evidenceQuote="スターバックス、ドトールコーヒーショップ、エクセルシオール カフェ、かっぱ寿司など"`
- 対応案: 取り込むなら `npm run sync:approve -- mem-e2ca122828`、不要なら無視

#### `mem-3cfc1e3890` — `addRecord/memberships` from `smbc-vpoint-up`
- 内容: `programId="prog-smbc-touch-conveni", storeId="doutor"`
- confidence: 0.81
- 評価: `evidenceQuote="スターバックス、ドトールコーヒーショップ、エクセルシオール カフェ、かっぱ寿司など"`
- 対応案: 取り込むなら `npm run sync:approve -- mem-3cfc1e3890`、不要なら無視

_他 2 件は省略 (sources/proposed-migrations.json を参照)_

</details>

### 🟠 idCollision (7 件)
理由: 新規追加だが既存 ID またはストア名と衝突。重複の可能性あり。

<details><summary>展開</summary>

#### `pro-8701de0cb0` — `addRecord/programs` from `epos-tamaru-market`
- 内容: `id="prog-epos-tamaru-6x", name="たまるマーケット (6倍)", scope="member-stores", rate=0.03, currencyId="epos", cardIds=["epos-card","epos-gold","epos-platinum"], bonusType="primary", channel="online", entryUrl="https://tamaru.eposcard.co.jp/", conditions="たまるマーケット経由での購入が必要。"`
- confidence: 0.90
- 評価: `evidenceQuote="AliExpress エポスポイント 6 倍"`
- 判定詳細: 新規 program (extractor=epos-tamaru は campaign 以外)
- 対応案: 取り込むなら `npm run sync:approve -- pro-8701de0cb0`、不要なら無視

#### `pro-e695a2362c` — `addRecord/programs` from `epos-tamaru-market`
- 内容: `id="prog-epos-tamaru-7x", name="たまるマーケット (7倍)", scope="member-stores", rate=0.035, currencyId="epos", cardIds=["epos-card","epos-gold","epos-platinum"], bonusType="primary", channel="online", entryUrl="https://tamaru.eposcard.co.jp/", conditions="たまるマーケット経由での購入が必要。"`
- confidence: 0.90
- 評価: `evidenceQuote="SHEIN エポスポイント 7 倍"`
- 判定詳細: 新規 program (extractor=epos-tamaru は campaign 以外)
- 対応案: 取り込むなら `npm run sync:approve -- pro-e695a2362c`、不要なら無視

#### `pro-0badb54d70` — `addRecord/programs` from `epos-tamaru-market`
- 内容: `id="prog-epos-tamaru-10x", name="たまるマーケット (10倍)", scope="member-stores", rate=0.05, currencyId="epos", cardIds=["epos-card","epos-gold","epos-platinum"], bonusType="primary", channel="online", entryUrl="https://tamaru.eposcard.co.jp/", conditions="たまるマーケット経由での購入が必要。"`
- confidence: 0.90
- 評価: `evidenceQuote="【海外・国内ホテル】旅行予約のエクスペディア エポスポイント 10 倍"`
- 判定詳細: 新規 program (extractor=epos-tamaru は campaign 以外)
- 対応案: 取り込むなら `npm run sync:approve -- pro-0badb54d70`、不要なら無視

#### `pro-7692f3c5d3` — `addRecord/programs` from `epos-tamaru-market`
- 内容: `id="prog-epos-tamaru-25x", name="たまるマーケット (25倍)", scope="member-stores", rate=0.125, currencyId="epos", cardIds=["epos-card","epos-gold","epos-platinum"], bonusType="primary", channel="online", entryUrl="https://tamaru.eposcard.co.jp/", conditions="たまるマーケット経由での購入が必要。"`
- confidence: 0.90
- 評価: `evidenceQuote="洋服の青山オンラインストア エポスポイント 25 倍"`
- 判定詳細: 新規 program (extractor=epos-tamaru は campaign 以外)
- 対応案: 取り込むなら `npm run sync:approve -- pro-7692f3c5d3`、不要なら無視

#### `pro-6fcc96b2a7` — `addRecord/programs` from `jcb-jpoint-partners`
- 内容: `id="prog-jcb-jpoint-5x", name="J-POINT パートナー (5倍)", scope="member-stores", rate=0.03, currencyId="j-point", cardIds=["jcb-w"], bonusType="primary", entryUrl="https://j-pointpartner.jcb.co.jp/search", conditions="J-POINT パートナーサイトで店ごとのポイントアップ登録が必要。"`
- confidence: 0.90
- 評価: `evidenceQuote="AOKI ... 5 倍"`
- 判定詳細: 新規 program (extractor=jcb-jpoint は campaign 以外)
- 対応案: 取り込むなら `npm run sync:approve -- pro-6fcc96b2a7`、不要なら無視

#### `pro-0c13388fbf` — `addRecord/programs` from `jcb-jpoint-partners`
- 内容: `id="prog-jcb-jpoint-gold-5x", name="J-POINT パートナー Gold (5倍)", scope="member-stores", rate=0.025, currencyId="j-point", cardIds=["jcb-gold"], bonusType="primary", entryUrl="https://j-pointpartner.jcb.co.jp/search", conditions="J-POINT パートナーサイトで店ごとのポイントアップ登録が必要。"`
- confidence: 0.90
- 評価: `evidenceQuote="AOKI ... 5 倍"`
- 判定詳細: 新規 program (extractor=jcb-jpoint は campaign 以外)
- 対応案: 取り込むなら `npm run sync:approve -- pro-0c13388fbf`、不要なら無視

#### `pro-4da5b4577b` — `addRecord/programs` from `smbc-vpoint-up`
- 内容: `id="prog-smbc-touch-conveni", name="SMBCグループ対象店舗スマホタッチ決済高還元", scope="member-stores", rate=0.075, currencyId="v-pt", cardIds=["smbc-v","olive"], paymentAppId="pa-visa-touch", bonusType="primary", description="対象のコンビニ・飲食店にてVisa/Mastercardのスマホタッチ決済またはモバイルオーダー利用で最大+7.5%", officialUrl="https://www.smbc.co.jp/kojin/vpoint-up/", conditions="対象店舗にてVisa/Mastercardのスマホタッチ決済またはモバイルオーダーを利用すること"`
- confidence: 0.90
- 評価: `evidenceQuote="対象店舗でスマホのVisaのタッチ決済・Mastercard®タッチ決済またはモバイルオーダーを利用＋7.5％還元"`
- 判定詳細: 新規 program (extractor=ongoing-program は campaign 以外)
- 対応案: 取り込むなら `npm run sync:approve -- pro-4da5b4577b`、不要なら無視

</details>

## 操作
- **取り込みたい項目がある場合 (半自動)**: ローカルでこのブランチを checkout し、`npm run sync:approve -- <ID> [<ID> ...]` を実行 (ID は各項目見出しの先頭)。seed-additions.ts への反映・queue からの除去・REVIEW_QUEUE.md の再生成まで自動。`npm run sync:approve -- --list` で一覧表示。実行後 `npm test && npm run build` を確認して commit
- 🔴 untargetedProgram / campaignConditional / campaignRateCeiling / targetMismatch / storeNameMismatch は承認すると record がそのまま全額に乗るため原則見送り。承認には `--accept-risk` が必要
- このまま **merge** すると、要レビュー項目を読み込んだ証拠として記録されるだけ (実体 seed 変更はなし)
- 手動キュレートしたい場合は、このブランチに追加 commit してから merge
- 不要なら **close** で次週まで保留