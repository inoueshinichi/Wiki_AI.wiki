# OpenPose

## URL
+ CVMLエキスパートガイド https://github.com/inoueshinichi/Learn_AI_PoseEstimation_Task/wiki/OpenPose
+ 前身(1) Inference Machines https://xplorestaging.ieee.org/document/5995724
+ 前身(２) Pose Machines https://www.ri.cmu.edu/pub_files/2014/7/poseMachines.pdf
+ 前身(３) Convolutional pose machines https://arxiv.org/abs/1602.00134
+ Zhe Cao https://zhec.github.io
+ 論文(会議版) https://arxiv.org/abs/1611.08050
+ 論文(採択版) https://arxiv.org/pdf/1812.08008.pdf
+ CMU Panoptic Dataset http://domedb.perception.cs.cmu.edu/
+ OpenPose https://github.com/CMU-Perceptual-Computing-Lab/openpose

## 論文
+ "Realtime multiperson 2d pose estimation using part affinity fiels" 2017
+ "OpenPose: Realtime Multi-person 2D Pose Estimation using Part Affinity Fields" 2019

## 変遷
+ Inference Machines 
+ Pose Machines 2014
+ Convolutional Pose Machines(CMP) 2016


## 背景
+ 2018年 arXivに発表, 2020年 論文として採択

## 特徴

+ Confidence Map for keypoints
+ PAFs(Partial Affinity Fields)
+ `Confidence Map`と`PAFs`の2ストリーム構成のネットワーク
+ Stage1~Stage6まで多段化 & スキップ接続でマルチスケールを維持
+ 推定したkeypointsの連結には, NP困難な最適化問題に対する2つの緩和を追加 & ハンガリアンアルゴリズムを使用.
+ ボトムアップ型
+ リアルタイム性能(約10fps)


## 課題
