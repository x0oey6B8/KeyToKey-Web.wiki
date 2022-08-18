# 目次

1. [プロファイルが有効かどうかを取得または設定を行う](#プロファイルが有効かどうかを取得または設定を行う)
1. [アクティブウィンドウで実行可能かどうか](#アクティブウィンドウで実行可能かどうか)
   1. [状態の取得](#状態の取得)
   1. [状態が変わったことを受け取る](#状態が変わったことを受け取る)
1. [プロファイルを切り替える](#プロファイルを切り替える)

# プロファイルが有効かどうかを取得または設定を行う

```csharp
// プロファイルが有効状態だったら
if (IsEnabled)
{
}


// プロファイルを無効にする
IsEnabled = false;
```

## 値が変わったことを受け取る

```csharp
IsEnabledChanged += (sender, newValue) =>
{
    Console.WriteLine(newValue);
};
```

# アクティブウィンドウで実行可能かどうか

## 状態の取得

アクティブウィンドウ上で実行できるかどうかを取得するには `CanWorkOnActiveWindow` プロパティを使用します。
`CanWorkOnActiveWindow` はアクティブウィンドウが環境設定の実行許可で設定した条件を満たしている場合にのみ `true` を返します。

```csharp
if (CanWorkOnActiveWindow)
{
}
```

## 状態が変わったことを受け取る

状態が変わったことを受け取るには `CanWorkOnActiveWindowChanged` イベントで受け取ることができます。

```csharp
CanWorkOnActiveWindowChanged += (sender, e) =>
{
};
```

# プロファイルを切り替える

```csharp
ChangeProfile("プロファイル名");
```
