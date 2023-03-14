### 参考
+ https://pytorch.org/docs/stable/data.html#dataset-types
+ 
+ 


### PytorchのDataset系とDatasetloader系
+ IterableDataset データへのランダムアクセスのコストが非常に高い場合やランダムアクセスが必要ない場合に使用する.
+ Subset 与えられたデータセットのインデックスのサブセットをとるだけで十分な場合に使用する.
+ ConcatDataset 項目が一致しているデータセット同士をよりおおきなデータセットへと結合する場合に使用する.
+ ChainDataset 反復可能なデータセットに使用してより大きな反復可能データセットを作成する場合に使用する.