---
updated: 2026-12-25
---

# PWAアップデートログ 2026

PWA、ホーム画面UX、Web Appのインストール挙動、Web App Manifestに関する主な変更を時系列で記録しています。

仕様書の更新をすべて掲載するのではなく、PWAの制作・運用・実機検証に影響するものを中心にまとめます。詳しい検証記事を公開した項目には、記事へのリンクを追加します。

> **最終更新：2026年12月25日**  
> 新しい情報を上に追加しています。

## 2026/12/23｜外部PWAインストール時のセキュリティ処理を強化

**ステータス：Chromium開発ブランチに反映済み**

Chromiumにおいて、`<install>`要素および`navigator.install()`による外部Manifest取得時のセキュリティ処理が更新された。

主な変更点は以下のとおり。

- ローカルネットワークへのアクセス権限確認
- Manifest取得時のCookie送信の抑制
- ページ遷移時のManifest取得処理の中断
- `Connection-Allowlist`による通信先制限の適用

外部サイトのPWAを直接インストールできるWeb Install APIにおいて、Manifest取得時の安全性を高める変更となる。

PWA紹介サイトやアプリカタログを構築する際は、Manifestの配信方法や認証の有無にも注意が必要となる。

安定版Chromeへの反映時期は未確認。

- [Chromium実装コミット](https://github.com/chromium/chromium/commit/039e47ac46f60619d2e4a2ffcd67a3c865d6abc8)

## 2026/12/19｜AndroidのPWAインストール基盤「TWA Installer」への移行準備が進む

**ステータス：開発中**

Chromiumに、WebAPKのインストール時に使用されるManifestの機能や、アプリの更新理由を計測する処理が追加された。

これは、現在のWebAPKに代わる新しいインストール基盤「TWA Installer」への移行準備の一環となる。

TWA InstallerはAndroid側でPWAのインストールを管理する仕組みで、Chrome以外のブラウザにもAndroidアプリとしてのPWAインストール機能を開放することを目的としている。

Googleは将来的にWebAPKを置き換える方針を示しており、Android 17の2027年半ばのリリースで提供される予定。

同一ドメインでの複数インストールや、動的に生成されたManifestの扱い、インストール後のアプリ情報の更新挙動など、既存のPWAへの影響については今後の検証が必要となる。

- [Chromium実装コミット](https://github.com/chromium/chromium/commit/b605a0df538648ba9d43397a48655fe850881ec7)
- [Google公式の開発方針（Issue Tracker）](https://issuetracker.google.com/issues/543049061)

## 2026年12月19日｜ManifestなしのWebサイトをアプリ化する仕様案

**対象：W3C／Web App Manifest／User Defined App**  
**状態：仕様提案（未採用）**

W3CのWeb App Manifestリポジトリで、Manifestを持たないWebサイトをインストールする場合の扱いを説明する提案が公開されました。12月10日の提案に続き、12月19日にはHTMLメタデータによる補完の説明が別の提案に分けられました（いずれも日本時間）。

現在のページURLから`id`・`start_url`・`scope`の初期値を生成し、HTMLの`<title>`、`application-name`、`rel="icon"`、`theme-color`などを不足しているManifest情報の補完に使う案です。ブラウザが対応する表示モードを選ぶことも想定しています。

すでにブラウザによって実装されている、ユーザーが任意のWebページをアプリ化する挙動を仕様書に整理する提案です。現時点では非規範的な説明の追加案であり、各ブラウザに新しい動作を義務付けるものではありません。

### 次に確認する点

- Manifestを持たないサイトの異なるページをそれぞれインストールした場合の起動URL・アプリの識別・scope
- HTMLのtitle・application-name・faviconを変更した場合のアプリ名とアイコンの扱い
- ブラウザごとの表示モードと、インストール時にユーザーが変更できる情報

### 一次資料

- [Manifestなしのサイトをインストールする方法の説明（PR #1272）](https://github.com/w3c/manifest/pull/1272)
- [HTMLメタデータによる補完の定義案（PR #1274）](https://github.com/w3c/manifest/pull/1274)

## 2026年12月19日｜Androidのfullscreen PWAでviewport-fitの扱いを修正

**対象：Chromium／Android／Web App Manifest／safe area**  
**状態：Chromium mainへ反映（Stableでの提供時期は未確認）**

`display: fullscreen`を指定したWebアプリで、画面の切り欠き（ノッチやカメラ部分）に対する`viewport-fit`の設定が正しく反映されない問題が修正されました。

修正後は`auto`と`contain`で切り欠き部分を避ける余白が維持され、`cover`では画面端まで描画されるようになります。全画面PWAでステータスバーや切り欠き付近のUIを設計する場合に影響する変更です。

### 次に確認する点

- fullscreen PWAで`viewport-fit=auto`、`contain`、`cover`を比較
- 縦向き・横向きでノッチ付近の表示と`env(safe-area-inset-*)`の値を確認
- アプリを一度離れて戻った場合にも設定が維持されるか

### 一次資料

- [Chromium：Androidのfullscreen Webアプリでviewport-fitを尊重する修正](https://github.com/chromium/chromium/commit/c06769ab93a0ed7dfccbaada3bea88cf96d92451)

## 2026年12月16日｜iOS 27.3でPWAからの印刷が復旧

**対象：iPhone／ホーム画面Webアプリ／window.print()**  
**状態：PWA LABで実機確認（iOS 27.3）**

iOS 27では、Safariで正常に動く`window.print()`がホーム画面から起動したPWAでは反応しない現象を確認していました。12月16日、iOS 27.3へ更新したiPhoneで同じ検証ページを使い、印刷画面と印刷プレビューが表示されることを確認しました。

### PWA LABで確認したこと

- standalone環境から印刷画面が表示される
- `beforeprint`、`afterprint`が発火する
- `matchMedia('print')`の状態変化も確認できる
- 実際のプリンターへの出力は未検証

業務用PWAで見積書や領収書などを印刷する際の障壁が一つ減りました。WebKitの公式リリースノートに印刷復旧の明記は確認できていないため、実機での確認結果として記録します。

### 関連記事・実機検証

- [iPhoneのPWAでwindow.print()が動かない問題｜iOS 27.3で修正を確認](https://tips.ojapp.app/ios-pwa-window-print/)

## 2026年12月15日｜Manifestのdisplay_override判定を修正

**対象：Chromium／Web App Manifest／display_override**  
**状態：Chromium mainへ反映（Stableでの提供時期は未確認）**

通常のPWAで`display_override`にIWA（Isolated Web App）向けの`unframed`を指定すると、その後ろにある`window-controls-overlay`などの候補が選ばれず、standalone表示になる場合がありました。

修正後は通常のHTTPS PWAで`unframed`を無視し、後続の候補へ進みます。併せて、CSSの表示モード判定用である`picture-in-picture`をManifestの表示モードとして受け付けないよう、解析・内部データの処理も修正されました。

### 次に確認する点

- `display_override: ["unframed", "window-controls-overlay"]`での表示モード
- `picture-in-picture`を指定した場合のManifest警告とフォールバック
- 既にインストール済みの通常PWAでも表示モードの再判定が行われるか

### 一次資料

- [Chromium：通常PWAのunframedを無視する修正](https://github.com/chromium/chromium/commit/87cfe32d412f672252b169b2ec7ec5c7682665db)
- [Chromium：picture-in-pictureをManifestの表示モードから除外](https://github.com/chromium/chromium/commit/d3b372161a10b74f2ae4e4d15f2c23b00c1a3146)

## 2026年12月14日｜iOS 27.3でホーム画面Webアプリの上部ブラーを修正

**対象：Safari／WebKit／iPhone／ホーム画面Webアプリ**  
**状態：正式リリース・PWA LABで実機確認**

Safari 27.3の公式リリースノートに、ホーム画面Webアプリの画面上部に過度なブラーが表示される問題の修正が掲載されました（190659242）。

### PWA LABで確認したこと（12月16日）

- iOS 27.3への更新前後で、ステータスバーとヘッダーの位置関係に変化を確認
- ヘッダー付近には依然としてブラーが残っており、完全解消とは断定できない

既存のCSSやJavaScriptによる回避策を利用している場合は、OS更新後に表示を再確認する必要があります。

### 関連記事

- [iOS 27のPWA上部ブラーを消す方法｜CSS・JavaScriptによる対策とiOS 27.3の検証](https://tips.ojapp.app/ios-27-pwa-top-blur-workaround/)

### 一次資料

- [WebKit Features for Safari 27.3](https://webkit.org/blog/18661/webkit-features-for-safari-27-3/)

## 2026年12月11日｜Android WebAPKのアイコン取得でローカルネットワークへのアクセスを制限

**対象：Chromium／Android／WebAPK／icons・shortcuts**  
**状態：Chromium mainへ反映（Stableでの提供時期は未確認）**

公開WebサイトからWebAPKのアイコンやショートカット用アイコンを取得する際、ローカルネットワークへの通信を遮断する修正が入りました。公開URLからローカルIPへのリダイレクトも対象です。

WebAPKの生成用アイコン取得は通常のページ内画像の取得と異なる処理を行います。公開サイトがローカルネットワークへのアクセス権限を持っていても、このアイコン取得ではアクセスできません。一方、ローカルネットワーク上のサイトから同じローカルのアドレス空間にあるアイコンを取得する動作は維持されます。

### 次に確認する点

- 公開HTTPSサイトから通常の公開アイコンを指定した場合と、管理下のローカルサーバー上のアイコンを指定した場合の違い
- Manifestの`icons`と`shortcuts[].icons`それぞれの挙動

### 一次資料

- [Chromium：WebAPKアイコン取得にLocal Network Access制限を適用](https://github.com/chromium/chromium/commit/19fd20c2884bbcc5af82c873be271a4cf04c9c86)

## 2026年12月11日｜Web InstallのManifestエラーをDevToolsで細分化

**対象：Chromium／DevTools／Web Install**  
**状態：Chromium・DevToolsの開発版に反映（Stableでの提供時期は未確認）**

12月5日・8日にManifest取得結果の保持とエラー分類の修正が入り、12月11日にはDevToolsのIssuesパネルでそれぞれの原因を説明する変更が入りました。

外部ManifestによるWeb Installが失敗した際、ネットワークエラー、拒否されたリダイレクト、不正なContent-Type、JSON解析エラーを区別して調べられるようになります。

### 次に確認する点

- 404を返すManifest
- リダイレクトするManifest
- JSONとして認められないContent-Typeを返すManifest
- 不正なJSONを返すManifest

これらを`<install>`または`navigator.install()`から呼び出し、DevToolsのIssuesに表示される内容を比較します。

### 一次資料

- [Chromium：Manifest取得結果を保持する変更](https://github.com/chromium/chromium/commit/ec34c11e38c2769f0926a82c4317a466ceca9f05)
- [Chromium：Manifest取得失敗の診断を細分化](https://github.com/chromium/chromium/commit/3603ac3a4b8eee2de6b5e98a396f3f02effe6058)
- [DevTools：個別の失敗理由をIssuesパネルに表示](https://chromium.googlesource.com/devtools/devtools-frontend/+/014aec52488589f868fff8070e5db5deef4af523)

## 2026年12月9日｜Web Installの権限・ユーザー操作の確認を強化

**対象：Chromium／Web Install／Permissions Policy**  
**状態：Chromium mainへ反映（Stableでの提供時期は未確認）**

`<install>`や`navigator.install()`を利用した際、Permissions Policyの`web-app-installation`やユーザー操作による一時的な権限などを、ブラウザ側でも確認する変更が入りました。

外部Manifestを取得する前にPermissions Policyを確認し、ユーザー操作がない場合やインストールが既に進行中の場合の扱いも強化されています。`<install>`の描画状態の確認や同時実行の制御も見直されました。

PWAカタログなど、外部サイトからWebアプリをインストールする仕組みを実装する際に関係する変更です。

### 次に確認する点

- `Permissions-Policy: web-app-installation=()`を設定したページからのインストール
- クリック直後とユーザー操作の有効時間を過ぎた場合の違い
- 同じ操作から複数のインストールを同時に要求した場合

### 一次資料

- [Chromium：WebInstallServiceの権限確認を強化](https://github.com/chromium/chromium/commit/bbf9cd9f24b0912667fd866d454b0490ea723b57)

## 2026年12月2日｜Web Installでインストール済みアプリのアイコンが読めない場合の起動を修正

**対象：Chromium／Web Install／インストール済みPWA**  
**状態：Chromium mainへ反映（Stableでの提供時期は未確認）**

既にインストールされているアプリをWeb Install経由で開こうとする際、保存済みのアプリアイコンを読み込めない場合でも、既定のアイコンを使用して起動確認画面を表示する修正が入りました。

アプリカタログから既存のPWAを開くときに、アイコンの読み込みエラーだけで起動確認が妨げられるケースを減らす変更です。

### 一次資料

- [Chromium：アイコンが読めない場合にも起動確認画面を表示](https://github.com/chromium/chromium/commit/7c813f6ff50ac6572d95947f8c67bf935bdceea2)


## 2026年11月23日｜Chrome 158が正式リリース

**対象：Chrome／Web Install**

Chrome 158のデスクトップ版がStableチャンネルへ正式に公開されました。Chrome 158では、Webページ内からPWAのインストールを開始できる`<install>`要素と`navigator.install()`が導入されています。

これにより、現在開いているPWAだけでなく、別サイトのPWAを紹介ページやアプリカタログから直接インストールさせる仕組みを作れるようになりました。インストールの最終確認は、必ずブラウザが表示します。

### PWA LABで確認したこと

- `<install>`だけでブラウザ標準のインストールボタンを表示できる
- 外部ドメインのManifestを指定したPWAもインストール画面まで進める
- 1ページで有効になるPermission Elementは最大24個
- 24個を超えると、単純に上から順ではなく一部のボタンが無効になる場合がある
- Data URLで生成したManifestは`<install manifest="...">`に指定できない
- 大量のPWAを並べる場合は、個数制限のない`navigator.install()`が向いている
- idの指定がないManifestは`<install manifestid="...">`で指定することができる。指定は`start_url`
- CSSでボタンの領域に重なるものがあると動かない場合がある。

### 関連記事

- [Chrome 158でPWA紹介サイトが増える？作る側・使う側が知っておきたい注意点](https://tips.ojapp.app/chrome-158-pwa-install-catalog-safety/)

### 一次資料

- [Chrome 158 Release Notes](https://chromestatus.com/release-notes/158)
- [Chrome 158 Stable Channel Update](https://chromereleases.googleblog.com/2026/11/stable-channel-update-for-desktop_01734282054.html)
- [Installing web applications — Chrome for Developers](https://developer.chrome.com/docs/modern-web-guidance/guides/pwa/install-web-app)

## 2026年11月19日｜Microsoft Edge 158がWeb Installに対応

**対象：Microsoft Edge／Web Install**

Microsoft Edge 158で、`<install>`要素と`navigator.install()`が正式に追加されました。

Chromeだけの独自機能ではなく、Chromium系ブラウザで共通して利用できるインストール手段になり始めています。PWA紹介サイトやWeb上のアプリカタログを実際に運用できる可能性が高まりました。

`<install>`はブラウザが表示を管理する簡単なボタンです。`navigator.install()`は独自デザインのボタンや動的なアプリ一覧に組み込めます。外部PWAを`navigator.install()`でインストールする場合は、インストール確認の前にサイト権限の確認が入ります。

### PWA LABで確認したこと

- 基本的にはChromeと同じ。

### 一次資料

- [Microsoft Edge 158 web platform release notes](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/158)

## 2026年11月18日｜Web App Manifest仕様を更新

**対象：W3C／Web App Manifest／shortcuts**

Web App ManifestのWorking Draftが更新され、`shortcuts`に指定したURLがPWAの`scope`内にあるかを、Manifest共通のURL scope判定で処理する形に整理されました。

`shortcuts.url`を`scope`内に限定するルールは以前から存在しており、正常なManifestの実動作が大きく変わる更新ではありません。ブラウザ間で判定方法がずれないよう、仕様を明確にした変更と見られます。

なお、scope内のURLからscope外へリダイレクトすること自体は可能です。ただし移動後はscope外として扱われ、ブラウザのアドレス表示や警告UIが出る可能性があります。

### 次に確認する点

- scope内のShortcut URLから同一ドメイン上層へリダイレクトした場合
- scope内のShortcut URLから外部ドメインへリダイレクトした場合
- Androidとデスクトップでscope外表示がどう変わるか

### 一次資料

- [Web Application Manifest — W3C Working Draft](https://www.w3.org/TR/appmanifest/)

## このログについて

掲載内容は、公開された仕様・ブラウザの公式資料と、PWA LABでの実機検証をもとにしています。

ブラウザの段階的な配信、OS、端末、インストール済みの状態によって挙動が異なる場合があります。検証後に判明した差異は、各項目へ追記します。
