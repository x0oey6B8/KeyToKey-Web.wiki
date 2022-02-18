## 目次
1. [基本的な仕様](#基本的な仕様)
1. [スクリプトの強制終了](#スクリプトの強制終了)

## 基本的な仕様

C#スクリプトはC#といくつか違いはありますが基本的には一緒です。

### 言語バージョンと拡張子

C#スクリプトの言語バージョンは「8.0」で、スクリプトの拡張子は「.csx」です。

### usingの省略

C#スクリプトでは以下の`usingディレクティブ`の記述を省略することができます。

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

### エントリーポイントの省略

C#スクリプトはエントリーポイントを省略、つまりクラスやMainメソッドを省略してコードを記述していくことが可能です。<br>
HelloWorldは1行で書くことができます。

```csharp
Console.WriteLine("Hello World!");
```



### 記述順序

スクリプト内ではクラスやメソッドの定義が可能で、記述が前後しても呼び出しが可能です。

```csharp
void A() => Console.WriteLine("A Method");
A();
B();
void B() => Console.WriteLine("B Method");
```

### 参照と外部スクリプト

C#スクリプトはアセンブリ（GACやDLL）の参照や他のスクリプトのロードが可能です。<br>
参照を追加するには`#r`ディレクティブを使用します。他のスクリプトをロードするには`#load`ディレクティブを使用します。<br>
`#load`はロードしたスクリプトファイルに定義されてあるクラスやメソッドを呼び出すことが可能になりますが、クラスやメソッドの外に定義されているコードが予め実行されてしまいます。

```csharp
// ・相対パス・絶対パスでの指定が可能です。
// ・DLLやスクリプトのパスはKeyToKeyのディレクトリが基準になります。
// ・GACに登録されているアセンブリはアセンブリ名を指定するだけでOK
// ・GACは「%windir%\assembly」で確認できます。
//--------------------------------------------------------------
// 相対パス
#r "libraries\test.dll"
// GAC
#r "System.Windows.Forms"
// 相対パス
#load "Scripts\aaaa\fuga.csx"  
// 絶対パス
#load "C:\Users\UserName\Desktop\KeyToKey\Scripts\Test.csx"
```

## KeyToKeyの独自仕様について

C#スクリプトではKeyToKey独自のメソッドやプロパティ、イベントが使用できます。<br>
`@this`, `@base`プロパティに実装されているすべてのメンバがまとめられています（`@this`,`@base`は省略可能です）<br>
細かなメンバ等については~~自動生成されたドキュメント~~を参照してください。

```csharp
// @this @base に実装されているすべてのメンバがまとめられています。
@this.Down(Keys.A);
@base.Up(Keys.A);

// @this @base は省略可
Down(Keys.A);
```

## スクリプトの強制終了

後で書きます。

