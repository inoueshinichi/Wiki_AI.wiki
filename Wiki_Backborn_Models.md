# Survey of BackBorn Models for extracting features

## Backborn Models
| Year | Name | Usage | Number of parameters | URL |
| :-- | :-- | :-- | :-- |
| - | VGG19 | Image Feature Extractor | 143,667,240 | URL |


## VGG系
+ Conv2D(3x3), MaxPooling2D、Linear(FCL)のみから構成
+ 11層, 13層, 16層, 19層の4種類がある
+ 16層と19層が有名

### 参考
+ VGG系 https://agirobots.com/deep-learning-2020-vggnet/
+ VGG16/VGG19 https://www.utakata.work/entry/2021/03/01/070000

### VGG16


### VGG19

Layers
| Index | Name | Params |
| :-- | :-- | :-- |
| 0 | Conv2d | in_channels:3, out_channels:64, kernel:3, stride:1, dilate:1 |


