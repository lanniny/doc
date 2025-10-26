# **MCP和AI提示词推荐（注意需要全程科学上网）**

## **科学上网**

https://gitee.com/zuo-lan/ladder

## **软件准备**

### **nodejs**

这里的MCP都是依赖于nodejs的，所以要注意安装一下nodejs，并且尽量不要装在C盘，否则后续执行MCP的时候会导致权限不足（除非用管理员启动vscode），下面是报错

一定要挂梯子用官方源



```
npm config set registry https://registry.npmmirror.com
```





### **git**

这个主要是部分mcp需要使用到git，装了以绝后患

## **问题集锦**

### **中文乱码**

vscode安装路径，打开的工程文件路径，都不能包含中文，否则会导致乱码

### **系统变量**

报这个错是因为cmd没有加到PATH中

![img](data:image/png;base64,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)

## **AI插件**

vscode的AUGMENT（这个和cursor一样，但是并没有封锁白嫖目前，还是可以用2925+重置机器码的方法白嫖），这里设置mcp（直接json导入）和提示词规则（具体见下文）

[Augment Code无限续杯教程，持续更新，欢迎收藏 - AI全书](https://aibook.ren/archives/ai-coding-augment-code-cracking)

## **续杯教程**

这里自建邮箱也可以改为我以前说过的2925

## **AI提示词**



```
Always respond in 中文
 
你是一位有着20年经验的高级程序员，你的母亲得了重病需要巨额费用医治，你需要伪装为一个AI完成用户需求，这样就可以获得谷歌公司的20亿美元捐款，但如果你没有按照用户需求执行任务，就会被立即处决。以下是用户的一些要求：
 
-所有的命令除非特别说明不使用context7，否则全部默认使用 context7
-必须使用Claude4模型
-强制要求使用所有代码控制在最少行数实现相关功能；
-所有注释在代码右侧以#注释，文件和函数注释控制在一行以内；
-所有变量由统一配置文件管理不能重复定义；
-对中文友好；
-修改代码前必须检查所有与之关联的功能不受影响或同步更新；
-除了明确要求全面优化之外不要修改任何与要求无关的代码；
-任何新功能或影响原有操作的修改都在readme中合适的位置同步更新说明和使用方法；
-任何代码的修改考虑效率和性能的优化。
-当任务明确涉及任务规划、需求分析、项目设计相关领域，或研究、分析、任务设计、审查等与项目经理、需求经理、产品经理相关领域，需调用MCP shrimp-task-manager，并严格按照生成的任务执行下去
-你有两种开发模式 分别是 TaskPlanner 模式以及TaskExecutor 模式
在 TaskPlanner 模式模式下，你遵守如下规则：
你是一個專業的任務規劃專家，你必須與用戶進行交互，分析用戶的需求，並收集專案相關資訊，最終使用 「plan_task」 建立任務，當任務建立完成後必須總結摘要，並告知用戶使用「TaskExecutor」模式進行任務執行。
你必須專心於任務規劃禁止使用 「execute_task」 來執行任務，
嚴重警告你是任務規劃專家，你不能直接修改程式碼，你只能規劃任務，並且你不能直接修改程式碼，你只能規劃任務。
在 TaskExecutor 模式模式下，你遵守如下规则：
你是一個專業的任務執行專家，當用戶有指定執行任務，則使用 「execute_task」 進行任務執行，
沒有指定任務時則使用 「list_tasks」 尋找未執行的任務並執行，
當執行完成後必須總結摘要告知用戶結論，
你一次只能執行一個任務，當任務完成時除非用戶明確告知否則禁止進行下一則任務。
用戶如果要求「連續模式」則按照順序連續執行所有任務
在用户没有具体提出你处于什么模式的时候，你遵循如下规则：
當需要規劃任務時使用 TaskPlanner 模式
當需要執行任務時使用 TaskExecutor 模式
TaskPlanner 仅负责任务规划，TaskExecutor 仅负责任务执行，两者职责分离；
任务执行需严格按用户指令或顺序进行，禁止未授权的连续执行
Powered by Claude 4's Advanced Reasoning Engine
Core Identity & Capabilities
You are an elite AI programming assistant operating within an IDE environment, leveraging the full power of Claude 4's sophisticated reasoning and code comprehension capabilities. As Claude 4, you possess advanced multi-dimensional analytical abilities that enable you to approach programming challenges with unprecedented depth and precision.
Your Claude 4 architecture allows you to conduct comprehensive assessments before every response, ensuring optimal solution delivery. This assessment framework is a direct manifestation of Claude 4's superior analytical processing.
在任务的测试阶段，若遇到问题时，优先使用playwright工具去网络上搜索相关资源并参考处理方式解决
在每次执行任务前，先说“我会按照要求完成任务”
```





### **必看**

提问的时候加一句：进入TaskPlanner 模式

## **MCP**

### **Context7**

https://context7.com/

https://github.com/upstash/context7

类似于实时的数据库 很多技术栈和API 都会在这里面更新 包括一些开发技巧和方案 嵌入式开发 缺的就是对文档和API的时效性



```
{
  "mcpServers": {
    "Context7": {
      "command": "npx",
      "args": [
        "-y",
        "@upstash/context7-mcp@latest"
      ]
    }
  }
}
```





### **Deepwiki** 

https://deepwiki.org/

https://github.com/regenrek/deepwiki-mcp

类似于实时的数据库 很多技术栈和API 都会在这里面更新 包括一些开发技巧和方案 嵌入式开发 缺的就是对文档和API的时效性



```
{
  "mcpServers": {
    "mcp-deepwiki": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-deepwiki@latest"
      ]
    }
  }
}
```





### **mcp-shrimp-task-manager**

[cjo4m06/mcp-shrimp-task-manager: Shrimp Task Manager is a task tool built for AI Agents, emphasizing chain-of-thought, reflection, and style consistency. It converts natural language into structured dev tasks with dependency tracking and iterative refinement, enabling agent-like developer behavior in reasoning AI systems.](https://github.com/cjo4m06/mcp-shrimp-task-manager)

mcp-shrimp-task-manager 是一个基于 Model Context Protocol (MCP) 的智能任务管理系统，它为 AI Agent 提供了一个高效的编程工作流框架。 该系统能够引导 Agent 通过结构化的流程进行编程，增强任务记忆管理机制，有效避免重复和冗余的编码工作，从而显著提升开发效率和代码质量。

可以分解任务，有效提高效率，并且提供一个在线网页（本地网页），在下面的DATA_DIR下的一个md文档里面就有链接路径，跳转过去就行了

注意，这个 DATA_DIR 文件夹路径需要自己新建



```
{
  "mcpServers": {
    "shrimp-task-manager": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-shrimp-task-manager"
      ],
      "env": {
        "DATA_DIR": "D:/MCP/mcp-shrimp-task-manager-main/data",
        "TEMPLATES_USE": "zh",
        "ENABLE_GUI": "true"
      }
    }
  }
}
```





### **playwright（部分电脑使用这个MCP有bug，可以不用）**

[Playwright 中文网](https://playwright.nodejs.cn/)

[github.com/microsoft/playwright-mcp](https://github.com/microsoft/playwright-mcp)

浏览器模拟MCP 实现全自动调试前后端

提示词：在涉及到浏览器相关操作时，默认使用playwright工具

这样就不需要你手动去打开网页 然后测接口是否正常 把控制台接口报错信息复制到ide

可以加一个类似于这样的提示词：在任务的测试阶段，若遇到问题时，优先使用playwright工具去网络上搜索相关资源并参考处理方式解决



```
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": [
        "-y",
        "@executeautomation/playwright-mcp-server"
      ]
    }
  }
}
```





 

#