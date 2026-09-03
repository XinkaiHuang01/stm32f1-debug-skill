# 运行时捕获方法

## 1. DWT 周期计数

适用于实现了 DWT `CYCCNT` 的 Cortex-M 内核。先核对芯片和调试配置。

```c
CoreDebug->DEMCR |= CoreDebug_DEMCR_TRCENA_Msk;
DWT->CYCCNT = 0U;
DWT->CTRL |= DWT_CTRL_CYCCNTENA_Msk;
```

使用无符号减法处理回绕：

```c
uint32_t start_cycles = DWT->CYCCNT;
/* measured work */
uint32_t elapsed_cycles = (uint32_t)(DWT->CYCCNT - start_cycles);
```

### 正确的探针

至少记录：

- 入口状态/分支编号；
- 最大周期数；
- 调用次数或超预算次数；
- 探针复位时刻；
- CPU 时钟和预算换算。

不要只保存一个全局最大值。启动初始化、停机清理和运行态可能共用同一函数；没有
入口状态的最大值会把启动慢路径误判为运行期根因。

## 2. 全速 SRAM 捕获

目标是让实时路径只做固定长度搬运，复杂分析放到主机。

```c
typedef struct {
    uint32_t sequence;
    uint16_t adc[4];
    uint16_t compare[3];
    uint8_t flags;
    uint8_t reserved;
} DebugCaptureSample_t;

_Static_assert(sizeof(DebugCaptureSample_t) == 20U,
               "capture layout changed");
```

ARM Compiler 5 不支持项目当前语言级别的 `_Static_assert` 时，使用工程已有的编译期
断言模式；不要默默假设结构大小。

### 采集合同

- 数组和完成计数器必须有可从 map 定位的符号；
- 完成计数器最后递增，必要时为 `volatile`；
- 固定样本数，满后停止写入；
- 先跳过软启动和稳定等待窗口；
- 捕获字段只包含区分假设所需数据；
- 数组放在普通 SRAM，不能占用 DMA 不可访问区；
- 计算数组大小、BSS、堆、栈和安全余量。

### 主机分析最低检查

1. 文件大小整除样本大小；
2. 首尾 `sequence` 合理；
3. 每相/每周期序号 gap；
4. ADC 位宽和有限范围；
5. PWM compare 范围；
6. fault/limit/saturation 计数；
7. 事件间隔与慢任务周期；
8. 事件前后残差，不只看事件样本本身。

## 3. 实时任务频率指纹

如果异常近似周期性，先把事件间隔换算为系统任务周期：

- 1 ms：SysTick 或前台毫秒任务；
- 10/20 ms：按键消抖或传感器任务；
- 100 ms：文本遥测/状态上报；
- 200 ms：OLED/GUI 刷新；
- 固定 PWM 相位：采样同步、死区补偿或调制边界；
- 不规则但与负载相关：电源、母线、保护或硬件连接。

随后用编译期开关执行正反向切换。频率相符只是线索，不是根因证明。

## 4. 栈和静态区覆盖

### 直接信号

- 紧邻栈底的 BSS 数组出现代码地址、栈地址或 ASCII；
- HardFault 异常栈被格式化字符串覆盖；
- 增大栈后覆盖消失且行为改变；
- map 显示目标对象正好位于栈下方。

### 正确验证

1. 从 map 记录栈区起止和邻近对象；
2. 用填充模式/高水位测量实际最深栈；
3. 覆盖最坏函数调用和中断嵌套；
4. 对大局部数组执行静态搜索或编译器 stack-usage/callgraph；
5. 提高栈后重新测量，不把“配置为 2048”写成“最坏路径已验证”。

注意 Cortex-M 异常入栈和浮点上下文会增加 MSP 使用。启用 FPU、嵌套中断、库函数
和格式化函数时必须保留余量。

## 5. HardFault 证据

临时 HardFault 处理应保存：

- MSP/PSP 选择；
- 堆叠的 R0-R3、R12、LR、PC、xPSR；
- CFSR、HFSR、MMFAR、BFAR；
- 当前状态、最近序号和关键故障计数。

ISR 中不要格式化或阻塞发送。保存到固定静态结构，停机后通过 SWD 读取。若需要
立即关断功率输出，先执行项目已有的硬件安全关断，再保存诊断。

## 6. 串口观测

串口适合低速状态，不适合无损全速波形。计算：

```text
required_bps = frames_per_second * bytes_per_frame * 10
```

8-N-1 每字节约 10 bit。若请求率接近链路容量，格式化、队列和 TXE/DMA 中断本身
可能扰动控制。关闭串口后故障仍存在，说明串口不是唯一根因；不能反过来证明串口
完全无影响。
