---
title: "レガシーソフトウェア基盤は、どのぐらい使用されているのか?"
categories:
  - セキュリティ
tags:
  - レガシーシステム
  - サイバーセキュリティ
  - サポート終了
  - Windows
  - PHP
  - .NET
  - Java
  - データベース
---

先月からサイバー攻撃被害の報道が急増しています。

10月には、PHP の脆弱性について、情報処理推進機構（IPA）が速やかな対応を呼び掛けたことも報道されました。

[“PHPでぜい弱性確認 速やかな対応を”情報処理推進機構](https://news.web.nhk/newsweb/na/nd-20261021de63209)

昨今のサイバー攻撃は、AIエージェントによる自動化された多重攻撃が活用されていると聞きます。

サイバー攻撃は、セキュリティホールやヒューマンエラーの隙を突いて攻撃されるもので、隙が無ければいくらAIエージェントを活用したところで、攻撃はできません。

システムセキュリティには暗号技術が使用されていますが、最新の暗号方式を正しく使っている限り、AIを使用したところで、暗号の解読は現実的ではありません。  
攻撃者が狙うのは暗号そのものではなく、古くなった暗号方式や、設定の誤り、修正されていない脆弱性といった「隙」なのです。

サイバー攻撃被害を受けた一部の企業が、「AIが悪い」かのような釈明を行っていますが、セキュリティホールやヒューマンエラーの隙を放置していた企業側にも責任があります。

もちろん、一番悪いのはサイバー攻撃者ですが、「泥棒が悪い」からと言って、「家に鍵を掛けなくて良い」ことにはならないのと同じです。

簡単に言えば、サイバー攻撃被害を受けている企業は、「壊れた鍵を放置して、鍵を修理することを怠った」結果として、被害を受けているのです。

## セキュリティホールの原因にはレガシー基盤が多い

サプライチェーンの隙を突いたり、安易なパスワードを使用するなどのヒューマンエラーの隙を突くものも多いですが、セキュリティホールには、サポート切れのソフトウェア基盤をいつまでも使用しているケースが少なくありません。

先日のPHPの脆弱性も古いサポート切れのPHP基盤を使用していてセキュリティパッチが当てられなかったケースが多数見られました。

この脆弱性の内容と対策は、IPA の注意喚起で確認できます。

[PHPの脆弱性対策について(CVE-2026-109618、CVE-2026-109619：PHP2shell)](https://www.ipa.go.jp/security/security-alert/2026/alert20261022.html)

そこで、今回は「現在の段階でレガシー基盤がどのぐらい使用されているのか」を調査している公開情報をまとめてみました。

リサーチは`Claude`に依頼してまとめてもらいました。

以下にキュレーションの内容と、参考にしたWebサイトのURLを掲載します。

調査対象には、サポート切れの基盤と、.NET Framework 4.8 などのように、まだサポートされている古い基盤が、混在しています。

## レガシー基盤の普及率調査（2026年11月）

ここでは、OS・.NET系・言語とスクリプト・データベースの4分野、合わせて14の基盤について、公開されている普及率の統計をまとめます。  
数値は、2026年11月時点で公開されていた情報を元にしています。  
統計は毎月のように更新されるので、最新の数値は各出典で確認することをお勧めします。

### 調査結果を読む前の注意

最初に、この調査の数字を読むときの注意点を説明しておきます。

**「％」の意味は、出典ごとに違います。**  
ある出典はWebページの閲覧数の比率を数え、別の出典はサーバーの台数を数え、また別の出典はアンケートの回答者の比率を数えています。  
そのため、「Windows 10 の25%」と「Java 17 の34%」を並べて、どちらが多いかを比べることはできません。

この記事では、出典が何を数えたのかを、表の「指標」列に書いています。  
主な指標の違いは、以下の通りです。

| 指標の種類 | 何を数えているか | 主な出典 |
| :---- | :---- | :---- |
| ページビュー比 | Webサイトを閲覧したPCのOSの比率 | StatCounter |
| サーバー・端末の台数比 | 監視ツールが管理している機器の比率 | Lansweeper、Percona、Datadog |
| Webサイト比 | 外部から技術を判別できたWebサイトの比率 | W3Techs、BuiltWith |
| 回答者比 | 開発者アンケートの回答者の比率（複数回答） | JetBrains、Stack Overflow |

外部から観測できるOS・PHP・ASP.NETは、比較的はっきりした数字が出ています。  
しかし、データベースと言語ランタイムは、ベンダーの監視データか開発者アンケートしか見つかりませんでした。  
ベンダーの監視データは、そのベンダーの顧客だけを数えたものなので、市場全体をそのまま表しているわけではありません。  
この点は、間違えないように注意してください。

### OS

#### Windows 10

Windows 10 は、Webの閲覧ベースで約25%、企業の管理端末では約17%まで減っています。

| 基盤 | 数値 | 指標 | 時点 | 出典 |
| :---- | :---- | :---- | :---- | :---- |
| Windows 10 | 25.13% | デスクトップWindowsのページビュー比 | 2026年10月 | [StatCounter](https://gs.statcounter.com/windows-version-market-share/desktop/worldwide) |
| Windows 11 | 74.29% | 同上 | 2026年10月 | 同上 |
| Windows 7 | 0.43% | 同上 | 2026年10月 | 同上 |
| Windows 10 | 16.9% | 企業の管理対象Windowsクライアント比 | 2026年7月 | [Lansweeper](https://www.lansweeper.com/blog/insights/windows-10-holdouts-carry-three-times-the-risk-of-windows-11/) |

閲覧ベースの数字には個人のPCも含まれるので、企業の管理端末よりも Windows 10 の割合が高く出ています。  
つまり、Windows 10 は企業よりも個人の手元に多く残っていると読めます。

業種別に見ると、Windows 10 の残存率は医療・製薬が23.0%、消費財・小売が22.7%と高く、テクノロジー・通信・物流は11〜12%に留まります（[commandlinux](https://commandlinux.com/statistics/enterprise-desktop-os-deployment/)）。  
また、同じ出典によれば、管理端末での Windows 10 の減少は、2026年上半期に約18.6%まで下がったあと、ほぼ止まっているそうです。  
移行しやすい端末の入れ替えは終わり、移行が難しい端末だけが残った状態だと考えられます。

#### Windows Server

Windows Server は、バージョン別の内訳をまとめた公開統計が見つかりませんでした。  
分かっているのは、Windows Server 2016 の割合だけです。

| 基盤 | 数値 | 指標 | 時点 | 出典 |
| :---- | :---- | :---- | :---- | :---- |
| Windows Server 2016 | 20.3% | Lansweeperが監視するサーバー比 | 2026年3月 | [The Register](https://www.theregister.com/2026/03/02/windows_11_market_share/) |

Lansweeperが監視しているサーバーの、およそ5台に1台が Windows Server 2016 という計算になります。  
Windows Server 2016 の延長サポートは、2027年1月12日に終了します（[InvGate](https://blog.invgate.com/windows-server-2016-end-of-life)）。  
この記事の公開時点から、残りわずか1か月半ほどです。

Windows Server 2012／2012 R2 は、有償の延長セキュリティ更新（ESU：Extended Security Updates）も2026年10月13日に終了しました（[Lansweeper](https://www.lansweeper.com/eol/windows-server-end-of-life/)）。  
しかし、2012／2012 R2 がどれだけ残っているかを示す公開統計はありませんでした。

Windows Server 2025 はまだ新しいため、稼働中のサーバーのほとんどは2022以前だと考えられます。  
ただし、これは推測です。

国内では、MM総研が2025年10〜12月に、Windows Server 2016 を利用する企業の用途と移行先を調べています（[@IT](https://atmarkit.itmedia.co.jp/ait/articles/2512/24/news003.html)）。  
国内の状況を詳しく知りたい方は、こちらを参照してください。

### .NET系

.NET系の基盤は、Microsoftの開発基盤の世代によって、大きく2つに分かれます。  
ここでは、Windows専用の旧世代を「.NET Framework 系」、クロスプラットフォームの新世代を「.NET（旧 .NET Core）系」と呼び分けます。

| 基盤 | 数値 | 指標 | 時点 | 出典 |
| :---- | :---- | :---- | :---- | :---- |
| .NET Framework | 35% | .NET開発者がよく使うランタイム（複数回答） | 2025年 | [JetBrains](https://lp.jetbrains.com/the-state-of-dotnet-2025/) |
| .NET 9／8／7／6／5以前 | 44%／56%／7%／14%／10% | 同上 | 2025年 | 同上 |
| VB.NET | 5% | .NETプロジェクトで使う言語 | 2025年 | 同上 |
| ASP.NET（.NET Framework 上） | 4.1% | サーバー側言語が判別できたWebサイト比 | 2026年11月 | [W3Techs](https://w3techs.com/technologies/details/pl-aspnet) |
| うち ASP.NET 4 | 95.9% | ASP.NETサイト内の割合 | 2026年11月 | 同上 |
| 旧ASP（Classic ASP） | 848,810サイト | 稼働中のサイト数 | — | [BuiltWith](https://trends.builtwith.com/framework/Classic-ASP) |
| ASP.NET（旧）／ASP.NET Core | 13.9%／19.9% | 開発者の利用率 | 2026年 | [Visual Studio Magazine](https://visualstudiomagazine.com/articles/2026/10/06/stack-overflow-2026-survey-vs-code-leads-visual-studio-takes-third.aspx) |
| Visual Basic（VB.NET） | 9位、1.88% | TIOBE指数 | 2026年11月 | [TechRepublic](https://www.techrepublic.com/article/news-tiobe-november-2026-java-overtakes-cpp/) |

.NET Framework は、今も .NET開発者の35%が日常的に使っています。  
Web上の ASP.NET サイトは、ほぼすべてが .NET Framework 4.x 上で動いています。  
新世代の ASP.NET Core が2016年に登場して10年以上経ちますが、旧世代の ASP.NET もまだ開発者の13.9%が使っているのです。

ここで注意してほしいのは、JetBrains の調査が .NET 10 の正式リリース前に行われた点です。  
そのため、回答者のほぼ全員が「.NET 9以前」を使っていたことになります。  
そして、.NET 8 と .NET 9 は、どちらも2026年11月10日にサポートを終了しました。  
調査時点で「最新の .NET を使っていた」開発者の多くも、.NET 10 へ移行していなければ、今はサポート切れの基盤を使っていることになります。

WebForms 単独と VB6（Visual Basic 6.0）の普及率は、公開データが見つかりませんでした。

### 言語・スクリプト

#### Java

Java は、Java 21 が伸びているものの、Java 17以前がまだ過半を占めています。

| 基盤 | 数値 | 指標 | 時点 | 出典 |
| :---- | :---- | :---- | :---- | :---- |
| Java 17／21／8／11／6 | 34%／31%／23%／23%／10% | 回答者比（複数回答） | 2025年 | [heise（Azul調査）](https://heise.de/-10266337) |
| Java 21／17／8／11 | 40%／39%／31%／17% | 開発者がよく使うバージョン | 2025年 | [Second Talent（JetBrains調査）](https://www.secondtalent.com/resources/domain-java-statistics/) |
| Java 17 | 35% | New Relicが監視する本番アプリ比 | 2024年 | [New Relic](https://newrelic.com/resources/report/2024-state-of-the-java-ecosystem) |

どの調査でも、2014年に登場した Java 8 が2〜3割の利用者を保っています。  
Azul の調査では、2006年に登場した Java 6 を使っている回答者が、今も10%いるという結果が出ています。

#### PHP

PHP は、Webで外部から観測できるため、バージョン別の数字が細かく出ています。

| 基盤 | 数値 | 指標 | 時点 | 出典 |
| :---- | :---- | :---- | :---- | :---- |
| PHP 8系 | 66.2% | PHPサイト内の割合 | 2026年11月 | [W3Techs](https://w3techs.com/technologies/history_details/pl-php) |
| PHP 8.0／8.1／8.2／8.3／8.4／8.5 | 4.6%／11.9%／24.3%／35.9%／13.9%／9.3% | PHP 8系サイト内の内訳 | 2026年11月28日 | [W3Techs](https://w3techs.com/technologies/details/pl-php/8) |
| PHP（サポート切れブランチ） | 48.3% | PHPサイト比 | 2026年10月 | [Axis Intelligence](https://axis-intelligence.com/?p=46050) |

W3Techs の内訳は「PHP 8系の中での比率」なので、そのままでは PHP サイト全体の比率になりません。  
そこで、PHP 8系の66.2%を掛けて、PHPサイト全体に占める比率に直してみます（計算は当方によるものです）。

| バージョン | PHPサイト全体に占める比率（概算） | サポート状況（2026年11月時点） |
| :---- | :---- | :---- |
| PHP 7系以前 | 約33.8% | 終了 |
| PHP 8.0 | 約3.0% | 終了（2023年11月） |
| PHP 8.1 | 約7.9% | 終了（2025年12月31日） |
| PHP 8.2 | 約16.1% | セキュリティ修正のみ（2026年12月31日まで） |
| PHP 8.3 | 約23.8% | サポート中 |
| PHP 8.4 | 約9.2% | サポート中 |
| PHP 8.5 | 約6.2% | サポート中 |

計算すると、**サポートの切れた PHP 8.1以前が、PHPサイト全体の約45%を占めています。**  
Axis Intelligence が独自に集計した48.3%とも、ほぼ一致する結果です。  
さらに、PHP 8.2 は2026年12月31日でサポートを終えるので、年が明けるとサポート切れの PHP は約6割に増えます。

#### VBScript と Windows PowerShell 5.1

VBScript と Windows PowerShell 5.1 は、利用率を示す公開統計が見つかりませんでした。  
公開されているのは、Microsoft の廃止・移行の計画だけです。

VBScript は、Microsoft が以下の3段階で廃止する予定です（[Microsoft Tech Community](https://techcommunity.microsoft.com/blog/Windows-ITPro-blog/vbscript-deprecation-timelines-and-next-steps/4148301)）。

| 段階 | 時期 | 内容 |
| :---- | :---- | :---- |
| フェーズ1 | 2024年後半 | Windows 11 バージョン 24H2 で、VBScript をオンデマンド機能（FOD：Features on Demand）として提供。既定では有効 |
| フェーズ2 | 2027年ごろ | VBScript のオンデマンド機能を、既定で無効にする |
| OSからの削除 | 未定 | VBScript の機能を Windows から削除する |

現在はフェーズ1の段階で、VBScript は「既定で有効なオプション機能」になっています。  
2027年ごろのフェーズ2からは、VBScript を使いたければ、利用者が自分で有効にしなければなりません。  
そして、時期は未定ですが、最終的には Windows から VBScript そのものが無くなります。

ただし、Office のライセンス認証スクリプト（`ospp.vbs`）など、Microsoft 製品自身にもまだ VBScript への依存が残っています。

Windows PowerShell 5.1 は Windows に標準搭載されているので、事実上すべての Windows 環境に入っています。  
2026年11月17日、Microsoft は次の Windows から PowerShell 7 を 5.1 のアップグレードとして同梱すると発表しました（[PowerShell Team Blog](https://devblogs.microsoft.com/powershell/powershell-7-coming-to-windows/)）。  
5.1 は Windows のライフサイクルに沿って更新が続き、将来は事前告知の上で削除されるそうです（[The Register](https://www.theregister.com/a/5310791)）。

### データベース

データベースの旧版の残存率は、MySQL 8.0以前が約77%と最も高く、SQL Server 2016以前は約15%です。

| 基盤 | 数値 | 指標 | 時点 | 出典 |
| :---- | :---- | :---- | :---- | :---- |
| MySQL 8.0／5.7 | 58%／18.8%（計約77%） | Perconaが監視するMySQL・MariaDBインスタンス比 | 2025年10月 | [The Register](https://www.theregister.com/2025/10/31/mysql_8_support_end/) |
| SQL Server 2016／2014以前 | 9%／6%（計約15%） | Brent Ozarの監視サービスのサーバー比 | 2026年春 | [Brent Ozar](https://www.brentozar.com/archive/2026/04/sql-constantcare-population-report-spring-2026/) |
| Oracle 18c以前 | 約94% | 18c以前を使っている回答者比 | 2025年 | [Rimini Street](https://www.riministreet.com/wp-content/uploads/2026/07/rimini-street-trading-oracle-ai-database-26ai-confusion-for-clarity-ebook.pdf) |
| PostgreSQL 14〜18 | 94%超 | Datadogが監視するインスタンス比 | 2026年5月 | [Datadog](https://datadoghq.com/state-of-postgres) |

どの数字も、ベンダーの顧客を対象にしたものなので、市場全体をそのまま表すものではありません。  
また、時点にも注意が必要です。

MySQL 8.0 は2026年4月30日にサポートを終了しましたが（[OpenLogic](https://www.openlogic.com/blog/mysql-8-end-of-life)）、上の約77%はその半年前の数字です。  
SQL Server 2016 も2026年7月14日に延長サポートを終了しましたが、上の数字はその直前の春の集計です。  
この集計を出していたサービスは終了が発表されているので、今後の更新は見込めません。

Oracle は、保有インスタンスのうち18c以前が占める割合の分布も公開されています。

| 18c以前が占める割合 | 回答者の比率 |
| :---- | :---- |
| 0% | 11% |
| 1〜25% | 28% |
| 26〜50% | 27% |
| 51〜75% | 25% |
| 76〜100% | 9% |

「18c以前を1台でも持っている」回答者が約9割いる一方で、「ほとんどが18c以前」という回答者は1割未満です。  
つまり、多くの組織は、新旧の Oracle を混在させて運用していると読めます。  
ただし、Rimini Street は Oracle のサードパーティ保守を販売している企業なので、古い版の利用者が多めに出ている可能性があります。

PostgreSQL は、約半数が15か16で動いています。  
13以前は6%未満と読めますが、14単独の割合は公表されていません。  
PostgreSQL 14 は、2026年11月12日にサポートを終了しました（[endoflife.date](https://endoflife.date/postgresql)）。

### 調査結果の早見表

ここまでの調査結果を、1つの表にまとめます。  
前述の通り、「代表的な数値」は指標が違うので、行どうしで比べることはできません。

| 基盤 | 代表的な数値 | 指標 | サポート状況（2026年11月時点） |
| :---- | :---- | :---- | :---- |
| Windows 10 | 25.13%／16.9% | 閲覧比／企業端末比 | 終了（ESUで延長可：個人2027年10月、法人最長2028年10月） |
| Windows Server 2016 | 20.3% | 監視サーバー比 | 2027年1月12日に終了予定 |
| Windows Server 2012／R2 | 不明 | — | ESUも終了 |
| .NET Framework | 35% | 開発者比 | 4.7以降はOSに従って継続（4.6.2 は2027年1月12日に終了） |
| .NET 8／9 | 56%／44% | 開発者比（調査時点） | 2026年11月10日に終了 |
| ASP.NET（.NET Framework 上） | 4.1% | Webサイト比 | .NET Framework に従う |
| Classic ASP | 848,810サイト | サイト数 | OS（IIS）のサポートに従う |
| VB.NET | 5% | .NETプロジェクト比 | 継続 |
| Java 17以前 | 過半 | 開発者比 | ベンダーにより異なる |
| PHP 8.1以前 | 約45% | PHPサイト比 | 終了 |
| VBScript | 不明 | — | 廃止予定 |
| Windows PowerShell 5.1 | 事実上すべてのWindows | — | Windows に従って継続 |
| MySQL 8.0以前 | 約77%（2025年10月） | 監視インスタンス比 | 終了 |
| SQL Server 2016以前 | 約15% | 監視サーバー比 | 終了 |
| Oracle 18c以前 | 約94% | 回答者比 | 終了 |
| PostgreSQL 13以前／14 | 6%未満／不明 | 監視インスタンス比 | 終了 |

この表から分かるのは、**サポートの切れた基盤が、どの分野でも無視できない割合で残っている**ことです。  
特に、外部から観測できる PHP では、サポート切れが半数近くを占めています。  
そして、数字が「不明」の基盤も少なくありません。  
数字が無いことは、残っていないことを意味しません。  
誰も数えていないだけなのです。

## レガシー基盤のセキュリティリスクについて

ここからは、前節の調査結果を元に、既にサポートの切れている基盤を取り上げ、そのセキュリティリスクの大きさを評価します。  
評価はこの記事独自のもので、公的な基準に基づくものではありません。  
その点は、ご了承ください。

### サポート切れとは「鍵が壊れても、もう修理されない」状態

最初に、「サポート切れ」の意味を整理しておきます。

ソフトウェアの「サポート」には、いくつかの段階があります。  
新機能の追加やバグ修正が行われる段階、セキュリティ修正だけが行われる段階、そして何の修正も行われなくなる段階です。  
この記事で「サポート切れ」と呼ぶのは、最後の段階、つまり**セキュリティ修正が提供されなくなった状態**です。

冒頭で、サイバー攻撃の被害は「壊れた鍵を放置した」結果だと述べました。  
サポート中の基盤なら、鍵が壊れていることが分かれば、ベンダーが修理部品（セキュリティパッチ）を届けてくれます。  
しかし、サポート切れの基盤では、鍵が壊れていることが世界中に知れ渡っても、修理部品はもう届きません。  
利用者が自力で鍵ごと交換する、つまり新しいバージョンへ移行するしかないのです。

また、古い基盤は、新しい暗号方式や認証方式そのものに対応していない場合があります。  
例えば、通信の暗号化に使われる TLS 1.3 は、Windows Server では2022から標準で使えるようになりました。  
冒頭で、攻撃者が狙うのは「古くなった暗号方式」などの隙だと述べましたが、古い基盤では、暗号方式そのものを最新にできないことがあるのです。

### 危険度を評価する3つの観点

サポート切れの基盤が全て同じように危険なわけではありません。  
この記事では、次の3つの観点で危険度を評価します。

| 観点 | 意味 | 危険度が高くなる条件 |
| :---- | :---- | :---- |
| 外部への露出 | 攻撃者がその基盤に直接触れられるか | インターネットから直接到達できる |
| 残存の規模 | どれだけの数が残っているか | 残存率が高い、または数が不明 |
| 放置の期間 | サポート終了からどれだけ経ったか | 終了から時間が経っている |

一番重いのは「外部への露出」です。  
インターネットに公開された Webサーバーは、世界中の誰からでも攻撃を試せます。  
一方で、社内ネットワークの奥にあるデータベースは、まず外側の防御を破らなければ攻撃が届きません。

露出の度合いは、以下の記号で表します。

- ◎：インターネットから直接到達できる（Webサーバー、Webアプリの基盤など）
- ○：利用者の操作を経由して攻撃が届く（メールの添付ファイルやWeb閲覧など）
- △：通常は内部ネットワークの奥にある（データベースなど）

### 既にサポートの切れている基盤の危険度

2026年11月時点で、既にサポートの切れている基盤を評価すると、以下のようになります。

| 基盤 | サポート終了 | 残存の規模 | 露出 | 危険度 |
| :---- | :---- | :---- | :---- | :---- |
| PHP 8.1以前 | 8.1：2025年12月31日 | PHPサイトの約45% | ◎ | **高** |
| Windows Server 2012／R2 | ESU：2026年10月13日 | 不明 | ◎〜△ | **高** |
| Windows 10 | 2025年10月14日 | 企業端末の約17% | ○ | **高** |
| .NET 8／9 以前 | 8／9：2026年11月10日 | 開発者の大半（調査時点） | ◎ | 中〜高 |
| MySQL 8.0以前 | 8.0：2026年4月30日 | 監視インスタンスの約77% | △ | 中〜高 |
| Java 6 | 2018年12月 | 回答者の10% | ◎〜△ | 中 |
| SQL Server 2016以前 | 2016：2026年7月14日 | 監視サーバーの約15% | △ | 中 |
| Oracle 18c以前 | 終了済み | 回答者の約94%が保有 | △ | 中 |
| Windows 7 | 2020年1月14日 | 閲覧の0.43% | ○ | 中 |
| PostgreSQL 14以前 | 14：2026年11月12日 | 13以前は6%未満 | △ | 低〜中 |

以下、危険度の高いものから順に、評価の理由を説明します。

#### PHP 8.1以前：最も危険

**サポート切れの基盤の中で、最も危険なのは PHP 8.1以前だと評価します。**  
3つの観点の全てで、危険度が高くなる条件に当てはまるからです。

PHP は Webサーバーで動くので、インターネットに直接晒されています。  
そして、サポート切れのバージョンが、PHPサイトの約45%を占めています。  
PHP 7系のように、サポート終了から何年も経ったバージョンも、PHPサイトの3分の1近くを占めています。

さらに、W3Techs のような調査サービスが、外部から PHP のバージョンを数えられることにも注意が必要です。  
調査サービスが外部からバージョンを見分けられるということは、攻撃者も同じように見分けられるということです。  
攻撃者は、インターネット全体を機械的に走査して、サポート切れの PHP を動かしているサーバーを探し出せるのです。

冒頭で触れた PHP の脆弱性（[IPA の注意喚起](https://www.ipa.go.jp/security/security-alert/2026/alert20261022.html)）で被害が広がったのも、この構造があるからだと考えられます。

[PHPの脆弱性対策について(CVE-2026-109618、CVE-2026-109619：PHP2shell)](https://www.ipa.go.jp/security/security-alert/2026/alert20261022.html)


#### Windows Server 2012／2012 R2：見えないことが危険

Windows Server 2012／2012 R2 は、有償の ESU も2026年10月13日に終わり、もう誰もセキュリティ修正を提供しません。  
それなのに、どれだけ残っているかを示す公開統計がありません。

サーバーOSは、Webサーバーとして外部に公開されていることもあれば、社内のファイルサーバーとして奥に置かれていることもあります。  
そのため、露出の度合いは用途次第です。

しかし、Windows Server 2016 が監視サーバーの20.3%を占めていることを考えると、さらに古い2012系も一定数は残っていると思われます。  
**数が分からない以上、危険度は低く見積もれません。**

#### Windows 10：攻撃の入口になる

Windows 10 は、2025年10月14日にサポートを終了しました。  
延長セキュリティ更新（ESU）を使えば、サポート終了後もセキュリティ修正を受けられます。  
個人向けの ESU は、2026年6月に期限が2027年10月12日まで延長されました。  
企業向けの有償 ESU は、最長で2028年10月10日まで続きます。  
しかし、企業の管理端末の約17%に残る Windows 10 のうち、どれだけが ESU を契約しているのかは分かりません。  
ESU に登録していない個人の PC も、閲覧ベースの25%の中に相当数含まれていると思われます。

Windows 10 のようなクライアントOSは、インターネットに直接公開されることは少ないです。  
しかし、メールの添付ファイルや、改ざんされたWebサイトの閲覧を経由して、攻撃が届きます。  
社内ネットワークへの「最初の入口」として狙われるのです。

Lansweeper は、Windows 10 を使い続けている端末は、Windows 11 の3倍のリスクを抱えていると報告しています（[Lansweeper](https://www.lansweeper.com/blog/insights/windows-10-holdouts-carry-three-times-the-risk-of-windows-11/)）。  
また、医療・製薬で残存率が23.0%と高いことも気になる点です。  
医療機関は、サイバー攻撃で診療が止まる被害が繰り返し報道されている分野だからです。

#### .NET 8／9 以前：「最新のつもり」が危険

.NET 8 と .NET 9 は、2026年11月10日にサポートを終えたばかりです。  
放置の期間はまだ短いので、今すぐ危険というわけではありません。

しかし、この基盤には特有の落とし穴があります。  
2025年の調査では、.NET開発者の56%が .NET 8 を、44%が .NET 9 を使っていました。  
.NET 8 は、.NET 10 が提供された2025年11月まで「最新の長期サポート版」だったので、利用者に「古い基盤を使っている」という自覚がありません。

皮肉なことに、旧世代の .NET Framework 4.8 は OS のサポートに従って今も修正が続いているのに、新世代の .NET 8 は既にサポートが切れているのです。  
「新しいから安全」とは限らないことを、この例は示しています。

.NET 8 から .NET 10 への移行は、.NET Framework から .NET への移行に比べれば、ずっと手軽です。  
早めに移行しておくことをお勧めします。

#### MySQL 8.0以前：数が多く、被害が大きい

MySQL は、Percona の監視データで、サポート切れの8.0以前が約77%を占めていました。  
この数字は8.0のサポート終了前のものなので、その後に移行が進んだ可能性はあります。  
それでも、移行が短期間で一気に進むとは考えにくいでしょう。

データベースは、通常は社内ネットワークの奥に置かれるので、外部から直接攻撃されることは少ないです。  
しかし、データベースには顧客情報や取引データなど、組織の最も重要なデータが入っています。  
外側の防御を一つでも破られれば、最後の砦になるのがデータベースです。  
**露出は小さくても、破られたときの被害が最も大きいのがデータベースなのです。**

#### Java 6：10%の衝撃

Java 6 は、2006年に登場し、Oracle の延長サポートも2018年12月に終わっています。  
それを、Azul の調査では回答者の10%が今も使っていると答えています。

Java のサポートは、Oracle や各ディストリビューターによって提供期間が異なるため、Java 8 や Java 11 は、有償・無償の長期サポートを受けられる場合があります。  
しかし、Java 6 を今もサポートしているベンダーは、ほとんど無いと思われます。

Java は、Webアプリケーションのサーバーとしても、社内の業務システムとしても使われるので、露出の度合いは用途次第です。  
古い Java で動く業務システムは、改修できる技術者がいないために、そのまま動かし続けているケースが多いと考えられます。

#### SQL Server 2016以前、Oracle 18c以前

SQL Server 2016以前は監視サーバーの約15%、Oracle 18c以前は回答者の約94%が保有しています。

どちらも、データベースとしての危険度は MySQL と同じ構造です。  
ただし、SQL Server には有償の ESU があり、SQL Server 2016 は2029年7月まで、SQL Server 2014 は2027年7月まで修正を受けられます。  
つまり、「SQL Server 2016以前」の中にも、まだ有償で修正を受けられるものがあるのです。  
Oracle も、Rimini Street のようなサードパーティ保守を利用している組織が多いと考えられます。  
有償の延長サポートやサードパーティ保守は、ベンダーの正規サポートと全く同じではありませんが、何の修正も受けられない状態よりは安全です。  
そのため、危険度は「中」と評価しました。

#### Windows 7、PostgreSQL 14以前

Windows 7 は閲覧ベースで0.43%まで減っており、規模としては小さいです。  
ただし、サポート終了から6年以上が経っているので、残っている端末の危険度は非常に高いと言えます。  
工場の制御端末や医療機器など、OSを入れ替えられない専用機器に残っていると考えられます。

PostgreSQL は、13以前が6%未満と少なく、14は2026年11月12日にサポートを終えたばかりです。  
今回の調査対象の中では、比較的移行が進んでいる基盤と言えます。

### まだサポートが続いている古い基盤

サポート切れではないものの、近い将来にサポート切れを迎える基盤や、廃止が決まっている基盤もあります。  
これらは、今すぐ危険というわけではありませんが、移行の準備を始めるべき基盤です。

| 基盤 | 状況 | 規模 |
| :---- | :---- | :---- |
| Windows Server 2016 | 2027年1月12日に延長サポート終了 | 監視サーバーの20.3% |
| PHP 8.2 | 2026年12月31日にサポート終了 | PHPサイトの約16% |
| VBScript | 2027年ごろに既定で無効化、その後 Windows から削除される予定 | 不明 |
| .NET Framework 4.8 | OS に従ってサポート継続 | 開発者の35% |
| Windows PowerShell 5.1 | Windows に従ってサポート継続 | 事実上すべての Windows |
| Classic ASP | OS（IIS）のサポートに従う。ただし VBScript 廃止の影響を受ける可能性がある | 848,810サイト |

特に注意が必要なのは、Windows Server 2016 と PHP 8.2 です。  
どちらも、この記事の公開から2か月以内にサポートが切れます。  
Windows Server 2016 には有償の ESU があり、契約すれば最長で2030年1月まで修正を受けられます。  
それでも、Windows Server 2016 が監視サーバーの約5台に1台を占めていることを考えると、2027年1月には ESU を契約していない「サポート切れのサーバー」が一気に増えることになるでしょう。  
PHP 8.2 も、年が明ければサポート切れの PHP を約45%から約6割に押し上げます。

Classic ASP は、VBScript で書かれることがほとんどの Web 技術です。  
Classic ASP は Windows に含まれる IIS の機能なので、そのサポート期間はホストOSのライフサイクルに従うと、Microsoft のサポート情報に書かれています（[Microsoft Learn](https://learn.microsoft.com/ja-jp/troubleshoot/developer/webapps/iis/active-server-pages/asp-support-windows)）。  
しかし、Classic ASP が依存している VBScript は、廃止が決まっています。  
Microsoft が公開している VBScript の廃止の年表（[Microsoft Tech Community](https://techcommunity.microsoft.com/blog/Windows-ITPro-blog/vbscript-deprecation-timelines-and-next-steps/4148301)）は、Windows 11 を対象にした説明で、Classic ASP や Windows Server への影響は書かれていません。  
そのため、VBScript の廃止で Classic ASP がどうなるのかは、今回の調査では確認できませんでした。

しかし、VBScript で書かれた Classic ASP のサイトが、VBScript の廃止と無関係でいられるとは考えにくいでしょう。  
2027年ごろのフェーズ2以降は、VBScript を有効にし直す手間が掛かり、OSから削除された後は動かなくなる可能性があると思われます。  
84万を超えるサイトが動いていることを考えると、今後の Microsoft の発表に注意しておいた方が良いでしょう。

### なぜレガシー基盤は使われ続けるのか

ここまで、レガシー基盤の危険性を述べてきましたが、使い続けている組織にも事情があります。

- 移行には、改修とテストの費用が掛かる
- 今動いているシステムを触ること自体が、障害のリスクになる
- 古いシステムを改修できる技術者がいない
- 業務アプリケーションや専用機器が、古い基盤でしか動かない

例えば、PHP 7 で書かれたWebアプリケーションを PHP 8 系に移行するには、非互換な変更に合わせてコードを修正しなければなりません。  
小さなWebサイトなら数日で終わるかも知れませんが、長年改修を重ねた業務システムでは、数か月の作業になることもあります。  
しかも、その作業は利用者から見て何も変わらない、つまり「売上を生まない」作業です。  
予算の優先順位が後回しになりやすいのは、ある意味で当然なのです。

しかし、サイバー攻撃の被害に遭えば、移行の費用とは比べものにならない損失が出ます。  
移行の費用は「売上を生まない作業」ではなく、「壊れた鍵を直す費用」として考えるべきだと思います。

どうしても移行できない場合も、打つ手が無いわけではありません。  
有償の ESU やサードパーティ保守を契約する、インターネットから切り離す、ネットワークを分離して到達できる範囲を狭める、といった方法があります。  
これらは根本的な解決ではありませんが、移行までの時間を稼ぐ現実的な手段です。

### 整理すると

整理すると、レガシー基盤のセキュリティリスクは、以下のようにまとめられます。

- 最も危険なのは、インターネットに晒されたサポート切れの基盤で、その代表が PHP 8.1以前
- 数が分からない基盤（Windows Server 2012系など）は、危険度を低く見積もれない
- データベースは露出が小さくても、破られたときの被害が最も大きい
- 「最新のつもり」の .NET 8／9 のように、自覚の無いサポート切れもある
- 2027年1月までに、Windows Server 2016 と PHP 8.2 が新たにサポート切れになる

### 将来予測

ここから先は、私の推測を含む話です。

AIエージェントによる攻撃の自動化が進めば、脆弱性が公表されてから攻撃が始まるまでの時間は、ますます短くなると思われます。  
これまでは、脆弱性の公表から攻撃が広がるまでに、ある程度の時間がありました。  
しかし、インターネット全体からサポート切れの基盤を探し出し、攻撃を試す作業が自動化されれば、その猶予はほとんど無くなるでしょう。

その一方で、レガシー基盤からの移行は、今回の調査を見る限り、ゆっくりとしか進んでいません。  
Windows 10 の管理端末での減少がほぼ止まっていることが、その象徴です。  
移行の速さが攻撃の速さに追いつかない状況は、しばらく続くと思います。

## 鍵を直すには、まず古い鍵がどこにあるかを知る

今回の調査で分かったのは、レガシー基盤の残存が、公開統計で見える範囲だけでも非常に大きいことです。  
そして、公開統計で見えない範囲の方が、もっと大きいかも知れません。

自分の組織で、どの基盤のどのバージョンが、どこで動いているのか。  
それが把握できていなければ、壊れた鍵を直すことはできません。  
まずは、自分の組織のシステムの棚卸しから始めることをお勧めします。

以上、2026年11月時点の、レガシーソフトウェア基盤の普及率とセキュリティリスクのまとめでした。

（この記事は、2026年11月時点で公開されていた情報を元に書かれています。Microsoft 製品のサポート終了日は米国時間です。普及率やサポート期間は変わっていくので、その点は配慮して読んでください）

## 関連資料

- PHPの脆弱性：[NHK（“PHPでぜい弱性確認 速やかな対応を”情報処理推進機構）](https://news.web.nhk/newsweb/na/nd-20261021de63209)、[IPA（PHPの脆弱性対策について）](https://www.ipa.go.jp/security/security-alert/2026/alert20261022.html)
- OS：[StatCounter](https://gs.statcounter.com/windows-version-market-share/desktop/worldwide)、[Lansweeper（Windows 10）](https://www.lansweeper.com/blog/insights/windows-10-holdouts-carry-three-times-the-risk-of-windows-11/)、[commandlinux](https://commandlinux.com/statistics/enterprise-desktop-os-deployment/)、[The Register](https://www.theregister.com/2026/03/02/windows_11_market_share/)、[Lansweeper（Windows Server EOL）](https://www.lansweeper.com/eol/windows-server-end-of-life/)、[@IT](https://atmarkit.itmedia.co.jp/ait/articles/2512/24/news003.html)、[InvGate](https://blog.invgate.com/windows-server-2016-end-of-life)
- .NET系：[JetBrains State of .NET 2025](https://lp.jetbrains.com/the-state-of-dotnet-2025/)、[W3Techs ASP.NET](https://w3techs.com/technologies/details/pl-aspnet)、[BuiltWith Classic ASP](https://trends.builtwith.com/framework/Classic-ASP)、[Microsoft Learn（ASPのサポート）](https://learn.microsoft.com/ja-jp/troubleshoot/developer/webapps/iis/active-server-pages/asp-support-windows)、[Visual Studio Magazine](https://visualstudiomagazine.com/articles/2026/10/06/stack-overflow-2026-survey-vs-code-leads-visual-studio-takes-third.aspx)、[TechRepublic（TIOBE）](https://www.techrepublic.com/article/news-tiobe-november-2026-java-overtakes-cpp/)
- 言語・スクリプト：[heise](https://heise.de/-10266337)、[Second Talent](https://www.secondtalent.com/resources/domain-java-statistics/)、[New Relic](https://newrelic.com/resources/report/2024-state-of-the-java-ecosystem)、[Azul](https://www.azul.com/?p=89862)、[W3Techs PHP 8](https://w3techs.com/technologies/details/pl-php/8)、[W3Techs PHP履歴](https://w3techs.com/technologies/history_details/pl-php)、[Axis Intelligence](https://axis-intelligence.com/?p=46050)、[Microsoft Tech Community（VBScript）](https://techcommunity.microsoft.com/blog/Windows-ITPro-blog/vbscript-deprecation-timelines-and-next-steps/4148301)、[PowerShell Team Blog](https://devblogs.microsoft.com/powershell/powershell-7-coming-to-windows/)、[The Register（PowerShell）](https://www.theregister.com/a/5310791)
- データベース：[The Register（MySQL）](https://www.theregister.com/2025/10/31/mysql_8_support_end/)、[OpenLogic](https://www.openlogic.com/blog/mysql-8-end-of-life)、[Brent Ozar](https://www.brentozar.com/archive/2026/04/sql-constantcare-population-report-spring-2026/)、[Rimini Street](https://www.riministreet.com/wp-content/uploads/2026/07/rimini-street-trading-oracle-ai-database-26ai-confusion-for-clarity-ebook.pdf)、[Datadog](https://datadoghq.com/state-of-postgres)、[endoflife.date](https://endoflife.date/postgresql)
