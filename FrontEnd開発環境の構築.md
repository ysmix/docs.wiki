# はじめに
Visual Studio CodeでVue.jsを使った開発環境構築のページです。

# 開発環境構築手順
## 対象環境
* Windows7、8、10

## 使用するツールやフレームワーク
* Vue.js
[公式サイト](https://jp.vuejs.org/v2/guide/)
* node.js
* npm

## node.jsのインストール
* [公式サイト](https://nodejs.org/ja/) からインストールする。
    * Windows用のインストーラをダウンロードし、nodejsインストールする。npmも同時にインストールされる。
* インストールの確認。（バージョンは最新が入っていれば良い。）
  ```
  > node -v
  > npm --version
  ```

* node.jsのパッケージを動かすためのパス設定
    * npmを利用してパッケージをインストールした場合には、「インストールしたパッケージを検索できるようにパスが設定されている必要がある。
  ```
  npm bin -g
  npmでglobalインストールした際に配置されるパスを確認
  C:\Users\yuusuke\AppData\Roaming\npm
  
  環境変数NODE_PATHに以下を設定
  C:\Users\yuusuke\AppData\Roaming\npm\node_modules
  ```

## Vue.jsのインストール
* vue-cli のインストール
  ```
  npm install -g vue-cli
  ```
* vueプロジェクトの作成
  ```
  vue init webpack web-front-vue
  ※幾つか質問されるがデフォルトでOK
  ```

* デフォルトで動かしてみる
  ```
  cd web-front-vue
  npm install
  npm run dev
  ```

* ブラウザから http://localhost:8080/ でアクセスできれば問題なし。

## Visual Studio Codeのインストール
HTML/CSS/JSの編集、Webサーバーの起動（自動リロード）等が行え、便利に開発することができる。
* [公式サイト](https://code.visualstudio.com/download) からインストールする。

# Visual Studio Code上でVus.jsプロジェクトを開発
* ※後ほど