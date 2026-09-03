# 证据、切换实验与清理

## 1. 调试日志模板

```markdown
# Debug Journal — <problem>

Started: <ISO timestamp>
Goal: <observable behavior>

## Environment
- MCU/core:
- Build/toolchain:
- Debugger/voltage/SWD:
- Power safety:
- Current firmware/config:
- Pre-existing worktree changes:

## Hypotheses
1. [OPEN] <cause> — predicts <value/event> — distinguish with <test>
2. [OPEN] ...
3. [OPEN] ...

## Artifacts to revert
- [ ] source probe
- [ ] config override
- [ ] capture binary/analyzer
- [ ] build/debug output

## Findings
- <timestamp/config/command/observed result>

## Confirmed root cause
- Mechanism:
- Runtime evidence:
- Toggle proof:
- Fix:
- Red/green test:
```

每次捕获必须记录：固件配置、是否烧录、是否 Verify、运行频率、持续时间、负载、
OLED/UART 等慢任务开关、数组地址来源和停机状态。

## 2. 切换矩阵

一次只改变一个会区分假设的因素：

| Capture | Suspect A | Suspect B | Result | Interpretation |
|---|---:|---:|---|---|
| A | on | on | bad | baseline |
| B | off | on | good | A supported |
| C | on | on | bad again | reverse toggle confirms A |
| D | fixed | on | good | fix validation |

如果关闭 A 后仍有较小事件，不要把 A 写成唯一根因。记录主问题、次问题和独立问题。

## 3. 无效证据处理

以下结果不得用于结论：

- 使用旧 map 地址导出的数据；
- 运行中大块 SWD 读取导致的非稳定内容；
- 样本结构版本和主机分析器不一致；
- 完成计数未满；
- 目标已复位但仍分析复位前地址；
- 数据中出现不符合字段类型的代码/栈指针；
- 只有肉眼描述，没有时间戳、序号、寄存器或仪器关联。

无效结果也要写入日志，说明为何丢弃和如何纠正，避免后续重复误用。

## 4. 根因表述

合格的机制应形成完整因果链：

```text
慢操作/越界/错误状态
→ 运行时观测值
→ 队列、寄存器或控制状态变化
→ 输出症状
```

“源码看起来可能慢”“关闭后好像稳定”只能算线索。必须有复现、反向切换和修复后
验证。

## 5. 最终报告结构

1. 目的和安全边界；
2. 环境和工具版本；
3. 假设和方法；
4. 每轮捕获配置与结果；
5. 误判、无效数据和纠正；
6. 已确认主问题/次问题；
7. 修复及代码位置；
8. 主机测试、目标构建、下载、硬件证据；
9. 捕获窗口与未覆盖范围；
10. 独立待调问题。

## 6. 清理清单

- [ ] 删除 DWT/计数器/状态编号探针；
- [ ] 删除 SRAM 捕获数组和配置宏；
- [ ] 恢复生产 UART/OLED/诊断配置；
- [ ] 删除临时二进制、分析器、日志和内存转储；
- [ ] 保留真正修复和直接回归测试；
- [ ] 重新执行 LSP/静态检查；
- [ ] 重新执行主机测试；
- [ ] 用真实工具链 Rebuild；
- [ ] 如被要求，下载、Verify 并通过正常表面复测；
- [ ] 检查工作树只包含正式交付；
- [ ] 将完整证据转入永久文档，再删除临时 journal。

## 7. 交付措辞

必须分别写明：

- “主机测试通过”；
- “目标编译 0 错误/警告数”；
- “已下载并 Verify”或“未烧录”；
- “在 `<duration>`、`<frequency>`、`<load>` 下未复现”；
- “未验证长期、全频段、额定功率或保护”。

禁止把 0.24 秒捕获写成长期稳定，把编译成功写成硬件通过，或把低压试验写成额定
验收。
