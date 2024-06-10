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

## BertForMaskedLMモデル
```
# 出力形式
y = mask_model(x)

# おそらく名前付きタプル 長さ=1 MaskedLMOutput(loss=None, logits=tensor, hidden_states=None, attentions=None)
# y[0]でtensorを取り出す

# 文章が連続しているかの判定
concat_tokens = tokenizer(text1, text2, return_tensor="pt")
concat_tokens["input_ids"] # Token Embeddings
concat_tokens["token_type_ids"] # Segment Embeddings
concat_tokens["attention_mask"] # Attention Mask

# 日本語ニュースの分類
# ファインチューニング用のデータ「livedoorニュースコーパス」を使用
# livedoorニュース内のクリエイティブコモンズライセンスが適用されるニュースを収集してHTMLタグを取り除いて作成したもの

"""
9つのカテゴリ
1. トピック・ニュース
2. Sports Watch
3. ITライフハック
4. 家電チャンネル
5. MOVIE ENTER
6. 独女通信
7. エスマックス
8. livedoor
9. Peachy

コーパスURL
https://www.rondhuit.com/download.html

# wgetはデフォルトでファイルに保存する
# `- O -`: ダウンロードしたファイルを標準出力に吐くオプション
$ wget {URL} - O - | tar xvf - -C /your/path/to/dir

# curlはデフォルトで標準出力に吐く
# tar xvfの`-`オプションは, 標準入力から受け取るオプション
# tar xvfの`-C`オプションは, 解凍先ディレクトリを指定するオプション
$ curl {URL} | tar xvf - -C /your/path/to/dir
"""

# モデル保存(save)
jp_sc_model.save_pretrained("your/path/to/dir")
jp_tokeninzer.save_pretrained("your/path/to/dir")

# モデル読み込み(load)
loaded_model = BertForSequenceClassification.from_pretrained("your/path/to/dir")
loaded_jp_tokenizer = BertJapaneseTokenizer.from_pretrained("your/path/to/dir")
```