# 関数ノードの微分と連鎖律

## sigmoid関数
```math
    y(x) = \frac{1}{1 + \exp(-x)}
```

### 逆伝搬勾配
```math
    y'(x)= y(1-y)
```

## tanh関数
```math
    y(x) = tanh(x) = \frac{\exp(x) - \exp(-x)}{\exp(x) + \exp(-x)}
```

### 逆伝搬勾配
```math
    y'(x) = 1 - y^{2}
```