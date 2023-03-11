# List of Training Style

### 参考
+ 
+ 
+ 

### Training sytle
+ Unspervised training
+ Supervised training
+ Self-Supervised training

### How do you update weights of nn-model?
| (1)-Name | (2)-Update backborn model | (3)-Update head layer | (4)-From pretrained model | (5)-Training time | (6)-How amount dataset | (7)-Note |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- | 
| Full learning | Yes | Yes | No | Long | Huge | In case of no preparing open free dataset |
| Transfer learning | Yes | Yes | Yes | Middle | Middle | We want use good weights of bottom layer pretrained for acquiring good features and optimyze　my domain solution (Special optimization) |
| Fine tuning | No | Yes | Yes | Short | Short | We want use thtraightfull good weights of bottom layer pretrained for acquiring good features (Easy optimization) |

### Self-Supervised Training (developed)
| (1)Year | (2)Name | (3)Training Style | (4)Feature | (5)Keyword | (6)Lib URL | (7)Ori URL |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| (1)2016 | (2)ジグソーパズル | (3)- | (4)- | (5)- | (6)- | (7)- |
| (1)2020 | (2)SimCLR | (3)Contrastive Learning | (4)NCE(Noise Contrastive Estimation)Loss | (5)MoCo, SwAV| (6)- | (7)-https://vissl.ai/ | - |
| (1)2020 | (2)MoCo | (3)Contrastive Learning | (4)- | (5)- | (6)- | (7)- |
| (1)2021 | (2)SimSiam | (3)Contrastive Learning | (4)- | (5)- | (6)- | (7)- |
| (1)- | (2)- | (3)- | (4)- | (5)- | (6)- | (7)- |