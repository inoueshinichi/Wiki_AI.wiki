### 参考
+ ONNXモデル https://onnx.ai/index.html
+ ONNXモデル サポート体制 https://onnx.ai/supported-tools.html
+ 

### Pytorchの使用方法
![Pytorch usecase](https://github.com/inoueshinichi/Wiki_AI/blob/main/images/Pytorch_Usecase.png)

### Pytorchでのモデル利用方法は4種類
+ (Pytho, C++) x (直接モデル, JIT化モデル)
+ JIT化方法は, `trace`法または`script`法の2種類
+ JIT化モデルはPythonのGILを回避できる
+ PytorchのONNXモデルは実質的にJIT化モデル


### ONNX(Open Neural Network Exchange) モデル
+ 外部エクスポートされたONNXファイルは, `ONNX Runtime`などのONNXに対応した各種ランタイム環境で実行できる.

### PytorchからONNXモデルをエクスポートする方法
```
import torch
dummy_input = torch.randn([N,C,H,W], dtype=torch.float32)
torch.onnx.export(seg_model, dummy_input, "seg_model.onnx")
```

### ONNXのランタイム環境
```
import onnxruntime
import onnxruntime-gpu

onnx_model = onnxruntime.load("path/to/seg_model.onnx") # ?
```

