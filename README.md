# 深尾貫太のポートフォリオ

研究、開発、演奏・組織活動を一つのページで紹介する静的Webサイトです。

## ファイル

- `index.html`：文章とページ構造
- `styles.css`：色、文字、余白、画面幅に応じたレイアウト
- `script.js`：日本語・英語表示の切り替え
- `fukao26mus_human_performed_vs_dtm_final.pdf`：主著論文のPDF

## 手元でページを確認する

[GitHub上の `index.html`](https://github.com/cantabile1129/webpage/blob/main/index.html) はコードの閲覧画面です。Webページそのものを表示するURLではありません。

1. このリポジトリをPCに複製するか、GitHubの「Code」→「Download ZIP」から保存して展開します。
2. `index.html` と `styles.css` が同じフォルダにある状態で、PC上の `index.html` をダブルクリックします。ブラウザのアドレスは `file:///.../index.html` の形になります。
3. 編集する場合は、そのフォルダを VS Code で開きます。この試作は静的なHTML/CSSだけなので、表示のためにサーバーやビルド操作は不要です。

`http://localhost:...` は、別途PC上で開発用サーバーを起動した場合のURLです。このページでは必須ではありません。`file:///` も `localhost` も自分のPCでの確認用で、応募先の人には見せられません。

## 公開URL

GitHub Pagesなどで公開すると、ブラウザで見られるURLを用意できます。GitHub Pagesの場合、このリポジトリの「Settings」→「Pages」で公開元を「Deploy from a branch」、ブランチを `main`、フォルダを `/(root)` に設定します。リポジトリ名が `webpage` の場合、公開URLは通常 `https://cantabile1129.github.io/webpage/` です。設定後、実際に開けることを確認してください。

内容の追記や構成変更は、VS CodeのCodex拡張機能でも、このCodexデスクトップアプリでも、同じローカルのリポジトリを対象に依頼できます。VS Codeはコードを見ながら小さく直すときに便利です。

公開先を共有するときは、GitHubのコード閲覧画面ではなくGitHub PagesのURLを使ってください。
