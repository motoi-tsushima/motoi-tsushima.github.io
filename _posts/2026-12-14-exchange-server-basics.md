---
title: "Exchange Server の基礎知識 ― 製品の種類、Exchange Online、ハイブリッド構成"
date: 2026-12-14
last_modified_at: 2026-12-14
categories:
  - セキュリティ
tags:
  - Exchange Server
  - Exchange Online
  - Microsoft 365
  - ハイブリッド構成
toc: true
toc_label: "目次"
toc_sticky: true
excerpt: "Microsoft のメールサーバー製品 Exchange Server について、製品の種類とサポート状況、クラウド版の Exchange Online との違い、両者を併用するハイブリッド構成の仕組みを、Exchange になじみの無い方向けに解説します。"
---

この記事は、注意喚起記事「[Exchange Server の OWA に未修正の脆弱性 CVE-2026-145693]({% post_url 2026-12-14-exchange-owa-cve-2026-145693 %})」の補足として、Exchange Server になじみの無い方向けに基本を解説するものです。情報は 2026年12月14日時点のものです。
{: .notice--info}

Exchange Server の脆弱性のニュースを読むと、「SE」「2019」「Exchange Online」「ハイブリッド」といった言葉が次々に出てきます。  
しかし、これらの違いを知らないと、自分の組織が影響を受けるのかどうか判断できません。

この記事では、Exchange Server の製品の種類とサポート状況、クラウド版の Exchange Online との違い、両者を併用するハイブリッド構成の仕組みを解説します。  
Exchange の構築手順や運用方法は、この記事では扱いません。

## Exchange Server とは

Exchange Server は、Microsoft の**メール・予定表・連絡先を扱うサーバー製品**です。  
企業が自社のサーバールームやデータセンターに設置して運用する、いわゆる「オンプレミス」型の製品です。  
大企業や官公庁で長く使われてきました。

### 利用者からのアクセス方法

利用者は、主に次の3つの方法で Exchange のメールボックスにアクセスします。

| アクセス方法 | 内容 |
| :---- | :---- |
| Outlook（デスクトップアプリ） | PC にインストールするメールソフト |
| **OWA（Outlook on the web）** | ブラウザでメールを読み書きする Web 画面。Exchange Server 自体が提供する Web アプリ |
| モバイル（ActiveSync など） | スマートフォンのメールアプリから同期 |

この中で紛らわしいのが OWA です。  
OWA は「Outlook Web Access」の略で、現在は「Outlook on the web」とも呼ばれます。  
名前に「Outlook」と付きますが、PC にインストールする Outlook アプリとは別物です。  
**Exchange Server の中で動いている Web アプリ**なのです。

### サーバーの役割（ロール）

Exchange 2016 以降は、サーバーの役割（ロール）が2種類に整理されています。

| 役割 | 内容 |
| :---- | :---- |
| **メールボックス サーバー** | メールの保存、配送、OWA などのクライアント向けサービスをまとめて担う、中心となるサーバー |
| **エッジ トランスポート サーバー** | 社外との境界（DMZ）に置く、メール中継専用のサーバー。メールボックスや OWA は持たない |

OWA を持っているのは、メールボックス サーバーの方です。  
OWA の脆弱性が問題になるときは、メールボックス サーバーが対象になると考えてください。

## オンプレミス版 Exchange Server の仕組み

Exchange Server SE や Exchange 2016／2019 以前は、どれも **Windows Server 上で動作するオンプレミス用のソフトウェア**です。  
自社（または自社が借りた環境）のサーバーにインストールし、運用や更新も自社で行います。

