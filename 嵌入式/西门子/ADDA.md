# ADDA模块

   

好的，非常乐意作为专家指导你，并把你当作完全的初学者来对待。我们将基于你提供的笔记，一步步地完善和扩展，使其内容更加详尽和完备。

---

## 🚀 1. 走进 AD/DA 的奇妙世界

欢迎回来，未来的嵌入式高手！我们已经掌握了如何让单片机通过 UART 与外界“交流”。但是，现实世界充满了连续变化的模拟信号，比如温度、光线强度、声音大小，甚至我们身体的心跳和脑电波等等。这些信号的特点是它们在时间和幅值上都是连续变化的，理论上可以有无限多个中间值。然而，单片机内部处理的却是离散的数字信号，它们只能表示有限的、预定义的值（通常是二进制的0和1）。那么，如何让这两种截然不同的信号体系互相理解，实现单片机对物理世界的感知与控制呢？

这时，**ADC (Analog-to-Digital Converter, 模数转换器)** 和 **DAC (Digital-to-Analog Converter, 数模转换器)** 就派上用场了！它们就像是两种语言之间的“翻译官”，搭建起模拟世界与数字世界沟通的桥梁。

* **ADC：** 就像一位将“模拟语言”翻译成“数字语言”的翻译官。它将现实世界的模拟信号（例如，由传感器采集到的连续变化的电压信号）转换为单片机能够理解和处理的离散的数字信号。例如，一个温度传感器输出的模拟电压，通过 ADC 转换后，单片机就能得到一个代表当前温度的数字值。
* **DAC：** 则反过来，它将单片机内部生成的数字指令或数字信号，翻译成模拟世界的电压或电流信号。这些模拟信号可以用来精确控制各种模拟器件，比如驱动扬声器发出不同音高的声音，控制电机的转速，调节 LED 灯的亮度，或者生成特定的波形等。

在物联网 (IoT)、工业控制、医疗设备、智能家居等众多嵌入式应用中，ADC 和 DAC 扮演着核心角色。它们使得单片机能够从传感器获取环境信息，并通过执行器与物理世界互动，从而实现自动化、智能化和高精度的控制。

本教程将带你深入探索 AD/DA 的基本原理和使用方法，首先我们将从最简单、最直观的 ADC 读取方式——轮询法开始。

## 💡 2. ADC 基础概念快速入门

在开始编程之前，理解几个 ADC 的核心概念至关重要。这些概念是理解 ADC 工作原理、选择合适的 ADC 以及正确配置和使用它的基础。

### 2.1 模拟 vs. 数字

为了更好地理解 ADC 的作用，我们再次强化一下模拟信号与数字信号的区别：

* **模拟 (Analog):** 想象一下调节老式收音机的音量旋钮。你可以将音量从无声到最大声之间进行平滑、连续的调节，理论上可以有无限多个细微的音量值。现实世界的物理量，如温度、光线强度、压力、声音、湿度等，大多是模拟的，它们在给定范围内可以呈现任意值。
* **数字 (Digital):** 想象一下按计算器的数字键。你只能按下特定的、离散的数字（0, 1, 2...9）。计算机和单片机处理的就是数字信号，这些信号由有限的、离散的状态（通常是二进制的0和1）组成。

ADC 的核心任务就是把连续变化的模拟信号，通过“采样”和“量化”两个步骤，转换为有限的、离散的数字值。

### 2.2 分辨率 (Resolution)

分辨率是衡量 ADC 性能的关键指标之一，它决定了 ADC 能够将模拟电压“切”成多少个离散的数字级别，也就是它能区分多么细微的电压变化。分辨率通常用“位” (bits) 来表示。

例如：

* 一个 **8 位的 ADC**，能表示 $2^8 = 256$ 个不同的数字级别。
* 一个 **10 位的 ADC**，能表示 $2^{10} = 1024$ 个不同的数字级别。
* 一个 **12 位的 ADC**（STM32 微控制器中常见），能表示 $2^{12} = 4096$ 个不同的数字级别。

分辨率越高，ADC 能够区分的最小电压变化就越小，从而测量越精确。这个最小可分辨电压变化通常被称为 **LSB (Least Significant Bit) 值**。

计算 LSB 值：
$\text{LSB} = \frac{V_{ref}}{2^{\text{Resolution}}}$

如果参考电压 $V_{ref}$ 是 3.3V，对于一个 12 位的 ADC：
$\text{LSB} = \frac{3.3V}{2^{12}} = \frac{3.3V}{4096} \approx 0.0008056V \approx 0.8056 \text{ mV}$
这意味着这个 12 位 ADC 能够分辨大约 0.8mV 的电压变化。

**选择分辨率的考量：**

* **精度：** 分辨率越高，测量精度越高。
* **转换速度：** 通常情况下，分辨率越高的 ADC，其完成一次转换所需的时间可能越长，导致转换速度相对较慢。
* **成本：** 高分辨率的 ADC 通常会增加硬件成本。
* **数据量：** 高分辨率会产生更大的数字数据量，可能对存储和传输带宽提出更高要求。

因此，在实际应用中，我们需要根据传感器精度要求、系统响应速度和成本预算来选择合适分辨率的 ADC。

### 2.3 参考电压 (Reference Voltage, Vref)

参考电压是 ADC 进行模数转换的“标尺”或“量程”。它定义了 ADC 能够转换的模拟电压的上限和下限（通常下限是地线 GND 或 Vref-）。输入的模拟电压必须在这个参考电压范围内，否则转换结果将不准确或饱和。

