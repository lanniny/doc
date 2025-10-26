## 环境配置
```
conda create -n MediaPipe #创建虚拟环境
conda activate MediaPipe
pip install MediaPipe #下载包
```
### 推荐实用jupyter notbook
#### **(1) 安装 Jupyter Notebook**
```
conda create -n jupyter
conda activate jupyter
conda install jupyter notebook
# 检查是否安装好  
jupyter notebook --version #安装好了会输出版本号

```
#### **(2) 生成 Jupyter 配置文件**
```
jupyter notebook --generate-config  
  
# (base) root@ecs-4461:~# jupyter notebook --generate-config  
# Writing default config to: /root/.jupyter/jupyter_notebook_config.py
```
这会生成配置文件 `~/.jupyter/jupyter_notebook_config.py`。
#### **(3) 设置 Jupyter 密码**
```
jupyter notebook password   # [JupyterPasswordApp] Wrote hashed password to /root/.jupyter/jupyter_server_config.json   
```
#### **(4) 修改 Jupyter 配置文件**

`vim ~/.jupyter/jupyter_notebook_config.py   `

输入 `i`，开启编辑模式。

修改以下配置：
```
c.NotebookApp.ip = '0.0.0.0'  # 允许所有IP访问   
c.NotebookApp.port = 8888      # 指定端口（可改）  
c.NotebookApp.open_browser = False  # 不自动打开浏览器   c.NotebookApp.allow_remote_access = True  # 允许远程访问   
```

或

``## The IP address the Jupyter server will listen on.   #  Default: 'localhost'   c.ServerApp.ip = '0.0.0.0'  # 允许所有IP访问      ## The port the server will listen on (env: JUPYTER_PORT).   #  Default: 0   c.ServerApp.port = 8888      # 指定端口（可改）      ## Whether to open in a browser after starting.   #                          The specific browser used is platform dependent and   #                          determined by the python standard library `webbrowser`   #                          module, unless it is overridden using the --browser   #                          (ServerApp.browser) configuration option.   #  Default: False   c.ServerApp.open_browser = False  # 不自动打开浏览器      ## Whether to open in a browser after starting.   #  See also: ExtensionApp.open_browser   c.LabServerApp.open_browser = False      ## Allow requests where the Host header doesn't point to a local server   #     #         By default, requests get a 403 forbidden response if the 'Host' header   #         shows that the browser thinks it's on a non-local domain.   #         Setting this option to True disables this check.   #     #         This protects against 'DNS rebinding' attacks, where a remote web server   #         serves you a page and then changes its DNS to send later requests to a   #         local IP, bypassing same-origin checks.   #     #         Local IP addresses (such as 127.0.0.1 and ::1) are allowed as local,   #         along with hostnames configured in local_hostnames.   #  Default: False   c.ServerApp.allow_remote_access = True  # 允许远程访问   ``

保存 (`Shift+:` → `wq` → `Enter`)。

##### 补充vim基础的查找方式

- **正向查找（向下搜索）**
    
    - 按 `/`，输入要查找的**关键字**，按 `Enter`。
        
    - 示例：查找 `ip`
        
        `/ip   `
        
    - 跳转到下一个匹配项：按 `n`
        
    - 跳转到上一个匹配项：按 `N`（Shift + n）
        
    
- **反向查找（向上搜索）**
    
    - 按 `?`，输入关键字，按 `Enter`。
        
    - 示例：
        
        `?ip   `
        
    - `n` 和 `N` 的跳转方向与 `/` 相反。
        
    

#### **(5) 启动 Jupyter Notebook**
```
jupyter notebook --no-browser --port=8888   # 或 我使用如下，因为我使用的是 root   jupyter notebook --no-browser --port=8888 --allow-root   
```
或使用 `screen` 或 `tmux` 保持后台运行：

`screen -S jupyter   jupyter notebook --no-browser --port=8888   # 按 Ctrl+A, 再按 D 退出 screen（进程保持运行）`

输入密码（后续远程连接需要）。
### 注意
由于昇腾AIpro香橙派的自动休眠的特点，打开终端不操作会自动关闭导致jupyter服务异常，这里建议直接关闭自动休眠：
```
sudo systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target
```
## hands.py(基础功能)
```
import cv2
import mediapipe as mp
mp_hands=mp.solutions.hands
hands=mp_hands.Hands()
mp_drawing=mp.solutions.drawing_utils

cap=cv2.VideoCapture(0)

while cap.isOpened():
    success,image=cap.read()
    if not success:
        print("无法读取摄像头数据")
        continue
    image=cv2.cvtColor(cv2.flip(image,1),cv2.COLOR_BGR2RGB)
    image.flags.writeable=False
    results=hands.process(image)
    image.flags.writeable=True
    image=cv2.cvtColor(image,cv2.COLOR_RGB2BGR)
    if results.multi_hand_landmarks:
        for hand_landmarks in results.multi_hand_landmarks:
            mp_drawing.draw_landmarks(image,hand_landmarks,mp_hands.HAND_CONNECTIONS)
    cv2.imshow('MediaPipe Hands',image)
    if cv2.waitKey(5)&0xFF==27:
        break
cap.release()
cv2.destroyAllWindows()
```

这段代码使用了 `OpenCV` 和 `MediaPipe` 来实时捕获视频流并处理手部关键点检测。下面是逐行讲解代码的每个部分。

### 导入库

```python
import cv2
import mediapipe as mp
```

