# set_flag.{pipe}.{triggerp} {imm5}

## 基本信息

| 项目 | 定义 |
| --- | --- |
| ISA ID | 1 |
| 汇编 | `set_flag.{pipe}.{triggerp} {imm5}` |
| 长度 | 32 位 |
| 作用域 | 核内 pipe 间 |
| 来源 | [core 内工作簿](../../sync-core内.xlsx)：同步指令编码 `B4:L4`；同步场景梳理 `P3:X16`（语义 `W3:X4`） |

核内配对矩阵、源表冲突及两种操作数形式的共同约定见 [AICore 内同步指令总览](core_sync.md)。

## 指令编码

| 位段 | `31` | `30:25` | `24:20` | `19:15` | `14:12` | `11:8` | `7` | `6:0` |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 位宽 | 1 | 6 | 5 | 5 | 3 | 4 | 1 | 7 |
| 值/字段 | `0` | `00+triggerp` | `imm5(event)` | `00000` | `010` | `pipe` | `1` | `0001011` |
| 含义 | 立即数形式 | 高 2 位为 00，低 4 位为对端 pipe | 5 位无符号 event，0–31 | 固定值 | 同步类别 | 执行当前指令的 pipe | set | sync opcode |

pipe 编码：

| S | M | V | MTE2 | MTE4 |
| --- | --- | --- | --- | --- |
| `0001` | `0010` | `0011` | `0100` | `0101` |

`00+triggerp` 为位拼接：`inst[30:29]=00`，目标 pipe 位于 `inst[28:25]`。本指令在 `inst[11:8]` 指定的源 pipe 上执行。

pipe 编码来源为新表“同步指令编码”`C28:D33`。其余编码未定义；ALL 仅用于 barrier。`P5:P6` 另列 MTE1、MTE3、F，但未给出其编码或本次场景矩阵，不能据此直接使用。

`opcode=0001011` 沿用现有 v0.1 文档；新表 `L4` 只写 `opcode`。新表 `I4` 中的 `10` 按已有二进制编码规范写为 `010`。

## 操作语义

| 项目 | 行为 |
| --- | --- |
| 执行位置 | 源 pipe |
| 动作 | 当且仅当源 pipe 中位于本指令之前的指令全部 commit 后，才执行 set 并向同一 AICore 的目标 triggerp 发布 event |
| event | 每个有向 `<pipe, triggerp>` pair 使用 5 位 event，范围 0–31 |
| 核内约束 | pipe != triggerp；已定义编码的 pipe/triggerp ∈ S、M、V、MTE2、MTE4；具体配对以 [核内矩阵](core_sync.md#核内配对矩阵) 为准 |
| 后续指令 | set 不阻塞后续指令 |
| 异常 | 连续两条完全相同的 set_flag 报异常；异常码未定义 |

配对的接收指令为 `wait_flag.{pipe}.{triggerp} event`，它在目标 triggerp 执行；两个助记符中的源、目标顺序相同。只有 event 数值相同、方向不同，不构成本指令描述的同一配对。寄存器形式的 wait 也可表达同一个 event，见 [wait_flag_xt](wait_flag_xt.md)。

示例（源表 `R12:R13` 的 MTE2→M，event 3）：

```asm
# 源 MTE2：之前的搬运指令 commit 后发布
set_flag.MTE2.M 3
# 目标 M：等待上述方向的 event 3
wait_flag.MTE2.M 3
```

set 的先前 commit 条件与“不阻塞后续指令”分别约束发布时机和后续执行，不应将其扩展为所有 pipe 的 barrier。

未定事项：

| 项目 | 状态 |
| --- | --- |
| 事件状态 | 初始状态、消费/清零、复位、重用、超时行为未定义 |
| 重复 set | “连续两条完全相同”的判定范围未进一步定义 |
| 数据可见性 | commit 与目标 pipe 数据可见性的关系未细化 |

## 寄存器布局

| 操作数 | 位段 | 范围 |
| --- | --- | --- |
| event | `inst[24:20]` | 0–31 |
| 寄存器 | 无；`inst[19:15]=0` | — |

本形式不读取源通用寄存器；`inst[19:15]=0` 是固定编码。无目的寄存器字段；同步状态的 CSR 地址未定义。

## 与 RISC-V 同步指令的差异

| 项目 | 本指令 | 标准 RISC-V（含 V 扩展） |
| --- | --- | --- |
| 同步语义 | 以 pipe/triggerp/event 表达通知或等待 | FENCE 对所选内存/I/O 访问排序 |
| 编码 | `0001011`，自定义字段 | FENCE 使用 MISC-MEM 编码 |
| V 扩展 | 使用 AICore 同步对象 | 无对应的 pipe/event/group 接口 |

参考：[RV32I](https://docs.riscv.org/reference/isa/v20260120/unpriv/rv32.html)、[V 1.0](https://docs.riscv.org/reference/isa/v20260120/unpriv/v-st-ext.html)。

## 修改记录

| 日期 | 版本 | 说明 |
| --- | --- | --- |
| 2026-12-07 | v0.1 | 初始版本 |
| 2026-12-08 | v0.2 | 按 core 内工作簿补充配对范围、执行方向、event 语义、示例与来源边界 |
