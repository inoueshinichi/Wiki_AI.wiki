# DLフレームワーク間のモデル変換に関するメモ

## 対象フレームワーク
+ Pytorch(Torch) > 2.x
+ Tensorflow(TF) > 2.x
+ Tensorflow Lite(TF Lite) > 2.x
+ CoreML (Apple)
+ MLKit (Google)

### 変換表　
| Framework | Torch | TF | TF Lite | CoreML | MLKit |
| :-- | :-- | :-- | :-- | :-- | :-- |
| Torch | - | ONNX | - | - | - | △ | ◯ |
| TF | ONNX | - | TF Lite Converter | ◯ | ◯ |
| TF Lite | (×) | (×) | - | ◯ | ◯ |
| CoreML | (×) | (×) | (未) | - | (未) |
| MLKit | (×) | (×) | (未) | (未) | - |

## 各フレームワークのモデルと重みパラメータのファイル形式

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
