### 参考
+ Batch Norm (2015) https://arxiv.org/abs/1502.03167
+ Layer Norm (2016) https://arxiv.org/abs/1607.06450
+ Sample Norm ()
+ Gourp Norm ()
+ Self Norm (2017) https://arxiv.org/abs/1706.02515

### Batch Normalization
+ 2015年発表
+ GoogleのSergey-Loffe氏とChristian-Szegedy氏によって発表
+ バッチ正則化 : 内部共変量シフトの低減によるディープネットワークの訓練高速化
+ Batch Normalization: Accelerating Deep Network Traning by Reducing Internal Covariate Shift
+ 訓練収束のサポートとしてのふるまいが顕著. 
+ 汎化性能を高めるために, 正規化するならWeight Decay(L2ノルム)やDropoutの方が効果的.

### Layer Normalization
+ 2016年発表
+ Jimmy Lei Ba氏, Jamie Ryan Kiros氏, Geoffrey E. Hinton氏

### Sample Normalization
+ 

### Group Normalization
+ 


### Normalizationの種類
| (1)Year | (2)Name | (3)Dimension | (4)Feature | (5)Formula | (6)Commercial | (7)Note | (8)Lib URL | (9)Ori URL |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| (1)- | (2)-Batch Normalization | (3)- $(\dot{N},C,\dot{H},\dot{W})$ | (4)- | (5)- | (6)- | (7)- | (8)- | (9)- |
| (1)- | (2)-Layer Normalization | (3)- $(N,\dot{C},\dot{H},\dot{W})$ | (4)- | (5)- | (6)- | (7)- | (8)- | (9)- |
| (1)- | (2)-Sample Normalization | (3)- $(N,C,\dot{H},\dot{W})$ | (4)- | (5)- | (6)- | (7)- | (8)- | (9)- |
| (1)- | (2)-Group Normalization | (3)- $(N,C,\dot{H},\dot{W})$ | (4)- $C->C/G (N,C/G,H,W)$ | (5)- | (6)- | (7)- | (8)- | (9)- |


### Batch Normalization 詳細

### Layer Normalization 詳細

### Sample Normalization 詳細

### Group Normalization 詳細

