## コマンドの使い方

### Playコマンド

**Playコマンドの基本形はコマンドの後ろにURLを指定します。**

```
;;play https://youtu.be/RsOBIlmCHqI
```

**PlayコマンドではYouTubeのプレイリストも指定できます。**

```
;;play https://www.youtube.com/playlist?list=PL1NeGg1woXqlISJkxjgwHKgB8LmR7tk92
```

**Playコマンドで指定できるURLは以下のサービスです。**

- YouTube
- SoundCloud
- BandCamp
- Vimeo
- Twitch
- HTTP
- Local FIle (Botが動作しているサーバー内のファイル)

**PlayコマンドはSearchコマンドで検索した動画を再生する際にも使用します。**

![img](https://nafuchoco.page/wp-content/uploads/2020/07/スクリーンショット-2020-07-15-16.07.00-1024x549.png)

### Searchコマンド

Searchコマンドの基本形はコマンドの後ろに検索したいキーワードを指定します。

```
;;search Cutie Panther
```

検索を実行すると候補が表示されます。  
目的の動画が見つかったらPlayコマンドを使用して検索を終了します。

目的の動画が見つからない場合はページをめくることができます。

```
;;search next
```

また、めくったページを戻すこともできます。

```
;;search prev
```

[![img](https://nafuchoco.page/wp-content/uploads/2020/07/スクリーンショット-2020-07-15-17.08.44-1024x725.jpg)](https://nafuchoco.page/wp-content/uploads/2020/07/スクリーンショット-2020-07-15-17.08.44.jpg)

### Interruptコマンド

**Interruptコマンドの基本形はコマンドの後ろに割り込む位置とURLを指定します。**

```
;;interrupt 3 https://youtu.be/V10UuEWM1k8
```

**InterruptコマンドもPlayコマンド同様プレイリストを指定できます。**   
この場合プレイリストの中身全てが指定されたトラック以降に追加されます。

```
;;interrupt 2 https://www.youtube.com/playlist?list=PLXuGkVLvpfdpcSKTh6BTjqcy3rTOVCoY8
```

### Settingsコマンド

SettingsコマンドはBotのギルド固有の設定を変更できます。

| Setting  | Description                                                  | Value  |
| -------- | ------------------------------------------------------------ | ------ |
| prefix   | Botがメッセージをコマンドとして認識するための接頭辞を設定します。 | String |
| robot    | Botからのメッセージをコマンドとして認識する機能の有効無効を切り替えます。 | Bool   |
| jukebox | キューの最後がYouTube動画の場合、 自動的に関連動画を続けて再生する機能の有効無効を切り替えます。 | Bool   |
| lang | Botが表示するメッセージの言語を設定します。 | String |
| enableSource | 無効化された再生ソースを有効化します。 | String |
| disableSource | 有効化された再生ソースを無効化します。 | String |

**Settingsコマンドの基本形はコマンドの後ろに変更する設定と設定値を指定します。**

```
;;settings prefix !!
;;settings jukebox true
;;settings lang ja_JP
```

接頭辞を忘れてしまった場合や、他のBotと被っていて操作ができない場合は  
接頭辞と同じようにメッセージの先頭にBot宛のメンションを付けると同様に操作可能です。

AutoPlayはBotの設定で関連動画検索機能が有効化されている場合にのみ使用可能です。  
この機能は多くのAPIリソースを消費するため、常時有効化はおすすめしません。

## その他の機能

### Playコマンドメッセージ自動削除

BotにMessageManage権限が付与されている場合は、  
Playコマンドが実行された際に自動的に送信されたPlayコマンドメッセージを削除します。  
Searchコマンドと組み合わせて実行された場合はSearchコマンドも同時に削除します。

### 無人自動退出

ボイスチャンネルにBot以外のユーザーが居なくなった場合、ボイスチャンネルから自動的に退出します。
この時再生中のトラックは一時停止されます。

***

## 高度な使い方
### Module機能

あなたがBotのホストである場合、  
Moduleを追加してBotの挙動を変更したり機能を追加することができます。  
NeoJukeProのモジュールはJavaの知識があればとても簡単に作成することができます。