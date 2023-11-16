# 関数ノードの微分と連鎖律
+ L : 損失関数
+ E : 対象ノードの下流から逆流してきた誤差

## Reduceノード

### 加算ノード

#### 関数
```math
    z = x + y
```

#### 逆伝搬勾配
```math
\begin{eqnarray}
    \frac{\partial{L}}{\partial{x}} &=& 1 * E \
    \frac{\partial{z}}{\partial{y}} &=& 1 * E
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
    \frac{\partial{L}}{\partial{x}} &=& y * E \
    \frac{\partial{L}}{\partial{y}} &=& x * E
\end{eqnarray}
```
<hr>

## Affineノード

### Affineレイヤ
#### 関数
```math
    \boldsymbol{Y} = \boldsymbol{X} \cdot \boldsymbol{W} + \boldsymbol{B}
```

#### 逆伝搬勾配
```math
\begin{eqnarray}
    \frac{\partial{L}}{\partial{\boldsymbol{X}}} &=& \frac{\partial{L}}{\partial{Y}} \cdot \boldsymbol{W}^T \
    \frac{\partial{L}}{\partial{\boldsymbol{Y}}} &=& \boldsymbol{X}^T \cdot \frac{\partial{L}}{\partial{Y}}\
    \frac{\partial{L}}{\partial{\boldsymbol{B}}} &=& \sum_{axis=0} \frac{\partial{L}}{\partial{\boldsymbol{Y}}}
\end{eqnarray}
```
<hr>

## Softmaxノード
### Softmaxレイヤ

#### 関数
```math
    y_{k}(a_{k}) = \frac{\exp(a_k)}{\sum_{i=1}^{n} \exp(a_{i})}
```

#### 逆伝搬勾配
```math
    \frac{L}{a_{k}} = y_{k} - E_{k}
```
<hr>

## 損失ノード

### 2乗和誤差

#### 関数
```math
    L = \frac{1}{2}\sum_{k} (y_{k} - t_{k})^2
```

#### 逆伝搬勾配
```math
    
```

### 交差クロスエントロピー誤差

#### 関数
```math
    L = -\sum_{k} t_{k} \log(y_{k})
```

#### 逆伝搬勾配
```math
    \frac{L}{y_{k}} = - \frac{t_{k}}{y_{k}}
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
y(x) =
\begin{cases}
x & (x > 0) \\
0 & (x \leq 0)
\end{cases}
```

#### 逆伝搬勾配
```math
y'(x) = 
\begin{cases}
1 & (x > 0) \\
0 & (x \leq 0)
\end{cases}
```
<hr>







