### 参考
+ 畳み込みと相互相関 https://cvml-expertguide.net/terms/cv/image-filtering/convolution-for-image-filtering/
+ 畳み込みと発展形 https://cvml-expertguide.net/terms/dl/layers/convolution-layer/
+ ConvTranspose2d https://pytorch.org/docs/stable/generated/torch.nn.ConvTranspose2d.html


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
\begin{eqnarray}
    H_{out} &= \lfloor \frac{H_{in} + 2 * padding[0] - dilation[0] * (kernel[0] - 1) - 1}{stride[0]} \rfloor \
    W_{out} &= \lfloor \frac{W_{in} + 2 * padding[1] - dilation[1] * (kernel[1] - 1) - 1}{stride[1]} \rfloor
\end{eqnarray}
```

### 主要なConvolutionパラメータ

| 入力サイズ(H,W) | 出力サイズ(H,W) | カーネルサイズ | ストライド | パディング | ダイレイション |
| :-- | :-- | :-- | :-- | :-- | :-- |
| H -> H | W -> W | 1 | 1 | 0 | 1 |
| H -> H | W -> W | 3 | 1 | 1 | 1 |
| H -> H/2 | W -> W/2 | 4 | 2 | 1 | 1 |


### Convolutionの派生種
| Name | Feature | Note |
| :-- | :-- | :-- |
| Pointwise Conv | 1x1のカーネルで各ピクセルのチャネル方向だけを線形変換 | (in_C,out_C,K,S,P,D) = (*,*,1,1,0,*) |
| Depthwise Conv | チャネル毎に区切りを入れて線形変換 | - | (in_C,out_C,K,S,P,D) = (1,in_C,*,*,*,*) |
| Group Conv | PointWiseとDepthwiseの組み合わせ. チャネル数Cをグループ層Gで`L=C/G`. Lが出力チャネル数になる. (in_C,out_C,K,S,P,D) = (in_C/G,L,*,*,*,*) |
| Separate Conv | 通常の畳み込み計算量がk^2*in_C*in_H*in_C*out_C から in_C*in_H*in_W*out_C + k^2*in_H*in_W*in_C に計算量が減る | depth-wise conv -> point-wise conv の順番で畳み込みを行うだけ |

### img2colとcol2img
+ 作成中

## ConvTranspose2d
+ Conv2dが情報の集約担当だとするとConvTranpose2dは情報の拡散担当

