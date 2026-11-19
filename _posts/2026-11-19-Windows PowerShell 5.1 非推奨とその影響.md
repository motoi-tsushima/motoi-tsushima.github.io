---
title: "Windows PowerShell 5.1 非推奨とその影響"
categories:
  - 文字エンコーディング
tags:
  - Character Encoding
  - Shift_JIS
  - UTF-8
  - UTF-16
  - BOM
---

## はじめに

2026年11月、Microsoft は [KB5137172](https://support.microsoft.com/ja-jp/servicing/os/windows/docs/2026/11/kb5137172-windows-powershell-5-1-deprecation) で **Windows PowerShell 5.1 の非推奨** を発表しました。将来の Windows から削除され、Windows Server 2025 と Windows 11 バージョン 26H2 が「既定で有効な PowerShell 5.1 を含む最後のバージョン」とされています。

既存のスクリプトはすぐには止まりません。ただ、日本語環境のユーザーにとって本当に影響が大きいのは「5.1 が消えること」よりも、**PowerShell 7 へ移行したときに文字エンコーディングの既定値が変わること**だと私は考えています。

この記事では、発表内容を整理したうえで、確定していること・不明確なこと・私の推測をはっきり分けて書きます。推測の部分には必ず「（推測）」と明記します。

## 発表内容の整理

KB5137172 の要点は、「今すぐ対応する必要はないが、移行の準備を始めてほしい」です。

- PowerShell 5.1 は非推奨となり、新機能は開発されません。
- Windows の一部として引き続きサポートされ、各 Windows のライフサイクルに沿ってセキュリティ更新も提供されます。
- 既存のスクリプトはそのまま動きます。
- 削除の時期は利用状況データにもとづいて決め、事前に案内するとされています。
- 移行先として PowerShell 7 が推奨されています。

### タイムライン（KB の記載どおり）

| 時期 | KB の記載 |
| --- | --- |
| 2026年 | 5.1 は非推奨。Windows Server 2025 と Windows 11 26H2 が、既定で有効な 5.1 を含む最後のバージョン |
| Windows の次のバージョン | 5.1 はオンデマンド機能（FOD）として提供。新しい Windows インストールでは既定で有効（原文：enabled by default on new Windows installs） |
| 将来のバージョン | 使用できない |

### 不明確な点

- **「既定で有効な最後の版」と「次版でも既定で有効」の関係。** 一見矛盾していますが、英語の原文も同じ書き方なので翻訳の誤りではありません。私は次のように解釈しています。26H2 と Server 2025 までは、5.1 は OS 本体の一部として常に有効です。次のバージョンからは削除や無効化ができる FOD になり、新規インストールのときだけ最初から有効になります。
- **アップグレードした環境での扱いは不明確です。** 原文は新規インストール（new Windows installs）にしか触れておらず、既存の環境をアップグレードしたときに 5.1 が有効のまま残るかは書かれていません。
- **「次のバージョン」が具体的にどれを指すかは不明確です。** Microsoft は製品名を示していません。
- **Windows Server への適用範囲も不明確です。** KB の適用先（英語版・日本語版とも）は Windows 11 Home / Pro（24H2・25H2・26H2）だけで、Windows Server はタイムライン中に Server 2025 の名前が出てくるだけです。
- **PowerShell 7 を Windows に標準搭載するとは書かれていません。** 現在も Server 2025 を新規インストールすると、入っているのは 5.1 だけです。

## 関連する OS のサポート期間

5.1 は「Windows の一部」としてサポートされるので、実際にいつまで使えるかは各 OS のサポート期間で決まります。2026年11月19日時点の状況です（日付は米国太平洋時間）。

### Windows Server（LTSC）

| バージョン | 提供開始 | メインストリーム終了 | 延長サポート終了 |
| --- | --- | --- | --- |
| Windows Server 2025 | 2024-11-01 | 2029-11-13 | 2034-11-14 |
| Windows Server 2022 | 2021-08-18 | 2026-10-13（終了済み） | 2031-10-14 |
| Windows Server 2019 | 2018-11-13 | 2024-01-09（終了済み） | 2029-01-09 |
| Windows Server 2016 | 2016-10 | 2022-01-11（終了済み） | 2027-01-12 |

出典：[Windows Server release information](https://learn.microsoft.com/en-us/windows/release-health/windows-server-release-info)。Annual Channel の 23H2 は 2026年5月12日に更新が終了しており、後継は出ていません。

次の Windows Server（LTSC）は、名称もリリース日も**未発表です**。Insider プレビューの配布は続いていて、プレビュー版の有効期限は 2027年まで延長されました。過去の LTSC は約2〜3年ごと（2016年10月 → 2018年11月 → 2021年8月 → 2024年11月）に出ているので、**（推測）2027年後半のリリースが有力**です。

### Windows 11

| バージョン | リリース | Home / Pro の更新終了 | Enterprise / Education の更新終了 |
| --- | --- | --- | --- |
| 26H2 | 2026-09-29（10月21日に全面提供） | 2028-10-10 | 2029-10-09 |
| 25H2 | 2025-09-30 | 2027-10-12 | 2028-10-10 |
| Enterprise LTSC 2024 | 2024 | ― | 2029-10-09（IoT LTSC 2024 は 2034-10-10） |

次の Windows 11 も Microsoft は正式に発表していません。報道では、Windows 12 ではなく「Windows 11 27H2」が 2027年秋に、enablement package ではなくフル OS アップグレードとして出るとされています。最新プレビューのグループポリシー定義には「Windows 11, version 27H2 or later」という文字列も見つかっています。

## PowerShell 5.1 はいつまで使えるか（推測）

私の推測では、**新しい OS から 5.1 が消えるのは 2028〜2030年ごろ**、**既存の OS でサポート付きで動くのは少なくとも 2034年11月まで**です。この2つは別の話なので、分けて考える必要があります。

| フェーズ | 対象となりそうな OS | 時期 |
| --- | --- | --- |
| 非推奨（既定で有効な最後の版） | Windows 11 26H2、Windows Server 2025 | 2026年（確定） |
| FOD での提供 | Windows 11 27H2、次期 Windows Server | （推測）2027〜2028年 |
| 新しい OS で使用不可 | FOD 版の次のバージョン | （推測）早ければ 2028〜2030年ごろ |
| サポート付きで動く最後の日 | Server 2025 の延長サポート終了 | 2034年11月14日。次期 Server に FOD で載れば（推測）2037〜38年ごろ |

先例として、PowerShell 2.0 は 2017年に非推奨となり、2025年8〜9月に Windows 11 24H2 / Server 2025 から削除されました。非推奨から削除まで約8年です。今回は最初から削除方針と FOD という中間段階が示されているので、より速く進む可能性があります。ただし Microsoft は利用状況を見て判断するとしているので、「2028年ごろ」は最短のシナリオです。

### OS より先に、周辺のモジュールが 5.1 を切り始めています

OS から消えるより前に、「5.1 では最新版のモジュールが使えない」状況が先に来ます。Microsoft は 2026年9月16日、Microsoft Graph PowerShell SDK の 5.1 対応について12か月の引退期間を始めました。SDK v3 は PowerShell 7 向けで、引退期間が終わる 2027年秋ごろから、こうした状況が増えていくと私は考えています。

## .NET Framework 4.8 系はどうなるか（推測）

私は、**PowerShell 5.1 と一緒に .NET Framework 4.8 系が非推奨・削除される可能性は低い**と考えています。ただし、.NET Framework の将来について Microsoft からの新しい発表はなく、**時期は不明確です**。

補足：Windows 11 と Server 2025 に入っているのは 4.8.1 です。PowerShell 5.1 は 4.x 系の CLR で動くので、この記事では「4.8 系（4.8 / 4.8.1）」とまとめて書いています。

### 公式の立場（現時点）

- [.NET Framework サポート ポリシー](https://dotnet.microsoft.com/ja-jp/platform/support/policy/dotnet-framework)では、4.8.1 は最新版で、今後の Windows にも引き続き同梱されるとされています。
- 4.5.2 以降は Windows のコンポーネント扱いで、インストール先の Windows と同じライフサイクルに従います。

### 4.8 系を残す理由

PowerShell 5.1 以外にも、4.8 系に依存するものが大量にあります。

- Microsoft 製品（公式ドキュメントで確認済み）：
  - Exchange Server SE は .NET Framework 4.8.1（推奨）または 4.8 が必要です（[Exchange Server supportability matrix](https://learn.microsoft.com/en-us/exchange/plan-and-deploy/supportability-matrix)）。
  - SharePoint Server Subscription Edition は、前提ソフトウェアに .NET Framework 4.8 を含みます（[Software requirements for SharePoint Server Subscription Edition](https://learn.microsoft.com/SharePoint/install/software-requirements-for-sharepoint-servers-for-sharepoint-server-subscription-edition)）。
- Microsoft 製品（未確認）：Visual Studio の IDE 本体、Office の VSTO アドイン、Server Manager などの管理ツールも .NET Framework に依存していると私は理解していますが、公式の裏付けは未確認です。
- 企業の既存資産：ASP.NET Web Forms、WCF、WinForms / WPF の業務アプリ

### 先例：.NET Framework 3.5 の段階的な撤退

3.5 は 2007年にリリースされ、長く「既定で無効の FOD」として残っていました。Windows 11 26H1 以降の新しいプラットフォームではオプションコンポーネントから外れ、スタンドアロンインストーラーでの提供になりました。サポート終了は 2029年1月9日の予定で、リリースから約22年かかっています。

4.8 系も「既定で有効 → FOD → スタンドアロン → サポート終了」と同じ道筋をたどるとしても、始まるのは PowerShell 5.1 の削除より後でしょう。**（推測）非推奨化は早くても 2030年前後、OS から外れるのは 2030年代後半以降**と見ています。

## 本当の影響：文字エンコーディングの既定値が変わる

日本語環境で一番影響が大きいのは、**PowerShell 7 に移行したとたんに、読み書きの既定が「BOM なし UTF-8」に変わること**です。PowerShell 7 は Windows に標準搭載されていないので、この変化は一斉には起きません。**各自が移行した日に、その環境だけで起きます。**

### PowerShell 5.1 の既定は、そもそもバラバラです

「5.1 は UTF-16LE で出力する」とよく言われますが、正確には一部のコマンドの話です。

| 書き出す方法 | PowerShell 5.1 の既定 | PowerShell 7 の既定 | 根拠 |
| --- | --- | --- | --- |
| `>` リダイレクト | UTF-16LE（BOM あり） | UTF-8（BOM なし） | 過去記事1・2 |
| `Out-File` | UTF-16LE（BOM あり） | UTF-8（BOM なし） | 過去記事1 |
| `Set-Content` | Shift\_JIS（CP932） | UTF-8（BOM なし） | 過去記事1・2 |
| `Add-Content`（新規ファイル） | Shift\_JIS（CP932） | UTF-8（BOM なし） | 本記事 |
| `Export-Csv` | ASCII。日本語は `?` に置き換わり、データが失われる | UTF-8（BOM なし） | 本記事 |
| `Export-Clixml` | UTF-16LE（BOM あり） | UTF-8（BOM なし） | 本記事 |
| `New-ModuleManifest` | UTF-16LE（BOM あり） | UTF-8（BOM なし） | 本記事 |
| `Set-Content` / `Out-File` に `-Encoding UTF8` を指定 | UTF-8（BOM あり） | UTF-8（BOM なし） | 本記事 |
| `-Encoding utf8BOM` を指定 | ― | UTF-8（BOM あり） | 過去記事2 |
| BOM のないファイルの読み込み | Shift\_JIS（CP932）として解釈 | UTF-8 として解釈 | 過去記事1 |

過去記事1は「[Windowsコンソールの文字エンコーディング対応状況を検証する](https://snow-stack.net/%E6%96%87%E5%AD%97%E3%82%A8%E3%83%B3%E3%82%B3%E3%83%BC%E3%83%87%E3%82%A3%E3%83%B3%E3%82%B0/2026/02/16/windows-console-encoding-report.html)」、過去記事2は「[Windows 11 環境でのテキストファイル新規作成時のデフォルトエンコーディング検証の総まとめ](https://snow-stack.net/%E6%96%87%E5%AD%97%E3%82%A8%E3%83%B3%E3%82%B3%E3%83%BC%E3%83%87%E3%82%A3%E3%83%B3%E3%82%B0/2026/02/18/windows11-encoding-blog.html)」で、どちらも Windows 11 25H2、Windows PowerShell 5.1、PowerShell 7.5.4 での検証です。「本記事」の行は Windows PowerShell 5.1 と PowerShell 7.7 で検証し、出力ファイルをバイト単位で確認しました。

### UTF-16LE の資産への影響は小さい（推測）

- UTF-16LE のファイルには BOM があるので、PowerShell 7 でも正しく読めます。
- 困るのは、出力が UTF-16LE であることを前提にしている下流の処理です。たとえば、別のツールが UTF-16 固定で読んでいる、出力ファイルのハッシュやサイズを比較している、といった場合です。
- **既存の UTF-16LE のファイルに PowerShell 7 から `>>` で追記すると、1つのファイルの中で UTF-16LE と UTF-8 が混ざります。** 私の環境（PowerShell 5.1 と 7.7）で確認しました（下の検証結果）。
- 良い面もあります。新しい出力は UTF-8 になるので、git diff や grep 系のツールで普通に扱えます。

#### 検証結果：UTF-16LE のファイルへの追記

PowerShell 5.1 で `>` を使って UTF-16LE のファイルを作り、PowerShell 7.7 から `>>` で追記しました。

```powershell
# PowerShell 5.1
echo "日本語です。" > wps.txt

# PowerShell 7.7
echo "PS7から追記します。" >> wps.txt
Get-Content wps.txt
# 日本語です。
# 卐讁苣봿ꨨ鞁臣馁胣ං�
```

追記されたのは UTF-8 のバイト列です。ファイル全体は先頭の BOM で UTF-16LE として読まれるので、UTF-8 のバイトが2バイトずつ UTF-16 の文字として解釈され、意味のない漢字の列になります。バイト数が奇数だと、末尾に `�` が残ります。逆にファイル全体を UTF-8 として読むと、今度は先頭の行が壊れます。どちらのエンコーディングで読んでも、ファイル全体を正しく読むことはできません。

さらに厄介なのは、追記した後も先頭の BOM がそのまま残ることです。先頭を見て判定するツールは、このファイルを「UTF-16LE（BOM あり）」と判定します。つまり、**先頭を見るだけのエンコーディング判定では、混在したファイルを見つけられません。**

#### 検証結果：`Add-Content` は追記先に合わせるが、BOM がないと合わせられない

`>>` と違って、`Add-Content` は既存ファイルの BOM を見て、同じエンコーディングで追記しました。ただし BOM のない CP932 のファイルでは、PowerShell 7 が UTF-8 で追記して混在が起きます。

| 追記先のファイル | PowerShell 5.1 の `Add-Content` | PowerShell 7.7 の `Add-Content` |
| --- | --- | --- |
| UTF-16LE（BOM あり） | UTF-16LE で追記（正常） | UTF-16LE で追記（正常） |
| UTF-8（BOM あり） | UTF-8 で追記（正常） | UTF-8 で追記（正常） |
| CP932（BOM なし） | CP932 で追記（正常） | **UTF-8 で追記され、混在する** |

BOM がないファイルは、そのバージョンの既定（5.1 は CP932、7 は UTF-8）だとみなされるためです。5.1 の `Set-Content` や `Add-Content` で作ったログは、まさにこの「BOM のない CP932」です。そのログに PowerShell 7 で追記を続けるスクリプトは、移行した日から混在ファイルを作り続けます。

### BOM なし UTF-8 の弊害は、日本語環境で大きい（推測）

ASCII だけのテキストは、UTF-8 でも CP932 でもバイト列がまったく同じです。そのため英語圏ではほとんど問題が起きず、**日本語のようなマルチバイト環境に影響が集中します**。Microsoft が利用状況のデータで判断すると、この偏りは数字に表れにくいはずです。

| 場面 | 何が起きるか | 影響度（推測） |
| --- | --- | --- |
| PowerShell 7 で既存の CP932 ファイルを読む | UTF-8 として読まれ、エラーが出ずに文字化けします。そのまま保存し直すと元のデータが失われます | 高 |
| Excel で CSV を開く | BOM のない UTF-8 の CSV をダブルクリックで開くと、CP932 として解釈されて文字化けします。化けた文字が引用符を巻き込むため、セルが結合したり列がずれたりして、表の構造も壊れます（Excel 2024 で検証済み） | 高 |
| 基幹システムや古い業務アプリとの CSV 連携 | Shift\_JIS 固定で取り込む連携先が壊れます | 高 |
| PowerShell 7 や VS Code で保存した .ps1 を 5.1 で実行 | 日本語の文字列が化ける、または構文エラーになります。5.1 が残る 2034年まで続く問題です | 高（長期） |
| PowerShell 7 で .bat / .cmd を生成 | cmd.exe はコンソールのコードページ（932）で読むので、日本語のパスが壊れます | 中 |
| メモ帳など最近の Windows 標準アプリ | BOM のない UTF-8 も正しく判定します | 低 |

影響を受けるファイルの数など、定量的な規模は公開データがないため**不明確です**。定性的には、日本語を含むファイルを読み書きするスクリプトの多くで、少なくとも見直しが必要になると私は見ています。ASCII だけを扱う管理系のスクリプトは、ほぼ影響を受けません。

## 今からできる対策

急ぐ必要はありませんが、移行前にやっておくと楽になることを、優先度の高い順に並べます。

1. **5.1 を使っている箇所を洗い出す。** `powershell.exe` を呼ぶスクリプト、スケジュールされたタスク、インストーラー、管理エージェントが対象です。スクリプトの中では `$PSVersionTable.PSEdition` が `Desktop` なら 5.1、`Core` なら 7 以降です。
2. **既存のテキスト資産のエンコーディングを棚卸しする。** 特に「BOM のない CP932」と「UTF-16LE」のファイルがどこにあるかを把握します。
3. **5.1 と 7 の両方で動かす .ps1 / .psm1 / .psd1 は、BOM ありの UTF-8 で保存する。** どちらでも正しく読めるので、両方が混在する期間の事故を防げます。
4. **PowerShell 7 では `-Encoding` を毎回明示する。** 既定値に頬らないようにします。
   - CP932 のファイル：`-Encoding 932`（7.1 以降）、または `-Encoding Ansi`（7.4 以降）
   - Excel に渡す CSV：`-Encoding utf8BOM`
5. **周辺モジュールの 5.1 対応状況を確認する。** Graph PowerShell SDK のように、OS より先に 5.1 を切るモジュールが出てきています。

## まとめ

- 確定：PowerShell 5.1 は 2026年に非推奨となり、Windows Server 2025 と Windows 11 26H2 が既定で有効な最後の版です。既存のスクリプトは動き続け、Server 2025 では 2034年11月までサポートされます。
- 不明確：次バージョンへアップグレードした環境での扱い、削除の具体的な時期、.NET Framework 4.8 系の将来。
- 推測：新しい OS から消えるのは 2028〜2030年ごろで、.NET Framework 4.8 系はそれよりずっと後まで残ります。
- 日本語環境の実害：5.1 が消えることより、PowerShell 7 への移行で既定が BOM なし UTF-8 に変わることのほうが大きいと私は見ています。移行前にテキスト資産のエンコーディングを棚卸ししておきましょう。

## 参考リンク

- [KB5137172: Windows PowerShell 5.1 の非推奨](https://support.microsoft.com/ja-jp/servicing/os/windows/docs/2026/11/kb5137172-windows-powershell-5-1-deprecation)
- [Windows PowerShell 5.1 Deprecation](https://support.microsoft.com/en-us/servicing/os/windows/docs/2026/11/kb5137172-windows-powershell-5-1-deprecation)
- [Windows Server release information](https://learn.microsoft.com/en-us/windows/release-health/windows-server-release-info)
- [.NET Framework サポート ポリシー](https://dotnet.microsoft.com/ja-jp/platform/support/policy/dotnet-framework)
- [PowerShell 2.0 removal from Windows（KB5065506）](https://support.microsoft.com/pt-BR/servicing/os/windows/docs/2025/08/powershell-2-0-removal-from-windows)
- [Microsoft Graph PowerShell SDK の Windows PowerShell 5.1 サポート引退（Microsoft 365 Developer Blog）](https://devblogs.microsoft.com/microsoft365dev/?p=26124)
- [.NET Framework 3.5 が次期 OS から削除（窓の杜）](https://forest.watch.impress.co.jp/docs/news/2084427.html)
- [Windows 11 26H2 の全面提供（Pureinfotech）](https://pureinfotech.com/windows-11-26h2-release-all-pcs/)
- [Windows 11 27H2 に関する報道（Windows Latest）](https://www.windowslatest.com/2026/11/17/windows-11-27h2-is-already-in-windows-own-files-and-its-shaping-up-to-be-the-first-full-upgrade-since-24h2-not-a-tiny-switch-like-26h2/)
