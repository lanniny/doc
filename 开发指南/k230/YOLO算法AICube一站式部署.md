## 1.YOLO算法介绍:

YOLO是[目标检测](https://zhida.zhihu.com/search?content_id=109237759&content_type=Article&match_order=1&q=%E7%9B%AE%E6%A0%87%E6%A3%80%E6%B5%8B&zhida_source=entity)模型。

目标检测是计算机视觉中比较简单的任务，用来在一张图篇中找到**某些特定的物体**，目标检测不仅要求我们识别这些物体的**种类**，同时要求我们标出这些物体的**位置**。

[写给小白的YOLO介绍 - 知乎](https://zhuanlan.zhihu.com/p/94986199)

## 2.本地部署

### AICube的使用(一站式 无需多余步骤)

[9. 使用AI Cube开发 — AI开发教程](https://developer.canaan-creative.com/ai_docs/%E4%BD%BF%E7%94%A8AI_Cube%E5%BC%80%E5%8F%91.html)

![image-20250305084512647](file:///G:/tasks/micu/%E8%A7%86%E8%A7%89%E8%AF%BE%E7%A8%8B/2.%E9%A1%B9%E7%9B%AE%E5%AE%9E%E6%88%98/2.%E5%B7%A5%E8%AE%AD%E9%A1%B9%E7%9B%AE/%E5%9E%83%E5%9C%BE%E5%88%86%E7%B1%BB/%E5%9E%83%E5%9C%BE%E5%88%86%E7%B1%BB.assets/image-20250305084512647.png?lastModify=1759652391)

数据集简介[目标检测任务中常用的数据集格式(voc、coco、yolo)_voc数据集格式-CSDN博客](https://blog.csdn.net/weixin_45277161/article/details/130331788)

数据集划分[机器学习中的数据集划分：训练、验证与测试,-CSDN博客](https://blog.csdn.net/weixin_52093896/article/details/130070130)

### YOLOV8本地部署(CUDA安装和环境创建)

[Cuda和cuDNN安装教程(超级详细)-CSDN博客](https://blog.csdn.net/jhsignal/article/details/111401628)

 查看自己的cuda版本 (使用CPU直接跳过)  
 nvidia-smi  
 ​  
 cuda官网 (需要魔法) (使用CPU直接跳过)  
 https://developer.nvidia.com/cuda-toolkit-archive  
 ​  
 cuDNN下载地址  
 https://developer.nvidia.com/rdp/cudnn-download  
 ​  
 创建python环境(不要低于3.9)  
 conda create -n y8 python=3.10  
 ​  
 Pytorch官网 下载  
 https://pytorch.org/get-started/locally/  
 ​

### 安装依赖

 pip install ultralytics opencv-python pyyaml

### 数据集制作

[物体检测数据集概述 -Ultralytics YOLO 文档](https://docs.ultralytics.com/zh/datasets/detect/#ultralytics-yolo-format)

![image-20250303172034946](file:///G:/tasks/micu/%E8%A7%86%E8%A7%89%E8%AF%BE%E7%A8%8B/2.%E9%A1%B9%E7%9B%AE%E5%AE%9E%E6%88%98/2.%E5%B7%A5%E8%AE%AD%E9%A1%B9%E7%9B%AE/%E5%9E%83%E5%9C%BE%E5%88%86%E7%B1%BB/%E5%9E%83%E5%9C%BE%E5%88%86%E7%B1%BB.assets/image-20250303172034946.png?lastModify=1759652391)

## 3.AIClube 模型转化(k230)

[5. YOLO 大作战 — CanMV K230](https://developer.canaan-creative.com/k230_canmv/zh/dev/zh/example/ai/YOLO%E5%A4%A7%E4%BD%9C%E6%88%98.html)

```
 # windows平台：请自行安装dotnet-7并添加环境变量,支持使用pip在线安装nncase，但是nncase-kpu库需要离线安装，在https://github.com/kendryte/nncase/releases下载nncase_kpu-2.*-py2.py3-none-win_amd64.whl  
 # 进入对应的python环境，在nncase_kpu-2.*-py2.py3-none-win_amd64.whl下载目录下使用pip安装  
 pip install nncase_kpu-2.*-py2.py3-none-win_amd64.whl  
 ​  
 # 除nncase和nncase-kpu外，脚本还用到的其他库包括：  
 pip install onnx  
 pip install onnxruntime  
 pip install onnxsim  
 ​  
 wget https://kendryte-download.canaan-creative.com/developer/k230/yolo_files/test_yolov5.zip  
 unzip test_yolov5.zip  
 ​  
 # 导出onnx，pt模型路径请自行选择  
 python export.py --weight runs/train-cls/exp/weights/best.pt --imgsz 224 --batch 1 --include onnx  
 cd test_yolov5/classify  
 # 转换kmodel,onnx模型路径请自行选择，生成的kmodel在onnx模型同级目录下  
 python to_kmodel.py --target k230 --model ../../runs/train-cls/exp/weights/best.onnx --dataset ../test --input_width 224 --input_height 224 --ptq_option 0  
 cd ../../  
 ​  
 ​  
 labels = ["shitou","cipian","yaodai","yaowan","dianchi","tudou","bailuobo","huluobo","zhuankuai","yilaguan","pingzi","cipianbei","shitoubai","mangguo","huanggua","guozi","qiezi","lajiao","xiaoyaowan","xihongshi","lizi","yantou","guopi","lssc","juzi","lanping","jn","hcp","gzj","yp","ypg"]
```