| 項目 | 内容 |
| :---- | :---- |
| 動作する OS | Exchange SE は Windows Server 2019／2022／2025 に対応。GUI を持たない最小構成の Server Core でのインストールが推奨されている。Linux やコンテナでは動作しない |
| 前提となる環境 | Active Directory（Windows のドメイン環境）が必須。OWA は Windows の Web サーバー機能（IIS：Internet Information Services）の上で動作する |
| 設置場所 | 自社のサーバールームが一般的。Azure や AWS の仮想マシンに自分でインストールする形態もあるが、その場合も運用と更新の責任は自社にあり、SaaS ではない |
| 更新 | 累積更新プログラム（CU）やセキュリティ更新（SU）を、管理者が自分で適用する |

この表で押さえて欲しいのは、最後の「更新」の行です。  
オンプレミス版では、修正プログラムが公開されても、管理者が適用しない限りサーバーは脆弱なままです。  
クラウドの仮想マシンに置いていても、この点は変わりません。

## 製品の種類とサポート状況

Exchange Server には、いくつもの世代があります。  
2026年12月時点の状況を表にまとめます。

| 製品 | 提供形態 | リリース | サポート状況（2026年12月時点） |
| :---- | :---- | :---- | :---- |
| Exchange 2010 以前 | オンプレミス | 2009年以前 | サポート終了（Exchange 2010 は2020年10月） |
| Exchange 2013 | オンプレミス | 2012年 | サポート終了（2023年4月） |
| Exchange 2016 | オンプレミス | 2015年 | サポート終了（2025年10月）。延長セキュリティ更新（ESU）も2026年10月で終了 |
| Exchange 2019 | オンプレミス | 2018年 | 同上 |
| **Exchange Server SE** | オンプレミス | 2025年7月 | **現行の唯一のサポート対象製品** |
| **Exchange Online** | クラウド（SaaS） | ― | Microsoft が運用 |

表の通り、オンプレミス版でサポートが続いているのは Exchange Server SE だけです。  
それ以外のオンプレミス版は、全てサポートが終わっています。

### Exchange Server SE（Subscription Edition）

Exchange Server SE は、2025年7月1日に提供が始まった、オンプレミス版 Exchange の現行製品です。

**名前に「Subscription（サブスクリプション）」と付きますが、クラウドサービスではありません。**  
ソフトウェアとしては Exchange 2019 と同じく、自社のサーバーにインストールして使う製品です。  
変わったのは、ライセンスとサポートの考え方です。

- **ライセンス**：Exchange 2016／2019 までは、一度購入すれば使い続けられる「買い切り型」だった。Exchange SE は、サブスクリプションライセンス、または有効なソフトウェア アシュアランス（Software Assurance）付きのライセンスが必要な「継続課金型」になった
- **サポート期間**：「モダン ライフサイクル ポリシー」が適用され、製品を最新の状態に保っている限り、サポートに決まった終了日が無い

中身は Exchange 2019 の延長線上にあります。  
Exchange SE の最初の版（RTM）は、コードとしては Exchange 2019 CU15 と同等です。  
違いは、ライセンス条項、製品名、ビルド番号などに限られます。  
そのため、Exchange 2019 CU14／CU15 からは、累積更新プログラムを適用するのと同じ要領で、直接アップグレードできます。

2026年12月10日には、Exchange SE として初めての累積更新プログラム（CU1）が公開されました。

### Exchange Server 2016／2019

Exchange 2016 と 2019 は、2025年10月14日にサポートが終了しました。  
その後、移行が間に合わない組織向けに、有償の延長セキュリティ更新（ESU）が2期にわたって提供されました。  
しかし、2026年10月に最後の更新が公開され、このプログラムも終了しました。

今後、Exchange 2016／2019 向けの更新プログラムは一切提供されません。  
Microsoft の脆弱性情報でも、Exchange 2016／2019 は対象として扱われなくなっています。  
**新しい脆弱性が見つかっても、修正されないまま残り続けるのです。**

### Exchange Online

Exchange Online は、**Microsoft がクラウドで運用している Exchange** です。  
Microsoft 365（旧 Office 365）の多くのプランに含まれており、Exchange Online 単体のプランもあります。

