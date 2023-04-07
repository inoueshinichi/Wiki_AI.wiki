### 参考
+ https://pytorch.org/docs/stable/tensorboard.html
+ https://github.com/Gin5050/deep-learning-with-pytorch-ja/blob/main/p2ch11/training.py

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
import torch
import torch.nn as nn
from torch.optim import Adam
from torch.utils.data import DataLoader

from user_dataset import UserDataset
from user_model import UserModel

import numpy as np

METRICS_LABEL_NDX=0
METRICS_PRED_NDX=1
METRICS_LOSS_NDX=2
METRICS_SIZE = 3

class TrainingApp:

  def __init__(self):
    self.epochs = ~
    self.num_workers_of_dataloader = ~ # for DataLoader
    self.batch_size = ~
    self.total_training_count = 0
    self.classify_threshold = 0.5
    self.use_cuda = torch.cuda.is_available()
    self.device = torch.device("cuda" if self.use_cuda else "cpu")
    self.train_writer = None
    self.val_writer = None
    self.loss_func = nn.CrossEntropy(reduction='none')
    
    self.model = self.initialize_model()
    self.optimizer = self.initialize_optim()

  def initialize_model(self):
    model = ~ # Any model
    if self.use_cuda:
      if torch.cuda.device_count() > 1:
        model = nn.DataParallel(model) # Wrap for some GPUs on one host pc.
        model = model.to(self.device) # GPU
    return model

  def initialize_optim(self):
    return Adam(self.model.parameters())

  def initialize_train_dataloader(self):
    train_dataset = ~ # dataset for train
    batch_size = self.batch_size
    if self.use_cuda:
      batch_size *= torch.cuda.device_count()

    train_dataloader = DataLoader(
                        dataset=train_dataset,
                        batch_size=batch_size,
                        num_workers=self.num_workers_of_dataloader,
                        pin_memory=self.use_cuda)

    return train_dataloader

  
  def initialize_val_dataloader(self):
    val_dataset = ~ # dataset for val
    batch_size = self.batch_size
    if self.use_cuda:
      batch_size *= torch.cuda.device_count()

    val_dataloader = DataLoader(
                        dataset=val_dataset,
                        batch_size=batch_size,
                        num_workers=self.num_workers_of_dataloader,
                        pin_memory=self.use_cuda)

    return val_dataloader
    
  def initialize_tensorboard(self, phase: str):
    log_dir = "path/to/runs/[prefix]/[datetime]"
    
    if phase == 'train' and self.train_writer is None:
      self.train_writer = SummaryWriter(log_dir=log_dir + 'train-class-' + '[suffix]'

    if phase == 'val' and self.val_writer is None:
      self.val_writer = SummaryWirter(log_dir=log_dir + 'val-class-' + '[suffix]'

  def shutdown_tensorboard(self):
    if self.train_writer is not None:
      self.train_writer.flush()
      self.train_writer.close()

    if self.val_writer is not None:
      self.val_writer.flush()
      self.val_writer.close()

  def main_loop(self):
    train_dataloader = self.initialize_train_dataloader()
    val_dataloader = self.initialize_val_dataloader()

    self.initialize_tensorboard()

    # Loop
    for epoch in range(1, epochs + 1):
      # Train
      metrics_train_t = self.do_train(epoch, train_dataloader)
      self.log_metrics(epoch, 'train', metrics_train_t)

      # Validation
      metrics_val_t = self.do_validation(epoch, val_dataloader)
      self.log_metrics(epoch, 'val', metrics_val_t)

    self.shutdown_tensorboard()

  def log_metrics(self, epoch, phase, metrics_t):
    # Neg
    neg_label_mask = metrics_t[METRICS_LABEL_NDX] <= self.classify_threhold
    neg_predict_mask = metrics_t[METRICS_PRED_NDX] <= self.classify_threshold

    # Pos
    pos_label_mask = ~neg_label_mask
    pos_predict_mask = ~neg_predict_mask

    # Count
    neg_count = int(neg_label_mask.sum())
    pos_count = int(pos_label_mask.sum())
 
    # Correct
    neg_correct = int((neg_label_mask & neg_predict_mask).sum())
    pos_correct = int((pos_label_mask & pos_predict_mask).sum())

    # Metrics
    metrics_dict = {}
    metrics_dict['loss/all'] = metrics_t[METRICS_LOSS_NDX].mean()
    metrics_dict['loss/neg'] = metrics_t[METRICS_LOSS_NDX, neg_label_mask].mean()
    metrics_dict['loss/pos'] = metrics_t[METRICS_LOSS_NDX, pos_label_mask].mean()
    metrics_dict['correct/all'] = (pos_correct + neg_correct) / np.float32(metrics_t.shape[1]) * 100
    metrics_dict['correct/neg'] = neg_correct / np.float32(neg_count) * 100
    metrics_dict['correct/pos'] = pos_correct / np.float32(pos_count) * 100

    # Writer
    writer = None
    if phase == 'train':
      writer = self.train_writer
    else:
      writer = self.val_writer

    # Add scalar to tensorboard
    for key, value in metrics_dict.items():
      writer.add_scalar(key, value, self.total_training_count)

    # Add pr-curve to tensorboard
    writer.add_pr_curve(
       'pr',
        metrics_t[METRICS_LABEL_NDX],
        metrics_t[METRICS_PRED_NDX],
        self.totalTrainingSamples_count,
    )

    # Add histogram to tensorboard
    bins = [x/50.0 for x in range(51)]
    neg_hist_mask = neg_label_mask & (metrics_t[METRICS_PRED_NDX] > 0.01)
    pos_hist_mask = pos_label_mask & (metrics_t[METRICS_PRED_NDX] < 0.99)
    if neg_hist_mask.any():
      writer.add_histogram(
              'is_neg',
              metrics_t[METRICS_PRED_NDX, neg_hist_mask],
              self.total_training_count,
              bins=bins,
      )
    if pos_hist_mask.any():
      writer.add_histogram(
              'is_pos',
              metrics_t[METRICS_PRED_NDX, pos_hist_mask],
              self.total_training_count,
              bins=bins,
      )

    

  def do_train(self, epoch, train_dataloader):
    self.model.train()
    metrics_train_gpu = torch.zeros(
            METRICS_SIZE,
            len(train_dataloader.dataset),
            device=self.device,
    )

    for batch_indice, inputs in enumerate(self.train_dataloader):
      self.optimizer.zero_grad() # clear zero parameters'grad of model
      loss = self.calculate_loss(batch_indice, train_dataloader.batch_size, inputs, metrics_train_gpu)
      loss.backward() # back propagation
      self.optimizer.step # update parameters of model

    self.total_train_count += len(self.train_dataloader.dataset)
    return metrics_train_gpu.to('cpu') # GPU -> CPU

  def do_validation(self, epoch, val_dataloader):
    with torch.no_grad():
      self.model.eval()
      metrics_val_gpu = torch.zeros(
            METRICS_SIZE,
            len(val_dataloader.dataset),
            device=self.device
      )

      for batch_indice, inputs in val_dataloader:
        self.calculate_loss(batch_indice, val_dataloader.batch_size, inputs, metrics_val_gpu)

      return metrics_val_gpu.to('cpu')

  def calculate_loss(self, batch_indice, batch_size, batch_inputs, metrics_gpu):
    input_t, label_t = batch_inputs
    input_g = input_t.to(self.device, non_blocking=True) # 入力形式に依存
    label_g = label_t.to(self.device, non_blocking=True) # 教師データの形式に依存

    logits_g, probability_g = self.model(input_g) # モデルの出力形式に依存

    loss_g = self.loss_func(logits_g, label_g[:,1]) # nn.CrossEntropy

    start_index = batch_indice * batch_size # epoch index for start
    end_index = batch_start_index + label_t.size(0) # 端数があるので`batch_size`を使わない.

    metrics_g[METRICS_LABEL_NDX, start_index:end_index] = label_g[:,1].detach() # データサンプル毎の教師ラベル
    metrics_g[METRICS_PRED_NDX, start_index:end_index] = probability_g[:,1].detach() # データサンプル毎のモデルの確信度(クラス確率=尤度)
    metrics_g[METRICS_LOSS_NDX, start_index:end_index] = loss_g.detach() # データサンプル毎の損失関数の値(損失値)

    return loss_g.mean() # バッチ数の平均損失
```
  

  




