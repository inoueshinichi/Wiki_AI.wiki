### 参考
+ https://pytorch.org/docs/stable/data.html#dataset-types
+ 
+ 

### PytorchのDatasetタイプ
1. Map-style dataset: `__getitem__`と`__len__`プロトコルを用いたIndex(/Key)方式でデータをサンプルする.
2. Iterable-style dataset: IterableDatasetの派生クラス. `__iter__`プロトコルを用いて,データをサンプルする. データへのランダムアクセスのコストが非常に高い場合やランダムアクセスが必要ない場合, その場で生成したデータを使用する場合に使う.

### その他PytorchのDataset系
+ Subset 与えられたデータセットのインデックスのサブセットをとるだけで十分な場合に使用する.
+ ConcatDataset 項目が一致しているデータセット同士をよりおおきなデータセットへと結合する場合に使用する.
+ ChainDataset 反復可能なデータセットに使用してより大きな反復可能データセットを作成する場合に使用する.

### PytorchのDatasetLoaderタイプ


### その他PytorchのDatasetLoader系
1.
2. 
