# 📋 週次マスタ同期: 要レビュー項目

(自動生成 2026-12-04。merge 前に項目を確認してください。)

## サマリ
- 要レビュー: 45 件
- ソース別: epos-tamaru-market=2, jcb-jpoint=2, smbc-vpoint-up=41
- 主な理由: missingStoreBody=2, idCollision=3, missingProgramBody=36, storeAdditionsDisabled=2, lowConfidence=2

## 項目 (理由別)

### 🟠 missingStoreBody (store 本体なし membership) (2 件)
理由: membership 提案だが、参照先 store 本体が seed 未存在 + 同 run の auto 候補にも無い (例: category cap で deferred された場合)。そのまま auto-merge すると孤児 membership (店名解決できない、UI で店舗未表示) が seed に残るため降格。store 本体を手動キュレートで追加するか、次回 cron で store 側が auto 化されるのを待つ。

<details><summary>展開</summary>

#### `mem-89f78be4ff` — `addRecord/memberships` from `epos-tamaru-market`
- 内容: `programId="prog-epos-tamaru-3x", storeId="qoo10"`
- confidence: 0.90
- 評価: `evidenceQuote="Qoo10 エポスポイント 3 倍"`
- 対応案: 取り込むなら `npm run sync:approve -- mem-89f78be4ff`、不要なら無視

#### `mem-d9ee8483e6` — `addRecord/memberships` from `jcb-jpoint-partners`
- 内容: `programId="prog-jcb-jpoint-20x", storeId="domino-pizza"`
- confidence: 0.90
- 評価: `evidenceQuote="ドミノ・ピザ ポイント 20 倍"`
- 対応案: 取り込むなら `npm run sync:approve -- mem-d9ee8483e6`、不要なら無視

</details>

### 🟠 missingProgramBody (program 本体なし membership) (36 件)
理由: membership 提案だが、参照先 program 本体が seed 未存在 + 同 run の auto 候補にも無い (proposePrograms は新規 program に必ず idCollision を付けるため、program 本体は同 run では auto に上がらず needsReview に行く)。そのまま membership だけ auto-merge すると BenefitProgram が無く還元計算できない孤児が seed に残るため降格。program 本体側の needsReview を先に承認 → 手動で seed に program 追加 → 次回 cron で membership 側も自動的に通る運用。

<details><summary>展開</summary>

#### `mem-650917c0da` — `addRecord/memberships` from `smbc-vpoint-up`
- 内容: `programId="prog-smbc-touch-conveni", storeId="seicomart"`
- confidence: 0.90
- 評価: `evidenceQuote="セイコーマート"`
- 対応案: 取り込むなら `npm run sync:approve -- mem-650917c0da`、不要なら無視

#### `mem-3a8935449a` — `addRecord/memberships` from `smbc-vpoint-up`
- 内容: `programId="prog-smbc-touch-conveni", storeId="conv-7eleven"`
- confidence: 0.90
- 評価: `evidenceQuote="セブン‐イレブン"`
- 対応案: 取り込むなら `npm run sync:approve -- mem-3a8935449a`、不要なら無視

#### `mem-91e17377bb` — `addRecord/memberships` from `smbc-vpoint-up`
- 内容: `programId="prog-smbc-touch-conveni", storeId="poplar"`
- confidence: 0.90
- 評価: `evidenceQuote="ポプラ"`
- 対応案: 取り込むなら `npm run sync:approve -- mem-91e17377bb`、不要なら無視

#### `mem-843cab8b35` — `addRecord/memberships` from `smbc-vpoint-up`
- 内容: `programId="prog-smbc-touch-conveni", storeId="conv-ministop"`
- confidence: 0.90
- 評価: `evidenceQuote="ミニストップ"`
- 対応案: 取り込むなら `npm run sync:approve -- mem-843cab8b35`、不要なら無視

#### `mem-e5cf7a9170` — `addRecord/memberships` from `smbc-vpoint-up`
- 内容: `programId="prog-smbc-touch-conveni", storeId="conv-lawson"`
- confidence: 0.90
- 評価: `evidenceQuote="ローソン"`
- 対応案: 取り込むなら `npm run sync:approve -- mem-e5cf7a9170`、不要なら無視

