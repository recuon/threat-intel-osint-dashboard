# Supplier Incident Atlas — 2026 巻き込み規模比較

公開ページ: https://recuon.github.io/threat-intel-osint-dashboard/supplier-incident-atlas/

## 表示する3指標

1. **公式公表値** — `count`, `unit`: 公表された企業・店舗・施設・契約・システム数を元の単位のまま掲載。数の単位は比較・加算しない。
2. **推定事業者数** — `est_low`, `est_high`, `est_kind`, `est_basis`: 店舗・契約・システムから独立事業者数への仮換算。**実測値や統計的な信頼区間ではない**。母数の一次情報が不確かなものは「条件付き試算」。
3. **最大潜在母数** — `potential_count`, `potential_unit`, `potential_basis`: 影響し得た対象の母数。過去利用者、契約レコード、試験データ等を含み得るため、独立した被害法人数とは限らない。

`confirmed_org_count` は一次情報で独立した組織数を確認できた場合だけ入力する。未確認なら空欄（0ではない）。

## ブラストメールの二層構造

配信基盤の契約者情報以外にも影響があった421契約と、販売管理上の33,382契約関連レコードは同じ事故の異なる影響範囲で、重複するため合算不可。配信先情報については対象が不確定で、240〜345事業者という数字は仮定に基づく試算。販売管理情報の約11,000〜30,000事業者も、レコードの組織対応率50〜90%・1組織あたり1〜1.5レコードという実測根拠のない条件付き試算で、ランキングと合算しない。

## データ更新

