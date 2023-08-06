### 参考
+ 畳み込みと相互相関 https://cvml-expertguide.net/terms/cv/image-filtering/convolution-for-image-filtering/
+ 畳み込みと発展形 https://cvml-expertguide.net/terms/dl/layers/convolution-layer/
+ 

### Convolutionの特徴
+ 線形変換
+ 全結合に比べて疎結合
+ パラメータがすべて共通
+ パラメータ数が少ない
+ 移動不変性を獲得できる (画像全体に渡る同一カーネルの重みを使用)
+ 局所性のある特徴量を獲得できる (移動させたカーネルと画像のスカラ積)


### カーネル適用後のサイズの計算式
```math
\begin{eqnarray}
    Input  &= (C_{in},H_{in},W_{in}) \
    Output &= (C_{out},H_{out},W_{out})
\end{eqnarray}
```

```math
\begin{align}
\begin{eqnarray}
    H_{out} &= \lfloor \frac{H_{in} + 2 * padding[0] - dilation[0] * (kernel[0] - 1) - 1}{stride[0]} \rfloor \
    W_{out} &= \lfloor \frac{W_{in} + 2 * padding[1] - dilation[1] * (kernel[1] - 1) - 1}{stride[1]} \rfloor
\end{eqnarray}
\end{align}
```


### Convolutionの種類
| (1)Year | (2)Name | (3)Feature | (4)Formula | (5) License | (6) Commercial | (7) Lib URL | (8) Ori URL |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| (1)- | (2)-Normal Conv | (3)- | (4)- | (5)- | (6)- | (7)- | (8)- |
| (1)- | (2)-Padding Conv | (3)-畳み込み後の縦横サイズを入力と同じにするようにPaddingを入れる | (4)- | (5)- | (6)- | (7)- | (8)- |
| (1)- | (2)-Dilated Conv | (3)-カーネルのサンプリング間隔を2以上に変更 | (4)- | (5)- | (6)- | (7)- | (8)- |
| (1)- | (2)-Pointwise Conv | (3)-1x1のカーネルで各ピクセルのチャネル方向だけを線形変換 | (4)- | (5)- | (6)- | (7)- | (8)- |
| (1)- | (2)- | (3)- | (4)- | (5)- | (6)- | (7)- | (8)- |
| (1)- | (2)- | (3)- | (4)- | (5)- | (6)- | (7)- | (8)- |
| (1)- | (2)- | (3)- | (4)- | (5)- | (6)- | (7)- | (8)- |
| (1)- | (2)- | (3)- | (4)- | (5)- | (6)- | (7)- | (8)- |