#### `mem-9bd4684150` — `addRecord/memberships` from `smbc-vpoint-up`
- 内容: `programId="prog-smbc-touch-conveni", storeId="mcdonalds"`
- confidence: 0.90
- 評価: `evidenceQuote="マクドナルド"`
- 対応案: 取り込むなら `npm run sync:approve -- mem-9bd4684150`、不要なら無視

#### `mem-61856cad45` — `addRecord/memberships` from `smbc-vpoint-up`
- 内容: `programId="prog-smbc-touch-conveni", storeId="mos-burger"`
- confidence: 0.90
- 評価: `evidenceQuote="モスバーガー"`
- 対応案: 取り込むなら `npm run sync:approve -- mem-61856cad45`、不要なら無視

#### `mem-905d4d2986` — `addRecord/memberships` from `smbc-vpoint-up`
- 内容: `programId="prog-smbc-touch-conveni", storeId="kfc"`
- confidence: 0.90
- 評価: `evidenceQuote="ケンタッキーフライドチキン"`
- 対応案: 取り込むなら `npm run sync:approve -- mem-905d4d2986`、不要なら無視

#### `mem-3c0be52c15` — `addRecord/memberships` from `smbc-vpoint-up`
- 内容: `programId="prog-smbc-touch-conveni", storeId="yoshinoya"`
- confidence: 0.90
- 評価: `evidenceQuote="吉野家"`
- 対応案: 取り込むなら `npm run sync:approve -- mem-3c0be52c15`、不要なら無視

#### `mem-8d9aea54d1` — `addRecord/memberships` from `smbc-vpoint-up`
- 内容: `programId="prog-smbc-touch-conveni", storeId="saizeriya"`
- confidence: 0.90
- 評価: `evidenceQuote="サイゼリヤ"`
- 対応案: 取り込むなら `npm run sync:approve -- mem-8d9aea54d1`、不要なら無視

#### `mem-ef27914a6d` — `addRecord/memberships` from `smbc-vpoint-up`
- 内容: `programId="prog-smbc-touch-conveni", storeId="gusto"`
- confidence: 0.90
- 評価: `evidenceQuote="ガスト"`
- 対応案: 取り込むなら `npm run sync:approve -- mem-ef27914a6d`、不要なら無視

#### `mem-7d9069b0cc` — `addRecord/memberships` from `smbc-vpoint-up`
- 内容: `programId="prog-smbc-touch-conveni", storeId="bamiyan"`
- confidence: 0.90
- 評価: `evidenceQuote="バーミヤン"`
- 対応案: 取り込むなら `npm run sync:approve -- mem-7d9069b0cc`、不要なら無視

#### `mem-c3eb20121b` — `addRecord/memberships` from `smbc-vpoint-up`
- 内容: `programId="prog-smbc-touch-conveni", storeId="shabuyo"`
- confidence: 0.90
- 評価: `evidenceQuote="しゃぶ葉"`
- 対応案: 取り込むなら `npm run sync:approve -- mem-c3eb20121b`、不要なら無視

#### `mem-de9b25f141` — `addRecord/memberships` from `smbc-vpoint-up`
- 内容: `programId="prog-smbc-touch-conveni", storeId="jonathan"`
- confidence: 0.90
- 評価: `evidenceQuote="ジョナサン"`
- 対応案: 取り込むなら `npm run sync:approve -- mem-de9b25f141`、不要なら無視

#### `mem-0ee6235cc2` — `addRecord/memberships` from `smbc-vpoint-up`
- 内容: `programId="prog-smbc-touch-conveni", storeId="yumetoan"`
- confidence: 0.90
- 評価: `evidenceQuote="夢庵"`
- 対応案: 取り込むなら `npm run sync:approve -- mem-0ee6235cc2`、不要なら無視

#### `mem-88645ac65c` — `addRecord/memberships` from `smbc-vpoint-up`
- 内容: `programId="prog-smbc-touch-conveni", storeId="sukiya"`
- confidence: 0.90
- 評価: `evidenceQuote="すき家"`
- 対応案: 取り込むなら `npm run sync:approve -- mem-88645ac65c`、不要なら無視

