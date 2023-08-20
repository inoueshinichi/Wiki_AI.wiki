# Tensorflow Lite の使い方の基本

## 参考
+
+


## Tensorflow Lite(TFLite)モジュールの読み込み
```
try:
  # 軽量なtflite.runtimeモジュールを使用する場合(組み込みの場合は推奨)
  from tflite_runtime.interpreter import Interpreter
except:
  # Tensorflowモジュールを使用する場合(モジュールのデータサイズ大)
  import tensorflow as tf
  # インタープリタ(計算グラフ解析オブジェクト)
  Interpreter = tf.lite.Interpreter
```

## モデル(計算グラフ)の読み込み
```
# インタプリタ作成
interperter = Interpreter(model_path={モデルファイルのパス}, num_thread={ワーカースレッド数})
# メモリ領域の確保
interpreter.allocate_tensors()
```