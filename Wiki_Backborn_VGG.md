# VGG系
+ Conv2D(3x3), MaxPooling2D、Linear(FCL)のみから構成
+ 11層, 13層, 16層, 19層の4種類がある
+ 16層と19層が有名
+ 層は(Convolution+Activation)の個数

## 参考
+ VGG系 https://agirobots.com/deep-learning-2020-vggnet/
+ VGG16/VGG19 https://www.utakata.work/entry/2021/03/01/070000

## VGG16


## VGG19
+ パラメータ数: 143,667,240

Layers
| Index | Name | Params |
| :-- | :-- | :-- |
| 0 | Conv2d | in_channels:3, out_channels:64, kernel_size:3, stride:1, dilate:1 |
| 1 | Conv2d | in_channels:64, out_channels:64, kernel_size:3, stride:1, dilate:1 |
| 2* | MaxPool2d | kernel_size:2, stride:2, padding:0 |
| 3 | Conv2d | in_channels:64, out_channels:128, kernel_size:3, stride:1, dilate:1 |
| 4 | Conv2d | in_channels:128, out_channels:256, kernel_size:3, stride:1, dilate:1 |
| 5* | MaxPool2d | kernel_size:2, stride:2, padding:0 |
| 6 | Conv2d | in_channels:128, out_channels:256, kernel_size:3, stride:1, dilate:1 |
| 7 | Conv2d | in_channels:256, out_channels:256, kernel_size:3, stride:1, dilate:1 |
| 8 | Conv2d | in_channels:256, out_channels:256, kernel_size:3, stride:1, dilate:1 |
| 9 | Conv2d | in_channels:256, out_channels:256, kernel_size:3, stride:1, dilate:1 |
| 10* | MaxPool2d | kernel_size:2, stride:2, padding:0 |
| 11 | Conv2d | in_channels:256, out_channels:512, kernel_size:3, stride:1, dilate:1 |
| 12 | Conv2d | in_channels:512, out_channels:512, kernel_size:3, stride:1, dilate:1 |
| 13 | Conv2d | in_channels:512, out_channels:512, kernel_size:3, stride:1, dilate:1 |
| 14 | Conv2d | in_channels:512, out_channels:512, kernel_size:3, stride:1, dilate:1 |
| 15* | MaxPool2d | kernel_size:2, stride:2, padding:0 |
| 16 | Conv2d | in_channels:512, out_channels:512, kernel_size:3, stride:1, dilate:1 |
| 17 | Conv2d | in_channels:512, out_channels:512, kernel_size:3, stride:1, dilate:1 |
| 18 | Conv2d | in_channels:512, out_channels:512, kernel_size:3, stride:1, dilate:1 |
| 19 | Conv2d | in_channels:512, out_channels:512, kernel_size:3, stride:1, dilate:1 |
| 20* | MaxPool2d | kernel_size:2, stride:2, padding:0 |
| 21 | Linear | in_channels:H_20 * W_20 * 512, out_channels:4096 |
| 22 | Linear | in_channels:4096, out_channels:4096 |
| 23 | Linear | in_channels:4096, out_channels:1000 |

