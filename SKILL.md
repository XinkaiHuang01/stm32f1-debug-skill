---
name: stm32f1-debug
description: Debug STM32F1 projects that use Keil MDK, ARM Compiler 5, Standard Peripheral Library, and the stm32f1-dev project structure. Trigger this skill when the user reports STM32F1 crashes, HardFault, no output, peripheral failure, interrupt problems, serial log anomalies, Keil build errors, ST-Link/J-Link/OpenOCD debugging, or asks for root-cause analysis. Use stm32f1-dev rules whenever debugging requires code, module, uvprojx, or compile_flags changes.
---

# STM32F1 调试指南

本 Skill 专用于调试 `STM32F1 + Keil MDK + ARM Compiler 5 (AC5) + 标准外设库` 工程。它不切换到 HAL、LL、CubeMX 或 CMake 工作流。

## 1. 适用边界

- 工程结构遵循 `stm32f1-dev`：`User/`、`APP/`、`Lib/`、`compile_flags.txt`、`User/工程名.uvprojx`。
- 代码使用 Standard Peripheral Library，禁止把问题修复成 HAL/LL 写法。
- 需要修改工程结构、模块、`.uvprojx` 或 `compile_flags.txt` 时，必须遵守 `stm32f1-dev` 的脚本注入、目录结构、编码规范和 Keil 编译验证规则。
- 串口工具、Keil 调试器、ST-Link/J-Link、OpenOCD、STM32_Programmer_CLI 都是可选后端；不要强制用户安装某个串口 GUI 工具。

## 2. 调试总流程

必须按以下顺序推进：

```text
问题理解 → 工程与代码研读 → 复现/证据计划 → 选择调试手段 → 添加最小诊断 → Keil 编译验证 → 烧录/运行观察 → 根因分析 → 修复 → 再验证 → 汇报
```

不要先改代码再问现象。不要只看报错最后一行就下结论。

## 3. 问题理解清单

开始调试前，先收集这些信息；用户已经提供的不要重复追问：

- 芯片完整型号，如 `STM32F103C8T6`、`STM32F103RCT6`、`STM32F103ZET6`。
- 工程路径、Keil 工程文件名、是否能打开 `.uvprojx`。
- 现象：无法编译、无法烧录、上电无反应、HardFault、串口无输出、外设不工作、偶发异常等。
- 复现条件：稳定复现还是偶发，最近改过哪些文件。
- 硬件信息：开发板/最小系统、HSE 频率、供电、调试器、串口接线、外设引脚。
- 可用工具：Keil GUI、`UV4.exe`、ST-Link/J-Link、OpenOCD、串口助手、逻辑分析仪。

只有缺少“无法安全推断且会改变调试路径”的信息时才阻断等待，例如不知道工程路径、芯片型号、真实引脚或调试器类型。

## 4. 工程研读范围

调试前必须阅读相关文件并建立调用链：

- `User/main.c` 和用户主循环。
- `User/工程名.uvprojx` 中的源文件列表、IncludePath、宏定义、启动文件。
- `compile_flags.txt` 中的 include 路径与宏定义。
- `APP/模块名/*.c`、`APP/模块名/*.h`。
- `Lib/Core/stm32f10x_it.c`、`stm32f10x_it.h`、`startup_stm32f10x_*.s`。
- 涉及外设的标准库初始化代码，例如 `GPIO_Init`、`USART_Init`、`TIM_TimeBaseInit`、`EXTI_Init`、`NVIC_Init`。

重点核查：
- 初始化顺序是否正确：时钟 → GPIO 复用/模式 → 外设参数 → 中断/NVIC → 使能外设。
- `.uvprojx` 是否漏加 `.c`，`compile_flags.txt` 是否漏 include path。
- 启动文件是否匹配芯片容量等级，例如 C8T6 常用 `startup_stm32f10x_md.s`。
- 宏是否匹配，例如 `STM32F10X_MD`、`USE_STDPERIPH_DRIVER`。
- ISR 名称是否与启动文件一致，例如 `USART1_IRQHandler`、`TIM3_IRQHandler`。

## 5. 调试手段选择

### 方案 A：Keil 编译日志优先

适用：编译失败、链接失败、模块无法找到、符号未定义。

处理顺序：
1. 使用 Keil CLI 或用户提供的日志读取 `build_log.txt`。
2. 优先修复由当前修改引入的问题，例如漏 include、漏 `.c`、函数声明不一致、ISR 重名。
3. 修改 `.uvprojx` 时优先调用 `stm32f1-dev` 绑定的 `assets/scripts/add_module.py`。
4. 每次修复后重新编译，直到 `0 Error(s)` 或明确剩余问题不是本次修改导致。

### 方案 B：串口日志

适用：程序能运行但行为异常、外设状态不明、时序问题、协议问题。

