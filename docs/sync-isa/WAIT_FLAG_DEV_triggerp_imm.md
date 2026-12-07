# WAIT_FLAG_DEV.{triggerp} {#uimm6} {#uimm5}

## 基本信息

| 项目 | 定义 |
| --- | --- |
| ISA ID | 10 |
| 汇编 | `WAIT_FLAG_DEV.{triggerp} {#uimm6} {#uimm5}` |
| 长度 | 32 位 |
| 作用域 | 跨核 group |
| 来源 | [工作簿](../../sync_跨核修改.xlsx)：同步指令编码，第 30 行；同步场景梳理 |

## 指令编码

| 位段 | `31` | `30:25` | `24:20` | `19:15` | `14:12` | `11:8` | `7` | `6:0` |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 位宽 | 1 | 6 | 5 | 5 | 3 | 4 | 1 | 7 |
| 值/字段 | `0` | `imm6(group)` | `imm5(flag)` | `00000` | `100` | `triggerp` | `0` | `0001011` |
| 含义 | 立即数形式 | group ID | 5 位无符号 flag，0–31 | 固定值 | 同步类别 | 执行当前指令的 pipe | wait/barrier | sync opcode |

pipe 编码：

| S | M | V | MTE2 | MTE4 |
| --- | --- | --- | --- | --- |
| `0001` | `0010` | `0011` | `0100` | `0101` |

其余 pipe 编码未定义；ALL 仅用于 barrier。

## 操作语义

| 项目 | 行为 |
| --- | --- |
| 执行位置 | triggerp |
| 等待条件 | group 内各核的 triggerp 到达对应同步位置 |
| 阻塞范围 | 当前核 triggerp |
| 释放条件 | 组内同步条件满足 |
| group | 0–63；不同 group 可使用相同 flag |
| flag | 5 位无符号数，0–31 |
| 支持的 pipe | S / V / MTE2 / MTE4 |

未定事项：

| 项目 | 状态 |
| --- | --- |
| 组同步协议 | 成员配置、到达判定、flag 清除及轮次复用未定义 |
| S 作用域 | 全核 wait 与 triggerp=S 的 pipe 级 wait 编码相同，阻塞范围待定 |
| pipe 集合 | 以编码页为准；与场景页的支持范围尚未统一 |
| 数据可见性 | commit 与跨核数据可见性的关系未细化 |

## 寄存器布局

| 操作数 | 位段 | 范围 |
| --- | --- | --- |
| group | `inst[30:25]` | 0–63 |
| flag | `inst[24:20]` | 0–31 |
| 寄存器 | 无；`inst[19:15]=0` | — |

无目的寄存器字段；同步状态的 CSR 地址未定义。

## 与 RISC-V 同步指令的差异

| 项目 | 本指令 | 标准 RISC-V（含 V 扩展） |
| --- | --- | --- |
| 同步语义 | 以 group/flag 表达跨核集合同步 | FENCE 对所选内存/I/O 访问排序 |
| 编码 | `0001011`，自定义字段 | FENCE 使用 MISC-MEM 编码 |
| V 扩展 | 使用 AICore 同步对象 | 无对应的 pipe/event/group 接口 |

参考：[RV32I](https://docs.riscv.org/reference/isa/v20260120/unpriv/rv32.html)、[V 1.0](https://docs.riscv.org/reference/isa/v20260120/unpriv/v-st-ext.html)。

## 修改记录

| 日期 | 版本 | 说明 |
| --- | --- | --- |
| 2026-12-07 | v0.1 | 初始版本 |