#### `mem-bb8ada1ce3` — `addRecord/memberships` from `smbc-vpoint-up`
- 内容: `programId="prog-smbc-touch-conveni", storeId="hamazushi"`
- confidence: 0.90
- 評価: `evidenceQuote="はま寿司"`
- 対応案: 取り込むなら `npm run sync:approve -- mem-bb8ada1ce3`、不要なら無視

#### `mem-58c7266464` — `addRecord/memberships` from `smbc-vpoint-up`
- 内容: `programId="prog-smbc-touch-conveni", storeId="cocos"`
- confidence: 0.90
- 評価: `evidenceQuote="ココス"`
- 対応案: 取り込むなら `npm run sync:approve -- mem-58c7266464`、不要なら無視

#### `mem-e2ca122828` — `addRecord/memberships` from `smbc-vpoint-up`
- 内容: `programId="prog-smbc-touch-conveni", storeId="starbucks"`
- confidence: 0.90
- 評価: `evidenceQuote="スターバックス"`
- 対応案: 取り込むなら `npm run sync:approve -- mem-e2ca122828`、不要なら無視

#### `mem-3cfc1e3890` — `addRecord/memberships` from `smbc-vpoint-up`
- 内容: `programId="prog-smbc-touch-conveni", storeId="doutor"`
- confidence: 0.90
- 評価: `evidenceQuote="ドトールコーヒーショップ"`
- 対応案: 取り込むなら `npm run sync:approve -- mem-3cfc1e3890`、不要なら無視

_他 16 件は省略 (sources/proposed-migrations.json を参照)_

</details>

### ⏸ storeAdditionsDisabled (store 追加は手動キュレ運用) (2 件)
理由: 新規 store の追加は cron では行わない方針 (キャンペーン情報の獲得に注力するため)。ここに列挙された店舗は cron が検知した「seed に未追加の店舗候補」で、必要な場合は手動で seed-data-stores.ts に追加 → 次回 cron で関連 membership が自動取り込まれる。全件無視も OK (リストとしての参照のみ)。

<details><summary>展開</summary>

#### `sto-7a21cc2744` — `addRecord/stores` from `jcb-jpoint-partners`
- 内容: `id="domino-pizza", name="ドミノ・ピザ", category="飲食"`
- confidence: 0.90
- 評価: `evidenceQuote="ドミノ・ピザ ポイント 20 倍"`
- 対応案: 取り込むなら `npm run sync:approve -- sto-7a21cc2744`、不要なら無視

#### `sto-b2d9ea857d` — `addRecord/stores` from `epos-tamaru-market`
- 内容: `id="qoo10", name="Qoo10", category="ネット通販"`
- confidence: 0.90
- 評価: `evidenceQuote="Qoo10 エポスポイント 3 倍"`
- 対応案: 取り込むなら `npm run sync:approve -- sto-b2d9ea857d`、不要なら無視

</details>

### 🟡 lowConfidence (2 件)
理由: Gemini の評価で confidence < 0.9。エビデンス不明瞭・推測混入の疑い。

<details><summary>展開</summary>

#### `sto-d416fe2292` — `addRecord/stores` from `smbc-vpoint-up`
- 内容: `id="freshness-burger", name="フレッシュネスバーガー", category="飲食"`
- confidence: 0.81
- 評価: `evidenceQuote="フレッシュネスバーガー"`
- 対応案: 取り込むなら `npm run sync:approve -- sto-d416fe2292`、不要なら無視

#### `sto-9116addd4d` — `addRecord/stores` from `smbc-vpoint-up`
- 内容: `id="gyoza-no-ohsho", name="餃子の王将", category="飲食"`
- confidence: 0.81
- 評価: `evidenceQuote="餃子の王将"`
- 対応案: 取り込むなら `npm run sync:approve -- sto-9116addd4d`、不要なら無視

</details>

### 🟠 idCollision (3 件)
理由: 新規追加だが既存 ID またはストア名と衝突。重複の可能性あり。

<details><summary>展開</summary>

