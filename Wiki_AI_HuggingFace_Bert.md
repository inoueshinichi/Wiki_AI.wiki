# Bertモデル from HuggingFace

## 参考
+ https://huggingface.co/docs/transformers/index
+ https://huggingface.co/transformers/model_doc/bert.html

### 基底クラス
+ BertForPreTraining

### 派生クラス
| 派生クラス名 | 用途 |
| :-- | :-- |
| BertModel | - |
| BertForMaskedLM | - |
| BertForNextSentencePrediction | - |
| BertForSequenceClassification | - |
| BertForMultipleChoice | - |
| BertForTokenClassification | - |
| BertForQuestionAnswering | - |

## Bertベースの文章要約モデルBurtSum
+ https://github.com/nlpyang/BertSum

### Bertの日本語モデル
#### 東北大学自然言語処理研究グループ
+ HuggingFace社のtransformersライブラリに組み込み済み
+ https://github.com/cl-tohoku/bert-japanese

### 日本語用のTokenizer
```
from transformers import BertJapaneseTokenizer
tokenizer = BertJapaneseTokenizer.from_pretrained("cl-tohoku/bert_base_japanese")

# token -> id
convert_tokens_to_ids()

# id -> token
convert_ids_to_tokens()
```
