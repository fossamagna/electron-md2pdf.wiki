# GitHub風の出力にする

今のプレビューはHTMLとして正しく出力されていますが、CSSを指定していないので見た目はイマイチです。ありがちです見慣れたGitHub風の見た目にしたいと思います。

## github-markdown-cssを使う

GitHub風の見た目にするCSSは幾つかあるようですが、今回は[github-markdown-css](https://github.com/sindresorhus/github-markdown-css) を使います。`npm` でインストールができるので管理しやすいです。

まずは、`npm`でパッケージをインストールします。
```sh
$ npm install --save github-markdown-css
```

次に、CSSを`template.ect`で`github-markdown-css`のCSSを使えるようにします。以下のように`template.ect`を変更します。
```html
<!doctype html>
<html>
  <head>
    <meta charset="utf-8">
    <title><%= @title %></title>
    <link rel="stylesheet" href="<%= @dirname %>/node_modules/github-markdown-css/github-markdown.css"><!--  GitHub風CSSをインポート -->
    <style><!-- GitHubに合わせてmin-width, max-widthを指定 -->
    .markdown-body {
        min-width: 200px;
        max-width: 790px;
        margin: 0 auto;
        padding: 30px;
    }
    </style>
  </head>
  <body class="markdown-body"><!-- markdown-body クラスを追加 -->
    <%- @content %>
  </body>
</html>
```

ポイントとしては、以下のようにインポートする際には`<%= dirname %>`でアプリ(index.js)のディレクトリを含めて`href`を構成するようにします。
プレビュー用のHTMLはOSの一時ディレクトリに生成されるので、そこからでも解決できるパスを指定する必要があるからです。
```html
<link rel="stylesheet" href="<%= @dirname %>/node_modules/github-markdown-css/github-markdown.css">
```

ここまでできたら、`npm start`でアプリを起動して、Markdownファイルを表示してみましょう。GitHub風な見た目になっているはずです。

さて、コードを含むMarkdownファイルを表示してみましょう。GitHubならコードハイライトされていい感じの見た目にしてくれますが、そうなっていません。せっかくなのでコードハイライトも欲しいですよね。つけてみましょう。

## コードハイライトさせる

コードハイライトさせるには、[highlight.js](https://github.com/isagalaev/highlight.js)を使います。`marked`にはコードブロックをハイライトさせるために関すを指定するオプションがあります。そのオプションに`highlight.js`を指定することでコードハイライトさせます。

詳細は`marked`の[README](https://github.com/chjj/marked#highlight)にも書かれています。

`md2html.js`の`md2html`関数で呼び出している`marked()`関数のオプションに`highlight`プロパティを追加します。
```js
const content = marked(mdString, {
  renderer: markedRenderer,
  highlight: function (code) {
    return require('highlight.js').highlightAuto(code).value;
  }
});
```

こうすると、コードブロック内のコードをハイライトさせるためのHTML(ハイライト用のタグやclassなどを含むHTML)が生成されるようになります。

次に、ハイライト用に出力されたHTMLを実際に装飾するCSSを`template.ect`でインポートするようにします。以下のように`template.ect`を変更します。
```html
<!doctype html>
<html>
  <head>
    <meta charset="utf-8">
    <title><%= @title %></title>
    <link rel="stylesheet" href="<%= @dirname %>/node_modules/github-markdown-css/github-markdown.css">
    <link rel="stylesheet" href="<%= @dirname %>/node_modules/highlight.js/styles/github.css"><!--  GitHub風のコードハイライトのCSSをインポート -->
    <style>
    .markdown-body {
        min-width: 200px;
        max-width: 790px;
        margin: 0 auto;
        padding: 30px;
    }
    </style>
  </head>
  <body class="markdown-body">
    <%- @content %>
  </body>
</html>
```

ここまでできたら、`npm start`でアプリを起動して、Markdownファイルを表示してみましょう。今度はコード部分もハイライトされてよりGitHub風な見た目になっているはずです。 :v:

## おまけのおまけ

GitHub風にプレビューされたMarkdownファイルをPDF出力して確認みてください。プレビューとPDFで見た目が違っていませんか？
特にコードハイライトの部分などは違いがはっきりわかると思います。これは背景がPDFに出力されていないからです。これを解消するにはPDF出力時に背景も出力するように指定します。`printBackground`というオプションがあるので、それを`true`に指定するとPDFにも背景が出力されるようになるはずです。:v::v:
