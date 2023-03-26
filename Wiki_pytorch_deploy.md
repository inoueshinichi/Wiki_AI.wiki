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

### (Python, C++) x (直接モデル, JIT化モデル)
| 番号 | 言語 | モデルの性質 | 推奨用途 |
| :-- | :-- | :-- | :-- |
| 1 | Python | 直接モデル | Web Server-Client Model |
| 2 | C++ | 直接モデル | 強いて言えば, OS組み込み. ただし, C++の直接モデルの作成に手間がかかる. |
| 3 | Python | JIT化モデル | GILを回避したいPython環境 |
| 4 | C++ | JIT化モデル | 組み込み環境, モバイル環境 |


### 1. Python x 直接モデル

### 2. C++ x 直接モデル

### 3-1. Python x JIT化モデル (trace関数を使用したJIT化の方法)
+ trace関数を使用する前にシリアライズしたいモデルのパラメータの勾配計算を全てOFFにする.
+ `torch.no_grad()`コンテキストマネージャ(with)内でtraceしたとしても, `torch.no_grad()`の外部でモデルを実行すると勾配を計算してしまう.
+ `p.requires_grad_(False)`が必要.
+ ダミー入力を作成してシリアライズ時にtrace関数に渡す.
+ ダミー入力でトレースしたモデル内経路のみを記憶する.
```
~~
model = UserModel()

# パラメータの勾配計算をOFFにする
for p in model.parameters():
  p.requires_grad_(False)

# ダミー入力の作成
dummy_input = torch.randn((N,C,H,W), dtype=torch.float32)

# JIT化
traced_jit_model = torch.jit.trace(model, dummy_input)

# 保存
torch.jit.save(traced_jit_model, "traced_jit_model.pt")

# 読み込み
load_model = torch.jit.load("traced_jit_model.pt")
```

### 3-2. Python x JIT化モデル (script関数を使用したJIT化の方法)
+ PythonコードをTorch Script IRにコンパイル.
+ 専用コンパイラがモデルのすべてをJIT化しようとするが, コンパイラが理解できないモデル構成は失敗する.
+ モデルパラメータの勾配計算をOFFにする必要がない.
+ IRスクリプトの中身を見たり, グラフ表現で表示が可能.
```
~~
model = UserModel()

# JIT化
scripted_jit_model = torch.jit.script(model)

# 保存
torch.jit.save(scripted_jit_model, "scripted_jit_model.pt")

# 読み込み
load_model = torch.jit.load("scripted_jit_model.pt")
```
