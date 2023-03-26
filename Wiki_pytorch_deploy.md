### 参考
+ ONNXモデル https://onnx.ai/index.html
+ ONNXモデル サポート体制 https://onnx.ai/supported-tools.html
+ 

### Pytorchの使用方法
![Pytorch usecase](https://github.com/inoueshinichi/Wiki_AI/blob/main/images/Pytorch_Usecase.png)

### Pytorchでのモデル利用方法 5種類
+ (Python, C++) x (直接モデル, JIT化モデル) = 4種類
+ JIT化方法は, `trace`法または`script`法の2種類
+ JIT化モデルはPythonのGILを回避できる
+ PytorchのONNXモデルは実質的にJIT化モデル = 1種類

### (Python, C++) x (直接モデル, JIT化モデル)
1. Python x 直接モデル
2. Python x JIT化モデル
3. C++ x 直接モデル
4. C++ x JIT化モデル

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

### trace関数を使用したJIT化の方法
+ trace関数を使用する前にシリアライズしたいモデルのパラメータの勾配計算を全てOFFにする
+ ダミー入力を作成してシリアライズ時にtrace関数に渡す
```
import torch

~~

model = UserModel()

# パラメータの勾配計算をOFFにする
for p in model.parameters():
  p.requires_grad_(False)

# ダミー入力の作成
dummy_input = torch.randn((N,C,H,W), dtype=torch.float32)

# JIT化
traced_jit_model = torch.jit(model, dummy_input)

# 保存
torch.jit.save(traced_jit_model, "traced_jit_model.pt")

# 読み込み
load_model = torch.jit.load("traced_jit_model.pt")
```

