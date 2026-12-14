---
title: "Azure Storage 大規模障害（2026年12月14日）の影響範囲を整理する"
categories:
  - クラウド
  - 障害情報
tags:
  - Azure
  - Azure Storage
  - 障害情報
---

日本時間2026年12月14日午前2時30分ごろから、Microsoft Azure のストレージ基盤で大規模な障害が続いています。  
原因はストレージ層の管理ソフトの不具合で、そこから仮想マシンやデータベースなど十数のサービスに影響が広がりました。  
東日本・西日本を含む、世界の大半のリージョンに警告が出ています。

この記事では、公式発表と報道をもとに、障害の範囲と影響の無い部分を分けて整理します。  
あわせて、影響を受けた企業や組織もまとめます。  
障害の技術的な詳細や、Azure の設計の是非は、この記事では扱いません。

（この記事は、日本時間2026年12月14日13時時点の情報を元に書いています。公式の状況ページで最後に確認した更新は、同日11時40分のものです。状況は刻々と変わるので、最新の状況は [Azure の状況ページ](https://azure.status.microsoft/ja-jp/status) で確認してください）

## 何が起きたのか

障害の出発点は、Azure Storage を支えるサーバーの管理ソフト「Host Agent（RDAgent）」です。  
このソフトが突然止まる、または起動できなくなり、該当サーバーがストレージの要求に応えられなくなりました。

### 原因の見立て

現時点で公表・報道されている原因の見立ては、次の3点です。

- Host Agent の内部で、メモリ破損の兆候が見つかっている
- 配布作業を止めた後に新たな障害が減ったことから、直近のソフトウェア変更か構成変更が関係している可能性がある
- 初期分析では、サイバー攻撃を示す証拠は見つかっていない

ただし、**根本原因は確定していません。**  
「ソフトウェア変更が原因」というのも、現時点では可能性の段階だそうです。

### 時系列（日本時間）

| 日時 | 出来事 |
| :---- | :---- |
| 12月14日 2:30ごろ | 複数リージョンで Azure Storage の一部が利用できなくなる（UTC 13日17:30ごろ） |
| 12月14日 7:37ごろ | 原因を Host Agent の異常と説明。配布を停止し、新たなサーバー障害の発生が落ち着く。完全復旧には「少なくとも3時間」との暫定見通し |
| 12月14日 9:50 | 直近45分で、影響を受けた VM の約半数が復旧。SQL Database や MySQL も回復傾向 |
| 12月14日 10:31 | 影響を受けた VM の約80%が復旧 |
| 12月14日 11:40 | 影響を受けたストレージ基盤全体に自動復旧処理を適用。Azure Database for PostgreSQL はほぼ復旧し、SQL Database や Cosmos DB も回復中 |

時系列を見ると、発生から約5時間で原因の説明が出て、その後は数時間で VM（Virtual Machine：仮想マシン）の大半が復旧しています。  
しかし、7時37分時点の「少なくとも3時間」という見通しは、11時40分時点でもまだ完全には満たされていません。

Microsoft は、サーバーを再起動せずに Host Agent を正常な状態へ戻す復旧手順を確立し、複数のストレージ基盤で並行して適用しています。  
一部の stamp（ストレージの単位）では手作業での復旧が続いており、完全復旧の時期は示されていません。

出典: [Azure の状況ページ](https://azure.status.microsoft/ja-jp/status)、[ASCII.jp](https://ascii.jp/elem/000/004/460/4460521/)、[テクノエッジ](https://www.techno-edge.net/article/2026/12/14/5990.html)、[CNET Japan（Yahoo!ニュース）](https://news.yahoo.co.jp/articles/1a1eba4e3d3343e69fd0f7dfdd88ebdc8ae4cb24)、[JKN](https://news.jkn.co.kr/editions/japanese/post/1164066)

## 影響範囲

ストレージは、多くの Azure サービスの土台です。  
そのため、Storage の障害が、それに依存するサービスへ連鎖したのです。

### サービス

公式の状況ページで警告が出ているサービスは、次の通りです。

- ストレージ アカウント
- Virtual Machines、Virtual Machine Scale Sets
- Azure SQL Database、Azure Cosmos DB、Azure Data Explorer
- Key Vault、Container Registry
- Logic Apps、Service Bus
- Web Apps（リージョンによって警告の有無が異なる）

報道では、このほか Azure Backup、Azure Databricks、Event Hubs も対象に挙げられています。  
これらは公式の状況ページでは確認できていないので、報道ベースの情報として扱ってください。

### リージョン

- **広がり:** UTC 2:00（日本時間11:00）の時点で、公開されている62リージョンのうち56リージョンに警告が残っていました。
- **地域:** 北米・南米、欧州の主要リージョン、日本・韓国・インドなどのアジア太平洋、オーストラリアの4リージョン全て、中東・アフリカに及んでいます。
- **予備リージョン:** ペアになっている予備のリージョンにも、ストレージ障害が起きているものがあります。

62リージョン中56リージョンということは、約9割のリージョンに警告が出ていた計算になります。  
「一部の地域の障害」ではなく、世界規模の障害と言って良いでしょう。

### 日本リージョンの状況

東日本・西日本の両リージョンが、影響対象に含まれています。  
日本時間9:50時点の状況ページでは、次のように表示されていました。

| サービス | 東日本 | 西日本 |
| :---- | :---- | :---- |
| ストレージ アカウント | 警告 | 警告 |
| 仮想マシン | 警告 | 警告 |
| 仮想マシンのスケールセット | 警告 | 警告 |
| Azure SQL Database | 警告 | 警告 |
| Azure Cosmos DB | 警告 | 警告 |
| Azure Data Explorer | 警告 | 警告 |
| Key Vault | 警告 | 警告 |
| Container Registry | 警告 | 警告 |
| Logic Apps | 警告 | 警告 |
| Service Bus | 警告 | 警告 |
| Web Apps | 警告 | 該当なし |

ご覧の通り、Web Apps を除く全てのサービスで、東日本・西日本の両方に警告が出ていました。  
つまり、東日本と西日本を組み合わせて冗長化していても、今回の障害は避けられなかったことになります。

出典: [Azure の状況ページ](https://azure.status.microsoft/ja-jp/status)、[テクノエッジ](https://www.techno-edge.net/article/2026/12/14/5990.html)、[情報の灯台](https://joho-todai.com/microsoft-azure-major-outage-storage-infrastructure/)、[BigGo ファイナンス](https://finance.biggo.jp/news/8fbd5ecd-221f-4f6c-b777-d8c7dde46635)、[Beinsure](https://beinsure.com/news/microsoft-azure-outage-disrupts-cloud-services-across-six-continents/)、[FourWeekMBA](https://fourweekmba.com/ai-azure-outage-5-firms-confirm-hits-from-indigo-to-snowflake/)

## 影響が無い部分・軽い部分

影響は広範囲ですが、Azure 全体が止まっているわけではありません。  
公式発表と報道から読み取れるのは、次の点です。

- **中国リージョン:** 21Vianet が運営する別系統のため、影響は中国を除く世界各地と報じられています。
- **認証（Microsoft Entra ID）:** 状況ページの表では「正常」と表示されています。
- **Web Apps:** リージョンによって差があります。西日本は「該当なし」でした。中東・アフリカの7リージョンでは、Saudi Arabia East 以外の6リージョンが正常です。
- **復旧済みのリージョン:** The Register の報道によると、米国の2リージョンは既に通常運用に戻っているそうです。
- **顧客データ:** Microsoft の広報担当者は、障害の拡大は止めており、顧客データに危険は及んでいないと説明しています。
- **Microsoft 365・Azure Front Door:** 今回の障害で影響したという公式発表や報道は見当たりません。2025年10月の大規模障害は Front Door（ネットワーク層）が原因でしたが、今回はストレージ層の問題です。

状況ページの表を読むときは、一つ注意点があります。  
表の「利用できません」は障害の意味ではなく、**そのリージョンでサービスを提供していない**という意味です。  
「警告」とは区別して読んでください。

出典: [Azure の状況ページ](https://azure.status.microsoft/ja-jp/status)、[BigGo ファイナンス](https://finance.biggo.jp/news/8fbd5ecd-221f-4f6c-b777-d8c7dde46635)、[情報の灯台](https://joho-todai.com/microsoft-azure-major-outage-storage-infrastructure/)、[ITmedia 記事（headtopics 転載）](https://jp.headtopics.com/news/771059911411111616095-90713640)、[Petri](https://petri.com/microsoft-azure-outage-disrupts-microsoft-365/)

## 影響を受けた企業・組織

Microsoft は、影響を受けた顧客の名前や数を公表していません。  
次の表は、企業自身が影響を認めた例です。

| 組織 | 業種 | 影響の内容 |
| :---- | :---- | :---- |
| [IndiGo](https://businesstoday.in/india/story/indigo-cancels-flights-tweaks-schedules-as-microsoft-azure-outage-hits-ops-offers-full-refunds-572982-2026-12-14) | 航空（インド最大） | 予約システムなどが使えなくなり、250便以上が欠航。乗客には全額払い戻しか無料の振り替えを案内。デリー空港では乗り継ぎの国際線客が足止めされた |
| [ServiceTitan](https://servicealert.ai/incident/servicetitan/dn92d9yx9c4j) | 現場業務向け SaaS | ログイン、電話、SMS、コンタクトセンター、配車などに影響。電話と SMS は復旧したが、一部顧客のデータベースは回復途中で、再び不安定になったものもある |
| [Snowflake](https://statusstack.com/service/snowflake) | データ基盤 | Azure 上の一部で性能低下が続く。クラウド事業者の復旧が少しずつしか進んでいないと説明 |
| Elastic | 検索・ログ分析 | 影響を公式に認めたが、詳細は未確認 |
| MongoDB | データベース | 影響を公式に認めたが、詳細は未確認 |

航空会社から SaaS、データ基盤まで、業種を問わず影響が出ていることが分かります。  
特に IndiGo の例は、クラウドの障害が飛行機の欠航という形で、一般の人々の生活に直接響くことを示しています。

Elastic と MongoDB は、[FourWeekMBA](https://fourweekmba.com/ai-azure-outage-5-firms-confirm-hits-from-indigo-to-snowflake/) が「影響を公式に認めた5社」として挙げた中に含まれています。  
ただし、両社の影響の具体的な内容は確認できていません。

### 日本国内

影響を公表した国内の企業や官公庁は、執筆時点では確認できていません。  
しかし、[テクノエッジ](https://www.techno-edge.net/article/2026/12/14/5990.html)は、国内でも多くの企業や公共機関が Azure を業務システムの基盤にしていると指摘しています。  
障害が週明けの始業時間と重なったため、自社への影響を Azure Service Health で確かめる必要がある、とも述べています。

なお、同じ時間帯に Box でも不具合が出たという SNS 投稿があります。  
Azure の障害との関係は、確認できていません。

### 直近の Microsoft 障害との関係

約1カ月前には、Microsoft 365 でも世界規模の障害があり、日本の政府や企業にも影響が出ました。  
このときは、完全復旧までに約36時間かかったそうです（[ITmedia 記事（ニコニコニュース転載）](https://news.nicovideo.jp/watch/nw20122192)）。  
今回の障害とは、原因も対象サービスも別のものです。

## 利用者がとれる対応

まず、Azure Portal の **Service Health** で、自分のサブスクリプションが影響を受けているかを確かめます。  
公開の状況ページはリージョン単位の表示ですが、Service Health は自分のリソース単位で影響を示します。

Microsoft は、ストレージの冗長化方式ごとに、次のように案内しています。

- **GRS / GZRS / RA-GRS / RA-GZRS（リージョンをまたいで複製する方式）:** 顧客自身がペアリージョンへフェールオーバーできる場合があります。ただし複製は非同期なので、計画外の切り替えではデータが失われる恐れがあります。実行する前に最終同期時刻を確認し、切り替え先とその依存先が正常かも確かめてください。
- **ZRS（同じリージョン内の複数ゾーンに複製する方式）:** ゾーンが1つ落ちてもストレージは使えますが、顧客側から特定のゾーンへ切り替える手段はありません。アプリ側の構成が許せば、正常なゾーンへトラフィックを寄せられる場合があります。
- **共通:** 復旧の操作をした後は、アプリケーションの接続を確認してください。

ここで注意したいのは、今回はペアの予備リージョンでもストレージ障害が出ていることです。  
**フェールオーバーすれば必ず助かる、とは限らない状況です。**  
切り替える前に、切り替え先の状況を必ず確認してください。

出典: [Azure の状況ページ（英語版）](https://azure.status.microsoft/en-us/status)、[テクノエッジ](https://www.techno-edge.net/article/2026/12/14/5990.html)

## 別リージョンに複製してあっても安全とは言い切れない

今回の障害は、ストレージ層という土台の不具合が、VM やデータベースなど上の層へ連鎖した事例です。  
一方で、認証（Entra ID）や Microsoft 365 に波及したという発表はありません。  
中国リージョンも対象外です。

復旧は進んでいますが、完全復旧の時期は示されていません。  
予備のペアリージョンにも障害が出たことは、「別リージョンに複製してあるから安全」とは言い切れないことを示しています。  
同じクラウド事業者の同じソフトウェアが両方で動いていれば、同じ不具合で同時に止まり得るのです。

根本原因は、Microsoft が調査中です。  
事後レビュー（PIR：Post Incident Review）が公開されたら、この記事にも追記したいと思います。

## 参考リンク

### 公式

- [Azure の状況（日本語）](https://azure.status.microsoft/ja-jp/status)
- [Azure status（英語）](https://azure.status.microsoft/en-us/status)

### 国内報道

- [ASCII.jp「Microsoft Azureで障害、原因調査と復旧作業続く」](https://ascii.jp/elem/000/004/460/4460521/)
- [テクノエッジ「Azure Storageが世界の複数リージョンで障害、日本リージョンにも影響」](https://www.techno-edge.net/article/2026/12/14/5990.html)
- [CNET Japan「Microsoft Azureで世界規模の障害、日本にも影響」（Yahoo!ニュース）](https://news.yahoo.co.jp/articles/1a1eba4e3d3343e69fd0f7dfdd88ebdc8ae4cb24)
- [ITmedia「Microsoft Azureで大規模障害、日本にも影響」（ニコニコニュース）](https://news.nicovideo.jp/watch/nw20122192)
- [BigGo ファイナンス「MS「Azure」で世界規模の障害」](https://finance.biggo.jp/news/8fbd5ecd-221f-4f6c-b777-d8c7dde46635)
- [情報の灯台「Microsoft Azureで大規模障害、ストレージ基盤の異常が複数サービスに波及」](https://joho-todai.com/microsoft-azure-major-outage-storage-infrastructure/)
- [JKN「MS Azureの障害でクラウドサービスがダウン」](https://news.jkn.co.kr/editions/japanese/post/1164066)

### 海外報道

- [Neowin「Major Microsoft Azure outage takes down services worldwide」](https://www.neowin.net/news/major-microsoft-azure-outage-takes-down-services-worldwide/)
- [Cybersecurity News「Microsoft Azure Services Outage Disrupts Virtual Machines and Databases」](https://cybersecuritynews.com/microsoft-azure-services-outage/)
- [ANI「Microsoft Azure outage disrupts cloud services across multiple regions」](https://www.aninews.in/news/business/microsoft-azure-outage-disrupts-cloud-services-across-multiple-regions-80-of-affected-vms-restored20261214081010/)
- [Beinsure「Microsoft Azure outage disrupts cloud services across six continents」](https://beinsure.com/news/microsoft-azure-outage-disrupts-cloud-services-across-six-continents/)
- [FourWeekMBA「Azure Outage: 5 Firms Confirm Hits, From IndiGo to Snowflake」](https://fourweekmba.com/ai-azure-outage-5-firms-confirm-hits-from-indigo-to-snowflake/)
- [Business Today「IndiGo cancels flights, tweaks schedules as Microsoft Azure outage hits ops」](https://businesstoday.in/india/story/indigo-cancels-flights-tweaks-schedules-as-microsoft-azure-outage-hits-ops-offers-full-refunds-572982-2026-12-14)

### 影響企業の状況ページ

- [ServiceTitan のインシデント（servicealert.ai）](https://servicealert.ai/incident/servicetitan/dn92d9yx9c4j)
- [Snowflake の状況（statusstack）](https://statusstack.com/service/snowflake)
