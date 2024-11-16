# PytorchのDatasetクラスの派生クラス
+ torch.utils.data.Subset(dataset, indices)
+ torch.utils.data.random_split() : Subset + ランダム選択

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