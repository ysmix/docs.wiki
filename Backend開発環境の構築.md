# はじめに
IntellijでJava＋SpringBoot＋Gradle＋Doma2を使った開発環境構築のページです。

# 開発環境構築手順
## 対象環境
* Windows7、8、10

## 使用するツールやフレームワーク
* 全般：Spring4（簡易化のためSpringBoot使用）
* ビルド：Gradle
* ORM：Doma2

## IntelliJ IDEAのインストール
* https://www.jetbrains.com/idea/
* Gradleのプロジェクトはデフォルトで作成可能。

## JDKのインストール
* http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html
* 1.8をインストールすること。

## MySQLのインストール
* http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html
* 5.7をインストールすること。（5.6でも問題でも可）

## Intellij IDEAの設定
### Lombokを使うための設定
必須ではないが便利なのでインストールしておく。アノテーションプロセッサの有効化も必要。
* メニューから、「File->Settings」で設定を開く。
* PluginsからLombokを検索し、インストールすれば良い。
* 引き続き設定画面で、「Build, Execution, Deployment->Compiler->Annotation Processors」を開く。
* Enable annotation processingにチェックを入れ、有効化する。
### バージョン管理をGitに設定
* メニューから、「VCS->Enable Version Control->Git」で有効化する。
* ※他にもあるかもしれない。
