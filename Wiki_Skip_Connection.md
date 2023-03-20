### 参考
+ 
+ 
+ 


### Skip Connection
+ 活性化関数の出力に前層の入力を追加するだけ.
+ $\boldsymbol{Y} = Activate(\boldsymbol{W}\boldsymbol{X}+\boldsymbol{b}) + \boldsymbol{X}$
+ 2015年以前はNNモデルの層数は最大でも20層前後. スキップ接続の提案により100層以上(ResNet)が可能となった.
+ スキップ接続はモデルパラメータの損失関数への寄与をより直接的にした.(パラメータ更新時の勾配の消失を防いぐ効果がある)


### Residual Block (featured with ResNet structure)
| Component |
| :---: |
| Conv2d |
| BatchNorm2d |
| ReLU |
| Skip Connection |
```
class ResidualBlock(nn.Module):
  def __init__(self, n_channels):
    super().__init__()
    # BatchNormがバイアスの影響を消し去るため, バイアスは慣例的に省く.
    self.conv = nn.Conv2d(
                    in_channels=n_channels, 
                    out_channels=n_channels, 
                    kernel_size=3,
                    bias=False)
    self.bn = nn.BatchNorm2d(num_features=n_channels)
    self.act = self.ReLU()

    # kaiming_normal_initializeを使用する. 
    # バッチ正規化は平均0,分散0.5の出力分布を生成するように初期化される.
    torch.nn.init.kaiming_normal_(self.conv.weight, nonlinearity='relu')
    torch.nn.init.constant_(self.bn.weight, 0.5)
    torch.nn.init.zeros_(self.bn.bias)

  def forward(self, x):
    out = self.conv(x)
    out = self.bn(out)
    out = self.act(out)
    return out + x # Skip Connection
```



