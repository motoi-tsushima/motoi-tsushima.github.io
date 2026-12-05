---
title: "2026年のサプライチェーン攻撃 事例一覧"
categories:
  - セキュリティ
tags:
  - サプライチェーン攻撃
  - セキュリティ
  - インシデント
---

2026年2〜11月に報じられたサプライチェーン攻撃の事例30件を、新しい順に一覧にしました。  
国内は共通SaaS や委託先からの情報漏えい、海外はパッケージや更新の改ざんが中心です。

サプライチェーン攻撃の報道は、毎週のように新しいものが出てきます。  
個々のニュースを追っていると、どれが同じ種類の事件で、どれが別物なのかが分からなくなりがちです。  
そこで、事例ごとに「型」を振り、出典付きで1か所にまとめました。

（この一覧の件数や日付は、2026年11月30日時点の各社発表と報道に基づいています。多くの事案は調査中で、数字が変わる可能性があります）

手口の分類の考え方、攻撃パターンの解説、用語の説明は、姉妹記事にまとめています。  
「サプライチェーン攻撃とは何か」から知りたい方は、先にこちらをご覧ください。

[2026年のサプライチェーン攻撃を手口別に整理する]({% post_url 2026-12-05-supply-chain-attacks-2026-by-method %})

## 「型」欄の見方

一覧の「型」欄の番号は、姉妹記事の6分類に対応しています。

| 型 | 名前 | 攻撃者が破る場所 |
| :---- | :---- | :---- |
| ① | パッケージ・レジストリ型 | メンテナのアカウント、公開用トークン |
| ② | ビルド・リリースパイプライン型 | CI/CD の設定不備、リリース用の認証情報 |
| ③ | ベンダーの更新・配布基盤型 | 配布サーバー、更新チャネル、マーケットプレイス |
| ④ | Webの第三者スクリプト型 | スクリプトの配信元、CDN |
| ⑤ | 共通SaaS・クラウド集約型 | 多くの企業が使う SaaS・クラウド基盤 |
| ⑥ | 委託先・業者のアクセス権悪用型 | 委託先・再委託先のアカウントやサーバー |

①〜④は、利用者の環境で悪性コードが動く「コードが届く」型です。  
⑤と⑥は、預けた先からデータや権限が漏れる「データが漏れる」型です。  
一覧を読むときは、まずこの2つのどちらに当たるかを見ると、事件の性質を掴みやすいと思います。

ここで使っている用語を簡単に説明しておきます。

- **パッケージ・レジストリ**：npm（JavaScript）や PyPI（Python）のように、プログラムの部品（パッケージ）を公開・配布する倉庫
- **メンテナ**：パッケージを管理し、新しい版を公開する権限を持つ開発者
- **CI/CD**：コードの検査・ビルド・公開を自動で行う仕組み。GitHub Actions が代表例
- **CDN**：Webサイトのファイルを配信する仕組み。多くのサイトが同じ配信元からスクリプトを読み込んでいます
- **SaaS**：メール配信や受注管理など、インターネット経由で利用するソフトウェア

その他の用語は、姉妹記事の「この記事で使う用語」で解説しています。

## 事例一覧（30件、新しい順）

