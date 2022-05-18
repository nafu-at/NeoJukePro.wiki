# はじめる

## 事前準備

### Java実行環境

NeoJukeProを動作させるためにはJavaの実行環境が必要です。  
Java11以降Java SEを入手することはできなくなりました。  
代替手段として[OpenJDK](https://openjdk.java.net/install/)や[Amazon Corretto](https://aws.amazon.com/jp/corretto/)が使用可能です。  
NeoJukeProのすべてのコードはAmazon Corretto 11で動作することを確認しています。

### MySQL or MariaDB

NeoJukeProは幾つかのデータを保管するためにSQLデータベースを使用しています。  
SQLデータベースは[MySQL](https://dev.mysql.com/downloads/)か[MariaDB](https://mariadb.org/download/)から選択することができ、どちらも同様に動作します。  
要件に応じてインストールしてください。

### Discordアカウント

NeoJukeProをDiscordと接続するにはDiscord APIに接続するためのトークンが必要です。  
トークンは[Discord Developer Portal](https://discord.com/developers/docs/intro)から取得することができます。

取得方法はこちらの[サイト](https://dot-blog.jp/news/discord-bot-token/)が参考になります。

**v1.8.0より特権インテントの許可が必要になりました。**  
これは新しいDiscord APIの仕様に対応するための変更が行われたためです。  
現在は暫定的に全てのインテントを有効にする必要があるように設計されていますが  
今後の変更でPresence Intentは不要になる予定です。  
引き続きServer Members Intentは使用するため漏れなく有効にしてください。

**v2.2.0にてPresence Intentが不要になりました。**  
またBypassモードが追加されすべての特権を回避できるようになりました。

### Option: Lavalink

NeoJukeProはLavalinkノードを利用することで音声送信の負荷分散をすることができます。  
多数のサーバーが利用する大規模なBotを運用する場合におすすめです。  
NeoModuleで再生ソースを追加した場合Lavalinkにも同様の変更を行う必要があります。  
NeoModuleが使用可能になった[改造版Lavalink](https://github.com/nafu-at/Lavalink)を配布していますのでそちらをご利用ください。  
Lavalinkの使い方は[公式リポジトリ](https://github.com/Frederikam/Lavalink)をご覧ください。

## 起動する

ダウンロードした`NeoJukePro.jar`をどこかのフォルダに配置してください。  
実行したいフォルダに配置したらコマンドプロンプトやターミナルを起動して  
jarファイルを配置したディレクトリに移動してください。

NeoJukeProは通常のjarファイルを起動する手順で起動できます。

```shell
java -jar NeoJukePro.jar
```

初回起動時には`NeoJukeConfig.yaml`が生成されプログラムは終了します。  
これはNeoJukeProを動作させるための設定を入力するためのファイルです。  
VisualStudio Codeやnano等のテキストエディタを使用してファイルを開きます。  
ファイル内の説明に沿って必要な情報を入力してください。

入力が完了したら上記のコマンドを再度実行することで起動が完了します。

**追加オプション**

もしあなたが開発者として様々な情報を出力するモードで起動したい場合は  
実行コマンドの最後に`debug`オプションを付けることで切り替えることができます。

```shell
java -jar NeoJukePro.jar debug
```

もしあなたが自身のサーバーのみで使用することを意図しており、  
データベースの煩わしいセットアップを回避したい場合は  
実行コマンドの最後に`nodb`オプションを付けることでデータベース無効化モードで起動することができます。
```shell
java -jar NeoJukePro.jar nodb
```

もし特権を回避してBotを運用したい場合は  
実行コマンドの最後に`bypass`オプションを付けることで特権回避モードで起動することができます。
```shell
java -jar NeoJukePro.jar bypass
```

これらの追加オプションは同時に複数を指定することも可能です。
```shell
java -jar NeoJukePro.jar nodb bypass
```

## 追加する

作成したDiscord Botアカウントを任意のサーバーに追加します。  
`INSERT_CLIENT_ID_HERE`をあなたのBotのクライアントIDに置き換えてください。  
パーミッションは特別な理由がない場合、`8192`を推奨しています。

```
https://discord.com/oauth2/authorize?client_id=INSERT_CLIENT_ID_HERE&scope=bot%20applications.commands&permissions=8192
```

作成したURLにアクセスするとBotを追加するためのページが表示されます。  
以降は画面の指示に従ってください。