要求：
- 优先复用工程中已有 USART 模块；没有时按 `stm32f1-dev` 的模块规则创建或复用。
- 插桩要短小，格式统一：

```c
printf("[DBG][USART1] sr=0x%04X dr=0x%04X\r\n", USART1->SR, USART1->DR);
printf("[ERR][KEY] exti_pending=%u tick=%lu\r\n", pending, tick_ms);
```

- 不要在高频中断里大量 `printf`。ISR 中只置位标志、记录少量寄存器快照或递增计数，主循环中输出。
- 串口引脚、波特率和占用情况必须向用户确认或明确声明默认值。

### 方案 C：ST-Link/J-Link/OpenOCD 寄存器检查

适用：HardFault、死机、上电无输出、串口不可用、外设寄存器疑似配置错误。

常用 OpenOCD 检查：

```bash
openocd -f interface/stlink.cfg -f target/stm32f1x.cfg \
    -c "init" -c "halt" -c "reg" -c "shutdown"
```

重点读取：
- CPU：`r0-r15`、`pc`、`lr`、`msp`、`psp`、`xPSR`。
- RCC：时钟使能和时钟源。
- GPIO：`CRL/CRH/IDR/ODR/BSRR`。
- USART：`SR/DR/BRR/CR1/CR2/CR3`。
- TIM：`CR1/PSC/ARR/CNT/SR/DIER/CCMR/CCER`。
- EXTI/NVIC：挂起位、使能位、优先级。

读取寄存器前先确认芯片型号和目标配置，不要把 F4/L4 地址或 HAL 寄存器名套到 F1。

### 方案 D：HardFault 定位

适用：进入 `HardFault_Handler`、PC 跑飞、上电后立即死机。

步骤：
1. 确认 `HardFault_Handler` 是否在 `stm32f10x_it.c` 中被用户改写。
2. 读取 `PC`、`LR`、`MSP`、`PSP`、`xPSR`。
3. 使用 Keil 输出的 `.map`、`.axf` 或反汇编信息反查地址。
4. 判断常见根因：
   - 函数指针或中断向量错误。
   - 栈溢出。
   - 中断函数名与启动文件不匹配。
   - 访问未初始化外设寄存器或空指针。
   - 烧录了错误芯片容量/启动文件的工程。

修复时不要只扩大栈；必须说明为什么栈会溢出或 PC 为什么跑飞。

## 6. 外设专项核查

### USART

- APB2/APB1 时钟是否开启：USART1 在 APB2，USART2/3 在 APB1。
- GPIO 模式是否正确：TX 复用推挽，RX 浮空输入或上拉输入。
- 波特率是否与串口工具一致。
- `USART_IT_RXNE` 与 NVIC 是否同时配置。
- `USARTx_IRQHandler` 名称是否匹配启动文件。

### GPIO/LED

- GPIO 时钟是否开启。
- F1 的 CRL/CRH 配置位是否对应正确 pin。
- 板载 LED 是否低电平点亮。
- 引脚是否被 JTAG/SWD 或其他外设占用。

### KEY/EXTI

- 必须使用 EXTI 捕获，不能改成主循环死轮询。
- AFIO 时钟是否开启。
- `GPIO_EXTILineConfig` 是否匹配端口和 pin。
- EXTI line、IRQChannel、ISR 名称是否一致。
- 消抖应放在主循环/定时节拍中处理，ISR 只记录事件和时间戳。

### TIM/PWM

- APB1/APB2 定时器时钟是否开启。
- PSC/ARR/CCR 计算是否符合目标频率。
- PWM 引脚是否配置为复用推挽。
- 中断标志是否在 ISR 中清除。

### OLED/I2C 模拟

- 屏幕尺寸是否为常见 128x64 SSD1306。
- SCL/SDA 引脚是否与驱动宏一致。
- 是否需要上拉电阻。
- 延时函数是否已初始化。

## 7. 修复规则

- 修复要最小化，先解决证据指向的问题，不做无关重构。
- 修改代码、模块或工程配置后，必须执行 Keil CLI 编译验证。
- 如果添加新模块，必须遵守 `stm32f1-dev`：`APP/模块名/模块名.c`、`模块名.h`、调用 `add_module.py` 注入 `.uvprojx` 和 `compile_flags.txt`。
- 不要删除用户代码或模块；确实需要删除时必须先询问。
- 不要把标准库工程改成 HAL/LL。

## 8. 汇报格式

调试完成后按以下结构汇报：

```text
现象：
证据：
直接原因：
根因：
修改：
验证：
仍需用户确认：
```

如果无法完成硬件侧验证，要明确说明缺少的工具或设备状态，例如没有 Keil/Windows 环境、没有 ST-Link、没有串口连接。

每次回复最后必须附加这句话：

```text
已按照 stm32f1-debug 处理
```
