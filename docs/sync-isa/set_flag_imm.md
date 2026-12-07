# set_flag.{pipe}.{triggerp} {imm5}

## 基本信息

| 项目 | 定义 |
| --- | --- |
| ISA ID | 1 |
| 汇编 | `set_flag.{pipe}.{triggerp} {imm5}` |
| 长度 | 32 位 |
| 作用域 | 核内 pipe 间 |
| 来源 | [工作簿](../../sync_跨核修改.xlsx)：同步指令编码，第 21 行；同步场景梳理 |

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

`00+pipe/triggerp` 为位拼接：`inst[30:29]=00`，对端 pipe 位于 `inst[28:25]`。

其余 pipe 编码未定义；ALL 仅用于 barrier。

## 操作语义

| 项目 | 行为 |
| --- | --- |
| 执行位置 | 源 pipe |
| 动作 | 源 pipe 先前指令全部 commit 后，向目标 triggerp 发布 event |
| event | 5 位无符号数，0–31 |
| 核内约束 | pipe != triggerp；pipe/triggerp ∈ S、M、V、MTE2、MTE4 |
| 后续指令 | set 不阻塞后续指令 |
| 异常 | 连续两条完全相同的 set_flag 报异常；异常码未定义 |

未定事项：

| 项目 | 状态 |
| --- | --- |
| 事件状态 | 消费/清零、复位、超时行为未定义 |
| 数据可见性 | commit 与跨核数据可见性的关系未细化 |

## 寄存器布局

| 操作数 | 位段 | 范围 |
| --- | --- | --- |
| event | `inst[24:20]` | 0–31 |
| 寄存器 | 无；`inst[19:15]=0` | — |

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
