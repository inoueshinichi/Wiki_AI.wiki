### 参考
+ https://pytorch.org/docs/stable/tensorboard.html
+ 

### import
```
from torch.utils.tensorboard import SummaryWriter
```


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
| add_video(tag, vid_tensor, global_step=None, fps=4, walltime=None) | require `moviepy`. vid_tensor : (torch.Tensor), (N,T,C,H,W), [0,255](uint8) or [0,1](float). fps : (float, int) |
| add_audio(tag, snd_tensor, global_step=None, sample_rate=44100, walltime=None) | snd_tensor : (torch.Tensor), (1,L), [-1,1]. |





