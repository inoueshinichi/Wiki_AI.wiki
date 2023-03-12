# List of Loss

### 参考
+ torch.nn https://pytorch.org/docs/stable/nn.html
+ 
+ 

### Loss
| (1)Year | (2)Name | (3)Feature | (4)Formula | (5) Pytorch | (6)License | (7)Commercial | (8)Lib URL | (9)Ori URL |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| (1)- | (2)-(MSE) MeanSquaredError Loss | (3)- | (4)- | (5)-nn.MSELoss | (6)- | (7)- | (8)-https://pytorch.org/docs/stable/generated/torch.nn.MSELoss.html | (9)- |
| (1)- | (2)-(CE) CrossEntropy Loss | (3)- | (4)- | (5)-nn.CrossEntropyLoss | (6)- | (7)- | (8)-https://pytorch.org/docs/stable/generated/torch.nn.CrossEntropyLoss.html#torch.nn.CrossEntropyLoss | (9)- |
| (1)- | (2)-(BCE) BinaryCrossEntropy Loss | (3)- | (4)- | (5)-nn.BCELoss | (6)- | (7)- | (8)-https://pytorch.org/docs/stable/generated/torch.nn.BCELoss.html#torch.nn.BCELoss | (9)- |
| (1)- | (2)-(NLL) Negative Log Likelihood Loss | (3)-入力として確率ではなく対数確率のテンソルを受け取る. <br>そして, バッチ数を指定して損失を計算する. つまり, nn.LogSoftmaxによる対数尤度を使う. | (4)- | (5)-nn.NLLLoss | (6)- | (7)- | (8)-https://pytorch.org/docs/stable/generated/torch.nn.NLLLoss.html#torch.nn.NLLLoss | (9)- |
| (1)- | (2)- | (3)- | (4)- | (5)- | (6)- | (7)- | (8)- | (9)- |
