# PytorchによるGPU計算速度の計測方法
+ 2パターンある
+ torch.cuda.synchronize()のみ利用する方法
+ torch.cuda.Eventとtorch.cuda.synchronize()の2つを利用する方法

## 参考
+ 


## 計測方法 1
+ torch.cuda.synchronize()
```
torch.cuda.synchronize()
start = time.time()
# 計測したい部分の開始
with torch.no_grad():
  out = model_gpu(input_batch_gpu)
# 計測したい部分の終了
torch.cuda.synchronize()
end = time.time()
elapsed_time = end - start # [s]
print(f"[Elampsed Time of GPU] {elapsed_time:.3f}[s]")
```

## 計測方法 2
1. 開始用と終了用のtorch.cuda.Eventを作成
2. 測定したい関数の前後でrecord()を呼ぶ
3. GPU処理が終わるまで待機するためにtorch.cuda.synchronize()を呼ぶ
4. 開始用と終了用のEventを用いて計測
```
start = torch.cuda.Event(enable_timing=True)
end = torch.cuda.Event(enable_timing=True)

start.record()
# 計測したい部分開始
with torch.no_grad():
  out = model_gpu(input_batch_gpu)
# 計測したい部分終了
end.record()
torch.cuda.synchronize()
elapsed_time = start.elapsed_time(end) / 1000 # [s]
print(f"[Elampsed Time of GPU] {elapsed_time:.3f}[s]")
```