### 参考
+ identity `x` https://pytorch.org/docs/stable/generated/torch.nn.Identity.html#torch.nn.Identity
+ linear `Wx+b` https://pytorch.org/docs/stable/generated/torch.nn.Linear.html#torch.nn.Linear
+ bilinear `yWx+b` 2入力 https://pytorch.org/docs/stable/generated/torch.nn.Bilinear.html#torch.nn.Bilinear
+ lazylinear 入力xを推論しない https://pytorch.org/docs/stable/generated/torch.nn.LazyLinear.html#torch.nn.LazyLinear


### Linear
+ 単純な線形変換  $\boldsymbol{W}\boldsymbol{x} + \boldsymbol{b}$ 
+ W:[N,M,L], x:[N,L], b:[N,M] (L -> M)
+ LinearやFC(Full Connection)と呼ばれる
+ ニューラルネットワークモデルの最も基本的なコンポーネント(レイヤー)
+ 密結合
+ パラメータ数が非常に多い
+ 学習対象のデータセットが単純な場合, 過学習しやすい(汎化しない)
+ 過学習につながる偽(疑似)相関な重みを学習してしまう傾向ににある
+ 通常, モデル最終層の分類器として使用される

```
fc_linear = nn.Linear(32*32, 64) # 32*32 -> 64
```