ADC 输出的数字值通常与输入电压 $V_{in}$ 的关系是：
$\text{Digital Value} = \frac{\text{Analog Input Voltage}}{V_{ref}} \times (2^{\text{Resolution}} - 1)$
其中，$V_{ref}$ 是参考电压的跨度（Vref+ - Vref-）。如果 Vref- 为 0V (GND)，则 $V_{ref}$ 就是 Vref+ 的电压值。

在许多 STM32 单片机中，参考电压的来源可以是：

* **VDDA (模拟电源电压):** 通常与数字电源 VDD 相连，例如 3.3V。这是最常见的默认配置，但 VDDA 的稳定性会直接影响 ADC 的精度。
* **Vref+ / Vref- 引脚:** 一些 STM32 系列提供独立的 Vref+ 和 Vref- 引脚，允许外部连接一个更稳定、更精确的参考电压源。这对于需要极高测量精度的应用非常有用。
* **内部参考电压 (VREFINT):** STM32 芯片内部通常集成了一个稳定的、独立于供电电压的内部参考电压源（例如约 1.2V）。这个内部参考电压可以作为 ADC 的一个输入通道，用于测量 VDDA 的实际电压，从而进行更精确的电压计算，或者在外部参考电压不可用时作为参考源。它的值在芯片出厂时通常会被校准并存储在指定地址，方便程序读取使用。

**重要性：** 精确、稳定的参考电压对于准确的 ADC 转换至关重要。如果参考电压波动，即使输入电压不变，转换出的数字值也会变化，导致测量误差。

### 2.4 采样率 (Sampling Rate)

采样率表示 ADC 每秒钟进行多少次模数转换。单位通常是 SPS (Samples Per Second) 或 Hz。

**奈奎斯特采样定理 (Nyquist-Shannon Sampling Theorem):**
这是数字信号处理领域的一个基本原理，它指出为了无失真地从离散样本中完全还原原始模拟信号，采样率 $f_s$ 必须至少是被测模拟信号最高频率分量 $f_{max}$ 的两倍，即：
$f_s \ge 2 \times f_{max}$
这个最低采样率 $2 \times f_{max}$ 被称为**奈奎斯特频率 (Nyquist Frequency)**。

**混叠 (Aliasing):**
如果采样率低于奈奎斯特频率（即 $f_s < 2 \times f_{max}$），就会发生混叠现象。混叠会导致高频信号在数字化后被错误地解释为较低频率的信号，从而严重失真，无法还原原始波形。例如，如果一个 100Hz 的信号以 150Hz 的采样率进行采样，原始信号将无法被正确还原，采样点会形成一个错误的低频波形。为了避免混叠，通常在 ADC 之前会使用**抗混叠滤波器 (Anti-aliasing Filter)**，它是一个低通滤波器，用于滤除高于奈奎斯特频率的信号分量。

**选择采样率的考量：**

* **信号特性：** 根据被测模拟信号的最高频率来确定最小采样率。
* **数据吞吐量：** 高采样率会产生大量数据，可能需要更快的处理速度、更大的存储空间或更高的通信带宽。
* **转换时间：** STM32 ADC 的总转换时间受ADC时钟、采样时间 (Sampling Time) 和分辨率等因素影响。采样时间是指 ADC 内部对模拟信号进行采样的时长，通常以 ADC 时钟周期数表示。采样时间越长，信号被采集得越稳定，但总转换时间也越长。为了达到所需的采样率，需要合理配置这些参数。

## 🔌 3. 硬件连接：捕捉模拟信号

将模拟信号正确连接到 ADC 输入引脚是成功进行模数转换的第一步。错误的连接可能导致测量不准确，甚至损坏微控制器。

1. **找到 ADC 输入引脚：**

   * 在你的 STM32 开发板原理图或数据手册中，查找标有 `ADC_INx` 或与 ADC 功能相关的 GPIO 引脚。这些引脚通常标记为 `PAx`, `PBx`, `PCx` 等，并且在 STM32CubeMX 中可以配置为 ADC 的输入通道（如 `ADC1_IN0`, `ADC1_IN11`）。
   * **重要提示：** 并非所有 GPIO 引脚都可以用作 ADC 输入。务必查阅具体型号的 STM32 数据手册中“引脚定义”部分，确认哪些引脚具有模拟输入功能。
   * **引脚状态：** 将 ADC 输入引脚配置为**模拟 (Analog)** 模式，这样可以禁用数字输入/输出功能，减少噪声干扰。

2. **连接模拟信号源：**

   * 将你的模拟信号源（比如电位器中间抽头、温度传感器输出引脚、光敏电阻与固定电阻分压电路的输出端）连接到选定的 ADC 输入引脚。
   * **电压范围：** 输入到 ADC 引脚的模拟电压绝对不能超过其允许的最大范围。对于大多数 STM32 MCU，这个范围通常是 0V 到 `VDDA` 或 `Vref+`。超出此范围可能导致 ADC 损坏或永久性故障！务必在连接前确认信号源的输出电压范围。
   * 如果信号源电压超出 ADC 的输入范围，需要使用分压电阻网络、电平转换电路或运算放大器进行信号调理，确保电压落在 ADC 的安全输入范围之内。

3. **连接地线 (GND)：**

   * **共地是基础：** 确保模拟信号源的地线 (GND) 与 STM32 开发板的地线 (GND) 之间有可靠的电气连接。这是保证测量准确和电路正常工作的最基本要求。如果地线不共用，会产生**共模噪声**和**地电位差**，导致测量值严重偏离真实值。
   * **模拟地与数字地：** 许多微控制器（包括 STM32）都有独立的模拟地 (VSSA) 和数字地 (VSS) 引脚。为了获得最佳的 ADC 性能，建议在 PCB 设计中将模拟地和数字地进行星形接地，并在靠近 ADC 处进行单点连接，以最小化数字噪声对模拟电路的影响。

