# 目次

1. [基本](#vJoyの基本)
   1. [vJoyがインストールされているかどうかを取得](#vJoyがインストールされているかどうかを取得)
   1. [vJoyのデバイスを取得](#vJoyのデバイスを取得)
   1. [デバイスの接続と接続解除および接続状態の取得](#デバイスの接続と接続解除および接続状態の取得)
   1. [vJoyの操作](#vJoyの操作)
1. [マッピングの停止と再開](#マッピングの停止と再開)
   1. [マッピング機能を使っている場合](#マッピング機能を使っている場合)
   1. [Mappingプロパティ](#Mappingプロパティ)
   1. [マッピングの状態取得](#マッピングの状態取得)
1. [ボタンの操作](#ボタンの操作)
1. [スティックの操作](#スティックの操作)
1. [トリガーの操作](#トリガーの操作)
1. [十字キーの操作](#十字キーの操作)

# 基本

`vJoy`プロパティからvJoyのデバイスの操作を行うことができます。

## vJoyがインストールされているかどうかを取得

> **警告**
> プロパティを参照するごとにメモリリークが発生するので何度も参照する場合は注意してください。

```csharp
if (vJoy.IsInstalled)
{

}
```

## vJoyのデバイスを取得

デバイスを取得するには `vJoy.GetDevice` メソッドを使用するか、`vJoy.PrimaryDevice`プロパティを使用します。<br>
`GetDevice()`には vJoyの設定で有効になっているデバイス番号をメソッドに渡すことでデバイスを取得することができます。<br>
`PrimaryDevice` は「アプリケーションの設定」の「マッピングやアクション等で使用するvJoyのデバイス番号」に設定しているデバイスを取得します。

```csharp
// 1～16
var device = vJoy.GetDevice(index: 1);

// アプリケーションの設定で指定された番号のデバイス
var device = vJoy.PrimaryDevice;
```

## デバイスの接続と接続解除および接続状態の取得

デバイスの接続は基本的に「アプリケーションの設定」から行いますが C#スクリプトから接続することもできます。<br>
ただし接続状態の変更はKeyToKey全体に影響及ぼすためなるべく C#スクリプトでの変更は避けてください。

```csharp
var device = vJoy.PrimaryDevice;

// 接続されているかどうか
if (!device.IsConnected)
{
    // 接続
    device.Connect();
}

// 接続解除
device.Disconnect();

```

## vJoyの操作

vJoyデバイスの操作を行う方法は以下の二種類があります。<br>

| プロパティ名  | 説明                                               |
| ------------- | -------------------------------------------------- |
| `Raw`         | ボタンの番号やスティック等を直接指定して操作を行う |
| `WithMapping` | マッピングの設定を介して操作を行う                 |

```csharp
/*
    Rawプロパティはボタンやスティックを直接指定して操作します。
*/

// ボタン1を押す
device.Raw.Button1.Down(50);
// 離す
device.Raw.Button1.Up(10);

// 50%入力
device.Raw.RotationZ.Value = 0.5;


/*
    WithMappingプロパティはマッピングの設定を介して操作します。
*/

// マッピングの設定でAボタンに割り当てられているボタンを押す
device.WithMapping.A.Down(10);
// 離す
device.WithMapping.A.Up(10);

// 90度に80%入力
device.WithMapping.LeftStick.SetValueByAngle(angle: 90, 0.8);
```

# マッピングの停止と再開

## マッピング機能を使っている場合

vJoyを操作するにはマッピング機能が vJoyの状態を上書きしてしまうのを事前に防ぐ必要がります。<br>
操作する前にマッピングの停止を行い、操作し終わった後マッピングを再開させてください。<br>

## Mappingプロパティ

`WithMapping`プロパティが持つボタンやスティック、トリガー、十字キーといったプロパティはすべて `Mapping`プロパティを保有しておりマッピングの停止と再開は`Mapping`プロパテから行います。

```csharp
var device = vJoy.PrimaryDevice;

// マッピングの停止
device.WithMapping.A.Mapping.Suspend();

// マッピングの再開
device.WithMapping.A.Mapping.Resume();


// マッピングを操作する対象
var mappings = new List<IMapping>
{
    device.WithMapping.A.Mapping,
    device.WithMapping.B.Mapping,
    device.WithMapping.Dpad.Mapping,
    device.WithMapping.LeftStick.Mapping
};

// マッピングの停止
mappings.ForEach(mapping => mapping.Suspend());

//マッピングの再開
mappings.ForEach(mapping => mapping.Resume());
```

## マッピングの状態取得

```csharp
// マッピングが有効かどうか
if (device.WithMapping.A.Mapping.IsEnabled)
{
}

// マッピングが自身によって停止されらているかどうか
if (device.WithMapping.A.Mapping.IsSuspendedByMyself)
{
}
```

# ボタンの操作

## Raw

```csharp
var device = vJoy.PrimaryDevice;

// ボタン1を押して10ミリ秒待機
device.Raw.Button1.Down(waitTimeAfterDown: 10);

// ボタン1を離して50ミリ秒待機
device.Raw.Button1.Up(waitTimeAfterUp: 50);

// ボタン1を押して10ミリ秒待機、離して50ミリ秒待機
device.Raw.Button1.Tap(waitTimeAfterDown: 50, waitTimeAfterUp: 50);
```

## WithMapping

```csharp
var device = vJoy.PrimaryDevice;

// Aに割り当てられているボタンを押して10ミリ秒待機
device.WithMapping.A.Down(waitTimeAfterDown: 10);

// Aに割り当てられているボタンを離して50ミリ秒待機
device.WithMapping.A.Up(waitTimeAfterUp: 50);

// Aに割り当てられているボタンを押して10ミリ秒待機、離して50ミリ秒待機
device.WithMapping.A.Tap(waitTimeAfterDown: 50, waitTimeAfterUp: 50);
```

# スティックの操作

## Raw

```csharp
var device = vJoy.PrimaryDevice;

/*
    値: [左／上]0.0 ～ [ニュートラル]0.5 ～ [右／下]1.0
*/

// 左もしくは上
device.Raw.X.Value = 0.0;

// ニュートラル
device.Raw.X.Value = 0.5;

// 右もしくは下
device.Raw.X.Value = 1.0;


device.Raw.Y.Value = 0.5;
device.Raw.Z.Value = 0.5;
device.Raw.RotationX.Value = 0.5;
device.Raw.RotationY.Value = 0.5;
device.Raw.RotationZ.Value = 0.5;
```

## WithMapping

```csharp
var device = vJoy.PrimaryDevice;

// [左／上]-1.0 ～ [ニュートラル]0.0 ～ [右／下]1.0
device.WithMapping.LeftStick.SetValue(horizontal: 1.0, vertical: 0.0);

// 90度に75%入力
device.WithMapping.LeftStick.SetValueByAngle(angle: 90, radius: 0.75);

// 右に100%入力
device.WithMapping.RightStick.SetDirection(StickDirections.Right, radius: 1.0);

// 入力をニュートラルにする
device.WithMapping.RightStick.Neutral();
```

# トリガーの操作

## Raw

DirectInputにおけるトリガーは特定の軸（スティック）もしくはボタンであるため「スティックの操作」もしくは「ボタンの操作」を参照してください。

## WithMapping

```csharp
var device = vJoy.PrimaryDevice;

// 0.0～1.0
device.WithMapping.LeftTrigger.Value = 0.0;
device.WithMapping.LeftTrigger.Value = 1.0;
```

# 十字キーの操作

## Raw

```csharp
var device = vJoy.PrimaryDevice;

// 十字キーを上に設定
device.Raw.Dpad.Direction = DpadDirections.Up;

// ニュートラル
device.Raw.Dpad.Direction = DpadDirections.Neutral;

// [-1]ニュートラル [上]0 [右上]1 [右]2 [右下]3 [下]4 [左下]5 [左]6 [左上]7
device.Raw.Dpad.DirectionNumber = 0;
```

## WithMapping

```csharp
var device = vJoy.PrimaryDevice;

// 十字キーを上に設定
device.WithMapping.Dpad.Direction = DpadDirections.Up;

// ニュートラル
device.WithMapping.Dpad.Direction = DpadDirections.Neutral;

// [-1]ニュートラル [上]0 [右上]1 [右]2 [右下]3 [下]4 [左下]5 [左]6 [左上]7
device.WithMapping.Dpad.DirectionNumber = 0;
```