#### `pro-7d70783e1c` — `addRecord/programs` from `smbc-vpoint-up`
- 内容: `id="prog-smbc-touch-conveni", name="SMBC タッチ決済コンビニ・飲食店 高還元", scope="member-stores", rate=0.075, currencyId="v-pt", cardIds=["smbc-v","olive"], paymentAppId="pa-visa-touch", bonusType="addOn", description="Visa/Mastercard タッチ決済で対象コンビニ・飲食店 最大+7.5%", officialUrl="https://www.smbc.co.jp/kojin/vpoint-up/", conditions="Visa/Mastercardのタッチ決済利用時のみ。一部対象外店舗、および一定金額以上のご利用は対象外となる場合があります。"`
- confidence: 0.81
- 評価: `evidenceQuote="対象のコンビニ・飲食店でのスマホのVisaのタッチ決済・Mastercard®タッチ決済またはモバイルオーダーを利用＋7.5％還元"`
- 判定詳細: 新規 program (extractor=ongoing-program は campaign 以外)
- 対応案: 取り込むなら `npm run sync:approve -- pro-7d70783e1c`、不要なら無視

#### `pro-2606787152` — `addRecord/programs` from `smbc-vpoint-up`
- 内容: `id="prog-smbc-olive-eraberu", name="Oliveアカウント 選べる特典 Vポイントアッププログラム+1%", scope="all-stores", rate=0.01, currencyId="v-pt", cardIds=["olive"], bonusType="addOn", description="Oliveアカウントの選べる特典で「Vポイントアッププログラム＋1％」を選択すると還元率が+1%アップ", officialUrl="https://www.smbc.co.jp/kojin/vpoint-up/", conditions="Oliveアカウントの選べる特典で「Vポイントアッププログラム＋1％」を選択した場合。Olive プラチナプリファードは2つ選択で+2%還元。"`
- confidence: 0.81
- 評価: `evidenceQuote="Oliveアカウントの選べる特典 ＋1％ Oliveアカウントの選べる特典※で「Vポイントアッププログラム＋1％」をご選択"`
- 判定詳細: 新規 program (extractor=ongoing-program は campaign 以外)
- 対応案: 取り込むなら `npm run sync:approve -- pro-2606787152`、不要なら無視

#### `pro-73a63be9f6` — `addRecord/programs` from `smbc-vpoint-up`
- 内容: `id="prog-smbc-seven-eleven-app", name="セブン-イレブン スマホタッチ 最大11%還元 (アプリ提示含む)", scope="member-stores", rate=0.11, currencyId="v-pt", cardIds=["smbc-v","olive"], paymentAppId="pa-visa-touch", bonusType="primary", description="セブン-イレブンでスマホのVisa/Mastercardタッチ決済とセブン-イレブンアプリ提示で最大11%還元", officialUrl="https://www.smbc.co.jp/kojin/vpoint-up/", conditions="セブン-イレブンでスマホのVisaのタッチ決済・Mastercardタッチ決済利用時、およびセブン-イレブンアプリの会員コード提示が必要。"`
- confidence: 0.81
- 評価: `evidenceQuote="条件達成でセブン-イレブン最大11%還元。 「最大11％」は、「対象のコンビニ・飲食店で最大8％還元」に加えて、3％が付与された合計還元率です。 「3％」のうち0.5％は、お支払い時のセブン-イレブンアプリの会員コード提示によって付与された"`
- 判定詳細: 新規 program (extractor=ongoing-program は campaign 以外)
- 対応案: 取り込むなら `npm run sync:approve -- pro-73a63be9f6`、不要なら無視

</details>

## 操作
- **取り込みたい項目がある場合 (半自動)**: ローカルでこのブランチを checkout し、`npm run sync:approve -- <ID> [<ID> ...]` を実行 (ID は各項目見出しの先頭)。seed-additions.ts への反映・queue からの除去・REVIEW_QUEUE.md の再生成まで自動。`npm run sync:approve -- --list` で一覧表示。実行後 `npm test && npm run build` を確認して commit
- 🔴 untargetedProgram / campaignConditional / campaignRateCeiling / targetMismatch / storeNameMismatch は承認すると record がそのまま全額に乗るため原則見送り。承認には `--accept-risk` が必要
- このまま **merge** すると、要レビュー項目を読み込んだ証拠として記録されるだけ (実体 seed 変更はなし)
- 手動キュレートしたい場合は、このブランチに追加 commit してから merge
- 不要なら **close** で次週まで保留