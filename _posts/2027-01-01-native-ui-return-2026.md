---
title: "デスクトップアプリの Native 回帰は本物か ― 2026年の動きを検証する"
categories:
  - デスクトップアプリ
tags:
  - GUI開発
  - クロスプラットフォーム
  - Electron
  - WinUI
  - SwiftUI
  - Avalonia
  - Flutter
---

2026年は、「デスクトップアプリは Native に戻るべきだ」という話題が目立った年でした。  
Microsoft は Windows 11 の中核 UI を WinUI へ移すと表明しました。  
Apple も WWDC で、Notion が UI を SwiftUI へ移行中だと紹介しました。

では、この回帰は本物なのでしょうか。  
調べた結果を先に書きます。

- **OS ベンダーの方針としては本物です。** ただし、製品への反映は途中です。
- **アプリ市場で確認できるのは「Electron 離れ」です。** OS 標準 UI へ移った例は少数で、独自描画の UI へ移った例の方が多く見つかりました。

この記事は、Avalonia や Flutter のようなクロスプラットフォーム開発基盤の是非を考えるための資料として書いています。  
是非そのものの結論は出しません。  
情報は2027年1月1日時点のものです。

## この記事での「Native」の定義

「Native」は、人によって指す範囲が違います。  
この記事では、**OS ベンダーが自社 OS 向けに提供している UI 基盤を使うこと**に限ります。  
以下、この UI 基盤を「OS 標準 UI」と呼びます。

| 分類 | 例 | この記事での扱い |
| :---- | :---- | :---- |
| OS 標準 UI | WinUI、WPF、Win32、AppKit、SwiftUI | Native |
| OS 標準 UI を呼び出す共通基盤 | .NET MAUI | 画面に出るのは OS 標準 UI。別枠 |
| OS の部品や描画機能を使う共通基盤 | React Native | 別枠 |
| 独自描画 | Avalonia、Flutter、Qt、GPUI | Native に含めない |
| OS の WebView を使う | Tauri | Native に含めない |
| ブラウザーエンジンを同梱 | Electron | Native に含めない |