4. **（可选/推荐）连接 Vref 和电源滤波：**

   * **Vref 连接：** 确保 ADC 的参考电压引脚 (`Vref+` 或 `VDDA`) 连接到稳定、精确的参考电压源。通常，开发板上的 `3.3V` 或专门的参考电压芯片可以作为 `Vref+`。
   * **电源滤波：** ADC 的性能非常容易受到电源噪声的影响。在 `VDDA` 和 `VSSA` (或 `Vref+` 和 `Vref-`) 引脚附近放置**高频旁路电容**（例如 0.1uF）和**低频储能电容**（例如 10uF），可以有效地滤除电源噪声，提供一个更干净、稳定的模拟电源和参考电压，从而显著提高 ADC 的测量精度。

5. **输入阻抗与外部缓冲 (Input Impedance and External Buffering):**

   * STM32 ADC 内部通常采用逐次逼近型 (SAR) 架构。在采样阶段，ADC 内部的采样电容会连接到输入引脚，并进行充电。为了使采样电容在有限的采样时间内充分充电到输入电压，要求信号源的输出阻抗较低。
   * 如果信号源的输出阻抗较高（例如，超过几十 kΩ），或者 ADC 的采样时间设置得太短，采样电容可能无法在采样结束前完全充电，导致转换结果不准确，产生**增益误差**和**建立时间误差**。
   * **解决方案：**

     * **降低源阻抗：** 尽可能使用低输出阻抗的传感器或信号调理电路。
     * **增加采样时间：** 在 CubeMX 或代码中适当增加 ADC 通道的采样时间，给采样电容留出足够的充电时间。
     * **添加外部缓冲器：** 对于高阻抗信号源（如某些传感器），或需要高精度、高速采样的应用，建议在 ADC 输入前添加一个**运算放大器 (Op-Amp) 作为电压跟随器或缓冲器**。运算放大器具有极高的输入阻抗和极低的输出阻抗，可以有效隔离高阻抗信号源与 ADC 输入，确保采样电容能够快速准确地充电。

**总结：** 正确的硬件连接和信号调理是 ADC 测量精度的基石。务必仔细阅读微控制器的数据手册，并遵循良好的模拟电路设计实践。

## 💻 4. ADC 轮询法：最直接的读取方式

ADC 配置完成后（通常通过 STM32CubeMX 生成初始化代码），我们如何获取转换结果呢？最简单直接的方法就是**轮询法 (Polling)**。

设想一个场景：你要去楼下信箱取信。

* 你走到信箱旁，投入了一张明信片请求寄信 (这相当于调用 `HAL_ADC_Start(&hadc1);` - 启动一次 ADC 转换)。
* 你站在那里，不离开，一直盯着信箱口，等待邮递员把信投进去 (这相当于调用 `HAL_ADC_PollForConversion(&hadc1, timeout);` - 循环检查 ADC 转换完成标志位，直到转换完成或等待超时)。
* 当邮递员投完信后，你立刻打开信箱，取出信件 (`adc_val = HAL_ADC_GetValue(&hadc1);` - 读取转换结果)。

这种方式的特点是：**简单、直接，但在等待转换完成期间，CPU 会一直忙于检查状态，不能执行其他任何任务，处于“阻塞”状态。** 如果 ADC 转换时间较长，或者你需要频繁读取 ADC，CPU 的大部分时间将被浪费在等待上，导致系统效率低下。然而，在对实时性要求不高、ADC 转换速度远快于 CPU 处理能力或简单验证功能的场景下，轮询法仍不失为一种快速实现的方法。

### 4.1 "守株待兔"：代码实现

以下代码（通常放在你的应用层文件，如 `adc_app.c` 中）演示了如何使用轮询方式读取 ADC 值：

