# Maix2Dock831v视觉模块开发学习记录

## 	基础入门

### 认识831v

[M2DOCK 上手视觉指南 - Sipeed Wiki](https://en.wiki.sipeed.com/news/MaixPy3/v831_usage/v831_usage.html)

![m2dock](https://wiki.sipeed.com/hardware/assets/maixII/m2dock.jpg)

Maix-II-Dock 是一块精致小巧的 `AI` + `IOT` + `音视频处理` 开发板， 支持常规 Linux 开发的同时， 有特有的 **AI 硬件加速** 特性，配合 Sipeed 提供的易用的软件生态，快速让你的边缘 AI 应用落地。

Maix-II Dock 已经集成了大量开箱即用的功能，比如 `AI 图像和物体识别`，`AI 语音识别`，`AI 人脸识别`，`AI 车牌识别`，`小车巡线`， 传统`OpenCV`支持，`常用硬件外设库`等等。

[M2DOCK：国产全志 V831 开源 人工智能 神经网络 视觉 AI Python开发板_哔哩哔哩_bilibili](https://www.bilibili.com/video/BV1sF411u7xb/?spm_id_from=888.80997.embed_other.whitelist&bvid=BV1sF411u7xb&vd_source=f4477d78dfe7abdf53d3985e58feed45)

[Python3 教程 | 菜鸟教程](https://www.runoob.com/python3/python3-tutorial.html)

[首页 - 廖雪峰的官方网站](https://liaoxuefeng.com/index.html?src=redirect)

一套 M2DOCK 板卡、Type-C 线 以及 SD 镜像卡，但还需准备一个 USB 3.0 读卡器以作备用。

![maixii](https://en.wiki.sipeed.com/news/MaixPy3/v831_usage/assest/maixii.jpg)

### 烧录工作

准备完相关的硬件工具后就是开启软件类的的相关准备操作，我们先进行烧录 M2DOCK 相关的适配系统。

![image-20250328184118981](https://gitee.com/lanniny/image/raw/master/img/image-20250328184118981.png)

**第一步**：先使用读卡器将镜像卡接入 USB 端，使用格式化工具 `SD Card Formatter` 进行格式化操作。
**第二步**：格式化完成后，再使用 `PhoenixCard` 烧录工具进行烧录。
**烧录流程示例**：可前往 [Windows/Linux M2dock 系统烧录](https://wiki.sipeed.com/hardware/zh/maixII/M2/flash.html) 查看相关示例，下图显示绿色代表烧录成功。

### 安装MaixPy3 IDE

`MaixPy3 IDE` 是基于 `Jupyter` 实现的 `Python3` 集成开发环境，运行界面可视化的操作降低使用难度，支持电脑端（支持跨平台）编辑或运行 Python 代码并实时显示效果，故而对无相关基础的用户们较友好。

### IDE 连接原理[#](https://wiki.sipeed.com/soft/maixpy3/zh/tools/MaixPy3_IDE.html#IDE-连接原理)

这里我们以典型硬件 V83X 和 R329 的为例。

因为 V83X 因为支持 usb adb forward 功能，可以通过转发 TCP/IP 地址进行 IP 映射的端口绑定；而 R329 只能通过 TCP/IP 地址进行连接。但从设计上来说 IDE 只支持 TCP/IP 地址的连接方法，所以要确保 TCP 的远程调用端口 18811 和 18812 图传端口没有被防火墙阻止，那么如何确认呢？

最起码的就是互相 ping 对方的 IP 确保该 IP 下的通路可行。如果 IP 确定是可以连通的，则我们需要确定远程调用的服务是否存在。

通常里面需要一个 rpyc + mjpg 的服务去维持远程调用，如果是 V83X 则会自动经过 adb shell 完成调用 [实现在 github 这里](https://github.com/sipeed/rpyc_ikernel/blob/master/rpyc_ikernel/adb.py#L509-L539)；如果是 R329 则需要手动启动该服务，或配置成开机自动启动，从而避免下次手动启动。

如果遇到 IDE 链接失败，就先使用板子所运行的 linux 系统中的 `ps` 命令检查维持 IDE 链接的 Python 程序（`python3 -c from maix import mjpg;mjpg.start();`）是否存在（如 S 表示正在运行）。可以参考下图中的命令

![img](https://wiki.sipeed.com/soft/maixpy3/zh/tools/assets/ps.png)

若是通道+服务均正常，那 IDE 就一定可以连上，还需要注意的就是 IDE 默认连接的 IP 地址是 [localhost](https://baike.baidu.com/item/localhost/2608730)；如果你本机的网卡环境比较混乱，可能你需要在 IDE 里手动指定一下 IP 才能确保正确连接上，如：`$connect("192.168.0.23")`。

下图为 IDE 通过无线网在 Maixsense 上运行代码的结果，同样也适用于在 V831 上。只是说明一下可以指定 IP 然后通过无线运行（需要确定板子上已经有`python3 -c from maix import mjpg;mjpg.start();`在运行，没有的话可以手动执行一下 `python3 -c "from maix import mjpg;mjpg.start();"`）

![img](https://wiki.sipeed.com/soft/maixpy3/zh/tools/assets/r329-start/6.jpg)

[安装 IDE - Sipeed Wiki](https://wiki.sipeed.com/soft/maixpy3/zh/tools/MaixPy3_IDE.html#MaixPy3-IDE-界面介绍)

![image-20250328190706602](https://gitee.com/lanniny/image/raw/master/img/image-20250328190706602.png)

### 运行程序

#### 测试板卡连接

点击下列代码块，再点击上方菜单栏中的运行，测试板子连接是否正常。

在jupyter上编辑

```python
import platform
print(platform.platform())

import time
print(time.asctime())
```

开始体验运行代码前，我们先了解 M2DOCK 支持多种编程方式，分别是 Linux shell（adb）命令行、Jupyter notebook（Python）开发、U 盘编辑运行（Python）等。Linux shell 更多的是专业开发者或是熟悉 Linux 终端的同学进行使用，而如果是无基础的萌新更推荐其余两种方式。

IDE 软件启动时会附带一个 `keep_adb.exe` 命令行终端的程序提供给熟悉 linux 终端操作开发板的同学，软件版本 0.4.2 后 keep_adb 服务会自动调用 adb 配置映射（forward）端口（22，18811，18812）与板子连接的 ide 服务是否工作。

**如何进行判断**：可以在交互终端输入 `ps | grep mjpg` 查看是否存在下图红框所指示的服务。

![keep_adb](https://en.wiki.sipeed.com/news/MaixPy3/v831_usage/assest/keep_adb.jpg)

> 如果发现不存在 ide 服务（`python -c 'from maix import mjpg;mjpg.start();`）我们可以手动运行相关服务，并把现象汇报到社群，目前发现该现象主要出现在 Windows 11 系统之间的差异上。

最后确认系统防火墙是否阻止了软件底层所需要 `TCP 18811 18812` 的端口号（主用于运行程序和图像传输）

#### 测试屏幕及摄像头连接

运行以下程序后可在代码下方看见摄像头实时获取的图像。

```python
from maix import camera, display, image #引入python模块包

while True:
    img = camera.capture()    #从摄像头中获取一张图像
    display.show(img)         #将图像显示出来

```

![image-20250328203002152](https://gitee.com/lanniny/image/raw/master/img/image-20250328203002152.png)

（这是视觉上的helloworld吗）

#### 测试拍照功能

```python
from maix import camera, display, image 
display.show(camera.capture())
```

![image-20250328203456363](https://gitee.com/lanniny/image/raw/master/img/image-20250328203456363.png)

[Shell 教程 | 菜鸟教程](https://www.runoob.com/linux/linux-shell.html)

## 图像处理

### 传统视觉背景知识

[传统视觉背景知识 - Sipeed Wiki](https://wiki.sipeed.com/soft/maixpy3/zh/usage/vision/back-information.html)

[摄像头](https://baike.baidu.com/item/摄像头/321263?fr=aladdin)（CAMERA或WEBCAM）又称为电脑相机、电脑眼、电子眼等，是一种视频输入设备，被广泛的运用于视频会议、远程医疗及实时监控等方面。 普通的人也可以彼此通过摄像头在网络进行有影像、有声音的交谈和沟通。另外，人们还可以将其用于当前各种流行的数码影像、影音处理等。摄像头的具体内容太多，在此就不做过多解释了。在本文档中，图像传感器就是摄像头，主要用来获取图像数据。

摄像头的成像背景请参考[摄像头成像的基本原理及结构 ](https://www.sohu.com/a/141710704_712214)。

像素和分辨率是图像描述的基本参数。像素是图像的基本组成单位，分辨率是用来描述像素数量。

镜头是一个大问题

估计这么东东很多用户在购买的时候会忽视掉，但这却是摄像头对光线的最重要部位光圈的大小镜头可调焦的范围等等一般按照材料分主要有3中，有**玻璃镜片**；**塑胶镜片和化合物**的，这里最好的要算是玻璃的，他的通光系数大，一般好的镜头他的通光口径也会做的较大，在光线不是很好的时候也可以得到交好的效果，但是价格要高点（一分钱一分货）塑胶的通光要差点，但是价格便宜，就这点也得到了一些中低端用户的认可化合物的市面上不是很多，这里就不做详细介绍了

摄像头的镜头最好的是**玻璃镜头**，最便宜的是塑料镜头，最常见的是塑料与玻璃的混合镜头塑料镜头透光率低，常用于低端摄像头主流的玻璃塑料混合摄像头一般是由两片玻璃镜片和若干塑料镜片组成全玻璃镜片通常有5片玻璃组成，透光率好好的镜头镜片上会有镀膜以保证好的透光率不过我们凭肉眼是不能判断出镜头是由几片玻璃或塑料镜片构成

内部都是一样的由镜头CMOS传感器PCB板和DSP控制芯片组成（图4，有少数低价格摄像头的CMOS传感器和DSP控制芯片是整合的）外面的景象通过镜头反映到CMOS上转换为电信号，经过A/D（模/数转换）转换为数字图像信号，再送到DSP控制芯片中加工处理，通过USB接口传输到电脑中，最后我们就可以看到图像了

![img](http://img.mp.sohu.com/upload/20170519/d228f2c04c7f4f72aa140ddedd3d1830.png)

这里只对使用到的颜色空间做简单的介绍。更多请参考：[计算机视觉及色彩空间RGB,HSV,HLS,Lab,LMS,XYZ,CMYK](https://blog.51cto.com/u_15353042/3751269)

###  RGB 三原色[#](https://wiki.sipeed.com/soft/maixpy3/zh/usage/vision/back-information.html#RGB-三原色)

在光的世界里，白色光并不是纯净的光。牛顿用三菱镜把光分解成了七种颜色的光。而现代研究表明，光的各种颜色可以由 RGB 三原色组成。

在工作中发现一张图片的识别和处理时RGB面临着一个非常困难的问题.RGB还有RGBA都非常难以做到对色
彩中数据维度的高度分离，RGB中除了色彩信息，还包含了亮度和饱和度，还有光照角度信息，物体深度信息，这些信
息都被压缩编码进了RGB中.要想彻底的做到对图像进行识别，需要更好的对RGB进行解码，从RGB中分离出图像
的各种维度的信息

图像识别中非常重要的边缘检测，物体轮廓检测，作为图像识别的根基，却面临着非常多困难的，现实世界中边
缘有可能是白色的也有可能是灰色的.例如下面的图.不可能用简单的灰度值大小进行判断.也不可能通过求梯度和
求二阶导数计算得出.企图通过一个维度的数据就想识别图像的轮廓是不科学的.

RGB颜色空间以R(Red:红)、G(Green:绿)、B(Blue:蓝)三种基本色为基础，进行不同程度的叠加，产生丰富而广泛
的颜色，所以俗称三基色模式。

视，RGB分别代表三个基色（R-红色、G-绿色、B-蓝色），具体的色
彩值由三个基色叠加而成。在图像处理中，我们往往使用向量表示色彩的值，如(0.0.0）表示黑色、（255，255，255)
表示白色。其中，255表示色彩空间被量化成255个数，最高亮度值为255（255=2^8-1，即每个色彩通道用8位
表示）。在这个色彩空间中，有256256256种颜色。RGB色彩空间如下图所示（图片来自百度百科）。是一个包含
Red、Green、Blue的三维空间。
注：
1、在OpenCV中，RGB色彩空间的顺序是BGR，千万不要弄错了
2、在Java的Bitmap中，RGB色彩空间被表示为ARGB，其中A代表透明度

### . LAB 颜色模型[#](https://wiki.sipeed.com/soft/maixpy3/zh/usage/vision/back-information.html#LAB-颜色模型)

[Lab](https://baike.baidu.com/item/Lab颜色模型/3944053?fr=aladdin) 模式是根据 Commission International Eclairage（CIE）在1931年所制定的一种测定颜色的国际标准建立的。于 1976 年被改进，并且命名的一种色彩模式。Lab 颜色模型是一种设备无关的颜色模型，也是一种基于生理特征的颜色模型。 Lab 颜色模型由三个要素组成，一个要素是亮度（L），a 和 b 是两个颜色通道。a 包括的颜色是从深绿色（低亮度值）到灰色（中亮度值）再到亮粉红色（高亮度值）；b 是从亮蓝色（低亮度值）到灰色（中亮度值）再到黄色（高亮度值）。因此，这种颜色混合后将产生具有明亮效果的色彩。

对于lab颜色模型的两个优点。基于生理特征的颜色，与设备无关。这两个优点能够很方便的应用在计算机视觉模型的颜色提取上，机器视觉算法的颜色分割主要是基于该模型进行的。

![image-20250329141711691](https://gitee.com/lanniny/image/raw/master/img/image-20250329141711691.png)

## MaixPy3 基本使用示例

### helloworld

```py
from maix import display, image   
hello_img = image.new(size = (240, 240), 
                              color = (255, 0, 0), mode = "RGB")     #创建一张红色背景图
hello_img.draw_string(30, 115, "hello world!", scale = 1.0, 
                              color = (255, 255, 255), thickness = 1) #在红色背景图上写下hello world
display.show(hello_img)   #把这张图显示出来

```

### 从摄像头获取图像并显示

```python
from maix import camera, display, image #引入python模块包

while True:
    img = camera.capture()    #从摄像头中获取一张图像
    display.show(img)         #将图像显示出来
```

1. camera.capture()从摄像头获取一张图片
2. display.show()显示一个图片，图片自定义

### 在屏幕中画一条线

```python
from maix import image, display

img = image.new(size = (240, 240), color = (0, 0, 0), 
                        mode = "RGB")     #创建一张黑色背景图

img.draw_line(0, 0, 100, 100, color = (127, 127, 127), 
                        thickness = 1)  #画一条从（0,0）到（100,100）的白色线段

display.show(img)
```

### 在屏幕中画一个框

```py
from maix import image, display

img = image.new(size = (240, 240), color = (0, 0, 0), 
                        mode = "RGB")     #创建一张黑色背景图

img.draw_rectangle(10, 10, 60, 60, color=(255, 0, 0), 
                       thickness=-1)   #画一个从（10, 10）到（60, 60）的红色实心矩形

img.draw_rectangle(80, 160, 160, 200, color=(0, 0, 255), 
                       thickness=1)   #画一个从（80, 160）到（160, 200）的蓝色矩形外框

display.show(img)
```

### 在屏幕中画一个圆

```py
from maix import image, display

img = image.new(size = (240, 240), color = (0, 0, 0), 
                        mode = "RGB")     #创建一张黑色背景图

img.draw_circle(50, 50, 20, color=(0, 0, 255), 
                        thickness=1)   #画一个中心点在（50,50），半径为20的空心蓝圆

img.draw_circle(150, 150, 20, color=(255, 0, 0), 
                        thickness=-1)  #画一个中心点在（150,150），半径为20的实心红圆

display.show(img)
```

### 在屏幕上显示字符

显示中文需要将中文字体文件存放到开发板中，也可以直接存放到 U 盘中，在使用 `image.load_freetype("path")` 加载 ttf 字体字库，path 为字体文件的路径。

```py
from maix import display, image   #引入python模块包

hello_img = image.new(size = (240, 240), color = (0, 0, 0), 
                              mode = "RGB")     #创建一张黑色背景图

hello_img.draw_string(30, 115, "hello world!", scale = 1.0, color = (255, 255, 255), 
                              thickness = 1) #在黑色背景图上写下hello world

display.show(hello_img)   #把这张图显示出来
```

### 加载 ttf 字体与计算字符串尺寸

```py
from maix import image, display

img = image.new(color=(255, 255, 255))
image.load_freetype("/home/res/sans.ttf")
s = "二进制例程"
x, y = image.get_string_size(s, 3)
img.draw_string(0, 120 - (y + 5), s, 3, (255, 0, 0)) # show left-button

s = "可执行文件示例"
x, y = image.get_string_size(s, 2)
img.draw_string(240 - x, 0, s, 2, (0, 255, 0)) # show right-up # wait fix

image.free_freetype()

s = "bin example"
x, y = image.get_string_size(s, 1)
img.draw_string(0, 240 - (y + 5), s, 1, (0, 0, 255)) # show left-button

display.show(img)

```

默认为utf-8

### 在屏幕上画椭圆

```py
from maix import image, display
img = image.new(size = (240, 240), color = (0, 0, 0), 
                        mode = "RGB")     #创建一张黑色背景图
img.draw_ellipse(120, 40, 20, 50, 90, 0, 360, color=(0,255,0), 
                        thickness = 1)
display.show(img)
```

### 在一张图上截图、贴图、图像透明混合

[Alpha透明混合处理(BlendingAlpha)_百度百科](https://baike.baidu.com/item/Alpha透明混合处理(BlendingAlpha)/15197980)

透明图层混合目前还没能完美实现所有通道的 alpha 透明混合，范围在 0.0, 1.0 之间，目前采用 RGB 透明混合，非 RGBA 融合。

```py
from maix import image, display

img = image.new(color=(255, 0, 0))
img.draw_string(100, 100, "hello", 2, color=(0, 0, 255))

mk = img.crop(90, 90, 100, 50) # 截一张图出来, x, y, w, h
imga = image.new(color=(0, 255, 0))
imga.draw_image(mk, 10, 10)
# imga.draw_image(imga) # py no-allow use self but libmaix support
imga.draw_image(mk, 100, 100, alpha=0.5)
display.show(imga)
```

![No description has been provided for this image](data:image/jpeg;base64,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ny5P+ebflR5cn/PNvyr0bYn/ADzX8qNif881/Kj6+v5Q/wCIrL/nz+J5z5cn/PNvyo8uT/nm35V6NsT/AJ5r+VGxP+ea/lR9fX8of8RWX/Pj8TzoxP8A882/KgRP/wA82/KvRtif881/KjYn/PNfyp/X1bYP+IraX9h+J5y0bjJMbH8K6PwoCv2sMCm7HUV0QSMdI1/KngKDwoXd6CorYtTp2S3PGz/j/wDtbCSwqpWv5iUUUV5p+YsKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKQMm0/OM0Mf3TeuK59nYSNlzjNb06akj28ryz67zJSOh/EfnR+I/Oucz7n86Mn1P51osOj2f9VLLWZ0f4j86PxH51zeT6n86Mn1P50fV0H+qn986T8R+dH4j865vJ9T+dGT6n86Pq6D/VT++dJ+I/Oj8R+dc3k+p/OjJ9T+dH1dB/qp/fOk/EfnR+I/OubyfU/nRk+p/Oj6ug/wBVP750n4j86PxH51zeT6n86Mn1P50fV0H+qn986T8R+dH4j865vJ9T+dGT6n86Pq6D/VT++dJ+I/Oj8R+dc3k+p/OjJ9T+dH1dB/qp/fOk/EfnR+I/OubyfU/nRk+p/Oj6ug/1U/vnSfiPzo/EfnXN5PqfzoyfU/nR9XQf6qf3zpPxH50fiPzrm8n1P50uT6n86Pq6D/VT++dHx6j86OPUfnXOZPqfzpVPzDk9fWj2CIqcKzhDn59joqKB90fSiuW1mfJVIck+UKKKKRmFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAHY/Q1zh6n6muj7H6GubP8X1NdeHWjPtOFLLnYlFFFbn2l3JhRRRTC9gooooC/mFFFFAXYUUUUBcKKKKAuwooooC7CiiigLhRRRQF2FFFFAXYUUUUBe4Uq/eH1pKVfvD60X0Mq/IoSjbodGPuj6UtA+6PpRXnSep+RVlacn5hRRRUmIUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAdj9DXNnq31rpOx+hrmz1b6muvD7H2nCn2xKKKK6D7STtcUcH/eoAwKdcLsFmR/FupmcstXKPuo56NeFZvTRC0gpTSCpXws392L0WgUUUVIJtyCiiimhvSVrahS0CkobuTJu1hR1/wB6kxgU+4Xy1syP4s0zOSKpx5UYUsV7RuXYXof96gjAFOuF8sWh/vbqaTkrVSVoxKw+Ip4nmnTWwlBopazNr6p2EooopBLSN0FFFFO42lGHMgpV+8PrSUq/eH1pGVb+HL0OjH3R9KWgfdH0orz5bn5DW/iS9QoooqTIKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAOx+hrmz1b6muk7H6GubPVvqa68PsfacKfbEoooroPs57MluAzfYdg3Md20HjPrTIozKw8rl/QjA/OrTxJLbWUtwf9Hi3bv8AZqu91JcI0YGLWQ/cHBXHvXQ/gXkfPYOvU56lOitV17COkqzsgGWi++vbn3pgIKtt6fxLU8cgkH2aTmHH3e/tzVdQ6yeTL/rIv4fY1Cj7r8j0qWKmsR7Ksvn3F42/7VJ0H7z8qdkL85qSEKjGecZSskdWIrqlH20RiRs7fIMex/xpHGx8AYb9KcbiWVDHjbb/AN2nxSrIpt7gYt+3rmrsef8AXMVKPtYrTsRDO7n7tIRk/L0pqB4QYJOvb6U8cDYOtFSPLJo9DD1VUSfe4+8/1dh/wKo6kvP9XYf8CpnpWtXWETzctek0x95/q7D/AIFTD2p15/q7D/gVNPapqfDE0y9NxmorRCruZ22nDD7oojjaXAQbWfse1PgRTlpji1X7wpHuHlV0QbbZu3cVMY3ZrXxdR1PZUVdoaySrcMgGWi++vbn3puQVbH3f4lqeOQSD7NJ/qv7vf25quAyyeTJ/rIuq+xocew6OJfP7Ke4tFFFZnbFWnyvYKVfvD60lKv3h9aRFb+HI6QfdH0ooH3R9KK8+W5+QVv4kvUKKKKkyCiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKADsfoa5s9W+prpOx+hrmz1b6muvD7H2nCn2xKKKK6D7OezJb2VxY20A6SZqI5Gcd6kvDiLTm/3s1Hggs392t5v93FHlZbSalVcuo5eoz+NOuz+8hnP/LfIP4Uzrkf3ulPvTujsVHbdSpO0nc0zBNSpuPQjblWC9Fq151tFYqNmY2/1/t6VWG5Thf4fvU6KUKrB0zC3+tH8qzW48xw7r4dO3yJhPbbcrafJ/e3UedbY3NZ/J/e3UzyFlbMJ+ftF/8AXp4sLgZY43f8880nuc0JYVtU22mQ3Ei3Mwde1N6thqRWViTGMYpc8805u7Z6eHoKg1bbUfef6uw/4FUdSXn+rsP+BVH6VpUd4o4cu5nGo5El5/q7D/gVR9xT7z/V2H/AqZ3ok/diisr5rVI7XJLo/wCggL/qh/rh/KowwkIA4IHSpEdRG8bcq+PMg/lzT2iS43vB8rtgLB6fjSTtBIiClhZTk9b9SHaxxhuh4HrS3m0XMZX/AI+FH+kH19KkKwwYDt++i+6PXNQZPLv96T7xqqbSiD5q9VVOw4UlFFY9T1Y6t3ClX7w+tJSr94fWpIrfw5eh0g+6PpRQPuj6UV58tz8grfxJeoUUUVJkFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAHY/Q1zZ6t9TXSdj9DXNnq31rrw+x9pwn9sSiiiug+0YUtJS9qbeiRKjH7PUSiilNN6O4OC+10EoooqTSCXMoSdgzS5PqfzpKKRlyrnV1fzAUUtJVb3LSa0YUUUGi97EqMYu8QopRSGnf3ikoy12Cjp0pRQaWzsTaLdhOvWiilpXsOHJCD0EooooG1aKkgpV+8PrSUq/eH1pGdb+HL0OkH3R9KKB90fSivPlufkFb+JL1CiiipMgooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigBCcofl7GudYEueMcmujOWGM4GKzTpQYBvMxk+ldNGaW59Rw/j6GEc3Ue5mf8C/Sj/gVaf9k/8ATf8ASj+yf+m/6Vv7aPc+l/t7L2leRmf8Co/4FWn/AGSf+e/6Uf2T/wBNv0pe0j3D+38F/MZn/AqP+BVp/wBk/wDTb9KP7J/6bfpR7SPcP7fwX8xmf8Co/wCBVp/2T/02/Sj+yf8Apt+lHtI9w/t/BfzGZ/wKj/gVaf8AZP8A02/Sj+yf+m36Ue0j3D+38F/MZn/AqP8AgVaf9k/9Nv0o/sn/AKbfpR7SPcP9YMF/MZn/AAL9KP8AgVaf9k/9Nv0o/sn/AKbfpR7SPcP7fwX8xmf8Co/4FWn/AGT/ANNv0o/sn/pt+lHtI9w/t/BfzGZ/wKj/AIFWn/ZP/Tb9KP7J/wCm36Ue0j3D+38F/MZn/AqP+BVp/wBk/wDTb9KP7J/6bfpR7SPcP7fwX8xmf8C/Sj/gX6Vp/wBk/wDTb9KP7J/6bfpR7SPcP7fwX8xmc+lKudw471pf2SP+en6Uo0oA58z9KHViTUz3ByjJRkaI+6PpRQOgFFcUtWfnFR80m0FFFFSZhRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQXzNRsFFFFArahRRRTFcKKKKAuwooooC7CiiigLsKKKKAuwooooC7CiiigLsKKKKAuwooooC7CiiigLsKKKKLlbbMKKKKCXpoFFFFIQUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQB//9k=)

### 图像的缩放、旋转、翻转

- resize(w, h, func) # width, height, cv::INTER_LINEAR
- flip(code) # -1 horizontal & vertical, 1 horizontal, 0 vertical
- rotate(angle, adjust) # [-360, +360], [adjust uasge](https://blog.csdn.net/qq_40622955/article/details/119180886)

```py
from maix import image, display

img = image.new(color=(255, 0, 0))
img.draw_string(100, 100, "KL", 2, color=(0, 0, 255))

mk = img.crop(90, 90, 50, 50)

imga = image.new(color=(0, 255, 0))

imga.draw_image(mk, 10, 10) # 原图

imga.draw_image(mk.rotate(-90), 70, 10) # 顺时针 90 旋转

imga.draw_image(mk.flip(1), 130, 10) # 水平翻转 horizontal

imga.draw_image(mk.resize(80, 50), 10, 80) # 缩放到 (80, 50)

imga.draw_image(mk.flip(0), 100, 80) # 垂直翻转 vertical

imga.draw_image(mk.rotate(-135, adjust=0), 10, 150) # 顺时针 135 旋转

imga.draw_image(mk.rotate(+45, adjust=1), 100, 150) # 逆时针 45 旋转

display.show(imga)
```

### 打开图像与保存文件

现在保存文件根据文件名后缀存储对应图像格式，如 .jpg 或 .png 时会编码存储图片，如果想要在 cv2 中使用，以下为互转的示例。

```py
from maix import image, display

img = image.new(size=(240, 240), mode="RGB", color=(255, 255, 255))
img.draw_line(0, 0, 240, 240)
img.draw_rectangle(40, 120, 160, 200, color=(255, 0, 0), thickness=16) #
img.draw_circle(120, 120, 20, color=(0, 255, 0))
img.draw_string(40, 40, "dalaoshu", 2, color=(0, 0, 255))

import cv2
import numpy as np
cv_img = cv2.imdecode(np.frombuffer(img.tobytes('jpg'), np.uint8), cv2.IMREAD_COLOR)

cv_img = cv_img[ : , : , (2,1,0)]

tmp = image.load(cv_img.tobytes(), cv_img.shape)

tmp.save('tmp.jpg')

img_encode = cv2.imencode('.jpg', cv_img)[1]

tmp = image.open(img_encode.tobytes())

tmp.save('tmp.jpg')
```

### 【传统视觉基础】寻找色块（颜色识别）

> 该功能需要更新到 0.5.1 版本以后，填色的顺序为 [(L 最小值， L 最大值， A 最小值， A 最大值， B 最小值， B 最大值)]。

使用 **find_blobs** 的查找色块算法，查找图像中符合 LAB 颜色阈值的色块，可以在列表中放入多个阈值区间进行匹配，通过阈值编辑工具可将目标颜色变成白色意为提取，其他颜色全变为黑色表示忽略。

如 `blue = 13, 54, 11, 48, -91, -28` 为什么是 蓝色 的 lab 阈值，这是因为使用 LAB 阈值工具可以获得两个期望颜色区间的最大和最小的 L A B 值，所以上图对应的下图示意图的顺序。

现已支持在线图传调试 LAB 阈值 [wiki.sipeed.com/threshold](https://wiki.sipeed.com/threshold) ，动态调试效果请看 [Github 实现](https://github.com/junhuanchen/thresholding-filter-browser-html)。

注意，在线调试使用的是 OPENCV 的函数，和 OPENMV 的实际表现在 Y 通道上有差距，如果遇到调试时可用，实机有差距时，只需要将调试出来的 L 值通道，对其 ±10 或 ±20 就可以使用了。

> Lab颜色空间中的L分量用于表示像素的亮度，取值范围是 [0,100],表示从纯黑到纯白；a表示从红色到绿色的范围，取值范围是 [127,-128]；b表示从黄色到蓝色的范围，取值范围是 [127,-128]。

```
from maix import image, display, camera
blue = [(34, 100, -38, 3, -128, -28)]  # 0.5.0 以后蓝色的 lab 阈值，0.4.9 之前为 [(13, 11, -91, 54, 48, -28)]
while True:
    img = camera.capture()
    blobs = img.find_blobs(blue, merge=True)    #在图片中查找lab阈值内的颜色色块 merge 合并小框。
    if blobs:
        for i in blobs:
            img.draw_rectangle(i["x"], i["y"], i["x"] + i["w"], i["y"] + i["h"], 
                               color=(0, 0, 255), thickness=1) #将找到的颜色区域画出来
    display.show(img)
```

### 【传统视觉基础】阈值处理[#](https://wiki.sipeed.com/soft/maixpy3/zh/usage/vision/maixpy3-example.html#【传统视觉基础】阈值处理)

该功能需要更新到 0.5.3 版本以后

该功能需要更新到 0.5.3 版本以后

基于上述获得的 LAB 阈值，可以直接应用到图像上（俗称二值化），便于后续的寻线寻迹预处理，可以解决红、黄、蓝、绿线等各种场合。

![123.jpg](data:image/jpeg;base64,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)

这里演示的是蓝色跑道白色数值的场合，当然具体情况具体分析吧！

```python
from maix import image, display, camera
THRESHOLD = [(34, 100, -38, 3, -128, -28)]
while True:
    img = camera.capture().binary(THRESHOLD, invert=False, zero=False) # invert 取反阈值，zero 是否不填充阈值区域。
    display.show(img)
```

![No description has been provided for this image](data:image/jpeg;base64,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)