* `cv2`：这是 OpenCV 库，常用于图像处理、视频处理等。我们用它来捕获视频流、处理图像和展示图像。
* `mediapipe`：这是 Google 的一个跨平台的机器学习框架，主要用于实时计算机视觉任务，比如手部跟踪、面部检测等。

### 初始化 MediaPipe Hands 模块

```python
mp_hands = mp.solutions.hands
hands = mp_hands.Hands()
mp_drawing = mp.solutions.drawing_utils
```

* `mp.solutions.hands`：这是 MediaPipe 中处理手部关键点检测的模块。
* `hands = mp_hands.Hands()`：创建 `Hands` 类的实例，用于处理和检测手部的关键点。`Hands` 类内部封装了手部检测的整个流程。
* `mp_drawing = mp.solutions.drawing_utils`：导入 MediaPipe 提供的绘制工具，用于在图像上绘制手部关键点和连接线。

### 打开摄像头

```python
cap = cv2.VideoCapture(0)
```

* `cv2.VideoCapture(0)`：打开摄像头设备，`0` 表示默认的摄像头。此方法返回一个 `cap` 对象，用于捕获视频流。

### 主循环：读取视频帧并进行手部检测

```python
while cap.isOpened():
    success, image = cap.read()
    if not success:
        print("无法读取摄像头数据")
        continue
```

* `cap.isOpened()`：检查摄像头是否成功打开。如果打开失败（如摄像头连接问题），循环会停止。
* `cap.read()`：从摄像头读取一帧图像，返回 `success`（读取是否成功）和 `image`（读取的图像数据）。如果读取失败，跳过当前帧。

### 预处理图像

```python
image = cv2.cvtColor(cv2.flip(image, 1), cv2.COLOR_BGR2RGB)
```

* `cv2.flip(image, 1)`：翻转图像，`1`表示水平翻转。这是为了模拟镜像效果，使得图像中的手部动作和显示的一致。
* `cv2.cvtColor(image, cv2.COLOR_BGR2RGB)`：将 OpenCV 默认的 BGR 格式图像转换为 RGB 格式，因为 MediaPipe 处理的是 RGB 图像。

### 禁用图像写入，进行手部检测

```python
image.flags.writeable = False
results = hands.process(image)
```

* `image.flags.writeable = False`：设置图像为不可写，表示我们不打算修改这个图像。此操作是为了优化性能，因为在调用 `hands.process` 时，MediaPipe 需要图像数据来进行处理，但不需要改变图像本身。
* `hands.process(image)`：将图像传递给 `Hands` 类进行手部检测，返回的 `results` 包含手部关键点的信息。

### 恢复图像写入，转换图像格式

```python
image.flags.writeable = True
image = cv2.cvtColor(image, cv2.COLOR_RGB2BGR)
```

* `image.flags.writeable = True`：恢复图像可写，使得后续的处理或绘制操作可以对图像进行修改。
* `cv2.cvtColor(image, cv2.COLOR_RGB2BGR)`：将图像从 RGB 格式转换回 BGR 格式，因为 OpenCV 默认使用 BGR 格式。

### 绘制手部关键点和连接线

```python
if results.multi_hand_landmarks:
    for hand_landmarks in results.multi_hand_landmarks:
        mp_drawing.draw_landmarks(image, hand_landmarks, mp_hands.HAND_CONNECTIONS)
```

* `results.multi_hand_landmarks`：如果检测到手部，`multi_hand_landmarks` 会包含多个手的关键点坐标。`results` 中的每一项代表一只手的关键点。
* `mp_drawing.draw_landmarks(image, hand_landmarks, mp_hands.HAND_CONNECTIONS)`：在图像上绘制手部关键点，`hand_landmarks` 包含每只手的关键点坐标，`mp_hands.HAND_CONNECTIONS` 是一组手部关键点之间的连接关系，用于绘制手指之间的连线。

### 显示图像

```python
cv2.imshow('MediaPipe Hands', image)
```

* `cv2.imshow('MediaPipe Hands', image)`：在窗口中显示处理后的图像。窗口名为 "MediaPipe Hands"。

### 检测退出条件

```python
if cv2.waitKey(5) & 0xFF == 27:
    break
```

* `cv2.waitKey(5)`：等待 5 毫秒查看用户是否按下键盘按键。
* `& 0xFF == 27`：检测是否按下 `Esc` 键（ASCII 值 27）。如果按下 `Esc` 键，退出循环。

### 释放资源

```python
cap.release()
cv2.destroyAllWindows()
```

* `cap.release()`：释放摄像头资源，关闭摄像头。
* `cv2.destroyAllWindows()`：关闭所有 OpenCV 显示的窗口。

### 总结

整个代码流程包括以下几个步骤：

1. **打开摄像头**，从视频流中获取图像。
2. **预处理图像**：对图像进行翻转和格式转换，准备好输入给 `MediaPipe` 进行手部检测。
3. **调用 `MediaPipe` 进行手部关键点检测**。
4. **绘制手部关键点**：在图像上标出手部的 21 个关键点，并连接起来形成手指的轮廓。
5. **显示处理后的图像**：将结果展示在窗口中。
6. **等待用户按键**，按 `Esc` 键退出程序。
7. **释放资源**，关闭摄像头和窗口。

这个代码实现了手部跟踪，并将每只手的关键点通过连线的方式绘制在摄像头画面上，是一个经典的使用 `MediaPipe` 进行实时计算机视觉应用的例子。
