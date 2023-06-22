# Survey of 3D Models

### 参考
+ NeRF(Neural Radiance Field) https://www.matthewtancik.com/nerf

### 3D Models
| Year | Name | Feature | Base | License | Ref.Acc | Note |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- | 
| 2020 | NeRF | 1.新規視点画像生成<br> 2.陰関数表現による微分可能モデル(Neural Radiance Field関数) | (4)- | (5)- | (6)- | (7)- |

### NeRF (Mildenhall, 2020)
+ 新規視点画像生成.
+ 異なる視点の複数枚の画像集合からMLPでモデル化したオブジェクトとシーンを最適化して3次元構造を学ぶ.
+ ボリュームレンダリング法で画像生成.
+ シーンを連続的な陰関数で表現することで, 微分可能モデルとしている.
+ 微分可能ボリュームレンダリング法
+ 画像＋カメラ(内部・外部)パラメータ
+ COLMAP -> カメラパラメータの事前推定.
+ 1オブジェクトにつき, 1回のデータ収集と学習が必要.
+ Neural Radiance Field関数 (陰関数)