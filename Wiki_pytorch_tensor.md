# Pytorchのテンソルに関するまとめ情報

## 参考
+
+

## GPUデバイス上のテンソルをコピーして計算グラフから切り離してCPUデバイスに移す方法
+ `tensor.clone().detach().to(device='cpu')`
+ `tensor.cpu()`

## CPUデバイス上にテンソルをコピーしてnumpyに変換する方法
+ `tensor.cpu().numpy()`

## tensor.detach()
+ 参照系
+ 同一デバイス(cpu,gpu,tpu)上に新しいテンソルを作る
+ 計算グラフから切り離される
+ required_grad=False
+ テンソルの値は元テンソルと共有

## tensor.clone()
+ コピー系
+ 同一デバイス上に新しいテンソルを作る
+ clone元のテンソルに微分が流れ込む
+ required_grad=False
+ retain_grad()で微分可能(required_grad=True)になる
+ 基本は, backward()による微分値の流れ込みはない

## tensor.cpu()
+ cpuへのclone()
+ cpu上に新しいテンソルを作る
+ required_grad=False
+ retain_grad()で微分可能になる
+ 基本は, backward()による微分値の流れ込みはない

## tensor.numpy()
+ テンソルがCPU上以外にあるとエラーになる
+ required_grad=Trueのときエラーになる

