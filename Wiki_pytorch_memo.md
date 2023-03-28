# Pytorchの便利関数などメモ

### 繰り返し
+ torch.repeat (similer numpy.tile) https://pytorch.org/docs/stable/generated/torch.Tensor.repeat.html
+ torch.repeat_interleave https://pytorch.org/docs/stable/generated/torch.repeat_interleave.html#torch.repeat_interleave
+ torch.expand https://pytorch.org/docs/stable/generated/torch.Tensor.expand.html#torch.Tensor.expand
+ expandはメモリコピーしない (as view), 最終次元がdim=1である必要がある.