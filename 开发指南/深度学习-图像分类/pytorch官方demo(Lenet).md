![image.png](https://gitee.com/lanniny/image/raw/master/img/20251020112423236.png)


## mode.py
```
import torch.nn as nn  
import torch.nn.functional as F  
  
class LeNet(nn.Module):  #定义LeNet继承于nn.Module这个父类  
    def __init__(self):  
        super(LeNet, self).__init__() #解决多基层调用中的一系列问题  
        self.conv1 = nn.Conv2d(3, 16, 5)#通过nn.Conv2d这个函数定义卷积层  
        self.pool1 = nn.MaxPool2d(2, 2)  
        self.conv2 = nn.Conv2d(16, 32, 5)  
        self.pool2 = nn.MaxPool2d(2, 2)  
        self.fc1 = nn.Linear(32*5*5, 120)  
        self.fc2 = nn.Linear(120, 84)  
        self.fc3 = nn.Linear(84, 10)  
  
    def forward(self, x):  
        x = F.relu(self.conv1(x))    # input(3, 32, 32) output(16, 28, 28)  
        x = self.pool1(x)            # output(16, 14, 14)  
        x = F.relu(self.conv2(x))    # output(32, 10, 10)  
        x = self.pool2(x)            # output(32, 5, 5)  
        x = x.view(-1, 32*5*5)       # output(32*5*5)  
        x = F.relu(self.fc1(x))      # output(120)  
        x = F.relu(self.fc2(x))      # output(84)  
        x = self.fc3(x)              # output(10)  
        return x
```
## train.py
```
import torch  
import torchvision  
import torch.nn as nn  
from model import LeNet  
import torch.optim as optim  
import torchvision.transforms as transforms  
import numpy as np  
import matplotlib.pyplot as plt  
def main():  
    transform = transforms.Compose(  
        [transforms.ToTensor(),  
         transforms.Normalize((0.5, 0.5, 0.5), (0.5, 0.5, 0.5))])  
  
    # 50000张训练图片  
    # 第一次使用时要将download设置为True才会自动去下载数据集  
    train_set = torchvision.datasets.CIFAR10(root='./data', train=True,  
                                             download=False, transform=transform)  
    train_loader = torch.utils.data.DataLoader(train_set, batch_size=36,  
                                               shuffle=True, num_workers=0)  
  
    # 10000张验证图片  
    # 第一次使用时要将download设置为True才会自动去下载数据集  
    val_set = torchvision.datasets.CIFAR10(root='./data', train=False,  
                                           download=False, transform=transform)  
    val_loader = torch.utils.data.DataLoader(val_set, batch_size=5000,  
                                             shuffle=False, num_workers=0)  
    val_data_iter = iter(val_loader)  
    val_image, val_label = next(val_data_iter)  
  
    # classes = ('plane', 'car', 'bird', 'cat',  
    #            'deer', 'dog', 'frog', 'horse', 'ship', 'truck')  
    net = LeNet()  
    loss_function = nn.CrossEntropyLoss()  
    optimizer = optim.Adam(net.parameters(), lr=0.001)  
  
    for epoch in range(5):  # loop over the dataset multiple times  
  
        running_loss = 0.0  
        for step, data in enumerate(train_loader, start=0):  
            # get the inputs; data is a list of [inputs, labels]  
            inputs, labels = data  
  
            # zero the parameter gradients  
            optimizer.zero_grad()  
            # forward + backward + optimize  
            outputs = net(inputs)  
            loss = loss_function(outputs, labels)  
            loss.backward()  
            optimizer.step()  
  
            # print statistics  
            running_loss += loss.item()  
            if step % 500 == 499:    # print every 500 mini-batches  
                with torch.no_grad():  
                    outputs = net(val_image)  # [batch, 10]  
                    predict_y = torch.max(outputs, dim=1)[1]  
                    accuracy = torch.eq(predict_y, val_label).sum().item() / val_label.size(0)  
  
                    print('[%d, %5d] train_loss: %.3f  test_accuracy: %.3f' %  
                          (epoch + 1, step + 1, running_loss / 500, accuracy))  
                    running_loss = 0.0  
  
    print('Finished Training')  
  
    save_path = './Lenet.pth'  
    torch.save(net.state_dict(), save_path)  
  
  
if __name__ == '__main__':  
    main()
```

## predicct.py
```
import torch  
import torchvision.transforms as transforms  
from PIL import Image  
  
from model import LeNet  
  
  
def main():  
    transform = transforms.Compose(  
        [transforms.Resize((32, 32)),  
         transforms.ToTensor(),  
         transforms.Normalize((0.5, 0.5, 0.5), (0.5, 0.5, 0.5))])  
  
    classes = ('plane', 'car', 'bird', 'cat',  
               'deer', 'dog', 'frog', 'horse', 'ship', 'truck')  
  
    net = LeNet()  
    net.load_state_dict(torch.load('Lenet.pth'))  
  
    im = Image.open('1.jpg')  
    im = transform(im)  # [C, H, W]  
    im = torch.unsqueeze(im, dim=0)  # [N, C, H, W]  
  
    with torch.no_grad():  
        outputs = net(im)  
        predict = torch.max(outputs, dim=1)[1].numpy()  
    print(classes[int(predict)])  
  
  
if __name__ == '__main__':  
    main()
```


### 1. 整体功能概述 (High-Level Summary)

- 核心目标：
    
    这套代码的核心目标是构建、训练并部署一个卷积神经网络（CNN），用于图像分类。具体来说，它要解决的问题是：教会计算机识别CIFAR-10数据集中的10种不同类别的彩色图片（如飞机、汽车、鸟类等）。
    
- 核心逻辑：
    
    它通过**“责任分离”**的架构模式来实现这个目标：
    
    1. `model.py` **定义了“大脑”**（即LeNet的网络结构）。
        
    2. `train.py` **扮演“老师”**，用`CIFAR-10`数据来训练这个“大脑”，并保存训练好的“记忆”（即模型权重）。
        
    3. `predict.py` **扮演“用户”**，加载这个训练好的“大脑”，用它来识别一张全新的、它从未见过的图片。
        

---

### 2. 逐行/逐块深度解析 (Detailed Walkthrough)

我们将按照逻辑顺序：`model.py` (蓝图) -> `train.py` (构建) -> `predict.py` (使用) 来进行。

#### 第 1 部分: `model.py` (“大脑”的蓝图)

这是你整个项目的核心架构。

Python

```
import torch.nn as nn
import torch.nn.functional as F

class LeNet(nn.Module):
    def __init__(self):
        super(LeNet, self).__init__()
```

- What (它在做什么？)：
    
    这里定义了一个名为LeNet的Python类，它“继承”自PyTorch的nn.Module基类。__init__是这个类的构造函数（或“初始化函数”）。super().__init__()是必须调用的“咒语”，用来正确初始化它的父类nn.Module。
    
- Why (为什么要这么做？)：
    
    在PyTorch中，所有神经网络模型都必须继承nn.Module。这是PyTorch的“规矩”。
    
    - **架构师视角**：继承`nn.Module`能让你的`LeNet`类自动获得大量关键功能，比如：
        
        1. **参数追踪**：它会自动“发现”你定义在`self`上的所有可学习层（如`nn.Conv2d`），并将它们的权重（parameters）收集起来法，让我们能轻松地保存和加载模型的权重。。
            
        2. **状态管理**：它提供了`state_dict()`和`load_state_dict()`方
            
        3. **模式切换**：它有`.train()`和`.eval()`方法，可以切换模型的训练/评估模式。
            

Python

```
        # 1. 声明“积木”
        self.conv1 = nn.Conv2d(3, 16, 5)
        self.pool1 = nn.MaxPool2d(2, 2)
        self.conv2 = nn.Conv2d(16, 32, 5)
        self.pool2 = nn.MaxPool2d(2, 2)
        self.fc1 = nn.Linear(32*5*5, 120)
        self.fc2 = nn.Linear(120, 84)
        self.fc3 = nn.Linear(84, 10)
```

- What (它在做什么？)：
    
    __init__的唯一工作就是**“声明”你的模型需要用到的所有“积木”（层）。它不关心**这些积木如何连接。
    
    - `nn.Conv2d(3, 16, 5)`：一个2D卷积层。
        
        - `3`：**输入通道数**。
            
        - `16`：**输出通道数**（即使用16个不同的卷积核/滤波器）。
            
        - `5`：卷积核的大小 ($5 \times 5$)。
            
    - `nn.MaxPool2d(2, 2)`：一个2D最大池化层，窗口大小 $2 \times 2$，步长为2。
        
    - `nn.Linear(32*5*5, 120)`：一个全连接层（或叫“线性层”）。
        
        - `32*5*5`：输入特征数（800）。
            
        - `120`：输出特征数。
            
- **Why (为什么要这么做？)**：
    
    - 陷阱/关键点1：in_channels=3
        
        经典LeNet是为MNIST（28×28×1的灰度图）设计的，它的第一个卷积层是nn.Conv2d(1, 6, 5)。你的代码用的是3，这是你适配CIFAR-10（32×32×3的彩色图）所做的最关键的改动。
        
    - 陷阱/关键点2：32*5*5这个“魔术数字”
        
        这个800不是拍脑袋想的，它是由前面卷积/池化层严格计算得出的。我们将在forward函数里推导它。
        

Python

```
    def forward(self, x):
        # 2. “搭建积木”
        x = F.relu(self.conv1(x))    # input(3, 32, 32) output(16, 28, 28)
        x = self.pool1(x)            # output(16, 14, 14)
        x = F.relu(self.conv2(x))    # output(32, 10, 10)
        x = self.pool2(x)            # output(32, 5, 5)
```

- What (它在做什么？)：
    
    forward函数定义了数据前向传播的“路径”。它告诉PyTorch，当数据x进来时，应该按什么顺序流过__init__中声明的那些“积木”。
    
    - `F.relu(...)`：这是一个“激活函数”，它给模型引入了非线性（简单理解：把所有负数输出都变成0）。
        
- **Why (为什么要这么做？)**：
    
    - **架构师视角**：`__init__`（声明）和`forward`（执行）的分离，是PyTorch的**核心设计哲学**。它让模型结构非常清晰。
        
    - **推导“魔术数字”`32*5*5`**：
        
        1. `x` 输入: `[BatchSize, 3, 32, 32]` (CIFAR-10的尺寸)
            
        2. `conv1(x)`: `(32 - 5) + 1 = 28`。 尺寸变为 `[BatchSize, 16, 28, 28]`。
            
        3. `pool1(x)`: 尺寸减半。 尺寸变为 `[BatchSize, 16, 14, 14]`。
            
        4. `conv2(x)`: `(14 - 5) + 1 = 10`。 尺寸变为 `[BatchSize, 32, 10, 10]`。
            
        5. `pool2(x)`: 尺寸减半。 尺寸变为 `[BatchSize, 32, 5, 5]`。
            
    - **看！** 此时，我们的特征图是一个三维张量 `[32, 5, 5]`。这就是`32*5*5`的由来。
        

Python

```
        x = x.view(-1, 32*5*5)       # output(32*5*5)
        x = F.relu(self.fc1(x))      # output(120)
        x = F.relu(self.fc2(x))      # output(84)
        x = self.fc3(x)              # output(10)
        return x
```

- **What (它在做什么？)**：
    
    - `x.view(-1, 32*5*5)`：这是**“压平”(Flatten)操作**。它把三维的特征图`[BatchSize, 32, 5, 5]`，“拍扁”成一个一维的向量`[BatchSize, 800]`。
        
    - `fc1`, `fc2`：通过全连接层，并用`relu`激活。
        
    - `fc3(x)`：**最终的输出层**。
        
- **Why (为什么要这么做？)**：
    
    - **架构师视角**：`view()`是**从“卷积世界”到“全连接世界”的桥梁**。卷积层负责提取特征（“它有什么”），全连接层负责基于这些特征进行分类决策（“它是什么”）。
        
    - 陷阱/关键点3：最后一层没有ReLU！
        
        fc3是输出层，它输出的是10个类别的原始得分（logits）。我们不能在这里使用ReLU，因为train.py中使用的nn.CrossEntropyLoss损失函数期望的输入就是原始logits，它内部会自动帮你计算Softmax。
        

---

#### 第 2 部分: `train.py` (“老师”的训练手册)

这是项目的“发动机”，负责数据加载和模型训练。

Python

```
def main():
    transform = transforms.Compose(
        [transforms.ToTensor(),
         transforms.Normalize((0.5, 0.5, 0.5), (0.5, 0.5, 0.5))])
```

- What (它在做什么？)：
    
    定义了一个“数据预处理流水线”。
    
    1. `transforms.ToTensor()`：把PIL图像（像素值 $0 \sim 255$）转换成PyTorch张量（浮点数 $0.0 \sim 1.0$），并把维度从`[H, W, C]`转为`[C, H, W]`。
        
    2. `transforms.Normalize(...)`：把`[0.0, 1.0]`的数据**标准化**到`[-1.0, 1.0]`。
        
- **Why (为什么要这么做？)**：
    
    - `ToTensor`是必需的，模型只吃张量。
        
    - `Normalize`（标准化）是**加速和稳定训练的关键技巧**。数据以0为中心（有正有负）时，神经网络收敛得更快。`(0.5, 0.5, 0.5)`分别是R,G,B三个通道的均值和标准差（这里是近似值）。
        

Python

```
    train_loader = torch.utils.data.DataLoader(train_set, batch_size=36,
                                               shuffle=True, num_workers=0)
    val_loader = torch.utils.data.DataLoader(val_set, batch_size=5000,
                                             shuffle=False, num_workers=0)
```

- What (它在做什么？)：
    
    创建DataLoader（数据加载器）。它从train_set中拉取数据，并打包成“批次”(Batches)。
    
- **Why (为什么要这么做？)**：
    
    - `batch_size=36`：我们不一次喂给模型一张图，也不一次喂50000张图（内存会爆炸）。我们一次喂36张。
        
    - **陷阱/关键点4：`shuffle=True` (for Train) vs `shuffle=False` (for Val)**
        
        - **训练时(Train)必须`shuffle=True`！** 这能确保模型在每个epoch看到的数据顺序都是打乱的，防止它“背诵”顺序，从而提高**泛化能力**。
            
        - **验证时(Val)必须`shuffle=False`！** 我们需要一个**稳定**的“考卷”来评估模型，每次评估都应该在相同的顺序下进行。
            

Python

```
    val_data_iter = iter(val_loader)
    val_image, val_label = next(val_data_iter)
```

- What (它在做什么？)：
    
    这里没有使用完整的val_loader，而是从它那里只取出了第一个批次（5000张图）并永久存储在val_image和val_label中。
    
- **Why (为什么要这么做？)**：
    
    - **这是一个“巧妙”但“有风险”的写法**。
        
    - **好处（“巧妙”）**：在训练循环中，每次验证时，它不需要重新遍历整个验证集（10000张图），而是**“快速抽查”**这5000张图的准确率。这**非常快**。
        
    - **坏处（“风险”）**：你得到的`test_accuracy`并**不是在完整10000张图上的真正准确率**。模型可能会“过拟合”这5000张图，导致你得到的指标过于乐观。
        

Python

```
    net = LeNet()
    loss_function = nn.CrossEntropyLoss()
    optimizer = optim.Adam(net.parameters(), lr=0.001)
```

- What (它在做什么？)：
    
    实例化“大脑”、“教科书”和“学习方法”。
    
    1. `net = LeNet()`：创建`LeNet`模型实例。
        
    2. `loss_function = nn.CrossEntropyLoss()`：定义**损失函数**。这是分类问题的“标准教科书”，它用来衡量“预测”和“答案”之间的差距。
        
    3. `optimizer = optim.Adam(...)`：定义**优化器**。`Adam`是一种先进的“学习方法”，它知道如何根据`loss`（差距）来**微调**`net.parameters()`（大脑的权重）。
        
- Why (为什么要这么做？)：
    
    这就是PyTorch训练的“三件套”。net负责猜，loss_function负责评判，optimizer负责更新。
    

Python

```
    for epoch in range(5):  # 外循环：Epoch
        running_loss = 0.0
        for step, data in enumerate(train_loader, start=0): # 内循环：Step
            inputs, labels = data

            # --- 训练的核心五部曲 ---
            # 1. 梯度清零
            optimizer.zero_grad()
            
            # 2. 正向传播（做题）
            outputs = net(inputs)
            
            # 3. 计算损失（判分）
            loss = loss_function(outputs, labels)
            
            # 4. 反向传播（反思）
            loss.backward()
            
            # 5. 更新权重（改正）
            optimizer.step()
```

- What (它在做什么？)：
    
    这是整个项目的心脏。
    
    - `epoch`循环：把整个训练集（50000张图）完整地看一遍。
        
    - `step`循环：处理一个批次（36张图）。
        
    - **训练五部曲**：这5行代码是99%的PyTorch训练脚本的核心。
        
- **Why (为什么要这么做？)**：
    
    - **1. `optimizer.zero_grad()`**：
        
        - **陷阱/关键点5：最容易忘的“陷阱”！**
            
        - PyTorch的梯度默认是**累加(accumulate)的。如果你不手动清零，当前batch的梯度会叠加上一个batch的梯度**，你的训练将彻底跑偏。
            
    - **2. `outputs = net(inputs)`**：
        
        - 调用`model.py`中的`forward`函数，进行一次预测。
            
    - **3. `loss = loss_function(...)`**：
        
        - 用“教科书”比较`outputs`（预测）和`labels`（答案），得到一个`loss`（错误分数）。
            
    - **4. `loss.backward()`**：
        
        - **PyTorch的“魔法”所在**。它自动计算出`loss`对**每一个**模型参数（权重）的偏导数（即“梯度”）。
            
    - **5. `optimizer.step()`**：
        
        - `Adam`优化器根据`loss.backward()`算出的梯度，去**更新**`net.parameters()`中的所有权重。
            

Python

```
            if step % 500 == 499:    # print every 500 mini-batches
                with torch.no_grad():
                    outputs = net(val_image)  # [batch, 10]
                    predict_y = torch.max(outputs, dim=1)[1]
```

- What (它在做什么？)：
    
    每训练500个step（批次），就进行一次“快速抽查”。
    
    - `with torch.no_grad():`：一个上下文管理器。
        
    - `predict_y = torch.max(outputs, dim=1)[1]`：找出`outputs`中得分最高的那个**索引**。
        
- **Why (为什么要这么做？)**：
    
    - **陷阱/关键点6：`with torch.no_grad():`**
        
        - 在验证（或预测）时，我们**不需要计算梯度**。`torch.no_grad()`告诉PyTorch：“在这个代码块里，请不要追踪计算图”，这能**极大节省内存和加快计算速度**。
            
    - `torch.max(..., dim=1)[1]`：
        
        - `torch.max(..., dim=1)`会返回 `(values, indices)`（最大值，最大值的索引）。我们不关心具体分数`values`，只关心它预测的**类别索引**`indices`，所以我们取`[1]`。
            

Python

```
    torch.save(net.state_dict(), save_path)
```

- What (它在做什么？)：
    
    训练完成后，保存模型的状态字典 (state_dict)。
    
- **Why (为什么要这么做？)**：
    
    - **架构师视角/最佳实践**：我们**只保存`state_dict`（权重）**，而不保存整个模型对象。
        
    - **为什么？** 因为`state_dict`不包含任何代码，它只是一堆参数。这让它非常**灵活、轻量且可移植**。`model.py`的代码是“骨架”，`.pth`文件是“灵魂”。
        

---

#### 第 3 部分: `predict.py` (“用户”的使用手册)

这展示了如何**部署**你训练好的模型。

Python

```
    transform = transforms.Compose(
        [transforms.Resize((32, 32)),
         transforms.ToTensor(),
         transforms.Normalize((0.5, 0.5, 0.5), (0.5, 0.5, 0.5))])
```

- What (它在做什么？)：
    
    为预测定义了一个新的预处理流水线。
    
- **Why (为什么要这么做？)**：
    
    - **陷阱/关键点7：`transforms.Resize((32, 32))`**
        
        - 这是**至关重要**的一步。你的模型是用$32 \times 32$的图训练的，它的`fc1`层（`32*5*5`）是**写死的**，它**只接受$32 \times 32$的输入**。
            
        - 你用来预测的`1.jpg`可能是$800 \times 600$。`Resize`会**强制**把它缩放到$32 \times 32$，以满足模型的“输入合同”。
            
    - `ToTensor`和`Normalize`**必须和`train.py`中完全一致**，否则模型会“水土不服”。
        

Python

```
    net = LeNet()
    net.load_state_dict(torch.load('Lenet.pth'))
```

- What (它在做什么？)：
    
    先创建一个**“空壳”**（随机初始化的LeNet），然后把我们保存的Lenet.pth（“灵魂”）加载进去。
    
- Why (为什么要这么做？)：
    
    这就是state_dict方法的强大之处。我们用model.py（骨架）+ Lenet.pth（灵魂） = 完美复现了训练好的模型。
    

Python

```
    im = Image.open('1.jpg')
    im = transform(im)  # [C, H, W]
    im = torch.unsqueeze(im, dim=0)  # [N, C, H, W]
```

- **What (它在做什么？)**：
    
    1. `Image.open`：用PIL库打开图片。
        
    2. `transform(im)`：应用预处理。`im` 变为 `[3, 32, 32]` 的张量。
        
    3. `torch.unsqueeze(im, dim=0)`：在第0维增加一个维度。`im` 变为 `[1, 3, 32, 32]`。
        
- **Why (为什么要这么做？)**：
    
    - **陷阱/关键点8：`torch.unsqueeze`**
        
        - 这是**90%的初学者都会犯错**的地方。
            
        - **为什么？** 我们的模型`net`是在`train.py`中用**批次(Batch)**数据训练的，它期望的输入维度是`[N, C, H, W]`（N=批次大小）。
            
        - 而你现在只有一张图，维度是`[C, H, W]`。`unsqueeze`就是在“伪造”一个N=1的批次，即`[1, 3, 32, 32]`。没有这一步，`net(im)`会100%报错。
            

Python

```
    with torch.no_grad():
        outputs = net(im)
        predict = torch.max(outputs, dim=1)[1].numpy()
    print(classes[int(predict)])
```

- What (它在做什么？)：
    
    进行预测，找出索引，转换成Numpy数组，最后用索引从classes元组中查出类名并打印。
    
- **Why (为什么要这么做？)**：
    
    - `with torch.no_grad()`：再次使用，节省内存和算力。
        
    - `.numpy()`：`torch.max`返回的是PyTorch张量。我们需要把它转成Numpy，再转成`int`，才能用作`classes`的索引。
        

---

### 3. 关键概念与知识点 (Key Concepts)

1. **卷积神经网络 (CNN)**：
    
    - **`nn.Conv2d` (卷积层)**：核心的“特征提取器”。它用小的滤波器（$5 \times 5$）在图像上滑动，来“看”局部的模式（如边缘、拐角、纹理）。
        
    - **`nn.MaxPool2d` (池化层)**：核心的“降维器”。它缩小特征图，使模型对特征的**位置**不那么敏感（平移不变性），并减少计算量。
        
    - **`nn.Linear` (全连接层)**：核心的“决策者”。它收集所有提取到的特征，并“投票”决定最终的分类。
        
    - **`F.relu` (激活函数)**：为模型引入“非线性”，让它能学习复杂的关系（而不只是简单的线性关系）。
        
2. **PyTorch 框架 (The Framework)**：
    
    - **`nn.Module`**：所有模型的“父类”，提供参数追踪和状态管理。
        
    - **`Dataset` & `DataLoader`**：PyTorch中加载和批处理数据的**标准工业流程**。
        
    - **`transforms.Compose`**：标准化的数据预处理流水线。
        
    - **Autograd (自动微分)**：`loss.backward()`背后的“魔法”，自动计算所有梯度。
        
    - **`state_dict`**：保存和加载模型的**最佳实践**，只保存权重，不保存代码。
        
3. **软件架构 (The Architecture)**：
    
    - **模块化 (Modularity)**：将项目拆分为`model.py`, `train.py`, `predict.py`是**专业软件开发的核心思想**。它让代码**可维护、可重用、可读性强**。
        
4. **图像处理 (Image Processing)**：
    
    - **`PIL (Pillow)`**：Python中用于打开、操作图像的标准库。
        
    - **标准化 (Normalization)**：将数据（像素）缩放到一个标准范围（如`[-1, 1]`），是训练神经网络的**关键前置步骤**。
        

---

### 4. 代码质量与改进建议 (Code Quality & Refactoring)

- **优点**：
    
    1. **极好的模块化**：`model`/`train`/`predict`的“三分离”架构是**10/10**的优点，是专业级的做法。
        
    2. **遵循最佳实践**：代码正确使用了`state_dict`、`with torch.no_grad()`、`optimizer.zero_grad()`等所有关键概念。
        
    3. **清晰**：代码简洁明了，没有多余的复杂逻辑。
        
- **改进建议**：
    
    1. **健壮性 (Validation Loop)**：
        
        - **问题**：如前所述，`val_loader`的“快捷方式”会给出**有偏差的、过于乐观的**准确率。
            
        - **重构**：我们应该在训练循环之外定义一个`validate`函数，它**完整地遍历整个`val_loader`来计算一个真实的**准确率。
            
    2. **可读性/健壮性 (Magic Number)**：
        
        - **问题**：`model.py`中的`self.fc1 = nn.Linear(32*5*5, 120)`。`32*5*5`是一个“魔术数字”。如果你改变了`conv2`的输出通道，或者`pool2`的参数，这个数字就错了，模型会崩溃。
            
        - **重构**：一个更高级、更健壮的架构师写法是让模型**自动计算**这个数字。
            
    3. **健壮性 (Device Handling)**：
        
        - **问题**：代码默认在CPU上运行。任何严肃的深度学习都在**GPU (CUDA)**上运行。
            
        - **重构**：我们应该在代码开头检测是否有可用的GPU，并将`model`和`data`都发送到正确的`device`上。
            

#### 重构代码示例 (更健壮的版本)

**1. `model.py` (消除魔术数字)**

我们使用`nn.Flatten`来自动处理“压平”操作，并把卷积部分和分类部分分开。

Python

```
import torch.nn as nn
import torch.nn.functional as F

class LeNet(nn.Module):
    def __init__(self):
        super(LeNet, self).__init__()
        # 特征提取器
        self.feature_extractor = nn.Sequential(
            nn.Conv2d(3, 16, 5),
            nn.ReLU(),
            nn.MaxPool2d(2, 2),
            nn.Conv2d(16, 32, 5),
            nn.ReLU(),
            nn.MaxPool2d(2, 2)
        )
        
        # 分类器
        self.classifier = nn.Sequential(
            nn.Linear(32*5*5, 120),  # 我们还是要知道这个数字
            nn.ReLU(),
            nn.Linear(120, 84),
            nn.ReLU(),
            nn.Linear(84, 10)
        )
        # ---> 一个更高级的、完全动态的写法 <---
        # 你可以先用一个假的32x32输入“试运行”一次feature_extractor
        # 来自动获取压平后的大小，但这比较tricky。
        # 对于LeNet，知道 32*5*5 也可以。
        # 或者，在forward中使用nn.Flatten()

    def forward(self, x):
        x = self.feature_extractor(x)
        
        # 使用nn.Flatten()是更现代的写法，可以替代 x.view()
        # 它可以直接写在__init__的nn.Sequential中
        x = x.view(-1, 32*5*5) # 保持原样，但理解其来源
        
        x = self.classifier(x)
        return x
```

**2. `train.py` (添加GPU支持和正确的验证循环)**

Python

```
import torch
import torchvision
import torch.nn as nn
from model import LeNet
import torch.optim as optim
import torchvision.transforms as transforms
# (numpy 和 matplotlib 在此脚本中未被激活使用, 故删除)

# --- 1. 改进：设备处理 ---
device = torch.device("cuda:0" if torch.cuda.is_available() else "cpu")
print(f"Using device: {device}")

# --- 2. 改进：独立的验证函数 ---
def validate(model, val_loader, device):
    model.eval()  # 切换到评估模式
    correct = 0
    total = 0
    with torch.no_grad(): # 在此函数中统一管理 no_grad
        for data in val_loader:
            images, labels = data
            # 将数据发送到GPU
            images, labels = images.to(device), labels.to(device)
            
            outputs = model(images)
            _, predicted = torch.max(outputs.data, 1)
            total += labels.size(0)
            correct += (predicted == labels).sum().item()
    
    accuracy = 100 * correct / total
    return accuracy

def main():
    transform = transforms.Compose(
        [transforms.ToTensor(),
         transforms.Normalize((0.5, 0.5, 0.5), (0.5, 0.5, 0.5))])

    train_set = torchvision.datasets.CIFAR10(root='./data', train=True,
                                             download=True, transform=transform) # 建议改为True
    train_loader = torch.utils.data.DataLoader(train_set, batch_size=36,
                                               shuffle=True, num_workers=2) # num_workers可以设为2

    val_set = torchvision.datasets.CIFAR10(root='./data', train=False,
                                           download=True, transform=transform)
    # --- 3. 改进：使用完整的val_loader ---
    val_loader = torch.utils.data.DataLoader(val_set, batch_size=100, # 验证时batch可以大一点
                                             shuffle=False, num_workers=2)
    
    net = LeNet()
    net.to(device)  # <-- 关键：将模型发送到GPU

    loss_function = nn.CrossEntropyLoss()
    optimizer = optim.Adam(net.parameters(), lr=0.001)

    for epoch in range(5):
        net.train() # 确保在训练开始时切换到训练模式
        running_loss = 0.0
        for step, data in enumerate(train_loader, start=0):
            inputs, labels = data
            # --- 4. 改进：将数据发送到GPU ---
            inputs, labels = inputs.to(device), labels.to(device)

            optimizer.zero_grad()
            outputs = net(inputs)
            loss = loss_function(outputs, labels)
            loss.backward()
            optimizer.step()

            running_loss += loss.item()
            if step % 500 == 499:
                # --- 5. 改进：调用真正的验证函数 ---
                # 注意：这会比原来的“快捷方式”慢
                accuracy = validate(net, val_loader, device) 
                
                print(f'[{epoch + 1}, {step + 1:5d}] train_loss: {running_loss / 500:.3f}  test_accuracy: {accuracy:.3f} %')
                running_loss = 0.0
                
                # 切换回训练模式
                net.train() 

    print('Finished Training')

    save_path = './Lenet.pth'
    torch.save(net.state_dict(), save_path)


if __name__ == '__main__':
    main()
```

（`predict.py`也需要做类似的`device`改动）。

---

### 5. 总结与下一步学习 (Conclusion & Next Steps)

- **总结学到的核心**：
    
    1. **模块化工作流**：你掌握了`model`（定义）-> `train`（训练）-> `predict`（部署）这套专业的工作流，这比只写一个Jupyter Notebook文件要重要得多。
        
    2. **训练五部曲**：你彻底理解了`zero_grad()` -> `forward()` -> `loss()` -> `backward()` -> `step()` 这个PyTorch训练的**“心脏”**。
        
- **给你的练习 (巩固所学)**：
    
    1. **小改动（换数据）**：
        
        - 将数据集从`torchvision.datasets.CIFAR10`换成`torchvision.datasets.FashionMNIST`。
            
        - **你需要修改什么？**
            
            - `model.py`中的`nn.Conv2d(3, 16, 5)`要改回`nn.Conv2d(1, 16, 5)`（因为FashionMNIST是灰度图，1通道）。
                
            - `train.py`和`predict.py`中的`Normalize`参数要改成 `(0.5,)` 和 `(0.5,)`（单通道）。
                
            - `predict.py`中的`classes`元组要换成FashionMNIST的10个类别（T-shirt, Trouser, Pullover...）。
                
    2. **大改动（调超参）**：
        
        - 在`train.py`的`main`函数顶部，添加`import argparse`库。
            
        - 尝试让你自己能从**命令行**传入`--learning_rate`, `--batch_size` 和 `--epochs` 这三个参数，而不是把它们“写死”在代码里。
            
        
        Python
        
        ```
        # 示例：
        # import argparse
        # parser = argparse.ArgumentParser()
        # parser.add_argument('--learning_rate', type=float, default=0.001)
        # args = parser.parse_args()
        # ...
        # optimizer = optim.Adam(net.parameters(), lr=args.learning_rate)
        ```
        
