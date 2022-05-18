# NeoModuleを開発する
NeoJukeProは元のプログラムを変更することなく、  
NeoModuleを使用することで再生ソースの追加やあらゆる機能の拡張に対応しています。  
NeoModukeはJavaを用いて誰でも開発することができるようになっています。

## 準備するもの
* JDK 16以降の開発環境
* Maven もしくは Gradle プロジェクト

NeoJukePro本体を依存関係として追加することで開発を始めることができます。
[![](https://jitpack.io/v/nafu-at/NeoJukePro.svg)](https://jitpack.io/#nafu-at/NeoJukePro)

```XML
<repositories>
        <repository>
            <id>dv8tion</id>
            <name>m2-dv8tion</name>
            <url>https://m2.dv8tion.net/releases</url>
        </repository>
	<repository>
	    <id>jitpack.io</id>
	    <url>https://jitpack.io</url>
	</repository>
</repositories>

<dependencies>
	<dependency>
	    <groupId>com.github.nafu-at</groupId>
	    <artifactId>NeoJukePro</artifactId>
	    <version>VERSION</version>
	</dependency>
</dependencies>
```
```gradle
repositories {
        maven { url 'https://m2.dv8tion.net/releases' }
	maven { url 'https://jitpack.io' }
}

dependencies {
        compileOnly 'com.github.nafu-at:NeoJukePro:VERSION'
}
```
Javadocはここから確認することができます。  
https://javadoc.jitpack.io/com/github/nafu-at/NeoJukePro/latest/javadoc/

## 開発する
### module.yaml
作成したJarをNeoModuleとして認識させるには`module.yaml`をリソースフォルダに追加する必要があります。
```yaml
name: "SampleModule"
version: 1.0.0
authors: [NAFU_at]
website: "https://toybox.nafuchoco.page/"
main: "page.nafuchoco.samplemodule.Main"
```

<table>
  <tbody>
    <tr>
      <td style="text-align:center">項目名</td>
      <td style="text-align:center">必須</td>
      <td style="text-align:center">説明</td>
      <td style="text-align:center">設定例</td>
      <td style="text-align:center">備考</td>
    </tr>
    <tr>
      <td>name</td>
      <td><strong>必須</strong></td>
      <td>モジュール名</td>
      <td>name:SampleModule</td>
      <td>
        <ul>
          <li>モジュールのデータフォルダは、このname設定により決定されます。例 : ./modules/(name)</li>
          <li>モジュールのjarファイルのファイル名は、name設定と同一にすることが 推奨されます。例 : 'SampleModule.jar" </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>version</td>
      <td><strong>必須</strong></td>
      <td>バーション</td>
      <td>version: 1.0.0</td>
      <td>
        <ul>
          <li>version設定には、任意の文字列が設定可能です。</li>
          <li>バージョン情報は、「module [モジュール名]」コマンドを実行したときに表示されます。 </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>description</td>
      <td></td>
      <td>説明</td>
      <td>description: サンプル</td>
      <td>
        <ul>
          <li>モジュールが提供している機能の概要を書いてください。</li>
          <li>説明の情報は、「module [モジュール名]」コマンドを実行したときに表示されます。 </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>authors</td>
      <td></td>
      <td>開発者名 </td>
      <td>authors: [NAFU_at, hoge]</td>
      <td>
        <ul>
          <li>開発者名を書いてください。</li>
          <li>開発者名の情報は、「module [モジュール名]」コマンドを実行したときに表示されます。</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>website</td>
      <td></td>
      <td>ウェブサイト</td>
      <td>website: https://example.com</td>
      <td>
        <ul>
          <li>ウェブサイトの情報は、「moduleモジュール名]」のコマンドを実行したときに表示されます。 </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>main</td>
      <td><strong>必須</strong></td>
      <td>メインクラス</td>
      <td>main: com.example.sample.Main</td>
      <td>
        <ul>
          <li>NeoModuleクラスを拡張(extends)したモジュールのメインクラスを記載してください。</li>
          <li>パッケージ名を含めた、メインクラスのフルネームで記載してください。</li>
          <li>例えば、パッケージ名がcom.example.sample で、クラス名がMainなら、com.example.sample.Mainと記載してください。 </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>dependency</td>
      <td></td>
      <td>依存モジュール</td>
      <td>dependency: [HogeHoge, fugafuga]</td>
      <td>
        <ul>
          <li>自分のモジュールを起動するために必要となる、他のモジュールの一覧を記載します。</li>
          <li>他モジュールの“name"設定名で、記載してください。</li>
          <li>ここに設定されたモジュールが見つからない場合は、モジュールの起動でエラーになります。 </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>loadBefore</td>
      <td></td>
      <td>先に起動すべきモジュール</td>
      <td>loadBefore: [HogeHoge, fugafuga]</td>
      <td>
        <ul>
          <li>他モジュールの“name"設定名で、記載してください。</li>
          <li>ここに記載されているモジュールが、自分のモジュールよりも後にロードされるようになります。</li>
          <li>複数のモジュールがloadBefore設定で互いに依存していたとしても、モジュールを起動することができます。 </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>requiredVersion </td>
      <td></td>
      <td>必須バージョン</td>
      <td>required Version: 2.0.0</td>
      <td>
        <ul>
          <li>モジュールを起動するために必要となる、NeoJukeProのバージョンを記載します。</li>
          <li>Semantic Versioning 2.0.0の形式に準拠している必要があります。</li>
          <li>プレリリースバージョンは判定しません。</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

### onEnable()とonDisable() そしてonLoad()
これらメソッドは、モジュールが有効/無効になったときに、NeoJukeProから呼び出しされます。  
onEnable()はモジュールが有効化されたときに呼び出されます。  
onDisable()はモジュールが無効化されたときに呼び出されます。  
onLoad()はモジュールが読み込まれたときに1回だけ呼び出されます。

```Java
public class SaimpleModule extends NeoModule {

    @Override
    public void onLoad() {
        // ロードされたときに行う処理
    }

    @Override
    public void onEnable() {
        // 有効化されたときに行う処理
    }

    @Override
    public void onDisable() {
        // 無効化されたときに行う処理
    }
}
```
https://javadoc.jitpack.io/com/github/nafu-at/NeoJukePro/2.0.0/javadoc/page/nafuchoco/neojukepro/core/module/NeoModule.html

### コマンドの追加
NoeJukeProはモジュールからコマンドを追加することができます。  
コマンドを追加するにはCommandExecutorクラスを拡張(extends)したコマンド実行クラスを作る必要があります。  

```Java
public class SampleCommand extends CommandExecutor {

    public SampleCommand(String name, String... aliases) {
        super(name, aliases);
    }

    @Override
    public void onInvoke(CommandContext context) {
        // コマンドが実行されたときに行う処理
    }

    @Override
    public String getDescription() {
        // コマンドの説明
        return "This is sample command";
    }

    @Override
    public String getHelp() {
        // コマンドの使い方
        return null;
    }

    @Override
    public int getRequiredPerm() {
        // 実行するために必要なコマンド実行権限
        return 0;
    }
```
https://javadoc.jitpack.io/com/github/nafu-at/NeoJukePro/2.0.0/javadoc/page/nafuchoco/neojukepro/core/command/ICommandExecutor.html

作成したコマンド実行クラスはonEnable内などでNeoJukeProに登録する必要があります。
```Java
public class SaimpleModule extends NeoModule {

    @Override
    public void onEnable() {
        registerCommand(new SampleCommand("sample"));
    }
}
```

### 再生ソースを追加する
NoeJukeProはモジュールから再生ソースを追加することもできます。 

https://github.com/nafu-at/Twicas4NJP

## 完成
NeoJukeProが実行されているディレクトリの中に`modules`ディレクトリが生成されます。  
その中に完成したJarファイルを入れることでモジュールとして使用することができます。