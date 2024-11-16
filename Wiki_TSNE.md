# TSNEによる次元削減
+ 優秀だが時間がかかる

## 参考
+ https://scikit-learn.org/stable/modules/generated/sklearn.manifold.TSNE.html
+ https://qiita.com/g-k/items/120f1cf85ff2ceae4aba

## T-SNE
```
from sklearn.manifold import TSNE

t_sne = TSNE(n_components=2,
             random_state=0)

x_reduced = t_sne.fit_transform(x)
```