### 参考
+ https://www.cs.toronto.edu/~hinton/absps/JMLRdropout.pdf
+ Dropout https://pytorch.org/docs/stable/nn.html#dropout-layers
+ Alpha Dropout https://pytorch.org/docs/stable/generated/torch.nn.AlphaDropout.html#torch.nn.AlphaDropout
+ Feature Alpha Dropout https://pytorch.org/docs/stable/generated/torch.nn.FeatureAlphaDropout.html#torch.nn.FeatureAlphaDropout


### ドロップアウト
+ 2014年発表
+ Geoff HintonグループとNitish Srivastavaの共薯で発表
+ 学習ループ時にランダムな割合でネットワーク上のニューロンからの出力をゼロにする
+ 各学習ループで異なるニューロンの形状をもつわずかに異なるモデルが生成される
+ 各学習ループで生成されたモデルによる多数決のような効果を得る
+ ネットワークモデルによって生成された特徴量(パラメータ)をかき乱すことによる, データ拡張に近い効果を得る
+ ニューロン出力(非線形活性化関数の出力)と後続の線形モジュールまたは畳み込みモジュールの間に機能を追加する

| Name | Pytorch | Input Module |
| :-- | :-- | :-- |
| 1Dim Dropout | `nn.Dropout` | 入力が1次元 |
| 2Dim Dropout | `nn.Dropout2d` 入力が2次元. 畳み込みモジュールへの入力前に挿入する. 入力チャネル全体をゼロ化可能(ある一つのカーネルによる特徴マップがすべてゼロ) |
| 3Dim Dropput | `nn.Dropout3d` 入力が3次元. 畳み込みモジュールへの入力前に挿入する. |
| Alpha Dropout | `nn.AlphaDropout` | 出力を標準化する(平均0.0, 標準偏差1.0)ドロップアウト  |
| Feature Alpha Dropout | `nn.FeatureAlphaDropout | - |

