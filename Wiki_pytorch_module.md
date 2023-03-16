### 参考
+ 


### nn.Moduleへのサブモジュールの登録
+ nn.Moduleのインスタンスを`list`や`dict`に登録格納されていない最上位のメンバ変数として親`nn.Module`に入れることで, サブモジュールとして認識される.
+ `list`や`dict`に格納してサブモジュールを登録したい場合, `nn.ModuleList`, `nn.ModuleDict`を使う.