- サーバー、OS、Exchange 自体の運用と更新は、全て Microsoft が行う。利用者側で CU や SU を適用する作業そのものが無い
- ブラウザでメールを使う画面も「Outlook on the web」と呼ばれるが、Microsoft がクラウドで運用・更新しているもので、オンプレミス版の OWA とは別に管理されている

オンプレミス版と Exchange Online の違いを、表で比べます。

| 比較項目 | オンプレミス版（Exchange SE など） | Exchange Online |
| :---- | :---- | :---- |
| 提供形態 | ソフトウェア（自社でインストール） | クラウドサービス（SaaS） |
| サーバーの運用 | 自社 | Microsoft |
| 更新の適用 | 自社の管理者が行う | Microsoft が行う |
| ライセンス | サーバーライセンスと利用者ライセンス（SE は継続課金型） | 利用者ごとの月額・年額 |

どちらも継続課金型ですが、違いは「誰がサーバーを運用し、誰が更新を適用するか」にあります。  
Exchange Online では、脆弱性の修正も Microsoft が行うので、利用者が更新の作業に追われることはありません。  
その代わり、メールのデータを自社の外に置くことになります。  
オンプレミス版を使い続ける組織があるのは、この点を受け入れられない事情があるからです。

## ハイブリッド構成

### ハイブリッド構成は、社内とクラウドで1つのメール環境を作る

ハイブリッド構成とは、**オンプレミスの Exchange と Exchange Online を連携させ、1つの組織のメール環境として併用する構成**です。

利用者から見ると、自分のメールボックスが社内にあってもクラウドにあっても、同じメールアドレスのドメイン（例：@example.co.jp）を使えます。  
社内とクラウドの利用者同士で、互いにメールや予定表をやり取りすることもできます。

構成を図にすると、次のようになります。

```
【社内（オンプレミス）】
  Active Directory ─────（ユーザー情報を同期）────→ Microsoft Entra ID
        │                                              （クラウド側）
  Exchange SE サーバー
   ・一部のメールボックス
   ・OWA などを公開
        │
        │  メールの配送・予定表の空き時間の共有・
        │  メールボックスの移動（暗号化された接続）
        ↓
【クラウド（Microsoft 365）】
  Exchange Online
   ・残りのメールボックス
```

社内とクラウドの間は、2本の線でつながっています。  
1本はユーザー情報の同期で、もう1本はメールやメールボックスのやり取りです。

### 主な構成要素

| 要素 | 役割 |
| :---- | :---- |
| **ディレクトリ同期（Microsoft Entra Connect）** | 社内の Active Directory のユーザー情報を、クラウド側の Microsoft Entra ID（旧 Azure AD）へ同期する。ユーザー情報の「正本」は社内側に残る |
| **ハイブリッド構成ウィザード（HCW：Hybrid Configuration Wizard）** | オンプレミスとクラウドの連携設定（メール配送用のコネクタ、相互の認証など）を自動で行う、Microsoft 提供のツール |
| **メール配送の連携** | 社内とクラウドの間で、暗号化した接続を使ってメールを転送する。インターネットから見たメールの受け口（MX レコード）は、社内とクラウドのどちらにも向けられる |
| **予定表の空き時間の共有** | 社内の利用者とクラウドの利用者が、互いの予定の空き状況を参照できる |
| **メールボックスの移動** | 利用者単位で、社内からクラウドへ（逆方向も可能）、利用を止めずに段階的にメールボックスを移せる |
| **OWA のリダイレクト** | クラウドへ移った利用者が社内の OWA にアクセスすると、Exchange Online の Outlook on the web へ案内される |

この表で注目して欲しいのは、1行目の「ユーザー情報の正本は社内側に残る」という点です。  
これが、次の節で説明する「Exchange サーバーを社内に残し続ける理由」につながります。

### なぜハイブリッド構成を使うのか

ハイブリッド構成を使う理由は、主に3つあります。