```c
#include "main.h" // 包含 CubeMX 生成的头文件，通常包含 ADC_HandleTypeDef 声明
// 如果有自定义的打印函数，也在此处包含
// #include "my_printf.h" 

// 定义外部 ADC 句柄
extern ADC_HandleTypeDef hadc1; // hadc1 是你的 ADC 句柄，由 CubeMX 在 main.c 中定义并初始化

// 用于存储 ADC 转换结果的全局变量
__IO uint32_t adc_val; // 原始数字读数
__IO float voltage;    // 转换后的实际电压值

/**
  * @brief  使用轮询方式读取 ADC 值
  * @param  None
  * @retval None
  */
void adc_read_by_polling(void) 
{
    // 1. 启动 ADC 转换
    // 此函数通知 ADC 硬件开始一次模数转换过程。
    // 它会设置 ADC_CR2 寄存器中的 ADSTART 位。
    // 如果 ADC 配置为单次转换模式，每次需要读取时都需要调用此函数。
    // 如果是连续转换模式，调用一次后 ADC 会自动连续转换，直到被停止。
    HAL_ADC_Start(&hadc1); 

    // 2. 等待转换完成 (阻塞式)
    //    此函数会不断检查 ADC 状态寄存器中的“转换完成”标志位 (EOC - End Of Conversion)。
    //    如果标志位被硬件置位（表示转换完成），函数返回 HAL_OK。
    //    如果超过了设定的超时时间 (1000ms，即 1 秒) 标志位还没置位，就返回 HAL_TIMEOUT。
    //    注意：这是一个阻塞函数，在等待期间，CPU 会被“卡住”在这里，反复执行一个循环检查。
    if (HAL_ADC_PollForConversion(&hadc1, 1000) == HAL_OK) 
    {
        // 3. 转换成功，读取数字结果
        //    如果上一步返回 HAL_OK，表示转换已完成，可以安全地从 ADC 数据寄存器中读取转换后的数字值。
        //    对于 12 位 ADC，这个值通常在 0 到 4095 之间（即 0 到 2^12 - 1）。
        adc_val = HAL_ADC_GetValue(&hadc1);

        // 4. (可选) 将数字值转换为实际电压值
        //    假设 Vref = 3.3V (VDDA)，分辨率为 12 位 (2^12 = 4096 个级别)。
        //    转换公式： 实际电压 = 数字值 * (Vref / (2^分辨率 - 1))
        //    这里使用 4095.0f 是因为 4095 代表了 Vref 的满量程值。
        //    (4096个级别，但最大值为4095，因为从0开始计数)
        //    使用浮点数进行计算以保留精度。
        voltage = (float)adc_val * 3.3f / 4095.0f; // 更精确的计算应使用 4095.0f

        // (这里可以加入你对 voltage 或 adc_val 的处理逻辑)
        // 例如：通过 UART 打印结果
        // my_printf(&huart1, "ADC Value: %lu, Voltage: %.2fV\n", adc_val, voltage);

    } 
    else 
    {
        // 转换超时或出错处理
        // 例如：通过 UART 打印错误信息
        // my_printf(&huart1, "ADC Poll Timeout or Error!\n");
        // 这里可以添加错误日志、状态指示或重试逻辑
    }
    
    // 5. （重要）根据 ADC 配置决定是否需要停止 ADC
    //    - 如果 ADC 在 CubeMX 中配置为“单次转换模式 (Single Conversion Mode)”，
    //      ADC 完成一次转换后会自动停止，通常不需要手动调用 HAL_ADC_Stop()。
    //    - 如果配置为“连续转换模式 (Continuous Conversion Mode)”，
    //      调用 HAL_ADC_Start() 后 ADC 会不停地进行转换。在这种情况下，
    //      如果你只希望读取一次，或者在特定时刻停止，就需要调用 HAL_ADC_Stop()。
    //      [26, 31, 32]
    //      对于轮询法，如果是在一个循环中不断读取，且每次都调用 Start，那么一般不需要 Stop。
    //      但如果只希望在特定事件发生时转换一次， then stop it.
    // HAL_ADC_Stop(&hadc1); // 根据你的 CubeMX 配置和应用逻辑决定是否需要
}
```

**逻辑分解：**

* `HAL_ADC_Start(&hadc1);`: 这是启动 ADC 转换的命令。它将 ADC 硬件设置为开始一次模数转换，将模拟输入转换为数字值。对于单次转换模式，每次需要新的转换结果时都必须调用此函数。
* `HAL_ADC_PollForConversion(&hadc1, 1000);`: 这个函数是轮询的核心。它会持续检查 ADC 的状态寄存器，直到 `EOC` (End Of Conversion) 标志被硬件设置，表示转换完成。`1000` 是一个超时参数，单位是毫秒。如果 ADC 在 1000ms 内没有完成转换，函数将返回 `HAL_TIMEOUT`。此函数是**阻塞的**，意味着在等待期间，CPU 不会执行任何其他指令，直到转换完成或超时。
* `adc_val = HAL_ADC_GetValue(&hadc1);`: 一旦 `HAL_ADC_PollForConversion` 返回 `HAL_OK`，就可以调用此函数从 ADC 数据寄存器 (DR) 中读取已经完成转换的数字值。这个值是 0 到 $2^{\text{Resolution}}-1$ 之间的一个整数。
* **电压计算**: `voltage = (float)adc_val * 3.3f / 4095.0f;` 这是将 ADC 的原始数字值转换为实际模拟电压的公式。

  * `adc_val` 是 ADC 读取到的数字值。
  * `3.3f` 是你假设的参考电压 $V_{ref}$（例如，`VDDA`）。
  * `4095.0f` 是对于 12 位 ADC 的满量程数字值 ($2^{12}-1$)。这里使用 `4095.0f` 而不是 `4096.0f` 是因为数字值是从 0 开始到 4095，共 4096 个级别。因此，最大数字值 4095 对应于 $V_{ref}$。
  * 使用 `(float)` 进行类型转换和 `f` 后缀确保进行浮点运算，以获得精确的电压值。
* `HAL_ADC_Stop(&hadc1);` (可能需要): 如前所述，这取决于你的 ADC 配置。如果 ADC 在 CubeMX 中被配置为**连续转换模式** (Continuous Conversion Mode)，那么在 `HAL_ADC_Start()` 被调用后，ADC 会自动连续地进行转换，直到你明确调用 `HAL_ADC_Stop()` 来停止它。如果配置为**单次转换模式** (Single Conversion Mode)，则 ADC 完成一次转换后会自动停止，无需手动停止。对于轮询场景，如果只是希望在需要时进行一次转换，那么每次调用 `HAL_ADC_Start()` 后，可以根据实际情况决定是否调用 `HAL_ADC_Stop()`。在大多数单次轮询读取的例子中，如果配置为单次模式，则不需要显式停止。

**ADC 校准 (Calibration):**
STM32 系列的 ADC 通常具备内部校准功能，可以显著提高转换精度，补偿内部电容器的充电/放电差异以及抵消内部的偏移和线性度误差。 强烈建议在系统上电后（或 ADC 初始化后）执行一次 ADC 校准。

在 HAL 库中，通常通过调用 `HAL_ADCEx_Calibration_Start()` 函数来实现。例如：

```c
HAL_ADCEx_Calibration_Start(&hadc1, ADC_SINGLE_ENDED); // 对单端模式进行校准
// 对于某些STM32型号（如H7系列），可能还需要进一步配置差分校准等
```

