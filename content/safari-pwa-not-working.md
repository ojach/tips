Safariで普通に動くWebサイトをホーム画面に追加したら、思っていたアプリの動きにならない。Androidでは問題ないのに、iPhoneだけ起動するページやアイコンが違う。PWAを作っていると、こういう問題に出会います。

2026年現在、iPhoneでもホーム画面Webアプリは利用できます。**まず疑うべきなのはPWAそのものの非対応ではなく、どの段階で期待した挙動とずれているかです。**

この記事では開発者向けに、Manifestの設定からホーム画面起動までを順番に切り分けます。

## Safariとホーム画面起動を分けて確認する

Safariのタブで開いている状態と、ホーム画面のアイコンから起動した状態は同じではありません。まず実機で両方を試します。ホーム画面への追加時にWebアプリとして開く設定が表示される場合は、その設定も確認してください。

JavaScriptでは次のように表示モードを確認できます。

```js
const standalone = window.matchMedia('(display-mode: standalone)').matches
  || navigator.standalone === true;
console.log({ standalone, url: location.href });
```

これは現在の表示状態を調べるためのコードです。端末にアプリがインストールされているかどうかを判定するコードではありません。Safariで開いたときにfalseになるのは自然です。

ホーム画面から起動しても通常のブラウザ表示になるなら、追加時の設定やManifestのdisplayを確認します。起動直後は正常で、リンクを押した後だけブラウザ風のUIが出るなら、次に見るべきなのはscopeです。

<div class="balloon balloon-boder">
<figure class="balloon__img balloon__img-left">
<div><img src="/images/appin2.webp" alt=""></div>
<figcaption class="balloon__name">アッピン</figcaption>
</figure>
<div class="balloon__text balloon__text-right">
💡 インストールできない問題と、インストール後の表示が違う問題は別々に調べよう！
</div>
</div>

## Web App Manifestが読み込まれているか

Manifestを作っただけではページに適用されません。対象ページのHTMLに正しい参照があるか確認します。

```html
<link rel="manifest" href="/app/manifest.webmanifest">
```

例えば `/app/` 以下をひとつのアプリとして扱うなら、次のような構成から試せます。

```json
{
  "id": "/app/",
  "name": "My App",
  "short_name": "My App",
  "start_url": "/app/",
  "scope": "/app/",
  "display": "standalone",
  "icons": [{"src": "/icon.png", "sizes": "512x512", "type": "image/png"}]
}
```

HTTPSで配信し、Manifestや画像のURLが正常に取得できること、JSONに構文エラーがないことを確認します。動的にManifestを生成している場合は、追加するページで実際に生成された内容を調べます。別のページで正常だったというだけでは確認になりません。

## start_urlで違うページが開いていないか

ホーム画面に商品ページを追加したのに、起動するとトップページが開く。こういう場合、まず `start_url` を見ます。`"/"` を指定していれば、サイトのルートが起動先になる設計です。

PWA LABやPetalの開発では、保存したページと起動先の違いが問題になりました。ページ単位で入口を作りたい場合は、保存対象のURLを起動先として設計する必要があります。

相対指定の `"."` も使えますが、通常の外部ManifestではManifest自身のURLを基準に解決されます。どこにManifestを置いても現在のHTMLを指す、という意味ではありません。

起動直後のURLとリダイレクト後のURLも区別してください。ログイン処理やサーバー側の転送が原因ならManifestを変更しても解決しません。

## scopeとミニUIの関係を調べる

起動時にはアプリらしい画面なのに、別ページへ移動するとブラウザ風のバーが現れることがあります。ここでは `scope` が重要です。

例えば `/app/` をscopeにして `/help/` に移動すると、アプリの範囲外になります。範囲外での表示はOSやブラウザの実装によって異なります。

ただし、ミニUIを消すために何でも `scope: "/"` にすればいいわけではありません。同一ドメインに複数のアプリを作る設計ではAndroid側の挙動にも注意が必要です。実際の検証は[iPhoneのミニUIを消そうとしてAndroid側にも影響した話](https://tips.ojapp.app/pwa-scope-ios-android-google-ui-debug/)にまとめています。

## アイコンがManifestの指定と違う

iPhoneではHTMLの `apple-touch-icon` がホーム画面アイコンの選択に影響する場合があります。共通ヘッダーに固定画像が残っていないか確認してください。

ページごとにアイコンを変える設計なら、ManifestだけでなくHTML側の指定も対象ページと一致している必要があります。すでに追加済みのアイコンは、画像ファイルを更新しただけですぐ変わるとは限りません。新規追加と既存アイコンの更新を別のテストとして扱います。

## Service Workerが原因かどうかを切り分ける

Service Workerはキャッシュやオフライン対応に便利ですが、ホーム画面Webアプリとして起動するために必ず必要なわけではありません。

古い画面が表示される場合は、HTTPキャッシュ、Service Workerのキャッシュ、サーバーが返す内容を分けて調べます。Service Workerは更新を確認する仕組みを持っていますが、新しいWorkerが待機状態になる場合があります。登録状態や制御中のWorker、キャッシュ戦略を確認してください。

最初から複雑なキャッシュ処理を追加するより、必要なら検証用の別URLでService Workerなしの最小構成を試すと、表示モードの問題とキャッシュの問題を分けやすくなります。

## 実機で確認する順番

私はまず追加、起動、移動という三つの段階を分けて考えます。追加時の設定を記録し、ホーム画面から起動した直後のURLと表示モードを確認し、scope内外へのリンクを試します。最後にアイコンやキャッシュなど個別の問題を調べます。

iOSの機能そのものの制限については[iOS PWAの制限と開発上の落とし穴](https://tips.ojapp.app/safari-pwa-limitations/)を参照してください。端末側の操作で解決したい場合は[iPhoneでPWAが動かないときの対処法](https://tips.ojapp.app/pwa-not-working-iphone/)にまとめています。

SafariでPWAが動かないとき、すべてをOSの制限で片付けてしまうと、設定で解決できる問題まで見逃します。まずは期待した挙動と実際の挙動がどこで分かれたのかを確認する。それが一番近道です。
