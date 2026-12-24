---
title: "Avalonia UI のライセンス規定を解説します"
layout: single
classes: wide
permalink: /avaloniaui-license-guide/
author_profile: true
last_modified_at: 2026-12-24
---

<div class="notice--info" markdown="1">
**2026年12月時点の情報に更新しました（2026年12月20日）**

主な変更点

- 料金体系の変更（月額プランの廃止、Enterprise は3シート込みの基本料金に）
- DevTools MCP・Parcel MCP は Plus 以上で利用できる（旧版では Pro の特典と記載）
- 個人 Pro の UI コンポーネントを使える範囲（公式の説明が二重になっている点）
- 2026年12月10日の規定再編（Schedule 9 / 10 の統合、Schedule 15〜17 の新設）
- 開発支援ツールの版の呼び名を、公式サイトに合わせて Community edition / Plus edition に変更

**追記（2026年12月24日）**：Charts MCP を加え、テレメトリの説明を補いました。AI エージェントと Enterprise に関する解説記事へのリンクを加え、Enterprise の説明の一部を改めました。

旧版：2026年5月時点の情報（最終更新 2026年5月9日）
</div>

## Avalonia UI 概要

この記事のライセンス規定の内容は、2026年12月時点の情報を元に書かれています。ライセンス規定は変更されることがありますので、ご注意ください。（最終更新日：2026年12月24日）

