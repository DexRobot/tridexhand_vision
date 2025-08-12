[English](README.md) | [中文](README_zh.md)

# 视觉检测接口
用于摄像头视觉识别的python接口

## 概述
本软件包提供：
-用于摄像头实时识别


## 环境要求
-Linux环境/Windows环境
-Python 3.7+
-PyTorch>=1.7


## 安装及运行过程
1. 下载或克隆仓库：
   `git clone git@192.168.10.116:vision/tridexhand_vision.git ` # 克隆

2. 【注意：如果无anaconda3，就省略掉这步】创建虚拟环境（以python=3.11为例）：
    `conda create -n py11 python=3.11`

3. 安装软件包：
    `pip install -r requirements.txt ` 

4.  编辑 `config/config.yaml` 配置文件，设置参数


5. 运行测试代码
    `python detect.py`


## 参数介绍
使用自己的模型和数据集进行推理，需根据自己的需求以及数据集的特性，修改detect.py以下关键参数：

### 模型权重：
通过 weights 参数指定自定义模型的路径。
默认：weights path/to/your/model.pt

### 数据源：
通过 source 参数选择输入源，这可以是文件、目录、URL 或摄像头。
默认：使用摄像头：source 0

### 推理图片尺寸：
使用 imgsz 参数来设置推理时的输入图像尺寸。
默认：imgsz 640

### 置信度和 IoU 阈值：
调整 conf-thres 和 iou-thres 以控制置信度和非极大值抑制的阈值。
默认：将置信度阈值设为 0.3：conf-thres 0.3

### 设备选择：
通过 device 指定使用 GPU 或 CPU。
默认：使用特定 GPU：device 0

### save_txt: true
描述: 控制是否将检测结果保存到文本文件中。启用此选项后，检测到的每个对象的信息（如类别、位置）将被以文本格式保存。

### save_crop: true
描述: 控制是否在检测后将每个识别出的对象区域裁剪并单独保存为图像文件。

### save_conf: false
描述: 控制是否在保存的标签文件中包含置信度分数。如果为 false，则不保存置信度值。

### view_img: false
描述: 决定是否在窗口中显示推理结果图片。如果设置为 true，则会打开一个窗口显示检测结果；false 则不显示。

### classes: null
描述: 这是一个过滤选项。允许你指定感兴趣的类索引（如 [0, 1]）来过滤输出结果。如果为 null，表示不进行过滤。

### project: "runs/detect"
描述: 结果保存的主目录位置。所有检测结果将被保存在这里。

### name: "exp"
描述: 结果保存的子目录名称。在主目录 project 下创建一个子目录用于保存每次检测的结果。

### line_thickness: 3
描述: 画矩形框的线条厚度，以像素为单位。影响输出图像中检测框的显著程度。

### vid_stride: 1
描述: 处理视频时的帧步进。值为 1 意味着处理每一帧。如果想加速处理，可以设置为更大的值如 2 或 3。