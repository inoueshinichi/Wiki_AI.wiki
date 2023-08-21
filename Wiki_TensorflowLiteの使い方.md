# Tensorflow Lite の使い方の基本

## 参考
+ google tf examples https://github.com/tensorflow/examples/tree/master
+ google tflite examples (for mobile and edge) https://github.com/tensorflow/examples/tree/master/lite/examples
+ google tflite-support https://github.com/tensorflow/tflite-support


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

## 計算グラフの各ノードから情報を取得する
```
# 入力ノードの情報を取得
input_{情報名} = interpreter.get_input_details()[ノードインデックス][文字列]

# 出力ノードの情報を取得
output_{情報名} = interpreter.get_output_details()[ノードインデックス][文字列]
```

## 計算グラフの実行
```
# 入力ノードの入力データを格納
input_index = interperter.get_input_details()[ノードインデックス]['index']
interpreter.set_tensor(input_index, input /* e.g. {numpy配列}*/) # e.g. (1,H,W,C)

# 実行
interpreter.invoke()

# 出力ノードから計算結果を取得
output_index = interpreter.get_output_details()[ノードインデックス]['index']
output /*e.g numpy配列*/ = interpreter.get_tensor(output_index)
```