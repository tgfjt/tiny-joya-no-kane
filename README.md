# tiny-joya-no-kane

お寺の鐘を108回鳴らす、508バイトのHTMLファイルです。録音は使わず、ブラウザが鐘の音を計算します。

- [鐘を鳴らす](https://tgfjt.github.io/tiny-joya-no-kane/)
- [仕組みを読む](https://tgfjt.github.io/tiny-joya-no-kane/about.html)

## 除夜の鐘として鳴らす

1. 大晦日の23時の前に、[鐘のページ](https://tgfjt.github.io/tiny-joya-no-kane/)を開きます。
2. 端末の音量を上げます。
3. 23時ちょうどに、画面を1回押します。もう一度押すと鐘が二重に鳴ります。
4. 108回鳴り終わるまで、ページを開いたままにします。

鐘は33.75秒おきに鳴ります。107回目が23時59分37秒、108回目が0時0分11秒です。

## Xの投稿の中で鳴らす

[鐘のページ](https://tgfjt.github.io/tiny-joya-no-kane/)のURLを、そのまま投稿に貼ります。

## 手元で動かす

`bell.html` をブラウザで開きます。インストールもビルドも要りません。大きさは `wc -c bell.html` で確かめられます。

## ファイル

- `bell.html`: 508バイトの鐘です。このファイルだけで鳴ります。
- `index.html`: `bell.html` を表示するページです。Xの投稿の中に鐘を出すためのタグが入っています。
- `about.html`: 仕組みの説明です。
- `kane.png`: 投稿に出る鐘の画像です。
- `108/index.html`: 前のURLを開いた人を、鐘のページへ移します。
