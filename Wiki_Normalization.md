### 参考
+ Batch Norm (2015) https://arxiv.org/abs/1502.03167
+ Layer Norm (2016) https://arxiv.org/abs/1607.06450
+ Sample Norm (2017) https://arxiv.org/abs/1607.08022
+ Gourp Norm (2018) https://arxiv.org/abs/1803.08494
+ Self Norm (2017) https://arxiv.org/abs/1706.02515

### Batch Normalization
+ 2015年発表
+ GoogleのSergey-Loffe氏とChristian-Szegedy氏によって発表
+ バッチ正則化 : 内部共変量シフトの低減によるディープネットワークの訓練高速化
+ 訓練収束のサポートとしてのふるまいが顕著. 
+ ミニバッチの統計量を計算.
+ 統計量は次元Cの長さを持つベクトル.
+ ミニバッチのデータに渡って, 次元C以下の次元に関する要素を全てまとめて統計量を計算する.
+ バッチサイズ=1のとき, InstanceNorm(with Affine=True)と同じになる.
+ torch.nn.BatchNorm1d https://pytorch.org/docs/stable/generated/torch.nn.BatchNorm1d.html#torch.nn.BatchNorm1d
+ torch.nn.BatchNorm2d https://pytorch.org/docs/stable/generated/torch.nn.BatchNorm2d.html#torch.nn.BatchNorm2d
+ torch.nn.BatchNorm3d https://pytorch.org/docs/stable/generated/torch.nn.BatchNorm3d.html#torch.nn.BatchNorm3d
+ 汎化性能を高めるために, 正規化するならWeight Decay(L2ノルム)やDropoutの方が効果的.

### Layer Normalization
+ 2016年発表
+ Jimmy Lei Ba氏, Jamie Ryan Kiros氏, Geoffrey E. Hinton氏
+ 各データサンプル内の次元だけで統計量を計算する.
+ 平均値と標準偏差はスカラーで, Tensorの指定次元`(H,W,L,...)`に属する各要素を用いて計算する.
+ pytorchでは`elementwise_affine=True`で, 学習可能スケール`γ`と学習可能シフト`β`を指定次元`(H,W,L,...)`に拡張(ブロードキャスト)する.
+ その後, 指定次元`(H,W,L,...)`の要素毎にAffine変換を行う. 
+ 主に系列長(トークン数)データによって異なるNLP Taskで使用する.
+ torch.nn.LayerNorm https://pytorch.org/docs/stable/generated/torch.nn.LayerNorm.html#torch.nn.LayerNorm

### Sample(Instance) Normalization
+ 2017年発表
+ 平均値と標準偏差はベクトルになる. 
+ torch.nn.InstanceNorm1d https://pytorch.org/docs/stable/generated/torch.nn.InstanceNorm1d.html#torch.nn.InstanceNorm1d
+ torch.nn.InstanceNorm2d https://pytorch.org/docs/stable/generated/torch.nn.InstanceNorm2d.html#torch.nn.InstanceNorm2d
+ torch.nn.InstanceNorm3d https://pytorch.org/docs/stable/generated/torch.nn.InstanceNorm3d.html#torch.nn.InstanceNorm3d

### Group Normalization
+ 2018年発表
+ ミニバッチの統計量を計算.
+ Sample Normalizationで統計量を取るために指定する次元軸についてグループ毎に統計量を取る.
+ torch.nn.GroupNorm https://pytorch.org/docs/stable/generated/torch.nn.GroupNorm.html#torch.nn.GroupNorm


### Normalizationの種類
| (1)Year | (2)Name | (3)Dimension | (4)Feature | (5)Note |
| :-- | :-- | :-- | :-- | :-- |
| (1)-2015 | (2)-Batch Norm (2d) | (3)- $(\dot{N},C,\dot{H},\dot{W})$ | (4)-ミニバッチNに渡って指定次元をまとめた統計量を計算. 平均値と標準偏差は次元Cのベクトル. | (5)-サンプル毎の次元Cが異なるNLP(自然言語)タスクの入力には使えない. |
| (1)-2016 | (2)-Layer Norm normalized_shape=(C,H,W) | (3)- $(N,\dot{C},\dot{H},\dot{W})$, $(N,\dot{C},\dot{D}=\dot{H}\dot{W})$ | (4)-1データ(サンプル)内の指定次元の要素すべてを使ってスカラーの統計量を計算. | (5)-指定次元は1次元, 2次元,... と複数次元にまたがっていてもよい. 主に次元C(系列長=トークン数)がデータ毎に異なるNLPタスクの正規化に使う. |
| (1)-2017 | (2)-Sample(Instance) Norm | (3)- $(N,C,\dot{H},\dot{W})$ | (4)-指定次元毎に統計量を計算. 平均値と標準偏差は次元Cのベクトル. 基本Affine変換を行わない. | (5)-主に複数次元を持つ時系列データ(次元Cは常に同じ)の正規化に使う. バッチサイズ1のBatchNorm(affine=False)やnormalized_shape=(H,W)のLayerNorm(affine=False)と同じ. |
| (1)-2018 | (2)-Group Norm num_groups=G, num_channels=C | (3)- $(N,\tilde{C},\dot{H},\dot{W})$ | (4)-指定次元の先頭次元CをG個にグループ化した上で, 以降の次元をまとめた統計量を計算. ただし, 分割数`G`, 先頭次元`C`のとき, `mod(C/G)=0`である必要がある. 平均値と標準偏差は次元C/Gのベクトル. | (5)- |

### Normalization Image
![various normalization](https://github.com/inoueshinichi/Wiki_AI/blob/main/images/Various_Normalization.png)

### Batch Normalization 詳細

### Layer Normalization 詳細

### Sample Normalization 詳細

### Group Normalization 詳細

