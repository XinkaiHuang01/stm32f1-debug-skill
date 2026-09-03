# ST-Link 与 STM32CubeProgrammer CLI

以下示例使用 PowerShell 7。先把工具和路径放入变量，不要复制机器专用绝对路径。

```powershell
$programmer = (Get-Command "STM32_Programmer_CLI.exe").Source
$projectRoot = "<project-root>"
$hex = Join-Path $projectRoot "<output.hex>"
$map = Join-Path $projectRoot "<output.map>"
```

## 1. 连接与身份

停机或上电默认安全状态下检查连接：

```powershell
& $programmer -c port=SWD
```

记录工具版本、芯片 ID、目标电压、ST-Link 固件和 SWD 频率。序列号只写临时日志，
不要提交仓库。

## 2. HOTPLUG 小块只读

读取已从新鲜 map 确认的少量 32-bit 数据：

```powershell
$address = "0x20000000"
$byteCount = 16
& $programmer -c port=SWD mode=HOTPLUG -r32 $address $byteCount
```

规则：

- `<byteCount>` 是读取字节数，输出按 32-bit word 展示；
- 地址必须来自本次链接；
- 运行中只读完成计数器、故障码等少量字段；
- 不把反复 SWD 读取当高频采样器；
- 读前、读后都记录输出是否武装。

## 3. 停机后导出 SRAM

用户通过正常路径停机后：

```powershell
$captureAddress = "0x20001000"
$captureBytes = 96000
$captureFile = Join-Path $env:TEMP "stm32-capture.bin"
& $programmer -c port=SWD mode=HOTPLUG `
    -u $captureAddress $captureBytes $captureFile
```

导出后校验文件大小、首尾序号和数据范围。高价值捕获可读两次并比较：

```powershell
Get-FileHash -Algorithm SHA256 $captureFile
```

两次内容不一致时，先排查目标是否真的停机、数组仍在被写、地址是否陈旧和 SWD
连接是否稳定。

## 4. 每次构建后重新取地址

示例：

```powershell
rg -n "capture(_count)?\s+0x|fault_count\s+0x|STACK\s+0x" $map
```

链接器会因配置、静态对象和代码变化移动 SRAM。旧地址读出以下内容时立即停止分析：

- `0x0800xxxx` 代码地址出现在样本字段；
- 序号倒退或跨越巨大；
- ADC/CCR 超出物理位宽；
- 样本结构错位；
- 数据全零但完成计数器已满。

## 5. 下载和 Verify

只有用户明确要求、目标已安全停机且文件是本次新鲜构建时：

```powershell
& $programmer -c port=SWD -w $hex -v -rst
```

必须看到：

- 文件成功解析；
- 擦除/下载完成；
- `Download verified successfully`；
- Reset 成功。

不要在功率级武装时运行带 `-rst` 的命令。下载后默认按“复位且输出安全关闭”处理，
再由用户通过正常表面启动。

## 6. 故障寄存器

Cortex-M3/M4/M7 常用 SCB 地址如下，使用前核对对应内核手册：

| 寄存器 | 地址 | 用途 |
|---|---:|---|
| CFSR | `0xE000ED28` | MemManage/BusFault/UsageFault 状态 |
| HFSR | `0xE000ED2C` | HardFault 状态 |
| MMFAR | `0xE000ED34` | MemManage fault address |
| BFAR | `0xE000ED38` | BusFault address |

读取后按有效位解释 MMFAR/BFAR。故障寄存器为 0 只能排除对应已锁存故障，不能证明
实时路径没有超时或数据破坏。

## 7. 常见失败

| 现象 | 优先检查 |
|---|---|
| `No ST-LINK detected` | USB、驱动、供电、线缆、其他工具占用 |
| 连接后立即复位 | 使用了 Normal/under-reset 而非 HOTPLUG，或看门狗运行 |
| 读值每次变化 | 目标仍在写、读非原子多字段、运行中总线扰动 |
| 大块导出乱码 | 地址陈旧、结构不一致、未停机、栈/越界覆盖 |
| Verify 通过但功能异常 | 配置、时钟、引脚、外设状态或硬件问题；Verify 只证明 Flash 字节 |
