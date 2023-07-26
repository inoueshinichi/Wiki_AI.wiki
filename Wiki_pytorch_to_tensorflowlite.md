# Pytorchモデル形式をTensorflow-Liteモデル形式に変換する方法

## 参考
+ 変換フローまとめ https://blog.seishin55.com/entry/2020/06/06/193410?amp=1
+ TensorflowLite to CoreML https://developers-jp.googleblog.com/2020/04/tensorflow-lite-core-ml-iphone-ipad.html?m=1

## Pytorchは研究志向
+ 実装がしやすい
+ 最新研究モデルのコードはPytorchばかり
+ ハードウェア最適化に難がある
+ define and run (動的に計算グラフを作る)

## Tensorflow/keras
+ コアはTensorflow
+ 上層にコンビニエンスなkerasラッパー
+ define by run (事前に計算グラフを作る)
+ ハードウェア最適化(量子化など)に強みがある
+ 産業、モバイル、エッジ、どれでもいける

## Tensorflow Lite
+ モバイル向けに最適化したモデルを提供
+ 量子化によるメモリ量削減や計算コスト低減
+ iOS, androidの両方に対応している

## 変換フロー
Pytorch -> ONNX -> Tensorflow/keras -> Tensorflow Lite

## モデル資産管理はTensorflow(Lite)で行う事が現状の最適解
+ Pytorch Mobileも開発中だが、もう少しかかる
+ iOSならONNXからCoreMLに直接変換できる


