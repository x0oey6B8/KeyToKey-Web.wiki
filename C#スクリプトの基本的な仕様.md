# 目次

1. [基本的な仕様](#基本的な仕様)
   1. [言語バージョンと拡張子](#言語バージョンと拡張子)
   1. [usingの省略](#usingの省略)
   1. [エントリーポイントの省略](#エントリーポイントの省略)
   1. [記述順序](#記述順序)
   1. [参照と外部スクリプト](#参照と外部スクリプト)
1. [KeyToKeyの独自仕様](#KeyToKeyの独自仕様)
1. [クラスにKeyToKey専用メンバを実装する](#クラスにKeyToKey専用メンバを実装する)
1. [スクリプトの強制終了](#スクリプトの強制終了)
   1. [強制終了するタイミング](#強制終了するタイミング)
   1. [強制終了の制御](#強制終了の制御)
   1. [注意](#%EF%B8%8F-注意)
1. [変数（KeyToKey）](#変数KeyToKey)

# 基本的な仕様

C#スクリプトは C#といくつか違いはありますが基本的には一緒です。

## 言語バージョンと拡張子

C#スクリプトの言語バージョンは「8.0」で、スクリプトの拡張子は「.csx」です。

## usingの省略

C#スクリプトでは以下の`using`ディレクティブの記述を省略することができます。

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;
using System.Text;
using System.Threading;
using System.Threading.Tasks;
using System.Runtime.InteropServices;
using System.Diagnostics;
using KeyToKey.Plugins;
using KeyToKey.Enums;
```

## エントリーポイントの省略

C#スクリプトはエントリーポイントを省略、つまりクラスや`Main`メソッドを省略してコードを記述していくことが可能です。<br>
HelloWorld は 1 行で書くことができます。

```csharp
Console.WriteLine("Hello World!");
```

## 記述順序

スクリプト内ではクラスやメソッドの定義が可能で、記述が前後しても呼び出しが可能です。

```csharp
void A() => Console.WriteLine("A Method");
A();
B();
void B() => Console.WriteLine("B Method");
```

## 参照と外部スクリプト

C#スクリプトはアセンブリ（GAC や DLL）の参照やスクリプトファイルの読み込みができます。<br>

### パス指定

- DLLやスクリプトのパスはKeyToKeyのディレクトリが基準になります。
- 相対パス・絶対パスでの指定が可能です。

```csharp
// 相対パス
#r "libraries\test.dll"
// GAC
#r "System.Windows.Forms"
// 相対パス
#load "Scripts\aaaa\fuga.csx"
// 絶対パス
#load "C:\Users\UserName\Desktop\KeyToKey\Scripts\Test.csx"
```

### 参照を追加

参照を追加するには#rディレクティブを使用します。<br>
GACに登録されているアセンブリはアセンブリ名を指定するだけでOKです。<br>
GACは`%windir%\assembly`で確認できます。

### スクリプトのロード

スクリプトをロードするには`#load`ディレクティブを使用します。<br>
`#load`はロードしたスクリプトファイルに定義されてあるクラスやメソッドを呼び出すことが可能になりますが、クラスやメソッドの外に定義されているコードが予め実行されます。<br>
例えば以下のように指定すると

```csharp
#load "Scripts\aaaa\fuga.csx"
#load "Scripts\aaaa\hoge.csx"
Console.WriteLine("Hello");
```
次のように実行されます。

1. `fuga.csx`の内容が実行
2. `hoge.csx`の内容が実行
3. `Hello`が出力

## KeyToKeyの独自仕様

C#スクリプトではKeyToKey独自のメソッドやプロパティ、イベントを使用することができます。<br>

```csharp
// @this @base に実装されているすべてのメンバがまとめられています（@this,@baseは省略可能です）
@this.Down(Keys.A);
@base.Up(Keys.A);

// @this @base は省略可
Down(Keys.A);
```

使用方法についてはスクリプトエディタの「ヘルプ」を見てください。
![](https://user-images.githubusercontent.com/13136817/154738583-0875aa69-5710-4034-9f17-ea35a2a9478c.png)

細かい型情報などについては[自動生成されたドキュメント](https://x0oey6b8.github.io/KeyToKey-Web/documents/html/752e9d66-d338-6279-5053-6460fdcd1131.htm)を参照してください。

## クラスにKeyToKey専用メンバを実装する

実装したいクラスに `GlobalsBridge` を継承し、コンストラクタに `IGlobals` のインスタンスを渡します。<br>
`IGlobals` のインスタンスは `@this` や `@base` プロパティで取得できます。

```csharp
var instance = new TestClass(@this);
instance.Tap(Keys.A);

public class TestClass : GlobalsBridge
{
    public TestClass(IGlobals globals) : base(globals)
    {
    }
}
```

クラス外に専用メンバを公開する必要がない場合は、`IGlobals`のインスタンスから専用メンバにアクセスすることもできます。

```csharp
var instance = new TestClass(@this);
instance.DoSomething();

public class TestClass
{
    private readonly IGlobals _globals;

    public TestClass(IGlobals globals)
    {
        _globals = globals;
    }
    
    public void DoSomething()
    {
        _globals.Key.A.Tap();
    }
}
```

## スクリプトの強制終了

C#スクリプトは KeyToKey の状態やその他条件によって強制終了するように作られています。<br>
また、KeyToKey 以外にもスクリプト内部で強制終了することも可能です。<br>
強制終了前には必ず `Disposing` イベントが発生します。

### 強制終了するタイミング

C#スクリプトは以下の条件、タイミングで強制終了します。

- プロファイルが無効状態になった時
- アクティブウィンドウが実行できないウィンドウだった場合
- プロファイルを再読込した時
- マクロ割り当ての設定で「トリガーを離したときに実行中のマクロを終了させる」が有効になっていた場合、トグルモードが有効になっている場合はトリガーを再度押した時

### 強制終了の制御

強制終了は基本的に KeyToKey が条件に従って行いますが、スクリプト内部から強制終了させることも可能です。

```csharp
// スクリプトから強制終了を行います。
Abort();
```

一部条件の強制終了は無効にすることができます。

```csharp
// KeyToKey（プロファイル）が無効になったときの強制終了を無効にします（デフォルトはtrue）
ScriptConfig.AbortWhenDisabled = false;

// 実行できないウィンドウになった時の強制終了を無効にします（デフォルトはtrue）
ScriptConfig.AbortWhenUnavailableProcess = false;
```

なお、[スタートアップマクロ](https://github.com/x0oey6B8/KeyToKey-Web/wiki/%E3%83%97%E3%83%AD%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E8%AA%AD%E3%81%BF%E8%BE%BC%E3%81%BF%E6%99%82%E3%81%AB%E3%83%9E%E3%82%AF%E3%83%AD%E3%82%92%E5%AE%9F%E8%A1%8C)のオプションで `KeyToKeyの有効無効` をオフにした場合は`ScriptConfig.AbortWhenDisabled`が`false`に設定されます。<br>
また、`実行許可`をオフにした場合は`ScriptConfig.AbortWhenUnavailableProcess`が`false`に設定されます。

### ⚠️ 注意

強制終了は実行中のスクリプトを終了させることができますが、スクリプト内でスレッドを生成していた場合そのスレッドは KeyToKey によって強制終了されることはありません。<br>
もしスレッドを生成している場合は適切な解放処理を行う必要があります。


## 変数（KeyToKey）

C#スクリプトは基本的にマクロの枠組みで実行されるためKeyToKey側の変数にアクセスすることが出来ます。<br>
例えば以下のようにアクションマクロ内で拡張スクリプトて定義したアクションを実行した場合、スクリプト側からアクションマクロの[ローカル変数](https://github.com/x0oey6B8/KeyToKey-Web/wiki/%E5%A4%89%E6%95%B0%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)にアクセス出来ます。

![image](https://user-images.githubusercontent.com/13136817/164975158-d4123378-e4ba-4c26-b8c6-83c09eaa93bf.png)

```csharp
[Action]
void 拡張スクリプトのアクション()
{
    // 実行元のマクロ内の変数の値を取得する
    var value =  LocalVariables["$変数名"];
    
    // 実行元のマクロ内の変数に値を設定する
    LocalVariables["$変数名"] = 123;
}
```