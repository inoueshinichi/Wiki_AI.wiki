# List of Data Augmentation

### 参考
+ AugMix https://ai-scholar.tech/articles/data-augmentation/AugMix
+ AutoAugment https://qiita.com/kuz44ma69/items/ad5beac17c228e75b8fe
+ Transforms of torch https://pystyle.info/pytorch-list-of-transforms/


### PytorchのTransformsが提供する変換用関数オブジェクト一覧

#### 複数のTransformのまとめ役
| 名前 | IN | OUT | 内容 |
| :-- | :-- | :-- | :-- |
| Compose | Any | Any | 複数Transformをまとめる |
| RandomApply | Any | Any | Compose with each Random |
| RandomChoice | Any | Any | Compose with Random Choice |
| RandomOrder | Any | Any | Compose + ランダムに順序を入れ替える |

#### 画像操作
| 名前 | IN | OUT | 内容 |
| :-- | :-- | :-- | :-- |
| Pad | PILImg/Tensor | PILImg/Tensor | Padding |
| CenterCrop | PILImg/Tensor | PILImg/Tensor | - |
| FiveCrop | PILImg/Tensor | PILImg/Tensorのタプル | 4隅+中央 |
| TenCrop | PILImg/Tensor | PILImg/Tensorのタプル | (4隅+中央)x左右反転=10 |
| Resize | PILImg/Tensor | PILImg/Tensor | - |
| GaussianBlur | PILImg/Tensor | PILImg/Tensor | - |
| Grayscale | PILImg/Tensor | PILImg/Tensor | - |

#### データ拡張
| 名前 | IN | OUT | 内容 |
| :-- | :-- | :-- | :-- |
| AugMix | - | - | 画像拡張した複数画像を凸結合した学習データを使用する |
| AutoAugment | PILImg/Tensor | PILImg/Tensor | AutoAugmentを行う |
| RandAugment | PILImg/Tensor | PILImg/Tensor | RandAugmentを行う |
| TrivialAugmentWide | PILImg/Tensor | PILImg/Tensor | TrivialAugmentWideを行う |
| AutoAugmentPolicy | - | - | - |

#### データ形式の変換
| 名前 | IN | OUT | 内容 |
| :-- | :-- | :-- | :-- |
| ConvertImageDtype | Tensor | Tensor | 画像の型を変換する |
| PILToTensor | PILImg | Tensor | PIL画像をTensorに変換 |
| ToTensor | PILImg | Tensor | PILToTensor + `[0,1]`スケーリング |
| ToPILImage | Tensor | PILImg | tensor,ndarrayをPIL画像に変換する |

#### 写像系
| 名前 | IN | OUT | 内容 |
| :-- | :-- | :-- | :-- |
| LinearTransformation | Tensor | Tensor | 任意のTensorを1次元ベクトルに変形してから線形変換を行う |
| ElasticTransform | - | - | - |
| Normalize | Tensor | Tensor | 標準化 (mean,var)が必要 |
| ColorJitter | PILImg/Tensor | PILImg/Tensor | 揺らぎのある輝度を作る |
| Lambda | Any | Any | 任意の変換用関数オブジェクト |
| InterpolationMode | - | - | - |

#### ランダム系
| 名前 | IN | OUT | 内容 |
| :-- | :-- | :-- | :-- |
| RandomAffine | PILImg/Tensor | PILImg/Tensor | アフィン変換 |
| RandomAdjustSharpness | PILImg/Tensor | PILImg/Tensor | 鮮鋭化 |
| RandomAutocontrast | PILImg/Tensor | PILImg/Tensor | コントラスト変換 |
| RandomCrop | PILImg/Tensor | PILImg/Tensor | 切り抜き |
| RandomEqualize | PILImg/Tensor | PILImg/Tensor | ヒストグラム平坦化 |
| RandomErasing | PILImg/Tensor | PILImg/Tensor | 領域削除(to 黒) |
| RandomHorizontalFlip | PILImg/Tensor | PILImg/Tensor | Hフリップ |
| RandomInvert | PILImg/Tensor | PILImg/Tensor | ネガポジ |
| RandomVerticalFlip | PILImg/Tensor | PILImg/Tensor | Vフリップ |
| RandomPerspective | PILImg/Tensor | PILImg/Tensor | 射影変換 |
| RandomPosterize | PILImg/Tensor | PILImg/Tensor | ポスタリゼーション |
| RandomResizedCrop | PILImg/Tensor | PILImg/Tensor | リサイズクロップ |
| RandomRotation | PILImg/Tensor | PILImg/Tensor | 回転 |
| RandomSolarize | PILImg/Tensor | PILImg/Tensor | ソラリゼージション |