# PytorchのDatasetクラス

## 参考
+ https://pytorch.org/docs/stable/data.html#dataset-types
+ 

## Datasetの特徴
+ Map-style dataset: `__getitem__`と`__len__`プロトコルを用いたIndex(/Key)方式でデータをサンプルする.
+  Iterable-style dataset: IterableDatasetの派生クラス. `__iter__`プロトコルを用いて,データをサンプルする. 
+ データへのランダムアクセスのコストが非常に高い場合やランダムアクセスが必要ない場合, その場で生成したデータを使用する場合に使う.

## 派生Datasetクラス
+ Subset: 与えられたデータセットのインデックスのサブセットをとるだけで十分な場合に使用する.
+ ConcatDataset: 項目が一致しているデータセット同士をよりおおきなデータセットへと結合する場合に使用する.
+ ChainDataset: 反復可能なデータセットに使用してより大きな反復可能データセットを作成する場合に使用する.

## torch.utils.data.Subset(dataset, indices)

### データセット分割における下記課題を解決できる
+ DatasetクラスにTransformクラスを渡す場合, あるデータセットAをA1, A2のように分離させることが面倒

### Subset(dataset, indices)で解決できる
```
from torch.utils.data import Subset

class Subset(Dataset):
  def __init__(self, dataset, indices):
    self.dataset = dataset
    self.indices = indices
  
  def __getitem__(self, idx):
    return self.dataset[self.indices[idx]] # マッピング
  
  def __let__(self):
    return len(self.indices)

```

## torch.utils.data.random_split(dataset, lengths)
+ データセットをランダムに分割できる

```
n_samples = len(train_val_dataset) # 60,000
RATIO = 0.8
train_size = int(len(train_val_dataset) * RATIO)
val_size = n_samples - train_size

# shuffleしてから分割する
trn_ds, val_ds = torch.utils.data.random_split(train_val_dataset, [train_size, val_size])

```

