## 目次

1. [概要](#概要)
    1. [関連リンク](#関連リンク)
1. [導入](#導入)
1. [引数](#引数)
1. [補足](#補足)

## 概要

キーボードで仮想XInputコントローラーのスティックと十字キーを操作する方法（マクロ）を説明します。<br>
この方法では上下左右の4方向だけでなく斜め入力を含めた8方向に対応します。<br>

⚠️ 仮想XInputコントローラーのインストールを終え、デバイスを有効にしていることが前提として説明します。

### 関連リンク

* [拡張スクリプト](https://github.com/x0oey6B8/KeyToKey-Web/wiki/%E6%8B%A1%E5%BC%B5%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%97%E3%83%88)
* [スタートアップマクロ](https://github.com/x0oey6B8/KeyToKey-Web/wiki/%E3%83%97%E3%83%AD%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E8%AA%AD%E3%81%BF%E8%BE%BC%E3%81%BF%E6%99%82%E3%81%AB%E3%83%9E%E3%82%AF%E3%83%AD%E3%82%92%E5%AE%9F%E8%A1%8C)
* [[仮想コントローラーとマッピングに関する設定や注意事項]]
* [ショートカットキー](https://github.com/x0oey6B8/KeyToKey-Web/wiki/%E3%82%B7%E3%83%A7%E3%83%BC%E3%83%88%E3%82%AB%E3%83%83%E3%83%88%E3%82%92%E8%A8%AD%E5%AE%9A%E3%81%99%E3%82%8B)
* [特定のアプリでのみ実行を許可](https://github.com/x0oey6B8/KeyToKey-Web/wiki/KeyToKey%E3%81%8C%E5%8B%95%E4%BD%9C%E3%81%99%E3%82%8B%E3%82%A2%E3%83%97%E3%83%AA%EF%BC%88%E3%83%97%E3%83%AD%E3%82%BB%E3%82%B9%EF%BC%89%E3%82%92%E5%88%B6%E9%99%90%E3%81%99%E3%82%8B)

## 導入

1. [WASD.zip](https://github.com/x0oey6B8/KeyToKey-Web/files/8570656/WASD.zip)をダウンロード／展開します。
2. 展開したフォルダの中にある`Utilities`フォルダをKeyToKeyのフォルダにある`Scripts`に入れます。
3. 操作を実行したいプロファイルの`__extension.csx`に以下のコードを一番上の行に追加して保存します（ファイルがどこにあるのかわからない方は[こちら](https://github.com/x0oey6B8/KeyToKey-Web/wiki/%E6%8B%A1%E5%BC%B5%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%97%E3%83%88#%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%97%E3%83%88%E3%82%92%E6%9B%B8%E3%81%8F%E5%A0%B4%E6%89%80)を見てください）<br>
```csharp
#load "Scripts\Utilities\WASD.csx"
```
4. すると**スティックと十字キーを操作するためのマクロ**が2つ追加されるので[スタートアップマクロ](https://github.com/x0oey6B8/KeyToKey-Web/wiki/%E3%83%97%E3%83%AD%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E8%AA%AD%E3%81%BF%E8%BE%BC%E3%81%BF%E6%99%82%E3%81%AB%E3%83%9E%E3%82%AF%E3%83%AD%E3%82%92%E5%AE%9F%E8%A1%8C)を使用して実行します。

## 引数

| 設定       | 説明 |
| ---------- | ---- |
| 番号       |  0～3の仮想XInputのデバイス番号を指定します   |
| 使用するスティック |  `True`で左スティック、`False`で右スティックを使用します    |
| WASD       | 初期値のWASDを変えることで好きなキーを使用できます     |

![image](https://user-images.githubusercontent.com/13136817/165486725-44383281-da50-418c-a788-868637dc7ab0.png)


## 補足

マクロはプロファイルを無効にしても、実行できないウィンドウ上であっても、マクロ自体は停止しませんが入力はしないように設定されているのでプロファイルを無効にする[ショートカットキー](https://github.com/x0oey6B8/KeyToKey-Web/wiki/%E3%82%B7%E3%83%A7%E3%83%BC%E3%83%88%E3%82%AB%E3%83%83%E3%83%88%E3%82%92%E8%A8%AD%E5%AE%9A%E3%81%99%E3%82%8B)や[特定のアプリでのみ実行を許可](https://github.com/x0oey6B8/KeyToKey-Web/wiki/KeyToKey%E3%81%8C%E5%8B%95%E4%BD%9C%E3%81%99%E3%82%8B%E3%82%A2%E3%83%97%E3%83%AA%EF%BC%88%E3%83%97%E3%83%AD%E3%82%BB%E3%82%B9%EF%BC%89%E3%82%92%E5%88%B6%E9%99%90%E3%81%99%E3%82%8B)を設定しておくといいでしょう。


