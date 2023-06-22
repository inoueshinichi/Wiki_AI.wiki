### 参考
+ ONNXモデル https://onnx.ai/index.html
+ ONNXモデル サポート体制 https://onnx.ai/supported-tools.html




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

### ONNXのランタイム(Python環境)
```
import onnxruntime
import onnxruntime-gpu

sess = onnxruntime.InferenceSession("seg_model.onnx")
input_name = sess.get_inputs()[0].name
pred_onnx = sess.run(None, {input_name: batch})
```
+ ONNXのランタイムAPIは, セッションを用いてモデルを定義し, 名前付きの入力セットを指定してrunメソッドを呼び出す.
+ Define and Run (静的グラフで計算を扱う場合と同じ. Tensorflowが採用している方法)
+ Define by Run (動的グラフ: Pytorchが採用している方法)

### (Python, C++) x (直接モデル, JIT化モデル)
| 番号 | 言語 | モデルの性質 | 推奨用途 |
| :-- | :-- | :-- | :-- |
| 1 | Python | 直接モデル | Web Server-Client Model |
| 2 | C++ | 直接モデル | 強いて言えば, OS組み込み. ただし, C++の直接モデルの作成に手間がかかる. |
| 3 | Python | JIT化モデル | GILを回避したいPython環境 |
| 4 | C++ | JIT化モデル | 組み込み環境, モバイル環境 |

### グッドパターン
+ モデルの作成と学習をPython環境で行う.
+ モデル(学習済みパラメータ込み)は, JIT化モデルやONNXモデルにシリアライズする.
+ 推論環境でシリアライズしたモデルを展開して推論させる.
+ ただし, Python環境以外でモデル推論を行って高速化できる効果は10%以下であることがほとんどである.

### 1. Python x 直接モデル
```
# モデルはPythonプログラムで記述されている
from nn_model_module import UserModel
model = UserModel.to(device=device)

# 学習
~~

# モデルパラメータの保存(cpu)
torch.save(model.to(device='cpu').state_dict(), "path/to/model_param_weights.pt")

# モデルパラメータの読み込み(cpu)
model.load_state_dict(torch.load("path/to/model_param_weights.pt", map_location='cpu'))
```


### 2. C++ x 直接モデル

### 3-1. Python x JIT化モデル (trace関数を使用したJIT化の方法)
+ trace関数を使用する前にシリアライズしたいモデルのパラメータの勾配計算を全てOFFにする.
+ `torch.no_grad()`コンテキストマネージャ(with)内でtraceしたとしても, `torch.no_grad()`の外部でモデルを実行すると勾配を計算してしまう.
+ `p.requires_grad_(False)`が必要.
+ ダミー入力を作成してシリアライズ時にtrace関数に渡す.
+ ダミー入力でトレースしたモデル内経路のみを記憶する.
```
~~
model_params_dict = torch.load("path/to/model_best_params.state", map_location='cpu')
model = UserModel()
model.load_state_dict(model_params_dict['model_state'])
model.eval()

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
+ PythonコードをTorch Script IR (Intermidiate Rpresentation)にコンパイル.
+ Torch Scriptは, 静的型付きプログラム.
+ ダミー入力が必要ない.
+ 専用コンパイラがモデルのすべてをJIT化しようとするが, コンパイラが理解できないモデル構成は失敗する. その際, 警告が出る.
+ モデルパラメータの勾配計算をOFFにする必要がない.
+ IRスクリプトの中身(scripted_jit_model.code)を見たり, グラフ表現(scripted_jit_model.graph)で表示が可能.
+ TorchScriptプログラムへの変換の際, 自動的に型を推論するが, スクリプト化された関数のテンソルでない型の引数には型を提示する必要がある.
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

### 4. C++ x JIT化モデル (読み込みと推論のみ)
+ C++環境では, モデルの作成・学習・保存は避ける.
+ JIT化モデルまたはONNXモデルの読み込みと推論に集中する.
```
#include "torch/script.h"

#define cimg_use_jpeg;

#include "CImg.h"

using namespace cimg_library;

#include <iostream>
#include <vector>

int main(int argc, char** argv)
{
  if (argc != 4)
  {
      std::cerr << "Call as " << argv[0] 
          << " model.pt input.jpg output.jpg"
          << std::endl;
      return 1;
  }

  // 任意のライブラリで画像データを読み込む(今回はCImg)
  CImg<float> image(argv[2]);
  
  // 画像のリサイズ
  image = image.resize(227, 227);

  // torch::ArrayRef<T>を間に挟んでtorch::tensorを作成する.
  // torch::ArrayRef<T>は画像メモリへの参照方法を提供する.
  auto input_ = torch::tensor(torch::ArrayRef<float>(image.data(), image.size()));

  // torch::tensorの形状変更と[0,1]正規化
  auto input = input_.reshape({1, 3, image.height(), image.width()}).div_(255); // [0,1]正規化

  // JIT化したネットワークモデルの読み込み
  auto module = torch::jit::load(argv[1]); // "path/to/model.pt"

  // 入力torch::tensorをすべての型を許容する変数torch::jit::IValueに代入
  std::vector<torch::jit::IValue> inputs;
  inputs.push_back(input);

  // モデルによる推論
  auto output = model.forward(inputs).toTensor();
  auto output = output_.congiguous().mul_(255); // torch::tensorのメモリは連続していない場合があるので, 連続化 & [0,1] -> [0,255]スケール化
 
  // 出力画像Tensorを画像形式に戻す
  CImg<float> out_img(output.data_ptr<float>(), 
                        output.size(2),
                        output.size(3),
                        1,
                        output.size(1));
   out_img.save(argv[3]);

  return 0;
}
```

### モバイル環境へのデプロイ
現在, `PyTorch Mobile`としてPytorchエコシステム内で開発が進行中...  
しかしながら, ベータ版なので, 下記の各モバイルプラットフォーム毎のデプロイ方法を推奨.  
+ Pytorch Mobile https://pytorch.org/mobile/home/
+ iOS https://github.com/inoueshinichi/Wiki_AI/wiki/Wiki_pytorch_deploy_mobile_ios
+ Android https://github.com/inoueshinichi/Wiki_AI/wiki/Wiki_pytorch_deploy_mobile_android
