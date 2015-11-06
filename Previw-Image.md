# 画像を含むMarkdownのプレビュー

[ここまで](./Electron-Hands-On.html)の実装だと画像を含むMarkdownファイルを表示すると画像が表示できないです。画像などが含まれたMarkdownファイルをプレビューできるようにしてみます。

## 現状の確認

まずは、画像を含むMarkdownファイルを表示してみてください。画像が表示されるはずの箇所に画像が表示されていないはずです。
`Developer Tools`を見てみると表示されない原因がわかります。
メニューから`View` -> `Toggle Developer Tools`をクリックするとお馴染みの`Developer Tools`が表示されます。

`Console`に次のようなエラーが表示されていると思います。
```
Failed to load resource: net::ERR_FILE_NOT_FOUND
```
画像ファイルのリソースが見つからないために画像が表示されないようです。
MarkdownのプレビューはMarkdownからHTMLを生成して表示しています。
Markdownには画像ファイルへの相対パスが書かれてます。そこから生成されたHTMLファイルの`<img>`タグの`src`属性のパスもその相対パスがそのまま利用されます。
一方、HTMLは元のMarkdownファイルとは違うパスに生成されます(OSの一時ディレクトリ内に生成している)。そのため、元のMarkdownファイルから参照していた画像ファイルがHTMLで表示されなくなってしまうのです。

## 画像ファイルのパスを解決する

MarkdownからHTMLを生成するのに [marked](https://github.com/chjj/marked) を使っています。`marked`では`Renderer`というHTMLを出力するオブジェクトのメソッドをオーバーライドしてHTMLの出力をカスタマイズできます。
この機能を利用して、生成後のHTMLの`<img>`タグの`src`属性のパスを書き換えて、元のMarkdownが参照していた画像のパスに置き換えて出力するようにします。そうすれば、HTMLでも画像ファイルが表示されるはずです。

`Renderer`のメソッドを詳細は [こちら](https://github.com/chjj/marked#overriding-renderer-methods)
を参照してください。

`md2html.js`の`md2html`関数で`marked(mdString)`でMarkdwonからHTMLを生成している部分を次のように変更します。
```js
const markedRenderer = new marked.Renderer();
markedRenderer.image = function(href, title, text) {
  if (!isAbsolute(href)) { // 絶対パスでない場合には絶対パスを求める
    href = path.resolve(path.dirname(filePath), href);
  }
  // 実際のHTMLの生成は元のimageメソッドを呼び出す。
  return marked.Renderer.prototype.image.call(this, href, title, text);
}
const content = marked(mdString, {
  renderer: markedRenderer
});
```

また、絶対パスかどうかをチェックする関数も必要なので追加します。
```js
const url = require('url');
function isAbsolute(href) {
  const u = url.parse(href);
  return u.protocol || u.host || path.isAbsolute(u.path);
}
```

ここまでできたら、`npm start`でアプリを起動して、さっきは画像が表示されなかったMarkdwonファイルを表示してみてください。今度は、画像もプレビューできていると思います。

`https://`のようにプロトコルを含むかたちで画像ファイルを参照しているMarkdownファイルでも正しく画像がプレビューできるかも見てみましょう。

これで、画像ファイルを含むMarkdownファイルもプレビューできるようになりました。:v:
