## 安装miniconda

```python
conda env list
```

查看有多少环境

```python
conda list
```

查看这个python环境有多少第三方库

```python
conda create -n <环境> python(=<版本>)
```

新建立一个环境没有等号则为最新版本的python

```python
conda activate <环境>
```

变更环境

```python
python
```

进入交互模式

```
(micu) C:\Users\16643>python
Python 3.13.2 | packaged by Anaconda, Inc. | (main, Feb  6 2025, 18:49:14) [MSC v.1929 64 bit (AMD64)] on win32
Type "help", "copyright", "credits" or "license" for more information.
>>> import sys
>>> import cv2
>>> print(sys.version)
3.13.2 | packaged by Anaconda, Inc. | (main, Feb  6 2025, 18:49:14) [MSC v.1929 64 bit (AMD64)]
>>> print(cv2.__version__)
4.11.0
>>> exi
```

