# Hugging Face
+ アメリカ
+ 分類, 情報抽出, 質問回答, 要約, 翻訳, テキスト生成など100以上の事前学習モデルを提供.
+ PytorchとTensorflowの両方で利用可能

## 参考
+ https://huggingface.co/docs/transformers/index
+ 


## HuggingFaceのライブラリ
+ Transformers
+ Datasets
+ Tokenizers

### 各クラスと機能
| クラス名 | 機能 |
| :-- | :-- |
| model | 事前学習済みパラメータを扱うクラス |
| configuration | ハイパーパラメータを扱うクラス |
| tokenizer | 形態素解析など言語前処理を扱うクラス |

### Transformersライブラリ
#### TrainingArgumentsモジュール
+ ハイパーパラメータの設定を扱う
+ warm-upやバッチサイズ, オプティマイザの重み減衰率を設定できる
+ 内部はPytorch
+ pytorchと連携する場合, accelerateライブラリのインストールが必要.

#### Trainerモジュール
+ Pytorchに従い, requires_grad=Falseを利用できる.
```
e.g.
# 特徴抽出器の勾配を凍結する
for param in sc_model.bert.parameters():
    param.requires_grad = False # True

# 分類器の勾配を凍結する
for param in sc_model.classifier.parameters():
    param.requires_grad = False # True

```

