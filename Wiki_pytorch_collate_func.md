# pytorchのcollate関数
+ データセットクラスの__getitem__関数を使ってサンプルを取得した後に, ミニバッチにまとめる作業をカスタマイズするために使う.
+ 主にデータセットの不均衡の解消対策などに使う?

## 参考
+ 
+ 

### collate関数
```
def collate_func(batch: Sequence[Tuple[Union[tensor,dict]]])
    pass
```