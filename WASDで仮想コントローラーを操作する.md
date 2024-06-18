# 目次

1. [概要](#概要)
    1. [関連リンク](#関連リンク)
1. [導入前に](#導入前に)
1. [導入](#導入)
    1. [補足](#補足)
1. [引数](#引数)
1. [XInput以外の入力](#XInput以外の入力)
    1. [カスタムクラスと実行](#カスタムクラスと実行)
        1. [カスタムコード](#カスタムコード)

# 概要

キーボードのWASDで仮想コントローラーのスティック、もしくは、十字キーを8方向に操作する方法（マクロ）を説明します。<br>
なお、ここでは方法では仮想XInputコントローラーを使用しますが、それ以外のコントローラーを使用する場合は、[XInput以外の入力](#XInput以外の入力)をご覧ください。<br>

⚠️ 仮想XInputコントローラーのインストールを終え、デバイスを有効にしていることが前提として説明します。

### 関連リンク

* [拡張スクリプト](https://github.com/x0oey6B8/KeyToKey-Web/wiki/%E6%8B%A1%E5%BC%B5%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%97%E3%83%88)
* [スタートアップマクロ](https://github.com/x0oey6B8/KeyToKey-Web/wiki/%E3%83%97%E3%83%AD%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E8%AA%AD%E3%81%BF%E8%BE%BC%E3%81%BF%E6%99%82%E3%81%AB%E3%83%9E%E3%82%AF%E3%83%AD%E3%82%92%E5%AE%9F%E8%A1%8C)
* [[仮想コントローラーとマッピングに関する設定や注意事項]]
* [ショートカットキー](https://github.com/x0oey6B8/KeyToKey-Web/wiki/%E3%82%B7%E3%83%A7%E3%83%BC%E3%83%88%E3%82%AB%E3%83%83%E3%83%88%E3%82%92%E8%A8%AD%E5%AE%9A%E3%81%99%E3%82%8B)
* [特定のアプリでのみ実行を許可](https://github.com/x0oey6B8/KeyToKey-Web/wiki/KeyToKey%E3%81%8C%E5%8B%95%E4%BD%9C%E3%81%99%E3%82%8B%E3%82%A2%E3%83%97%E3%83%AA%EF%BC%88%E3%83%97%E3%83%AD%E3%82%BB%E3%82%B9%EF%BC%89%E3%82%92%E5%88%B6%E9%99%90%E3%81%99%E3%82%8B)

# 導入前に

仮想コントローラーのマッピングを使用している場合、マッピング機能に入力を上書きされる可能性があるため、マッピングの設定からスティックもしくは十字キーのマッピングを無効にしてください。

# 導入

1. [WASD.zip](https://github.com/x0oey6B8/KeyToKey-Web/files/8570656/WASD.zip)をダウンロード／展開します。
2. 展開したフォルダの中にある`Utilities`フォルダをKeyToKeyのフォルダにある`Scripts`に入れます。
3. 操作を実行したいプロファイルの`__extension.csx`に以下のコードを一番上の行に追加して保存します（ファイルがどこにあるのかわからない方は[こちら](https://github.com/x0oey6B8/KeyToKey-Web/wiki/%E6%8B%A1%E5%BC%B5%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%97%E3%83%88#%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%97%E3%83%88%E3%82%92%E6%9B%B8%E3%81%8F%E5%A0%B4%E6%89%80)を見てください）<br>
```csharp
#load "Scripts\Utilities\WASD.csx"
```
4. すると**スティックと十字キーを操作するためのマクロ**が2つ追加されるので[スタートアップマクロ](https://github.com/x0oey6B8/KeyToKey-Web/wiki/%E3%83%97%E3%83%AD%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E8%AA%AD%E3%81%BF%E8%BE%BC%E3%81%BF%E6%99%82%E3%81%AB%E3%83%9E%E3%82%AF%E3%83%AD%E3%82%92%E5%AE%9F%E8%A1%8C)を使用して実行します。

### 補足

マクロはプロファイルを無効にしても、実行できないウィンドウ上であっても、マクロ自体は停止しません<br>
しかし仮想コントローラーの入力は発生しないように設定されているのでプロファイルを無効にする[ショートカットキー](https://github.com/x0oey6B8/KeyToKey-Web/wiki/%E3%82%B7%E3%83%A7%E3%83%BC%E3%83%88%E3%82%AB%E3%83%83%E3%83%88%E3%82%92%E8%A8%AD%E5%AE%9A%E3%81%99%E3%82%8B)や[特定のアプリでのみ実行を許可](https://github.com/x0oey6B8/KeyToKey-Web/wiki/KeyToKey%E3%81%8C%E5%8B%95%E4%BD%9C%E3%81%99%E3%82%8B%E3%82%A2%E3%83%97%E3%83%AA%EF%BC%88%E3%83%97%E3%83%AD%E3%82%BB%E3%82%B9%EF%BC%89%E3%82%92%E5%88%B6%E9%99%90%E3%81%99%E3%82%8B)を設定しておいてください。

# 引数

| 設定       | 説明 |
| ---------- | ---- |
| 番号       |  0～3の仮想XInputのデバイス番号を指定します   |
| 使用するスティック |  `True`で左スティック、`False`で右スティックを使用します    |
| WASD       | 初期値のWASDを変えることで好きなキーを使用できます     |

![image](https://user-images.githubusercontent.com/13136817/165486725-44383281-da50-418c-a788-868637dc7ab0.png)

# XInput以外の入力

仮想XInputコントローラー以外の仮想コントローラーを操作する方法について解説します。<br>
ただし`C#`の知識が必要になりますのでご了承ください。<br>
[WASD.zip](https://github.com/x0oey6B8/KeyToKey-Web/files/8570656/WASD.zip)が導入されれていることが前提となりますので、まだの方は[導入](#導入)を御覧ください。<br>

## カスタムクラスと実行

ここではカスタムクラスを定義し、WASDの入力方向に対して処理を実行する方法を下記のコードを使って説明します。<br>
また、今回の例ではDualShock4の左スティックをWASDで操作するコードを例を紹介します。<br>
<br>
はじめに `#load scripts\Utilities\WASD.csx`でコアとなる`WASD`クラスを使用できる状態にします。<br>
`WASD`クラスはWASDを入力したときに各方向に対して任意の処理を行うことができます。<br>
`WASDでDualShock4の左スティックを操作`クラスを定義し、`WASD`クラスを継承します。<br>
派生クラスでは各入力メソッドを`override`し、DualShock4のスティック操作の入力を記述します。<br>
最後に、クラスをインスタンス化し`Start`を実行することでWASDの入力方向にDualShock4の左スティックを入力することができます。<br>

### カスタムコード
```csharp
// ファイルの一番先頭に書きます
#load "scripts\Utilities\WASD.csx"

// 下記に定義したDualShock4の左スティックを操作するクラスをインスタンス化
var wasd = new WASDでDualShock4の左スティックを操作(@this);

// wasdで入力できるようにする
wasd.Start();

// スクリプトが終了しないように待つ
Wait();


// カスタムクラス
public class WASDでDualShock4の左スティックを操作 : WASD
{
    // コンストラクタ
    public WASDでDualShock4の左スティックを操作(IGlobals g) : base(g)
    {
    }

    // 何も押されてない場合
    protected override void Neutral()
    {
        DualShock4.LeftStick.Neutralize();
    }

    // Wが押された場合
    protected override void Up()
    {
        DualShock4.LeftStick.Up();
    }

    // Aが押された場合
    protected override void Left()
    {
        DualShock4.LeftStick.Left();
    }

    // Sが押された場合
    protected override void Down()
    {
        DualShock4.LeftStick.Down();
    }

    // Dが押された場合
    protected override void Right()
    {
        DualShock4.LeftStick.Right();
    }
    
    // S,Aが押された場合
    protected override void DownLeft()
    {
        DualShock4.LeftStick.DownLeft();
    }

    // S,Dが押された場合
    protected override void DownRight()
    {
        DualShock4.LeftStick.DownRight();
    }

    // W,Aが押された場合
    protected override void UpLeft()
    {
        DualShock4.LeftStick.UpLeft();
    }

    // W,Dが押された場合
    protected override void UpRight()
    {
        DualShock4.LeftStick.UpRight();
    }
}

```



