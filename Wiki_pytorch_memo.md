# Pytorchの便利関数などメモ

### 繰り返し
+ torch.repeat (similer numpy.tile) https://pytorch.org/docs/stable/generated/torch.Tensor.repeat.html
+ torch.repeat_interleave https://pytorch.org/docs/stable/generated/torch.repeat_interleave.html#torch.repeat_interleave
+ torch.expand https://pytorch.org/docs/stable/generated/torch.Tensor.expand.html#torch.Tensor.expand
+ expandはメモリコピーしない (as view), 最終次元がdim=1である必要がある.

### 分割
+ torch.chunk (分割数で指定) https://pytorch.org/docs/stable/generated/torch.chunk.html
+ torch.split (分割の1要素数で指定; リスト指定) https://pytorch.org/docs/stable/generated/torch.split.html
+ torch.tensor_split (分割するインデックスで指定) https://pytorch.org/docs/stable/generated/torch.tensor_split.html#torch.tensor_split

### 結合
+ torch.cat https://pytorch.org/docs/stable/generated/torch.cat.html

### 平坦化
+ torch.flatten https://pytorch.org/docs/stable/generated/torch.flatten.html

### torch.Tensorはデフォルトで`requres_grad=False`
+ https://take-tech-engineer.com/pytorch-requires-grad/

### メモリをコピーして元のTensorと同じ計算グラフ上に展開
+ torch.tensor.clone() 

### メモリを共有して計算グラフから除外
+ torch.tensor.detatch()

### メモリコピーかつ計算グラフから除外
+ torch.tensor.clone().detatch()