Avalonia と Flutter を外すのは、性能が劣るという意味ではありません。  
どちらも、OS ベンダーが自社 OS 向けに用意した UI を使わず、自前で描画することを設計方針にしているからです。  
Avalonia の公式文書は[独自の描画エンジンでコントロールを描く](https://docs.avaloniaui.net/docs/welcome)と説明しています。  
Flutter の公式 FAQ も[OS 組み込みのウィジェットは使わず、独自のエンジンで描画する](https://docs.flutter.dev/resources/faq)としています。

この定義には、注意点が2つあります。

- **WinUI は OS に内蔵された部品ではありません。** Windows App SDK の一部として、[OS とは別にリリース](https://learn.microsoft.com/ja-jp/windows/apps/windows-app-sdk/)されています。ここでの「OS 標準」は、OS に同梱されているかどうかや、描画の仕組みではなく、OS ベンダーが自社 OS 用の UI として提供しているかどうかで判断しています。
- **Linux は対象外とします。** GTK や Qt はありますが、Windows や macOS のように、1社の OS ベンダーが標準 UI を定める構図ではないためです。

## OS ベンダーの動き

### Microsoft：方針は明確、完了はまだ先

2026年3月20日、Windows 責任者の Pavan Davuluri 氏が[品質改善の計画](https://blogs.windows.com/windows-insider/2026/03/20/our-commitment-to-windows-quality/)を公開しました。  
操作の遅延を減らすため、Windows の中核となる画面を WinUI 3 へ移すと書かれています。

6月の Build 2026 では、WinUI 3 の名称から「3」を外すこと、新しい UI フレームワークを作る予定はないことを説明したと[報じられています](https://www.windowslatest.com/2026/06/04/microsoft-is-rewriting-windows-11-in-native-code-killing-the-web-app-slop-slowing-your-pc/)。  
フレームワークの乱立に疲れた開発者への約束と読めます。  
ただし、公式文書には今も「WinUI 3」の表記が残っています。この記事の「WinUI」と「WinUI 3」は同じものです。

進み具合は次のとおりです。

- **進んだもの：** 7月末の[公式の進捗報告](https://blogs.windows.com/windows-insider/2026/07/31/windows-quality-an-update-on-the-commitment-we-made-in-march/)は、ウィジェットと新しい「ファイル名を指定して実行」を WinUI 3 の適用先に挙げています。
- **終わっていないもの：** スタートメニューは、12月23日の[報道](https://www.windowslatest.com/2026/12/23/microsoft-confirms-winui-bugs-as-windows-11s-native-apps-can-eat-more-ram-when-you-resize-them-and-its-now-fixing-them/)の時点でも、一部に React Native を使っています。
- **不安材料：** 「100% ネイティブ」のアプリを作るチームを3月に立ち上げた Rudy Huyn 氏が、12月に[退社を公表](https://www.windowslatest.com/2026/12/17/microsoft-is-betting-on-winui-but-windows-11s-100-native-apps-team-is-losing-the-architect-who-built-it-just-nine-months-in/)しました。計画の中止は発表されていません。

さらに、Microsoft の社内も WinUI で統一されているわけではありません。  
12月に Insider 向けに公開された [Rust 版の Xbox PC アプリ](https://labs.xbox.com/xbox-pc-app/)は、WinUI ではなく、独自描画の GPUI を使っていると[報じられました](https://www.windowslatest.com/2026/12/16/even-microsofts-own-engineers-are-skipping-windows-11s-winui-as-its-rebuilt-xbox-app-uses-rust-and-gpui-instead-and-boots-in-under-two-seconds/)。

### Apple：Notion を旗印にしたが、Mac 版はまだ Electron

Apple は6月の WWDC 2026 で、Notion が UI を SwiftUI へ移行していると[紹介しました](https://developer.apple.com/videos/play/wwdc2026/102/)。  
理由として挙げたのは、性能と UI の一貫性です。

ただし、対象が Mac 版だとは明言されていません。  
Electron アプリの動向を追跡するサイトに、[Are we over Electron yet?](https://areweoverelectronyet.com/) があります。  
このサイトによると、10月に SwiftUI で作り直されたのは、iPhone と iPad のホームと検索の画面です。  
12月15日の Mac 版は、まだ Electron 製でした。  
「Notion が Mac で Electron を捨てた」と受け取るのは、現時点では正しくありません。

### 「Win32 に戻れ」は Microsoft の方針ではない

年末には「Win32 へ戻れ」という発言も話題になりました。  
発言したのは Microsoft の元ゼネラルマネージャーの David Sobeski 氏で、[2006年に退社](https://www.windowslatest.com/2026/12/30/go-back-to-win32-an-ex-microsoft-exec-says-c-really-killed-windows-app-development-and-in-the-age-of-ai-coding-agents-the-old-api-can-do-it-all/)しています。

あくまで元幹部個人の意見です。  
Microsoft が新規のデスクトップアプリに推奨しているのは [WinUI 3](https://learn.microsoft.com/ja-jp/windows/apps/winui/winui3/) で、C# でも開発できます。  
OS 標準 UI への回帰は、C++ や Win32 への回帰と同じ意味ではありません。

## アプリ市場の動き：Electron を離れた先はどこか

OS ベンダーの方針とは別に、アプリ開発者は実際にどう動いたのでしょうか。

先ほどの [Are we over Electron yet?](https://areweoverelectronyet.com/) は、197本のアプリを追跡しています。  
2027年1月1日の確認時点で、Electron から離れたのは29本（14.7%）、そのうち「Native になった」とされるのは17本です。

ただし、このサイトの「Native」は、Web エンジンを使わなければ独自描画も含むという広い定義です。  
そこで、サイトに載っている移行先をもとに、29本をこの記事の定義で分類し直しました。

| 移行先 | 本数 | 該当アプリ（移行先の技術） |
| :---- | ----: | :---- |
| OS 標準 UI | 4 | NTFSTool、Phiewer（SwiftUI + AppKit）、Resurf（Swift）、WandEnhancer（WPF） |
| 独自描画 | 12 | Unity Hub、Longbridge Pro、Ray（GPUI）、OpenNOW、Extraterm、Rats Search、Lolka（Qt）、OpenCode、CodeNomad（Rune）、OP Studio（wgpu）、YesPlayMusic（MyGo）、GG Life（Unity） |
| React Native | 1 | Xbox（2020年に移行した通常版） |
| Tauri | 8 | Plexamp、Lemonade、Jan など |
| その他 | 4 | WhatsApp、Microsoft Teams など |

OS 標準 UI へ移ったのは、離脱した29本のうち4本、追跡対象の197本全体では約2%でした。  
独自描画へ移った12本の方が多く、**「Electron をやめること」と「OS 標準 UI に戻ること」は別の動き**だと分かります。

対応 OS の数にも違いがありました。  
OS 標準 UI へ移った4本は、いずれもデスクトップでは1つの OS だけに対応するアプリです（macOS が3本、Windows が1本）。  
一方、独自描画へ移った12本のうち11本は、複数の OS に対応しています。

この表を読むときは、次の点に注意してください。

- 分類は私によるもので、サイト自身の集計ではありません。Resurf は「Swift」としか書かれていないため、OS 標準 UI と推定しました。
- 「その他」の WhatsApp は、Mac 版が Apple の Catalyst、Windows 版が WebView2 と、OS によって技術が異なります。
- 1つのサイトの、Electron アプリを中心とした追跡結果です。最初から OS 標準 UI で作られたアプリは数に入っていません。
- 29本には、2025年以前に移行したアプリも含まれます。

また、移行途中のアプリは29本に含まれず、別に7本あります。  
そのうち3本は、OS 標準 UI へ向かう動きです。

- **TimoDesk：** Mac 版を SwiftUI、Windows 版を WPF に移し、Linux 版は Electron のままです。
- **Loom：** Mac 版を [Apple のネイティブ技術で作り直しました](https://www.atlassian.com/blog/loom/all-new-loom-for-mac)。
- **Screen Studio：** Swift で書き直した Mac 版を、公開ベータとして配布しています。追跡サイトには「Swift」としか書かれていないため、OS 標準 UI への移行と推定しました。

残る4本のうち、Discord と Wappler は独自描画の GPUI へ移行中です。

Mac については、OS 標準 UI に前向きな見方もあります。  
長年の Mac 評論家である John Gruber 氏は7月、OS の作法に沿った Mac アプリが[復活している](https://daringfireball.net/linked/2026/07/04/from-the-archive-electron-decline-of-native-apps)と書きました。  
同時に、Electron などの非ネイティブの基盤は、後退していないものの、それ以上広がってもいないと述べています。

## なぜ今、この話題が出ているのか

ここは私の考察です。  
因果関係を直接示す資料は見つかっていません。

1. **メモリが高くなった。** 2026年1〜3月期の汎用 DRAM の契約価格は、前の四半期から[約93〜98%上昇](https://www.trendforce.com/presscenter/news/20260601-13070.html)しました。メモリを多く使うアプリへの風当たりは、強くなりやすい状況です。
2. **移植のコストが下がった。** Apple は WWDC で、AI コーディングツールによって Swift への移植が[かつてなく容易になった](https://developer.apple.com/videos/play/wwdc2026/102/)と説明しました。OS ごとに作り分ける負担は、OS 標準 UI の最大の弱点でした。

2つ目は、クロスプラットフォーム開発基盤にとって重い論点です。  
「一度書けばどこでも動く」ことの価値は、作り分けのコストが高いほど大きくなるからです。  
ただし、安くなるのが最初の移植だけなら話は変わります。  
複数のコードを保守し続ける負担まで減るのかは、まだ分かりません。

## Avalonia や Flutter を考えるための材料

今回の結果から言えることと、言えないことを分けておきます。

### 言えること

- OS ベンダー2社は、自社の標準 UI を使うよう、はっきり促しています。
- Electron から離れたアプリの移行先は、OS 標準 UI だけではありません。今回の集計では、独自描画の方が多数でした。「Web 技術は重い」という批判は、そのまま独自描画への批判にはなりません。
- OS 標準 UI なら必ず軽いとも限りません。WinUI では、特定の背景を使った画面でウィンドウのサイズを繰り返し変えると[メモリ使用量が大きく増える不具合](https://www.windowslatest.com/2026/12/23/microsoft-confirms-winui-bugs-as-windows-11s-native-apps-can-eat-more-ram-when-you-resize-them-and-its-now-fixing-them/)が、12月に報告されました。修正は12月22日に、開発用のソースコードへ取り込まれています。

### 言えないこと

- Avalonia や Flutter が支持されている、とは言えません。離脱した29本の現在の移行先に、この2つは見当たりませんでした。YesPlayMusic は11月に [Flutter へ移行](https://github.com/qier222/YesPlayMusic/releases/tag/v3.0.0)しましたが、12月には [MyGo へ移っています](https://github.com/qier222/YesPlayMusic/releases/tag/v3.2.0)。
- 逆に、この結果だけで Avalonia や Flutter が避けられている、とも言えません。Electron からの移行例だけを数えたもので、最初からこの2つで作られたアプリは見ていないからです。
- OS 標準 UI と独自描画のどちらが優れているか、も判断できません。同じ条件で比べた結果ではないからです。

### 分けて考えたい問い

是非を論じるなら、次の問いを分けて考える必要がありそうです。

- そのアプリに、OS と同じ見た目や操作感は必要か。それとも、どの OS でも同じ見た目であることの方が重要か。
- 日本語入力やスクリーンリーダーへの対応は、自分が使う環境で十分か。
- OS の新しいデザインや機能に、どれだけ早く追従する必要があるか。
- OS ごとに作り分けたコードを、長期間保守できるか。

## 「Native か、Web か」の二択では捉えられない

Native 回帰は、**OS ベンダーの方針としては本物、市場全体の流れとしては未確認**です。  
2026年に確かに見えたのは、Electron から離れるアプリの存在と、その行き先が一つではないという事実でした。

「Native か、Web か」という二択では、この動きを正しく捉えられません。  
OS 標準 UI と独自描画を分けて見ることが、クロスプラットフォーム開発基盤を評価する出発点になると、私は考えます。

## 関連記事

.NET で使える GUI の種類と、Avalonia の利用条件は、以下の記事で解説しています。

- [.NET 10 の画面有りアーキテクチャの解説とサンプルコード](/dotnet10-GUI-architecture-list/)
- [Avalonia UI のライセンス規定を解説します](/avaloniaui-license-guide/)
