# wait_flag.{pipe}.{triggerp} {imm5}

## 基本信息

| 项目 | 定义 |
| --- | --- |
| ISA ID | 2 |
| 汇编 | `wait_flag.{pipe}.{triggerp} {imm5}` |
| 长度 | 32 位 |
| 作用域 | 核内及跨核事件接收 |
| 来源 | [core 内工作簿](../../sync-core内.xlsx)：同步指令编码 `C5:L5`；同步场景梳理 `P3:X16`（核内语义 `W3:X4`）、`P35:P37`（跨核复用） |

核内配对矩阵、源表冲突及两种操作数形式的共同约定见 [AICore 内同步指令总览](core_sync.md)。

## 指令编码

| 位段 | `31` | `30:25` | `24:20` | `19:15` | `14:12` | `11:8` | `7` | `6:0` |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 位宽 | 1 | 6 | 5 | 5 | 3 | 4 | 1 | 7 |
| 值/字段 | `0` | `00+pipe` | `imm5(event)` | `00000` | `010` | `triggerp` | `0` | `0001011` |
| 含义 | 立即数形式 | 高 2 位为 00，低 4 位为对端 pipe | 5 位无符号 event，0–31 | 固定值 | 同步类别 | 执行当前指令的 pipe | wait/barrier | sync opcode |

pipe 编码：

| S | M | V | MTE2 | MTE4 |
| --- | --- | --- | --- | --- |
| `0001` | `0010` | `0011` | `0100` | `0101` |

`00+pipe` 为位拼接：`inst[30:29]=00`，源 pipe 位于 `inst[28:25]`。本指令在 `inst[11:8]` 指定的目标 triggerp 上执行；助记符仍先写源、后写目标，不能交换二者。

pipe 编码来源为新表“同步指令编码”`C28:D33`。其余编码未定义；ALL 仅用于 barrier。`P5:P6` 另列 MTE1、MTE3、F，但未给出其编码或本次场景矩阵，不能据此直接使用。

`opcode=0001011` 沿用现有 v0.1 文档；新表 `L5` 只写 `opcode`。新表 `I5` 中的 `10` 按已有二进制编码规范写为 `010`。

## 操作语义

| 项目 | 行为 |
| --- | --- |
| 执行位置 | 目标 triggerp |
| 动作 | 等待源 pipe 向本 triggerp 发布的匹配 event，收到后放行目标 pipe 的后续 issue |
| event | 每个有向 `<pipe, triggerp>` pair 使用 5 位 event，范围 0–31 |
| 核内约束 | pipe != triggerp；已定义编码的 pipe/triggerp ∈ S、M、V、MTE2、MTE4；具体配对以 [核内矩阵](core_sync.md#核内配对矩阵) 为准 |
| 阻塞范围 | triggerp 的后续 issue |
| 事件来源 | pipe；编码不含远端核编号 |

源端配对指令为 [set_flag_imm](set_flag_imm.md) 或 [set_flag_xt](set_flag_xt.md)。二者与本指令的源、目标及 event 必须匹配，不要求操作数形式相同。

示例（源表 `R12:R13` 的 MTE2→M，event 3）：

```asm
# 源 MTE2：先前指令 commit 后发布
set_flag.MTE2.M 3
# 目标 M：收到 event 3 前，后续 Cube 指令不能 issue
wait_flag.MTE2.M 3
```

wait 不能被解释为全核 barrier；源表也没有额外规定执行 wait 前须等待目标 pipe 的全部先前指令 commit。对于 S 作为目标的情况，适用相同的后续 issue 阻塞规则，具体控制依赖见核内矩阵。

跨核点对点接收仍使用此编码，配套指令见 [set_flag_remote_xt](set_flag_remote_xt.md)。源表 `P35:P37` 明确复用 wait、共享 event；不增加远端核编号字段，也不将核内 `pipe != triggerp` 约束扩展到不同核之间的同名 pipe。

未定事项：

| 项目 | 状态 |
| --- | --- |
| 事件状态 | 初始状态、消费/清零、复位、重用、超时行为未定义；不能据此将 wait 描述为自动清零 |
| 数据可见性 | commit 与核内/跨核数据可见性的关系未细化 |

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
| 2026-12-08 | v0.2 | 按 core 内工作簿补充配对范围、等待方向、event 语义和示例，保留跨核接收兼容性 |
