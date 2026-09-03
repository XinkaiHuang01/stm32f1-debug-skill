# RIGOL MSO2202A-EDU USB/VISA/SCPI 采集

## 1. 适用范围

本参考用于 Windows 上通过示波器背面的 `USB DEVICE` 口连接
RIGOL MSO2202A-EDU，并用 VISA/SCPI 完成：

- 设备和驱动状态确认；
- VISA 资源枚举和 `*IDN?` 端到端验证；
- 只读查询通道、时基、触发和自动测量；
- 停止态 RAW 深存储波形导出；
- 多组长窗口验收采集；
- 保存原始字节、波形标定元数据和 SHA-256；
- 无论成功或异常都恢复示波器原设置和 `RUN` 状态。

经实物验证的基线为：

```text
USB VID:PID  1AB1:04B0
VISA 资源   USB0::0x1AB1::0x04B0::<serial>::INSTR
型号响应    RIGOL TECHNOLOGIES,MSO2202A-EDU,<serial>,<firmware>
接口        USBTMC / USB Test and Measurement Device (IVI)
```

序列号、固件版本、采样率、存储深度和量程必须在每次会话中重新查询，不得把
上述占位符或历史设备值写死。

## 2. 功率测量安全边界

1. 普通台式示波器各模拟通道的 BNC 外壳和探头地夹通常互通并接保护地。
2. 不得把普通探头的两个地夹分别接到逆变桥不同相线，也不得把地夹接到浮动桥臂
   开关节点；这可能通过示波器保护地短接功率级。
3. 线电压 `Uab/Ubc/Uca` 优先使用额定共模范围、差模范围和 CAT 等级均满足工况的
   差分探头。连接前确认正负端位置、探头衰减档、最大输入和共模范围。
4. 示波器通道 `PROBe` 倍率必须与探头物理档位一致。若探头为 `1/50`，示波器设
   `50X` 后 SCPI 返回的电压已经是换算后的实际电压，不得再次乘 50。
5. 远程控制只操作仪器采集，不得通过 SCPI、SWD 或其他软件接口绕过实体启停、
   限流、保护和快速断电路径。
6. 首次连接和改量程时保持低母线、限流和可快速断电。先确认无削顶，再做长窗口。
7. 差分探头加示波器的绝对幅值应与可信真有效值万用表同期交叉校准。未经校准的
   示波器绝对 RMS 不直接用于严格电压限值判定；THD 是比值量，但仍受探头频响
   平坦度、共模抑制和非线性影响。

## 3. 驱动与环境诊断

先做无侵入 PnP 检查：

```powershell
$device = Get-PnpDevice -PresentOnly | Where-Object {
    $_.InstanceId -match 'VID_1AB1&PID_04B0' -or
    $_.FriendlyName -match 'MSO2202A|USB Test and Measurement'
}
$device | Format-List Status,Class,FriendlyName,InstanceId
```

典型故障：

- `Code 28 / CM_PROB_FAILED_INSTALL`：Windows 看见 USB 设备，但没有 VISA/USBTMC
  驱动；安装 RIGOL 官方 UltraSigma Instrument Connectivity Driver 或兼容
  NI-VISA 运行时，重启后复查。
- 正常状态：`Status=OK`，类为 `USBTestAndMeasurementDevice`，友好名称类似
  `USB Test and Measurement Device (IVI)`。

检查 VISA：

```powershell
@(
    'C:\Windows\System32\visa64.dll',
    'C:\Windows\System32\visa32.dll',
    'C:\Windows\SysWOW64\visa32.dll',
    'C:\Program Files\IVI Foundation\VISA'
) | ForEach-Object { "$_`t$(Test-Path -LiteralPath $_)" }
```

不要假设安装了 PyVISA。Windows PowerShell 7 可直接 P/Invoke `visa64.dll`，避免
为一次采集额外安装 Python 包。

## 4. VISA 最小封装与资源枚举

PowerShell 会话中定义一次：

```powershell
Add-Type -TypeDefinition @'
using System;
using System.Text;
using System.Runtime.InteropServices;
public static class VisaNative {
  [DllImport("visa64.dll", CharSet=CharSet.Ansi)]
  public static extern int viOpenDefaultRM(out uint s);
  [DllImport("visa64.dll", CharSet=CharSet.Ansi)]
  public static extern int viFindRsrc(uint s, string e, out uint f, out uint n, StringBuilder d);
  [DllImport("visa64.dll", CharSet=CharSet.Ansi)]
  public static extern int viFindNext(uint f, StringBuilder d);
  [DllImport("visa64.dll", CharSet=CharSet.Ansi)]
  public static extern int viOpen(uint s, string n, uint m, uint t, out uint v);
  [DllImport("visa64.dll")]
  public static extern int viWrite(uint v, byte[] b, uint c, out uint r);
  [DllImport("visa64.dll")]
  public static extern int viRead(uint v, byte[] b, uint c, out uint r);
  [DllImport("visa64.dll")]
  public static extern int viSetAttribute(uint v, uint a, uint x);
  [DllImport("visa64.dll")]
  public static extern int viClose(uint o);
}
'@
```

枚举资源时只选择 `VID=0x1AB1`、`PID=0x04B0` 的 USB INSTR，不能误连串口：

```powershell
[uint32]$rm = 0; [uint32]$find = 0; [uint32]$count = 0
$desc = [Text.StringBuilder]::new(512)
$status = [VisaNative]::viOpenDefaultRM([ref]$rm)
if ($status -lt 0) { throw "viOpenDefaultRM failed: $status" }
$status = [VisaNative]::viFindRsrc($rm,'?*INSTR',[ref]$find,[ref]$count,$desc)
if ($status -lt 0) { throw "viFindRsrc failed: $status" }
$resources = @($desc.ToString())
for ($i = 1; $i -lt $count; $i++) {
    $null = $desc.Clear()
    if ([VisaNative]::viFindNext($find,$desc) -lt 0) { break }
    $resources += $desc.ToString()
}
$resource = $resources | Where-Object { $_ -match '^USB\d+::0x1AB1::0x04B0::' } |
    Select-Object -First 1
if (-not $resource) { throw 'MSO2202A-EDU VISA resource not found' }
[VisaNative]::viClose($find) | Out-Null
```

## 5. `*IDN?` 通信门禁

任何设置或采集前先做身份查询：

```powershell
[uint32]$vi = 0
if ([VisaNative]::viOpen($rm,$resource,0,5000,[ref]$vi) -lt 0) {
    throw "Cannot open $resource"
}
[VisaNative]::viSetAttribute($vi,0x3FFF001A,5000) | Out-Null # VI_ATTR_TMO_VALUE

function Write-Scpi([uint32]$Instrument,[string]$Command) {
    $tx = [Text.Encoding]::ASCII.GetBytes($Command + "`n")
    [uint32]$written = 0
    $status = [VisaNative]::viWrite($Instrument,$tx,$tx.Length,[ref]$written)
    if ($status -lt 0) { throw "SCPI write failed ($status): $Command" }
}
function Query-Scpi([uint32]$Instrument,[string]$Command) {
    Write-Scpi $Instrument $Command
    $rx = [byte[]]::new(4096); [uint32]$read = 0
    $status = [VisaNative]::viRead($Instrument,$rx,$rx.Length,[ref]$read)
    if ($status -lt 0) { throw "SCPI read failed ($status): $Command" }
    [Text.Encoding]::ASCII.GetString($rx,0,$read).Trim()
}
$idn = Query-Scpi $vi '*IDN?'
if ($idn -notmatch '^RIGOL TECHNOLOGIES,MSO2202A-EDU,') {
    throw "Unexpected instrument: $idn"
}
```

完成后必须在 `finally` 中关闭 `vi` 和 `rm`。

## 6. 只读基线

先查询而不是立即 `AUTO` 或重设量程：

```text
:CHANnel2:DISPlay?
:CHANnel2:PROBe?
:CHANnel2:SCALe?
:CHANnel2:OFFSet?
:CHANnel2:COUPling?
:CHANnel2:BWLimit?
:TIMebase:SCALe?
:TIMebase:OFFSet?
:TRIGger:MODE?
:TRIGger:STATus?
:TRIGger:EDGE:SOURce?
:TRIGger:EDGE:LEVel?
:TRIGger:SWEep?
:ACQuire:MDEPth?
:ACQuire:SRATe?
:MEASure:FREQuency? CHANnel2
:MEASure:VRMS? CHANnel2
:MEASure:VPP? CHANnel2
```

MSO2000A 固件支持 `:MEASure:VRMS? CHANnel2` 这类命令。不要使用未经该型号
验证的 `:MEASure:ITEM? ...` 变体；收到 `-113,"Undefined header"` 后应立即停止
猜命令，查询 `:SYSTem:ERRor?` 并改用编程手册中的型号命令。

RIGOL 用 `9.9e37` 表示无效自动测量；它不是有效频率或电压。只有触发状态、波形
存在和测量返回均合理时才能进入采集。

## 7. RAW 深存储导出

### 7.1 必须保存的原始证据

每次采集至少保存：

- 未变换的 unsigned 8-bit RAW payload；
- VISA 资源和 `*IDN?`；
- 捕获时间、信号名、接点、探头型号/倍率；
- `:WAVeform:PREamble?` 原文及十个字段；
- 通道量程、偏置、耦合、时基、采样率、存储深度、触发状态；
- 原始文件长度与 SHA-256；
- 工况：母线、限流、负载、频率、固件/构建身份（可得时）。

波形标定公式：

```text
time_s    = (sample_index - x_reference) * x_increment_s + x_origin_s
voltage_V = (raw_code - y_origin - y_reference) * y_increment_V
```

若示波器通道已设为 `50X`，`y_increment_V` 已包含探头倍率。

### 7.2 采集顺序

1. 保存原 `TIM:SCAL?`、`TIM:OFFS?`、`ACQ:MDEP?`、`TRIG:SWE?` 和运行/触发状态。
2. 在 `try` 内设置目标时基、存储和触发；执行 `:SINGle`。
3. 慢时基时至少等待完整屏幕时间窗再轮询停止状态。MSO2202A-EDU 的屏幕窗口约为
   `14 * time_scale`，过早查询 RAW 可能返回 `0` 或仅 `1400` 个屏幕点。
4. 确认 `:TRIGger:STATus?` 为 `STOP` 后设置：

```text
:WAVeform:SOURce CHANnel2
:WAVeform:MODE RAW
:WAVeform:FORMat BYTE
```

5. 查询 `:WAVeform:PREamble?`。正式深存储采集若只返回 `1400` 点或 `0` 点必须
   判为失败，不得混入验收组；等待完整窗口后重新采集。
6. 用 `:WAVeform:STARt`、`:WAVeform:STOP` 和 `:WAVeform:DATA?` 分块读取，建议
   每块不超过 200000 点。
7. 解析 IEEE 488.2 definite-length block：首字节 `#`，第二字节是长度字段位数，
   随后是 payload 长度十进制文本，再后才是原始字节。不得把块头写入 ADC 数据。
