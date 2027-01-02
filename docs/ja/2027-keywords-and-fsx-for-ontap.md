> 🌐 Language: **日本語** | [English](../en/2027-keywords-and-fsx-for-ontap.md)

# 2027 年のキーワードと、Amazon FSx for NetApp ONTAP が課題を解き得る場面
> 最終確認: 2027-01-02
2027 年に話題になると見込まれるキーワードを公開資料から洗い出し、エッジからクラウドへデータを集める製造・自動車の現場で、Amazon FSx for NetApp ONTAP（以下 FSx for ONTAP）が**どの条件のときに、どの課題を解き得るか**を整理した文書です。提案の型ではなく、判断の材料です。**別の選択肢のほうが合う条件**も同じ表に書きます。

## 結論
- **2027 年の論点は、モデルの性能から「エージェントが触れるデータと環境」へ移っています。** Gartner の 2027 年の戦略的テクノロジー・トレンドは、AI コンテキスト基盤、AI エージェントの ID、世界モデル、主権（Sovereign Tech）を並べています。AWS の Werner Vogels の予測は、主権を非機能要件にすること、エージェントによる敵対的テストをすべての工程に入れることを挙げています。
- **FSx for ONTAP が効く場面は、次の 4 つの条件が重なるときです。** (1) 元データが NFS / SMB のファイルとして工場やエッジに既にある。(2) 同じデータを版ごとに固定し、実験ごとに分岐させたい。(3) エージェントが読める範囲を、ファイルの権限とエージェントの ID の両方で絞りたい。(4) データの置き場所を、リージョンやオンプレミスをまたいで動かせる状態にしておきたい。
- **条件が重ならないときは、別の選択肢が合います。** 元データが最初から Amazon S3 のオブジェクトなら、S3 のバージョニングや Amazon S3 Tables のほうが構成が少なくて済みます。学習のスループットが主題なら、FSx for Lustre のような並列ファイルシステムが候補になります。
- **測った範囲は限られます。** 本文の FSx for ONTAP に関する実測は、姉妹リポジトリ（Adoption Playbook）の記録を引いています。このリポジトリでは新しい測定を足していません。プレビュー段階の機能は、そう明記します。

## 調査の範囲と出典
調査日は 2027-01-02 です。次の公開資料を全文で読みました。

