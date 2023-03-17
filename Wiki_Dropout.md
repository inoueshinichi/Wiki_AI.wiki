### 参考
+ https://www.cs.toronto.edu/~hinton/absps/JMLRdropout.pdf
+ Dropout https://pytorch.org/docs/stable/nn.html#dropout-layers
+ Alpha Dropout https://pytorch.org/docs/stable/generated/torch.nn.AlphaDropout.html#torch.nn.AlphaDropout
+ Feature Alpha Dropout https://pytorch.org/docs/stable/generated/torch.nn.FeatureAlphaDropout.html#torch.nn.FeatureAlphaDropout


### Dropout
+ 2014年発表
+ Geoff HintonグループとNitish Srivastavaの共薯で発表
+ 学習ループ時にランダムな割合でネットワーク上のニューロンからの出力をゼロにする
+ 各学習ループで異なるニューロンの形状をもつわずかに異なるモデルが生成される
+ 各学習ループで生成されたモデルによる多数決のような効果を得る
+ ネットワークモデルによって生成された特徴量(パラメータ)をかき乱すことによる, データ拡張に近い効果を得る
+ ニューロン出力(非線形活性化関数の出力)と後続の線形モジュールまたは畳み込みモジュールの間に機能を追加する
+ 訓練中のみ有効な機能であり, 本番環境で訓練済みモデルを検証する際は, Dropoutはスキップする or 代入された確率値が`0`と見なして動作する

### ドロップアウトの種類
| Name | Pytorch | Input Module |
| :-- | :-- | :-- |
| 1Dim Dropout | `nn.Dropout` | 入力が1次元 |
| 2Dim Dropout | `nn.Dropout2d` 入力が2次元. 畳み込みモジュールへの入力前に挿入する. 入力チャネル全体をゼロ化可能(ある一つのカーネルによる特徴マップがすべてゼロ) |
| 3Dim Dropput | `nn.Dropout3d` 入力が3次元. 畳み込みモジュールへの入力前に挿入する. |
| Alpha Dropout | `nn.AlphaDropout` | 出力を標準化する(平均0.0, 標準偏差1.0)ドロップアウト  |
| Feature Alpha Dropout | `nn.FeatureAlphaDropout | - |
+ Dropoutモジュールの`train`プロパティで制御する
+ `model.train()`でDropoutモジュールの`train`プロパティON
+ `model.eval()`でDropoutモジュールの`train`プロパティOFF


### 例
```
# モデル定義
...
conv1 = nn.Conv2d(in_channels=3, out_channels=16, kernel_size=3, stride=1, padding=1, dilated=1)
conv1_dropout = nn.Dropout2d(p=0.4)
conv2 = nn.Conv2d(in_channels=16, out_channels=32, kernel_size3, stride=1, padding=1, dilated=1)
...
# 訓練ループ
for epoch
  for batch
    model.train()
    ...
    optimizer.zero_grad()
    loss.backward()
    optimizer.step()
    
    # 検証も行うなら
    model.eval()
    ...

 print("Train acc {0:%f}, Val acc {1:%f}".format(train_acc, val_acc))
```