这个函数会自动执行校准过程，并在完成后更新 ADC 内部的校准因子。后续的 ADC 转换将自动应用这些校准因子，提高精度。

### 4.2 相关"管理员"：变量说明

* `__IO uint32_t adc_val;`

  * **"数字读数"**: 用于存储从 `HAL_ADC_GetValue` 读取到的原始数字结果。
  * `uint32_t`: 表示这是一个无符号 32 位整数。虽然 STM32 的 ADC 结果通常是 12 位（最大 4095），但使用 `uint32_t` 可以兼容更高位数的 ADC 或存储更大数据范围，且在嵌入式系统中是常见的选择。
  * `__IO` (或者 `volatile`)：这是一个非常重要的关键字，特别是在嵌入式编程中。它告诉编译器，这个变量的值可能会在程序流程之外的任何时候被改变。

    * 在纯轮询模式下，`adc_val` 是由当前函数写入的，似乎没有“外部”改变。但在**中断 (Interrupt)** 或 **DMA (Direct Memory Access)** 模式下，`adc_val` 或其指向的内存可能会被中断服务程序 (ISR) 或 DMA 控制器在主程序不知情的情况下修改。
    * 如果不使用 `volatile`，编译器为了优化性能，可能会将 `adc_val` 的值缓存到 CPU 寄存器中，而不是每次都从内存中读取。这会导致主程序读取到的值是过时的，而不是最新的转换结果。
    * 简而言之，`volatile` 强制编译器在每次访问这个变量时都从内存中重新读取它的值，而不是使用寄存器中可能过时的缓存值，从而确保程序总能获取到最新的硬件状态或被其他异步事件修改的值。

* `__IO float voltage;`

  * **"模拟电压"**: 用于存储根据 `adc_val` 计算得到的实际电压值。
  * `float`: 使用浮点数类型以获得更精确的小数值表示。同样使用 `__IO` 关键字，尽管对于浮点数在不同体系结构上可能存在原子性问题，但在单核简单场景下，其作用主要是防止编译器优化。

* `extern ADC_HandleTypeDef hadc1;`

  * **"ADC 控制器"**: 这是 HAL 库中用于代表 ADC1 硬件外设的结构体句柄。
  * `ADC_HandleTypeDef` 是一个包含 ADC 外设所有配置参数和当前状态的结构体。 它通常由 STM32CubeMX 工具在 `main.c` 文件中生成并初始化（例如 `MX_ADC1_Init()` 函数），并在其他文件中通过 `extern` 关键字声明，以便在应用程序代码中进行访问和操作。
  * 所有的 ADC 操作（启动、停止、读取、校准、设置通道等）都需要通过这个句柄来完成，它将你的软件调用与底层硬件寄存器操作关联起来。

### ⚠️ 轮询法的局限性

轮询方式虽然简单易懂，但它在实际应用中存在显著的局限性：

1. **高 CPU 占用率 (CPU Blocking):** 轮询法在等待 ADC 转换完成期间会一直占用 CPU 资源。这意味着 CPU 无法执行任何其他任务，直到转换结束。这对于需要处理多个任务（如通信、控制算法、用户界面刷新等）的实时嵌入式系统来说是不可接受的。
2. **效率低下:** 如果 ADC 转换时间较长，或者你需要以较高的频率进行 ADC 读取，CPU 大部分时间都会浪费在空等上，严重降低了系统的整体效率和响应速度。
3. **不适用于高频率信号采样:** 对于需要捕捉快速变化的模拟信号的应用，轮询法很难保证固定的采样间隔，因为每次转换完成时间可能略有波动，且 CPU 还需要时间进行其他处理。这会导致采样不均匀，影响信号还原质量。
4. **实时性差:** 无法及时响应其他优先级更高的事件。在等待 ADC 转换时，即使有其他重要的中断事件发生，CPU 也无法立即处理。

**何时适用轮询法？**

* 对实时性要求极低，或者 ADC 转换频率非常低的简单应用。
* 系统 CPU 负载轻，有足够空闲时间等待 ADC 转换。
* 初期开发和功能验证阶段，作为快速调试和测试的手段。

**更优的选择：**
为了克服轮询法的局限性，STM32 HAL 库提供了两种更高效的 ADC 读取方式：

* **中断模式 (Interrupt Mode):** ADC 转换完成后，会触发一个中断。CPU 在转换期间可以执行其他任务，只有在中断发生时才暂停当前任务去处理 ADC 结果。这大大提高了 CPU 的利用率。
* **DMA 模式 (Direct Memory Access Mode):** DMA 控制器可以在 ADC 转换完成后，无需 CPU 介入，直接将转换结果从 ADC 数据寄存器传输到内存中的指定位置。这对于高速、连续采样以及多通道采样等场景非常高效，进一步解放了 CPU。

------



### **文件头部 (Header)**



C

```
#include "dac_app.h"
#include "math.h"
#include "string.h"
```

- `#include "dac_app.h"`: 包含与这个 `.c` 文件配对的头文件。头文件（`.h`）通常包含了**函数声明**、**宏定义**和**类型定义**。这样做的好处是，其他 `.c` 文件如果想使用这个模块提供的功能（比如 `dac_app_set_frequency`），只需要 `#include "dac_app.h"` 即可，而不需要关心具体的实现。这是模块化编程的基础。
- `#include "math.h"`: 包含C语言的标准数学库。因为我们要生成正弦波 (`sinf`)，所以必须包含这个库。`sinf` 是 `sin` 的单精度浮点数版本，在没有硬件FPU（浮点运算单元）或FPU性能不高的MCU上，通常比双精度的 `sin` 更快。
- `#include "string.h"`: 包含C语言的标准字符串处理库。虽然在这份代码里看似没有直接使用 `strcpy`, `strlen` 等函数，但包含它可能是为了某些HAL库的内部依赖，或者开发者预留的。在嵌入式开发中，为了内存操作（如 `memcpy`, `memset`）也常常包含它。

