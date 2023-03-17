### 参考
+ optimizer https://pytorch.org/docs/stable/optim.html
+ 
+ 


### 損失関数への正則化項の追加
+ 損失関数の形状が滑らかになり局所解に嵌りずらくなる
+ モデルの重み自身の値に応じて更新値(勾配強度)を小さくさせる効果がある
+ モデルの重みが大きくなりすぎることを抑制する
+ 大きな値をもつ重みへのペナルティとなる
+ 訓練データへの過適合を抑制する
+ L1正則化, L2正則化の2つが代表的

| Name | Formula | Effect | Note |
| :-- | :-- | :-- | :-- |
| L1正則化 | $\|\boldsymbol{W}\|$ | 重み`w_i`の更新値を`lambda`とするとき, `- lambda * w_i`の更新抑制効果が得られる | - |
| L2正則化 | $\|\boldsymbol{W}\|^{2}$ | 重み`w_i`の更新値を`lambda`とするとき, `-2 * lambda * w_i`の更新抑制効果が得られる | 一般的にWeight Decayと呼ぶ |
+ Pytorchでは, Optimizerの`Weight Decay`オプションを指定することで, L2正則化と同じ処理を実現できる

```
optimizer = optim.Adam(weight_decay=0.5) # Default: 0.0
```

