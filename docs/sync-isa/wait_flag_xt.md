# wait_flag.{pipe}.{triggerp} {Xt}

## 基本信息

| 项目 | 定义 |
| --- | --- |
| ISA ID | 4 |
| 汇编 | `wait_flag.{pipe}.{triggerp} {Xt}` |
| 长度 | 32 位 |
| 作用域 | 核内及跨核事件接收 |
| 来源 | [工作簿](../../sync_跨核修改.xlsx)：同步指令编码，第 24 行；同步场景梳理 |

## 指令编码

| 位段 | `31` | `30:25` | `24:20` | `19:15` | `14:12` | `11:8` | `7` | `6:0` |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 位宽 | 1 | 6 | 5 | 5 | 3 | 4 | 1 | 7 |
| 值/字段 | `1` | `00+pipe` | `00000` | `Xt(event)` | `010` | `triggerp` | `0` | `0001011` |
| 含义 | 寄存器形式 | 高 2 位为 00，低 4 位为对端 pipe | 固定为 0 | Xt 索引 | 同步类别 | 执行当前指令的 pipe | wait/barrier | sync opcode |

pipe 编码：

| S | M | V | MTE2 | MTE4 |
| --- | --- | --- | --- | --- |
| `0001` | `0010` | `0011` | `0100` | `0101` |

`00+pipe/triggerp` 为位拼接：`inst[30:29]=00`，对端 pipe 位于 `inst[28:25]`。

其余 pipe 编码未定义；ALL 仅用于 barrier。

## 操作语义

| 项目 | 行为 |
| --- | --- |
| 执行位置 | 目标 triggerp |
| 动作 | 等待源 pipe 的匹配 event，收到后放行后续 issue |
| event | 5 位无符号数，0–31 |
| 核内约束 | pipe != triggerp；pipe/triggerp ∈ S、M、V、MTE2、MTE4 |
| 阻塞范围 | triggerp 的后续 issue |
| 事件来源 | pipe；编码不含远端核编号 |

未定事项：

| 项目 | 状态 |
| --- | --- |
| 事件状态 | 消费/清零、复位、超时行为未定义 |
| 保留位 | Xt 保留位的写入要求与非零处理未定义 |
| 数据可见性 | commit 与跨核数据可见性的关系未细化 |

## 寄存器布局

Xt / rs1 为 64 位寄存器，索引由 `inst[19:15]` 指定（0–31）。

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
