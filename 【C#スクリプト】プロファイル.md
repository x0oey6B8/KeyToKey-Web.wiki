- [目次](#目次)
- [プロファイルの名前を取得する](#プロファイルの名前を取得する)
- [プロファイルが有効かどうかを取得または設定を行う](#プロファイルが有効かどうかを取得または設定を行う)
  - [値が変わったことを受け取る](#値が変わったことを受け取る)
- [アクティブウィンドウで実行可能かどうか](#アクティブウィンドウで実行可能かどうか)
  - [状態の取得](#状態の取得)
  - [状態が変わったことを受け取る](#状態が変わったことを受け取る)
- [プロファイルを切り替える](#プロファイルを切り替える)
- [プロファイルの自動切り替えの有効無効](#プロファイルの自動切り替えの有効無効)
- [プロファイルやスクリプト間でのデータ共有](#プロファイルやスクリプト間でのデータ共有)
  - [データの追加](#データの追加)
  - [データの取得](#データの取得)
  - [データの削除](#データの削除)
- [プロファイルやスクリプト間でのメッセージの送受信](#プロファイルやスクリプト間でのメッセージの送受信)
  - [送信側](#送信側)
  - [受信側](#受信側)


# 目次

# プロファイルの名前を取得する

```csharp
var name = Profile.Name;
```

# プロファイルが有効かどうかを取得または設定を行う

```csharp
// プロファイルが有効状態だったら
if (Profile.IsEnabled)
{
}


// プロファイルを無効にする
Profile.IsEnabled = false;
```

## 値が変わったことを受け取る

```csharp
Profile.IsEnabledChanged += (sender, newValue) =>
{
    Console.WriteLine(newValue);
};
```

# アクティブウィンドウで実行可能かどうか

## 状態の取得

アクティブウィンドウ上で実行できるかどうかを取得するには `Profile.CanWorkOnActiveWindow` プロパティを使用します。
`Profile.CanWorkOnActiveWindow` はアクティブウィンドウが環境設定の実行許可で設定した条件を満たしている場合にのみ `true` を返します。

```csharp
if (Profile.CanWorkOnActiveWindow)
{
}
```

## 状態が変わったことを受け取る

状態が変わったことを受け取るには `Profile.CanWorkOnActiveWindowChanged` イベントで受け取ることができます。

```csharp
Profile.CanWorkOnActiveWindowChanged += (sender, e) =>
{
};
```

# プロファイルを切り替える

```csharp
Profile.ChangeTo("プロファイル名");
```

# プロファイルの自動切り替えの有効無効

```csharp
// 有効にする
Profile.AutoSwitcher.IsEnabled = true;

// 無効にする
Profile.AutoSwitcher.IsEnabled = false;

// 自動切り替えが有効かどうか
if (Profile.AutoSwitcher.IsEnabled)
{
}
```

# プロファイルやスクリプト間でのデータ共有

データを共有するには、`SharedResource { get; }` プロパティを使用します。
このプロパティは辞書型で文字列をキーにもち、スクリプトやプロファイルを問わず、データを共有することができます。
スクリプトやプロファイルをリロードしてもプロパティが持つ値はクリアされません。

## データの追加

```csharp
var value = "任意の値";
var key = "任意の文字列";

if (!SharedResources.ContainsKey(key))
{
    SharedResources.TryAdd(key, value);
}
```

## データの取得

```csharp
var key = "任意の文字列";

if (SharedResources.ContainsKey(key))
{
    var value = SharedResources[key];
}
```

## データの削除

```csharp
var key = "任意の文字列";

if (SharedResources.ContainsKey(key))
{
    SharedResources.TryRemove(key, out var removedValue);
}
```

# プロファイルやスクリプト間でのメッセージの送受信

`SendBroadcast`メソッドと `ReceiveBroadcast` イベントでスクリプトやプロファイル間でのメッセージの送受信ができます。

## 送信側

例では`int`から Json(`string`)に変換して送信しています。

```csharp
int data = 32// 任意の値

SendBroadcast(channel: "受信側に送る任意の文字列", message: data.ToJson());
```

## 受信側

例では、受信した Json(`string`)から`int`に変換しています。

```csharp
BroadcastReceived += (sender, e) =>
{
    if (e.Channel == "送信側が設定した任意の文字列")
    {
        Console.WriteLine(e.Message.FromJsonTo<int>()); // 32が表示される
    }
};
```