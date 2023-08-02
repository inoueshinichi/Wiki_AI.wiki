# 2D Pose Estimation of human

## Link
+ OpenPose https://github.com/inoueshinichi/Learn_AI_PoseEstimation_Task/wiki/OpenPose
+ PoseNet example https://github.com/tensorflow/examples/tree/master/lite/examples/pose_estimation/raspberry_pi
+ PoseNet Python API https://github.com/tensorflow/examples/blob/master/lite/examples/pose_estimation/raspberry_pi/ml/posenet.py

### Method of linking keypoint of human body
| Scheme | 説明 |
| :-- | :-- |
| top-down (Single-persion) | 前段階で物体検出で対象人物1人を特定する. Faster R-CNNを用いたregion特徴量を用いる |
| bottom-up (Multi-persion) | 画像に写る人物全員を一括対象にする. |

### Pose Estimation Models
| Year | Name | Feature | Base | Ref.Acc | License | Note |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| 2017 | OpenPose | Heatmap, Part Affinity Field, StageModules | VGG-19 | - | - | - |
| 2019 | OpenPose CMU | additional face, hand | - | - | - | - |
| (1)  | (2)- | (3)- | (4)- | (5)- | (6)- | (7)- |