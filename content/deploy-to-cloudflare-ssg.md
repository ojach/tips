自作したWebツールや静的サイトジェネレーターをGitHubで公開するとき、意外に難しいのが使ってもらうまでの導線です。

私が開発しているOJapp Blog Kitも、Markdownで記事を書けばブログを運営できる仕組みなのですが、最初の導入にはNode.jsやnpm、GitHub、Cloudflareの設定が登場します。ブログを書き始めたい人にとっては、記事を書く前に覚えることが多すぎます。

そこで今回は、Cloudflareが提供している「Deploy to Cloudflare」を導入しました。

ブログエンジンの基本構造はそのままに、GitHubリポジトリの作成から初回のビルド、公開までを一つの導入フローにまとめています。実際に変更した設定を使って、その仕組みを紹介します。

## Deploy to Cloudflareとは？

Deploy to Cloudflareは、公開されているGitHubやGitLabのリポジトリをもとに、利用者自身のCloudflareアカウントへアプリケーションを導入できる仕組みです。

これが今回、OJapp Blog Kitに設置したボタンです。

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/ojach/blogkit-template)

ボタンから進むと、Cloudflare上でGitHubとの連携やプロジェクトの設定を行えます。アプリケーションのソースは利用者自身のGitHubリポジトリに作成され、Cloudflareがビルドとデプロイを行います。

つまり、開発者が用意したテンプレートから、自分で管理できるWebサイトを立ち上げられるということです。

「ワンクリック導入」と呼ばれていますが、初回はアカウントの認証や設定の確認が必要です。ボタン一つで導入の入口を用意できる、と考えると分かりやすいです。

