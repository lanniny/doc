# USB拓展坞

[USB基础知识总结](https://blog.csdn.net/qq_41483419/article/details/128788133?ops_request_misc=%257B%2522request%255Fid%2522%253A%2522854e041aa806e9dab467709b434fd06f%2522%252C%2522scm%2522%253A%252220140713.130102334..%2522%257D&request_id=854e041aa806e9dab467709b434fd06f&biz_id=0&utm_medium=distribute.pc_search_result.none-task-blog-2~all~top_positive~default-1-128788133-null-null.142^v100^pc_search_result_base7&utm_term=USB&spm=1018.2226.3001.4187)

[【强化篇】28-USB拓展坞DRC和导出生产文件_哔哩哔哩_bilibili](https://www.bilibili.com/video/BV1At421h7Ui/?spm_id_from=333.1391.0.0&p=29)

## 基础概念

USB (Universal Serial Bus，通用串行总线)是1995年英特尔和微软等公司联合倡导发起的一种新的 PC 串行通信协议。

Hub集线器：连接在host与device之间的一种用于usb接口扩展的usb设备。

![image-20241222110937129](https://gitee.com/lanniny/image/raw/master/img/image-20241222110937129.png)

元件选型：**SL2.1**

  SL2.1A是一颗高集成度,高性能,低功耗的USB2.0集线器主控芯片；该芯片 采用STT技术,单电源供电方式，芯片供电电压为5v, 内部集成5V转3.3V,只需 在外部电源添加滤波电容；芯片自带复位电路，低功耗技术让他更加出众。

芯片可以使用外部晶体，也可以使用内置晶体。如果使用内置晶体，需要 将芯片的XI输入接地。   完美支持 USB2.0 高速 (480MHz),USB2.0 全速 (12MHz), 和低速模式 (1.5MHz)   集成 12M 晶体振荡器   集成 12MHz-to-480MHz PPL(Phase Lock Loop)   采用 Single Transaction Translator (STT) 技术 , 是 *TT 系列中最具成本和效率方案   支持自供电到总线供电的自动枚举切换。

<img src="https://gitee.com/lanniny/image/raw/master/img/image-20241222140924061.png" alt="image-20241222140924061" style="zoom:50%;" />

![image-20241222140938563](https://gitee.com/lanniny/image/raw/master/img/image-20241222140938563.png)



<img src="https://gitee.com/lanniny/image/raw/master/img/image-20241222141323651.png" style="zoom:50%;" />











