# 目次

1. [トリガーとは](#トリガーとは)
1. [修飾入力とは](#修飾入力とは)
1. [トリガー](#トリガー)
   1. [トリガーの値を取得する](#トリガーの値を取得する)
   1. [トリガーが押されているかどうか](#トリガーが押されているかどうか)
   1. [指定した値がトリガーかどうか](#指定した値がトリガーかどうか)
1. [修飾入力](#修飾入力)
   1. [修飾入力の値を調べる](#修飾入力の値を調べる)
   1. [修飾入力が押されているかどうか](#修飾入力が押されているかどうか)

# トリガーとは

マクロの実行する入力（キー、マウスのボタン、コントロラーのボタンやスティック）をまとめてトリガーと呼びます。

# 修飾入力とは

トリガーと併用する入力（キー、マウスのボタン、コントロラーのボタンやスティック）をまとめて修飾入力と呼びます。

# トリガー

## トリガーの値を取得する

```csharp
// トリガーの値はobject型で実態はKeys型かControllerButtons型です。
if (Trigger.Value is Keys key)
{
    Console.WriteLine(key);
}
else if (Trigger.Value is ControllerButtons button)
{
    Console.WriteLine(button);
}
```

## トリガーが押されているかどうか

```csharp
if (Trigger.IsPressed)
{
    Console.WriteLine("押されています");
}
else
{
    Console.WriteLine("離されています");
}
```

## 指定した値がトリガーかどうか

```csharp
if (IsTrigger(Keys.A))
{
}

if (IsTrigger(ControllerButtons.DPadDown))
{
}
```

# 修飾入力

## 修飾入力の値を調べる

```csharp
foreach (var input in Modifier.Inputs)
{
    // 値がKeys型かControllerButtons型にキャストできるかどうかを調べる
    if (input is Keys key)
    {
        Console.WriteLine(key);
    }
    else if (input is ControllerButtons button)
    {
        Console.WriteLine(button);
    }
}
```

## 修飾入力が押されているかどうか

```csharp
if (Modifier.IsPressed)
{
    Console.WriteLine("押されています");
}
else
{
    Console.WriteLine("離されています");
}
```
