# 関数ノードの微分と連鎖律

## Reduceノード

### 加算ノード

#### 関数
```math
    z = x + y
```

#### 逆伝搬勾配
```math
\begin{eqnarray}
    \frac{\partial{z}}{\partial{x}} &=& 1 \
    \frac{\partial{z}}{\partial{y}} &=& 1
\end{eqnarray}
```
<hr>

### 乗算ノード

#### 関数
```math
    z = x*y
```

#### 逆伝搬勾配
```math
\begin{eqnarray}
    \frac{\partial{z}}{\partial{x}} &=& y \
    \frac{\partial{z}}{\partial{y}} &=& x
\end{eqnarray}
```
<hr>

## Activation ノード

### sigmoidノード

#### 関数
```math
    y(x) = \frac{1}{1 + \exp(-x)}
```

#### 逆伝搬勾配
```math
    y'(x)= y(1-y)
```
<hr>

### tanhノード

#### 関数
```math
    y(x) = tanh(x) = \frac{\exp(x) - \exp(-x)}{\exp(x) + \exp(-x)}
```

#### 逆伝搬勾配
```math
    y'(x) = 1 - y^{2}
```
<hr>

### ReLUノード

#### 関数
```math
y(x) = \left\{
\begin{array}{ll}
x & (x > 0) \\
x & (x \leq 0)
\end{array}
\right.
```

#### 逆伝搬勾配
```math
y'(x) = \left\{
\begin{array}{ll}
1 & (x > 0) \\
0 & (x \leq 0)
\end{array}
\right.
```
<hr>







