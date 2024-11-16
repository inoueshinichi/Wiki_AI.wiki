# PytorchのSampler
+ インデックス集合からデータセットのインデックスをサンプリングする際のマッピング機能

## 参考
+ https://pytorch.org/docs/stable/data.html#torch.utils.data.Sampler
+

## SubsetRandomSampler
+ インデックス集合からランダムに一つ取得するサンプラー
+ サンプラークラスを定義して, DataLoaderクラスの引数に渡す

```
from torch.utils.data.sampler import SubsetRandomSampler

trn_sampler = SubsetRandomSampler(trn_set) # e.g. インデックス配列 trn_set: [1, 5, 0, 7, ...]

trn_dl = DataLoader(dataset=trn_ds,
                    batch_size=32,
                    num_workers=4,
                    sampler=trn_sampler)
```