# Uart, DMA, ADC 模块（嵌入式复盘）

 [SCH_CT117E_M4_V1.2.pdf](SCH_CT117E_M4_V1.2.pdf) 

## 系统初始化（system.c/h）

```c
#include "system.h"

/**
 * @brief 系统初始化函数
 * 
 * 该函数用于初始化系统的 GPIO 设置，包括对 GPIOC 和 GPIOD 的输出寄存器进行操作。
 * 具体操作包括：
 * 1. 清除 GPIOC 高 8 位的输出数据寄存器。
 * 2. 将 GPIOC 高 8 位的输出数据寄存器设为高电平。
 * 3. 置位 GPIOD 的第 2 位，然后复位 GPIOD 的第 2 位。
 */
void system_init(void)
{
    // 清除 GPIOC 高 8 位的输出数据寄存器，保留低 8 位
    GPIOC->ODR &= 0x00ff;

    // 将 GPIOC 高 8 位的输出数据寄存器设为高电平
    GPIOC->ODR |= ~(0x00 << 8);

    // 置位 GPIOD 的第 2 位
    GPIOD->BSRR |= 0x01 << 2;

    // 复位 GPIOD 的第 2 位
    GPIOD->BRR  |= 0x01 << 2;
}

```

```c
#ifndef __SYSTEM_H
#define __SYSTEM_H 

#include "bsp_system.h"
void system_init(void);
void systick_configure(uint32_t ns);
#endif



```

### 底层逻辑

<img src="../../../../Users/16643/AppData/Roaming/Typora/typora-user-images/image-20250119111852303.png" alt="image-20250119111852303" style="zoom:50%;" />

1. ```C
       // 清除 GPIOC 高 8 位的输出数据寄存器，保留低 8 位
       GPIOC->ODR &= 0x00ff;
   
       // 将 GPIOC 高 8 位的输出数据寄存器设为高电平
       GPIOC->ODR |= ~(0x00 << 8);
   ```

   `GPIOC->ODR`:`GPIOC->ODR` 是一个寄存器，用来访问 **GPIOC** 端口的 **输出数据寄存器**（ODR，Output Data Register）。在STM32微控制器中，每个GPIO端口**都有一个对应的寄存器**，用于控制该端口上引脚的**输出状态**。

   ### 详细解释：

   1. **GPIOC**：指代STM32中 **GPIOC** 端口，表示芯片的C组GPIO引脚（例如，PC0、PC1、PC2等）。STM32的每个GPIO端口（如GPIOA、GPIOB、GPIOC等）都有对应的寄存器。
   2. **ODR (Output Data Register)**：这是用于控制GPIO引脚输出电平的寄存器。它包含了一组位，每个位控制一个GPIO引脚的电平状态（高电平或低电平）。

   ### 工作原理：

   - **ODR寄存器** 中的每一位对应一个GPIO引脚。例如，`GPIOC->ODR` 的第0位控制 **PC0** 引脚，第1位控制 **PC1** 引脚，依此类推。
   - **1** 表示输出 **高电平**（通常是3.3V或者5V，取决于芯片的工作电压），
   - **0** 表示输出 **低电平**（通常是0V）。

   ### 例子：

   假设你有一个STM32芯片，想通过代码设置 **GPIOC** 的第0位（PC0）为高电平，你可以写如下代码：

   ```c
   GPIOC->ODR |= (1 << 0);  // 将 GPIOC 的第0位设置为高电平 (1)
   ```

   这行代码通过位运算将 **GPIOC->ODR** 寄存器的第0位置为1，使 **PC0** 引脚输出高电平。

   如果你想将 **PC1** 设置为低电平，可以这样写：

   ```c
   GPIOC->ODR &= ~(1 << 1);  // 将 GPIOC 的第1位设置为低电平 (0)
   ```

```C
 // 置位 GPIOD 的第 2 位
    GPIOD->BSRR |= 0x01 << 2;

    // 复位 GPIOD 的第 2 位
    GPIOD->BRR  |= 0x01 << 2;
```

`GPIOD->BSRR` 是 **STM32微控制器** 中的 **位设置/复位寄存器**（BSRR，Bit Set/Reset Register）。它用于对 **GPIOD端口** 上的引脚进行控制，具体操作是设置某个引脚为高电平（1）或者低电平（0）。

### 工作原理：

- **BSRR寄存器** 是一个 32 位的寄存器，它的低 16 位用于设置 GPIO 引脚的高电平（即置位），高 16 位用于复位 GPIO 引脚的低电平（即清零）。
  - **低16位**：当你将低 16 位中的某一位设置为 1 时，控制相应的引脚为 **高电平**（1）。
   - **高16位**：当你将高 16 位中的某一位设置为 1 时，控制相应的引脚为 **低电平**（0）。

### 具体操作：

- **置位（Set）**：通过将低16位的某一位设置为1来将对应的GPIO引脚设置为高电平。
- **复位（Reset）**：通过将高16位的某一位设置为1来将对应的GPIO引脚设置为低电平。

### 示例：
假设你想控制 **GPIOD** 端口的第2位引脚（即 **PD2**）：

1. **将PD2设置为高电平（1）**：
   ```c
   GPIOD->BSRR = (1 << 2);  // 设置 GPIOD 的第2位为高电平
   ```
   - 通过将 `BSRR` 寄存器的第2位（对应 **PD2**）设置为1，**PD2** 引脚就会输出高电平。

2. **将PD2设置为低电平（0）**：
   ```c
   GPIOD->BSRR = (1 << 18);  // 将 GPIOD 的第2位复位为低电平
   ```
   - 将高16位的第2位（即 `1 << 18`）设置为1，会将 **PD2** 引脚设置为低电平。

### 为什么使用BSRR？
相比直接操作 **ODR**（输出数据寄存器），`BSRR` 可以更高效地控制引脚的电平状态。因为它一次性就可以通过一个操作来分别设置某些引脚为高电平，而复位其他引脚为低电平，避免了修改单独的高低电平状态。

### 总结：
`GPIOD->BSRR` 是一个非常方便的寄存器，用来控制 **GPIOD端口** 上引脚的电平状态。通过设置其低16位为1，可以将引脚置为高电平，通过设置高16位为1，可以将引脚复位为低电平。

`GPIOD->BRR` 是 **STM32微控制器** 中的 **位复位寄存器**（BRR，Bit Reset Register）。它用于将指定的 GPIO 引脚设置为 **低电平**（0），或者将其 **复位**。

### **BRR 寄存器的功能**：

- **BRR** 寄存器只有 32 位，其中 **高 16 位** 和 **低 16 位** 的位分别对应着 **GPIOD** 端口的 16 个引脚。
  - **低 16 位**：通过设置高 16 位中的某一位为 1，可以将对应引脚复位为低电平（0）。
  - **高 16 位**：此位用于执行复位操作，通过设置该位可以清除（低电平）对应引脚的状态。

### **操作方式**：

- **复位某引脚为低电平**：`GPIOD->BRR` 用于通过设置高 16 位的某个引脚位置来将该引脚置为低电平。
  - 例如，`(1 << 2)` 表示将 **PD2** 设置为低电平。

### **具体例子**：
1. **将 PD2 设置为低电平**：
   ```c
   GPIOD->BRR = (1 << 2);  // 复位 GPIOD 的第 2 位引脚为低电平
   ```
   这行代码将 **PD2** 引脚设置为 **低电平**，因为 `(1 << 2)` 代表的是高16位中的第2位。

### 为什么使用 `BRR`：
- 使用 `BRR` 来将某个引脚置为低电平比直接修改 **`ODR`** 寄存器（输出数据寄存器）更高效。直接修改 `ODR` 可能需要先通过位操作将某个引脚的电平清除，而 `BRR` 只需一次操作即可高效地复位指定引脚。

### 总结：
`GPIOD->BRR` 是 STM32 微控制器中用于将 **GPIOD** 端口的某些引脚复位为低电平（0）的寄存器。通过设置高 16 位的相应位置为1，可以将对应的 GPIO 引脚设置为低电平。

## 调度器（scheduler.c/h）

```c
#include "scheduler.h"


// 全局变量，用于存储任务数量
uint8_t task_num;

typedef struct {
    void (*task_func)(void);
    uint32_t rate_ms;
    uint32_t last_run;
} task_t;

// 静态任务数组，每个任务包含任务函数、执行周期（毫秒）和上次运行时间（毫秒）
static task_t scheduler_task[] =
{
    {led_proc, 1, 0},  // 定义一个任务，任务函数为 Led_Proc，执行周期为 10 毫秒，初始上次运行时间为 0
    {key_proc, 10, 0},  // 定义一个任务，任务函数为 Key_Proc，执行周期为 10 毫秒，初始上次运行时间为 0
    {lcd_proc, 100, 0},  // 定义一个任务，任务函数为 Lcd_Proc，执行周期为 100 毫秒，初始上次运行时间为 0
    {uart_proc, 10, 0}, // 定义一个任务，任务函数为 Uart_Proc，执行周期为 10 毫秒，初始上次运行时间为 0
    {adc_proc,20,0},//定义一个任务，任务函数为 Adc_Proc，执行周期为 20 毫秒，初始上次运行时间为 0
    {rtc_proc,10,0},//定义一个任务，任务函数为 Rtc_Proc，执行周期为 500 毫秒，初始上次运行时间为 0
    {ic_proc,50,0}//定义一个任务，任务函数为 Ic_Proc，执行周期为 100 毫秒，初始上次运行时间为 0
};

/**
 * @brief 调度器初始化函数
 * 计算任务数组的元素个数，并将结果存储在 task_num 中
 */
void scheduler_init(void)
{
    // 计算任务数组的元素个数，并将结果存储在 task_num 中
    task_num = sizeof(scheduler_task) / sizeof(task_t);
}

/**
 * @brief 调度器运行函数
 * 遍历任务数组，检查是否有任务需要执行。如果当前时间已经超过任务的执行周期，则执行该任务并更新上次运行时间
 */
void scheduler_run(void)
{
    // 遍历任务数组中的所有任务
    for (uint8_t i = 0; i < task_num; i++)
    {
        // 获取当前的系统时间（毫秒）
        uint32_t now_time = HAL_GetTick();

        // 检查当前时间是否达到任务的执行时间
        if (now_time >= scheduler_task[i].rate_ms + scheduler_task[i].last_run)
        {
            // 更新任务的上次运行时间为当前时间
            scheduler_task[i].last_run = now_time;

            // 执行任务函数
            scheduler_task[i].task_func();
        }
    }
}



```

```c
#ifndef SCHEDULER_H
#define SCHEDULER_H

#include "bsp_system.h"

void scheduler_init(void);
void scheduler_run(void);

#endif

```

这段代码实现了一个简单的 **调度器**（Scheduler），用于周期性地执行多个任务。以下是对代码的详细分析：

### 1. **全局变量**：

```c
uint8_t task_num;
```
- `task_num` 用来存储任务的数量，在 `scheduler_init()` 中进行初始化。