8. 文件落盘后校验 `file_length == preamble.points` 并计算 SHA-256。
9. 在 `finally` 中恢复原时基、偏置、存储深度、触发 sweep，最后发送 `:RUN`；
   即使采集失败也必须恢复。

### 7.3 分块读取核心

```powershell
function Read-DefiniteBlock([uint32]$Instrument,[int]$ExpectedPoints) {
    $buffer = [byte[]]::new($ExpectedPoints + 64); [uint32]$read = 0
    $status = [VisaNative]::viRead($Instrument,$buffer,$buffer.Length,[ref]$read)
    if ($status -lt 0) { throw "Waveform read failed: $status" }
    if ($read -lt 3 -or $buffer[0] -ne [byte][char]'#') {
        throw 'Not an IEEE 488.2 definite-length block'
    }
    $digits = [int][char]$buffer[1] - [int][char]'0'
    $payloadLength = [int][Text.Encoding]::ASCII.GetString($buffer,2,$digits)
    $start = 2 + $digits
    if ($read -lt $start + $payloadLength) { throw 'Short waveform block' }
    return ,$buffer[$start..($start+$payloadLength-1)]
}
```

## 8. 长窗口和重复验收

快速调试可用 3 至 5 个完整周期；正式重复性证据应采用更长窗口：

- 每组至少 20 个完整周期，推荐 50 个；
- 至少 5 组独立 `SINGLE`；
- 每组保存独立原始文件、元数据和哈希；
- 组间重新触发，不复制同一缓存；相同哈希或完全相同 RAW 应视为缓存复用嫌疑；
- 采集和分析分阶段，用户要求“先采集”时不得提前分析；
- 清单记录接受和拒收的组，拒收的 `0/1400` 点文件不得伪装成深存储数据。

50 Hz THD 示例可使用约 `0.1 s/div`、1.4 s 总窗口和 10 MSa/s；具体值由当次
`PREamble` 决定，不写死。若只分析第 2 至 40 次谐波，较低采样率也足够，但保留
较高原始采样率可同时观察 PWM 载波和边带。

## 9. 分析与证据边界

THD 必须注明定义和谐波范围，例如：

```text
THD_2_40 = sqrt(sum(Vh_rms^2, h=2..40)) / V1_rms
```

优先从每组稳定区域截取严格整数个周期，再对未压缩原始数据做相干 FFT 或最小二乘
谐波投影。报告逐组值、均值、最大值、最小值和标准差。不得只报告最好的一组。

必须分开陈述：

- 示波器原始数据事实；
- 离线算法结果；
- 真有效值万用表的绝对 RMS；
- 固件/模型/编译/烧录事实；
- 尚未覆盖的相线、负载、母线、温升和长期窗口。

探头/示波器统一增益误差在 THD 比值中大体抵消，但绝对电压需要标定：

```text
Kcal = simultaneous_multimeter_RMS / mean_scope_fundamental_RMS
calibrated_scope_voltage = Kcal * scope_voltage
```

只有同期、同接点、同工况的可信真有效值万用表读数才能生成 `Kcal`。频响不平坦、
共模误差、削顶和非线性不会被统一比例校正抵消。

## 10. 交付检查表

- PnP 状态为 OK，VISA 资源由本次枚举获得；
- `*IDN?` 型号匹配；
- 接点、探头倍率和安全边界已记录；
- 每个原始文件长度等于 PREamble 点数；
- 每组 SHA-256 与清单一致；
- 拒收短帧未进入统计；
- 仪器原时基、存储、触发和 RUN 已恢复并只读复查；
- 采集结果与分析结果分层保存；
- 未把单路、短时或未知负载结果扩大为整机额定通过；
- 未在永久仓库记录真实仪器序列号或机器私有安装路径，除非项目明确要求保存本次
  可追溯硬件证据并允许该信息进入版本控制。