1. **段階的に移行するため**：数千〜数万人分のメールボックスを一度に移すのは現実的ではないため、部門単位などで少しずつクラウドへ移す。最も一般的な理由。
2. **一部をあえて社内に残すため**：法規制や社内規程の都合で、特定の部門のメールボックスだけをオンプレミスに置き続けるケース。
3. **移行後も管理用に残すため**：ユーザー情報の正本が社内の Active Directory にある場合、メールアドレスなど Exchange 関連の情報は社内側で編集する必要がある。そのため、メールボックスを全てクラウドへ移した後も、管理用に Exchange サーバーを1台残している組織が多い。複合機や業務システムからのメール送信を中継する役割（SMTP リレー）で残す例もある。

3 の「管理のためだけ」に残している場合は、別の方法があります。  
Exchange 2019 CU12 以降では、サーバーを動かさずに管理ツール（Exchange Management Tools）だけで受信者を管理する方法が用意されています。  
条件を満たせば、最後の Exchange サーバーを停止できる場合があります。

ただし、SMTP リレーなど、管理以外の役割も担わせている場合は、その役割の移し先を先に用意しなければなりません。  
条件は Microsoft のドキュメントで確認することをお勧めします。

### ハイブリッド構成でも、社内の Exchange サーバーは守られない

ハイブリッド構成で社内に残っている Exchange サーバーは、**オンプレミス製品そのもの**です。  
クラウドを使っているからといって、社内側のサーバーが安全になるわけではありません。

| 社内に残っている状態 | リスク |
| :---- | :---- |
| メールボックスが残っていて、OWA を利用している | オンプレミス版の脆弱性の影響をそのまま受ける |
| メールボックスは全てクラウドへ移動済み | 攻撃の入り口は減るが、連携のためにサーバーがインターネットに公開されていることが多く、攻撃対象であることに変わりは無い |
| 管理用・中継用の古いバージョン（2016／2019 など）が残っている | 見落とされやすく、最も危険。更新が止まったまま、インターネットに接続されていることがある |

表の下の行ほど、危険度が高くなります。  
「メールボックスはもう無い」サーバーは、利用者がいないため、更新が後回しにされがちだからです。

**「もう使っていないから大丈夫」と放置された Exchange サーバーは、攻撃者にとって格好の標的です。**  
社内に残っている Exchange サーバーの台数、バージョン、公開範囲を把握しておくことが重要です。

## CVE-2026-145693 との関係

2026年12月に公表された OWA の脆弱性 CVE-2026-145693 について、製品ごとの影響を整理すると次のようになります。

| 区分 | 製品 | 説明 |
| :---- | :---- | :---- |
| 影響あり（修正予定） | Exchange Server SE（全ての更新レベル） | Microsoft が公式に対象としている製品。実際に対象となるのは、OWA を提供するメールボックス サーバー。修正プログラムは未提供で、緩和策で対応する |
| 影響あり（修正なし） | Exchange 2016／2019 | Microsoft は「恒久的に脆弱」とみなすよう案内。修正は提供されない |
| 危険な状態 | Exchange 2013 以前 | 今回の公表では言及されていないが、長年サポート外で多数の脆弱性が未修正のまま |
| 影響なし | Exchange Online | Microsoft が対象外と明言 |
| 影響なし | Outlook デスクトップアプリ、モバイルのメールアプリ | 脆弱性はサーバー側の OWA にあり、これらのアプリは対象製品ではない。ただし、同じメールボックスを OWA で開けば攻撃は成立しうる |
| 構成による | ハイブリッド構成 | 社内に残っている Exchange サーバーが対象。上記の「ハイブリッド構成でも、社内の Exchange サーバーは守られない」を参照 |

整理すると、影響を受けるかどうかは「社内に Exchange サーバーがあるか」で決まります。  
Exchange Online だけを使っている組織は影響を受けません。  
社内に1台でも Exchange サーバーが残っている組織は、そのバージョンと OWA の公開状況を確認する必要があります。

