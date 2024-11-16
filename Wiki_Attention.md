# Attention 注意機構

### 参考
+ https://pytorch.org/docs/stable/generated/torch.nn.functional.scaled_dot_product_attention.html#torch.nn.functional.scaled_dot_product_attention

## CNN系 Attention
+ 異なる経路で特徴マップを作成して, 最後にSoftmaxで注目度[0,1]のフィルタを作成する
```
   [ResNet]
       y
       |-----------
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
+ Transformer系 Attentionの原型
+ [Encoder]-[Decoder]モデル
+ 最終層の隠れベクトルh(B,N,D)のみを[Decoder]に伝えるので, 系列長Nが長いと過学習にする傾向にある.
```
[Encoder]
           [Start]     [この]       [小説は]      [好き]       [です]              @ 各トークン数: (B,1,V) V: トークン数
            ↓           ↓          ↓           ↓           ↓                  @ Embedding: (V,D)   D: 特徴次元数 (B,1,V)@(V,D)=(B,1,D)
Embed Vec   e1          e2         e3          e4          e5                 @ E*: (B,1,D)
            ↓           ↓          ↓           ↓           ↓                  @ W_EH: (D,H)
Hidden Vec  h1          h2         h3          h4          h5                 @ H*: (B,1,H)

Inner      [IP_for_1]  [IP_for_2]  [IP_for_3]  [IP_for_4]  [IP_for_5]         @ [I_for_1] = [h1@h1,h1@2,h1@h3,h1@h@4]
Product     ↓            ↓          ↓　　　　　　  ↓           ↓

Attention  [AW1_1]    [AW2_1]    [AW3_1]    [AW4_1]    [AW5_1]                @ [AW1_1] = Softmax([IP_for_1], axis=1)
Weight     0.55      0.35      0.05      0.02      0.03                       @ Sum([AW2_{i}]) = 1.0
(共起=類似度=関連度)

[Decoder]
Decoderの入力にEncoderで取得した共起情報(関連度)を混ぜて入力する
          [AW1_1][AW2_1][AW3_1][AW4_1][AW5_1]   [AW1_2][AW2_2][AW3_2][AW4_2][AW5_2]  [AW1_3][AW2_3][AW3_3][AW4_3][AW5_3]  .....
           ↓      ↓      ↓      ↓      ↓        ↓      ↓      ↓      ↓      ↓        ↓      ↓      ↓      ↓      ↓
          [             Start               ]   [               This              ]  [              novel              ]
                          ↓                                       ↓                                   ↓
                  [Context Vector]                        [Context Vector]                    [Context Vector]
                          ↓                                       ↓                                   ↓
                  [Context Vector]                        [Context Vector]                    [Context Vector]
                          ↓                                       ↓                                   ↓
                       [This]                                   [novel]                              [is]
          
```

### Transformer系 Attention
+ (Q,K,V)を用いる. 
+ QとKの次元,(1,D). 
+ Vの次元は, 手法によって異なる.
+ (Q,K)でAttention表を作成して内積に基づく関連度(共起)=Softmax(Attention Weight, axis=1)を作る.
+ 系列Nに対して,計算コストがO(N^2)かかる.

```
B: バッチサイズ
N,N*: 系列長
D: 特徴次元数
Q: (B,N,D) クエリ(要求) 
K: (B,N*,D) キー(情報の手がかり)
V: (B,N*,D) バリュー(情報ストア)
AW: (B,N,N*) Attention Weight 
A: (B,N,N*) Attention
M: (B,*N) Mask [0,1]

AW = QK^T # (B,N,N)
A = Softmax(AW, axis=-1) # (B,N,N*) 行毎に正規化. 各Qに対するKの確率分布(共起率)を作成.
A' = A/√(D/N) # (B,N,N*) Scaled Dot Product
T = √(D/N # 温度パラメータ -> T(小): softmaxが入力差に敏感になる, T(大): softmaxが入力差に鈍感になる. Default=1.0 

           N*_1 N*_2 ...... N*_N*
           ---------------------
A' =  N_1  |   |   |   |   |   | -> N_1に対する各N*_kの共起(関連度)と考える事ができる確率分布
           ---------------------   
      N_2  |   |   |   |   |   | -> N_2に対する各N*_kの共起(関連度)と考える事ができる確率分布
           ---------------------
             ................. 
           ---------------------
      N_N  |   |   |   |   |   |
           ---------------------

F = MA' # 系列N_kに対して無視したいN*_kの値を目減りさせるマスク

Out = FV # (B,N,N*)@(N*,D)=(B,N,D)
※ N=N*の時SA
```

#### 派生種一覧
| 名前 | 特徴 | 効果 | メリット | デメリット |
| :-- | :-- | :-- | :-- | :-- |
| SA: Self Attention (Scaled Dot Product Attention) | (Q,K,V)の全てを同一の特徴から作成する. Attention表に基づいてVを一定の割合で混ぜる. | 各データ間の関連度を自動計算する. 順伝搬時にも勾配計算のような働きをする. | プロンプト入力に使える. マスクすることで, 対象のデータ間の関連度を無視できる. | O(N^2) |
| MHSA: Multi Head Self Attention | Q,K,Vの(1,D)を(1,D/h)に分割. hはヘッド数. 各ヘッドでSAを行い, 最後に連結して (1,D)に戻す. | 次元数をHead数で分割してそれぞれでSAを実行. その後, 結合して線形変換 | バリエーションを増やして, 特徴間の関連度の解像度を高める | Head数が次元数の整数倍であること |
| CA: Cross Attention | QとKが異なる特徴から生成される. Vは, Q側またはK側. | - | - | - |
| MHCA: Multi Head Cross Attention | MHSAのCross Attention板 | - | - | - |

## MHSA (Multi Head Self Attention)
+ $ Q \in R^{N_{Q} \cros D} $
