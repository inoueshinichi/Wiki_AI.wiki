# List of Loss

### 参考
+ torch.nn https://pytorch.org/docs/stable/nn.html
+ torch.nn Loss function https://pytorch.org/docs/stable/nn.html#loss-functions
+ 

### Loss
| (1)Year | (2)Name | (3)Feature | (4)Formula | (5) Pytorch | (6)License | (7)Commercial | (8)Note | (9)Lib URL | (10)Ori URL |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| (1)- | (2)-(MSE) MeanSquaredError Loss | (3)- | (4)- | (5)-nn.MSELoss | (6)- | (7)- | (8)- | (9)-https://pytorch.org/docs/stable/generated/torch.nn.MSELoss.html | (10)- |
| (1)- | (2)-(BCE) BinaryCrossEntropy Loss | (3)-モデル出力層をnn.Sigmoidにした2値尤度を入力とする | (4)- | (5)-nn.BCELoss | (6)- | (7)- | (8)- | (9)-https://pytorch.org/docs/stable/generated/torch.nn.BCELoss.html#torch.nn.BCELoss |  (10)- |
| (1)- | (2)-(BCE) Loss With Logits | (3)-nn.Sigmoidとnn.BCELossをまとめたもの. nn.CrossEntropyLossに相当する. | (4)- | (5)-nn.BCELossWithLogits | (6)- | (7)- | (8)- | (9)-https://pytorch.org/docs/stable/generated/torch.nn.BCEWithLogitsLoss.html#torch.nn.BCEWithLogitsLoss | (10)- |
| (1)- | (2)-(NLL) Negative Log Likelihood Loss | (3)-モデル出力層をnn.LogSoftmaxにした対数尤度を入力とする. <br>バッチ数を指定して損失を計算する. | (4)- | (5)-nn.NLLLoss | (6)- | (7)- | (8)- | (9)-https://pytorch.org/docs/stable/generated/torch.nn.NLLLoss.html#torch.nn.NLLLoss |  (10)- |
| (1)- | (2)-(CE) CrossEntropy Loss | (3)-nn.LogSoftmaxとnn.NLLLossをまとめたもの. | (4)- | (5)-nn.CrossEntropyLoss | (6)- | (7)- | (8)- | (9)-https://pytorch.org/docs/stable/generated/torch.nn.CrossEntropyLoss.html#torch.nn.CrossEntropyLoss |  (10)- |
| (1)- | (2)- | (3)- | (4)- | (5)- | (6)- | (7)- | (8)- | (9)- | (10)- |
