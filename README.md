# ティア表メーカー

画像に名前を付けてランク分けできる、共同編集対応のティア表ツールです。

## セットアップ
1. [Firebaseコンソール](https://console.firebase.google.com/)でプロジェクトを作成する
2. 「Authentication」で「匿名」ログインを有効にする
3. 「Firestore Database」を作成し、「ルール」に `firestore.rules` の内容を貼って公開する
4. 「プロジェクトの設定」でウェブアプリを追加し、表示された値を `firebase-config.js` に入れる
5. このフォルダの中身をGitHubのリポジトリにアップロードする
6. リポジトリの Settings → Pages で「Deploy from a branch」、`main` と `/ (root)` を選んで保存する
7. Authentication の「承認済みドメイン」に `ユーザー名.github.io` を追加する

## 注意
- ページのURLを知っている人は、誰でも閲覧・編集・削除ができます。
- 画像は240pxの正方形に縮小して Firestore に保存します。無料枠には上限があります。
