# 重み付き損失関数
+ 特定の教師データに対して, ネットワークの予測結果と正解(カテゴリ値/実数値)がかけ離れていた場合に, 重みの更新量を調整する.

```math

Loss = \alpha * Loss1(\because \quad　if \quad　output \quad　is \quad　A) + (1 - \alpha) Loss2(\because \quad　if \quad　output \quad　is \quad　B)

```