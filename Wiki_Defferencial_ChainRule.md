# 関数ノードの微分と連鎖律

## sigmoid関数ノード
```math
    y(x) = \frac{1}{1 + \exp(-x)}
```

### 逆伝搬勾配
```math
    y'(x)= y(1-y)
```

## tanh関数ノード
```math
    y(x) = tanh(x) = \frac{\exp(x) - \exp(-x)}{\exp(x) + \exp(-x)}
```

### 逆伝搬勾配
```math
    y'(x) = 1 - y^{2}
```

## 加算ノード
```math
    z = x + y
```

### 逆伝搬勾配
```math
\begin{eqnarray}
    \frac{\partial{z}}{\partial{x}} &=& 1 \
    \frac{\partial{z}}{\partial{y}} &=& 1
\end{eqnarray}
```