
### ⚠️ このページはC#スクリプトでマウスジェスチャーを実行する方法について解説しています。⚠️ 

## 目次

1. [概要](#概要)
1. [準備](#準備)
1. [ジェスチャーの実行](#ジェスチャーの実行)
1. [スクリプトの解説](#スクリプトの解説)
1. [MouseGesture クラスのオプション](#MouseGestureクラスのオプション)
1. [GestureDefitionGroup クラスのオプション](#GestureDefitionGroupクラスのオプション)
1. [GestureDefinition クラス](#GestureDefinitionクラス)
1. [開始トリガーを複数設定する](#開始トリガーを複数設定する)
1. [コントローラーを開始トリガーに使う](#コントローラーを開始トリガーに使う)
1. [ジェスチャーの認識結果を取得する](#ジェスチャーの認識結果を取得する)

## 概要

マウスジェスチャーとはマウスが特定のパターンの動きをすることでそのパターンに設定されている処理を実行させることができる機能です。<br>

## 準備

マウスジェスチャーを実行するための事前準備を行います。<br>
以下のファイルをダウンロード／展開します。<br>

[MouseGesture.zip](https://github.com/x0oey6B8/KeyToKey-Web/files/8457808/MouseGesture.zip)

展開したフォルダの中にある「GesturePatterns」フォルダを KeyToKey のフォルダに入れます。<br>
「GesturePatterns」には「特定のパターン」の設定ファイルが入っています。<br>
中身は編集ウィンドウの「ジェスチャーパターンの作成」から確認できます。<br>

![1](https://user-images.githubusercontent.com/13136817/162592695-53cd5cfc-6f7b-4536-a6db-89c85bfd9548.png)

次に新しい C#スクリプトを作成し下記のスクリプトをコピペして保存します。（スクリプトの細かい部分は後で解説します）<br>
あとは[スタートアップスクリプト](https://github.com/x0oey6B8/KeyToKey-Web/wiki/%E3%83%97%E3%83%AD%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E8%AA%AD%E3%81%BF%E8%BE%BC%E3%81%BF%E6%99%82%E3%81%AB%E3%83%9E%E3%82%AF%E3%83%AD%E3%82%92%E5%AE%9F%E8%A1%8C)などを使用してC#スクリプトを実行するとマウスジェスチャーの準備は終了です。<br>
マウスジェスチャーの挙動の説明については次の項へ。

```csharp
// マウスジェスチャーの基本的な機能を提供するクラスをインスタンス化します。
var gesture = new MouseGesture(@this, new[]
{
    // ジェスチャーグループはジェスチャーの開始キーと各ジェスチャーの定義配列を指定します。
    new GestureDefitionGroup(Keys.RButton, new[]
    {
        // 各定義はジェスチャーパターンの名前とジェスチャーが入力されたときに実行するコールバックメソッドを指定します。
        new GestureDefition("up", Up),
        new GestureDefition("down", Down),
        new GestureDefition("left", Left),
        new GestureDefition("right", Right),
        new GestureDefition("z", Z),
    })
})
{
    CanWork = () => CanWorkOnActiveWindow,
    ShowOutputResultInfo = false,
    DeadZone = 100.0
};

// スクリプトがすぐに終了しないように待機する
Wait();

// ------------------------------------------------
// ジェスチャーの入力があったときの実行するメソッド
// ------------------------------------------------

void Up()
{
    Console.WriteLine("Upが実行されました。");
}

void Down()
{
    Console.WriteLine("Downが実行されました。");
}

void Left()
{
    Console.WriteLine("Leftが実行されました。");
}

void Right()
{
    Console.WriteLine("Rightが実行されました。");
}

void Z()
{
    Console.WriteLine("Zが実行されました。");
}
```

## ジェスチャーの実行

マウスジェスチャーの実行ステップは 3 つあります。

1. ジェスチャーの開始トリガーを押す。
1. マウスで特定のパターンの動きを行う。
1. 開始トリガーを離してパターンの認識を行いそのパターン用の処理を実行する。

前項のスクリプトの設定ではマウスの右ボタンが開始トリガーです。<br>
マウスの右ボタンに設定した挙動は以下のとおりです。<br>

- マウスを上に移動させると Up メソッドが実行されコンソールに「Up が実行されました」と表示されます。
- マウスを下に移動させると Down メソッドが実行されコンソールに「Down が実行されました」と表示されます。
- マウスを左に移動させると Left メソッドが実行されコンソールに「Left が実行されました」と表示されます。
- マウスを右に移動させると Right メソッドが実行されコンソールに「Right が実行されました」と表示されます。
- Z を描くと Z メソッドが実行されコンソールに「Z が実行されました」と表示されます。

## スクリプトの解説

はじめにマウスジェスチャーのコアとなるクラスをインスタンス化します。<br>
`MouseGesture`クラスをインスタンス化した時点でマウスジェスチャーの開始トリガーの入力受付が始まります。<br>
第一引数には`@this`を与えます。<br>
第二引数には`GestureDefitionGroup`クラスの配列を与えます。<br>

```csharp
var gesture = new MouseGesture(@this, new[]
{

});
```

`GestureDefitionGroup`にはジェスチャーの開始トリガーとなるキーと`GestureDefition`の配列を指定します。<br>
`GestureDefition` にはジェスチャーパターンの名前とそのパターンの入力があった場合に実行するコールバックメソッドを指定します。<br>

```csharp
new GestureDefitionGroup(Keys.RButton, new[]
{
    new GestureDefition("up", Up),
    new GestureDefition("down", Down),
    new GestureDefition("left", Left),
    new GestureDefition("right", Right),
    new GestureDefition("z", Z),
}),
```

```csharp
void Up()
{
    Console.WriteLine("Upが実行されました。");
}

void Down()
{
    Console.WriteLine("Downが実行されました。");
}

void Left()
{
    Console.WriteLine("Leftが実行されました。");
}

void Right()
{
    Console.WriteLine("Rightが実行されました。");
}

void Z()
{
    Console.WriteLine("Zが実行されました。");
}
```

## `MouseGesture`クラスのオプション

```csharp
var gesture = new MouseGesture(@this, new[]
{
})
{
    CanWork = () => CanWorkOnActiveWindow,
    ShowOutputResultInfo = false,
    DeadZone = 100.0
};
```

### CanWork

ジェスチャーが実行できるかどうかを設定できます。

### ShowOutputResultInfo

コンソールにジェスチャーの認識結果を表示します。

### DeadZone

ジェスチャーが実行されない距離です。

## `GestureDefitionGroup`クラスのオプション

```csharp
var gesture = new MouseGesture(@this, new[]
{
    new GestureDefitionGroup(Keys.RButton, new[]
    {
    })
    {
        KeyCancel = false,
    }
})
```

### KeyCancel

トリガーとなる入力をキャンセルします（キー／マウスのみ）

## `GestureDefinition`クラス

第 3 引数の`probability`には認識結果の類似度のしきい値を設定することが出来ます。

```csharp
new GestureDefition("up", Up, probability: 0.8)
```

第 4 引数の`canCallback`にはコールバックの実行条件を指定することが出来ます。

```csharp
new GestureDefition("up", Up, probability: 0.8, canCallback: () => IsPressed(Keys.LShiftKey))
```

## 開始トリガーを複数設定する

`GestureDefinitionGroup`を複数指定することで複数の開始トリガー＋トリガー用のパターン処理を行うことも可能です。<br>
⚠️ 複数同時にジェスチャーを実行することは出来ません。

```csharp
var gesture = new MouseGesture(@this, new[]
{
    // マウスの右ボタンのジェスチャー
    new GestureDefitionGroup(Keys.RButton, new[]
    {
        new GestureDefition("up", () => Console.WriteLine("[RButton]Up")),
    }),
    // マウスの中ボタンのジェスチャー
    new GestureDefitionGroup(Keys.MButton, new[]
    {
        new GestureDefition("up", () => Console.WriteLine("[MButton]Up")),
    }),
});
```

## コントローラーを開始トリガーに使う

上記のサンプルはすべて Keys を使いましたが、ControllerButtons を設定することも可能です。<br>

```csharp
var gesture = new MouseGesture(@this, new[]
{
    // コントローラーの十字キー下を設定
    new GestureDefitionGroup(ControllerButtons.DPadDown, new[]
    {
        new GestureDefition("up", () => Console.WriteLine("Up")),
    })
});
```

## ジェスチャーの認識結果を取得する

`gesture.ShowOutputResultInfo`を`true`に設定するとコンソールに認識結果が表示されます。<br>
`gesture.LastGestureRecognitionResult`は最後に行った認識の結果を取得します。<br>

```csharp
var gesture = new MouseGesture(@this, new[]
{

})
{
    // コンソールに認識結果を表示します。
    ShowOutputResultInfo = true
};

// 最後の認識結果を取得します。
var result = gesture.LastGestureRecognitionResult;
```