この記事は個人ブログによる非公式の解説です。契約の判断は、必ず公式の [法務ページ](https://avaloniaui.net/legal) と [価格ページ](https://avaloniaui.net/pricing) で確認してください。

Avalonia UI は、.NET のクロスプラットフォームGUIフレームワークです。

.NETのフレームワークは、ほとんどがMicrosoft標準の物ですが、Avalonia はエストニアの **AvaloniaUI OÜ**から提供されているサードパーティ製品で、Microsoftとの資本関係はありません。（以降、Avalonia社 と呼称します）

Avalonia の基本的な解説は以下の記事に書きましたので、ここでは解説しません。

[Avalonia UI アーキテクチャパターン](https://snow-stack.net/dotnet10-GUI-architecture-list/#avalonia-ui-%E3%82%A2%E3%83%BC%E3%82%AD%E3%83%86%E3%82%AF%E3%83%81%E3%83%A3%E3%83%91%E3%82%BF%E3%83%BC%E3%83%B3)

Avalonia のライセンス規定は、わかりにくいので、この記事で詳しく解説しておきたいと思います。

### Avaloniaライセンス規定は2026年4月に再編され、その後も改定が続いている

Avaloniaはオープンソース製品として10年のリリース実績を持ちますが、最近ライセンス規定の変更を行いました。

2026年3月〜4月にかけて、Schedule 1系の旧 Accelerate ライセンスから、Schedule 8〜12 系の新ライセンス体系に再編され、2026年4月7日に、最新の Avalonia 12 がリリースされました。

その後も改定は続き、4月の再編以降、2026年9月19日（Enterprise のみ）、10月29日、12月10日の3回、ライセンス規定が改定されています。

12月10日の改定では、規定が再び再編されました。Plus と Pro の規定は、それぞれ個人用と組織用の2本に分かれていましたが、1本ずつ（Schedule 9 / 10）にまとめられました。

また、個人ライセンシー・組織ライセンシー・CI/CD の共通規定（Schedule 15 / 16 / 17）が新設されています。

特に重要な変更点として、無料と有料の範囲が変更されたので、最新のライセンス規定を良く理解しておく必要があります。今回の変更で、それまで無料で使用できていたユーザーの一部が有料枠に含まれる可能性があるので、無料枠と有料枠の違いを明確にしておく必要があります。

Avalonia の公式サイトは以下のリンクになります。

[**Avalonia 公式サイト**](https://avaloniaui.net/)

<del>今後、ライセンス規定の変更が行われるかどうかわかりませんが、ライセンス規定の内容から考えてかなり堅実な方針になったので、今後変更の可能性は少ないと個人的には考えています。</del>

（2026年12月の訂正）上の予想は外れました。4月の再編以降も、ライセンス規定は3回改定されています。

新しい規定には、AI エージェントに関する条項が次々に加わっています。私見ですが、AI コーディングの普及が背景にあるのかも知れません。

ライセンス規定は今後も変更されると考えて、備えておいてください。

## 1. Avaloniaライセンスの解説

### Avaloniaライセンスは本体と開発支援ツールで異なる

Avalonia のライセンスを理解する上で、注意しなければならない**要点**があります。

Avalonia は単独で動くソフトウェアではなく、アプリの開発者が部品として利用するコンポーネントフレームワークです。Avaloniaのライセンスは、**コンポーネント本体**と、**コンポーネントを使用した開発を支援するツール群**とで、それぞれ**異なるライセンス**を定めています。

### 1-1. Avalonia本体は無料

最新の Avalonia 12 以前から現在でも一貫して、**Avaloniaコンポーネント本体**は、**オープンソース**の**MITライセンス**で提供されており**無料**で使用できます。

MITライセンスとは、プログラムを利用・再配布する場合、著作権表示とライセンス条文を、ソフトウェアの全ての複製、または重要な部分に含めることを義務づけるライセンスです。また、本ソフトウェアは無保証であり、利用者の自己責任で使用することに合意することが求められます。

**商用利用は制限されません**が、**著作権表示**と**利用者の自己責任**での利用が義務づけられます。

[Avalonia License(MIT)](https://avaloniaui.net/legal/13)

### 1-2. 開発支援ツールは有料版と無料版がある

Avalonia には、コンポーネント本体とは別に**開発支援ツール群**が提供されています。Avaloniaライセンス規定でわかりにくいのは、この開発支援ツール群のライセンスです。

Avalonia 社が提供する有料の開発ツールおよびコンポーネント群は、以前は「Avalonia Accelerate」と総称されていました。Accelerate の新規受付は終了しており、現在は Plus・Pro・Enterprise のプランで提供されています。

開発支援ツール群は以下の四つに分類できます。

#### (1) IDE拡張

Avaloniaによる.NET開発は、Visual Studio による開発と、VS Code による開発の二種類の開発方式がMicrosoftだけでなくAvalonia社からも提供されており、それぞれのAvalonia開発の開発ツール（IDE）拡張機能が提供されています。

それぞれの正式な名称は、**Avalonia for Visual Studio** (Visual Studio 拡張) と **Avalonia for Code** (VS Code 拡張) と呼びます。

#### (2) DevTools

Avalonia DevToolsは、Avalonia UIアプリケーションのデバッグ、UI検査、プロパティ編集をリアルタイムに行える強力な診断ツールです。デバッグ実行中にF12キーで呼び出し、ビジュアルツリーの確認、レイアウト調整、イベント監視などをブラウザのデベロッパーツールの感覚で実行可能です。

#### (3) Parcel

Avalonia Parcelは、Avalonia UIで作成されたアプリをWindows、macOS、Linux向けに署名・パッケージ化・配布するための専用ツールです。CLI（コマンドライン）とGUIの両方で動作し、複雑なクロスプラットフォームのインストーラー作成を効率化します。

#### (4) Components

Avalonia Components（Pro 以上の有料プランで利用できる premium UI コンポーネント群）とは、オープンソースのクロスプラットフォームUIフレームワーク「Avalonia UI」を開発・運営するAvalonia社が提供する、有料の拡張コンポーネントとプロフェッショナルツールセットです。

（公式サイト上では「Pro components」「premium UI components」という表現が使われています）

無償版（MITライセンス）のコアフレームワークを補完するコンポーネントで、企業レベルの高度な開発を支援するために設計されています。

具体的な対象は:

- **MediaPlayer**(動画・音声プレイヤー)
- **On Screen Keyboard**(仮想キーボード)
- **Markdown Viewer**(Markdown レンダラー)
- **TreeDataGrid**(高機能データグリッド)
- **RichTextEditor**(リッチテキストエディター)
- **PDF Viewer**(PDF ビューアー)
- **Charts**(70 種類以上のチャート)

となります。

このほか、Plus 以上のプランでは **Hot Reload** が使えます。

AI 関連のツールとしては、Plus 以上で使える **DevTools MCP**・**Parcel MCP**（手元のマシンで動作する MCP サーバー）と、Avalonia 社が運営する無料の **Build MCP** があります。Build MCP は、AI エージェントが Avalonia のドキュメントを参照するための MCP サーバーで、DevTools MCP・Parcel MCP とは別物です。

このほか、Pro 以上では、チャートのプレビューとコードを生成する **Charts MCP** も使えます（公式ドキュメントによる。価格ページの比較表には載っていません）。

AI エージェントを使って開発するときのライセンス上の注意点は、[Avalonia のライセンスと AI エージェント](/avaloniaui-ai-agent-license/) で解説しています。

### 1-3. 開発ライセンス契約の種類

ライセンス規定は、Avalonia法的文書センター([avaloniaui.net/legal](https://avaloniaui.net/legal/))に掲載されています。

Avalonia のライセンスは多くの Schedule（附則） に分かれており、一見複雑に見えますが、3 つの軸の組み合わせで決まっています。

•	軸 1 - 機能レベル: Free → Community → Plus → Pro → Enterprise の順で、利用できる機能が拡大する

•	軸 2 - 購入主体: Individual(個人が自費購入)か Organisation(法人・組織が購入)か

•	軸 3 - 利用形態: 通常契約か Trial(試用)か

「軸3」については、他のソフトウェア販売によく見られるように、通常購入契約か「期間限定の体験版契約」としてのTrial版契約の違いです。製品として利用する場合は、「軸1」と「軸2」の組み合わせだけで考えて問題ありません。

Plus と Pro には、それぞれ Individual 版と Organisation 版が存在します。また、Pro には加えて Trial 版が存在します。

具体的には以下の種類になります。

> Free , Community ,
>
> Plus Individual , Plus Organisation ,
>
> Pro Individual , Pro Organisation , Pro Trial
>
> Enterprise 

### 1-4. 開発支援製品の種類

ライセンス契約の種類と別に、もう一つ、開発支援ツールの「版（edition）」の種類を理解しておく必要があります。

公式サイトの製品ページでは、四つのツール（Avalonia for Visual Studio・Avalonia for Code・DevTools・Parcel）のいずれについても、無料版を **Community edition**、有料版を **Plus edition** と呼んでいます。

（この記事の旧版では、無料版を「Essentials」、有料版を「Complete」と呼んでいましたが、公式サイトの呼び名に合わせて改めました）

#### (1) Community edition

無料で使用できる、機能限定版です。

**Avalonia for Visual Studio** (Visual Studio 拡張) と DevTools・Parcel の Community edition は、非商用に限って無料で使えます。商用利用はできません。

但し、例外規定([Schedule 12](https://avaloniaui.net/legal/12))として **Avalonia for Code** (VS Code 拡張) の Community edition だけは、商用利用を含めて完全無料で、アカウントも不要です。

基本的な XAML 編集機能を提供しています。Avalonia for Code の Community edition ではライブ XAML プレビューも使えますが、ツールボックスやアウトラインなどの機能は Plus edition だけです。

なお、Avalonia for Code の Community edition は、規定（Schedule 12）の上では「**Essentials**」と呼ばれています。名前に「Community」と付きますが、Schedule 8 の Community ライセンス（個人・非商用）とは別物で、商用利用もできます。この点は、間違えないように注意してください。

#### (2) Plus edition

有料で、商用利用が可能な版です。Plus・Pro・Enterprise の各プランに含まれます。

（Avalonia for Code の有料版は、Schedule 12 では「Complete Tier」と呼ばれています）

Community edition には無い「視覚的に UI をデザインできる数々の機能」や「モバイルアプリのデバッグ機能」、「パフォーマンス分析機能」など、より高度な機能が提供されています。

### 1-5. 機能レベルの解説

機能レベルによって、機能と有料・無料と価格が変わってきます。

価格と機能数の順に並べると以下の順になります。

Free → Community → Plus → Pro → Enterprise

#### (1) Free

Avaloniaからオープンソースで無償提供されているソフトウェアとツールを、**無料で使用できる**契約と機能レベルです。

利用できるツールは**制限**されますが、**商用利用も許されます**。

Free 契約を定義すると、Avalonia 本体(MIT) + Avalonia for Code （VS Code 拡張）の Community edition（規定上の名前は Essentials）の組み合わせのみで開発する行為が、Free 契約に該当します。

開発者用のAvaloniaユーザーアカウントを作成することなく、Avaloniaをダウンロードして開発した場合、このFree 契約をしていることになります。

使用できる開発支援ツールは、**Avalonia for Code (VS Code 拡張)** の **Community edition** だけです。

無料版ではありますが、Avalonia for Code (VS Code 拡張) を使用して開発したアプリは、例外的に商用利用が可能となります。

#### (2) Community

Avaloniaから提供されているソフトウェアとツールを、**無料で使用できる**契約と機能レベルです。

基本的に**非商用に限って**利用が**許**されます。**商用利用は認められません**。

Community 契約を定義すると、Avalonia 本体(MIT) + Visual Studio 拡張・DevTools・Parcel の Community edition も使うのに必要な無償ライセンスと言えます。

開発者用のAvaloniaユーザーアカウントを無償で作成した場合、この Community 版の契約をしていることになります。

Community 契約を結べるのは、18歳以上の個人だけです。組織が取得したり、費用を負担したり、利用を指示したりすることはできません。

Avalonia の **開発支援ツール**(Visual Studio 拡張・DevTools・Parcel)は使用状況テレメトリを Avalonia 社へ送信しており、Community ではテレメトリの無効化ができない仕様です。

また、使い続けるにはインターネット接続が必要です（定期的な確認があります）。

有料プランでは、使用状況テレメトリを調整できます（[FAQ ページ](https://avaloniaui.net/FAQ) による）。但し、ライセンスの確認に関わるデータの収集は、有料プランでも原則として無効化できません（[Avalonia UI Telemetry](https://avaloniaui.net/legal/telemetry) §6.1）。

注意が必要なのは、組織の機材での利用、組織のプロジェクトでの利用、組織ドメインのメールアドレスでの利用などが、組織のための利用とみなされる点です。これを覆すには、明白で説得力のある証拠が必要とされています。

組織のための利用と判断された場合の賠償額は、Enterprise の基本料金に 100% を上乗せした額が基準とされています。価格ページの FAQ でも、Community は仕事には一切使えないと説明されています。

使用できる開発支援ツールは、Avalonia for Code (VS Code 拡張) ・Avalonia for Visual Studio (Visual Studio 拡張) ・DevTools・Parcel  の各 **Community edition** です。

[Schedule 8: Avalonia Community Licence](https://avaloniaui.net/legal/8)

#### (3) Plus

Avaloniaから提供されているソフトウェアとツールを、**有料で使用できる**契約と機能レベルです。

**商用利用も許されます**。

開発者用のAvaloniaユーザーアカウントを作成して、Plus版の登録をすると、この Plus 版の契約を選択できます。使用状況テレメトリは既定でオンですが、有料プランでは調整できます（ライセンスの確認に関わるデータを除きます。(2) を参照）。

有料契約で、価格は個人（Individual）が年135ドル（約21,600円）、組織（Organisation）が1シートあたり年345ドル（約55,200円）のサブスクリプション契約となります（1ドル＝160円換算）。月額プランは廃止され、年払いのみです。

使用できる開発支援ツールは、Avalonia for Code (VS Code 拡張) ・Avalonia for Visual Studio (Visual Studio 拡張) ・DevTools・Parcel  の各 **Plus edition** と、**Hot Reload** です。

また、**DevTools MCP**・**Parcel MCP** を用いたAIエージェントも利用できます。（2026年5月時点の旧版では Pro の特典として紹介していましたが、現在は Plus 以上で利用できます）

Plus の規定は、2026年12月10日に個人用（9A）と組織用（9B）が Schedule 9 に統合されました。個人・組織の区別は、Schedule 15 と Schedule 16 で定められています。

[Schedule 9: Avalonia Plus Licence](https://avaloniaui.net/legal/9)

[Schedule 15: Individual Licensees](https://avaloniaui.net/legal/15)

[Schedule 16: Organisation Licensees](https://avaloniaui.net/legal/16)

#### (4) Pro

Avaloniaから提供されているソフトウェアとツールを、**有料で使用できる**契約と機能レベルです。

**商用利用も許されます**。

開発者用のAvaloniaユーザーアカウントを作成して、Pro版の登録をすると、この Pro 版の契約を選択できます。使用状況テレメトリは、Plus と同じ範囲で調整できます。

有料契約で、価格は個人（Individual）が年405ドル（約64,800円）、組織（Organisation）が1シートあたり年1,050ドル（約168,000円）のサブスクリプション契約となります。Plus と同じく、年払いのみです。

使用できる開発支援ツールは Plus edition になり、プレミアム UI コンポーネントが利用できるようになります。

使用できる開発支援ツール製品は、Plus で使えるもの（各 Plus edition・Hot Reload・DevTools MCP・Parcel MCP）の全てと、**Charts MCP**、以下の**UI コンポーネント**です。

- MediaPlayer(動画・音声プレイヤー)

- TreeDataGrid(Pro 版、高機能データグリッド)

- Markdown Viewer

- On Screen Keyboard(仮想キーボード)

- RichTextEditor(リッチテキストエディター)

- PDF Viewer(PDF ビューアー)

- Charts(70 種類以上のチャート)

**UI コンポーネントは、Pro 以上のプランでしか利用できません**。

但し、個人（Individual）の Pro で UI コンポーネントを使える範囲には注意が必要です。この点は「1-6. 購入主体の解説」で説明します。

**Priority GitHub Responses**（公開 GitHub での優先対応）については、公式の説明が二重になっています。価格ページの比較表では Enterprise だけの特典ですが、Pro の規定（Schedule 10）では、再現手順のあるバグ報告について Pro の顧客をベストエフォートで優先すると定めています（保証はされません）。

Pro の規定も、2026年12月10日に個人用（10A）と組織用（10B）が Schedule 10 に統合されました。

[Schedule 10: Avalonia Pro Licence](https://avaloniaui.net/legal/10)

[Schedule 15: Individual Licensees](https://avaloniaui.net/legal/15)

[Schedule 16: Organisation Licensees](https://avaloniaui.net/legal/16)

#### (5) Enterprise

Avaloniaから提供されているソフトウェアとツールを、**企業組織がビジネスで使用できる**契約と機能レベルです。

ビジネス用なので当然の事ながら、**商用利用も許されます**。

有料契約で、価格は年24,000ドル（約384万円）からです。この基本料金に3シート分が含まれ、4シート目以降は人数帯ごとの単価で追加します（1-7 の表の下の注記を参照）。

Enterpriseが提供するサービスは、Proが提供するサービスに加えて、以下のサービスが付加されます。

•    **1. ソースコードアクセス:** Avalonia 本体は MIT で公開されているが、Pro UI コンポーネントのソースは通常は非公開。Enterprise のみソースコードを閲覧・内部改変可能。デバッグ・トラブルシューティング目的に限定。

•    **2. 応答時間の目標がある直接エンジニアリングサポート:** 価格ページでは、通常は1営業日、重大な問題は8時間とされている（条件あり）。Avalonia フレームワークを構築している本人たちが直接対応。

•    **3. プライベート issue tracker:** 公開 GitHub ではなく、専用のプライベートチケットシステムで質問・報告。秘匿情報も扱える。

•    **4. Slack Connect 連携:** 自社 Slack ワークスペースから Avalonia エンジニアと直接コミュニケーション。公式サイトでは、気軽な質問用と説明されている（応答時間の目標は、チケットでの問い合わせが対象）。

•    **5. LTS（長期サポート）版:** LTS 版ごとに5年間のセキュリティ修正（条件あり）。

•    **6. オフライン環境でのアクティベーション:** オフライン用のライセンスキーによるアクティベーション（条件あり）。

•    **7. 知的財産補償:** 商用ツール・コントロールの知的財産補償（上限あり、条件あり）。

いずれも条件が定められています。詳しい内容は、[Avalonia Enterprise のライセンスを解説します](/avaloniaui-enterprise-license/) で解説しています。公式の規定は以下になります。

[Schedule 11: Avalonia Enterprise Licence](https://avaloniaui.net/legal/11)

Enterprise 契約を必要とする組織像は、

「本番障害時に Avalonia 内部を理解するエンジニアと直接話したい」

「規制業界(金融、医療、政府系)で、使用する Pro UI コンポーネントのソースコードを社内で確認できるようにしたい」

「長期間動かす予定で、同じ版を使い続けながらセキュリティ修正を受けたい」

といった、Avalonia を自社の中核技術として戦略的に採用しており、開発元と深い関係を持ちたい法人向けの契約形態です。

### 1-6. 購入主体の解説

Individual(個人が自費購入)か Organisation(法人・組織が購入)かを機能レベルごとに区別してライセンス契約を分割しています。

Community は Individual のみですが、Plus と Pro には、それぞれ Individual と Organisation の二種類のライセンスがあります。また、Pro には Trial 版も存在します。

なお、製品ページでは、Plus edition の30日無料試用も案内されています。

Free に Individual と Organisation の区別はありません。

Enterprise は法人組織専用の契約のため、Individual / Organisation の区別表示は設けられていません。

#### (1) Individual (個人が自費購入)

自然人(natural person)である個人が自分自身のために自費購入する。法人、企業、パートナーシップ、団体は購入できない。

費用は本人が自分で払うことが条件です。雇用主やクライアントなどが一部でも費用を払ったり、払い戻したりした場合は、個人ライセンスの権利は無効になります（[Schedule 15](https://avaloniaui.net/legal/15) §3.2）。購入時だけでなく、更新時も同じです。

個人（Individual）のツールは、個人のプロジェクトだけでなく、勤務先の仕事やクライアントの仕事にも使えます（自費で払うことが条件です）。

また、個人と組織のサブスクリプションは別の製品・別のアカウントで、途中で乗り換えることはできません（価格ページの FAQ による）。

#### (2) Organisation (法人・組織が購入)

法人・組織が従業員や契約者に提供する目的で購入する。Named User(指名ユーザー)単位で課金。

#### 個人 Pro の UI コンポーネントは、公式の説明が二重になっている

個人（Individual）の Pro で UI コンポーネントを使える範囲については、公式の規定（条文）と価格ページの FAQ で説明が異なっています。

**条文（[Schedule 15](https://avaloniaui.net/legal/15) §4.3）**：UI コンポーネントを組み込んで使い、配布できるのは「Personal Project」だけです。雇用主やクライアントのための作業には、できあがったアプリを本人が所有していても使えません。

「Personal Project」とは、本人がアプリの知的財産権を所有し、雇用主など組織の指示で行うものでも、組織のために行うものでも、組織に権利を譲るものでもないプロジェクトを指します。

**価格ページの FAQ**：本人だけが開発者の個人プロジェクトとフリーランス案件なら、自由に使えます。チームのプロジェクトで使う場合は、貢献する開発者全員が組織（Organisation）の Pro ライセンスでカバーされている必要があります。

整理すると、成果物の権利をクライアントに渡す受託案件については、条文では使えず、FAQ では使えると読めます。

どちらが優先されるのかは、私には判断できません。受託案件で個人 Pro の UI コンポーネントを使う予定がある場合は、Avalonia 社に確認することをお勧めします。

### 1-7. ライセンス契約一覧

Avalonia の法的文書センター([avaloniaui.net/legal](https://avaloniaui.net/legal/))に掲載されている Schedule の一覧を、理解しやすい順序で整理します。

Plus と Pro の規定（Schedule 9 / 10）は個人・組織で共通です。個人には Schedule 15、組織には Schedule 16 の共通ルールが加わります。

| **Schedule**                                     | **プラン**      | **購入主体**    | **料金**              | **特徴**                                                     |
| ------------------------------------------------ | --------------- | --------------- | --------------------- | ------------------------------------------------------------ |
| [(MIT)](https://avaloniaui.net/legal/13)         | Avalonia(本体)  | 全員            | 無料                  | MIT ライセンス、フレームワーク本体、商用 OK                  |
| [Schedule 8](https://avaloniaui.net/legal/8)     | Community       | Individual のみ（18歳以上） | 無料      | 非商用限定、開発支援ツールの Community edition、テレメトリ必須、インターネット接続必須 |
| [Schedule 9](https://avaloniaui.net/legal/9) + [15](https://avaloniaui.net/legal/15) | Plus | Individual | 年135ドル（約21,600円） | 自費購入、開発支援ツールの Plus edition（Hot Reload を含む）、DevTools MCP / Parcel MCP、商用 OK |
| [Schedule 9](https://avaloniaui.net/legal/9) + [16](https://avaloniaui.net/legal/16) | Plus | Organisation | 年345ドル（約55,200円、seat課金） | 法人購入、Named  User 単位                  |
| [Schedule 10](https://avaloniaui.net/legal/10) + [15](https://avaloniaui.net/legal/15) | Pro | Individual | 年405ドル（約64,800円） | Plus Individual +  Pro UI コンポーネント（使える範囲に注意、1-6 を参照） |
| [Schedule 10](https://avaloniaui.net/legal/10) + [16](https://avaloniaui.net/legal/16) | Pro | Organisation | 年1,050ドル（約168,000円、seat課金） | Plus Organisation  + Pro UI コンポーネント |
| [Schedule 10C](https://avaloniaui.net/legal/10C) | Pro Trial       | (試用)          | 無料（30日）          | Pro 機能の試用ライセンス、評価目的のみ。期間終了後は試用版で作ったアプリも動かなくなる |
| [Schedule 11](https://avaloniaui.net/legal/11)   | Enterprise      | Organisation    | 年24,000ドルから（約384万円から、3シート込み） | Pro 全機能 + ソースコードアクセス + 応答時間の目標がある直接サポート + LTS（5年） + オフラインキー + 知的財産補償 + Slack Connect 連携 + プライベート issue tracker（いずれも条件あり） |
| [Schedule 12](https://avaloniaui.net/legal/12)   | Code Essentials | 全員            | 無料                  | VS Code 拡張の無料版（サイト上の名前は Community edition）、商用 OK、アカウント不要、特殊扱い |

表の料金についての注記です。

- 料金は年額・税別です。2026年12月時点で、個人・組織とも年払いのみです（月額プランは 2026年12月10日に新規申込を終了しました。既存の月額契約は 2027年11月が最後の更新月です）。
- Enterprise の4シート目以降は、人数帯（4〜10、11〜25、26以上）ごとの単価で、人数が多いほど安くなります。帯ごとの単価は価格ページには載っておらず、Enterprise ページの計算ツールで確認する形です。単価と計算例は、[Avalonia Enterprise のライセンスを解説します](/avaloniaui-enterprise-license/) に載せています。
- 円換算は 1ドル＝160円です。

旧版（2026年5月時点）の表から大きく変わったのは、月額プランがなくなったことと、Enterprise が1シート単価から3シート込みの基本料金に変わったことです。

### 1-8. 機能レベル（契約）別の機能対応表

料金ページの比較表に基づく機能レベル（契約）階層別の機能対応関係を一覧します。

列が契約機能レベル、行が提供される具体的な機能製品です。

先に解説したように、**Community edition** は**無料**で原則として商用利用**不可**（Avalonia for Code だけは例外）、**Plus edition** は**有料**で商用利用**可能**な版です。

[Avalonia Pricing](https://avaloniaui.net/pricing) : 料金ページ

| **機能**                        | **Free** | **Community** | **Plus** | **Pro**  | **Enterprise** |
| ------------------------------- | -------- | ------------- | -------- | -------- | -------------- |
| Avalonia 本体(MIT)              | ✓        | ✓             | ✓        | ✓        | ✓              |
| 商用利用                        | ✓        | 不可          | ✓        | ✓        | ✓              |
| VS Code 拡張                    | Community edition | Community edition | Plus edition | Plus edition | Plus edition |
| VS 拡張                         | —        | Community edition | Plus edition | Plus edition | Plus edition |
| DevTools                        | —        | Community edition | Plus edition | Plus edition | Plus edition |
| Parcel                          | —        | Community edition | Plus edition | Plus edition | Plus edition |
| Hot Reload                      | —        | —             | ✓        | ✓        | ✓              |
| DevTools MCP / Parcel MCP       | —        | —             | ✓        | ✓        | ✓              |
| Charts MCP ※2                   | —        | —             | —        | ✓        | ✓              |
| Pro UI コンポーネント           | —        | —             | —        | ✓        | ✓              |
| Priority GitHub  Responses      | —        | —             | —        | ※1       | ✓              |
| ソースコードアクセス(Pro  含む) | —        | —             | —        | —        | ✓              |
| 応答時間の目標があるサポート    | —        | —             | —        | —        | ✓              |
| LTS（5年）                      | —        | —             | —        | —        | ✓              |

※1 Priority GitHub Responses（公開 GitHub での優先対応）は、価格ページの比較表では Enterprise だけにチェック印が付いています。一方、Pro の規定（[Schedule 10](https://avaloniaui.net/legal/10)）では、再現手順のあるバグ報告について Pro の顧客をベストエフォートで優先すると定めています（保証はされません）。公式の説明が二重になっているため、Pro の欄は「※1」としました。

※2 Charts MCP は価格ページの比較表には載っておらず、[公式ドキュメント](https://docs.avaloniaui.net/tools/ai-tools/charts-mcp) の説明に基づきます。

この表から分かるように、Plus と Pro の主な違いは UI コンポーネントの有無です。Enterprise では、さらにソースコードアクセスやサポート、LTS が加わります。

### 1-9. その他の変更（2026年12月）

2026年12月までの改定では、ここまで解説した以外にも、次のような変更がありました。詳しくは、それぞれの公式の規定を参照してください。

- **CI/CD ライセンス（[Schedule 17](https://avaloniaui.net/legal/17)）**：ビルドサーバーや CI/CD パイプラインで有料製品を使うには、顧客ポータルで発行する CI キーが必要になりました。費用は通常サブスクリプションに含まれ、追加料金はかかりません。但し、CI キーは開発者のライセンスの代わりにはならず、開発者は全員ライセンスが必要です。
- **Build MCP（[Schedule 14](https://avaloniaui.net/legal/14)）**：AI エージェントが Avalonia のドキュメントを参照できる MCP サーバーです。無料で商用にも使えますが、送ったリクエストは Avalonia 社に保存・分析されることがあります。
- **Enterprise（[Schedule 11](https://avaloniaui.net/legal/11) v2.0）**：LTS の条件、契約が終わった後の扱い、AI エージェントの作業の扱いなどが、v1.0（2026年3月26日発効）から大きく変わりました。既存の契約者には、2026年12月10日以降の最初の更新から新しい条件が適用されます。
- **基本約款（[Master Terms](https://avaloniaui.net/legal/master-agreement) v2.0）**：既存の Accelerate・Plus・Pro・Enterprise の契約者は、2026年12月10日以降の最初の更新時に、新しい規定への同意が必要です。

これらの詳しい内容は、記事が長くなりすぎるので、ここでは扱いません。

CI/CD ライセンスと Build MCP のうち、AI エージェントに関係する部分は、[Avalonia のライセンスと AI エージェント](/avaloniaui-ai-agent-license/) で解説しています。

Enterprise については、[Avalonia Enterprise のライセンスを解説します](/avaloniaui-enterprise-license/) で解説しています。

## 2. 商用利用の定義

商用利用や非商用利用の定義は、Avalonia公式サイトの以下のページに記載されています。

[Schedule 8: Avalonia Community Licence](https://avaloniaui.net/legal/8)

以下は一部、引用したものと、その翻訳です。

> "Commercial Use" means any use of the Software to develop commercial products (products distributed or made available for a fee, or used as part of the Customer's business activity) or to provide paid services. Creation of audiovisual content, where the use of the Software is only demonstrated by the Customer for educational or other non-commercial purposes, is not considered Commercial Use, even if the content itself is made available for a fee or profit.
>
> "Non-Commercial Use" means any use that does not fall under the definition of Commercial Use.
>
> 「商用利用」とは、商用製品（有料で配布または提供される製品、または顧客の事業活動の一部として使用される製品）の開発、または有料サービスの提供を目的としたソフトウェアの利用を意味します。お客様が教育目的またはその他の非営利目的でソフトウェアの使用を実演するだけの視聴覚コンテンツの作成は、たとえコンテンツ自体が有料または営利目的で提供される場合でも、商用利用とはみなされません。
>
> 「非商用利用」とは、商用利用の定義に該当しないあらゆる利用を意味します。

#### 非商用・商用の具体例

#### 非商用として Community で合法な活動

•    Avalonia の学習・自己教育

•    個人的な趣味プロジェクト

•    商業的利益を得ていない OSS 貢献

•    チュートリアル、ブログ記事、講座などのコンテンツ作成

•    業務と関係のない、個人の学習・検証（私物の機材と個人のアカウントで）

#### 商用として Plus 以上が必要な活動

•    有償ソフトウェアの開発(販売前の開発段階を含む)

•    所属先の業務で Avalonia を使用する開発

•    受託・フリーランス案件での Avalonia 開発

•    業務のための Avalonia の PoC・検証（時間帯を問わない）

•    広告収益等で直接収益化されるサービスの開発

公式の線引きは時間帯ではなく、誰のための作業か、誰の機材・アカウントを使うかです。業務のための検証は、業務時間外でも Community では行えません。

## 3. 製品ページ

| **製品**                                                     | **URL**                               |
| ------------------------------------------------------------ | ------------------------------------- |
| Avalonia 12 概要                                             | https://avaloniaui.net/avalonia       |
| Avalonia for Code                                            | https://avaloniaui.net/vscode         |
| Avalonia for  Visual Studio                                  | https://avaloniaui.net/visual-studio  |
| Avalonia for VS  12.0 リリースノート(有料版の機能の明記あり) | https://avaloniaui.net/whats-new/12-0 |
| DevTools                                                     | https://avaloniaui.net/devtools       |
| Parcel                                                       | https://avaloniaui.net/parcel         |

### 3-1. Pro コンポーネント個別ページ

| **コンポーネント**  | **URL**                                   |
| ------------------- | ----------------------------------------- |
| Media Player        | https://avaloniaui.net/media-player       |
| On Screen  Keyboard | https://avaloniaui.net/on-screen-keyboard |
| Markdown Viewer     | https://avaloniaui.net/markdown-viewer    |
| Tree Data Grid      | https://avaloniaui.net/tree-data-grid     |
| Rich Text Editor    | https://avaloniaui.net/rich-text-editor   |
| PDF Viewer          | https://avaloniaui.net/pdf-viewer         |
| Charts              | https://avaloniaui.net/charts             |

### 3-2. ポータル・コミュニティ

| **項目**                 | **URL**                                                      |
| ------------------------ | ------------------------------------------------------------ |
| Avalonia ポータル        | https://portal.avaloniaui.net                                |
| Community ライセンス取得 | [portal.../tier=community](https://portal.avaloniaui.net/avalonia/get-license?tier=community) |
| ドキュメント             | https://docs.avaloniaui.net/                                 |
| GitHub                   | https://github.com/AvaloniaUI/Avalonia                       |

## 4. ライセンスの選択肢

最後に、簡単にライセンスの選択肢をガイドします。

（日本円価格は、為替レート 1ドル＝160円 換算の金額です）

### 4-1. 無償配布なら

フリーソフトの配布など収益の発生しない非営利目的でのAvaloniaの利用ならば、Free と Community が選択できます。

使用できる開発支援ツールは、Community edition に限られます。

### 4-2. 個人開発（商用）なら

商用目的でソフトウェアを配布するのなら、ソフトウェア製品販売でも受託開発でも社内システム開発でも有料契約のPlusかPro契約を交わす必要があります。

個人でソフトウェア製品販売するならば、Plus か Pro の Individual 契約を選択することになります。

[Schedule 9: Avalonia Plus Licence](https://avaloniaui.net/legal/9)

[Schedule 15: Individual Licensees](https://avaloniaui.net/legal/15)

価格は、

Plus Individual なら、年135ドル（21,600円）のサブスクリプション

Pro Individual なら、年405ドル（64,800円）のサブスクリプションです。

（2026年12月時点で月額プランは廃止され、年払いのみです）

個人（Individual）のツールは、受託案件や勤務先の仕事にも使えます。但し、Pro の UI コンポーネントを受託案件で使う場合は、公式の説明が二重になっています。「1-6. 購入主体の解説」を参照してください。

Pro の購入前には 30 日無料の Trial 版で試用できます([Schedule 10C](https://avaloniaui.net/legal/10C))。但し、試用期間が終わると、試用版で作ったアプリも動かなくなります。

また、Avalonia for Visual Studio と Avalonia for Code の製品ページでは、Plus edition の30日無料試用も案内されています。

もし、便利な開発支援ツールを使用することなく、Avalonia本体と**Avalonia for Code (VS Code 拡張)** の **Community edition**（規定上の名前は Essentials）だけでアプリを開発し、販売するのならば Free契約（無料）でも商用利用が許されます。

この場合は、個人だけではなく、法人組織でも商用利用が許されます。

[Schedule 12: Avalonia for Code (Essentials)](https://avaloniaui.net/legal/12)

### 4-3. 法人開発（商用）配布なら

営利目的法人がソフトウェアを開発しビジネスに利用するのならば、PlusかProかEnterprise契約を交わす必要があります。

法人でソフトウェア製品販売するならば、Plus か Pro の Organisation 契約かEnterprise契約を選択することになります。

[Schedule 9: Avalonia Plus Licence](https://avaloniaui.net/legal/9)

[Schedule 10: Avalonia Pro Licence](https://avaloniaui.net/legal/10)

[Schedule 16: Organisation Licensees](https://avaloniaui.net/legal/16)

[Schedule 11: Avalonia Enterprise Licence](https://avaloniaui.net/legal/11)

Plus と Pro の価格は、1 シート(1 ユーザー)あたり以下のようになります。実際の総額は、契約する Named User 数を掛けた金額になります。

Plus Organisation なら、年 345ドル/seat（55,200円/seat）のサブスクリプション

Pro  Organisation なら、年 1,050ドル/seat（168,000円/seat）のサブスクリプションです。

Enterprise は1シート単位ではなく、年 24,000ドル（約384万円）からの基本料金に3シート分が含まれます。4シート目以降は、人数帯（4〜10、11〜25、26以上）ごとの単価で追加します。

[Avalonia Pricing](https://avaloniaui.net/pricing)

例として、5 人の開発者で Pro Organisation を契約する場合、年 1,050 ドル × 5 = **5,250 ドル(約 84 万円)** となります。

### 4-4. 受託開発（事業用）なら

営利企業の事業用（社内業務用を含む）ソフトウェアを委託先企業が受託開発する場合は、開発に携わる開発者全員が有料ライセンスでカバーされている必要があります。

受託側の組織がライセンスを持つ方法のほか、発注側の組織ライセンスのシートを受託者に割り当てる方法もあります（[Schedule 16](https://avaloniaui.net/legal/16) では契約者も Named User にできます）。

Plus・Pro・Enterprise のどの機能レベルが必要なのかは、その開発規模と開発内容によって異なります。

価格については、「法人開発（商用）配布なら」の解説と同様です。

## 5. WPF か Avalonia か

Avalonia UI は、WPF並のグラフィカルな表現力を持ち、使い方も WPF によく似て、WPF の XAML 開発のスキルが生かせるクロスプラットフォーム開発コンポーネントです。

さほどグラフィック機能を必要としなければ Webアプリで良いと思われますが、高度なグラフィック機能を必要とする場合、WPF・MAUI・C++&WinUI3・Avalonia が選択肢に入ってくると思います。

MAUIはスマホに最適化しているので表現力に限りがあります。高度な表現とUIを必要とする場合 WPFはまだ必要性が高いと考えられます。

WPF を選択すべきか、Avalonia UI を選択すべきかの判断基準は、以下の点に注目すると良いと思います。

- ライセンス料の負担（WPFは無料、Avaloniaは有料）
- 対応OS（WPFは Windowsのみ、Avaloniaは Windows・Linux・macOS・iOS・Android・WebAssembly）
- ネイティブコードの必然性（WPFはNativeAOT未対応、AvaloniaはNativeAOT対応）
- 使用するコンポーネントの仕様（WPF対応製品を使用するか、Avaloniaコンポーネントを使用するか）
- 日本語の文書やサポート体制

米国などは、Mac と Linux の普及率が上昇していますから、クロスプラットフォーム対応は重要度が高いですが、日本では今でもWindowsの天下ですから、業務システムのクロスプラットフォーム対応の必然性は低いと思われます。

しかし、業務システム端末にタブレット端末やスマホを使用する事を検討しているのなら、.NET MAUIと共に Avalonia は検討対象に入ります。

コンポーネントにWPFに依存したサードパーティ製品を使用したい場合は、WPFを選択することになります。（[InputManPlus for WPF](https://developer.mescius.jp/inputmanplus-wpf) など）

WPFは無料ですが、Avaloniaは有料（例えば 50 人規模の開発組織で Pro Organisation だと年 5 万 2,500 ドル＝約 840 万円になります）なので、コスト面を考えたときは、WPF一択になるかも知れません。

比較的、コスト負担の軽い個人開発者には、Avaloniaの方が魅力的になる可能性もあります。

AI翻訳や機械翻訳全盛の現代において、日本語の言葉の壁の高さは、それほど大きくないかもしれませんが、これは個人差があるでしょう。

低レイヤーの描画機構には、WPF は DirectX9を、Avalonia は Skia を使用しており[将来は Impeller の対応](https://avaloniaui.net/blog/avalonia-partners-with-google-s-flutter-t-eam-to-bring-impeller-rendering-to-net)も計画されています。（DirectX の最新版は DirectX12です）

日本においては、ほとんど無名に近い Avalonia ですが、積極的なアップデートが行われているGUIコンポーネントであり、クロスプラットフォーム開発コンポーネントとしては将来有望な製品でもあります。

総合的に考えると、WPF か Avalonia かの選択は、悩ましい選択になると思います。

## 6. 最後に

Avalonia のライセンス規定は、非常にわかりにくく、生成AIに質問しても簡単には理解できませんでした。

私のプロンプトが悪いのかも知れませんが、予備知識の無い人が簡単にAIに質問して、一発で適切な回答を得られる性質の情報ではないと思います。

この記事は、AIに質問して簡単に回答を得られない記事の一例でもあります。

この記事を、Avalonia ライセンス規定の理解の一助として、ご利用ください。