C

```
// --- Copyright ---
// Copyright (c) 2024 MiCu Electronics Studio. All rights reserved.
```

- 这是一段注释，声明了代码的版权信息。这是一个非常好的编程习惯，表明了代码的归属和使用条款。

------



### **外部 HAL 句柄声明 (External HAL Handles)**



C

```
extern DAC_HandleTypeDef DAC_HANDLE;
extern TIM_HandleTypeDef DAC_TIMER_HANDLE;
extern DMA_HandleTypeDef DAC_DMA_HANDLE;
#if ADC_DAC_SYNC_ENABLE
extern TIM_HandleTypeDef ADC_SYNC_TIMER_HANDLE;
#endif
```

- `extern`: 关键字，告诉编译器：“我接下来要说的这些变量，并不是在这里创建的，它们是在其他某个地方（通常是 `main.c`）被创建和初始化的。请相信我，链接的时候你就能找到它们了。”
- `DAC_HandleTypeDef DAC_HANDLE;`: 声明一个名为 `DAC_HANDLE` 的变量，它的类型是 `DAC_HandleTypeDef`。这个结构体变量里面“装”着控制DAC外设的所有信息（比如，用的是哪个通道，对齐方式是什么等等）。`DAC_HANDLE` 只是一个占位符，你实际的名字可能是在CubeMX里配置的 `hdac`。
- `TIM_HandleTypeDef DAC_TIMER_HANDLE;`: 同理，这是控制 **触发DAC** 的那个定时器（我们的“导演”）的句柄。
- `DMA_HandleTypeDef DAC_DMA_HANDLE;`: 这是控制 **为DAC搬运数据** 的那个DMA通道（我们的“助理”）的句柄。
- `#if ADC_DAC_SYNC_ENABLE ... #endif`: 这是一个 **条件编译** 指令。如果 `ADC_DAC_SYNC_ENABLE`这个宏在 `dac_app.h` 中被定义为 `1` 或者非零值，那么中间的 `extern TIM_HandleTypeDef ADC_SYNC_TIMER_HANDLE;` 就会被编译。否则，编译器会直接忽略这行代码。这样做可以让你在不需要ADC同步功能时，不把相关的代码和变量编译进去，节省了宝贵的ROM和RAM空间。

------



### **私有变量 (Private Variables)**



`static` 关键字意味着这些变量只能在当前这个 `.c` 文件内部被访问，外部无法看到，起到了“封装”和“保护”的作用。

C

```
static uint16_t waveform_buffer[WAVEFORM_SAMPLES];
```

- 定义一个无符号16位整型数组 `waveform_buffer`。这就是我们反复提到的“剧本”或“乐谱”。它的大小由宏 `WAVEFORM_SAMPLES` 决定。`uint16_t` 恰好可以存放12位DAC（0-4095）的数据。

C

```
static dac_waveform_t current_waveform = WAVEFORM_SINE;
```

- 定义一个变量 `current_waveform` 来记录当前要生成的波形类型。`dac_waveform_t` 应该是一个枚举类型（`enum`），在 `dac_app.h` 中定义，比如 `enum { WAVEFORM_SINE, WAVEFORM_SQUARE, ... }`。 `= WAVEFORM_SINE` 表示程序启动时默认生成正弦波。

C

```
static uint32_t current_frequency_hz = 1000;
```

- 记录当前波形的频率，单位是赫兹（Hz）。默认是 1000Hz (1kHz)。

C

```
static uint16_t current_peak_amplitude_mv = DAC_VREF_MV / 2;
```

- 记录当前波形的 **峰值幅度**，单位是毫伏（mV）。注意，这是“峰值”幅度，不是“峰峰值”。对于一个中心偏置的波形，它指的是波形最高点/最低点距离中心电压的差值。默认值是参考电压的一半，意味着波形将占满整个电压范围。

C

```
static uint16_t dac_amplitude_raw = DAC_MAX_VALUE / 2;
```

- 记录 `current_peak_amplitude_mv` 转换成DAC原始数字值之后的结果。程序内部直接使用这个值来计算波形，而不是每次都用 `_mv` 的值重新计算，效率更高。

C

```
static uint8_t adc_sync_enabled = ADC_DAC_SYNC_ENABLE;
static uint8_t adc_sampling_multiplier = ADC_SAMPLING_MULTIPLIER;
```

- 用变量存储ADC同步的使能状态和采样倍率。初始值直接来自宏定义，但之后可以通过API函数来动态修改。

C

```
static uint8_t zero_based_waveform = 1;
```

- 一个标志位，`1` 表示生成“基于零点”的波形（0V ~ Vp-p），`0` 表示生成“基于中点”的波形。

------



### **私有函数原型 (Private Function Prototypes)**



C

```
static void generate_waveform(void);
// ... 等等
```

- 这是C语言的函数“前向声明”。它告诉编译器：“后面会定义这些函数，如果你在定义之前看到它们被调用，别报错，它们是存在的。” 这让你可以自由安排函数在文件中的顺序，而不必非要把被调用的函数写在调用它的函数前面。

------



### **波形生成函数实现 (Waveform Generation Functions)**



这里是代码的数学核心。



#### `generate_sine`



C