脆弱性の詳しい内容と対策は、以下の記事で解説しています。

[Exchange Server の OWA に未修正の脆弱性 CVE-2026-145693 ― 悪用を確認、緩和策が効いているか今すぐ確認を]({% post_url 2026-12-14-exchange-owa-cve-2026-145693 %})

## 用語集

この記事と注意喚起記事に出てくる用語を、まとめておきます。

| 用語 | 意味 |
| :---- | :---- |
| オンプレミス | 自社で用意したサーバーにソフトウェアをインストールして運用する形態 |
| SaaS（Software as a Service） | ソフトウェアをインターネット経由のサービスとして利用する形態。運用は提供者が行う |
| OWA | Outlook Web Access／Outlook on the web。Exchange Server が提供する Web メール画面 |
| CU（累積更新プログラム） | 機能追加と不具合修正をまとめた大型の更新 |
| SU（セキュリティ更新プログラム） | 脆弱性を修正する更新。毎月の更新日（米国時間の第2火曜日、Patch Tuesday）に合わせて公開されることが多い |
| ESU（延長セキュリティ更新） | サポート終了後に、有償で一定期間セキュリティ更新を受け取れる制度 |
| モダン ライフサイクル ポリシー | 製品を最新に保つことを条件に、決まった終了日を設けずにサポートを続ける Microsoft の方針 |
| EEMS | Exchange Emergency Mitigation Service。Exchange に組み込まれた、緊急の緩和策を自動で適用する仕組み |
| ハイブリッド構成 | オンプレミスの Exchange と Exchange Online を連携させて併用する構成 |
| Microsoft Entra ID | Microsoft のクラウドの ID 管理サービス。旧称は Azure Active Directory（Azure AD） |

## 最後に

以上、Exchange Server の製品の種類、Exchange Online、ハイブリッド構成の解説でした。  
Exchange の脆弱性のニュースを読むときは、「どの製品の話なのか」「自分の組織の社内にサーバーが残っているか」の2点を確認すると、影響の有無を判断しやすくなります。  
この記事を、注意喚起記事を読むときの手引きとして、ご利用ください。

## 参考リンク

公式情報は更新されることがあるので、最新の状況は公式サイトで確認することをお勧めします。

- [Exchange Server Subscription Edition (SE) is now available（Exchange Team Blog）](https://techcommunity.microsoft.com/blog/exchange/exchange-server-subscription-edition-se-is-now-available/4424924)
- [Support for Exchange Server 2016 and Exchange Server 2019 Ends（Exchange Team Blog）](https://techcommunity.microsoft.com/blog/exchange/support-for-exchange-server-2016-and-exchange-server-2019-ends/4461192)
- [Announcing Period 2 Exchange 2016/2019 Extended Security Update (ESU) program（Exchange Team Blog）](https://techcommunity.microsoft.com/blog/exchange/announcing-period-2-exchange-20162019-extended-security-update-esu-program/4511603)
- [Exchange Server supportability matrix（Microsoft Learn）](https://learn.microsoft.com/exchange/plan-and-deploy/supportability-matrix)
- [What's new in Exchange Server SE（Microsoft Learn）](https://learn.microsoft.com/exchange/new-features)
- [Released: Exchange Subscription Edition (SE) Cumulative Update 1（Exchange Team Blog）](https://techcommunity.microsoft.com/blog/exchange/released-exchange-subscription-edition-se-cumulative-update-1/4581076)

### 関連記事

- [Exchange Server の OWA に未修正の脆弱性 CVE-2026-145693]({% post_url 2026-12-14-exchange-owa-cve-2026-145693 %})
- [レガシーソフトウェア基盤は、どのぐらい使用されているのか?](/セキュリティ/2026/11/29/legacy-software-platforms.html)

## 更新履歴

- 2026-12-14：初版公開