| 資料 | 公開日 | 使い方 |
|---|---|---|
| [Gartner の 2027 年の戦略的テクノロジー・トレンド](https://www.gartner.com/en/newsroom/press-releases/2026-10-20-gartner-identifies-the-top-strategic-technology-trends-for-2027) | 2026-10-20 | キーワードの一覧（10 件） |
| [Werner Vogels の Tech predictions for 2027 and beyond](https://allthingsdistributed.com/2026/11/tech-predictions-for-2027-and-beyond.html) | 2026-11-24 | キーワードの一覧（5 件） |
| [Physical AI at AWS re:Invent 2026: the recap](https://aws.amazon.com/blogs/physical-ai/physical-ai-at-aws-reinvent-2026-the-recap/) | 2026-12 | 提供状況（一般提供、プレビュー） |
| Zenn の記事「2027 年は Applied AI と Anything Factory の元年になる」 | 2027-01 | 個人の見解の一例。自律 Agent の層と、試せる環境の不足という論点 |
| [EU Cyber Resilience Act の概要ページ](https://digital-strategy.ec.europa.eu/en/policies/cyber-resilience-act) | 2026-11-23 更新 | 適用日 |

Zenn の記事は、AWS の自動車業界を担当する SA の個人の見解です。この文書はその主張を事実としては扱わず、論点（ソフトウェア以外の業務が自律化しない理由は、試せる環境がないこと）だけを使います。

提供状況は次の 3 値で書きます。

| ラベル | 意味 |
|---|---|
| Supported today | 公式ドキュメントまたは告知に、一般提供と記載がある |
| Public preview | 公式にプレビューと明示されている |
| Conceptual | 公式の裏付けがない構成案 |

## キーワード一覧と本プロジェクトとの関係
本プロジェクトは、エッジ（Raspberry Pi、SORACOM）から AWS へデータを集め、製造・自動車の現場で分析と AI に使う参照構成です。関係の強さは、**データを置く層に影響するか**で判断しました。

| キーワード | 出典 | 本プロジェクトとの関係 | 扱い |
|---|---|---|---|
| 試せる環境（サンドボックス、シミュレーション）、世界モデル | Zenn 記事、Gartner（World Models）、re:Invent の Physical AI | 強い。現場のセンサー・映像が、試す環境の入力になる | 深掘り 1 |
| AI コンテキスト基盤 | Gartner、AWS Context（一般提供） | 強い。手順書、図面、報告書が現場のファイル共有にある | 深掘り 2 |
| AI エージェントの ID | Gartner、IAM for agents（プレビュー）、AWS Greenlight（プレビュー） | 強い。工場の文書は、利用者ごとに見える範囲が違う | 深掘り 3 |
| エージェントの記憶 | Vogels（Computing returns to biology の中の記憶の記述） | 中。長期の記録と原本の関係を決める必要がある | 深掘り 4 |
| 主権を非機能要件にすること | Vogels、Gartner（Sovereign Tech）、AWS AI Factories | 強い。工場データは所在の制約を受けやすい | 深掘り 5 |
| すべてのシステムが自己防衛する（敵対的テスト）、自律的な脆弱性修復 | Vogels、Gartner（Autonomous Exposure Remediation） | 中。攻撃の試験に使うデータのコピーと、復旧の記録が要る | 深掘り 6 |
| 大規模な定量モデル（LQM）、音声の推論モデル | Gartner | 弱い。保存先の選び方を変えない | 対象外 |
| エージェントの開発ハーネス、使い捨てアプリケーション | Gartner | 弱い。データ層より開発プロセスの話 | 対象外 |
| 生物学的コンピューティング、脳とコンピュータのインターフェース | Vogels、Gartner（Wetware as a Service） | 弱い。2027 年の保存先の判断に影響しない | 対象外 |
| 推論・学習用の新しい計算資源（Trainium4、P7） | re:Invent の要約 | 弱い。計算の話で、保存層の選択とは別 | 対象外 |

## 選択フロー
キーワードが出たとき、最初に確かめるのは、データが今どの形でどこにあるかです。

```mermaid
flowchart TD
    A[エージェントや AI に渡したいデータがある] --> B{データは今どの形か}
    B -->|Amazon S3 のオブジェクト| C[S3 のバージョニングや S3 Tables で足りるか確かめる]
    B -->|NFS / SMB のファイル| D{版の固定、分岐、権限、所在のどれが課題か}
    B -->|ブロック（LUN）| E[ファイルや S3 の API では読めない。ブロックの復旧手段を先に決める]
    D -->|版と分岐| F[Snapshot と FlexClone を検討]
    D -->|読ませる範囲| G[S3 Access Points のポリシーを検討]
    D -->|所在と移動| H[SnapMirror、バックアップの複製を検討]
    D -->|学習の読み出し速度| I[並列ファイルシステムなど別の選択肢と比べる]
```

## 深掘り 1: 試せる環境（サンドボックス、シミュレーション、世界モデル）
**論点。** Zenn の記事は、ソフトウェア以外の業務が自律化しない理由を、何度でも試せて元に戻せる環境がないことに求めています。re:Invent の要約では、DoorDash が約 550 万のシナリオで回帰テストを回し、2 週間かかっていた検証が約 2.5 日になったと紹介されています。Gartner は世界モデルを、エージェントが実行前に結果を予測するための基盤として挙げています。

**製造・自動車で起きる課題。** 現場で取ったセンサー値、カメラ映像、検査画像を、同じ入力のまま何度も AI に試したい。試すたびにデータを複製すると、時間と容量がかかる。試した結果が本番のデータを書き換えてはならない。

| 条件 | 課題 | FSx for ONTAP の働き | 別の選択肢が合う条件 |
|---|---|---|---|
| 元データが工場の NFS / SMB 共有にある | 版を固定して、同じ入力で再実験したい | データセットの版ごとに Snapshot を取り、名前と UUID を記録する | 元データが S3 にあり、バージョニングで足りる |
| 実験を複数並行して回す | 実験ごとに独立した書き込み可能なコピーが要る | FlexClone を実験ごとに作る。Amazon FSx の API と CloudFormation から作れる（2026-11-23 の告知） | 実験の数が、ボリューム数の上限に近い |
| エージェントを VPC の外で動かす | 実験のコピーだけを読ませたい | クローンに S3 Access Points を付け、エイリアスだけを渡す | エージェントの実行環境が、ファイルのマウントを直接サポートする経路を持つ |

**Hub の実測。** コンソールで作ったクローンは、クリックの約 7 秒後に API に現れ、S3 Access Points が使える状態になるまで 1 回の観測で約 93 秒でした（2026-11-22、`ap-northeast-1`、第 1 世代の単一 AZ）。API から作った場合は、要求の 1.4 秒以内に一覧に現れました（2026-12-20、6 回）。ONTAP の CLI や REST で作ると、数百秒から千数百秒かかった観測があります。詳細は [クローンを S3 Access Points につなぐまでの待ち時間](https://github.com/Yoshiki0705/FSx-for-ONTAP-Adoption-Playbook/blob/main/docs/ja/domains/data-utilization/notes/a-console-clone-attaches-s3-access-points-in-minutes.md) と [エージェントに渡す研究データセットの再現](https://github.com/Yoshiki0705/FSx-for-ONTAP-Adoption-Playbook/blob/main/docs/ja/domains/data-utilization/notes/reproducible-research-datasets-for-agents.md) にあります。

**制約（対称に書きます）。** クローンがある間は、親のボリュームと元の Snapshot を削除できません。クローンを親から切り離す split には、クローン自身の容量が要ります。クローンはボリュームなので、ファイルシステムあたりのボリューム数の上限を消費します。上限は [Quotas](https://docs.aws.amazon.com/fsx/latest/ONTAPGuide/limits.html) で、S3 Access Points を使うときだけ変わる値があります。

**エッジとの関係。** 工場側に ONTAP を置き、クラウドの FSx for ONTAP へ SnapMirror で集約する構成は、[Pattern 07: デジタルツイン](aws-patterns/07-digital-twin.md) と [Pattern 09: エッジ側エージェント AI](aws-patterns/09-edge-agentic-ai.md) が前提にするデータ集約の層です。どちらのパターンも、このリポジトリに実装はありません。

## 深掘り 2: エージェントに渡す文脈（AI コンテキスト基盤）
**論点。** Gartner は、文脈の層がないと、過剰な権限のエージェント、コンプライアンス違反、トークンの浪費が起きると述べています。AWS Context は一般提供（Supported today）で、Glue Data Catalog を通して S3、Amazon Redshift、Amazon Aurora などのメタデータを取り込みます。

**製造・自動車で起きる課題。** 用語（資産 ID、故障コード、稼働率の定義）は現場の手順書や表計算に散らばっている。エージェントに共通の定義を持たせたい。

| 条件 | FSx for ONTAP の働き | 確かめた範囲 | 別の選択肢が合う条件 |
|---|---|---|---|
| 文書と CSV が既に FSx for ONTAP にある | コピーせずに S3 Access Points のエイリアスで Glue のテーブルを作り、AWS Context から読ませる | 2026-12-04、`us-east-1`、CSV 1 本。`ExecuteSql` と `AgenticRetrieve` が正しい合計を返した | データが最初から S3 バケットにある |
| 文書を AWS Context の知識として入れたい | custom connector で文書と ACL を送る | 2026-12-23、`us-east-1`。ACL に使われるのは利用者のメールアドレスで、ONTAP のファイル ACL は読まれない | ファイル ACL をそのまま引き継ぐ必要がある（現時点では成立しなかった） |

**制約。** AWS Context を提供するリージョンは 3 つで、東京では「not enabled」と返りました（2026-12-04）。Managed Knowledge Base の S3 コネクタは、S3 Access Points のエイリアスを読めませんでした。詳細は [VPC 外のエージェントからデータへ届く経路](https://github.com/Yoshiki0705/FSx-for-ONTAP-Adoption-Playbook/blob/main/docs/ja/domains/data-utilization/notes/agent-access-routes-after-reinvent-2026.md) と [FSx for ONTAP の文書を AWS Context へ入れる経路](https://github.com/Yoshiki0705/FSx-for-ONTAP-Adoption-Playbook/blob/main/docs/ja/domains/data-utilization/notes/aws-context-paths-from-fsx-for-ontap.md) にあります。

## 深掘り 3: エージェントの ID と権限
**論点。** Gartner は、2028 年までに企業のセキュリティ侵害の 25% が AI エージェントの悪用に遡ると予測しています。re:Invent では、エージェントごとの ID を持たせる IAM for agents（Public preview）と、エージェントの動作を実行前に検査する AWS Greenlight（Public preview）が紹介されました。

**製造・自動車で起きる課題。** 設計図面や品質記録は、部署と取引先ごとに見える範囲が違う。エージェントが単一の資格情報で全部を検索すると、その区別が消える。

| 条件 | FSx for ONTAP の働き | 確かめた範囲 | 別の選択肢が合う条件 |
|---|---|---|---|
| エージェント単位で読める範囲を絞る | S3 Access Points のポリシーに、エージェントの ID（`aws:OriginIdentity/Subject`）を条件として書く | 2026-12-04、`us-east-1`、1 回。許可と拒否が効き、対照（ID なしのランタイム）は拒否された。IAM for agents は Public preview | 利用者単位（人ごと）の認可が要る |
| 利用者単位の認可を S3 Access Points で行う | 成立しなかった | S3 Access Grants は Access Point を場所として登録できず、Lake Formation の払い出した認証情報では Access Point を読めなかった | 元データを通常の S3 バケットに置けば、S3 Access Grants と Lake Formation は使える（同じ調査で対照が成功） |

**認可は 2 層です。** S3 Access Points では、IAM の許可に加えて、アクセスポイントに紐づくファイルシステムユーザーがファイルへの権限を持つ必要があります。詳細は [S3 Access Points の互換性と制約](s3ap-compatibility-matrix.md) にあります。

## 深掘り 4: エージェントの記憶と忘却
**論点。** Vogels は、エージェントが有用な経験を残しながら、古い文脈に新しい作業を埋もれさせないために、重要度での順位付け、古い記録の圧縮、不要な詳細の削除が行われると述べています。

**課題。** 記憶を短期、長期、原本の 3 層に分けても、「忘れる」処理が原本のファイルを消すだけで終わると、Snapshot、バックアップ、クローンに残る。

**FSx for ONTAP が関わる条件。** 原本を FSx for ONTAP に置く場合、削除したファイルが Snapshot が残る間は S3 Access Points から読めた実測があります。忘却の規則には、Snapshot の保持期間とクローンの有無を含める必要があります。規則の定め方は [エージェントの記憶は 3 層に分けて置く](https://github.com/Yoshiki0705/FSx-for-ONTAP-Adoption-Playbook/blob/main/docs/ja/domains/data-utilization/notes/agent-memory-tiers-and-forgetting.md) にあります。

**別の選択肢が合う条件。** 記憶の大半が AgentCore Memory のような専用の記憶サービスに収まり、原本のファイルがほとんど無い場合は、FSx for ONTAP の出番は少なくなります。この文書の [Agentic AI on AWS](agentic-ai-on-aws.md) の §4 が、記憶と保存の区別を扱っています。

## 深掘り 5: 主権と移動の訓練
**論点。** Vogels は、主権を、データの所在、鍵の管理、どのモデルがデータに触れるかという、設計時に決める非機能要件として扱うよう述べています。あわせて、リージョン間とモデル間を移れる状態を保ち、その移動をフェイルオーバーと同じように訓練することを挙げています。re:Invent では、顧客の自社データセンターで Claude と OpenAI のモデルを Amazon Bedrock の API から使える AWS AI Factories が紹介されました。

**製造・自動車で起きる課題。** 車両と工場のデータは、国や取引先の契約で置き場所が決まる。主権を厳しくしすぎると、コスト、復旧力、新機能への到達を失う。

| 決めること | FSx for ONTAP の働き | 確かめた範囲 |
|---|---|---|
| データの所在と複製先 | バックアップのコピー（`CopyBackup`、AWS Backup）で、別リージョンや別アカウントへ複製する。SnapMirror で別のファイルシステムへ複製する | 東京から大阪へのバックアップのコピーとリストアは、2026-08 に実機で確認（Hub）。`CopyBackup` は AWS のパーティションの中でだけコピーできる（AWS のドキュメント）。東京から大阪への SnapMirror の初回転送は測っていない |
| 鍵の管理 | カスタマーマネージドキーか AWS マネージドキーかを、ファイルシステムの作成時に決める。後から変えられない（CloudFormation の `KmsKeyId` は Replacement） | AWS マネージドキーで暗号化したファイルシステムのバックアップは、論理エアギャップボールトへコピーされない（AWS のドキュメント）。外部キーストアのキーと NVE の挙動は、確かめていない |
| オンプレミスと AWS の両方に置く | 工場側の ONTAP と FSx for ONTAP を組み合わせる | このリポジトリの [IoT Greengrass と FlexCache の統合](iot-greengrass-flexcache-integration.md) が設計を持つ |

**この節は、法令、コンプライアンス、規制上の判断ではありません。** 主権の軸の決め方は [主権はワークロードごとに非機能要件として決める](https://github.com/Yoshiki0705/FSx-for-ONTAP-Adoption-Playbook/blob/main/docs/ja/domains/security-governance/notes/sovereignty-as-a-non-functional-requirement.md) にあります。

**日付として確認できるもの。** EU Cyber Resilience Act の主な義務は 2027-12-11 から、報告義務は 2026-09-11 から適用されます（[EU の概要ページ](https://digital-strategy.ec.europa.eu/en/policies/cyber-resilience-act)、2026-11-23 更新）。EU AI Act の高リスク AI の期日は、延期の合意（2026-05）により、2027-12-02 と 2028-08-02 に移るとされています。EU AI Act の期日は、検索結果の要約を読んだだけで、全文は確認していません（理由: 時間）。

## 深掘り 6: 自律的な防御とデータ保護
**論点。** Vogels は、2027 年には本番に出る前に、組織自身のエージェントが環境全体のコピーを何百回も攻撃するようになると述べています。Gartner は、脆弱性の発見、優先度付け、パッチ適用までを自動化する Autonomous Exposure Remediation を挙げています。

**課題。** 攻撃の試験には、本番に近いデータのコピーが要る。コピーが本番を書き換えてはならず、試験の後に確実に消せなければならない。

**FSx for ONTAP が関わる条件。** 深掘り 1 と同じく、FlexClone で本番に近いデータの書き込み可能なコピーを作り、試験後に消せます。ランサムウェアに備えた Snapshot と復旧点の検証は、姉妹リポジトリの [Cyber Resilience Patterns](https://github.com/Yoshiki0705/FSx-for-ONTAP-Cyber-Resilience-Patterns) が扱っています。

**注意。** SnapLock やスナップショットのロックのような取り消せない機能は、保持期間が終わるまでボリュームを削除できなくします。この文書は、それらの実行を提案しません。

## OT/IT セキュリティ上の考慮
- エージェントに工場のデータを読ませる経路は、IT 側のクローンとエイリアスに限り、制御系のネットワークとは分けます。ネットワークの境界は [セキュリティ設計](security-design.md) にあります。
- Strands Box のようなサンドボックスは、エージェントを制限するソフトウェアの制御であり、ロボットや設備自身の安全機能の代わりにはなりません（re:Invent の要約も同じ趣旨を書いています）。
- 設備の設定を変える操作は、取り消せない操作として扱い、試験用のコピーでは実行しません。

## 段階的な導入順序
1. 元データの形を確かめる（ファイル、オブジェクト、ブロック）。上の選択フローで、FSx for ONTAP が候補に残るかを判断します。
2. 既存のファイルを、S3 Access Points のエイリアスで 1 つの分析サービスから読ませます（[Pattern 01](aws-patterns/01-edge-ai-bedrock.md)）。
3. データセットの版ごとに Snapshot を取り、名前と UUID を記録します。
4. 実験ごとにクローンを作り、クローンの S3 Access Points のエイリアスだけをエージェントに渡します。
5. エージェントの ID で、Access Point のポリシーを絞ります。プレビューの機能は、本番の前提にしません。
6. 所在と移動の要件が出た段階で、複製先と移動の訓練を設計します。

## よくある誤解

| 誤解 | 実際 |
|---|---|
| キーワードが出たら、FSx for ONTAP を足す | 元データが S3 に最初からあるなら、足さずに済みます。この文書の目的は、足す条件と足さない条件を分けることです |
| クローンは容量を使わない | 親と共有する間は追加の容量が小さいですが、split すると自身の容量が要ります。ボリューム数の上限も消費します |
| S3 Access Points があれば、S3 の認可の仕組みがそのまま使える | Access Grants と Lake Formation は、Access Point を対象にできませんでした（2026-12-04 の 1 回の確認） |
| プレビューの機能は、そのまま本番の前提にできる | IAM for agents と AWS Greenlight は Public preview です。仕様が変わる可能性があります |

## 測っていないこと

| 項目 | 理由の分類 |
|---|---|
| 大きいデータを持つボリュームのクローン作成時間、第 2・第 3 世代、Multi-AZ | 予算 |
| NTFS スタイルのクローンに S3 Access Points を付けること | 時間 |
| 外部キーストアのキーと NVE の挙動 | 予算 |
| AWS European Sovereign Cloud での動作 | 範囲外（別パーティションのアカウントが要る） |
| EU AI Act の延期後の期日の一次資料の全文 | 時間 |
| 東京リージョンでの AWS Context | 範囲外（提供リージョンが 3 つ。東京は 2026-12-04 時点で未提供） |

## 関連ドキュメント
- [Agentic AI on AWS](agentic-ai-on-aws.md): エージェント型の処理を載せるときの設計論点
- [Flexible AI Data Layer](flexible-ai-data-layer.md): データ層の将来展望
- [S3 Access Points の互換性と制約](s3ap-compatibility-matrix.md): どのサービスが読めるか、2 層の認可
- [セキュリティ設計](security-design.md): ネットワーク境界と機器の扱い
- [検証状態](verification-status.md): どこまで実機で動かしたか
- [Pattern 07: デジタルツイン](aws-patterns/07-digital-twin.md) / [Pattern 09: エッジ側エージェント AI](aws-patterns/09-edge-agentic-ai.md)