[CSVをGitHub上で編集](https://github.com/recuon/threat-intel-osint-dashboard/edit/main/supplier-incident-atlas/data.csv) → `main` にコミットする。公開ページがCSVを取得し、自動的にリストを再描画する。ブラウザでCSVを取得できない場合はHTML内蔵の初版データを表示する。ローカル/offline版の内蔵データは別途更新すること。

CSVは1事故1行。同じサプライヤーでも一次資料で独立した別事故と確認できた場合にのみ事故IDを分ける。顧客企業からの個別報告や、同一事故の続報は既存行を更新する。公表値が増えた場合は `count` だけでなく `source`, `source_date`, `est_basis`, `potential_basis` も更新する。

CSVの空欄は**未確認**の意味。推定区間が確定値であるように見える表記に変更しないこと。`source_label` は原資料の説明に用いる。更新期間外の事故を追加する際は掲載範囲も明記する。

## 制約

初版の基準日: 2026-11-18。直近の横断調査: 2026-11-20（掲載20事故）。掲載は網羅的全件ではない。シナリオの前提は公開資料をもとにした仮定であり、メーカー公式の流出法人数を示すものではない。過失や損害の程度の格付けではない。

## 2026-11-19 日次レビュー（第一回）

- 追加7事故：LAFOOL（182社確認）、SCALA-IASK（4社確認、初報最大5社を訂正）、SMBC-CF（複数提携金融機関・総数未確定）、SONIC-COMSBI-ENT（LINE認証情報の読み出し確認／個人データ流出は未確定）、SONIC-COMSBI-SAAS（別基盤・別侵害、複数団体の情報持ち出し確認）、CONNECTWISE-SKYKICK（不正サインイン162 M365テナント観測。ただし法人・流出情報数ではない）、QUBOLE（複数顧客のAWS IAMロール不正利用）。
- 既存レコード更新1件：PLAIDを11/18 21時の公式進捗に更新。流出企業総数・サービス復旧目途は未公表。
- **見送り**：チャットプラス 11/17公開の不正アクセス（https://chatplus.jp/news/news20261117/）。3サービス共用Webサーバで顧客の個人データ閲覧・取得の可能性を発表したが、実際に複数の独立企業へ波及したか一次情報で判定できず、本順位への新規計上は保留。次回以降再確認。
- 既存9件の一次資料と続報を照合。既存推定レンジの確定的な再計算を裏付ける新資料は確認できなかったため維持。過去の推定は公式確定値と混同しない。
- 同じベンダーのソニックムーブ2案件は提供基盤と侵害日時の異なる独立事故。SMBC-CF提携先銀行やラフール再販元の個別報告は別事故として追加しない。

一次資料は各事故の `source` フィールドを参照。海外調査機関が原観測の報告者となるケースは、その出典と公式ベンダー公表の区別を詳細欄で示す。

## 2026-11-20 日次レビュー（第二回）

- **新規4事故**：OPENLOGI（共通出荷代行から多数の荷主へ波及、発表総法人は未確定）、TERILOGY-CLOUDTRIAGE（6社で不審セッションを確認、流出未確認）、SECURITIZE-JP（11/2時点で発行体3社分の個人情報持ち出しを確認、金融機関などの総数未確認）、KLUE-OAUTH（6月侵害の見落とし補完、Huntress/HackerOne/OneTrustの3社が一次公表、総数未確認）。発行体3社およびKlueの3社は**確認下限**で、全影響先数ではない。
- **既存続報2事故**：PLAIDは11/19 11時の提供元進捗と三菱UFJ銀行11/18（約650万件）、タイミー11/19（求人事業者担当者最大226,662名分）の一次公表を追加。両社の人数・レコード数は事業者数へ換算しない。CONNECTWISE-SKYKICKは11/19 19:20 UTCの全機能復旧告知に更新。テナントごとの再認可・バックアップ成功確認がまだ必要。
- **訂正0、推定数値変更0**。公式確認対象6社は不審アクセスの対象であり、データ流出の確認6社ではない。オープンロジについてpiyologが11/19時点に収集した「99件の関連公表」は、公表主体・再委託・ブランド等の重複可能性があるため、**99社として掲載していない**。https://piyolog.hatenadiary.jp/entry/2026/11/19/183634
- 注目すべき公表の一次資料：オープンロジ第2報 https://corp.openlogi.com/news/notice/notice-20261117/ 、鹿島アントラーズ https://www.antlers.co.jp/blogs/news/261118ytxj2u 、Brave group https://bravegroup.co.jp/news/12429/ 、テリロジーHD https://www.terilogy-hd.com/news/8168.html 、NTTデータ https://www.nttdata.com/global/ja/news/release/2026/110200/ 、Huntress https://www.huntress.com/blog/klue-breach-investigation 、HackerOne https://www.hackerone.com/security-updates/klue-2026-06 、OneTrust https://www.onetrust.com/blog/update-from-onetrust-on-klue-salesforce-security-incident/ 。
- 11/17のChatPlus不正アクセスは引き続き、複数の独立顧客企業のデータ影響を一次情報だけでは確認できず、追加を保留。https://www.chatplus.jp/news/news20261117/


## 2026-11-21 公表確認下限と波及階層の追加

一次資料で裏付けた新しい比較軸を追加した。

- `public_lower_count`, `public_lower_unit`, `public_lower_kind`, `public_lower_basis`: **公表を確認できる対象組織の下限・分類別の公式数値**。例えばPLAIDの754社は「外部連携用認証情報」分類の対象社数で、全区分の重複除外後のユニーク社数ではない。Cuenoteの42社は10/26に新たに通知した42社で、49システムの最終法人数ではない。個別公表を集計した下限と、ベンダー公式の対象社数を同じ解釈で扱わない。
- `tenant_count`, `tenant_unit`, `tenant_basis`: 例えばConnectWiseに関するHuntressの162 **M365テナント不正サインイン**。162法人の情報持ち出しを意味しない。
- `indirect_lower_count`, `indirect_lower_unit`, `indirect_lower_basis`: 取引先への**間接波及**。Fireworks AI→Notion→Bloom→Bloom取引先61社は、Notion利用企業6法人（一次公表下限）と階層が異なり足し合わせない。
- `impact_path`: 共通サプライヤーから直接委託先、再委託・中間事業者、最終利用組織への伝播関係。
- `tracking_status`: `included` は多社への影響が一次資料等で裏付けられた事故、`monitor` は多社での漏洩確定という要件がまだ満たされない監視候補。ページの掲載行数と「集計対象事故件数」を混同しない。

[impact-evidence.csv](impact-evidence.csv) は事故IDを親とする**企業・集計区分の一次資料台帳**。事業者名、関係層（`direct_customer`, `downstream_customer`, `indirect_customer`, `indirect_aggregate`, `official_category`, `technical_system`等）、状態（`confirmed_exfiltration`, `possible_exposure`等）、出典URL、公表日を保存する。個別企業の公表を確認したら**親事故IDにひも付けて増やす**。同じ事故で別IDを新設しない。

### 今回の更新と根拠

- **PLAID**：旧60〜320社の根拠薄弱な試算を廃止。11/20公式 [KARTE調査結果](https://plaid.co.jp/news/20261120/) の認証情報754社、連携データ570社、行動解析487社、キャッシュ最大409社を分類別の公式数として保持。重複しており合算不可。終了済み契約も一部対象。
- **CUENOTE**：旧35〜49社の推計を廃止。10/26の [公式事故時系列](https://www.cuenote.jp/support/news-incident.html) で追加通知42社が確認できる。11/11の [第三報](https://www.ymir.co.jp/info/ymir-information20261111.html) で流出確認49専用システム、延べ47,864,147件。42社＋49システムは合算不可。
- **OPENLOGI**：発表で実名照合できる4法人（鹿島アントラーズ、Brave group、WFS、THINKR）を一次資料に紐付け。うち3法人は流出を確認、WFSは自社情報の流出可能性。THINKRは [アカツキ／CRAYONを介した再委託](https://thinkr.jp/update/1203/) として別層に分類。4法人は荷主全体の総数ではない。
- **SMBC-CF**：千葉興業銀行と十八親和銀行の2行を一次公表下限として登録。提携金融機関全体の数は未確認。
- **CONNECTWISE-SKYKICK**：162 M365テナントの不正サインインを **テナント観測** として分離し、情報持ち出しの確定数として表示しない。
- **FIREWORKS-NOTION**：新規。Notion公式によると影響はNotionワークスペースの **1%未満**（絶対数は未公表）。マネーフォワードグループ3法人、ジーニー／JAPAN AIの2法人、Bloomの1法人＝計6法人が一次公表で確認できる。Bloomが通知した取引先61社は別階層。すべての利用企業の確定被害・漏洩を意味しない。[Notionの事故通知](https://www.notion.com/en-gb/security/advisories/security-incident-involving-a-third-party-ai-vendor)。
- **INFCURION-WALLET**：新規の **監視候補**。11/20第二報で一部提供先の個人情報最大約25万件の流出を確認したが、複数の別法人の情報流出が確認できるか不明。他提供先での緊急点検は漏洩確定と別。[提供元第二報](https://infcurion.com/news/news-20261120_002/)。

前回公開20件から、新規事故本計上1件＋監視候補1件を追加してCSV計22行（**本計上21件、監視候補1件**）。一事故1レコード。公表確認下限・技術テナント・間接波及は単位・階層・判定が異なるので、横断合計は作らない。

### 日次更新の注意

日次更新時は **data.csv の39列を削らず維持**し、`impact-evidence.csv` の個別公表根拠も追加・更新する。 `public_lower_count` は「独立影響法人数の確定総数」を意味しない。 `tracking_status=monitor` は多社漏洩ランキングには入れず、根拠が揃ったときだけincludedへ変更する。HTMLの内蔵レコードはオフラインフォールバックとしてCSVと同期し、表示スクリプト・波及階層の機能を壊さない。訂正時は日付と理由を必ず記録する。


### 2026-11-21 再監査：推計根拠の是正

- **ATLINK**：以前の独立事業者試算200〜700は、一次情報で未確認の787施設という母数に依存していたため廃止。`est_low` / `est_high` を空欄とし、HTML内蔵フォールバックも同期。実際の情報取得はメドレーの公式公表で確認できるが、対象医療機関の独立法人数は未確認。
- 被害企業側公表の照合を拡大し、`impact-evidence.csv` にKARTE、OPENLOGI、CUENOTE、GOQ、INFCURIONなどを追加。被害可能性・影響なし・調査中は確定流出企業に数えない。


- **STUDIO（2026-11-21新規追加）**：2026/10/16のStudio公式一次公表と顧客側の個別一次発表を突合。マネーフォワードグループ5法人、SmartHRグループ5法人、Luup1法人、湘南国際村協会1法人、デジタル庁1機関の計13主体を識別。これは公開確認下限であり、総対象社数・実際のデータ取得確定社数ではない。Studioは実際の第三者取得を確認しておらず「漏洩可能性」として管理。Webサイト、プロジェクト、フォーム、法人、行政機関を混同しない。


## 2026-11-21 公開UI再設計

- ファーストビューに比較の問い、事故数、証拠台帳行数、直近の更新を表示。
- 公式の企業・事業者数、被害先一次公表からの確認下限、店舗・契約・総数未確定の3群を分離。群をまたいだ数値順位は設けない。推計は詳細の折りたたみ内に隔離。
- 事故名から詳細を開くと、影響経路、提供元公式発表、個別の被害企業・自治体側一次発表、調査上の留保を参照可能。
- データCSV 39列、impact-evidence.csv 9列を維持。HTMLに23事故・55証拠行をフォールバックとして保持し、公開時は両CSVを no-store で取得。


## 2026-11-21 日次横断レビュー（被害企業名からの逆引き）

- 新たな**正式計上事故2件**：Schoo Swing（公式確認77校の代表者情報、別に1校教員9名：学校の重複不明）、GIS北海道→リムゲート（再委託先の端末感染を受け岩見沢市・新得町・留萌市の3自治体が漏えい可能性を公表、流出実証は未確認）。どちらも社数・人数・学校数を混同しない。
- **監視候補2件**：チャットプラス（ワールドの利用・調査は確認、複数法人への流出の有無は未確定）、Restartz/インフォマート V-Manage（最大6件の個人データ影響可能性、6企業ではない）。既存の INFCURION-WALLET も監視に留める。
- **SCALA-IASK**：大和証券・損保ジャパン・オリックス生命の直接一次発表を追加、シチズン時計は従来記録を維持。公式の持ち出し確定4社は変更しない。大和証券の提携先として四国銀行・岩手銀行が個別公表しており、別階層の**間接波及2行**とした。auじぶん銀行の「影響なし」公表は維持し、4社の被害数へ足さない。元事故11/13第二報: https://scala-com.jp/news/2026/11-1/ 。
- **OPENLOGI**：被害企業の一次発表を9主体（株式会社・NPO等、流出確認／可能性混在）まで名寄せ。新規THECOO公表 https://prtimes.jp/main/html/rd/p/000000637.000015650.html を追加。提供元の全荷主数は未公表のまま。9主体は第三者集計の99公表件数に相当せず合算不可。
- **FIREWORKS-NOTION**：既登録の6利用法人に弥生、日建設計、ENSAPIA Tokyo、インフォマートを加え、**実名公表確認下限10法人**。日建グループ10社を丸ごと被害法人として計上しない。インフォマート11/20第二報の「取引先関連84件・従業員77件」は法人数ではない。Bloom取引先61社の間接波及は別階層のまま。
- **PLAID**：ワールド・ティンパンアレイという二つの独立法人の公表を追加。ただし11/20公式認証情報754社、KARTE連携570社、行動解析487社、キャッシュ最大409社は引き続き重複する分類別数値。
- **ARARA**：インフォマートによるアララメッセージの情報流出確認（メールアドレス3,577件）を公式確認の**実名被害法人下限1社**として追加。契約企業の参考最大380社、試算250〜380社とは別指標。
- 新規証拠行**20件**：Schooの公式カテゴリー2、GIS北海道の3自治体、SCALAの直接3と提携銀行2、Fireworks/Notionの利用法人4、Openlogiの法人1、PLAIDの法人2、ARARAの法人1、ChatPlusの調査中法人1、V-Manageの分類別公表1。
- 発見経路：サプライヤー側の新規公式発表**4本**（Schoo、GIS北海道、チャットプラス、Restartz/V-Manage）、被害・利用企業／自治体の一次公表を逆引きして新たに台帳へ付加した**17件**（地域3、スカラ関連5、Notion関連4、オープンロジ1、PLAID2、ARARA1、ChatPlus1）。**影響なしの再照合1件（auじぶん銀行）**で、新規の影響なし確認は0件。旧公表日でも台帳への追記は本日。
- CSVは **39列**、証拠台帳は **9列**、事故は合計 **27件（正式24、監視3）**。実名一次公表を追加した数は全影響法人数の確定総計ではない。異なる影響経路間の数字や同じ会社の異なる事故を合算しない。
- 注意：発表のなかった日・続報が不明なサプライヤーの `source_date` は変更しない。元の `est_low` / `est_high`、テナント162、Bloom取引先61、ブラストメール421契約・販売管理関連33,382レコード等を維持。すべての事故の確定流出法人を網羅しているわけではなく、追加証拠がなければ空欄とする。


## 2026-11-21: 影響データ規模指標の実装

- 追加ファイル `impact-metrics.csv` は 19 件の一次公表数値を、既存事故IDにひも付ける。現在収録27事故のうち、定量一次公表が確認できた事故のみ数値行を持ち、他は未確認（ゼロではない）。
- `certainty`: confirmed_exfiltration（取得・流出確認）、affected_scope（漏えい対象範囲）、possible_exposure（漏えい可能性）、maximum_possible（上限）を区別する。
- `aggregation_scope`: incident_total（提供元の事故全体数値）、company_subset（被害企業側の部分集合）、subset（明示的な内数）、different_dataset（別の集合）、attack_abuse（攻撃転用）を区別する。異なる単位・重複・部分集合を集計しない。
- プレイドのZOZO公表はZOZOTOWN約1,518万人、WEAR約1,393万人、担当者約2.4万人を別レコードで管理。約4.7万人はZOZOTOWNの内数。プレイドの各社公表を集計した「延べ1億件超」は対象人数・レコードの混在、重複や最大値を伴うため現時点で確定集計としては登録しない。原典一次資料の照合を経て事故全体の部分集計を検討する。
- フロントエンドに「影響データ規模」セクションを追加。レコード・アドレス／人数／その他を切り替え、一次URLと確度を必ず表示。CSV取得失敗時はHTML内蔵19数値を使う。
- メール送信713万通は流出件数ではなく攻撃転用量として別表示し、Eストアーのクレジットカード対象約209.69万人、ZOZOの約4.7万人は各母数の内数としてランキングから除く。

## 2026-11-22 日次レビュー：過去事故の再発見と実名顧客側の再照合

- 新規正式計上 **KDDI-ISP-MAIL**。6/23にKDDIが対象ISP **6独立法人**（STNet、KDDIウェブコミュニケーションズ、JCOM、中部テレコミュニケーション、ニフティ、ビッグローブ）を公表。5/16以降の侵入を6/17検知。7/6発表・7/21訂正で流出確認は電子メールアドレス **12,231,954名分**、パスワード **7,616,173名分（内数）**。初報最大1,422万は更新前の上限。別基盤のau／UQ／au one netメールはKDDIが影響なしと公表。CATV再提供先は6直接ISPへ加算しない。資料：https://newsroom.kddi.com/news/assets/2026/kddi_nr_s-71_4593/kddi_nr_s-71_4593_pdf_01.pdf ／ https://newsroom.kddi.com/news/assets/2026/kddi_nr_s-73_4619/kddi_nr_s-73_4619_pdf_01.pdf 。
- **OPENLOGI**：個別一次公表 **9→14独立法人・団体（+5）**。バルス（SPWN）、ピクシブ（pixivFANBOX、過去出荷先30件）、Blue Flint（SUSABI GAMES）、ゼネラル（nocria）、マイネットを追加。確定流出、可能性、調査中が混在し14社の流出確定とは言わない。一次資料：https://www.pixiv.co.jp/2026/11/20/163000 ／ https://www.mynet.co.jp/news/info/251111 。
- **PLAID**：三井住友銀行の11/20発表 https://www.smbc.co.jp/news/pdf/j20261120_01.pdf を証拠・影響量へ追加。属性・フラグデータ最大約1,400万件の漏えいだが、氏名・連絡先・口座番号を含まず、1,400万人または1,400万契約と読み替えない。提供元の754/570/487/409社（重複区分）は維持。
- **INFCURION-WALLET**：11/21第三報 https://infcurion.com/news/news-20261121_001/ へ更新。Payどんを運営する4行庫が11/20共同公表 https://www.kagin.co.jp/important/20261120_094.html で **251,172件**流出確認。しかし4行庫は1共同サービスであり、4独立漏えい提供先という意味ではない。提供元は非対象の緊急点検済み提供先で侵入・漏えいなしを報告。**monitor維持**。
- **ARARA**：上と**独立した**11/4メール漏えいで、Payどん4共同行庫が11/10 **125,972メールアドレス**流出を公表 https://www.kagin.co.jp/important/20261110_075.html 。インフォマート1法人＋Payどん共同4行庫で公表主体 **1→5**、ただしPayどんは同じデータ集合1件を共有し5独立流出データではない。81,329,467件の部分集合、加算不可。
- 事故 **27→28件（正式24→25、監視3のまま）**、証拠 **75→95行（+20）**、影響件数指標 **19→25行（+6）**。間接波及の既存数（OPENLOGIのTHINKR1、Fireworks/NotionのBloom61、SCALAの提携銀行2）は維持し、共同運営4行庫は別の間接法人数へ重複加算しない。推定レンジ数値修正0件。
- 今回実際に確認した一次公表文書：サプライヤー起点の未収録文書2本（KDDI初報・確報）と更新1本（インフキュリオン11/21第三報）、顧客・委託先側の新規照合文書13本（KDDI関連5、オープンロジ関連5、PLAID関連1、Payどん2）。同一共同文書の4行庫は4証拠行だが1公表文書。影響なしの新規確認：KDDI別メールサービス1組（au/UQ/au one net）。件数は今回の調査範囲のみで、全インターネットの網羅率ではない。
- data.csv **39列**、impact-evidence.csv **9列**、impact-metrics.csv **11列**を維持。HTMLの3種類のフォールバックを同期、CSV再パース、事故ID一意性、一次資料紐付け、JavaScript構文を検証。ブラストメールの421契約と33,382販売管理レコードは従来どおり別集計とする。


## 2026-11-23 日次レビュー（被害側一次公表の逆引き拡充）

- **正式計上25事故、監視候補3件を維持（新規事故0）**。過去掲載を全数に見せない。対象期間2026年5月5日以降の公表事案を引き続き追跡。
- **FIREWORKS-NOTION**：実名で識別できるNotion利用先の一次公表下限を **10→30法人**に拡張。追加20法人を `impact-evidence.csv` へ記録。すべてFireworks AIの一つの事故であり、Notion利用企業による個別公表を新事故として計上しない。Safieグループ3法人は一次資料に社名明記があるため3法人として扱い、ブランドやワークスペースは足さない。漏えい確認と可能性を個別行の `impact_status` で区別。**全体の被害法人総数ではない**。
- **OPENLOGI**：実名一次公表の下限 **14→15主体**。VAZの告知を新たに発見。直接荷主の1主体に加えたが、流出が確認できた主体数とは区別。Blue Flintの本人公表を再照合し `possible_exposure` から `confirmed_exfiltration` に判定訂正。
- **CUENOTE**：顧客側公表3社（アイスタイル、アスマーク、サイボウズ）を同一事故IDへ追加。**10/26に追加通知した42社**と**49専用システム**を同一母数として加算せず、公式下限は42のまま。サイボウズ23,392件は47,864,147件の部分集合。
- **SCALA-IASK**：シチズン時計の一次ソースURLを正式企業サイトへ訂正。i-askの4社・552,179件という11/13公式確認値と『影響なし』の別法人を混同しない。
- **FIREWORKSの間接波及**：Bloomが通知した取引先61社は個社実名なしの集約値として保持し、Notion利用先30法人とは合算しない。Notionの『全ワークスペース1%未満』も法人数ではない。
- **INFCURION-WALLET** は現時点で `monitor` を維持。Payどん共同4行庫の単一サービスの事故を複数独立提供先として計上しない。
- 更新された一次公表例： [IVRy 11/20の75件訂正](https://shinbara.ivry.jp/corporate/news/4wu8ght2l2/)、[Nstock 11/20](https://nstock.co.jp/news/20261120-security-notice)、[リバスタ第二報11/20](https://www.rvsta.co.jp/news/20261120-2/)、[Safieグループ](https://safie.co.jp/news/5207/)、[VAZ／オープンロジ](https://vaz.co.jp/topics/7820/)、[サイボウズ／Cuenote](https://topics.cybozu.co.jp/news/2026/10/28-19557.html)。各一次資料の完全なリンクは `impact-evidence.csv` に保持。
- 今回追加した被害企業側の**一次公表は24法人・団体行**（Fireworks20、Cuenote3、オープンロジ1）。公表日には11月23日より前の発見漏れも含まれる。新規のサプライヤー公式事故発表は確認できず。影響なしの新規一次確認は0件（サイボウズが自社製品の非影響を明示するが、同社の配信先情報は流出確認）。
- 影響データ規模指標は2行追加（IVRy取引先75件・Cuenoteのサイボウズ23,392件）。いずれも親事故の総数には加算しない。

## 2026-11-24 日次レビュー（サプライヤー名からの逆引き）

掲載28事案（正式25、監視3）のサプライヤー名・製品名を再検索。新しい一次公表を照合できた事案の根拠と規模を更新した。個別公表は公表時点の判定で記録し、提供元の総数や別の委託階層に加算しない。

- **SCALA-IASK**：11/13の持ち出し確認は4社・延べ552,179件。各社の公表値を5指標として追加。提供元は社名別の確定内訳を公表していない。四国銀行と岩手銀行は大和証券の提携先として案内した2行。東武鉄道の「閲覧・取得の形跡は確認されていない」とする公表は二次資料から把握したが、元の公式PDFが404のため一次資料台帳への追加を保留した。[提供元第2報](https://scala-com.jp/news/2026/11-1/)、[東武鉄道の公表を引用した記事](https://itpostjp.com/security/scala-communications-i-ask-five-companies-tobu-railway/)
- **STUDIO**：自社サイトにStudioを利用した株式会社スカラ、電通、ヴェオリア・ジャパン、伊那市、美唄市の公表を追加。公表下限は13→18主体。美唄市はFoundingBaseを介した再委託の事例。株式会社スカラの2フォームは29件と109件で、i-askとは別の事案。[スカラの公表](https://www.scalagrp.jp/news/20261020scala)、[美唄市の公表](https://www.city.bibai.hokkaido.jp/soshiki/3/32854.html)
- **SMBC-CF**：流出を一次公表した提携銀行は2→7行。提供元の初報の最大320,118名と、対象行が公表した確定値・上限をそれぞれ掲載。[提供元初報](https://www.smbc-cf.com/news/data/2026/11/news_20261105.pdf)、[筑波銀行第2報](https://www.tsukubabank.co.jp/cms/article/df287fec49a6059039801f8f441b2dd0c1154c3c/)
- **ARARA／OPENLOGI**：漏えいを公表したアララ関連の実名主体は5→7。オープンロジの実名公表は15→17主体（漏えい確認、可能性、調査中を含む）。[TKC](https://www.tkc.jp/news/2026/20261109_1/)、[三井住友銀行](https://www2.smbc.co.jp/news/pdf/j20261105_02.pdf)、[パイロット](https://www.pilot.co.jp/information/01/2026/11/11/post_243.html)、[BONX](https://bonx.co/ja/news-release/20261118-2/)
- **CHATPLUS**：3社が自社利用者情報の影響可能性を公表。ワールドは対象該当性を調査中。複数法人での持ち出しは未確認のため監視を継続。[THK](https://www.thk.com/jp/ja/news/company/article-19112026-1.html)、[コグニビジョン](https://www.cognivision.jp/news/2026/post_288/)、[トーセイ・コミュニティ](https://www.tosei-com.co.jp/news/detail/75)
- **CUENOTE／GOQ／ATLINK／COMSBI／KLUE**：Peachの8,997,106件や河合楽器の漏えい未確認、エムボックスと俵IVFクリニックの個別公表、COMSBIの基盤別公表、Klueの提供元調査報告とLink11の顧客側公表を追加。[一次資料台帳](impact-evidence.csv)、[規模指標](impact-metrics.csv)


## 2026-11-24 日次レビュー：未収録の共通基盤と間接波及

- 正式計上3件追加：PRESTIGE-PCS（最大約550万件は重複込み、一次公表5主体中確認4・可能性1）、OPTIMIZELY-WEB（複数顧客プロジェクトの権限侵害、顧客の5%未満、取得件数未確認）、OPEN-BIZROBO（約560社・約1000アカウントの認証サーバー情報への不正アクセス。流出確定社数ではない）。提供元一次資料：https://www.prestigein.com/Portals/0/pdf/NEWS/news_20261102_01.pdf ／ https://support.optimizely.com/hc/en-us/articles/50521849710605-Security-Advisory-Web-Experimentation-Security-Incident-Updated-November-19-2026 ／ https://open.co.jp/blog/202611181500/。
- 監視候補2件追加：ILL-SAAS-TEST（11/22公表、検証環境漏えい、複数独立顧客の影響未確定）、SAGAWA-TRACKING（最大約5323万件の可能性、個別荷主2社は調査中）。https://www.ill.co.jp/info/261122/ ／ https://www2.sagawa-exp.co.jp/information/detail/430/。佐川の別サービス11/20報告と合算しない。
- OPENLOGIの実名一次公表17→23主体（確定・可能性・調査中混在）、間接波及1→3法人（THINKR、東映アニメーション、グレイ・パーカー・サービス。23の内数）。直接契約を終了したカバーの過去出荷情報も追加。https://corp.toei-anim.co.jp/ja/press/press815000909226104953.html ／ https://shop.hololivepro.com/blogs/news/shipping_openlogi_databreach_20261117。ユナイテッドアローズ国内公式サイトは影響なしだが法人全体は影響あり。
- ARARA：TKC経由の四日市市・大阪市（確認）、真岡市（可能性）を間接波及3自治体として登録。直接側の7公表主体に合算しない。https://www.city.yokkaichi.lg.jp/www/contents/1795153896952/index.html ／ https://www.city.osaka.lg.jp/ictsenryakushitsu/page/0000691479.html ／ https://www.city.moka.lg.jp/kakuka/digital_senryaku/oshirase/27550.html。
- SONIC-COMSBI-SAAS：日宣とむさしの村の2法人を確認下限とする。https://www.musashinomura.co.jp/news/20261121/。FIREWORKS-NOTION：エナーバンク追加で30→31法人。Bloom取引先61社は別階層で維持。
- 推定レンジ変更0。新規サプライヤー公式事故資料5本、被害企業・自治体側の追加一次資料18本（うち佐川2社は該当性調査中）、影響なしの範囲確認1件（UA国内公式サイト、法人単位ではない）。既存9事故の最新公表を検索した範囲では、上記以外に反映可能な変更なし。網羅確認ではない。
- CSV 33行（正式28／監視5）、証拠165行、規模指標48行。39/9/11列と親事故ID、フォールバックを検証。

### 11/24 追加照合・表示訂正

- ARARA：コングレ464件の公表を追加し直接・共同公表主体7→8、TKC経由の堺市64,073件を追加し間接波及3→4自治体（確定3・可能性1）。
- LAFOOL：リロクラブOEM経由33社・4,741名を別階層で登録。182社・24,232名に加算しない。
- GOQ：越後製菓、MTGを追加。個別実名確認3法人（公式1,694店舗とは別）。BLASTMAIL：カカオピッコマ・ウェブエックス2法人の公表を追加（421契約、33,382レコードとは別）。CUENOTE：NTTPCの60,929件を追加（42通知先／49専用システムの指標は不変）。
- NAVC：11/20第三報に更新、175施設／320,720件の可能性に変更なし。ATLINK：11/19再開情報を追記、影響施設数は未確定。
- OPEN-BIZROBO：約560社を数学的下限と誤認させないよう下限列を空欄とし、公式概数と潜在母数に維持。東武鉄道の一次PDFは依然404のため追加保留。ソフト99の一次ページ本文は取得タイムアウトで追加保留。
- 今回の追加照合は顧客・自治体側8資料（OEM集約行を含む9証拠行）、提供元続報2資料。今回実行の合計は新規5事故（正式3、監視2）、顧客側26資料、証拠29行、規模指標16行を追加。正式28／監視5、証拠174、規模指標57。推定レンジ変更なし。


## 2026-11-25 日次レビュー

- 正式計上追加：DENTSU-TONARIWA（11/12公式で2社の漏えい確認、パソナ・日本郵便の個別公表。重複不明で足さない）、LENDY-SERVICING（IDOM・沖縄銀行の2法人、閲覧確認・外部流出可能性）。監視追加：MEDIA4U-SMS（7/14初報、10/30最終報、95,412管理レコード。館山市とOEM提供者の公表を確認、複数独立顧客の個別対象性は未確定）。
- CHATPLUS：既存の複数顧客の一次公表に基づき、漏えい可能性も対象とする収録条件に合わせ監視から正式計上へ訂正。THK・コグニビジョンの公式再照合。ワールドは調査中のまま。
- FIREWORKS-NOTION：31→34法人（SecureNavi、SmartHR、ワンキャリア）。日建設計の漏えい判定を公式文言に合わせ訂正。Bloom間接61社は維持。
- ARARA：直接・共同公表8→10主体（アソビュー、バルテスHD）、間接4→7自治体・法人（電子チケット販売経由の3法人、可能性）。各階層を合算しない。
- PLAID：TSI、HYBESの実名証拠追加。PRESTIGE-PCS：5→6主体、IDOM 694件は漏えい疑い。LENDYとは独立。
- 一次資料：https://www.dentsudigital.co.jp/news/updates/services/2026-1112-001112 ／ https://idom-inc.com/news/press/20261106-38772.html ／ https://www.okinawa-bank.co.jp/news_release/2026110600037/file_contents/nr.pdf ／ https://www.media4u.co.jp/news/3391。新規サプライヤー起点事故の一次発表4本（電通初報・第二報、メディア4u初報・最終報）、被害・利用側追加資料16本（共同公表・同一URLを一意に数える）。新規影響なしの独立法人確認0。推定レンジ変更なし。
- 合計：正式31／監視5、証拠193行、規模指標66行。全期間・海外・既存案件の検索を実施したが全候補の網羅は未確認。出典が取得できないものは保留。

- 追加照合：BLASTMAILのアルク第3報（11/13）で約32万件の漏えい確認、実名公表下限2→3法人。ほかのメールマガジンの漏えい未確認は法人全体の影響なしと数えない。https://www.alc.co.jp/2026/10/23/1996 。国立美術館の公表日は月のみ、メディア4uの不正SMS送信280件は流出ではなく悪用確認として分類。


## 2026-11-26 日次レビュー

- 新規正式計上3事故：NORTHFLANK-SECRETS（顧客チーム1.5%・シークレット値1.8%）、RAILWAY-ENV（最大約10万ワークスペース・1.85%、潜在範囲）、ZEABUR-OCT（専用サーバー101、DBコンテナ865で読み取り操作、取得量不明）。いずれも独立法人数への換算はしない。一次資料：https://northflank.com/blog/incident-report-october-30-security-incident ／ https://blog.railway.com/p/preliminary-report-october-security-incident ／ https://zeabur.com/en-US/blogs/october-2026-security-incident。
- 監視追加 RINGBELL-GIFT：東京都の委託サイト不正アクセス・11/25ギフト利用不能等は関連調査中。他の独立提供先への波及未確認。https://www.metro.tokyo.lg.jp/information/press/2026/11/2026112507。
- PLAID：JCB・ミスターマックス・グロービス・雨風太陽、間接2法人（福井銀行・福井カード）を追加。JCB最大15万件は管理コード、MrMax最大1,806,330件、雨風太陽は消費者944,885人、生産者等10,164人、追加31名、アドレス959,452件（別単位）。公式754/570/487/409社は維持し合算しない。https://www.jcb.co.jp/release/pdf/oshirase_20261125.pdf ／ https://www.mrmaxhd.co.jp/release/upload/20261125_release.pdf ／ https://ame-kaze-taiyo.jp/news/2026112516004585/。
- FIREWORKS-NOTION：実名公表下限34→36法人。L is B、ナンバーナインを追加。Bloom間接61社は維持。Fireworks 11/17公式で別々の2侵害と判明したが、Notionの対象データの帰属が公式に明示されないため別IDの追加・Cursor等の合算は保留。https://fireworks.ai/security-bulletins。
- E-STORE：PFU最終報76,318名（受注78,873件と別単位）、キングジムの過去利用サイトの公表を追加。実名公表下限2法人、7,858店舗に加算しない。https://www.pfu.ricoh.com/news/2026/news261124.html。
- ARARA：10主体と表示文言の不一致を訂正。既存の間接7主体は変更なし。推定レンジ変更なし。サイバーエージェント／サツドラは他の独立顧客波及の一次確認がなく未掲載。スカラの公式4社は維持。今回の全期間・既存事故の調査は部分的であり、全候補の網羅は未確認。
- 正式34／監視6、証拠208行（+15）、規模指標73行（+7）。39/9/11列、ID・参照整合性、CSV再パース、HTML内蔵データの一致を検証。JS：構文確認済み。

- 追加照合：Railway 11/10確報（https://blog.railway.com/p/incident-report-october-security-incident）に更新。1,852ユーザーの連携トークンの復号・353ビルド履歴の読み取りを確認。約10万ワークスペースは引き続き上限。Notionの公表確認下限36法人（既存34＋2、既存3法人の証拠行で空欄だった数量を1法人に補完）。最終：正式34／監視6、証拠211行、規模指標73行。


## 2026-11-27 日次レビュー

- 新規正式3事故：TMERDE-ECOPOINT（最大9.8万人の可能性、自治体3公表）、ARCADIA-RAIDEN（10/13初報、11/19第27報、自治体6の漏えい可能性公表、別に生駒市の復旧公表）、THINCA-INTERNAL（契約企業・OEM先等の情報5,286件、うち個人情報4,777件、法人数不明、カイクラ本体の侵害未確認）。一次資料：https://www.tm-erde.co.jp/2026/11/24/3533/ ／ https://raiden.site.ktaiwork.jp/ ／ https://www.thinca.co.jp/news/incident1126/。
- PLAID：実名9法人を追加、ワールド・ティンパンアレイの続報2行を追加。四国電力約85万件、Peach最大約944万延べ件、アテニア最大663,481件。公式754/570/487/409社と間接2法人は維持。PeachのCuenote事故とは区別。アテニアは2019/5利用終了。
- ARARA：GMOメイクショップ追加で直接・共同公表10→11主体、間接7→10主体（イーグローバレッジ、北海道電力、柏市）。柏市のRAIDEN事故とは別。推計レンジ変更なし。
- 今回の照合範囲は部分的。Flight CentreのASX報告は独立代理店の個別影響と委託先名が未確定のため保留。ワイメール等も別途確認が必要。東武鉄道の一次資料は今回未取得。新規の法人単位影響なし確認0。
- 正式37／監視6、証拠236行（+25）、規模指標89行（+16）。39/9/11列、ID・参照整合性、CSV再パース、HTML内蔵データ一致を確認。

## 2026-11-28 日次レビュー

- IDCF-CLOUDを正式追加。10/7第2報の495企業・自治体は障害影響範囲。10/27第7報で最大71社の登録情報への不正照会、最大31社（31件）の個人名等、最大4件のパスワード変更を確認。顧客仮想サーバーの外部流出なしと公表され、照会情報の持ち出し痕跡も未確認。漏えい件数ではなく不正アクセス区分。https://www.idcf.jp/news/topics/20261007002 ／ https://www.idcf.jp/news/topics/20261027001
- PLAID：しまむら第2報、三菱地所8サービス、ユニファ第二報を追加。間接公表下限2→7主体（Mikatano経由2行、ルクミー経由3自治体）。佐倉市は市内施設の影響調査中で別記。754/570/487/409社は維持。https://www.shimamura.gr.jp/assets-c/uploads/release20261127_Informationleak2.pdf ／ https://www.mec.co.jp/news/notice_detail/mec/261126.pdf ／ https://unifa-e.com/news/info/20261120-info_news1120
- ARCADIA-RAIDEN：漏えい可能性公表6→10自治体。北九州市・滋賀県・佐倉市・軽井沢町。伊賀市の対象外、吉野川市の未確認を区別し除外。TMERDE-ECOPOINT：3→4自治体（久御山町）。
- 新規正式1、既存3事故の証拠更新、訂正0、推定レンジ変更0。正式38／監視6、証拠253行、規模指標101行。サプライヤー起点の未登録公式文書2本、被害・利用企業・自治体側16資料、対象外の新規確認1自治体。既存事故の照合・全期間検索は部分的で網羅未確認。日経・中国銀行等は個別一次資料本文未確認のため未反映。

### 2026-11-28 追加照合

- ARARA: 直接・共同公表11→13主体（セガ・セガ フェイブ）、間接10→14主体（GMOメイクショップ経由4法人）。共同公表・親事故の件数と合算しない。
- GOQ: イチネンネットの11/27公表を追加、実名確認下限3→4法人。7,694名と7,271注文は別単位、自社サイト分は内数。公式検索索引本文で確認。
- CUENOTE: アイスタイル11/25続報を追加、通知42社・専用49システムは不変。
- 本日最終: 正式38、監視6、証拠261行、影響指標106行。新規1、既存6事故更新、推計変更なし。サプライヤー側2資料、被害側23資料（更新文書含む）、影響対象外1自治体。全候補の網羅調査および公開サイトの実ブラウザ表示は未完了。

## 2026-11-29 日次レビュー

- 新規正式2事故：AMADEUS-PSS（国内直接3法人・ANA経由4法人の不正参照形跡、持ち出し確定とは区別。JAL/JTA共同約92,000名、ANA約37,800名は加算しない。IBEX自社購入分は参照なし）。IGREKS-YMAIL（直接公表4主体、漏えい又はおそれ22,527件、フィッシングとみられる送信1,341,744件は別指標）。一次資料：https://www.jal.co.jp/en-jp/news/general/2026/other/261028.html ／ https://igreks.jp/archives/782。
- ARARA：実名公表下限13→15主体（https://www.hitou.or.jp/static/security_incident_20261127 ／ https://www.kawajun.co.jp/news/keyuca/notification-of-unauthorized-access-20261111-2/）。間接14主体は維持。81,329,467メールアドレスの指標判定を「確認・可能性混在」に訂正。日本秘湯を守る会・河淳とも初回の対象外通知が続報で訂正された。PLAID：https://www.kazuma-inc.jp/news/2026/11/incident-20261126/ 26,547件を追加、公式分類数は維持。BLASTMAIL：https://gmo-fg.com/news/2026/11/20261111110000.html 配信先アドレスの漏えい確認なし、法人全体の影響なしとは断定しない。
- 正式40／監視6、証拠277行、規模指標115行。新規2、既存3事故更新（続報・証拠追加）、判定訂正1、推計変更なし。新規収録一次資料：提供元1 URL（複数報）、被害・利用側16主体分・15 URL（共同発表1、限定範囲の非影響2主体を含む）。影響なしは限定範囲2件（IBEX、GMOフィナンシャルゲート）。海外のAmadeus個別被害、全既掲載事故および全候補の網羅照合は未完了。


## 2026-11-30 日次レビュー

- 過去事故の再発見：YAMATO-POSTPAYを正式計上。9/28検知、9/29初報、10/16第4報で利用者約526万件、届け先約5万件、加盟店情報約4,100件の持ち出し確認。加盟店レコードを独立法人数に換算しない。https://www.yamato-hd.co.jp/important/info_260929_1.html
- DIGITAL-GSS-VPNは監視追加。9/11の約24.6万件は漏えい可能性、影響機関数は未確認。11/20ファイル共有の公表は独立性・個別機関の影響が未確認につき別IDを付与しない。https://www.digital.go.jp/news/2026-0911-01 ／ https://www.digital.go.jp/press/a966ee61-478c-4194-8f13-f97599fae986
- ARCADIA-RAIDEN：10→14自治体（昭島市、紀宝町、西東京市、芝山町）。越前市は市固有の影響調査中で除外。TMERDE-ECOPOINT：4→5自治体（鳥取県）。
- ARARA：直接・共同公表15→17主体（IIJ、カカクコム）。間接14維持。PLAID：ベネッセ・モアクトを追加、広島県のモアクト経由で間接7→8主体。754/570/487/409社を維持。CUENOTE：ライフカードの339,610契約の漏えい可能性を登録、42社・49システムは維持。
- ビックカメラ11/27自社システム公表はアララ事故等と別と明記。グループ内共通基盤の外部サプライヤー該当性は未確認で今回未計上。ライフネット生命のPDFは取得できず保留。スカラ11/13公式4社を再確認。全期間・海外・既存事故の調査は部分的で網羅未確認。
- 正式41／監視7、証拠291行、影響指標130行。新規正式1、監視1、既存5事故の証拠更新、訂正0、推計変更0。新規収録の提供元2資料、被害・利用側12資料（越前市の調査中を含む）。独立法人単位の新規影響なし0（西東京市の別サービス、ベネッセの一部サービスは対象外）。

## 2026-12-01 日次レビュー

- 正式5事故追加：IIJ-ISP-MAILSAAS（最大13事業者・最大309,342件、実取得調査中）、WHI-CYDAS-CTM（10社・2,222ファイル、約12万人は全従業員母集団）、EMZ-MAILSHONIN（実名4法人・大学、11/18第3報で旧暫定値を訂正）、BAZAARVOICE-REVIEWS（dm・Noel Leemingの2小売事業者）、DELIGHTFUL-MERUHAI（6利用主体、漏えい確認・可能性混在）。監視追加ACRU-FRAUD-SERVICE（FDAのみ確認）。一次資料：https://www.iij.ad.jp/news/pressrelease/2026/1130.html ／ https://www.whi-holdings.co.jp/ja/news/news-20261201.html ／ https://mshonin.com/report_20261118/ ／ https://newsroom.dm.de/pressreleases/cyberangriff-auf-grossen-internationalen-dienstleister-dm-informiert-kundinnen-und-kunden-3484428 ／ https://help.noelleeming.co.nz/Help/s/article/security-breach ／ https://www.meruhaikun.com/blog/?page_id=3227 ／ https://www.fujidream.co.jp/special_notice/20261130/。
- 既存5事故更新：STUDIO 18→19、OPENLOGI 23→25（note・ビームス）、FIREWORKS-NOTION 36→37（b-ex）、ARARA 17→18（ロココ、ヒューマン2法人は経路未確認のため下限未加算）、PLAID（ビームス56,187会員IDの可能性、公式分類値不変）。一次資料：https://note.jp/n/n41f0c251cf1e ／ https://www.beams.co.jp/company/information/detail/277 ／ https://www.beams.co.jp/company/information/detail/282 ／ https://www.b-exgroup.com/news/notice/post-7.html ／ https://www.rococo.co.jp/news/20261113/ ／ https://www.athuman.com/news/2026/29133/。間接下限・既存推計変更なし。独立法人全体の新規影響なし確認0。
- 新規収録提供元資料：IIJ1、WHI第1・2報、メール商人第1〜3報、ディライトフル調査結果の7文書（うち台帳に直接リンクした4最新資料とメール商人第2報）。被害側の新規資料20 URL（noteは2事故、ヒューマン共同公表は2法人、同一URLは1件）。全期間・既存事故の照合は部分的。スカラ11/13公式4社を再確認、東武鉄道一次資料は未取得。正式46／監視8、証拠316行、規模指標142行。39/9/11列、ID一意性、参照整合性、CSV再パース、HTMLフォールバック一致を確認。JS：構文確認済み。公開サイト実ブラウザ表示未確認。

## 2026-12-02 日次レビュー

- 新規正式1事故：STUDYPOCKET（第三者閲覧確認、106校291名・4校344名・1校20名は重複不明、武雄市132名は内数）。佐川急便を監視から正式へ移行、IIJ実名下限1→2。 https://studypocket.co.jp/news/20261130 ／ https://www.city.takeo.lg.jp/kyouiku-blog/2026/12/post-435.html ／ https://www.cosmos-network.jp/news/396409/。
- SAGAWA-TRACKING：直接の漏えい可能性公表下限2主体（MTG、福岡県）、間接2主体（京都市、パルシステム）。流出確認法人数は不明。TWO、スリーアール、富士薬品は個別該当性未確定で下限外。 https://www.mtg.gr.jp/news/detail/2026/11/article_2692.html ／ https://www.pref.fukuoka.lg.jp/contents/rojin-nohi.html ／ https://www.city.kyoto.lg.jp/hokenfukushi/page/0000359972.html ／ https://information.pal-system.co.jp/press/20261126-incident/ ／ https://www.two2.jp/news/2026-10-28-security-incident ／ https://3rrr-hd.jp/news/notice/15897/ ／ https://www.fujiyakuhin.co.jp/news/article/20261008111035.html。アイ・イーシー公表日10/27→10/26、アイ・オー・データのURL正規化。最大5,323万件は変更なし。
- 正式48／監視7、証拠328行、規模指標148行。新規正式1、監視移行1、既存2事故更新、出典訂正1事故、推計変更0。新規収録提供元1資料、被害側9資料（うち対象該当性未確定3）、法人全体の新規影響なし0。スカラ11/13第二報4社・552,179件を再確認。GMOペパボのロリポップ事故は顧客法人数未確認、NEC地域ポータル事故も複数顧客波及未確認で掲載保留。全期間・海外・全既掲載の網羅確認は未完了。39/9/11列、事故ID一意性、親ID整合性、CSV再パース、内蔵フォールバック一致を検査。実ブラウザ確認未完了。

## 2026-12-03 日次レビュー

- アクルを監視から正式へ移行。FDAとAOKIの2法人が漏えい可能性を公表（直接1・間接1）。AOKI・ORIHICAは同一法人。 https://www.aoki-style.com/shop/topics/3126 ／ https://www.fujidream.co.jp/special_notice/20261130/。新規監視2件：WASABI-SWITCH（別経路の10/14・10/16侵害への顧客別帰属未確定につき正式計上保留）とCYBERRECORDS-FURUSATO（熊本県のみ一次確認）。 https://wasabi-inc.biz/help/news/20261016-01/ ／ https://incident-support.wasabi-inc.biz/report ／ https://www.pref.kumamoto.jp/soshiki/16/285751.html。
- SONIC-COMSBI-SAAS：直接流出確認下限2→7法人、間接1法人（日清食品、TOPPAN経由）、MTGは可能性。 https://www.heiwado.jp/news/2026/1117_shop.html ／ https://lifull.com/news/51097/ ／ https://www.visit-hokkaido.jp/news/detail_309.html ／ https://tgminc.co.jp/news/security-incident ／ https://royalcanin.jp/media/uploads/2026/11/Notice_Apology_Customer-Data.pdf ／ https://www.nissin.com/jp/company/news/13997/ ／ https://www.mtg.gr.jp/news/detail/2026/11/article_2682.html。PLAID：ロイヤルカナン・共立製薬を追加、間接8→9。PDFとHTMLの人数不一致は指標採用保留。 https://royalcanin.jp/media/uploads/2026/11/Notice_and_Apology_20261118.pdf ／ https://www.royalcanin.com/jp-shop/top-news/2611-information-leak-notice ／ https://www.kyoritsuseiyaku.co.jp/news/261118.html。CUENOTE：さとふる経由3自治体の寄附者情報対象外を登録、42社・49システムは維持。
- 正式49／監視8、証拠345行、規模指標157行。新規正式0、監視移行1、新規監視2、既存4事故更新（移行含む）、訂正0、推計変更0。全期間・全既掲載の網羅照合は未完了。スカラ11/13確報再確認、東武鉄道一次資料未取得。トラストバンクは自治体固有データの波及未確認のため保留。海外候補は一次確認不足。公開ページ実表示未確認。

## 2026-12-04 日次レビュー

- tripla・Wellington ITの2事故を正式追加。ネオス・アステリアを監視追加。オープン、アクル、サイバーレコード、プレイド、Notion、ChatPlusを更新。正式51事故・監視10事故。
- TRIPLA-LINK：11/21以降の侵害、11/26発覚、12/3公表。約2,000施設（国内38施設は内数）、予約情報の一部取得確認、施設別取得・運営法人数未公表。適時開示原文転載 https://japanir.jp/wp-content/uploads/2026/12/5136-20261203-01.pdf。WELLINGTON-IT-PAYEE：11/17以降の個別公式通知から発掘。対象サービス提供先43信用組合（取得確定数ではない）、実名影響・可能性7組合、影響なし5組合、旧顧客2組合調査中。 https://www.bcu.ie/credit-union-news/important-member-information-cybersecurity-incident/ ／ https://northeastcu.ie/news_events/importantmembernotice/ ／ https://capitalcu.ie/important-information-for-members-cybersecurity-incident/。提供元直接発表は未取得。
- 新規監視：NEOS-OFFICEAI（顧客BOT識別情報取得・不正操作痕跡、複数独立法人の個別該当性未確認）、ASTERIA-CONTRACT（契約管理情報閲覧可能性、対象法人数未確認）。 https://news.neoscorp.jp/information-261202/ ／ https://jp.asteria.com/news/2026120346734/。
- OPEN-BIZROBO：12/3第二報で認証情報1,050件（約560社）の流出確認、全サービス延べ8,868件。 https://open.co.jp/blog/202612031500/。ACRU-FRAUD-SERVICE：12/3提供元発表、ASUKA・Chant共通分析基盤、11/19可能性認識、実取得未確認。 https://akuru-inc.com/news/2026-12-3/。CYBERRECORDS-FURUSATO：12/2提供元発表、熊本県38,319人分を含む。熊本市・会津若松市・嘉島町の固有該当性は未確定、監視維持。 https://www.cyber-records.co.jp/news/announcement20261202/。
- PLAID：ラクスル3サービス延べ約511万件（1法人）、テレビ東京メール最大628,212件、ツムラ内部ID52,933件確認・77件可能性。公式4区分と間接9主体維持。FIREWORKS-NOTION：ラクスル追加で37→38法人、3,929名対象。CHATPLUS：ツムラ追加で3→4法人、2,238 ID等。 https://corp.raksul.com/news/press/20261202_raksul_karte_notion/ ／ https://www.tv-tokyo.co.jp/kaisha/pdf/20261202_.pdf ／ https://www.tsumura.co.jp/news/topics/2026/202612011500.html。間接下限・推計変更なし。スカラ11/13第二報・Cuenote・アララ・ブラストメールの公式資料を再確認。東武鉄道一次資料未取得。全期間・既掲載全件の網羅照合、公開実ブラウザ表示未完了。
- 正式51／監視10、証拠371行、規模指標169行。新規正式2、監視2、既存6事故更新、判定訂正1（OPENは続報による確定移行）、推計変更0。提供元4直接資料とtripla適時開示原文1、被害側追加資料はWellingtonの14実名資料と3自治体・3企業の20 URL（重複事故紐付けあり）。影響なし5組合。39/9/11列、CSV再パース・事故ID一意性・親ID参照・内蔵フォールバック一致を検査。

## 2026-12-05 日次レビュー

- CBTS・ミズノ・イードを正式追加、サイバーセキュリティクラウドを監視追加。プレイド・アクルの個別公表を更新。正式54事故・監視11事故。
- CBTS-EXAM：公式表の9主催団体（閲覧・改ざん確認1、改ざんのみ8）。N検は約532,300件漏えいを公表、他8団体の約68万件は認証情報改ざんのみ。独立法人数と件数を混同しない。 https://cbt-s.com/examinee/news/detail/9474.html ／ https://www.newskentei.jp/pdf/20261202_owabi.pdf。日本経営協会総合研究所は別システムで影響未確認。
- MIZUNO-BIZMANAGER：11/27初報2施設21,217人、12/2第二報80施設・約55,000件（確認・可能性混在）。京都市、船橋市、兵庫県、府中市の指定管理施設への影響を確認。施設数を法人数に換算しない。 https://corp.mizuno.com/jp/news/20261202 ／ https://www.city.kyoto.lg.jp/bunshi/page/0000360693.html ／ https://www.city.funabashi.lg.jp/gakushu/006/p152649.html ／ https://web.pref.hyogo.lg.jp/ks24/press/20261203.html ／ https://www.city.fuchu.tokyo.jp/bunka/shogaigakushu/osirase/oshirase.html。
- IID-MARBLE-ASP：2社のECサイト改ざん、流出可能性。 https://japanir.jp/wp-content/uploads/2026/12/6038-20261203-01.pdf。CSC-GITHUBは独立複数法人の個別該当性・数が未確認のため監視。 https://www.cscloud.co.jp/news/info/20261112-2/ ／ https://www.cscloud.co.jp/news/info/20261204/。
- PLAID：三豊市（ルクミー・小学館アカデミー経由）で間接下限9→10。タイミー更新最大227,129名、三井住友海上60,004件、マツダ最大114,446件、インテージ204,616人。公式754/570/487/409社維持。 https://corp.timee.co.jp/news/detail-7442/ ／ https://www.ms-ins.com/news/fy2026/pdf/1204_1.pdf ／ https://newsroom.mazda.com/ja/publicity/release/2026/202612/261204a.pdf ／ https://www.intageholdings.co.jp/2026/11/261120.html ／ https://www.city.mitoyo.lg.jp/kakuka/kenkofukushi/yochien/3/15537.html。ACRU-FRAUD-SERVICE：赤ちゃん本舗追加で直接1→2法人、間接1維持。 https://www.akachan.jp/news/article/261203/。
- 正式54／監視11、証拠399行、規模指標181行。新規正式3、監視1、既存2事故更新、既存推計変更0、タイミーの続報による旧値訂正1（旧値は今回の一次公表から確認、台帳未収録）。全期間・海外・既掲載全件の網羅照合は未完了。スカラ11/13第二報再確認、東武鉄道一次資料未取得。公開ページ実表示未確認。

## 2026-12-06 日次レビュー

- ミズノの公表確認下限を4→8自治体に更新。プレイドの2社の公表を追加、ベアーズを監視追加。正式54事故・監視12事故。
- MIZUNO-BIZMANAGER：古河市191件、岸和田市（可能性）、滋賀県1,433件、堺市22名を追加。80施設・約55,000件は維持し個別値を合算しない。 https://www.city.ibaraki-koga.lg.jp/soshiki/sports/1/23123.html ／ https://www.city.kishiwada.lg.jp/page/20261204-soutai.html ／ https://www.pref.shiga.lg.jp/se00/press-release/35410.html ／ https://www.city.sakai.lg.jp/kurashi/sports/oshirase/baraikeoshirase.html。
- PLAID：三越伊勢丹12/4続報121,397件（2サイト重複除外済み）、Leaner Technologies 12/2最大50内部識別子。公式754/570/487/409社、間接10主体は維持。 https://www.imhds.co.jp/corporate/news-release/article301.html ／ https://leaner.jp/news/20261202。
- BEARS-CORE：12/4提供元公表、12/1不正取得、12/2検知、12/3判明。183,886人（顧客97,572・従業員86,314）。中央区14件は漏えい可能性、複数組織未確認のため監視。 https://www.happy-bears.com/news/detail36041/ ／ https://d3ri4jk2y3zd2r.cloudfront.net/a0020/kosodate/kosodate/hitorioya/kashitsuke/homehelp1204.html。
- アクルのヤマダデンキ（TSUKUMO）12/4公表は原PDF取得不能のため登録保留。厚労省のコクーンエイト再委託事故は他の独立発注者への波及未確認、クルーズは自社グループ事故で掲載保留。スカラ11/13第二報再確認、東武鉄道は一次資料未取得。国内外・全期間の検索は部分的で全既掲載事故の網羅再照合は未完了。
- 正式54／監視12、証拠406行、規模指標188行。新規正式0、監視1、既存2事故更新、訂正0、推計変更0、間接下限変更0。提供元新規1資料、利用側7資料（自治体公式配信ページを含む）、影響なし新規0。39/9/11列、事故ID一意性、親ID参照、フォールバック一致を検証。公開サイト実表示未確認。

## 2026-12-07 日次レビュー

- アララが対象369社・8,203万アドレスで確定。新規正式3事故・正式移行1・監視追加1。正式58事故・監視12事故。
- CREANSMAERD-POINTS：エムスリー61,650名、日本ガスグループ、ボートレース多摩川61,408名・64,913アカウント。法人・施設・グループを区別し、公表3主体。提供元の独立事故の可能性は継続確認。 https://corporate.m3.com/assets.ctfassets.net/1pwj74siywcy/MP9AVF0r6RWUpIe8cFvL0/ef9f78459a8984429065ed4b186d072f/20261204_Public_J.pdf ／ https://www.nihongas.co.jp/news/2026/12/post-480.html ／ https://www.boatrace-tamagawa.com/modules/news/?news_id=008100 ／ https://www.boatrace-tamagawa.com/sp/index.php?news_id=008070&page=news-information。
- APPLEWORLD-RIKISHA：最大3,542旅行会社、予約情報最大582,024件、取得未確認。リョービツアーズ・エヌオーイーの可能性公表。 https://appleworld.co.jp/news/cp6xtywu279 ／ https://www.ryobi-tours.jp/12151/ ／ https://www.noe-j.co.jp/news/%E5%BD%93%E7%A4%BE%E5%88%A9%E7%94%A8%E3%82%B7%E3%82%B9%E3%83%86%E3%83%A0%E3%81%B8%E3%81%AE%E4%B8%8D%E6%AD%A3%E3%82%A2%E3%82%AF%E3%82%BB%E3%82%B9%E3%81%AB%E3%82%88%E3%82%8B%E3%81%94%E4%BA%88%E7%B4%84/。
- MANAABLE-TRAINING：公式43団体の可能性、奈良・埼玉県看護協会、埼玉県間接1自治体。 https://corp.manaable.com/news/2026/news20261202.html ／ https://www.nara-kango.or.jp/articles.php ／ https://www.pref.saitama.lg.jp/a0709/news/page/news2026120401.html。FABRICA-SYMPHONYは個別該当性未確定で監視。 https://www.fabrica-com.co.jp/news/news/5257/。
- CYBERRECORDS-FURUSATO：熊本市約72,000人分の可能性公表で正式移行、公表下限1→2自治体。 https://www.city.kumamoto.jp/kiji00374124/index.html。GOQ：粧美堂の全社15,009注文・15,424名、下限4→5法人。 https://www.shobido-corp.co.jp/news/pdf/2026/PR_261203.pdf。PLAID：オーケー22,696名確認、公式4分類・間接10主体維持。 https://okcorporation.mom/news/entry-3361.html。
- ARARA：12/4公式調査結果で対象契約企業369社（旧最大約380社）、区分間重複除外82,035,384メールアドレスの持ち出し確定（旧81,329,467件から705,917増）。旧推計250〜380社を撤回。実名18・間接14主体は維持。 https://www.arara.com/dcms_media/other/arara_20261204.pdf。
- 正式58／監視12、証拠420行、規模指標200行。新規正式3、監視1、正式移行1、既存4事故更新（移行含む）、既存推計撤回1、集計訂正1事故（ARARA）、オーケー旧暫定値の続報1。提供元新規4資料、利用側10 URL（多摩川初報を別に参照）、影響なし新規0。スカラ11/13第二報の4社・552,179件維持。ヤマダデンキPDF取得不能、全既掲載事故・全候補の網羅照合は未完了。公開ページ実表示未確認。

## 2026-12-08 日次レビュー

- スカラi-entryを別事故として正式追加。ミズノ10自治体、manaable間接2自治体。監視3事故追加。正式59事故・監視15事故。
- SCALA-IENTRY：12/4侵害・通知、12/6シグマ公表（79,798件の可能性）、12/7ジャックス（最大48,521件持ち出し確認）・損保ジャパン（可能性）。実名3法人、うち確認1。10月i-askと異なるサービス・発生日。提供元包括公表未取得。 https://www.sigma-global.com/jp/news/2026/12/06/012483/ ／ https://www.jaccs.co.jp/information/emerge/page_01228.html ／ https://www.sompo-japan.co.jp/-/media/SJNK/files/news/2026/20261207_1.pdf?la=ja-JP。
- 新規監視：ORO-APPLOG（顧客・連携認証情報流出確認、顧客数未確認）、JOSYS-API（連携キー窃取可能性、NTTドコモビジネス注意喚起は自社被害としない）、UNIRITA-DOCS（9/29初報、12/7第六報、三愛オブリ1社の可能性）。 https://www.oro.com/ja/pressrelease/2026/20261207.html ／ https://www.josys.com/jp/news/notice-unauthorized-access-20261204 ／ https://support.ntt.com/josys/information/detail/pid2500002i57/ ／ https://www.unirita.co.jp/news/2026/media_20261207.html ／ https://www.san-ai-obbli.com/cms/data/news/2026/261201.pdf。
- MIZUNO-BIZMANAGER：韮崎市、沼田市追加、8→10自治体。沼田22件、80施設・約55,000件は維持。 https://www.city.nirasaki.lg.jp/soshikiichiran/kyoikuka/sportsshinkotanto/2/11430.html ／ https://www.city.numata.gunma.jp/shisetsu/1018503/1018504.html。 MANAABLE-TRAINING：宮崎・鳥取・岡山看護協会、岡山県の間接波及を追加（1→2自治体、43団体は維持、鳥取固有影響は調査中）。 https://www.m-kango.or.jp/2026/12/07/21021/ ／ https://tottori-kangokyokai.or.jp/2026/12/03/%E7%A0%94%E4%BF%AE%E7%AE%A1%E7%90%86%E3%82%B7%E3%82%B9%E3%83%86%E3%83%A0%E3%80%8Cmanaable%EF%BC%88%E3%83%9E%E3%83%8A%E3%83%96%E3%83%AB%EF%BC%89%E3%80%8D%E3%81%B8%E3%81%AE%E4%B8%8D%E6%AD%A3%E3%82%A2/ ／ https://www.pref.okayama.lg.jp/page/1069436.html。
- CREANSMAERD-POINTS：日本ガスの現行12/4付資料に3,887アカウント・3,878名を確認し、前回の人数未確認記載を訂正。 https://www.nihongas.co.jp/news/2026/12/post-480.html。
- 正式59／監視15、証拠431行、規模指標205行。新規正式1、監視3、既存3事故更新（訂正1を含む）、推計変更0。新規事故の提供元収録3資料、利用側新規10 URL（岡山県の共同根拠は1 URL、NTT注意喚起を含む）、独立法人の新規影響なし0。スカラi-ask 11/13第二報4社・552,179件維持。全期間・海外・全既掲載事故の網羅的照合は未完了。公開サイト実表示未確認。

## 2026-12-09 日次レビュー

- デジタルアーツを正式追加。スカラi-entryは公式8社の窃取確認、ChatPlusの発生日訂正。正式60事故・監視16事故。
- DIGITALARTS-CLOUD：10/9検知、10/21初報、12/1調査結果。2025年7月頃の痕跡は侵害開始日としない。山口県68校・約15,000人、徳島県30校・約8,400人のメールアドレス閲覧可能性。2自治体の下限、実際の顧客情報取得は未確認。国民生活センターの痕跡は別管理。 https://pages.daj.jp/webtopics/1367/ ／ https://pages.daj.jp/webtopics/1354/ ／ https://www.pref.tokushima.lg.jp/ippannokata/kyoiku/gakkokyoiku/7318428/ ／ https://www.pref.yamaguchi.lg.jp/press/372657.html ／ https://www.kokusen.go.jp/hello/data/da-20261113.html。
- SCALA-IENTRY：12/8親会社公式8社のデータ窃取確認、総件数精査中、個別公表3法人を加算しない。i-askと別基盤・異なる侵害方法、関連性は調査中。 https://scalagrp.jp/news/scom-1208 ／ https://www.sigma-global.com/jp/news/2026/12/07/012484/。CHATPLUS：12/8第二報で11/12〜17に訂正、DB・ストレージへのアクセス確認、顧客持ち出しは調査中。 https://www.chatplus.jp/news/news20261208/。JOSYS-API：限定再開、監視維持。 https://www.josys.com/jp/news/news-20261208-service-resumption。
- MANAABLE-TRAINING：日本訪問看護財団25,165名の可能性、公式43団体と間接2自治体を維持。 https://www.jvnf.or.jp/news/261203-2jvnf-tsuchi/。ARCADIA-RAIDEN：京都市の267件は持ち出し痕跡・漏えい未確認の続報。既存14自治体に未算入。 https://www.city.kyoto.lg.jp/gyozai/page/0000360744.html。
- AFTERSHIP-API：Bitkey事業で8,708メールアドレスへのアクセス確認、複数利用法人への波及・提供元事故の全容は未確認のため監視。 https://bitkey.world/blog/aftership-update。ユナイテッドアローズの12/7公表は提供元名・複数社への波及不明につき保留。 https://www.united-arrows.co.jp/news/16752/。
- 正式60／監視16、証拠439行、規模指標209行。新規正式1、監視1、既存5事故更新、期間訂正1、未推計から公式値へ1（推計レンジの修正0）。間接波及変更なし。収録・参照した新規提供元資料5本（DAJ初報・確報、スカラ、ChatPlus、Josys）、利用側7 URL（シグマ、山口、徳島、国民生活センター、訪問看護財団、京都、Bitkey）。独立法人の影響なし確定0、持ち出し未確認続報1（京都）。i-ask公式4社・552,179件維持。全既掲載事故・全候補・全期間の網羅的照合は未完了。公開サイト実表示未確認。

## 2026-12-10 日次レビュー

- オロを正式計上（261社、連携先の不正アクセス疑い8顧客）。ワイズポインツを監視追加。周南市・さいたま市・WOWOWの一次公表を追加。
- ORO-APPLOG：12/9第二報、261社（現109・過去/トライアル152）、連携情報91社・1,314件（認証情報495件は内数）、利用者登録132社・40,427件。8顧客の連携先不正アクセス疑いは二次侵害確定・間接法人数として算入しない。OAuthトークン対象外。 https://www.oro.com/ja/pressrelease/2026/2026120902.html ／ https://www.oro.com/ja/pressrelease/2026/20261209.html。
- DIGITALARTS-CLOUD：周南市の約8,900人分の閲覧可能性、2→3自治体。 https://www.city.shunan.lg.jp/soshiki/58/155938.html。ARCADIA-RAIDEN：さいたま市最終報、可能性下限14→15自治体、持ち出し未確認。 https://www.city.saitama.lg.jp/006/014/008/003/015/009/p135573.html。PLAID：WOWOW 5,312,081件の可能性、メール・郵便番号対象外、公式4区分・間接下限維持。 https://news.wowow.co.jp/5867.html。
- YSPOINTS-EXCHANGE：東北電力の再委託先、89件・65会員の漏えい可能性。複数独立顧客への波及未確認につき監視。 https://www.tohoku-epco.co.jp/news/normal/__icsFiles/afieldfile/2026/12/09/1249416.pdf。SCALA-IENTRY：提供元12/8公表も確認、公式8社維持。 https://scala-com.jp/news/2026/12-1/。カーブスの適時開示原文、東武鉄道PDFは取得不能のため未反映。i-askの4社・552,179件は維持。日産証券のトレードビジョン事故は複数顧客及び原文第二報未確認につき保留。
- 正式61／監視16、証拠447行、規模指標218行。新規正式0、監視から正式1、監視新規1、既存続報・証拠更新4（移行含む）、同日提供元資料追加確認1、範囲訂正1（WOWOW）、推計レンジ変更0。提供元の新規確認資料3本、利用側新規4本、独立法人単位の影響なし確定0。既存間接下限変更なし、監視新規の間接下限1。全期間・海外・全既掲載事故の網羅的照合は未完了。公開サイト実表示未確認。

## 2026-12-11 日次レビュー

- アクティバリューズ（210社629施設）、WOW WORLD（4社確定）、スタークスを正式追加。スカラi-entryの実名公表5法人に。正式64事故・監視18事故。
- ACTIVALUES-TALKAPPI：12/5侵害、12/6利用施設公表、12/8提供元公表。210社629施設は公式影響母数、閲覧・取得は調査中。https://activalues.com/articles/news/personal-information-incident-202612-01 ／ https://www.fj-hotels.jp/news/35/ ／ https://www.keioplaza-sapporo.co.jp/info/detail_56.html ／ https://jrwest-hotels.jp/en/news/2200/ ／ https://www.newotani-innyokohama.jp/info/news/entry-671.html ／ https://www.jrhotels.co.jp/obihiro/info/68314 ／ https://www.anacrowneplaza-toyama.jp/offers/security-notice-202612/ ／ https://www.hawaiians.co.jp/news/4350/ ／ https://cm-g.co.jp/nishinihon/2026/12/06/%E3%82%AF%E3%83%A9%E3%83%96%E7%AB%B6%E6%8A%80%E4%BA%88%E7%B4%84%E3%82%B7%E3%82%B9%E3%83%86%E3%83%A0%E3%81%B8%E3%81%AE%E4%B8%8D%E6%AD%A3%E3%82%A2%E3%82%AF%E3%82%BB%E3%82%B9%E3%81%AB%E9%96%A2%E3%81%99/ ／ https://cm-g.co.jp/the-classic/2026/12/06/%E3%81%8A%E8%A9%AB%E3%81%B3%E3%81%A8%E3%81%94%E5%A0%B1%E5%91%8A/。
- WOWWORLD-WEBCAS：11/20初報、12/9確報で4社・延べ約49,000件。旧顧客Vポイント9,313メールアドレス、小田急（富士通経由）30,723名・39,310メールアドレス。4社に加算しない。https://www.wow-world.co.jp/release/001621.html ／ https://www.wow-world.co.jp/release/001622.html ／ https://www.vpoint.co.jp/news/20261120_2532/ ／ https://www.odakyu.jp/notice/sqhj7l0000000pgc-att/sqhj7l0000000pgj.pdf。
- STARX-CLOUDLOGI：10/26初報、11/18第三報。マンダム36,671名、TENGAヘルスケア、バッカス120件（再委託）の漏えい可能性。直接実名2法人、間接1法人。https://starx.co.jp/news/1048.html ／ https://www.mandom.co.jp/release/2026112001.html ／ https://tengahealthcare.com/corporate/news/261204/ ／ https://ceres-inc.jp/news/detail/20261210-2/。
- SCALA-IENTRY：カーブスジャパン最大328,453件、東邦大学最大5万件強の可能性を追加。公式8社は維持。https://pdf.irpocket.com/C7085/xoA3/Bj3y/ed3R/cbCd.pdf ／ https://www.toho-u.ac.jp/press/2026_index/20261210-M4.html。
- 新規監視：GIFTPAD-TRANSIT（姫路市のみ、件数一次確認未了）、SYGNA-GATE（マーキュリーのみ、取引相手の独立法人数未確認）。https://www.city.himeji.lg.jp/shisei/0000034907.html ／ https://ceres-inc.jp/news/detail/20261210-2/。海外の新規候補は掲載条件の確認未了。東武鉄道の一次資料は未取得。全候補・全既掲載事故の網羅的照合は未完了。
- 正式64／監視18、証拠468行、規模指標226行。新規正式3、監視2、既存続報・証拠更新1、訂正0、既存推計変更0。既存実名公表下限3→5法人（公式8社は維持）、既存間接下限変更なし、新規事故の間接2法人（事故別）。新規収録・参照提供元資料4本、利用側17 URL（セレス共通URLは1本）、独立法人の影響なし新規確認0。公開サイト実表示未確認。

## 2026-12-12 日次レビュー

- くふう住まい（462社）、フライトソリューションズ（不正アクセス2社）、GitHubを正式追加。ZOZO続報、タイミー、滋賀県、Studioの根拠更新。正式67事故・監視19事故。
- KUFUSUMAI-KURASUMATCH：現・旧利用企業462社の添付ファイル流出。個人情報流出社数ではない。同じ公表単位で2/22、7/12、11/3の取得を管理。コスモスイニシア（2025/5利用終了）の漏えい可能性を収録。 https://kufusumai.co.jp/news/pcle_0p6lfl ／ https://www.cigr.co.jp/app/uploads/sites/6/2026/12/261204_kufusumai_notice.pdf。住友不動産ステップ公式PDFは取得不能につき未算入。
- FLIGHT-ECRIDER：12/11第三報で不正アクセス2社。漢検の会場情報206,740件、第三報の認証情報6件・注文ユーザー2,180件・注文1,097件を別区分。11月と12月の関連性は調査中のため提供元報告単位の暫定1事故。 https://www.flight.co.jp/news/20261209%EF%BD%B000/?y=2026 ／ https://www.flight.co.jp/news/20261211%EF%BD%B000/?y=2026 ／ https://www.kanken.or.jp/kanken/topics/2026/120415932.html。
- GITHUB-MAY-INTERNAL：5月事故の12/10調査結果で内部リポジトリに含まれた顧客提供情報の流出と影響Enterprise顧客通知を確認。顧客環境のデータ侵害は確認されず、顧客社数は未公表。 https://blog.github.com/security/update-on-the-may-2026-github-security-incident/。
- YAMADA-REFORM：日テレポシュレ1主体の1,658件可能性、複数委託元未確認のため監視。 https://shop.ntv.co.jp/topic/20261210.html。
- FIREWORKS-NOTION：タイミーの第二報、ワーカー5名追加（実名公表下限38→39法人）。KARTE事故とは別。 https://corp.timee.co.jp/news/detail-7553/。MANAABLE-TRAINING：滋賀県看護協会経由の滋賀県、受講者ID約14,000件可能性、間接波及2→3自治体。公式43団体維持。 https://www.pref.shiga.lg.jp/ef00/press-release/35717.html。
- PLAID：ZOZO約1,518→約1,524万人、追加約6.3万人は会員IDのみ。従業員673人。公式4区分は維持。 https://corp.zozo.com/information/20261209-08200122/。STUDIO：くふう住まい873件可能性、実名公表下限19→20主体。 https://kufusumai.co.jp/news/4kj0ei1fudk。
- 正式67／監視19、証拠478行、規模指標235行。新規正式3、監視1、既存更新4、既存公表規模更新1、推計修正0。既存公表確認下限2事故、間接波及1自治体。新規独立法人単位の影響なし確認0。全候補・全既掲載事故の網羅的照合は未完了。公開ページ取得不能。

## 2026-12-13 日次レビュー

- bravesoft（74社）、teket、コミューン、Gakken IDを正式追加。manaable間接3→7自治体、PLAID間接10→11主体。正式71事故・監視19事故。
- BRAVESOFT-EVENTOS：12/11提供元報告で会員情報取得74社、約198万件は漏えい可能性。12/12ディズニー3法人の共同公表を個別記録、74社に加算しない。 https://bravesoft.co.jp/news/20261211/ ／ https://www.tokyodisneyresort.jp/attention/20261212/。
- TEKET-TICKETING：11/8初報、11/19第二報。メール3,092,473件、氏名2,249,280件。直接公表3主体、間接2自治体を別管理。 https://corporate.teket.jp/news/2026-11-incident/02 ／ https://www.nbs.or.jp/publish/news/2026/12/teket.html ／ https://www.metro.tokyo.lg.jp/ja/information/press/2026/12/2026120802 ／ https://www.city.tsukuba.lg.jp/soshikikarasagasu/kensetsububohankotsuanzenka/gyomuannai/1/1/30359.html ／ https://www.city.osaka.lg.jp/hodoshiryo/kodomo/0000693867.html。
- COMMUNE-COMMUNITY：10/9顧客公表、12/11ユニファ1,449名取得確認、ルクミールーム終了。スズキ、LINEヤフー、森永乳業の可能性と区別。提供元12/9最終報告は本文取得不能のため全体人数を未収録。 https://unifa-e.com/news/info/20261211-info1211 ／ https://communeinc.com/ja/news/2026dec09。
- GAKKEN-ID：グループ内共通基盤として計上。最大2,625,279件、連携9社（提供元含む）は対象母数であり流出確定社数ではない。GakkenとGakken LEAPの個別公表2法人。社外波及未確認。 https://www.gakken.co.jp/ja/news/20269370289940480.html ／ https://www.gakken.co.jp/ja/news/20269370289940485.html。
- MANAABLE-TRAINING：43団体維持、非公開APIの説明へ更新、奈良・宮城・兵庫・愛知県を追加。間接3→7自治体。 https://corp.manaable.com/news/2026/news20261202.html ／ https://www.pref.nara.lg.jp/n082/press/p006026.html ／ https://www.pref.miyagi.jp/soshiki/iryoujinzai/press-20261209.html ／ https://web.pref.hyogo.lg.jp/kf15/press/20261208.html ／ https://www.pref.aichi.jp/press-release/kojinjouhou20261210.html。
- PLAID：公式754/570/487/409維持。江東区の間接波及10→11主体、楽天証券KARTEの属性・ハッシュ化コード流出。 https://www.city.koto.lg.jp/285000/202611hoikuict.html ／ https://www.rakuten-sec.co.jp/smartphone/info/info20261210-02.html。
- 新規正式4、監視0、既存更新2、原因説明訂正1（manaable）、推計変更0、証拠504行、規模指標252行。新規間接2自治体（teket）、既存間接計5主体追加（事故別）。独立法人単位の影響なし新規確認0。全候補・全既掲載事故・全期間の網羅的照合は未完了。APEXX航空会社事故は公式本文・同一起点確認未了、東武鉄道・住友不動産ステップの一次資料も未取得。公開ページの実表示は確認不能。

## 2026-12-14 日次レビュー

- eventosの顧客・委託経路、teketの兵庫県・指定管理者、talkappiのベネッセハウスを追加。正式71事故・監視19事故。
- BRAVESOFT-EVENTOS：公式74社・約198万件（可能性）維持。ベネッセ共同運営の登録362,004件（付加情報11,822名は内数）、ダイヤモンド社10,702メールアドレス、ABC ID延べ約93,000人の漏えい公表、三谷産業3,695件・京都マラソン4,457件・TechGALA最大3,823件の可能性を区別。愛知県→インフォバーン→eventosの間接波及1自治体。共同運営者や実行委員会構成員を公式74社に加算しない。https://www.benesse-artsite.jp/news/20261212-3698.html ／ https://www.diamond.co.jp/information/company/mvof9m0000001tq7.html ／ https://abcid.asahi.co.jp/abctvfan/ ／ https://www.asahi.co.jp/webnews/pages/abc_64110.html ／ https://www.mitani.co.jp/news/261212 ／ https://www.city.kyoto.lg.jp/bunshi/page/0000360969.html ／ https://www.pref.aichi.jp/press-release/techgala2026-beyond-1211.html。
- TEKET-TICKETING：兵庫県公式本文の12/9発表を追加。指定管理者の兵庫県芸術文化協会を直接公表下限3→4主体、兵庫県を間接2→3自治体へ。630件は同一集合。https://web.pref.hyogo.lg.jp/kk18/20261216teket.html。
- ACTIVALUES-TALKAPPI：ベネッセハウス12/8公表・12/11更新。公式210社629施設維持。eventosと別事故。https://www.benesse-artsite.jp/news/20261208-3694.html。
- 新規正式0、監視0、既存証拠更新3、訂正0、推計変更0。証拠515行、規模指標260行。新規収録サプライヤー側資料0、被害側9 URL（証拠8、規模指標の自社報道1）、独立法人単位の影響なし確認0。スカラi-askの11/13第二報4社・552,179件を再確認。国内外の横断検索は実施したが全90事故・全期間の網羅確認は未完了。APEXXは直接公式本文未取得、コミューン最終報告は本文取得不能、東武鉄道・住友不動産ステップ・ABC共同公表PDFも未取得。公開ページ・公開CSVの取得は未確認。


## 2026-12-15 日次レビュー

- AppDriverを正式追加（実名2法人）。リベロ・Preferred Networksを監視追加。eventosとtalkappiの個別公表を拡充。正式72事故・監視21事故。
- ADWAYS-APPDRIVER：KLab 249名、コアミックス12名の流出確認。10/24・28の取得が一致し同一事故と判断。提供元12/9原文未取得につき、報道・二次資料の63社・約14.3万人は未収録。新潮社詳細PDF未取得につき未算入。 https://www.klab.com/jp/press/info/2026/1210/appdriver.html ／ https://comic-zenon.com/article/entry/2026/12/10/173623。
- LIVERO-SHATAKU：8/13取得、12/9判明、12/14公表。4,558名（メールアドレス4,365名は内数）、取引先の実名・社数未確認につき監視。 https://tdnet-pdf.kabutan.jp/20261214/140120261214596253.pdf。PFN-DEVELOPER：12/11初報、12/14第二報。顧客情報を含むコード・ファイルの漏えいまたは可能性、PFCP・プリロカへの侵入確認。複数独立顧客の被害未確認につき監視。 https://www.preferred.jp/ja/news/pr20261214。
- BRAVESOFT-EVENTOS：東京都36,672件、北海道マラソン組織委員会の漏えい確認（約4万人は登録者総数、実流出件数未確定）。74社・約198万件維持、間接下限維持。 https://www.metro.tokyo.lg.jp/information/press/2026/12/2026121416 ／ https://hokkaido-marathon.com/info/13943/。ACTIVALUES-TALKAPPI：万葉倶楽部4施設最大3,132件の可能性、210社629施設維持。 https://manyo.co.jp/oshirase-20261214/。
- 新規正式1、監視2、既存証拠更新2、訂正0、推計変更0。証拠520行、規模指標266行。新規収録提供元資料2本、利用側5 URL、独立法人単位の新規影響なし0。既存の公表確認下限・間接波及下限は変更なし。i-ask第二報4社・552,179件維持。デンサンの提供元原文取得不能、APEXXの複数顧客一次原文未確認。全期間・海外・全既掲載事故の網羅的照合は未完了。公開ページ・公開CSVは取得不能。

## 2026-12-16 日次レビュー

- Care-wingを正式追加、ベアーズを正式移行。Cuenoteの漏えい件数を27,224,015件へ訂正。ChatPlus・eventos・manaableの証拠を拡充。正式74事故・監視20事故。
- LOGIC-CAREWING：11/30初報、12/2漏えい公表。直接利用4法人（確認・可能性混在）、小金井市の間接波及1自治体。全体法人数・人数は未確認。 https://logic-is.co.jp/news/detail/441/ ／ https://www.kyoto-fukushi.org/news/20414/ ／ https://www.setagayaj.or.jp/news/1964/ ／ https://e-kaigo.net/news/news4/20261215-4897/ ／ https://www.city.koganei.lg.jp/kosodatekyoiku/shisetsu/kodomokateisiensenta/20261214kaiwai-rouei.html。
- BEARS-CORE：渋谷区54名の漏えい確認、中央区14件は可能性。2自治体の公表下限として正式移行。 https://www.city.shibuya.tokyo.jp/kusei/hodo/hodo-2026/hodo_20261215.html。
- CUENOTE：第四報で47,864,147→27,224,015件（20,640,132件減）。42追加通知社・49専用システムは別指標で維持。BASE190件は閲覧可能状態。旧値は履歴に保持、現行規模指標を置換。 https://www.ymir.co.jp/info/ymir-information20261215.html。
- CHATPLUS：三菱自動車ファイナンス最大27,082件（可能性）、公表下限4→5法人。親会社のWeb・システムに影響未確認（限定的公表）。 https://www.mmc-dia-finance.com/news/pdf/news_261215.pdf ／ https://www.mitsubishi-motors.com/jp/newsroom/notice/notice20261215/index.html。
- BRAVESOFT-EVENTOS：OBC最大10,515件の可能性。74社は維持。 https://corp.obc.co.jp/news/info261215。MANAABLE-TRAINING：山形県延べ3,633人の可能性、間接7→8自治体。43団体は維持。 https://www400.pref.yamagata.jp/090013/kenfuku/iryo/ishikangoshi/kangosyokukensyusystem-fuseiaccess.html。
- 新規正式1、監視→正式1、新規監視0、既存事故更新5（うち訂正1）、推計変更0。証拠532行、規模指標270行。新規確認の提供元公表3本（ロジック初報・漏えい報告、ユミルリンク第四報）、被害側9 URL。独立法人全体の影響なし確定0、限定的な非影響公表1。全期間・全事故の網羅的照合は未完了。デンサン、APEXX、AppDriver提供元詳細は一次原文未確認のため追加保留。i-ask第二報4社・552,179件を再確認。公開ページの取得は未確認。

## 2026-12-17 日次レビュー

- Miletos・Pokepayを正式追加、CTC StageCrewを監視追加。Care-wingの実名公表下限7法人、talkappiの花巻温泉3,891件を追加。 正式76事故・監視21事故。
- MILETOS-SAPPHIRE：同一グループの別法人3社で登録情報取得確認。親会社を加えない。提供元サイトの初報掲載日は12/13、第二報12/16（本文取得未了）。根拠は被害側共同公表。 https://www.sawaigroup.holdings/release/detail/pr_151120 ／ https://miletos.tech/news/0088。
- CTC-STAGECREW：認証情報漏えい確認、顧客の別システムへの不正アクセス試行確認。複数顧客の被害確定未了のためmonitor。 https://www.ctc-g.co.jp/news/release/20261216-02206.html。
- POCKETCHANGE-POKEPAY：11/14初報 https://pokepay.jp/ja/entries/142、11/19報告 https://about.pocket-change.jp/news/2026-unauthorized-access-notice。北区の801加盟店舗の漏えい可能性 https://www.city.kita.lg.jp/city-information/pr/1011994/1026930/1027065.html を根拠に施設への間接波及として正式計上。最大820加盟店情報件数と合算・法人換算不可。10/26の別環境の侵害は本行の範囲外。めぶくPayの7社閲覧は提供元名が未公表のため同一事故への紐付け保留。
- LOGIC-CAREWING：直接実名4→7法人（確認・対象5、可能性2）、間接1自治体維持。 https://www.kyoto.coop/topics/2026/12/care-wing.html ／ https://www.asahikawa-shakyo.or.jp/wp-content/uploads/2026/12/91f1ca1341f45258c9c6873b51d7d526.pdf ／ https://www.fb-kaigo.co.jp/news/%E3%82%AF%E3%83%A9%E3%82%A6%E3%83%89%E3%82%B5%E3%83%BC%E3%83%93%E3%82%B9%E3%80%8Ccare-wing%E3%80%8D%E3%81%B8%E3%81%AE%E4%B8%8D%E6%AD%A3%E3%82%A2%E3%82%AF%E3%82%BB%E3%82%B9%E3%81%AB%E4%BC%B4%E3%81%86/。
- ACTIVALUES-TALKAPPI：花巻温泉第二報3,891件の可能性。 https://www.hanamakionsen.co.jp/news/852/。公式210社629施設は維持。
- 新規正式2、監視1、既存証拠更新2、訂正0、推計変更0。証拠543行、規模指標274行。新規収録提供元資料2本（CTC、ポケットチェンジ）、被害側6 URL（サワイ、北区、花巻温泉、京都生協、旭川社協、エフビー）。独立法人全体の影響なし確定0。i-ask第2報再確認。全事故・全期間の網羅的照合は未完了。GMOレンタルサーバーは顧客データ影響未確定、APEXX・デンサン・AppDriver詳細は一次原文確認未了。公開ページ・CSV取得は未確認。

## 2026-12-18 日次レビュー

- NHNテコラス・SBIネオバンキング・カルティブを正式追加、Redis・M-Talkを監視追加。既存4事故を更新。 正式79事故・監視23事故。
- NHN-TECHORUS-DC：12/6起点、12/7検知・初報、12/16 MMDS第4報。34社のリレーサーバー侵害、一部持ち出し確認。Cygamesのホスティング側を同一管理基盤事故とし別ID化しない。LivePocket・E-Grant・ファイターズ・日本文化科学社、彦根市・ニッスイを証拠登録。 https://nhn-techorus-support.zendesk.com/hc/ja/articles/65139309710105 ／ https://nhn-techorus.com/support/detail/QsLiJWT9。
- SBI-NEOBANK-APP：12/16検知、12/17公表。実名5行（宮崎・愛媛確認、山口・もみじ・北九州可能性）。13提供先、8修正適用済みは別母数。トークン悪用確認、資金流出未確認。 https://www.sbineobanking.co.jp/news/20261217。
- CULTIVE-RIVER：第4報1,473組織（292公開情報のみ、23非公開業務情報、1,158担当者個人情報）。国12機関含む。第3報自治体74職員情報、42非公開業務情報、215公開情報、1,457未確認。個人2,919確認・2可能性。契約顧客数ではない。 https://cultive.co.jp/archives/13006 ／ https://cultive.co.jp/archives/12937。
- REDIS-DEV-DEC：26DB・8.4MB取得、独立顧客法人数未確認。 https://redis.io/blog/security-incident-redis-development-systems-122026/。 ALPHACOM-MTALK：東京電力PG約240件可能性、複数利用先未確認。 https://www.tepco.co.jp/pg/company/press-information/press/2026/pdf/26x6101.pdf。
- CREANSMAERD-POINTS：アットホーム93,093メールアドレス、暫定同一事故、実名公表3→4主体。 https://www.athome.co.jp/corporate/news/topics/oshirase2-202612/。 FIREWORKS-NOTION：オプロ・エフアンドエム追加、39→41法人。オプロ126社は匿名集約値でBloom61社に加算しない。 https://corp.opro.net/news/2026/12/cloud-service-notice-2.html ／ https://www.fmltd.co.jp/news/%E5%A4%96%E9%83%A8%E3%82%AF%E3%83%A9%E3%82%A6%E3%83%89%E3%82%B5%E3%83%BC%E3%83%93%E3%82%B9%EF%BC%88notion%EF%BC%89%E3%81%AE%E5%A7%94%E8%A8%97%E5%85%88%EF%BC%88fireworks%EF%BC%89%E3%81%B8%E3%81%AE-2。 ARARA：NTTタウンページ14→15間接主体、142,126件・12/17移行。 https://www.ntt-tp.co.jp/news/other-news/notice261104.html ／ https://www.ntt-tp.co.jp/news/other-news/notice261217.html。
- 新規正式3、監視2、既存事故更新4、訂正0、推計変更0。証拠579行、規模指標281行。独立法人全体の新規影響なし確定0。i-ask第2報再確認。全期間・全事故の網羅的照合未完了。東武等の一次原文、APEXX・デンサン・AppDriver詳細は未確認。公開ページ実表示は未確認。

- 追加照合 BLASTMAIL：12/17ラクスが最終報告書公開を公表。 https://www.rakus.co.jp/news/2026/1217-2.html ／ https://blastmail.jp/pdf/blastmail_report_final_20261217.pdf （PDF本文取得不能）。既存421契約・33,382契約関連レコードおよび試算を維持し、契約者情報のみ流出確認2法人・顧客情報等の限定範囲の漏えい未確認3法人を証拠台帳に追加。法人全体の影響なし確定は0のまま。旧9事故の登録出典を再取得（BLASTMAIL旧PDF取得不能）。今回の新規収録・参照の提供元公表7 URL（NHN2、SBI1、カルティブ2、Redis1、ラクス1）。