| 日付 | 事例 | 地域 | 型 | 概要 | 出典 |
| :---- | :---- | :---- | :---- | :---- | :---- |
| 11月19日公表 | JPMorgan・Visa・Mastercard の委託先 | 海外 | ⑥ | 3社がそれぞれ、委託先の侵害で顧客データが流出したと発表。ランサムウェアグループ「n0n」が犯行を主張。委託先名は非公表。 | [ABC News](https://abcnews.com/US/story?id=138287705)、[SecureWorld](https://www.secureworld.io/industry-news/vendor-breaches-jpmorgan-visa-mastercard-customers) |
| 11月17日 | Microsoft agent-framework（PyPI） | 海外 | ① | 悪性の1.26.1と1.26.2が33分違いで公開され、Python 起動のたびに認証情報を盗む仕組みだった。公開は1時間未満。 | [BleepingComputer](https://bleepingcomputer.com/news/security/microsofts-agent-framework-pypi-package-compromised-to-steal-credentials)、[InfoWorld](https://www.infoworld.com/article/4250167/attackers-hijack-microsofts-agent-framework-package-to-steal-azure-and-ci-credentials-2.html) |
| 11月16日 | OPTIMJACK（Optimizely） | 海外 | ④ | 脆弱性 CVE-2026-132224 を突いて顧客プロジェクトに悪性 JavaScript を注入。178組織のサイト訪問者が影響を受けた可能性。 | [Bitsight](https://www.bitsight.com/blog/cve-2026-132224-optimizely-third-party-supply-chain-attack)、[Dark Reading](https://darkreading.com/cyber-risk/optimizely-malware-attacks-third-party-vendor-risks) |
| 11月16日確認 | Infoblox | 海外 | ⑥ | SharePoint のデータ移行業者が持つ正規アクセス権で侵入され、一部顧客の NIOS 構成スナップショットや従業員データが持ち出されたと報道。 | [Security Affairs](https://securityaffairs.com/?p=203309)、[TechRadar](https://techradar.com/pro/security/infoblox-confirms-company-and-customer-data-exposed-in-sharepoint-breach) |
| 11月11日公表 | Baker Tilly | 海外 | ⑥ | 外部委託先での侵害で、顧客とその扶養家族の個人情報の一部が漏えいしたと通知。 | [BleepingComputer](https://bleepingcomputer.com/news/security/baker-tilly-notifies-clients-of-data-breach-at-third-party-provider) |
| 11月10〜11日 | GoQSystem（EC受注管理） | 国内 | ⑤ | 問い合わせフォームの脆弱性から、1,694社・注文4,984,595件・4,367,390人分の情報が漏えい。利用店舗の公表も続く。 | [INTERNET Watch](https://internet.watch.impress.co.jp/docs/news/2156617.html)、[ビジネス+IT](https://www.sbbit.jp/article/cont1/188430) |
| 11月9日 | Ethersphere bee-js / Swarm Desktop | 海外 | ② | 盗まれた CI の認証情報でリリース自動化の仕組みを動かされ、悪性の bee-js 13.3.0 と Swarm Desktop 0.56.2 が公開された。npm 版には有効な来歴証明が付いていた。 | [The Hacker News](https://thehackernews.com/2026/11/hackers-compromise-etherspheres-bee-js.html)、[StepSecurity](https://www.stepsecurity.io/blog/ethersphere-bee-js-13-3-0-compromise) |
| 11月7日通知 | Who Gives A Crap | 海外 | ⑥ | 米国のマーケティングソフト提供元が10月30日に侵害され、豪州・英国・米国の顧客の個人情報の一部にアクセスされたと通知。提供元の名前は非公表。 | [Cybernews](https://cybernews.com/news/who-gives-crap-data-breach/)、[Cyber Daily](https://www.cyberdaily.au/security/14416-aussie-recycled-toilet-paper-brand-who-gives-a-crap-discloses-data-breach) |
| 11月4〜7日 | PyPI の小規模な悪性パッケージ群 | 海外 | ① | `dynamic-mcp`、`reqnest`、`genblaze-fal` などが報告された。既存パッケージの乗っ取りではなく、新規に投稿する型。 | [Corgea](https://corgea.com/research/dynamic-mcp-labelearthengine-api-reqnest-mcp-teamviewer-pypi-november-2026) |
| 11月3日 | PolinRider（npm） | 海外 | ① | 乗っ取られた10パッケージで、計12リリースに悪性ローダーが入れられた。長く更新のないパッケージも含まれる。 | [Sonatype](https://www.sonatype.com/resources/videos/polinrider-campaign) |
| 11月2日 | cPGuard（OPSSHIELD） | 海外 | ③ | 開発元の更新基盤が侵入され、約2,950台のサーバーで汚染された更新が実行された。機密ファイルの収集と隠し rootシェルの設置が行われた。 | [eSecurity Planet](https://www.esecurityplanet.com/ja/news/news-cpguard-supply-chain-attack-servers-ja/)、[SecurityOnline](https://securityonline.info/cpguard-supply-chain-attack) |
| 10月29日 | Claude Code VS Code 拡張（Cursor マーケットプレイス） | 海外 | ③ | 悪性ローダー入りの2.1.313が公開された。当初は複数の配布先が報じられたが、後に Cursor のみと確認された。 | [BleepingComputer](https://www.bleepingcomputer.com/news/security/malicious-claude-code-extension-on-cursor-planted-ssh-backdoors/)、[CSO Online](https://www.csoonline.com/article/4243210/cursor-removes-malicious-claude-code-extension-after-ssh-backdoor-attempt.html) |
| 10月28日発覚 | アララ「アララメッセージ」（メール配信） | 国内 | ⑤ | Webサーバーの脆弱性などを悪用され、重複を除き8,132万9,467件のメールアドレスが持ち出された。契約企業は最大約380社。サービスからなりすましメールも最大約713万通送られた。TKC など利用企業の公表も続く。 | [ScanNetSecurity](https://scan.netsecurity.ne.jp/article/2026/11/12/56759.html)、[Impress Watch](https://www.watch.impress.co.jp/docs/news/2153526.html)、[TKC](https://tkc.jp/news/2026/20261106/) |
| 10月24〜27日 | Convertr（ブラジルの EC 基盤） | 海外 | ④ | 自社運用のアクセス解析ツール Plausible が改ざんされ、全加盟店の決済ページにカード情報のスキマー（入力情報を盗むスクリプト）が仕込まれた。 | [BleepingComputer](https://bleepingcomputer.com/news/security/hackers-hijack-convertr-analytics-script-to-steal-payment-card-data) |
| 10月20日確認 | GMO「お名前.com デスクトップクラウド」 | 国内 | ⑤ | 一部顧客のサーバー環境に不正プログラムが置かれ、取引口座のログイン情報などが取得された可能性。影響の可能性があるサーバーは26,739件。 | [ScanNetSecurity](https://scan.netsecurity.ne.jp/article/2026/10/26/56564.html) |
| 10月20〜21日公表 | NEC の再委託先 → 大阪公立大学・大阪大学 | 国内 | ⑥ | 9月下旬に再委託先から盗まれた正規アカウントで大阪公立大学に侵入され、ファイルが暗号化された。大阪大学では77,851人分が漏えいし、無断の再委託や不要ファイルの保持も判明。 | [@IT](https://atmarkit.itmedia.co.jp/ait/spv/2610/22/news019.html)、[INTERNET Watch](https://internet.watch.impress.co.jp/docs/news/2150389.html) |
| 10月16日発覚 | ユミルリンク「Cuenote FC」（メール配信） | 国内 | ⑤ | プログラムの脆弱性からサポート担当者の認証情報を得て横展開された。49システムで延べ47,864,147件の配信先情報が漏えい。 | [ScanNetSecurity](https://scan.netsecurity.ne.jp/article/2026/11/20/56860.html)、[INTERNET Watch](https://internet.watch.impress.co.jp/docs/news/2151309.html) |
| 10月15〜16日 | Rank Math PRO（WordPress） | 海外 | ③ | 公式サイトからのダウンロードと自動更新で、約11時間にわたりバックドア入りの3.0.123が配られた。 | [BleepingComputer](https://bleepingcomputer.com/news/security/wordpress-seo-plugin-rank-math-compromised-to-backdoor-websites)、[Rank Math](https://www.rankmath.com/kb/pro-3-0-123-security-incident/) |
| 10月15日公表 | ポータス（北海道釧路市の委託先） | 国内 | ⑥ | 学習用端末の管理を受託していた事業者のサーバーが侵害され、児童生徒や教職員ら延べ約3万1千人分が流出した可能性。 | [熊本日日新聞（共同通信）](https://kumanichi.com/articles/2046814) |
| 10月11日検知 | アルカディア「SpeeCAN RAIDEN」（防災情報配信） | 国内 | ⑤ | 約800自治体が使う一斉配信サービスで、メールアドレス最大約313万6千件が漏えいした可能性。 | [INTERNET Watch](https://internet.watch.impress.co.jp/docs/news/2148069.html)、[ScanNetSecurity](https://scan.netsecurity.ne.jp/article/2026/10/16/56481.html) |
| 10月7日 | IDCフロンティア「IDCFクラウド」 | 国内 | ⑤ | 認証システムで使っていた OSS の脆弱性（OSS 名は非公表）から仮想化基盤の管理者権限を奪われ、495の企業・自治体の仮想サーバーが停止・暗号化された。JR東日本も、えきねっと・大人の休日倶楽部の会員最大約206万件のメールアドレス等が漏えいした可能性を発表。 | [@IT](https://atmarkit.itmedia.co.jp/ait/articles/2610/29/news044.html)、[ScanNetSecurity](https://scan.netsecurity.ne.jp/article/2026/10/09/56426.html)、[JR東日本](https://www.jreast.co.jp/press/2026/20261009_ho02.pdf) |
| 9月30日〜10月1日 | Studio → デジタル庁 | 国内 | ⑤ | ノーコードWeb制作サービスの脆弱性からクラウド環境に侵入された。利用者のデジタル庁は、最大13,323件と職員らのアカウント35件が漏えいした可能性を発表。 | [デジタル庁](https://www.digital.go.jp/press/a0a8f66c-b32d-4695-9372-bcd5d4280f22)、[ScanNetSecurity](https://scan.netsecurity.ne.jp/article/2026/10/28/56608.html) |
| 9月16日 | actions-cool の GitHub Actions（再活性化） | 海外 | ② | 5月に侵害されて無効化された2つの Action が再びアクセス可能になり、タグで参照するワークフローで悪性コードが再び動く状態になった。 | [Socket](https://socket.dev/blog/mini-shai-hulud-actions) |
| 9月14日 | Brevo（マーケティングツール） | 海外 | ④ | ハードコードされていた Cloudflare の APIキーが盗まれ、CDN のエッジでスクリプトが改ざんされた。10万以上のサイトで ClickFix（「人間であることの確認」などを装った偽画面で、利用者自身にコマンドを貼り付けて実行させ、マルウェアを入れさせる手口）の偽画面が出た可能性。 | [Security Affairs](https://securityaffairs.com/183000/hacking/brevo-supply-chain-attack-infected-over-100000-websites.html) |
| 9月14日 | Admin Menu Editor Pro（WordPress） | 海外 | ③ | 配布サイトが侵害され、Webシェルを仕込む2.35が正規の更新として配信された。少なくとも1,500サイトに導入。 | [セキュリティ対策Lab](https://rocket-boys.co.jp/?p=40911)、[BleepingComputer](https://www.bleepingcomputer.com/news/security/malcious-admin-menu-editor-pro-plugin-backdoors-1-500-wordpress-sites/) |
| 8月28〜30日 | Virtualizor（VPS管理ソフト） | 海外 | ③ | BGPハイジャック（通信経路の横取り）で更新の通信が乗っ取られ、正規の TLS証明書付きで悪性の更新が配信された。更新パッケージの署名は検証されていなかった。 | [BleepingComputer](https://bleepingcomputer.com/news/security/hackers-push-malicious-virtualizor-update-in-bgp-hijacking-attack) |
| 8月20日 | arrayref ほか（Rust） | 海外 | ① | 正規メンテナのアカウントから、偽クレートに依存する版が公開された。ビルドするだけで情報窃取マルウェアが動く。公開は86分間。 | [Rust Blog](https://blog.rust-lang.org/2026/08/20/supply-chain-attack-on-arrayref/)、[@IT](https://atmarkit.itmedia.co.jp/ait/spv/2608/31/news037.html) |
| 8月4日 | ChainDrop（npm） | 海外 | ① | Shai-Hulud 系の自己増殖型ワーム。メンテナのアカウント乗っ取りから始まり、4時間足らずで400以上のパッケージに広がった。 | [Zscaler](https://zscaler.com/blogs/security-research/tracking-shai-hulud-inside-chaindrop-npm-worm)、[SecurityWeek](https://www.securityweek.com/over-400-npm-packages-infected-in-chaindrop-supply-chain-attack/amp/) |
| 5月19日 | Mini Shai-Hulud（npm） | 海外 | ① | わずか1時間で323パッケージ・639バージョンの悪性版が公開された。 | [TechRadar](https://www.techradar.com/pro/security/mini-shai-halud-hackers-publish-over-600-compromised-npm-packages-developers-warned-to-be-on-their-guard) |
| 2〜3月 | TeamPCP（Trivy・KICS・LiteLLM ほか） | 海外 | ② | 攻撃者グループ TeamPCP が、OSS の脆弱性スキャナー Trivy の設定不備のワークフローを突き、3月19日に trivy-action の76タグ中75を悪性コードへ付け替えた。LiteLLM など他の OSS ツールも連鎖的に侵害。 | [Unit 42](https://unit42.paloaltonetworks.com/ja/teampcp-supply-chain-attacks/)、[Snyk](https://snyk.io/articles/trivy-github-actions-supply-chain-compromise) |

一覧を見ると、9月以降に事例が集中していることが分かります。  
これは、2026年の秋に攻撃が急増したというより、この一覧の集め方によるものです。  
2026年11月末時点の「最近の事例」として10〜11月を中心に集め、8〜9月の事例と、2〜5月の大規模な OSS 攻撃を参考として加えています。

## 型別・地域別の件数

30件を型と地域で数えると、次のようになります。

| 型 | 国内 | 海外 | 合計 |
| :---- | :---- | :---- | :---- |
| ① パッケージ・レジストリ型 | 0 | 6 | 6 |
| ② ビルド・リリースパイプライン型 | 0 | 3 | 3 |
| ③ ベンダーの更新・配布基盤型 | 0 | 5 | 5 |
| ④ Webの第三者スクリプト型 | 0 | 3 | 3 |
| ⑤ 共通SaaS・クラウド集約型 | 7 | 0 | 7 |
| ⑥ 委託先・業者のアクセス権悪用型 | 2 | 4 | 6 |
| 合計 | 9 | 21 | 30 |

国内の9件は、全て⑤と⑥の「データが漏れる」型です。  
逆に、海外の21件のうち17件は、①〜④の「コードが届く」型でした。  
国内と海外で、報じられる事件の性質がはっきり分かれているのです。

ただし、国内で①〜④の被害が無いという意味ではありません。  
国内の開発者も npm や PyPI を日常的に使っているので、海外の事例の影響を受けている可能性は十分にあります。  
国内の報道や公表が、個人情報の漏えいを伴う事案に集中しやすいことも影響していると思われます。  
この違いの意味は、姉妹記事の「国内と海外では『届き方』が違う」で考察しています。

## この一覧の範囲と注意

- 件数や日付は、2026年11月30日時点の各社発表と報道に基づきます。多くの事案は調査中で、数字が変わる可能性があります。
- 日付は発生日や発覚日を優先し、分からないものは公表日や通知日を「公表」「確認」などと付けて載せています。
- 利用企業による二次的な公表（アララの事案における TKC など）は、元の事案の行にまとめました。
- Joshin や日本経済新聞社などの大規模な漏えいは、現時点の発表で原因が委託先や外部サービスと示されていないため、一覧に含めていません。

数字は各社の続報で更新されることが多いので、最新の状況は出典のリンク先で確認することをお勧めします。

以上、2026年のサプライチェーン攻撃の事例一覧でした。  
それぞれの事例がどういう仕組みで被害を広げたのか、どう備えれば良いのかは、姉妹記事で解説しています。

[2026年のサプライチェーン攻撃を手口別に整理する]({% post_url 2026-12-05-supply-chain-attacks-2026-by-method %})
