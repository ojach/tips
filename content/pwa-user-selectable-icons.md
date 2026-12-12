BraveやDiscordのように、アプリの設定画面から好きなアイコンを選べる機能があります。ホーム画面の色を揃えたい人にとっては、ちょっと嬉しい機能ですよね。

では、WebサイトをPWAとして提供する開発者も、同じような選択肢を用意できるのでしょうか。

これできます！インストール前にユーザーがアイコンを選び、その選択に応じてWeb App Manifestを生成すればいいのです。私はUDA（User Defined App）の見本として作ったタイマーに、この仕組みを組み込みました。

## Webサイト運営者がPWAにアイコン選択機能を実装する

今回紹介するのは、既存の他人のWebサイトを利用者が好きな画像でホーム画面に追加する方法ではありません。自分のWebアプリに、運営者があらかじめ複数のアイコンを用意し、利用者が設定画面で選べるようにする方法です。

また、インストール済みのネイティブアプリのアイコンをその場で変更する機能とも異なります。PWAでは追加する前のアイコンを選択し、その状態でインストールする設計にします。

通常、Manifestの`icons`には開発者が決めた画像を記述します。しかし、Manifestを必ず固定ファイルにする必要はありません。選択された画像を使って動的に生成することもできます。

## デモサイト：UDAのMy Timer

[My Timer](https://ojapp.app/timer/)では、時間を1〜60分、カウント方向をUPまたはDOWN、表示を秒のみまたは分:秒から選べます。アイコンはBlue、Red、Green、Purpleの4種類です。各画像は512×512のPNGとして用意しています。

例えば5分の赤いカウントダウンタイマーなら、URLは次のようになります。

```text
/timer/?time=5&mode=down&seconds=on&icon=red
```

アイコンだけでなく時間や表示方法までURLに持たせているのが、このタイマーの特徴です。設定を確定したURLをホーム画面に追加すれば、次回の起動時にも同じ設定を読み込めるように設計しています。タイマーの計測途中の状態まで保存するわけではありません。

## URLクエリからアイコンを切り替える実装

まずHTMLに初期値を用意します。以下は実際のTimerのheadから、アイコンに関係する部分を抜き出したものです。

```html
<meta id="ojappIconMeta" name="ojapp:icon" content="./icons/blue.png">
<meta name="ojapp:query" content="true">
<link id="appleTouchIcon" rel="apple-touch-icon" href="./icons/blue.png">
<link id="favicon" rel="icon" href="./icons/blue.png">
```

ページ読み込み時には、次の処理でクエリを読み取ります。実際のコードからタイトル設定などを省いた抜粋です。

```js
const params = new URLSearchParams(location.search);
const choices = new Set(["blue", "red", "green", "purple"]);
const requested = params.get("icon");
const icon = choices.has(requested) ? requested : "blue";
const source = `./icons/${icon}.png`;
document.querySelector("#ojappIconMeta").content = source;
document.querySelector("#appleTouchIcon").href = source;
document.querySelector("#favicon").href = source;
```

`icon=red`なら赤、`icon=green`なら緑になります。許可した4種類以外の値や未指定の場合は青に戻します。URLから受け取った文字列をそのまま画像パスに使わないのもポイントです。

`ojapp:icon`はOJapp FREEがManifestを生成するための独自metaです。ブラウザ標準の属性ではありません。`apple-touch-icon`も同時に変更しているのは、iPhoneでホーム画面に追加するときのアイコン指定にも対応するためです。faviconは通常のブラウザ表示用であり、それだけでPWAのインストールアイコンを変更できるわけではありません。

## 選択したアイコンで動的Manifestを生成する

Timerでは上記の初期化を先に行い、その後で次のスクリプトを読み込みます。

```html
<script src="https://ojapp.app/js/ojapp_1p1a.js"></script>
```

OJapp FREEが設定を読み取り、動的Manifestを生成します。`ojapp:query`をtrueにしているため、クエリを含むアプリの識別や起動URLの設定にも対応します。

OJappを使わずに自作する場合も、基本は同じです。例えば先ほどの`source`を使うなら、次のような最小限の生成例が考えられます。これはTimerの実コードではなく、仕組みを説明するための別実装例です。既存のManifestがないページを前提としています。

```js
const page = new URL(location.href);
page.hash = "";
const manifest = {
  name: "My Timer",
  short_name: "Timer",
  id: page.href,
  start_url: page.href,
  display: "standalone",
  icons: [{
    src: new URL(source, page).href,
    sizes: "512x512",
    type: "image/png",
    purpose: "any"
  }]
};
const link = document.createElement("link");
link.rel = "manifest";
link.href = "data:application/manifest+json," +
  encodeURIComponent(JSON.stringify(manifest));
document.head.append(link);
```

この例では画像のURLを絶対URLにしています。Data URLでManifestを生成する場合に、画像の相対パスの解決を曖昧にしないためです。実際のインストール可否や表示はブラウザの対応状況に依存します。

## History APIだけで終わらせず、設定したURLへ移動する

Timerでは設定を変更すると`history.replaceState()`でURLを書き換え、`window.ojappRefreshManifest?.()`を呼び出しています。ただし、アイコン用metaの切り替え自体はページ読み込み時の処理です。

そのため、設定が最初に読み込んだ内容と異なる場合、ボタンの表示は「スタート」から「この設定にする」に変わります。押すと`location.assign()`で確定したURLへ移動します。アイコンだけを変更する処理に簡略化すると、次のような形です。

```js
const url = new URL(location.href);
url.searchParams.set("icon", "red");
location.assign(url.href);
```

iOSではHistory APIで見かけのURLを変えただけでは、ホーム画面追加時に取得されるURLが期待通りにならない場合があります。実際のページ遷移を挟むことで、選択済みのクエリを読み込んだ状態から追加できるようにしています。

デモでは「この設定にする」を押し、遷移後にホーム画面へ追加してください。最初から同じ設定で開いている場合は「スタート」が表示されます。

## 同じPWAのアイコン違いを別アプリとして扱うには

アイコンだけ変えても、ブラウザが同じアプリと判断すれば別々にインストールできるとは限りません。Manifestの`id`はアプリの識別、`start_url`は起動時に開くURLという別の役割を持っています。

Timerで採用したクエリ対応は、色や時間が異なる設定を別の入口として扱うためのものです。例えば赤い5分タイマーと緑の10分タイマーを区別する設計ができます。ただし、実際に複数追加できるかはOSやブラウザの識別処理によります。`scope`にクエリを付けても、クエリごとに独立した範囲が作られるとは限りません。

## アイコン選択はユーザーにアプリを定義してもらう機能

私はPWAのアイコンを、サイトのロゴを置くためだけのものとは考えていません。ホーム画面で何を開くのか、一目で分かることにも価値があります。

タイマーなら色を用途ごとに変えることもできます。見た目の好みだけでなく、同じツールを違う目的で使い分けるための目印にもなるわけです。

これがUDAの面白いところです。開発者がアプリの機能と選択肢を用意し、ユーザーが自分の使い方に合う入口を決める。アイコンを選ぶ機能は、その考え方を見た目にまで広げたものです。

インストール済みアイコンの即時変更を保証する仕組みではないので、別の色を使いたい場合は設定したURLから追加し直すことを基本にしてください。固定されたManifestだけを前提にしなければ、PWAにもこうしたカスタマイズ機能を持たせられます。
