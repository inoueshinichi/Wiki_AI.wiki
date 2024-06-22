# Atention 注意機構

### 参考
+ Scaled Dot Product Attention https://pytorch.org/docs/stable/generated/torch.nn.functional.scaled_dot_product_attention.html#torch.nn.functional.scaled_dot_product_attention

## CNN系 Attention
+ 異なる経路で特徴マップを作成して, 最後にSoftmaxで注目度[0,1]のフィルタを作成する
```
   [ResNet]
       y
       |----------
       |          |
       |     ___________
       |     | Linear  |
       |     | Conv2d  |
       |     | Dropout |
       |     | Pooling |
       |     | Sigmoid |
       |     -----------
       |          |
      [x]---------- 
       |  yに対して注目すべき[0,1]の注意フィルタが作成される  
       |
     [out]
```

## Seq2Seq系 Attention


### Transformer系 Attention
+ (Q,K,V)を用いる. 
+ QとKの次元,(1,D). 
+ Vの次元は, 手法によって異なる.
+ (Q,K)でAttention表を作成して内積に基づく関連度(共起)=Softmax(Attention Weight, axis=1)を作る.
+ 系列Nに対して,計算コストがO(N^2)かかる.

| 名前 | 特徴 | 効果 | メリット | デメリット |
| :-- | :-- | :-- | :-- | :-- |
| SA: Self Attention (Scaled Dot Product Attention) | (Q,K,V)の全てを同一の特徴から作成する. Attention表に基づいてVを一定の割合で混ぜる. | - | - | - |
| MHSA: Multi Head Self Attention | Q,K,Vの(1,D)を(1,D/h)に分割. hはヘッド数. 各ヘッドでSAを行い, 最後に連結して (1,D)に戻す. | - | - | - |
| CA: Cross Attention | QとKが異なる特徴から生成される. Vは, Q側またはK側. | - | - | - |
| MHCA: Multi Head Cross Attention | MHSAのCross Attention板 | - | - | - |


