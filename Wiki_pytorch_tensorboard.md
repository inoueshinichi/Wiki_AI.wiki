### 参考
+ https://pytorch.org/docs/stable/tensorboard.html
+ 

### import
```
from torch.utils.tensorboard import SummaryWriter
```

### run
```
path/to/tensorboard --logdir `runs/`
```

### ブラウザで確認する
+ http://localhost:6006 にアクセスしてダッシュボードがみられるようになる.

### Function
| Func | Content |
| :-- | :-- |
| SummaryWriter(log_dir=None, comment='', purge_step=None, max_queue=10, flush_secs=120, filename_suffix='') | - |
| add_scalar(tag, scalar_value, global_step=None, walltime=None, new_style=False, double_precision=False) | scalar_value : float, string |
| add_scalars(main_tag, tag_scalar_dict, global_step=None, walltime=None) | - | 
| add_histogram(tag, values, global_step=None, bins='tensorflow', walltime=None, max_bins=None) | values : (torch.Tensor, numpy.ndarray, string). bins='tensorflow', 'auto', 'fd', list(int) |
| add_image(tag, img_tensor, global_step=None, walltime=None, dataformats='CHW') | require `pillow`. img_tensor : (torch.Tensor, numpy.ndarray, string), (3,H,W), (1,H,W), (H,W), (H,W,3). |
| add_images(tag, img_tensor, global_step=None, walltime=None, dataformats='NCHW') | img_tensor : (torch.Tensor, numpy.ndarray, string), (N,3,H,W). |
| add_figure(tag, figure, global_step=None, close=True, walltime=None) | require `matplotlib`. figure : matplotlib.pyplot.figure. or list of figure. |
| add_video(tag, vid_tensor, global_step=None, fps=4, walltime=None) | require `moviepy`. vid_tensor : (torch.Tensor), (N,T,C,H,W), \[0,255](uint8) or \[0,1\](float). fps : (float, int) |
| add_audio(tag, snd_tensor, global_step=None, sample_rate=44100, walltime=None) | snd_tensor : (torch.Tensor), (1,L), \[-1,1]. |
| add_text(tag, text_string, global_step=None, walltime=None) | text_string : (str). |
| add_graph(model, input_to_model=None, verbose=False, use_strict_trace=True) | model : (torch.nn.Module). input_to_model : (torch.Tensor, list of torch.Tensor). use_strict_trace : keyword argment strict to torch.jit.trace |
| add_embedding(mat, metadata=None, label_img=None, global_step=None, tag='default', metadata_header=None) | mat : (torch.Tensor, numpy.ndarray), (N,D), 各行が組み込みベクトル. metadata : (list), list of label. each element will be convert to string. label_img : (torch.Tensor), 組み込みベクトルに対応した画像, (N,C,H,W). |
| add_pr_curve(tag, labels, predictions, global_step=None, num_thresholds=127, weights=None, walltime=None) | `Precision Recall Curve`. labels : (torch.Tensor, numpy.ndarray, string), OneHotVector. precisions : (torch.Tensor, numpy.ndarray, string), \[0,1]. num_thresholds : (int) |
| add_custom_scalars(layout) | Tensorboardで使うチャートを作る. SummaryWriterインスタンスを作る度に1度だけ呼べる. つまり, 訓練ループの前後で1度呼べる. |
| add_mesh(tag, vertices, colors=None, faces=None, config_dict=None, global_step=None, walltime=None) | メッシュor3Dポイントクラウドを追加する. `Three.js`に基づいて可視化する. vertices : (torch.Tensor), List of (x,y,z) vertices, (B,N,3). colors : (torch.Tensor), (B,N,3), \[0,1](uint8), \[0,1](float). faces : (torch.Tensor), (B,N,3), \[0,N](uint8). |
| add_hparams(hparams_dict, metric_dict, hparam_domain, discrete=None, run_name=None) | hparams_dict : (dict), metric_dict : (dict), hparam_domain_discrete : Optional[Dict[str, List[Any]]], run_name : (str) |
| flush() | Flush the event file to disk. |
| close() | - | 

### Tensorboardへの出力(例)
```
from torch.utils.tensorboard import SummaryWriter

def init_tensor_board_




