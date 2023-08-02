# DLフレームワーク間のモデル変換に関するメモ

## 対象フレームワーク
| Framework | Version | Training | Inference | 量子化対応 | 用途 |Inc. |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| Pytorch(Torch) | > 2.x | ◯ | ◯ | × | 研究/Deploy | Meta |
| Tensorflow(TF) | > 2.x | ◯ | ◯ | ◯ | 研究/Deploy | Google |
| Tensorflow Lite(TF Lite) | > 2.x | × | ◯ | ◯ | モバイル/エッジ | Google |
| CoreML | - | CreateML | ◯ | ◯ | モバイル | Apple |
| MLKit | - | - | ◯ | - | モバイル | Google |
+ Tensorflow Lite: Java、Swift、Objective-C、C++、Python 
+ Tensorflow Lite: Android, iOS, Linux armv7l(e.g. Raspberry Pi 2,3,4, or Raspberry Pi OS 32bit for Zero 2), Linux aarch64（e.g. Debian ARM64 for Raspberry Pi 3,4), Linux x86_64
+ Tensorflow Lite: Microcontrollers https://www.tensorflow.org/lite/microcontrollers?hl=ja
+ Tensorflow Lite Delegate (Accelerator): https://www.tensorflow.org/lite/performance/delegates?hl=ja
+ Tensorflow Lite 最適化(量子化,プルーニング,クラスタリング): https://www.tensorflow.org/lite/performance/model_optimization?hl=ja

### 変換表　
| Framework | Torch | TF | TF Lite | CoreML | MLKit |
| :-- | :-- | :-- | :-- | :-- | :-- |
| Torch | - | ONNX | - | △ | ◯ |
| TF | ONNX | - | TF Lite Converter | ◯ | ◯ |
| TF Lite | (×) | (×) | - | ◯ | ◯ |
| CoreML | (×) | (×) | (未) | - | (未) |
| MLKit | (×) | (×) | (未) | (未) | - |

## デプロイ ワークフロー
+ 現状, モバイル/エッジ用のモデル管理フレームワークには, TFLiteモデルが最適.
1. Torch(訓練/訓練済み) -[ONNX]-> TFモデル -[TF Lite Converter]-> TF Liteモデル -> CoreML/MLKit
2. Torch(訓練/訓練済み) -[ONNX]-> CoreML/MLKit
3. TF(訓練/訓練済み) -[TF Lite Converter]-> TF Liteモデル -> CoreML/MLKit
4. CreateML(訓練/訓練済み) -> CoreML  ※ only Apple

## 各フレームワークのモデルと重みパラメータのファイル形式
| Framework | Modelファイル | Weightsファイル | Model&Weightsファイル |
| :-- | :-- | :-- | :-- |
| Torch | `*.pth` | `*.pth` | `*.pth` |
| TF | `` | `` | `` |
| TF Lite | `` | `` | `*.tflite` |
| CoreML | `` | `` | `*.mlmodel` |
| MLKit | `` | `` | `` |

## Torchモデルの変換

### Torch -> TF

### Torch -> TF Lite

### Torch -> CoreML

### Torch -> MLKit

### TF -> Torch

## TFモデルの変換

### TF -> Torch

### TF -> TF Lite

### TF -> CoreML

### TF -> MLKit

## TF Liteモデルの変換

### TF Lite -> CoreML

### TF Lite -> MLKit

## CoreMLモデルの変換

### CoreML -> TF Lite

### CoreML -> MLKit

## MLKitモデルの変換

### MLKit -> TF Lite

### MLKit -> CoreML