### 2. **任务结构体**：
```c
typedef struct {
    void (*task_func)(void);   // 任务函数的指针
    uint32_t rate_ms;          // 执行周期（毫秒）
    uint32_t last_run;         // 上次运行时间（毫秒）
} task_t;
```
- `task_t` 结构体用来描述一个任务，包含：
  - `task_func`: 任务函数指针，用来存储执行任务的函数。
  - `rate_ms`: 任务的执行周期，单位是毫秒。
  - `last_run`: 记录上次任务执行的时间，单位是毫秒。

### 3. **任务数组**：
```c
static task_t scheduler_task[] = {
    {led_proc, 1, 0},
    {key_proc, 10, 0},
    {lcd_proc, 100, 0},
    {uart_proc, 10, 0},
    {adc_proc, 20, 0},
    {rtc_proc, 10, 0},
    {ic_proc, 50, 0}
};
```
- `scheduler_task` 数组是一个静态任务数组，每个元素包含一个任务结构体。每个任务有对应的函数、执行周期以及上次运行时间（初始为0）。
  - `led_proc`: 1 毫秒执行一次。
  - `key_proc`: 10 毫秒执行一次。
  - `lcd_proc`: 100 毫秒执行一次。
  - `uart_proc`: 10 毫秒执行一次。
  - `adc_proc`: 20 毫秒执行一次。
  - `rtc_proc`: 10 毫秒执行一次。
  - `ic_proc`: 50 毫秒执行一次。

### 4. **调度器初始化函数**：
```c
void scheduler_init(void)
{
    task_num = sizeof(scheduler_task) / sizeof(task_t);
}
```
- `scheduler_init()` 函数用于初始化调度器，它计算任务数组的大小并存储在 `task_num` 中。`task_num` 表示任务的数量。
- `sizeof(scheduler_task) / sizeof(task_t)` 计算数组中的任务数量。

### 5. **调度器运行函数**：
```c
void scheduler_run(void)
{
    for (uint8_t i = 0; i < task_num; i++)
    {
        uint32_t now_time = HAL_GetTick(); // 获取当前系统时间（毫秒）
        
        // 检查任务是否需要执行
        if (now_time >= scheduler_task[i].rate_ms + scheduler_task[i].last_run)
        {
            // 更新任务的上次运行时间
            scheduler_task[i].last_run = now_time;

            // 执行任务函数
            scheduler_task[i].task_func();
        }
    }
}
```
- `scheduler_run()` 是调度器的核心函数。它遍历所有任务，并根据每个任务的周期和上次执行时间来决定是否执行任务。
  - `HAL_GetTick()` 获取当前的系统时间（以毫秒为单位）。
  - 如果当前时间 `now_time` 大于等于任务的执行周期加上上次执行时间，说明该任务需要执行。
  - 更新 `last_run` 为当前时间，并执行该任务的函数 `task_func()`。

### 6. **调度器的工作流程**：
- 在 `scheduler_init()` 中初始化任务数量。
- 在 `scheduler_run()` 中：
  1. 获取当前系统时间（`HAL_GetTick()`）。
  2. 遍历任务数组，对每个任务判断是否已经达到执行周期。
  3. 如果满足执行条件，执行任务并更新上次运行时间。

### **总结**：
- **任务管理**：通过 `task_t` 结构体管理任务信息，包括任务函数、周期和上次运行时间。
- **调度机制**：在 `scheduler_run()` 中，任务的执行基于系统时间（通过 `HAL_GetTick()` 获取），判断任务是否已经过了它的执行周期。
- **周期性执行**：每个任务根据其指定的周期进行执行，这种方式适用于定时任务调度。

此调度器设计适合嵌入式系统中周期性任务的执行，可以在不需要实时操作系统（RTOS）的情况下，通过轮询和时间管理实现任务调度。

在这行代码中：

```c
void (*task_func)(void);   // 任务函数的指针
```

`task_func` 是一个 **函数指针**，它用于指向一个返回类型为 `void`、没有参数的函数。

### 详细解释：
- **`void (*task_func)(void)`**：
  - **`task_func`**：这是一个指向函数的指针变量。
  - **`void`**：指针所指向的函数的返回类型是 `void`，即该函数没有返回值。
  - **`(void)`**：指针所指向的函数不接受任何参数，函数的参数为空。

### 为什么这样写：
- 在嵌入式系统中，常常需要根据任务数组中的信息动态地执行不同的任务。为了实现这一点，`task_func` 作为一个 **函数指针**，可以指向不同的任务函数，从而根据调度的需要执行不同的操作。
  
### 举个例子：
假设有不同的任务函数，如 `led_proc()`、`key_proc()` 等，每个函数的功能不同。你可以将它们的地址存储在 `task_func` 中，然后通过该指针调用相应的函数。这样，你就可以根据需要调用不同的任务函数，而不需要写重复的代码。

#### 示例：
```c
// 任务函数
void led_proc(void) {
    // 控制LED的逻辑
}

void key_proc(void) {
    // 处理按键的逻辑
}

// 任务结构体
typedef struct {
    void (*task_func)(void);  // 任务函数的指针
    uint32_t rate_ms;         // 执行周期
    uint32_t last_run;        // 上次运行时间
} task_t;

// 初始化任务数组
task_t scheduler_task[] = {
    {led_proc, 1, 0},  // 任务1：led_proc函数，执行周期为1ms
    {key_proc, 10, 0}, // 任务2：key_proc函数，执行周期为10ms
};

// 执行任务
void scheduler_run(void) {
    for (uint8_t i = 0; i < sizeof(scheduler_task)/sizeof(task_t); i++) {
        // 执行当前任务
        scheduler_task[i].task_func();  // 调用 task_func 指向的函数
    }
}
```

### 分析：
- **`led_proc`** 和 **`key_proc`** 是两个不同的函数，它们有不同的功能。
- 在 `scheduler_task` 数组中，`task_func` 存储了每个任务的函数指针（即 `led_proc` 或 `key_proc`）。
- 当调度器运行时，通过 `scheduler_task[i].task_func()`，可以动态调用 `task_func` 所指向的函数。例如，当 `task_func` 指向 `led_proc` 时，执行的是 LED 控制函数；当它指向 `key_proc` 时，执行的是按键处理函数。

### 总结：
通过使用 **函数指针**，我们可以在程序运行时动态地选择执行不同的任务。这使得程序具有更好的灵活性和可扩展性，特别适合嵌入式系统中需要周期性或条件执行的任务调度。

## LED模块

