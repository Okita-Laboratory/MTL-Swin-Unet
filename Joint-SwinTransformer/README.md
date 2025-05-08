# Joint-SwinTransformer
## 概要
Joint-SwinTransformerは、セグメンテーションタスクから分類タスクへのジョイント学習を活用した画像分類モデルです。Swin Transformerアーキテクチャをベースとし、セグメンテーションで学習した特徴表現を分類タスクに活用することで、分類性能を向上させます。

## インストール
Python3.8
```
git clone https://github.com/Okita-Laboratory/MTL-Swin-Unet.git 
cd MTL-Swin-Unet
pip install -r requirements.txt
```

## データセット準備
データセットは以下の構造で準備してください：
```
data/  
└── brainCT/  
    ├── train.npz  
    ├── val.npz  
    └── test.npz  
```
各NPZファイルには、image、labelのキーが含まれている必要があります。

## 事前学習モデル
以下のディレクトリを作成して、Swin Transformerの事前学習済みパラメータを置いてください。パラメータは[ここ](https://drive.google.com/file/d/1Qn2gXIRsUC6_XZq0oN6FnTjnGYV0bK6T/view?usp=sharing)からダウンロードできます。
```
mkdir pretrain_ckpt
```

## 使用方法
### 学習
セグメンテーションタスクで事前学習されたSwin Transformerエンコーダのパラメータ```--ckpt_path_rep```と、そのconfigファイル```--cfg_rep```を指定します。
```
python train.py --root_dir DATA_DIR --output_dir OUT_DIR --ckpt_path_rep CKPT_PATH_LEARNED_BY_SEG --max_epochs 600 --batch_size 128 --base_lr 0.004 --img_size 224 --cfg ./configs/swin_tiny_patch4_window7_224_lite.yaml --cfg_rep ./configs/swin_tiny_patch4_window7_224_lite.yaml
```
### テスト
```
python test.py --root_dir DATA_DIR --output_dir OUT_DIR --ckpt_path CKPT_PATH --ckpt_path_rep CKPT_FILE_LEARNED_BY_SEG --img_size 224 --cfg ./configs/swin_tiny_patch4_window7_224_lite.yaml --cfg_rep ./configs/swin_tiny_patch4_window7_224_lite.yaml
```

## configs
configsはYAMLファイルで管理されており、以下のような主要なパラメータを含みます：
- **MODEL.TYPE:** モデルタイプ（'swin'）
- **MODEL.NAME:** モデル名
- **MODEL.SWIN.EMBED_DIM:** 埋め込み次元
- **MODEL.SWIN.DEPTHS:** ネットワークの深さ
- **MODEL.SWIN.NUM_HEADS:** アテンションヘッドの数
- **MODEL.SWIN.WINDOW_SIZE:** ウィンドウサイズ

## 評価指標
テスト時には以下の評価指標が計算されます：
- **精度（Accuracy）**
- **適合率（Precision）**
- **再現率（Recall）**
- **F1スコア**
- **AUC**













# SwinJointLearning
This code performs joint learning of segmentation and classification tasks. It utilizes parameters learned from the segmentation task for the classification task. Prior semantic segmentation with Swin-Unet is required.

![Joint-SwinTransformer](image/Joint-SwinTransformer.png)

## Pre-trained models
Create the following directory and put the pre-trained SwinTransformer model in it. You can download the pre-trained model here.
```python
mkdir pretrain_ckpt
```

## Train
```python
python train.py --root_dir DATA_DIR --output_dir OUT_DIR --ckpt_path_rep CKPT_PATH_LEARNED_BY_SEG --max_epochs 600 --batch_size 128 --base_lr 0.004 --img_size 224 --cfg ./configs/swin_tiny_patch4_window7_224_lite.yaml --cfg_rep ./configs/swin_tiny_patch4_window7_224_lite.yaml
```

## Test
```python
python test.py --root_dir DATA_DIR --output_dir OUT_DIR --ckpt_path CKPT_PATH --ckpt_path_rep CKPT_FILE_LEARNED_BY_SEG --img_size 224 --cfg ./configs/swin_tiny_patch4_window7_224_lite.yaml --cfg_rep ./configs/swin_tiny_patch4_window7_224_lite.yaml
```