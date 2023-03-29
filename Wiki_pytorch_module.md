### 参考
+ Container https://pytorch.org/docs/stable/nn.html#module-torch.nn.utils

### Module APIとFunctional API
+ Module APIは`torch.nn.Module`クラスを継承してステートフルなネットワークコンポーネントを作る
+ Functional APIは`torch.nn.functional`モジュールを使用して, ステートレス(単純な関数)のネットワークコンポーネントを作る

### Module API
##### メリット
+ モデルを標準出力に出した際にネットワーク情報がすべて表示される
+ モデルの量子化の際に, ステートレス, ステートフルに関わらずすべてのコンポーネントが状態を持つようにしなければならないので, プログラム変更が必要ない.
##### デメリット
+ `nn.Module`を継承した独自クラスの`__init__`ですべてのコンポーネントのインスタンス化をするので, モデルのメモリ量が増える.
+ `__init__`にステートフルとステートレスの両方が記述されるので, プログラムの観点からは汚い

### Functional API
##### メリット
+ `nn.Module`を継承した独自クラスの`__init__`にステートフルなコンポーネント, `forward`にステートレスなコンポーネントを記述することになるので, プログラムの観点からは美しい
##### デメリット
+ モデルの量子化の際に, 独自クラスの書き換えが必要
+ モデルを標準出力に記述した際に, ステートレスなコンポーネント情報が省かれてしまう

### nn.Moduleへのサブモジュールの登録(Container)
+ nn.Moduleのインスタンスを`list`や`dict`に格納されていない最上位のメンバ変数として親`nn.Module`に入れることで, サブモジュールとして認識される.
+ `list`や`dict`に格納してサブモジュールを登録したい場合, `nn.ModuleList`, `nn.ModuleDict`を使う.

### Parameter
+ (Warning) `nn.Parameter`を持つ`nn.Module`の派生クラスをprintしても`nn.Parameter`は表示されない.
+ (Note) 直接`nn.Parameter`を`nn.Module`の派生クラスに記述するのではなく, `nn.ParameterList`や`nn.ParameterDict`でラッピングすること.
+ nn.Parameter https://pytorch.org/docs/stable/generated/torch.nn.parameter.Parameter.html#torch.nn.parameter.Parameter
+ nn.UninitializedParameter https://pytorch.org/docs/stable/generated/torch.nn.parameter.UninitializedParameter.html#torch.nn.parameter.UninitializedParameter
+ nn.UninitializedBuffer https://pytorch.org/docs/stable/generated/torch.nn.parameter.UninitializedBuffer.html#torch.nn.parameter.UninitializedBuffer

### Container
+ nn.Module https://pytorch.org/docs/stable/generated/torch.nn.Module.html#torch.nn.Module
+ nn.Sequential https://pytorch.org/docs/stable/generated/torch.nn.Sequential.html#torch.nn.Sequential
+ nn.ModuleList https://pytorch.org/docs/stable/generated/torch.nn.ModuleList.html#torch.nn.ModuleList
+ nn.MuduleDict https://pytorch.org/docs/stable/generated/torch.nn.ModuleDict.html#torch.nn.ModuleDict
+ nn.ParameterList https://pytorch.org/docs/stable/generated/torch.nn.ParameterList.html#torch.nn.ParameterList
+ nn.ParameterDict https://pytorch.org/docs/stable/generated/torch.nn.ParameterDict.html#torch.nn.ParameterDict