![image-20250122011855806](https://gitee.com/lanniny/image/raw/master/img/image-20250122011855806.png)

### 1. **GPIO Mode（GPIO 模式）**

**GPIO引脚的模式配置决定了引脚的功能和行为。STM32微控制器提供了四种主要的GPIO模式：**

#### - **Input（输入模式）**

   - **功能**：将引脚配置为输入模式，允许读取外部设备或信号的状态。此模式通常用于接收来自开关、传感器、按键等的信号。
   - **典型应用**：读取按键的按压状态，读取传感器的输出信号。

#### - **Output（输出模式）**
   - **功能**：将引脚配置为输出模式，允许向外部设备发送信号。此模式通常用于控制LED、驱动继电器、发送信号等。
   - **典型应用**：控制LED开关、控制继电器的开关，或向其他设备发送信号。

#### - **Analog（模拟模式）**
   - **功能**：将引脚配置为模拟模式，允许输入或输出模拟信号。在此模式下，GPIO引脚不用于数字信号的读取或输出，而是与模拟电路交互（例如ADC输入、DAC输出）。
   - **典型应用**：模拟信号采集、模拟电压输出等。

#### - **Alternate Function（备用功能模式）**

   - **功能**：将引脚配置为某个外设的备用功能。这些外设功能包括 UART、SPI、I2C、PWM输出、外部中断输入等。在此模式下，引脚不再用于普通的GPIO操作，而是与特定的外设进行通信。
   - **典型应用**：
     - **UART**：串口通信。
     - **SPI**：高速数据传输。
     - **I2C**：用于多设备之间的通信。
     - **PWM**：控制电机或亮度调节等。

### 2. **Output Type（输出类型）**

**STM32的GPIO引脚可以配置为不同的输出类型，通常为以下两种：**

#### - **Push-Pull（推挽模式）**

   - **功能**：引脚能够驱动 **高电平（VCC）** 和 **低电平（GND）**，能够提供较强的驱动能力，适用于多数数字输出应用。推挽模式能够提供较强的输出电流。
   - **典型应用**：用于普通的数字输出，如控制LED灯，数字信号输出等。

#### - **Open-Drain（开漏模式）**
   - **功能**：引脚只能拉低电平（输出低电平），当需要输出高电平时，引脚保持 **高阻抗**（不驱动电平）。通常用于与外部上拉电阻一起工作，确保输出高电平。开漏模式常用于多设备共享总线的应用，如 I2C 总线。
   - **典型应用**：
     - **I2C总线**：多个设备通过单线共享总线，使用外部上拉电阻来确保总线的高电平。
     - **外部中断输入**：共享中断线时，使用开漏模式。

### 3. **Output Speed（输出速度）**

**输出速度决定了引脚的驱动能力，影响信号传输的频率。STM32提供以下几种输出速度选择：**

#### - **Low Speed（低速）**
   - **功能**：适用于低频率信号。设置为低速时，输出信号的传输速度较慢，适用于信号变化频率不高的应用。
   - **典型应用**：一般数字输出、低频信号的驱动。

#### - **Medium Speed（中速）**
   - **功能**：适用于中等频率的信号。此模式能够提供更高的输出驱动能力，适用于需要中等频率信号的应用。
   - **典型应用**：控制普通外设、一定频率的PWM输出等。

#### - **High Speed（高速）**
   - **功能**：适用于高速信号。高速模式提供更高的输出驱动能力，能够实现更快速的数据传输。
   - **典型应用**：高速数据传输、精确的PWM控制等。

#### - **Very High Speed（超高速）**
   - **功能**：用于非常高频率的信号，适用于需要极高数据传输速率的应用。某些STM32型号可能没有这个选项。
   - **典型应用**：高速总线通信、高速数据采集等。

### 4. **Pull-up/Pull-down（上拉/下拉电阻）**

**STM32的GPIO引脚通常有内部的上拉或下拉电阻，以帮助稳定输入信号。可以配置是否启用内部电阻，并选择上拉还是下拉。**

#### - **No Pull-up/Pull-down（无上下拉电阻）**
   - **功能**：引脚不连接任何内部上下拉电阻。适用于外部电路提供上拉或下拉电阻的情况。
   - **典型应用**：输入引脚有外部上下拉电阻时，或用于浮空信号的情况。

#### - **Pull-up（上拉电阻）**
   - **功能**：将内部电阻连接到 **VCC**，当引脚未被驱动时，电平被拉高到逻辑 **高电平**（1）。此模式适用于需要默认输入为高电平的情况。
   - **典型应用**：按钮输入，默认无按压时为高电平。

#### - **Pull-down（下拉电阻）**
   - **功能**：将内部电阻连接到 **GND**，当引脚未被驱动时，电平被拉低到逻辑 **低电平**（0）。此模式适用于需要默认输入为低电平的情况。
   - **典型应用**：按钮输入，默认无按压时为低电平。

### 总结：

- **GPIO模式** 决定了引脚的基本功能，包括输入、输出、模拟功能和备用功能（如I2C、SPI等）。
- **输出类型** 决定了引脚驱动能力的类型，包括推挽模式和开漏模式。
- **输出速度** 决定了引脚信号传输的速率，适应不同频率的应用需求。
- **上下拉电阻** 用于稳定输入信号，确保在无输入信号时能够有确定的电平状态。

这些GPIO配置选项让STM32的引脚能够适应各种不同的应用需求，从简单的按钮输入到复杂的总线通信，具有极大的灵活性。

[上拉电阻的通俗解释，你真正知道吗？_哔哩哔哩_bilibili](https://www.bilibili.com/video/BV1W34y1579U/?share_source=copy_web&vd_source=6b05aba58b363b9a543633dd8d43ce1d)

```c
#include "led_app.h"

uint8_t ucLed[8]={1,0,1,0,1,0,1,0};  // LED 状态数组

/**
 * @brief 显示或关闭Led
 *
 *
 * @param ucLed Led数据储存数组
 */
void led_disp(uint8_t *ucLed)
{
    // 用于记录当前 LED 状态的临时变量
    uint8_t temp = 0x00;
    // 记录之前 LED 状态的变量，用于判断是否需要更新显示
    static uint8_t temp_old = 0xff;

    for (int i = 0; i < 8; i++)
        // 将当前元素左移相应的位数，并累加到temp中
        temp |= (ucLed[i] << (7 - i));

    // 仅当当前状态与之前状态不同的时候，才更新显示
    if (temp != temp_old)
    {
        // 将 GPIOC 低字节清零，高字节更新为新的 temp 值
        GPIOC->ODR &= 0x00ff;       // 清除 GPIOC 高字节
        GPIOC->ODR |= ~(temp << 8); // 设置 GPIOC 高字节为 temp 的相反值
        GPIOD->BSRR |= 0x01 << 2;   // 设置 GPIOD 第2位
        GPIOD->BRR |= 0x01 << 2;    // 重置 GPIOD 第2位
        temp_old = temp;            // 更新记录的旧状态
    }
}

/**
 * @brief LED 显示处理函数
 *
 * 每次调用该函数时，LED 灯根据 ucLed 数组中的值来决定是开启还是关闭
 */
void led_proc(void)
{
    // 显示当前 Led_Pos 位置的 LED 灯状态
    led_disp(ucLed);
}

```

### 代码解析

这段代码主要涉及到 **LED 显示控制**，通过控制GPIO引脚的输出，将 **LED 状态** 显示在 **LED 灯上**。代码包括了以下几个部分：

1. **LED状态数组** (`ucLed`)
2. **`led_disp` 函数**：用来更新LED状态并显示
3. **`led_proc` 函数**：用于周期性调用LED显示处理函数

### 1. **`#include "led_app.h"`**
   - **功能**：该行代码引入了 `led_app.h` 头文件。这个头文件通常包含了与LED控制相关的声明和函数原型。通过包含这个头文件，其他文件可以访问LED控制相关的功能。

### 2. **`uint8_t ucLed[8] = {1, 0, 1, 0, 1, 0, 1, 0};`**

   - **功能**：定义了一个长度为8的数组 `ucLed`，每个元素表示一个LED的状态。数组的值可以是0（关闭LED）或1（点亮LED）。
   - **示例值**：`ucLed = {1, 0, 1, 0, 1, 0, 1, 0}` 表示第1、3、5、7个LED亮起，第2、4、6、8个LED熄灭。

### 3. **`led_disp` 函数**：
```c
void led_disp(uint8_t *ucLed)
```
   - **功能**：此函数用于控制LED的显示。它通过接收一个指向 `ucLed` 数组的指针来设置LED的状态（开或关）。
   - **参数**：
     - `ucLed`：指向 `uint8_t` 数组的指针，表示LED的状态。每个数组元素控制一个LED的状态。
   - **过程**：
     - **临时变量 `temp`**：用于存储LED的状态。最终，`temp` 会被用来设置 `GPIOC` 的高字节。
     - **`temp_old`**：静态变量，用于保存上一次的LED状态。仅当当前状态与上一次的状态不同，才更新LED显示，避免不必要的硬件操作。
   
   - **代码解析**：
     ```c
     uint8_t temp = 0x00;  // 用于保存LED状态的临时变量
     static uint8_t temp_old = 0xff;  // 用于保存之前的LED状态
     
     // 遍历 ucLed 数组，将每个 LED 的状态通过左移操作汇总到 temp 中
     for (int i = 0; i < 8; i++)
         temp |= (ucLed[i] << (7 - i));  // 每个 ucLed[i] 根据其索引左移相应的位数，累加到 temp
     
     // 如果当前状态与之前的状态不同，才更新LED显示
     if (temp != temp_old)
     {
         // 更新 GPIOC 的状态：清除低字节，然后将高字节设置为 temp 的反码
         GPIOC->ODR &= 0x00ff;       // 清除 GPIOC 的低字节
         GPIOC->ODR |= ~(temp << 8); // 将 GPIOC 的高字节设置为 temp 的反码
     
         // 控制 GPIOD 第2位：设置并重置
         GPIOD->BSRR |= 0x01 << 2;   // 设置 GPIOD 第2位为高电平
         GPIOD->BRR |= 0x01 << 2;    // 将 GPIOD 第2位复位为低电平
     
         // 更新旧状态变量 temp_old
         temp_old = temp;  // 更新记录的LED状态
     }
     ```
   - **主要操作**：
     - 通过位运算，遍历 `ucLed` 数组中的每个元素，将其左移并累加到 `temp` 变量中，构建一个8位的二进制值来表示8个LED的状态。
     - 比较 `temp` 和 `temp_old`，只有当状态改变时才执行更新操作，减少硬件更新的频率。
     - 使用 `GPIOC->ODR` 控制GPIOC的输出数据寄存器，将 `temp` 的状态值写入 GPIOC 高字节。这里使用了取反（`~`）来确保设置的字节是反向的。
     - 控制 GPIOD 第2位引脚的电平，通过 `BSRR` 设置为高电平，然后通过 `BRR` 将其复位为低电平，可能用于触发某个外部事件或指示灯状态更新。

### 4. **`led_proc` 函数**：
```c
void led_proc(void)
```
   - **功能**：周期性调用 `led_disp` 函数来更新LED显示。每次调用时，`led_proc` 会根据 `ucLed` 数组中的值来决定各个LED的显示状态（开或关）。

   - **过程**：
     - 调用 `led_disp(ucLed)`，传入 `ucLed` 数组，更新LED的显示状态。

### 总结：

1. **`ucLed`** 数组存储了8个LED的状态，1代表LED开启，0代表LED关闭。
2. **`led_disp` 函数** 通过将数组 `ucLed` 中的状态转换为一个8位的二进制数，控制 GPIOC 和 GPIOD 的输出，更新LED的显示。
3. **`led_proc` 函数** 是调度函数，定期调用 `led_disp`，以确保LED显示的状态根据 `ucLed` 数组的内容进行更新。
4. **硬件控制**：通过对GPIO寄存器（`GPIOC->ODR`、`GPIOD->BSRR`、`GPIOD->BRR`）的操作，驱动LED的显示和更新。

整体上，该代码的目的是控制8个LED的状态变化，通过周期性地检查和更新GPIO引脚的状态来实现LED的显示效果。

## Key模块

![image-20250122162921355](https://gitee.com/lanniny/image/raw/master/img/image-20250122162921355.png)

在GPIO引脚的配置中，**上拉（Pull-up）、下拉（Pull-down）**和**浮空（Floating）**是三种常见的电阻配置，主要用于输入模式的引脚，确保引脚在没有外部信号时有一个确定的电平状态。下面是对这三种配置的详细解释：

### 1. **浮空（Floating）**
   - **定义**：浮空状态意味着该引脚没有连接任何内部上下拉电阻，处于悬空状态。没有外部信号源或电路提供明确的高电平或低电平。通常，浮空引脚的电平状态是不确定的，可能会受到噪声的干扰，导致不可预测的行为。
   - **特点**：
     - 浮空引脚的电平是 **不稳定** 的，容易受到环境噪声或电磁干扰的影响。
     - 在没有外部连接的情况下，输入引脚的电平可能会在 **高电平** 或 **低电平** 之间漂浮，导致误触发。
   - **应用**：
     - 浮空模式通常用于 **不需要特定电平的输入引脚**，例如，外部中断引脚或一些需要外部信号驱动的引脚。如果引脚是从外部设备（如传感器、按钮等）接收信号，则它通常会连接外部的 **上拉** 或 **下拉电阻** 来稳定信号。

### 2. **上拉（Pull-up）**
   - **定义**：上拉模式使用 **内置电阻** 将引脚拉到 **高电平**（通常是VCC）。当引脚没有连接外部驱动信号时，内置的上拉电阻将确保引脚稳定在 **高电平**。这意味着，当引脚没有外部输入时，它将被 **拉高**，避免了浮空状态。
   - **特点**：
     - 上拉电阻使引脚在没有外部信号时保持 **高电平**（1）。
     - 当外部信号连接并驱动引脚时，外部信号可以将引脚拉低。
     - 适用于 **按钮输入**，其中按钮未按下时，通过上拉电阻将引脚保持为高电平，按下按钮时，按钮将引脚拉低到低电平。
   - **应用**：
     - **按键输入**：按键没有按下时，通过上拉电阻使引脚为高电平，按下时引脚被拉低到低电平。
     - **数字输入**：用于没有外部信号输入时保持引脚高电平，避免干扰。

   - **STM32中，上拉电阻的配置方法**：
     - 可以通过配置寄存器选择是否启用内置上拉电阻。例如，使用STM32的 `GPIO_PuPd_UP` 配置，开启上拉电阻。

### 3. **下拉（Pull-down）**
   - **定义**：下拉模式使用 **内置电阻** 将引脚拉到 **低电平**（GND）。当引脚没有外部信号连接时，内置下拉电阻确保引脚稳定在 **低电平**。这意味着，当引脚没有外部输入信号时，它将被 **拉低**，避免了浮空状态。
   - **特点**：
     - 下拉电阻使引脚在没有外部信号时保持 **低电平**（0）。
     - 当外部信号连接并驱动引脚时，外部信号可以将引脚拉高。
     - 适用于 **按钮输入**，其中按钮未按下时，通过下拉电阻将引脚保持为低电平，按下按钮时，按钮将引脚拉高。
   - **应用**：
     - **按键输入**：按键没有按下时，通过下拉电阻使引脚为低电平，按下时引脚被拉高到高电平。
     - **数字输入**：用于没有外部信号输入时保持引脚低电平，避免干扰。

   - **STM32中，下拉电阻的配置方法**：
     - 可以通过配置寄存器选择是否启用内置下拉电阻。例如，使用STM32的 `GPIO_PuPd_DOWN` 配置，开启下拉电阻。

### 4. **为什么使用上拉、下拉电阻？**

- **稳定输入信号**：当GPIO引脚配置为输入时，如果没有设置上拉或下拉电阻，输入引脚会处于 **浮空状态**，这会导致输入信号的不确定性，可能受到噪声干扰而产生错误触发。通过上拉或下拉电阻，可以确保引脚在没有外部驱动时处于稳定的电平状态（高电平或低电平）。
  
- **降低干扰**：上拉和下拉电阻可以有效地降低由于电磁干扰（EMI）或环境噪声引起的 **浮空状态干扰**。

- **应用场景**：
  - **上拉**：按钮的默认状态为未按下（高电平），当按钮按下时，才将引脚拉低。
  - **下拉**：按钮的默认状态为未按下（低电平），当按钮按下时，才将引脚拉高。

### 总结：

- **浮空（Floating）**：引脚处于不确定的状态，容易受到噪声影响，通常避免使用。
- **上拉（Pull-up）**：将输入引脚通过内部电阻拉高到高电平，适用于按钮、开关未按下时需要保持高电平的情况。
- **下拉（Pull-down）**：将输入引脚通过内部电阻拉低到低电平，适用于按钮、开关未按下时需要保持低电平的情况。

这些设置对于数字输入信号至关重要，可以保证系统的稳定性和可靠性，特别是在与外部设备（如传感器、按钮等）进行交互时。

```c
#include "key_app.h"

uint8_t key_val = 0;  // 当前按键状态
uint8_t key_old = 0;  // 前一按键状态
uint8_t key_down = 0; // 按下的按键
uint8_t key_up = 0;   // 释放的按键


/**
 * @brief 读取按键状态
 *
 * 该函数读取连接在 GPIO 引脚上的按键状态，并返回相应的按键编号。
 *
 * @return 返回按键编号。0 表示没有按键按下，1-4 表示对应的按键被按下。
 */
uint8_t key_read(void)
{
  // 用于存储按键状态的临时变量
  uint8_t temp = 0;

  // 检查 GPIOB 引脚 0 的状态
  if (HAL_GPIO_ReadPin(GPIOB, GPIO_PIN_0) == GPIO_PIN_RESET)
    temp = 1; // 如果引脚状态为 RESET，则按键 1 被按下

  // 检查 GPIOB 引脚 1 的状态
  if (HAL_GPIO_ReadPin(GPIOB, GPIO_PIN_1) == GPIO_PIN_RESET)
    temp = 2; // 如果引脚状态为 RESET，则按键 2 被按下

  // 检查 GPIOB 引脚 2 的状态
  if (HAL_GPIO_ReadPin(GPIOB, GPIO_PIN_2) == GPIO_PIN_RESET)
    temp = 3; // 如果引脚状态为 RESET，则按键 3 被按下

  // 检查 GPIOA 引脚 0 的状态
  if (HAL_GPIO_ReadPin(GPIOA, GPIO_PIN_0) == GPIO_PIN_RESET)
    temp = 4; // 如果引脚状态为 RESET，则按键 4 被按下

  // 返回检测到的按键编号
  return temp;
}

/**
 * @brief 按键处理函数
 *
 * 该函数用于扫描按键的状态，并更新按键按下和释放的标志
 */
void key_proc(void)
{
  // 读取当前按键状态
  key_val = key_read();
  // 计算按下的按键（当前按下状态与前一状态异或，并与当前状态相与）
  key_down = key_val & (key_old ^ key_val);
  // 计算释放的按键（当前未按下状态与前一状态异或，并与前一状态相与）
  key_up = ~key_val & (key_old ^ key_val);
  // 更新前一按键状态
  key_old = key_val;

}

typedef struct
{
  GPIO_TypeDef *gpiox;     // 指向 GPIO 端口的指针，例如 GPIOA、GPIOB 等。
  uint16_t pin;            // 指定 GPIO 引脚，例如 GPIO_PIN_0、GPIO_PIN_1 等。
  uint16_t ticks;          // 用于计时的变量，通常用于去抖动处理。
  uint8_t level;           // 当前按键的电平状态，高电平或低电平。
  uint8_t id;              // 按键的唯一标识符，可以用于区分不同的按键。
  uint8_t state;           // 按键的当前状态，可能用于表示按键是否被按下或释放。
  uint8_t debouce_cnt;     // 按键去抖动计数器，用于防止按键抖动引起的误触发。
  uint8_t repeat;          // 按键重复按下的次数。
} button;

button btns[4]; // 按键数组

// 按键初始化函数
void key_init(void)
{
  // 初始化第一个按键
  btns[0].gpiox = GPIOB;    // 指定GPIO端口
  btns[0].pin = GPIO_PIN_0; // 指定引脚
  btns[0].level = 1;        // 设置初始电平
  btns[0].id = 0;           // 设置按键ID

  // 初始化第二个按键
  btns[1].gpiox = GPIOB;
  btns[1].pin = GPIO_PIN_1;
  btns[1].level = 1;
  btns[1].id = 1;

  // 初始化第三个按键
  btns[2].gpiox = GPIOB;
  btns[2].pin = GPIO_PIN_2;
  btns[2].level = 1;
  btns[2].id = 2;

  // 初始化第四个按键
  btns[3].gpiox = GPIOA;
  btns[3].pin = GPIO_PIN_0;
  btns[3].level = 1;
  btns[3].id = 3;
}

// 按键任务处理函数
void key_task(button *btn)
{
  // 读取按键当前电平
  uint8_t gpio_level = HAL_GPIO_ReadPin(btn->gpiox, btn->pin);

  // 如果按键状态大于 0，则递增计时器
  if (btn->state > 0)
    btn->ticks++;

  // 如果当前电平与按键记录的电平不同，进行去抖动处理
  if (btn->level != gpio_level)
  {
    // 计数达到 3 次，确认电平变化
    if (++(btn->debouce_cnt) >= 3)
    {
      btn->level = gpio_level; // 更新电平
      btn->debouce_cnt = 0;    // 重置去抖动计数器
    }
  }
  else
  {
    btn->debouce_cnt = 0; // 电平没有变化，重置去抖动计数器
  }

  // 按键状态机
  switch (btn->state)
  {
    case 0:                // 初始状态
      if (btn->level == 0) // 等待按键按下
      {
        btn->ticks = 0;           // 重置计时器
        btn->repeat = 1;          // 初始按键重复计数
        btn->state = 1;           // 进入按键按下状态
      }
      break;
    case 1:                // 按键按下状态
      if (btn->level != 0) // 等待按键松开
      {
        if (btn->ticks >= 30) // 按键长按
        {
          ucLed[btn->id] ^= 1; // 执行长按后的操作
          btn->state = 0;        // 返回初始状态
        }
        else
        {
          btn->ticks = 0; // 重置计时器
          btn->state = 2; // 进入按键释放状态
        }
      }
      else if (btn->ticks >= 30) // 按键长按
      {
        
        btn->repeat = 0; // 防止释放的时候再次触发单击事件
      }
      break;
    case 2:                 // 按键释放状态
      if (btn->ticks >= 15) // 计时器达到阈值
      {
        btn->state = 0; // 返回初始状态
        if(btn->repeat == 1)
        {
          ucLed[btn->id+4] ^= 1; // 点亮对应的LED
        }
        else if(btn->repeat == 2)
        {
          ucLed[btn->id] ^= 1; // 点亮对应的LED
        }
      }
      else
      {
        if (btn->level == 0) // 按键再次按下
        {
          btn->repeat++;  // 递增重复计数
          btn->ticks = 0; // 重置计时器
          btn->state = 1; // 返回按键按下状态
        }
      }
      break;
    }
}



// 按键状态处理函数
void key_state(void)
{
  for (uint8_t i = 0; i < 4; i++) // 遍历所有按键
  {
    key_task(&btns[i]); // 处理每个按键的状态
  }
}

```



### 四行代码版本

这段代码的功能是 **处理按键输入**，它通过读取GPIO引脚的状态来检测按键的按下和释放，并在此基础上进行相应的处理。代码包括了几个变量和函数，分别负责按键状态的读取和处理。我们逐一分析每个部分。

### 1. **头文件引入：**
```c
#include "key_app.h"
```
   - **`key_app.h`** 是一个头文件，通常包含函数声明、变量声明以及其他相关的定义。在本例中，这个头文件应该包含与按键相关的功能代码和全局变量的声明。

### 2. **全局变量：**
```c
uint8_t key_val = 0;  // 当前按键状态
uint8_t key_old = 0;  // 前一按键状态
uint8_t key_down = 0; // 按下的按键
uint8_t key_up = 0;   // 释放的按键
```
   - **`key_val`**：存储当前按键的状态。每个按键对应一个位，按下时该位被设置为1，未按下时为0。`key_val` 表示当前检测到的按键状态。
   - **`key_old`**：存储前一时刻的按键状态，用于与当前按键状态进行比较，确定按键是否发生了变化（即是否按下或释放）。
   - **`key_down`**：记录本次扫描过程中按下的按键。按键被按下时，`key_down` 会标记出哪些按键发生了变化。
   - **`key_up`**：记录本次扫描过程中释放的按键。按键被释放时，`key_up` 会标记出哪些按键发生了变化。

### 3. **`key_read` 函数：**
```c
uint8_t key_read(void)
{
  uint8_t temp = 0;

  // 检查 GPIOB 引脚 0 的状态
  if (HAL_GPIO_ReadPin(GPIOB, GPIO_PIN_0) == GPIO_PIN_RESET)
    temp = 1; // 如果引脚状态为 RESET，则按键 1 被按下

  // 检查 GPIOB 引脚 1 的状态
  if (HAL_GPIO_ReadPin(GPIOB, GPIO_PIN_1) == GPIO_PIN_RESET)
    temp = 2; // 如果引脚状态为 RESET，则按键 2 被按下

  // 检查 GPIOB 引脚 2 的状态
  if (HAL_GPIO_ReadPin(GPIOB, GPIO_PIN_2) == GPIO_PIN_RESET)
    temp = 3; // 如果引脚状态为 RESET，则按键 3 被按下

  // 检查 GPIOA 引脚 0 的状态
  if (HAL_GPIO_ReadPin(GPIOA, GPIO_PIN_0) == GPIO_PIN_RESET)
    temp = 4; // 如果引脚状态为 RESET，则按键 4 被按下

  return temp;
}
```
   - **功能**：该函数读取连接在GPIO引脚上的按键状态并返回相应的按键编号。如果某个引脚的电平为 **低电平（RESET）**，表示该按键被按下，函数会返回对应的按键编号（1-4）。否则，函数返回 `0`，表示没有按键按下。
   - **`HAL_GPIO_ReadPin`**：这是STM32的标准库函数，用于读取指定引脚的电平状态。如果引脚电平为低（RESET），则返回 `GPIO_PIN_RESET`（通常表示按键被按下）。

### 4. **`key_proc` 函数：**
```c
void key_proc(void)
{
  key_val = key_read();  // 读取当前按键状态
  key_down = key_val & (key_old ^ key_val);  // 计算按下的按键
  key_up = ~key_val & (key_old ^ key_val);  // 计算释放的按键
  key_old = key_val;  // 更新前一按键状态
}
```
   - **功能**：该函数用于处理按键的按下和释放状态，并更新 `key_down` 和 `key_up` 标志。
   
   - **详细步骤**：
     1. `key_val = key_read();`：调用 `key_read()` 获取当前的按键状态。
     2. `key_down = key_val & (key_old ^ key_val);`：
        - 通过按位异或（`^`）计算当前状态和前一状态的不同位。将其与当前状态（`key_val`）按位与（`&`）得到按下的按键。
        - 如果某个按键在当前状态中被按下，但在前一状态中是未按下的，则该按键被视为“按下”。
     3. `key_up = ~key_val & (key_old ^ key_val);`：
        - 通过按位异或计算当前状态和前一状态的不同位，`~key_val` 是当前状态的反向（即没有按下时为1，按下时为0）。
        - 将其与前一状态（`key_old`）按位与，得到释放的按键。
        - 如果某个按键在前一状态中被按下，但在当前状态中是未按下的，则该按键被视为“释放”。
     4. `key_old = key_val;`：更新 `key_old` 变量，以便下一次扫描时可以与当前状态进行比较，判断是否有新的按键按下或释放。

### 5. **按键处理总结**：
   - **按键按下（`key_down`）**：当按键从未按下变为按下时，`key_down` 会被标记为对应的按键编号。
   - **按键释放（`key_up`）**：当按键从按下变为未按下时，`key_up` 会被标记为对应的按键编号。
   - 通过这种方式，程序可以明确得知每次扫描时，哪些按键被按下，哪些按键被释放，从而进行相应的处理。

### 总结：

- **`key_read`** 函数负责读取按键的状态并返回按键编号。
- **`key_proc`** 函数负责处理按键的按下与释放，通过计算当前按键状态与前一按键状态的异或，来识别按键的按下和释放。
- **`key_val`** 存储当前按键状态，**`key_old`** 存储前一时刻的按键状态，**`key_down`** 和 **`key_up`** 分别表示按下和释放的按键。

这种按键扫描和状态管理方法非常常见，适用于处理多个按键输入并识别其状态变化，尤其在嵌入式应用中十分常见。

### 状态机版本

这段代码实现了一个基于 **状态机** 的 **按键处理程序**，并结合 **去抖动** 和 **计时器** 机制来稳定识别按键的按下、释放、长按和重复按下事件。我们将逐步分析每个部分的工作原理。

### **概述：**
这段代码的目的是通过对按键的状态机管理，确保按键的状态可以稳定地识别出来，包括：
- 按键按下
- 按键释放
- 长按检测
- 重复按键处理
- 去抖动防止误触发

### **1. `button` 结构体**

```c
typedef struct
{
  GPIO_TypeDef *gpiox;     // 指向 GPIO 端口的指针，例如 GPIOA、GPIOB 等。
  uint16_t pin;            // 指定 GPIO 引脚，例如 GPIO_PIN_0、GPIO_PIN_1 等。
  uint16_t ticks;          // 用于计时的变量，通常用于去抖动处理。
  uint8_t level;           // 当前按键的电平状态，高电平或低电平。
  uint8_t id;              // 按键的唯一标识符，可以用于区分不同的按键。
  uint8_t state;           // 按键的当前状态，可能用于表示按键是否被按下或释放。
  uint8_t debouce_cnt;     // 按键去抖动计数器，用于防止按键抖动引起的误触发。
  uint8_t repeat;          // 按键重复按下的次数。
} button;
```

这个 `button` 结构体定义了按键的所有信息，包含了按键的状态、计时器、去抖动计数器等。在整个程序中，每个按键都对应一个 `button` 结构体，这样可以灵活地管理每个按键的状态。

#### 字段说明：
- `gpiox`：GPIO端口指针，指示按键连接的具体引脚端口（如 `GPIOA`、`GPIOB`）。
- `pin`：按键对应的具体引脚（如 `GPIO_PIN_0`、`GPIO_PIN_1`）。
- `ticks`：计时器，用于记录按键按下的持续时间，常用于去抖动和长按检测。
- `level`：记录按键的电平状态（高电平或低电平）。
- `id`：按键的唯一标识符，用于区分不同的按键。
- `state`：按键的当前状态（按下、释放或初始状态）。
- `debouce_cnt`：去抖动计数器，用于防止按键抖动带来的误触发。
- `repeat`：记录按键的重复按下次数。

### **2. `key_init` 函数**

```c
void key_init(void)
{
  // 初始化每个按键
  btns[0].gpiox = GPIOB;
  btns[0].pin = GPIO_PIN_0;
  btns[0].level = 1;
  btns[0].id = 0;

  btns[1].gpiox = GPIOB;
  btns[1].pin = GPIO_PIN_1;
  btns[1].level = 1;
  btns[1].id = 1;

  btns[2].gpiox = GPIOB;
  btns[2].pin = GPIO_PIN_2;
  btns[2].level = 1;
  btns[2].id = 2;

  btns[3].gpiox = GPIOA;
  btns[3].pin = GPIO_PIN_0;
  btns[3].level = 1;
  btns[3].id = 3;
}
```
`key_init` 函数初始化了 4 个按键的基本信息。每个按键通过 `gpiox`、`pin` 和 `id` 来区分，并且设置了初始电平 `level`。这些信息将在按键的任务处理函数中使用。

### **3. `key_task` 函数**

```c
void key_task(button *btn)
{
  uint8_t gpio_level = HAL_GPIO_ReadPin(btn->gpiox, btn->pin);

  if (btn->state > 0)
    btn->ticks++;

  if (btn->level != gpio_level)
  {
    if (++(btn->debouce_cnt) >= 3)
    {
      btn->level = gpio_level;
      btn->debouce_cnt = 0;
    }
  }
  else
  {
    btn->debouce_cnt = 0;
  }

  switch (btn->state)
  {
    case 0: // 初始状态
      if (btn->level == 0)
      {
        btn->ticks = 0;
        btn->repeat = 1;
        btn->state = 1;
      }
      break;
    case 1: // 按键按下状态
      if (btn->level != 0)
      {
        if (btn->ticks >= 30)
        {
          ucLed[btn->id] ^= 1;
          btn->state = 0;
        }
        else
        {
          btn->ticks = 0;
          btn->state = 2;
        }
      }
      else if (btn->ticks >= 30)
      {
        btn->repeat = 0;
      }
      break;
    case 2: // 按键释放状态
      if (btn->ticks >= 15)
      {
        btn->state = 0;
        if (btn->repeat == 1)
        {
          ucLed[btn->id + 4] ^= 1;
        }
        else if (btn->repeat == 2)
        {
          ucLed[btn->id] ^= 1;
        }
      }
      else
      {
        if (btn->level == 0)
        {
          btn->repeat++;
          btn->ticks = 0;
          btn->state = 1;
        }
      }
      break;
  }
}
```

#### 按键任务处理：
- **按键去抖动**：在 `key_task` 中，如果按键电平发生变化，按键会进入去抖动状态。`debounce_cnt` 用来计数，当电平变化达到一定次数（3次）后，认为电平变化是有效的。
- **按键状态机**：使用 `switch` 语句管理按键的三种主要状态：
  1. **初始状态（`state = 0`）**：如果检测到按键按下（电平变为低电平），则进入按下状态。
  2. **按键按下状态（`state = 1`）**：如果按键被按下，并且按键持续时间超过30个时钟周期，则认为是长按操作，执行相关操作后回到初始状态。如果按键没有长按，进入按键释放状态。
  3. **按键释放状态（`state = 2`）**：如果按键电平变回高电平，且释放时间超过15个时钟周期，认为按键已经释放，回到初始状态。如果按键再次按下，则进入按键按下状态。

#### 长按和重复按键：
- **长按检测**：在按键按下状态（`state = 1`），如果按键持续按下超过30个时钟周期，执行长按操作，并回到初始状态。
- **重复按键**：如果按键释放时，按键被短时间按下多次（即重复按键），会递增 `repeat` 值，并根据按键的状态执行不同的操作。

### **4. `key_state` 函数**

```c
void key_state(void)
{
  for (uint8_t i = 0; i < 4; i++) // 遍历所有按键
  {
    key_task(&btns[i]); // 处理每个按键的状态
  }
}
```

该函数会调用 `key_task` 来处理每个按键的状态。遍历所有按键并对每个按键进行处理，确保每个按键的状态能够被独立处理。

### **总结**
- **按键去抖动**：通过 `debounce_cnt` 和 `ticks`，确保按键的电平变化经过一定时间确认，防止按键抖动引起误操作。
- **按键状态机**：使用状态机（初始状态、按下状态、释放状态）管理按键状态的变化，确保按键按下、释放和长按的行为得到正确处理。
- **重复按键和长按处理**：检测长按（按键按下超过一定时长）和重复按键操作，根据不同情况执行相应操作，如控制LED的开关。

这种基于状态机的设计方式能够清晰地管理按键状态，使按键的操作稳定可靠，尤其是在复杂的按键输入需求下，能够避免误触发并准确地识别按键的不同操作。

`key_task` 函数是这段代码中非常重要的部分，它通过状态机管理每个按键的状态。这个函数实现了对按键的去抖动、按下、释放、长按等操作的处理，确保按键的稳定性和准确性。

下面我们仔细讲解 `key_task` 函数的每个部分，帮助你理解它的工作原理。

### `key_task` 函数的结构：
```c
void key_task(button *btn)
{
  uint8_t gpio_level = HAL_GPIO_ReadPin(btn->gpiox, btn->pin);  // 读取当前引脚的电平状态

  // 如果按键的状态大于0，则递增计时器
  if (btn->state > 0)
    btn->ticks++;

  // 按键电平变化时，进行去抖动处理
  if (btn->level != gpio_level)
  {
    if (++(btn->debouce_cnt) >= 3)  // 达到3次变化时确认电平变化
    {
      btn->level = gpio_level;      // 更新按键电平状态
      btn->debouce_cnt = 0;         // 重置去抖动计数器
    }
  }
  else
  {
    btn->debouce_cnt = 0;  // 如果电平没有变化，重置去抖动计数器
  }

  // 按键状态机处理不同的按键状态
  switch (btn->state)
  {
    case 0:                // 初始状态
      if (btn->level == 0) // 如果电平为低，表示按键按下
      {
        btn->ticks = 0;           // 重置计时器
        btn->repeat = 1;          // 标记为第一次按下
        btn->state = 1;           // 转换到按下状态
      }
      break;

    case 1:                // 按键按下状态
      if (btn->level != 0) // 如果电平不再是低，表示按键松开
      {
        if (btn->ticks >= 30) // 如果按下时间超过30ms，认为是长按
        {
          ucLed[btn->id] ^= 1;  // 执行长按后的操作（比如切换LED状态）
          btn->state = 0;        // 返回初始状态
        }
        else
        {
          btn->ticks = 0; // 重置计时器
          btn->state = 2; // 进入释放状态
        }
      }
      else if (btn->ticks >= 30) // 如果按下持续时间超过30ms，执行长按
      {
        btn->repeat = 0; // 防止在释放时再次触发单击事件
      }
      break;

    case 2:                 // 按键释放状态
      if (btn->ticks >= 15) // 如果按键释放的时间达到15ms
      {
        btn->state = 0; // 返回初始状态
        if (btn->repeat == 1)
        {
          ucLed[btn->id + 4] ^= 1; // 点亮对应的LED
        }
        else if (btn->repeat == 2)
        {
          ucLed[btn->id] ^= 1; // 点亮对应的LED
        }
      }
      else
      {
        if (btn->level == 0) // 如果按键再次被按下
        {
          btn->repeat++;  // 增加重复按下计数
          btn->ticks = 0; // 重置计时器
          btn->state = 1; // 返回按键按下状态
        }
      }
      break;
  }
}
```

### 逐部分解析 `key_task` 函数：

#### **读取按键电平状态：**
```c
uint8_t gpio_level = HAL_GPIO_ReadPin(btn->gpiox, btn->pin);
```
- **作用**：读取连接到 `btn->gpiox` 引脚（比如 `GPIOB`）上指定 `btn->pin` 引脚（比如 `GPIO_PIN_0`）的电平状态。
- `gpio_level` 的值可能是 `0` 或 `1`，分别表示 **低电平** 或 **高电平**。
- 在大多数按键应用中，按键按下时会将引脚电平拉低（低电平）。

#### **去抖动处理：**
```c
if (btn->level != gpio_level)
{
  if (++(btn->debouce_cnt) >= 3)
  {
    btn->level = gpio_level;
    btn->debouce_cnt = 0;
  }
}
else
{
  btn->debouce_cnt = 0;
}
```
- **作用**：检测按键电平变化，进行 **去抖动** 处理。
- `debouce_cnt` 用来记录电平变化的次数。如果按键电平发生变化，去抖动计数器 `debouce_cnt` 会递增。当计数器达到3时，认为电平变化有效，更新 `btn->level`（按键状态）。
- 如果按键电平没有变化，则重置 `debouce_cnt`，防止误操作。

#### **按键状态机**：
状态机通过 `btn->state` 来控制按键的状态转换。状态机包括 3 个主要状态：**初始状态（0）**、**按键按下状态（1）**、**按键释放状态（2）**。

##### **初始状态（`state = 0`）**：
```c
if (btn->level == 0)  // 等待按键按下
{
  btn->ticks = 0;           // 重置计时器
  btn->repeat = 1;          // 标记按键第一次按下
  btn->state = 1;           // 进入按下状态
}
```
- 当 `btn->level == 0` 时，表示按键被按下。
- 进入 **按键按下状态（1）**，并重置计时器 `btn->ticks` 和按键重复按下计数器 `btn->repeat`。

##### **按键按下状态（`state = 1`）**：
```c
if (btn->level != 0)  // 等待按键松开
{
  if (btn->ticks >= 30) // 按键长按
  {
    ucLed[btn->id] ^= 1;  // 执行长按后的操作（比如切换LED状态）
    btn->state = 0;        // 返回初始状态
  }
  else
  {
    btn->ticks = 0; // 重置计时器
    btn->state = 2; // 进入按键释放状态
  }
}
```
- 如果按键按下并且按键持续按下超过30个时钟周期，认为是 **长按**，执行长按相关操作（如切换 LED 状态）。
- 如果按键短按（未持续 30ms），则进入按键释放状态。

##### **按键释放状态（`state = 2`）**：
```c
if (btn->ticks >= 15) // 释放后按键时间达到阈值
{
  btn->state = 0; // 返回初始状态
  if (btn->repeat == 1)
  {
    ucLed[btn->id + 4] ^= 1;  // 执行单击操作，点亮LED
  }
  else if (btn->repeat == 2)
  {
    ucLed[btn->id] ^= 1; // 执行双击操作，点亮LED
  }
}
```
- 在按键释放后，如果释放时间超过15个时钟周期，按键状态回到初始状态。
- 根据 `repeat` 值来判断按键是 **单击** 还是 **双击**。`repeat` 值为 `1` 时执行单击操作，`repeat` 为 `2` 时执行双击操作。

#### **重复按键处理：**
```c
if (btn->level == 0) // 按键再次按下
{
  btn->repeat++;  // 增加重复按下计数
  btn->ticks = 0; // 重置计时器
  btn->state = 1; // 返回按键按下状态
}
```
- 如果在释放状态下，按键被再次按下，则递增 `repeat` 值并重置计时器 `ticks`，返回按键按下状态。

### **总结：**

`key_task` 函数通过 **状态机** 管理按键的 **按下**、**释放**、**长按** 和 **重复按下** 状态。去抖动机制有效避免了按键抖动带来的误触发，同时可以处理不同的按键操作，如单击、双击和长按等。在每个状态中，根据按键电平变化、时间持续和重复按下次数等条件，做出相应的操作，比如切换LED的状态、执行按键事件等。

## lcd模块

![image-20250123094454999](https://gitee.com/lanniny/image/raw/master/img/image-20250123094454999.png)



### **8080协议在LCD模块上的应用详解**

结合原理图和代码，8080协议在CT117E嵌入式竞赛板LCD模块上的应用可以分解为以下几个关键点：

---

#### **1. 硬件引脚映射与控制信号**
在原理图中，连接器 **CN3** 的引脚被用于与LCD模块的通信。以下是关键信号及其对应功能：

| **引脚** | **信号名称** | **功能**                 | **代码对应**                   |
| -------- | ------------ | ------------------------ | ------------------------------ |
| PC0-PC7  | D0-D7        | 8位数据总线（并行传输）  | `GPIOC`（通过`DATAOUT()`操作） |
| PA8      | RS (D/C)     | 命令/数据选择信号        | `LCD_RS_CLR/LCD_RS_SET`        |
| PB8      | WR           | 写使能信号（低电平有效） | `LCD_WR_CLR/LCD_WR_SET`        |
| PB9      | CS           | 片选信号（低电平有效）   | `LCD_CS_CLR/LCD_CS_SET`        |
| VDD/GND  | 电源/地      | 为LCD模块供电            | 无需代码操作                   |

- **数据总线**：`GPIOC`的8个引脚（PC0-PC7）用于传输数据（D0-D7）。
- **控制信号**：通过GPIOB和GPIOA的引脚控制 `RS`（命令/数据）、`WR`（写使能）、`CS`（片选）。

```c
#include "lcd_app.h"

/**
 * @brief  格式化字符串并显示在指定的LCD行上。
 * 
 * 该函数接受一个行号和一个格式化字符串（类似于printf），
 * 格式化字符串后，将其显示在LCD的指定行上。
 *
 * @param  Line    要显示字符串的LCD行号。
 * @param  format  格式化字符串，后跟要格式化的参数。
 *
 * 该函数内部使用 `vsprintf` 来格式化字符串，然后
 * 调用 `LCD_DisplayStringLine` 在LCD上显示格式化后的字符串。
 *
 * 示例用法:
 * @code
 * LcdSprintf(0, "Temperature: %d C", temperature);
 * @endcode
 */
void LcdSprintf(uint8_t Line, char *format,...)
{
    char String[21];  // 缓冲区用于存储格式化后的字符串
    va_list arg;      // 参数列表用于存储可变参数
    va_start(arg, format);  // 使用格式化字符串初始化参数列表
    vsprintf(String, format, arg);  // 格式化字符串并存储在缓冲区中
    va_end(arg);  // 清理参数列表
    LCD_DisplayStringLine(Line,String);  // 在LCD的指定行显示格式化后的字符串
}

void lcd_proc(void)
{

}

```

### **代码解析：`lcd_app.h` 与 `lcd_app.c`**

#### **1. `LcdSprintf` 函数详解**
这个函数用于在LCD的指定行上显示格式化的字符串（类似 `printf`），支持可变参数输入（如 `%d`, `%f` 等）。以下是关键步骤的详细分析：

---

##### **(1) 函数原型**
```c
void LcdSprintf(uint8_t Line, char *format, ...);
```
- **参数说明**：
  - `Line`：LCD的行号（例如0表示第一行）。
  - `format`：格式化字符串（如 `"Value: %d"`）。
  - `...`：可变参数列表（如变量 `temperature`）。

---

##### **(2) 实现流程**
```c
void LcdSprintf(uint8_t Line, char *format, ...) {
    char String[21];         // 存储格式化后的字符串（最大20字符 + '\0'）
    va_list arg;             // 定义可变参数列表
    va_start(arg, format);   // 初始化可变参数
    vsprintf(String, format, arg); // 格式化字符串到缓冲区
    va_end(arg);             // 清理可变参数
    LCD_DisplayStringLine(Line, String); // 显示到LCD
}
```

###### **关键步骤分析**：
1. **可变参数处理**：
   - `va_list arg`：定义可变参数列表。
   - `va_start(arg, format)`：将 `arg` 指向 `format` 后的第一个参数。
   - `vsprintf(String, format, arg)`：将格式化后的字符串写入 `String` 缓冲区。
   - `va_end(arg)`：结束可变参数访问。

2. **缓冲区设计**：
   - `char String[21]`：缓冲区长度为21字节，假设LCD每行最多显示20个字符（最后一位为终止符 `\0`）。
   - **注意**：需确保格式化后的字符串不超过20字符，否则会溢出！

3. **调用LCD显示函数**：
   - `LCD_DisplayStringLine(Line, String)`：调用底层驱动函数，将字符串显示在指定行。

---

##### **(3) 示例用法**
```c
// 显示温度值（假设 temperature 是整型变量）
int temperature = 25;
LcdSprintf(0, "Temp: %d C", temperature);

// 显示浮点数（需启用浮点支持）
float voltage = 3.3f;
LcdSprintf(1, "Voltage: %.2f V", voltage);
```

---

#### **2. `lcd_proc` 函数的作用**
当前 `lcd_proc` 函数为空，但根据命名和上下文推测，它可能用于周期性刷新LCD内容。以下是典型应用场景：

```c
void lcd_proc(void) {
    static uint32_t last_update = 0;
    if (HAL_GetTick() - last_update > 1000) { // 每1秒更新一次
        // 读取传感器数据并显示
        int temperature = Read_Temperature();
        LcdSprintf(0, "Temp: %d C", temperature);
        last_update = HAL_GetTick();
    }
}
```

###### **功能扩展建议**：
- **多行显示**：在函数内调用多次 `LcdSprintf`，更新不同行的内容。
- **动态刷新**：结合定时器或任务调度，定期更新显示数据。
- **错误处理**：添加对LCD初始化状态的检查（如是否已初始化）。

---

#### **4. 完整代码示例**
##### **(1) `lcd_app.h` 头文件**
```c
#ifndef __LCD_APP_H
#define __LCD_APP_H

#include "lcd.h"
#include <stdarg.h>

void LcdSprintf(uint8_t Line, char *format, ...);
void lcd_proc(void);

#endif
```

##### **(2) `lcd_app.c` 优化版本**
```c
#include "lcd_app.h"
#include <stdio.h>

// 安全的格式化函数（防止缓冲区溢出）
void LcdSprintf(uint8_t Line, char *format, ...) {
    char String[21]; 
    va_list arg;
    va_start(arg, format);
    vsnprintf(String, sizeof(String), format, arg); // 使用 vsnprintf
    va_end(arg);
    LCD_DisplayStringLine(Line, String);
}

// 示例：周期性刷新温度和电压
void lcd_proc(void) {
    static uint32_t last_update = 0;
    if (HAL_GetTick() - last_update > 1000) { 
        int temperature = Read_Temperature();
        float voltage = Read_Voltage();
        LcdSprintf(0, "Temp: %d C", temperature);
        LcdSprintf(1, "Volt: %.2f V", voltage);
        last_update = HAL_GetTick();
    }
}
```

## Uart模块

 串口中断+超时解析

```c
#include <uart_app.h>

void HAL_UART_RxCpltCallback(UART_HandleTypeDef *huart)
{
     if (huart->Instance == USART1)
     {
        uart_rx_ticks=uwTick;
        uart_rx_index++;
        HAL_UART_Receive_IT(&huart1,&uart_rx_buffer[uart_rx_index],1);
     }
    
}

void uart_proc(void)
{
     if(uart_rx_index==0) return;
     if(uwTick-uart_rx_ticks>100)
     {
         printf("uart data:%s\n",uart_rx_buffer);

         memset(uart_rx_buffer,0,uart_rx_index);
         uart_rx_index=0;
         huart1.pRxBuffPtr=uart_rx_buffer;//重新设置接收缓冲区

     }
}

```

这段代码是一个 UART（通用异步收发器）接收完成回调函数，通常在 STM32 等微控制器中使用 HAL 库进行开发。让我们逐行详细解释：

**1. `void HAL_UART_RxCpltCallback(UART_HandleTypeDef *huart)`**

   - **`void`**: 表示这个函数没有返回值。
   - **`HAL_UART_RxCpltCallback`**: 这是 HAL 库中 UART 接收完成回调函数的名称。当 UART 接收到指定数量的数据后，HAL 库会自动调用这个函数。
   - **`UART_HandleTypeDef *huart`**:  这是一个指向 `UART_HandleTypeDef` 结构体的指针，该结构体包含了特定 UART 模块的配置信息和状态。`huart` 参数允许你在这个回调函数中访问和操作触发回调的 UART 模块。

**2. `if (huart->Instance == USART1)`**

   - **`huart->Instance`**:  `huart` 指针指向 `UART_HandleTypeDef` 结构体，其中 `Instance` 成员变量表示当前 UART 模块的硬件实例。例如，对于 STM32 芯片，可能有多个 UART 外设（如 USART1、USART2 等），这个 `Instance` 变量就指示了当前是哪个 UART 模块。
   - **`== USART1`**:  这里将 `huart->Instance` 与 `USART1` 进行比较，判断这个回调函数是否是由 `USART1` 模块触发的。
   - **`if` 语句**: 如果接收完成的 UART 模块确实是 `USART1`，则执行 `if` 语句内的代码。

**3. `uart_rx_ticks=uwTick;`**

   - **`uart_rx_ticks`**: 这应该是一个全局变量，用于存储接收到数据的时间戳，单位通常是毫秒（取决于 `uwTick` 的定义）。
   - **`uwTick`**: 这是 HAL 库中用于获取系统嘀嗒定时器（SysTick Timer）计数值的变量，通常表示从系统启动到现在的毫秒数。
   - **`=` (赋值)**: 这行代码将当前系统时间戳值 `uwTick` 赋值给 `uart_rx_ticks`，相当于记录下本次接收到数据的时间。

**4. `uart_rx_index++;`**

   - **`uart_rx_index`**:  这应该是一个全局变量，用于索引 `uart_rx_buffer` 缓冲区，表示当前要存储下一个接收字符的位置。
   - **`++` (自增运算符)**: 这行代码将 `uart_rx_index` 变量的值加 1，准备接收下一个字符。

**5. `HAL_UART_Receive_IT(&huart1, &uart_rx_buffer[uart_rx_index], 1);`**

   - **`HAL_UART_Receive_IT`**:  这是 HAL 库中用于启动 UART 接收中断的函数。
   - **`&huart1`**: 这是指向 `huart1` 变量的地址，它是一个 `UART_HandleTypeDef` 类型的变量，用于配置 `USART1` 模块。
   - **`&uart_rx_buffer[uart_rx_index]`**: 这是要存储接收到的数据的缓冲区地址。 `uart_rx_buffer` 应该是一个全局定义的字符数组，用于存储通过 UART 接收到的数据。 `uart_rx_buffer[uart_rx_index]` 指向 `uart_rx_buffer` 数组的第 `uart_rx_index` 个元素地址，也就是要写入新接收字符的内存位置。
   - **`1`**: 这是要接收的字节数，这里设置为 1，表示每次只接收一个字节。
   - **整体含义：** 这行代码重新启动 USART1 的接收中断，将下一个接收到的字节存储到 `uart_rx_buffer` 数组的下一个位置。

**总结：**

这段代码的功能可以概括为：

1. **接收到 UART 数据后：** 当 USART1 接收到一个字节的数据后，会触发 HAL 库的接收完成回调函数。
2. **记录接收时间：** 记录下收到这个字节数据的时间。
3. **更新索引：** 将缓冲区索引加 1，准备接收下一个字节。
4. **重新启动接收：** 重新配置 USART1，等待接收下一个字节的数据，并将其存储到下一个缓冲区位置。

**关键点：**

- **中断驱动：** 整个过程依赖于 UART 的中断机制，不需要 CPU 轮询接收，提高了效率。
- **缓冲区存储：** 接收到的数据存储在 `uart_rx_buffer` 数组中，等待后续处理。
- **单字节接收：**  代码配置为每次接收一个字节，适合处理连续的数据流，比如字符或者命令。
- **全局变量：** `uart_rx_ticks` 和 `uart_rx_index` 需要定义为全局变量或者静态变量，以便在不同的回调函数或主循环中访问。
- **`huart1` 变量：** 需要在其他地方配置和初始化 `huart1`，用来配置 `USART1` 模块。
- **`uart_rx_buffer` 变量：** 需要预先分配足够大的缓冲区来存储接收到的数据。

好的，`memset(uart_rx_buffer, 0, uart_rx_index);` 这行代码的功能是**使用 0 值来填充（清零）`uart_rx_buffer` 数组的一部分内存区域**。让我们详细分解它的含义：

**1. `memset` 函数**

   - **`memset`** 是 C 标准库 `<string.h>` 中定义的函数。
   - **作用：** 将一块指定大小的内存区域用一个特定的值填充。
   - **函数原型：** `void *memset(void *ptr, int value, size_t num);`
      - `ptr`: 指向要填充的内存区域的指针。
      - `value`:  要用来填充的值（被解释为一个 `unsigned char`，因此通常使用 0 来清零）。
      - `num`: 要填充的字节数。

**2. `uart_rx_buffer`**

   - 这应该是一个全局或者局部定义的**字符数组**（或字节数组），用于存储通过 UART 接收到的数据。
   - 例如：`uint8_t uart_rx_buffer[100];` 表示一个可以存储 100 个字节的缓冲区。

**3. `0`**

   - 这是要用来填充内存区域的值。
   - 在这里，`0` 表示将内存区域设置为二进制的 0，也就是**清零**。

**4. `uart_rx_index`**

   - 这应该是一个变量，通常用于索引 `uart_rx_buffer` 数组，表示当前接收到的数据存储到数组的位置。
   - 它的值代表了 `uart_rx_buffer` 数组中已经被使用的字节数。
   - 注意这里很重要，这个值 **动态地指定了要清零的内存范围的大小**。

**代码解释：**

`memset(uart_rx_buffer, 0, uart_rx_index);` 的完整含义是：

**将从 `uart_rx_buffer` 数组起始地址开始，到 `uart_rx_index` 个字节的内存区域，全部用 0 值填充（清零）。**

**为什么要这样做？**

这行代码通常在以下情况下使用：

- **接收新数据前清空缓冲区：** 在接收新的 UART 数据之前，需要先将之前的接收缓冲区清空，以避免残留的旧数据干扰。
- **初始化缓冲区：** 在程序启动时，为了确保缓冲区是空的，也会进行清零操作。
- **数据处理结束后的清理：** 在处理完接收缓冲区的数据之后，可能会将缓冲区清零，为下一次接收做准备。

**举例说明：**

假设 `uart_rx_buffer` 是一个可以存储 100 个字节的数组，且 `uart_rx_index` 的值为 20。那么：

`memset(uart_rx_buffer, 0, uart_rx_index);` 这行代码将会：

- 将 `uart_rx_buffer[0]` 到 `uart_rx_buffer[19]` 这 20 个字节的内存区域全部设置为 `0`。
- `uart_rx_buffer[20]` 到 `uart_rx_buffer[99]` 这 80 个字节不会受到影响。

**注意事项：**

- **安全性：**  `memset` 的第三个参数 `num` 是要填充的字节数。需要确保 `num` 的值不超过缓冲区的实际大小，否则会导致内存溢出。
- **效率：**  `memset` 是一个底层的内存操作函数，通常效率很高。
- **数据类型：**  虽然 `memset` 的第二个参数 `value` 是 `int` 类型，但实际写入内存的是其 `unsigned char` 的低字节，因此通常用 `0` 来清零字节。
- **位置：**  `memset`  通常用于清除缓冲区，在重新接收数据之前。

**总结：**

`memset(uart_rx_buffer, 0, uart_rx_index);`  的作用是**清空** UART 接收缓冲区的 **一部分** 内存区域，从 `uart_rx_buffer` 的开头到当前接收位置 `uart_rx_index`，确保接收新数据前，缓冲区内是空的，不会有旧数据干扰。 这个操作通常是为了确保 UART 数据接收的可靠性和正确性。

### DMA

```C
void HAL_UARTEx_RxEventCallback(UART_HandleTypeDef *huart, uint16_t Size){
    printf("dma data:%s\n",uart_rx_dma_buffer);
    memset(uart_rx_dma_buffer,0,sizeof(uart_rx_dma_buffer));
}
```

在STM32中，DMA（Direct Memory Access，直接内存访问）是一个非常重要的功能，可以大大提高数据传输效率，同时降低CPU负担。特别是在串口通信中（UART/USART），DMA可以用于**发送**和**接收**数据，尤其适合高数据率的场景或者需要实时通信的应用。

以下是详细说明DMA在STM32串口上的使用和应用：

---

## **1. 为什么在STM32串口通信中使用DMA？**

### 1.1 问题背景：
- 在传统的串口通信中，数据的发送和接收通常由CPU通过中断或查询的方式完成。
  - 对于**中断模式**：
    - 高频率或连续接收数据时，中断频繁触发，CPU不断被打断，造成效率低下。
  - 对于**查询模式**：
    - CPU需要主动轮询，无法高效处理其他任务，资源浪费。
    
### 1.2 DMA的好处：
1. **自动化数据传输**：
   - DMA可以在**硬件层面**自动完成数据传输，而无需CPU干预。
2. **减少CPU负担**：
   - 让CPU仅负责配置和业务逻辑处理，提高整体系统效率。
3. **高效的大数据传输**：
   - 适合高波特率通信（如串口接收大量传感器数据）。
4. **实时性强**：
   - 数据接收时不会遗漏（避免因查询或中断过慢导致丢失数据等问题）。

---

## **2. STM32串口+DMA的应用场景**
1. **数据发送（TX DMA）**：
   - 用于发送大量数据，例如日志打印、发送图像数据、协议帧等。
   
2. **数据接收（RX DMA）**：
   - 用于接收连续的数据流，例如从传感器接收大批量传输的实时数据，或接收用户输入命令等。

3. **全双工通信（TX + RX DMA）**：
   - 同时用DMA接管发送和接收操作，实现高效的全双工通信（如串口与外设实时交互）。

---

## **3. DMA在STM32串口上的工作方式**
DMA在STM32串口通信中主要通过**硬件外设的DMA通道**与内存进行数据的自动传输。以下是工作步骤的详细说明：

### 3.1 串口发送（TX DMA）
1. **配置DMA的传输源和目标**：
   - **源地址**：要发送的数据存储在内存缓冲区中的地址。
   - **目标地址**：UART/USART的**数据寄存器**地址（如`USARTx_DR`）。
2. **设置传输大小**：
   - 数据块的长度（如要发送20字节）。
3. **启动DMA传输**：
   - DMA控制器负责逐字节将数据从内存发送到串口外设，而无需CPU干预。
4. **发送完成**：
   - 全部数据发送后，DMA触发一个传输完成中断（可选），通知CPU继续下一步工作。

### 3.2 串口接收（RX DMA）
1. **配置DMA的传输源和目标**：
   - **源地址**：UART/USART的**数据寄存器**地址。
   - **目标地址**：接收数据存储到的内存缓冲区地址。
2. **设置传输大小**：
   - 配置接收的数据块大小，或在循环模式下持续接收数据。
3. **启动DMA传输**：
   - 当串口收到数据时，硬件自动通过DMA将数据存入内存。
4. **数据接收完成**：
   - 数据接收完成后，触发DMA传输完成中断（可选），或者保持循环接收模式（如环形缓冲区）。

---

## **4. STM32串口+DMA的配置步骤**
以STM32为例，以下是实现串口DMA传输的主要步骤：

### 4.1 使用CubeMX配置
1. **开启UART/USART外设**：
   - 配置串口参数：波特率、字长、停止位、校验等。
   
2. **开启DMA通道**：
   - 为串口的发送（TX）和接收（RX）分别分配DMA通道。
   - 设置DMA通道的方向：
     - **发送（TX DMA）**：内存到外设。
     - **接收（RX DMA）**：外设到内存。
   - 设置DMA模式：
     - 普通模式：传输完成后停止，需要软件重新启动。
     - 循环模式：数据连续传输（如环形缓冲区场景）。
   
3. **生成初始化代码**：
   - 点击生成自动代码（CubeMX会生成HAL库代码）。

---

### 4.2 使用HAL函数实现DMA传输
1. **发送数据（TX DMA）**：
   - 使用API函数`HAL_UART_Transmit_DMA()`：
     ```c
     uint8_t txBuffer[] = "Hello DMA UART!";
     HAL_UART_Transmit_DMA(&huart1, txBuffer, strlen((char*)txBuffer));
     ```

2. **接收数据（RX DMA）**：
   - 使用API函数`HAL_UART_Receive_DMA()`：
     ```c
     uint8_t rxBuffer[100];
     HAL_UART_Receive_DMA(&huart1, rxBuffer, sizeof(rxBuffer));
     ```

3. **持续接收模式（环形缓冲区）**：
   - 配置DMA的**循环模式**，接收缓冲区当作一个环形缓冲区持续接收数据。
   - 软件可以通过处理数据偏移量来读取接收到的新数据。

---

### 4.3 处理DMA中断
如果启用了DMA的中断（如传输完成中断），需要在中断回调中处理完成的传输：
- **发送完成中断**：
  ```c
  void HAL_UART_TxCpltCallback(UART_HandleTypeDef *huart) {
      if (huart == &huart1) {
          // 数据发送完成后的逻辑操作
      }
  }
  ```

- **接收完成中断**：
  ```c
  void HAL_UART_RxCpltCallback(UART_HandleTypeDef *huart) {
      if (huart == &huart1) {
          // 数据接收完成的逻辑操作
          // 重新启动DMA接收（如果非循环模式）
          HAL_UART_Receive_DMA(&huart1, rxBuffer, sizeof(rxBuffer));
      }
  }
  ```

---

## **5. 注意事项**
1. **缓冲区的管理**：
   - 发送和接收的数据缓冲区要保证有效（如保证不会覆盖），特别是在接收过程中需要避免数据被覆盖。
   
2. **缓存一致性问题**：
   - 如果使用了缓存（如ARM Cortex-M7的D-Cache），需要在缓冲区操作前后进行缓存一致性处理。

3. **DMA优先级设置**：
   - 如果有多个外设使用DMA，注意合理分配DMA通道优先级，避免资源竞争。

4. **数据丢失问题**：
   - 若使用非循环模式，需要迅速处理接收数据，防止未及时重启DMA导致数据丢失。

---

## **6. 总结**
在STM32中，DMA在串口通信中的作用是显而易见的，能够**高效、可靠**地处理大量数据传输，减少了繁琐的CPU介入步骤。通过结合HAL函数和适当的DMA配置，可以很方便地实现发送和接收DMA功能，从而显著提升系统的通信能力，特别是在需要长时间连续通信的场景中（如实时数据采集、协议栈实现等）。

## DMA和环形缓存区

```c
#include <uart_app.h>

ringbuffer_t usart_rb;
uint8_t usart_read_buffer[128];//接收缓冲区

// void HAL_UART_RxCpltCallback(UART_HandleTypeDef *huart)
// {
//      if (huart->Instance == USART1)
//      {
//         uart_rx_ticks=uwTick;
//         uart_rx_index++;
//         HAL_UART_Receive_IT(&huart1,&uart_rx_buffer[uart_rx_index],1);

//      }
    
// }
void HAL_UARTEx_RxEventCallback(UART_HandleTypeDef *huart, uint16_t Size){
    // printf("dma data:%s\n",uart_rx_dma_buffer);
    if(!ringbuffer_is_full(&usart_rb)){
        ringbuffer_write(&usart_rb,uart_rx_dma_buffer,Size);
    }
    memset(uart_rx_dma_buffer,0,sizeof(uart_rx_dma_buffer));
}


void uart_proc(void)
{
    //  if(uart_rx_index==0) return;
    //  if(uwTick-uart_rx_ticks>100)
    //  {
    //      printf("uart data:%s\n",uart_rx_buffer);

    //      memset(uart_rx_buffer,0,uart_rx_index);
    //      uart_rx_index=0;
    //      huart1.pRxBuffPtr=uart_rx_buffer;//重新设置接收缓冲区

    //  }
    if(ringbuffer_is_empty(&usart_rb)) return;
    ringbuffer_read(&usart_rb,usart_read_buffer,usart_rb.itemCount);
	  printf("ringbuffer data:%s\n",usart_read_buffer);
    memset(usart_read_buffer,0,sizeof(uint8_t)*128);

}

```

`HAL_UART_RxCpltCallback` 和 `HAL_UARTEx_RxEventCallback` 都是 STM32 HAL 库中用于处理 UART 接收完成事件的回调函数，但是它们的作用和使用场景有所不同。我们来逐一分析它们的区别。

### **1. `HAL_UART_RxCpltCallback`**

#### **作用：**
`HAL_UART_RxCpltCallback` 是 UART 接收中断的默认回调函数，当 UART 接收缓冲区接收到指定数量的数据时，系统会自动调用此函数。

#### **触发条件：**
- 当 UART 在启用了接收中断模式（`HAL_UART_Receive_IT()`）后，每次成功接收到一个字节时，都会触发中断，并调用这个回调函数。
- 该回调函数通常用于处理接收到的数据，并重新启动接收中断（通过调用 `HAL_UART_Receive_IT()` 继续接收下一个字节）。

#### **使用场景：**
- 适用于基于中断的简单 UART 数据接收。当接收一个字节数据后，回调函数会被调用，用户可以在回调函数内处理接收到的数据。
- 如果数据长度不固定，可以利用回调函数来接收一个字节、处理它，然后继续接收下一个字节。

#### **示例代码：**
```c
void HAL_UART_RxCpltCallback(UART_HandleTypeDef *huart)
{
    if (huart->Instance == USART1)
    {
        // 处理接收到的一个字节
        uart_rx_buffer[uart_rx_index++] = huart->Instance->DR;  // 获取接收到的字节
        HAL_UART_Receive_IT(&huart1, &uart_rx_buffer[uart_rx_index], 1);  // 继续接收下一个字节
    }
}
```

---

### **2. `HAL_UARTEx_RxEventCallback`**

#### **作用：**
`HAL_UARTEx_RxEventCallback` 是 STM32 HAL 库中为 **扩展功能**（如接收事件）提供的回调函数。它通常用于在启用接收事件中断模式（`HAL_UARTEx_ReceiveEvent_IT()`）时，处理接收到的多个数据字节。

#### **触发条件：**
- `HAL_UARTEx_RxEventCallback` 会在 UART 通过事件模式接收时被触发。事件模式意味着通过设置一个阈值（即要接收的数据量）来触发回调。
- 一旦接收到设定数量的数据字节（例如，设置接收 4 字节数据），当接收事件发生时，回调函数会被调用。

#### **使用场景：**
- 适用于接收一组固定数量的数据字节（例如，接收固定长度的数据包或命令），而不是逐字节接收。
- 对于需要批量接收数据并处理的场景，`HAL_UARTEx_RxEventCallback` 比 `HAL_UART_RxCpltCallback` 更加高效。

#### **示例代码：**
```c
void HAL_UARTEx_RxEventCallback(UART_HandleTypeDef *huart, uint16_t Size)
{
    if (huart->Instance == USART1)
    {
        // 处理接收到的字节数量为 Size 的数据
        // 将接收到的数据存入缓冲区
        for (int i = 0; i < Size; i++)
        {
            uart_rx_buffer[uart_rx_index++] = huart->Instance->DR;
        }

        // 如果需要，可以在此处重新启动接收事件模式
        HAL_UARTEx_ReceiveEvent_IT(&huart1, uart_rx_buffer, 4);  // 接收4字节数据
    }
}
```

---

### **3. 主要区别总结**

| **特性**     | **`HAL_UART_RxCpltCallback`**                          | **`HAL_UARTEx_RxEventCallback`**                     |
| ------------ | ------------------------------------------------------ | ---------------------------------------------------- |
| **触发方式** | 在接收到每个字节时触发                                 | 当接收到指定数量的字节后触发                         |
| **使用场景** | 适用于逐字节接收，适合接收流式数据或动态长度的数据包。 | 适用于接收固定长度的数据包，通常用于高效的批量接收。 |
| **回调参数** | 无额外参数，只处理一个字节数据                         | 有 `Size` 参数，表示接收到的数据字节数               |
| **接收模式** | 单字节接收，适合较小数据量                             | 多字节接收，适合较大数据量或有数据包长度限制的情况   |
| **函数调用** | `HAL_UART_Receive_IT()` 继续接收字节                   | `HAL_UARTEx_ReceiveEvent_IT()` 继续接收指定数量字节  |
| **适用场景** | 实时数据流、连续的字符接收                             | 数据包或事件驱动的接收                               |

### **总结：**
- **`HAL_UART_RxCpltCallback`**：当启用 UART 中断并接收到一个字节时，触发此回调。适合逐字节接收数据。
- **`HAL_UARTEx_RxEventCallback`**：当启用接收事件并接收到指定数量的字节时，触发此回调。适合批量接收特定数量的数据。

选择哪种回调函数取决于具体的应用需求。如果你处理的是数据流或者动态长度的数据，使用 `HAL_UART_RxCpltCallback`。如果你处理的是固定长度的数据包，使用 `HAL_UARTEx_RxEventCallback` 会更加高效。
