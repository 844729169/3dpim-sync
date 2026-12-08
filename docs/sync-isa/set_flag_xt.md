# set_flag.{pipe}.{triggerp} {Xt}

## 基本信息

| 项目 | 定义 |
| --- | --- |
| ISA ID | 3 |
| 汇编 | `set_flag.{pipe}.{triggerp} {Xt}` |
| 长度 | 32 位 |
| 作用域 | 核内 pipe 间 |
| 来源 | [core 内工作簿](../../sync-core内.xlsx)：同步指令编码 `C6:L6`；同步场景梳理 `P3:X16`（语义 `W3:X4`）；Xt 载荷沿用 [旧工作簿](../../sync_跨核修改.xlsx) 的同步指令编码 `N18:Q23` |

核内配对矩阵、源表冲突及两种操作数形式的共同约定见 [AICore 内同步指令总览](core_sync.md)。

## 指令编码

| 位段 | `31` | `30:25` | `24:20` | `19:15` | `14:12` | `11:8` | `7` | `6:0` |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 位宽 | 1 | 6 | 5 | 5 | 3 | 4 | 1 | 7 |
| 值/字段 | `1` | `00+triggerp` | `00000` | `Xt(event)` | `010` | `pipe` | `1` | `0001011` |
| 含义 | 寄存器形式 | 高 2 位为 00，低 4 位为对端 pipe | 固定为 0 | Xt 索引 | 同步类别 | 执行当前指令的 pipe | set | sync opcode |

pipe 编码：

| S | M | V | MTE2 | MTE4 |
| --- | --- | --- | --- | --- |
| `0001` | `0010` | `0011` | `0100` | `0101` |

`00+triggerp` 为位拼接：`inst[30:29]=00`，目标 pipe 位于 `inst[28:25]`。本指令在 `inst[11:8]` 指定的源 pipe 上执行。

pipe 编码来源为新表“同步指令编码”`C28:D33`。其余编码未定义；ALL 仅用于 barrier。`P5:P6` 另列 MTE1、MTE3、F，但未给出其编码或本次场景矩阵，不能据此直接使用。

`opcode=0001011` 沿用现有 v0.1 文档；新表 `L6` 只写 `opcode`。新表 `I6` 中的 `10` 按已有二进制编码规范写为 `010`。

## 操作语义

| 项目 | 行为 |
| --- | --- |
| 执行位置 | 源 pipe |
| 动作 | 当且仅当源 pipe 中位于本指令之前的指令全部 commit 后，才执行 set 并向同一 AICore 的目标 triggerp 发布 event |
| event | 从 Xt 提取 `event = Xt[4:0]`；每个有向 `<pipe, triggerp>` pair 的范围为 0–31 |
| 核内约束 | pipe != triggerp；已定义编码的 pipe/triggerp ∈ S、M、V、MTE2、MTE4；具体配对以 [核内矩阵](core_sync.md#核内配对矩阵) 为准 |
| 后续指令 | set 不阻塞后续指令 |
| 异常 | 连续两条完全相同的 set_flag 报异常；异常码未定义 |

配对的 `wait_flag.{pipe}.{triggerp}` 在目标 triggerp 执行，助记符中的源、目标顺序保持不变。匹配对象是方向与提取出的 event，不是 Xt 的寄存器编号。立即数形式的 wait 也可表达同一个 event，见 [wait_flag_imm](wait_flag_imm.md)。

示例（源表 `R12:R13` 的 MTE2→M；执行相应指令前 `x5=3`）：

```asm
# 源 MTE2：之前的搬运指令 commit 后发布 event 3
set_flag.MTE2.M x5
# 目标 M：等待相同方向的 event 3
wait_flag.MTE2.M x5
```

示例将 Xt 保留位设为 0，不意味着非零保留位的行为已经定义。set 的先前 commit 条件只控制发布时机，不应扩展为所有 pipe 的 barrier。

未定事项：

| 项目 | 状态 |
| --- | --- |
| 事件状态 | 初始状态、消费/清零、复位、重用、超时行为未定义 |
| 重复 set | “完全相同”按指令编码、寄存器编号还是执行时 event 判断，以及“连续”的判定范围，源表未进一步定义 |
| 保留位 | Xt 保留位的写入要求与非零处理未定义 |
| 数据可见性 | commit 与目标 pipe 数据可见性的关系未细化 |

## 寄存器布局

Xt / rs1 为 64 位寄存器，索引由 `inst[19:15]` 指定（0–31）。索引与 event 是不同字段：指令中指定读哪个寄存器，event 来自该寄存器的低 5 位。64 位宽度及下述布局沿用旧工作簿和现有 v0.1 文档，新 core 内工作簿只写 `Xt(event)`，未重新定义载荷。

Xt 64 位寄存器编码（bit63 → bit0）：

| 位段 | `63:5` | `4:0` |
| --- | --- | --- |
| 位宽 | 59 | 5 |
| 字段 | `reserved` | `event` |
| 取值/说明 | 保留 | 5 位，0–31 |

`event = Xt[4:0]`。

无目的寄存器字段；同步状态的 CSR 地址未定义。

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
| 2026-12-08 | v0.2 | 按 core 内工作簿补充配对范围、执行方向、event 语义、示例与 Xt 载荷来源 |
