# NeoJukePro

NeoJukeProはDiscordのための多機能音楽Botプログラムです。  
使いやすく、より高機能なものであるように設計されています。  
このプログラムはJavaの実行環境とSQLデータベースサーバー、  
快適なインターネット接続さえあれば誰でも簡単に使用を開始することができます。

## 動作要項

- [x] Windows, MacOS, Linuxなどの一般的なPC用OS
- [x] Java11以降の実行環境
- [x] MariaDB 5.5以降 若しくは MySQL 5.5以降
- [x] Discordアカウント
    + [x] Presence Intent と Server Members Intentを有効にする必要があります。

## ダウンロード

最新リリースビルドはこちらから[ダウンロード](https://github.com/nafu-at/NeoJukePro/releases/latest)することができます。

## ライセンス

このプログラムのオリジナルソースコードはApache License 2.0に基づき公開しています。

```
    Copyright 2020 NAFU_at.

   Licensed under the Apache License, Version 2.0 (the "License");
   you may not use this file except in compliance with the License.
   You may obtain a copy of the License at

       http://www.apache.org/licenses/LICENSE-2.0

   Unless required by applicable law or agreed to in writing, software
   distributed under the License is distributed on an "AS IS" BASIS,
   WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
   See the License for the specific language governing permissions and
   limitations under the License.
```

## 困ったときは？

まずは同じような事例がすでに発生していないかFAQを参照してください。  
解決法が見つからなかった場合は個別のサポートで解決できる場合があります。  
サポートが必要な場合は[開発者のSNS](https://nijimiss.moe/@nafu_at)にコンタクトするか、  
公開メールアドレスに問題の詳細を添えて送信してください。

## 開発に貢献する

NeoJukeProの開発に貢献したい場合は**develop**ブランチ若しくは**feture**ブランチに基づいてブランチを作成し、同じブランチにPRを作成してください。  
**master**ブランチに対するPRは承認しません。

既にIssueが作成されている場合は取り組む問題に対応するIssueに作業開始の旨を明記する、  
関連するIssueが存在しない場合はIssueを作成してください。  
同一作業の重複回避にご協力よろしくお願いいたします。

コードを編集する場合は元のコードのコードスタイルを変更しないように注意してください。  
インデントはスペース4つで行セパレータはLFです。

### モジュールの開発

NeoJukeProには本体のコードを改変することなく機能を改変できるモジュール機能が実装されています。  
モジュールは基本的なJavaの知識のみで比較的簡単に開発できるように作られています。  
また、Bukkit, Spigotの開発経験があるとより近い感覚で開発することができるはずです。  

開発方法は「[モジュールの開発](../Development-NeoModule)」を参照してください。