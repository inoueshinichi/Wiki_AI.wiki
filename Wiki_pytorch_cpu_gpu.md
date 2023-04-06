### 参考
+ 
+ 
+ DistributedDataParallel https://pytorch.org/tutorials/intermediate/ddp_tutorial.html

### ホストPCで使えるデバイスの判別(CPUとGPU)
```
# 初期設定
# GPUが使えるか確認
device = (torch.device('cuda') if torch.cuda.is_available() else torch.device('cpu'))
print("使用デバイス: ", device)

# ネットワークがある程度固定であれば、高速化される
torch.backends.cudnn.benchmark = True
```
+ CPUしか使えない環境 -> `cpu`
+ GPUが使える環境 -> `cuda`, `cuda:0`, `cuda:1`, ...

### GPUデバイスの個数を取得
```
device_count = torch.cuda.device_count()
```

### モデルパラメータのGPUへの転送
+ `model.to(device)`を使用することで, ネットワークのモデルパラメータをCPUメモリからGPUメモリにコピーすることができる.
+ オプティマイザの指定前にCPUからGPUに転送すること. そうしないと, オプティマイザがCPU上のモデルパラメータを更新してしまう.
```
model = Net().to(device='cuda')

# 訓練に使用するシステム(ホストPC)が2つ以上のGPUを持つ場合, 
# nn.DataParalellクラスを使用することで, GPU間で作業を分散させ, 
# 結果を集計し, パラメータ更新の同期を取ることができる.
# 結果, 訓練スピードが上がる.
if torch.cuda.device_count() > 1:
  model = nn.DataParallel(Net()) # モデルのラップ
model = model.to(device='cuda')

~~
optim = torch.optim.SGD(lr=0.001, momentum=0.99)
~~~
```
+ 分散処理に関して, 1台のホストPCで複数GPUを持つ場合は, `nn.DataParallel`を使用する. 
+ `nn.DistributedDataParallel`は, 2つ以上のGPUあるいはマシン(PC)で作業を分担させる際に使用する. 詳細設定が可能.

### モデルへの入力テンソルのGPUへの転送
+ `.to`を使用することで, dataloaderから取得したテンソルをCPUメモリからGPUメモリにコピーして, 自動的にGPU上で計算させることができる.
```
def training_loop(...)
  for epoch in range(1, 1 + n_epochs):
    for batch_inputs, batch_labels in dataloader:
      batch_inputs = batch_inputs.to(device='cuda') # CPU -> GPU
      batch_labels = batch_labels.to(device='cuda') # CPU -> GPU
      batch_outputs = model(batch_inputs)
      batch_loss = loss_fn(batch_outputs, batch_labels)
      
      optimizer.zero_grad()
      batch_loss.backward()
      optimizer.step()
   
      loss_train += (batch_loss.item() / len(dataloader))
```

### モデルの書き出しと読み込み
+ CPU上のモデルパラメータとGPU上のモデルパラメータの扱いは異なる
+ CPU上のモデルパラメータを書き出す(保存)した場合, 読み込みの際にCPU上のモデルパラメータと見なされる
+ `torch.save`で保存したモデルパラメータがCPUかGPUわからなくなるので, `torch.load`で`map_location=device`と引数を渡すことで, パラメータの自動変換ができる
```
# Save
torch.save(model.to(device='cpu').state_dict(), 'path/to/weights_of_model.pt`) # CPU上のモデルパラメータとして保存

# Load
loaded_model = Net().to(device=device) # CPU or GPU
loaded_model.load_state_dict(torch.load('path/to/weights_of_model.pt', map_location=device)) # ホストPCのデバイス(CPU or GPU)に変換してから読み込む
```
+ ベストプラクティスは, CPU上のパラメータで書き出して, GPU上パラメータに変換して読み込む