Cloudflareの公式ドキュメントは[Deploy to Cloudflare buttons](https://developers.cloudflare.com/workers/platform/deploy-buttons/)で確認できます。

## なぜBlog Kitの導入方式を変更したのか

これまでのREADMEでは、手元にNode.jsを用意して、依存パッケージをインストールし、ブログをビルドする方法や、Cloudflare PagesとGitHubを連携する方法を案内していました。

Cloudflare PagesでGit連携を設定すれば、以前の構成でもコミットによる自動公開は可能でした。問題は、そこへたどり着くまでの作業です。

私自身は普段からVS Codeで開発しているので、npmのコマンドを実行することに抵抗はありません。

しかし、ブログを始める人全員が開発者とは限りません。ローカル環境での準備を前提とした説明を読み終えるころには、ブログを書く気がなくなってしまうかもしれません。

今回の導入では、次のように初期設定の流れを変更しました。

| 項目 | 従来の導入案内（Pages） | 今回の導入案内（Workers） |
| --- | --- | --- |
| リポジトリ | 自分でテンプレートから作成・準備 | 導入フロー内で作成 |
| Cloudflareとの接続 | プロジェクトを作成してGit連携 | ボタンから設定 |
| ビルド | 手元またはCloudflareで実行 | Cloudflareで実行 |
| 公開先 | Cloudflare Pages | Workers Static Assets |
| 記事の更新 | GitHubへ反映 | GitHubへ反映 |

公開後の記事の管理方法はこれまでと同じです。実際の変更は、主に最初の一歩にあります。

Blog Kitを作った背景については、[WordPressをやめて、自作ブログエンジン「OJapp Blog Kit」を作った理由](https://tips.ojapp.app/why-i-built-ojapp-blog-kit/)で紹介しています。

## Cloudflare PagesからWorkers Static Assetsへ

今回、公開用テンプレートの推奨デプロイ先を、Cloudflare PagesからCloudflare Workers Static Assetsへ変更しました。

その理由は、Deploy to CloudflareボタンがWorkersを対象とした機能だからです。既存のPagesプロジェクトを公開するためのボタンとしては使えません。

Workersと聞くと、リクエストのたびにJavaScriptで処理を行うアプリケーションを想像するかもしれません。

しかし、Workers Static Assetsでは、あらかじめ生成されたHTMLやCSS、JavaScript、画像などをそのまま配信できます。静的ファイルだけを公開する構成なら、独自のWorkerスクリプトも必要ありません。

Blog Kitはもともとビルド時に記事ページ、サイトマップ、RSS、OGP画像などを生成して、`dist/`にまとめる静的ブログエンジンです。この出力先をWorkersの静的アセットとして指定すればよいのです。

Cloudflare側の仕組みは、[WorkersでのSSGとカスタム404ページの公式ガイド](https://developers.cloudflare.com/workers/static-assets/routing/static-site-generation/)も参考になります。

## package.jsonにビルドとデプロイのコマンドを用意する

まず、実際のBlog Kitの`package.json`から、今回の公開に関係する部分を抜粋します。

```json
{
  "scripts": {
    "build": "node scripts/build.js",
    "deploy": "npx wrangler deploy"
  },
  "engines": {
    "node": ">=20"
  }
}
```

`npm run build`で実行するのは、これまでと同じBlog Kitのビルドスクリプトです。MarkdownやJSONを読み込み、公開するファイルを生成します。

一方、`npm run deploy`はCloudflareのCLIであるWranglerを通して、生成したファイルをデプロイするためのコマンドです。

ここで重要なのは、ビルドとデプロイの役割を分けていることです。

- ビルド：記事から公開用の静的ファイルを作る
- デプロイ：作ったファイルをCloudflareへ公開する

Cloudflare上で実行するビルドコマンドを`npm run build`、デプロイコマンドを`npm run deploy`に設定します。

利用者のPCやスマホにNode.jsをインストールしなくても、Cloudflare側のビルド環境でこれらの処理を実行できます。

なお、上のJSONは関連する部分だけの抜粋です。既存の依存パッケージやその他の設定は、元の`package.json`に残します。別のSSGで対応する場合も、そのSSGに適したビルドコマンドを使ってください。

## wrangler.jsoncで静的ファイルの配信を設定する

今回使っている`wrangler.jsonc`は次のとおりです。

```jsonc
{
  "name": "blog",
  "compatibility_date": "2026-12-20",
  "assets": {
    "directory": "./dist",
    "html_handling": "force-trailing-slash",
    "not_found_handling": "404-page"
  }
}
```

たったこれだけです。

`name`はWorkerの名前です。実際にデプロイするプロジェクト名とWranglerの設定が一致することを確認してください。互換性の日付には、プロジェクトに合わせた日付を設定します。

### assets.directory

`directory`には、SSGが生成したファイルの保存先を指定しています。Blog Kitの場合は`./dist`です。

例えば、別のSSGが`public/`や`_site/`に出力するなら、そのディレクトリに合わせます。

### html_handling

`force-trailing-slash`は、HTMLページのURLを末尾スラッシュ付きの形に統一するために使用しています。

Blog Kitでは記事をディレクトリ単位で生成するため、記事のURLを`/article-name/`のような形式で扱います。配信側でもこの方針を揃えておくと、末尾スラッシュの有無を意識してリンクを管理する手間が減ります。

### not_found_handling

`404-page`は、存在しないURLへのアクセスに対して、用意された404ページをHTTPステータス404で返すための設定です。

ブログでは記事ごとにURLを持つので、存在しないページは正しく404として扱いたいところです。独自の404ページを使うなら、ビルド結果に`404.html`を含めます。

<div class="balloon balloon-boder">
<figure class="balloon__img balloon__img-left">
<div><img src="/images/appin2.webp" alt=""></div>
<figcaption class="balloon__name">アッピン</figcaption>
</figure>
<div class="balloon__text balloon__text-right">
💡静的サイトなら、配信用のディレクトリを指定するだけでWorkersから公開できるよ！
</div>
</div>

## READMEやWebサイトにDeploy to Cloudflareボタンを置く

設定を用意したら、公開リポジトリのURLを使って次のMarkdownを書きます。

OJapp Blog Kitの場合は、実際にこのコードを使っています。

```md
[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/ojach/blogkit-template)
```

画像にリンクを付けた、ごく普通のMarkdownです。GitHubのREADMEだけでなく、Markdownを扱うブログやドキュメントにも掲載できます。

HTMLで書きたい場合は、次のようになります。

```html
<a href="https://deploy.workers.cloudflare.com/?url=https://github.com/ojach/blogkit-template">
  <img src="https://deploy.workers.cloudflare.com/button" alt="Deploy to Cloudflare">
</a>
```

別のプロジェクトに使う場合は、リンクの`url=`以降を自分のリポジトリURLに変更します。配布元のリポジトリは公開しておく必要があります。

なお、ボタン自体がビルドを実行するわけではありません。読み込むリポジトリにビルドとデプロイができる構成を準備しておくことが大切です。

## ボタンを押してからブログが公開されるまで

利用者はGitHubとCloudflareのアカウントを用意します。Blog Kitの新しい導入手順は以下の流れです。

1. Deploy to Cloudflareボタンを押す。
2. Cloudflareにログインし、GitHubとの接続を許可する。
3. リポジトリ名やWorkerのプロジェクト名を設定する。
4. ビルドコマンドが`npm run build`、デプロイコマンドが`npm run deploy`になっていることを確認する。
5. Deployを実行し、初回のビルドと公開を待つ。
6. 発行されたURLを開き、ブログの表示を確認する。

この流れで自分のGitHubリポジトリとCloudflare上の公開環境が作られます。以降は、GitHubの本番ブランチに変更をコミット・反映すれば、Workers Buildsによってビルドとデプロイが実行されます。

詳細は[Workers Buildsの設定ガイド](https://developers.cloudflare.com/workers/ci-cd/builds/configuration/)を参照してください。

スマートフォンのブラウザからでもGitHubでファイルを編集できます。初期設定さえ済めば、ローカルに開発環境を用意することなくブログを運営できる構成です。

## 初回の公開後にsite.jsonのURLを変更する

Blog Kitでは、ここだけ忘れないようにしてください。

テンプレートから導入した時点では、`site.json`のURLは仮のURLになっています。公開URLが決まったら、自分のリポジトリにある`site.json`の`url`を変更します。

```json
{
  "url": "https://your-blog.example.workers.dev/"
}
```

このURLは説明用の例です。実際には自分に発行されたURLを入力し、ほかの設定項目は残したまま編集してください。ブログ名や説明文、作者名なども合わせて変更できます。

Blog KitではサイトのURLをもとにcanonical、サイトマップ、OGPなどの関連情報を生成します。画面が正しく表示されていても、設定が仮のままではこれらの情報が正しいURLになりません。

後から独自ドメインを接続する場合も同じです。公開先のドメインを変更したら、`site.json`を更新して再ビルドします。

## 静的サイトジェネレーターの導入を考え直す

今回面白かったのは、ここまで導入方法を変えても、記事を書く仕組みそのものはほとんど変える必要がなかったことです。

Blog KitはCloudflareの機能に合わせてアクセスごとにHTMLを生成するようになったわけではありません。従来どおり、ビルド時に静的ファイルを生成しています。そのため、これまでのGitHub PagesやCloudflare Pagesなどへの公開方法も選択できます。

静的ブログを作るツールの選択肢については、[無料で静的ブログを作れるおすすめツール6選](https://tips.ojapp.app/free-static-blog-tools/)でも整理しています。既存のSSGでも、出力ディレクトリやコマンドを整理すれば、この導入方式を検討できるでしょう。

個人的には、個人開発のWebツールを公開するときに、機能の説明と同じくらい「最初にどう使い始めてもらうか」が重要だと感じています。

せっかく記事を書くための手間を減らしたブログエンジンを作ったのに、導入するまでが難しければもったいないですよね。

自分のリポジトリにソースを持ち、自分のCloudflareアカウントで公開する。その形を保ったまま、導入の手順だけを短くできるのがDeploy to Cloudflareの魅力です。

今回の変更を反映した[OJapp Blog Kitの公開テンプレート](https://github.com/ojach/blogkit-template)では、READMEからも導入できます。
