# C语言程序设计

## 编程机制

- 用C语言编写程序时，编写的内容被存储在文本文件中，该文件被称为源代码文件（*`source code file`*）。大部分C系统，包括之前提到的，都要求文件名以`.c`结尾（如，`wordcount.c`和`budget.c`）。在文件名中，点号（`.`）前面的部分称为基本名（*`basename`*），点号后面的部分称为扩展名（*`extension`*）。因此，`budget`是基本名，`c`是扩展名。基本名与扩展名的组合（`budget.c`）就是文件名。文件名应该满足特定计算机操作系统的特殊要求。例如，`MS-DOS`是`IBM PC`及其兼容机的操作系统，比较老旧，它要求基本名不能超过`8`个字符。因此，刚才提到的文件名`wordcount.c`就是无效的`DOS`文件名。有些`UNIX`系统限制整个文件名（包括扩展名）不超过`14`个字符，而有些`UNIX`系统则允许使用更长的文件名，最多`255`个字符。`Linux`、`Windows`和`Macintosh OS`都允许使用长文件名。
- C编程的基本策略是，用程序把源代码文件转换为可执行文件（其中包含可直接运行的机器语言代码）。

![image-20241224175748149](https://gitee.com/lanniny/image/raw/master/img/image-20241224175748149.png)

### UNIX系统

### GNU编译器集合和LLVM项目

### Linux系统

## C语言概述

### 程序调整

程序的输出是否在屏幕上一闪而过？某些窗口环境会在单独的窗口运行程序，然后在程序运行结束后自动关闭窗口。如果遇到这种情况，可以在程序中添加额外的代码，让窗口等待用户按下一个键后才关闭。一种方法是，在程序的**`return`语句前添加一行代码**：

```c
getchar();
```

这行代码会让程序等待击键，窗口会在用户按下一个键后才关闭。

<img src="https://gitee.com/lanniny/image/raw/master/img/image-20241224182232541.png" alt="image-20241224182232541" style="zoom:50%;" />

### printf()函数

```c
printf("I am a simple "); printf("computer.\n"); printf("My favorite number is %d because it is first.\n", num);
```

1. 当程序运行到这一行时，控制权被转给已命名的函数（该例中是`printf()`）。函数执行结束后，控制权被返回至主调函数（*`calling function`*），该例中是`main()`。
2. `\n`的意思是换行。`\n`组合（依次输入这两个字符）代表一个换行符（*`newline character`*）。
3. 换行符是一个**转义序列**（*`escape sequence`*）
4. 转义序列用于代表难以表示或无法输入的字符。如，`\t`代表Tab键，`\b`代表Backspace键（退格键）。每个转义序列都以反斜杠字符（`\`）开始。
5. `%d`相当于是一个占位符，其作用是指明输出`num`值的位置。
6. `%`提醒程序，要在该处打印一个变量
7. 