```
static void generate_sine(uint16_t amp_raw)
{
    float step = 2.0f * 3.14159265f / WAVEFORM_SAMPLES;
```

- `step` 是每个采样点之间的弧度增量。一个完整的正弦波周期是 2π 弧度。我们用 `WAVEFORM_SAMPLES` 个点来描述这 2π 的周期，所以每两个点之间的角度差就是 2π/WAVEFORM_SAMPLES。

C

```
    if (zero_based_waveform)
    {
        for (uint32_t i = 0; i < WAVEFORM_SAMPLES; i++)
        {
            float val = (sinf(i * step) + 1.0f) * 0.5f; // 将-1~1映射到0~1
            int32_t dac_val = (int32_t)(val * (amp_raw * 2));
            waveform_buffer[i] = (dac_val < 0) ? 0 : ((dac_val > DAC_MAX_VALUE) ? DAC_MAX_VALUE : (uint16_t)dac_val);
        }
    }
```

- **基于零点模式**:
  - `for` 循环遍历每一个采样点。
  - `sinf(i * step)`: 计算第 `i` 个点的sin值，范围 `[-1.0, 1.0]`。
  - `+ 1.0f`: 范围变为 `[0.0, 2.0]`。
  - `* 0.5f`: 范围归一化到 `[0.0, 1.0]`。
  - `* (amp_raw * 2)`: `amp_raw` 是峰值幅度，乘以2得到峰峰值幅度。将 `[0,1]` 的范围拉伸到 `[0, 峰峰值]`。
  - 最后一行是 **钳位（Clamping）** 操作。它使用C语言的三元运算符来防止计算出的 `dac_val` 超出DAC的有效范围（0 到 `DAC_MAX_VALUE`）。这是一个非常重要的保护措施。

C

```
    else
    {
        for (uint32_t i = 0; i < WAVEFORM_SAMPLES; i++)
        {
            float val = sinf(i * step);
            int32_t dac_val = (int32_t)((val * amp_raw) + (DAC_MAX_VALUE / 2.0f));
            waveform_buffer[i] = (dac_val < 0) ? 0 : ((dac_val > DAC_MAX_VALUE) ? DAC_MAX_VALUE : (uint16_t)dac_val);
        }
    }
}
```

- **基于中点模式**:
  - `val * amp_raw`: 将 `[-1,1]` 的sin值缩放到 `[-amp_raw, +amp_raw]`。
  - `+ (DAC_MAX_VALUE / 2.0f)`: 加上一个直流偏置（中点值），将整个波形向上平移，使其围绕 `DAC_MAX_VALUE / 2` 波动。
  - 同样进行了钳位操作。



#### `generate_square` 和 `generate_triangle`



这两个函数的逻辑与 `generate_sine` 类似，只是生成波形数据的数学方法不同。

- **`generate_square`**:
  - 计算出高电平 `high_val` 和低电平 `low_val`。
  - 将 `waveform_buffer` 的前半部分全部赋值为 `high_val`。
  - 将后半部分全部赋值为 `low_val`。
- **`generate_triangle`**:
  - 计算出上升斜率 `delta_up` 和下降斜率 `delta_down`。
  - 前半周期：从 `low_val` 开始，每个点都加上 `delta_up`，线性增加到 `high_val`。
  - 后半周期：从 `high_val` 开始，每个点都减去 `delta_down`，线性减小回 `low_val`。
  - 最后几行 `waveform_buffer[...] = ...` 是为了修正浮点数计算可能带来的微小误差，确保波形的起点、顶点和终点的值是精确的。

------



### **辅助函数实现 (Helper Functions)**





#### `update_timer_frequency`



C

```
static HAL_StatusTypeDef update_timer_frequency(void)
{
    // ... 参数检查 ...
    uint64_t dac_update_freq = (uint64_t)current_frequency_hz * WAVEFORM_SAMPLES;
```

- `dac_update_freq` 是每秒钟需要更新的DAC点数（采样率）。使用 `uint64_t` 来防止两个 `uint32_t` 相乘时发生溢出。例如，如果频率是100kHz，采样点是1024，乘积就超过了32位整数的最大值。

C

```
    uint32_t timer_clk = TIMER_INPUT_CLOCK_HZ;
    uint32_t prescaler = 0;
    uint32_t arr = timer_clk / dac_update_freq - 1;
```

- 获取定时器时钟源频率（这是一个宏，需要在别处定义好）。
- 开始计算定时器参数。首先大胆假设，不需要分频（`prescaler = 0`），这样精度最高。
- 根据公式 `目标频率 = 时钟 / (ARR+1)`，反推出 `ARR = (时钟 / 目标频率) - 1`。

C

```
    if (arr > 0xFFFF)
    {
        // ... 计算合适的分频 ...
    }
```

- 如果计算出的 `arr` 超过了16位定时器寄存器能存放的最大值 `65535` (`0xFFFF`)，说明我们的目标频率太低了，必须对时钟进行分频。
- 内部的计算逻辑就是找到一个最小的整数分频系数，使得新的 `arr` 值能落在 `[1, 65535]` 的范围内。

C

```
    __HAL_TIM_SET_PRESCALER(&DAC_TIMER_HANDLE, prescaler);
    __HAL_TIM_SET_AUTORELOAD(&DAC_TIMER_HANDLE, arr);
```

- `__HAL_TIM_...`: 这是HAL库提供的宏，用于直接写定时器的寄存器。这里将计算好的预分频值和自动重装载值写入定时器。

C

```
    HAL_TIM_GenerateEvent(&DAC_TIMER_HANDLE, TIM_EVENTSOURCE_UPDATE);
```

