# MTL-Swin-Unet
## 概要
MTL-Swin-Unetは、Swin Transformerアーキテクチャをベースとした分類、セグメンテーション、再構成を同時に行うマルチタスク学習モデルです。各タスクが共通のエンコーダを通じて特徴を共有することで、表現の汎化性能を高めつつ、分類タスクの性能を向上させます。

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
各NPZファイルには、image、label、mask、mask_existのキーが含まれている必要があります。

## 事前学習モデル
以下のディレクトリを作成して、Swin Transformerの事前学習済みパラメータを置いてください。パラメータは[ここ](https://drive.google.com/file/d/1Qn2gXIRsUC6_XZq0oN6FnTjnGYV0bK6T/view?usp=sharing)からダウンロードできます。
```
mkdir pretrain_ckpt
```

## 使用方法
### 学習
```
python train.py --root_dir DATA_DIR --output_dir OUTPUT_DIR --max_epochs 600 --batch_size 64 --base_lr 0.02 --img_size 224 --cfg ./configs/swin_tiny_patch4_window7_224_lite.yaml
```
### テスト（分類）
分類タスクのみを評価します。テスト時にはGradCAM可視化画像が生成され、モデルの分類判断に最も影響を与えた画像領域がハイライトされます。これらの可視化は```OUTPUT_DIR/inference_gradcam```に保存されます。
```
python test.py --root_dir DATA_DIR --output_dir OUTPUT_DIR --ckpt_path CKPT_PATH --img_size 224 --cfg ./configs/swin_tiny_patch4_window7_224_lite.yaml
```
### マルチタスクテスト
分類タスクとセグメンテーションタスクを評価します。また、入力画像に対するセグメンテーションと再構成の推論結果は```OUTPUT_DIR/inference_3tasks```に保存されます。
```
python test_3tasks.py --root_dir DATA_DIR --output_dir OUTPUT_DIR --ckpt_path CKPT_PATH --img_size 224 --cfg ./configs/swin_tiny_patch4_window7_224_lite.yaml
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
- **AUC（Area Under ROC Curve）**