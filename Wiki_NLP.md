# Survey of NPL Models

### 参考
+ Attention Is All You Need https://arxiv.org/abs/1706.03762
+ 
+ 


### NLP Models
| Year | Name | Feature | Base | License | Ref.Acc | Note |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| - | RNN | 1.TimeSeriesExpand | (4)- | (5)- | (6)- | 1.勾配消失や勾配爆発が頻発する<br> 2.学習が難しい |
| - | LSTM | 1.Gates<br> 2.Cell Memory | (4)- | (5)- | (6)- | 長いトークンを扱うことが苦手 |
| - | GRU | Simple Gates | (4)- | (5)- | (6)- | LSTMをシンプル化したモデル |
| - | Seq2Seq-Net | Traslation | (4)- | (5)- | (6)- | (7)- |
| - | Transformer | 1.Attention<br> 2.Encoder-Decoder | (4)- | (5)- | (6)- | 1.長いトークンに対応<br> 2.NPLの基本モデルとなった |
| (1)- | (2)- | (3)- | (4)- | (5)- | (6)- | (7)- |