- **关键一步！** 这行代码会产生一个软件更新事件。这个事件会立刻将我们刚刚写入的 `PSC` 和 `ARR` 值从“影子寄存器”加载到“活动寄存器”中，使新的频率设置立即生效。否则，可能要等到当前计数周期结束才会更新。

C

```
    if (adc_sync_enabled)
    {
        update_adc_timer_frequency();
    }
```

- 如果ADC同步功能是开启的，那么在更新完DAC的定时器后，要立即去更新ADC的触发定时器，以保持它们的同步关系。



#### `start_dac_dma` 和 `stop_dac_dma`



C

```
static HAL_StatusTypeDef stop_dac_dma(void)
{
    HAL_DAC_Stop_DMA(&DAC_HANDLE, DAC_CHANNEL);
    HAL_TIM_Base_Stop(&DAC_TIMER_HANDLE);
    return status1;
}
```

- `stop_dac_dma`: 先调用 `HAL_DAC_Stop_DMA` 停止DAC的DMA传输，再调用 `HAL_TIM_Base_Stop` 停止定时器。**顺序很重要**，先停止DMA请求，再停止发出请求的源头（定时器）。

C

```
static HAL_StatusTypeDef start_dac_dma(void)
{
    update_timer_frequency(); // 确保定时器频率正确
    HAL_DAC_Start_DMA(&DAC_HANDLE, DAC_CHANNEL, (uint32_t *)waveform_buffer, WAVEFORM_SAMPLES, DAC_ALIGN_12B_R);
    HAL_TIM_Base_Start(&DAC_TIMER_HANDLE);
    // ...
}
```

- `start_dac_dma`:
  1. 先调用 `update_timer_frequency` 确保定时器配置是与当前状态匹配的。
  2. 调用 `HAL_DAC_Start_DMA`，这是**启动DMA传输的核心函数**。它告诉HAL库：
     - 在 `DAC_HANDLE` 这个DAC上
     - 在 `DAC_CHANNEL` 这个通道
     - 数据源是 `waveform_buffer` 数组（注意 `(uint32_t *)` 的强制类型转换，这是HAL库API的要求）
     - 数据长度是 `WAVEFORM_SAMPLES`
     - 数据对齐方式是 `DAC_ALIGN_12B_R` (12位右对齐)
  3. 最后，调用 `HAL_TIM_Base_Start` 启动定时器，我们的“导演”开始喊“action!”，整个系统就自动运转起来了。

------



### **公共 API 函数实现 (Public API Functions)**



这些函数遵循一个固定的模式：**停机 -> 修改配置 -> 重启**。



#### `dac_app_init`



C

```
void dac_app_init(uint32_t initial_freq_hz, uint16_t initial_peak_amplitude_mv)
{
    // ... 设置初始频率和幅度变量 ...
    generate_waveform(); // 生成初始波形数据
    // ... 设置ADC同步变量 ...
    start_dac_dma(); // 启动定时器和 DMA 输出
}
```

- `init` 函数只在程序开始时调用一次。它负责设置好所有状态变量的初始值，然后调用 `generate_waveform` 第一次填充好“剧本”，最后调用 `start_dac_dma` 让整个系统运转起来。



#### `dac_app_set_waveform`



C

```
HAL_StatusTypeDef dac_app_set_waveform(dac_waveform_t type)
{
    if (stop_dac_dma() != HAL_OK) return HAL_ERROR;
    current_waveform = type;
    generate_waveform();
    return start_dac_dma();
}
```

- `set_waveform`:
  1. `stop_dac_dma()`: **先停机**。
  2. `current_waveform = type`: 修改状态变量（换剧本类型）。
  3. `generate_waveform()`: 根据新的类型，重新生成波形数据，覆盖掉旧的 `waveform_buffer`。
  4. `start_dac_dma()`: **重新开机**。因为频率没变，`start_dac_dma` 内部的 `update_timer_frequency` 实际上不会改变定时器设置，只是重新启动DMA和定时器。



#### `dac_app_set_frequency`



C

```
HAL_StatusTypeDef dac_app_set_frequency(uint32_t freq_hz)
{
    // ... 参数检查 ...
    if (stop_dac_dma() != HAL_OK) return HAL_ERROR;
    current_frequency_hz = freq_hz;
    return start_dac_dma();
}
```

- `set_frequency`:
  1. **停机**。
  2. 修改频率状态变量。
  3. **不需要** 调用 `generate_waveform()`，因为波形的“形状”没变，只是播放的“速度”变了。
  4. **重新开机**。这次 `start_dac_dma` 内部的 `update_timer_frequency` 会根据新的 `current_frequency_hz` 重新计算定时器参数，从而改变输出速度。



#### `dac_app_set_amplitude`



C

```
HAL_StatusTypeDef dac_app_set_amplitude(uint16_t peak_amplitude_mv)
{
    // ... 停机 ...
    // ... 幅度限制和检查 ...
    dac_amplitude_raw = (uint16_t)(((float)current_peak_amplitude_mv / max_amplitude_mv) * (DAC_MAX_VALUE / 2.0f));
    generate_waveform();
    return start_dac_dma();
}
```

- `set_amplitude`:
  1. **停机**。
  2. `current_peak_amplitude_mv = ...`: 更新以mV为单位的幅度变量，并做了范围限制。
  3. `dac_amplitude_raw = ...`: **核心换算**。将用户输入的、人类友好的 `mV` 单位，通过比例换算，转换成程序内部生成波形时直接使用的、机器友好的 `raw` DAC值。
  4. `generate_waveform()`: 因为幅度变了，波形数据中每个点的值都要变，所以必须重新生成。
  5. **重新开机**。
