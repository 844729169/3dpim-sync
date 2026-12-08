# AICore 内同步指令总览

本文对应 [sync-core内.xlsx](../../sync-core内.xlsx) 的“同步场景梳理”中两个表格：`1. pipe内barrier，BAR.{Pipe}`（`I3:M37`）和 `2. AICore内部，pipe间同步`（表头 `P3:T4`、矩阵 `P5:U16`、语法 `U3:V4`、语义 `W3:X4`）。指令位段取自同一工作簿的“同步指令编码”第 3–7 行。

## 指令与文档

| 场景 | 指令形式 | ISA ID | 文档 |
| --- | --- | --- | --- |
| S / RTS 侧内存及 I/O 排序 | `fence iorw, iorw`；源表写作 FENCE / DSB ALL | 标准 RISC-V 指令，不占用 sync ID | [fence](fence.md) |
| 单 pipe / 全 AICore barrier | `bar.{pipe}` | 0 | [bar](bar.md) |
| 核内 pipe 间发布 event，立即数 | `set_flag.{pipe}.{triggerp} {imm5}` | 1 | [set_flag_imm](set_flag_imm.md) |
| 等待 event，立即数 | `wait_flag.{pipe}.{triggerp} {imm5}` | 2 | [wait_flag_imm](wait_flag_imm.md) |
| 核内 pipe 间发布 event，寄存器 | `set_flag.{pipe}.{triggerp} {Xt}` | 3 | [set_flag_xt](set_flag_xt.md) |
| 等待 event，寄存器 | `wait_flag.{pipe}.{triggerp} {Xt}` | 4 | [wait_flag_xt](wait_flag_xt.md) |

文件名中的 `_imm`、`_xt` 只区分操作数形式，不是助记符的一部分。本文统一用小写助记符；源表中 `BAR`、`SET_flag` 等大小写差异不新增指令。

## 1. pipe 内 barrier

| pipe | 源表数据流 | 行为 | 来源：同步场景梳理 |
| --- | --- | --- | --- |
| S（RTS） | UB/3D → RTS → UB/3D | `bar.S` 报错；内存排序采用源表所述 FENCE / DSB ALL 路径 | `I5:M7` |
| M（TCU / CUBE） | L0A + L0B → Cube → UB | 等待本 pipe 中 barrier 之前的全部指令 commit，再允许后续 issue | `I8:M10`、`L8:L35` |
| V（VCU） | UB → Vector → UB | VCU 内部解依赖；`bar.V` 预留，退化为 NOP | `I11:M12` |
| MTE2 | UB → MTE2 → L0A + L0B | 等待本 pipe 先前指令全部 commit，再允许后续 issue | `I13:M15`、`L8:L35` |
| MTE4 | NIU / BIU → MTE4 → UB / L0B | 等待本 pipe 先前指令全部 commit，再允许后续 issue | `I16:M22`、`L8:L35` |
| ALL | 上述全部 pipe | 全部 pipe 的先前指令 commit 后才允许后续 issue；包括阻塞 S 的标量运算和 dispatch；硬件需求导入下个版本 | `I36:M37` |

`bar.S`、`bar.V` 的专门说明优先于一般 barrier 描述。标准 FENCE 的内存/I/O 排序语义不能直接替代 `bar.ALL` 的全 pipe commit/issue 语义，详见 [FENCE 的适用边界](fence.md)。

## 2. AICore 内部 pipe 间同步

### 方向与执行位置

源表按 pipe 间直接数据依赖，以及 S 与其他 pipe 间的控制依赖建立 set/wait 关系。`pipe` 始终表示源端，`triggerp` 始终表示目标端；同一对 set/wait 中二者的书写顺序不变。

| 指令 | 执行位置 | 条件与动作 | 后续指令 |
| --- | --- | --- | --- |
| `set_flag.{pipe}.{triggerp} event` | 源 `pipe` | 当且仅当源 pipe 中位于 set 之前的指令全部 commit 后，才执行 set 并向目标发布 event | set 本身不阻塞后续指令 |
| `wait_flag.{pipe}.{triggerp} event` | 目标 `triggerp` | 等待源 pipe 发来的匹配 event | 收到匹配 event 前，阻塞目标 pipe 的后续 issue |

源表 `W3:X4` 明确：每个有向 `<pipe, triggerp>` pair 的 event ID 范围是 `0–31`。匹配不能只看 event 数值，还需要匹配方向；源表未定义事件计数、消费/清零或重用协议。连续两条完全一样的 `set_flag` 报异常，异常类型及 Xt 形式的“完全一样”判定细节尚未给出。

### 核内配对矩阵

行表示源 `pipe`，列表示目标 `triggerp`。`set/wait A→B` 代表 `set_flag.A.B` 与 `wait_flag.A.B` 两条指令；两种操作数形式都使用该方向关系。

| pipe / triggerp | S（RTS） | M（CUBE） | V（VCU） | MTE2 | MTE4 |
| --- | --- | --- | --- | --- | --- |
| S（RTS） | `bar.S` 报错；FENCE 见说明 | set/wait S→M | set/wait S→V | set/wait S→MTE2 | set/wait S→MTE4 |
| M（CUBE） | set/wait M→S | `bar.M` | set/wait M→V | set/wait M→MTE2 | set/wait M→MTE4 |
| V（VCU） | set/wait V→S | set/wait V→M | `bar.V`（NOP） | `/`（原表） | set/wait V→MTE4 |
| MTE2 | set/wait MTE2→S | set/wait MTE2→M | `/`（原表） | `bar.MTE2` | set/wait MTE2→MTE4 |
| MTE4 | 待确认：原表写 V→S | set/wait MTE4→M | set/wait MTE4→V | set/wait MTE4→MTE2 | `bar.MTE4` |

- 对角项采用 pipe 内同步规则，不构成核内 `pipe == triggerp` 的 set/wait。
- `T10:T11`（V→MTE2）、`S12:S13`（MTE2→V）原文为 `/`，源表没有解释其含义。本文不将其定义为合法用例、非法编码或确定无数据依赖。
- `Q14:Q16` 位于 MTE4→S，却写成 `set_flag.V.S` / `wait_flag.V.S`，与行标题冲突。按行列推测应为 MTE4→S，但在设计确认前不作为已确认配对。
- 20 个非对角位置中，17 个有与行列一致的显式 set/wait，2 个为 `/`，1 个存在上述冲突。

### 操作数与编码约定

| 项目 | 约定 | 来源 |
| --- | --- | --- |
| 指令长度 | 32 位 | 同步指令编码 `E2:L7` 的位段 |
| sync opcode | `0001011`（0x0B） | 沿用现有 v0.1 ISA 文档；新表 `L3:L7` 仍只写 `opcode`，没有重新分配数值 |
| 同步类别 | barrier=`001`，核内 set/wait=`010` | 同步指令编码 `I3:I7`、`C16:D20`；将表中的 `1`、`10` 按现有二进制编码补足 3 位 |
| 执行端 | `inst[11:8]`；set 为 `pipe`，wait 为 `triggerp` | 同步指令编码 `J4:J7` |
| 对端 | `inst[28:25]`；set 为 `triggerp`，wait 为 `pipe`；`inst[30:29]=00` | 同步指令编码 `F4:F7` |
| event | 立即数为 `inst[24:20]`；寄存器形式为 `Xt[4:0]`，取值 0–31 | 新表 `G4:G7`、`W3:X4`；寄存器载荷沿用旧工作簿 |
| Xt | 64 位寄存器，索引在 `inst[19:15]`；`Xt[63:5]` 保留 | [sync_跨核修改.xlsx](../../sync_跨核修改.xlsx) 的同步指令编码 `N18:Q24` 及现有 v0.1 文档；新表未重新定义载荷 |

| pipe 名称 | S | M | V | MTE2 | MTE4 | ALL |
| --- | --- | --- | --- | --- | --- | --- |
| 4 位编码 | `0001` | `0010` | `0011` | `0100` | `0101` | `0110` |
| 核内用途 | barrier / set / wait，`bar.S` 报错 | barrier / set / wait | barrier / set / wait，`bar.V` 为 NOP | barrier / set / wait | barrier / set / wait | 仅 barrier |

编码来源为新表“同步指令编码”`C28:D33`。其 `P4:P6` 范围说明另列 MTE1、MTE3、F，但没有为它们提供 pipe 编码，本次两张场景表也未列对应行列；保留为待确认项，不擅自扩展编码。

### 使用示例

以下只展示同步指令；注释中的生产者和消费者工作不是新增助记符。

```asm
# 源 MTE2：先完成向 L0A / L0B 的搬运，再发布 event 3
set_flag.MTE2.M 3

# 目标 M：匹配同一方向和 event 后，后续 Cube 指令才可 issue
wait_flag.MTE2.M 3
```

寄存器形式可将上述两条分别写作 `set_flag.MTE2.M x5` 和 `wait_flag.MTE2.M x5`，示例输入为 `x5=3`。将保留位设为 0 是本例的取值，不代表源表已定义非零保留位的处理。立即数形式和寄存器形式提取到相同 event 时表达同一个方向及 event；源表未为二者定义独立事件空间。

### 与跨核 wait 的兼容关系

`wait_flag` 同时用于核内及跨核点对点事件接收。新表“同步场景梳理”`P35:P37` 说明跨核接收复用核内 wait，并共享 event；wait 编码不携带远端核编号。跨核 set 见 [set_flag_remote_xt](set_flag_remote_xt.md)。`pipe != triggerp` 是核内约束，不能据此禁止不同核之间的同名 pipe 配对。本文矩阵仅适用于本次核内场景。

## 待确认事项

| 项目 | 已知边界 / 需要确认的内容 |
| --- | --- |
| S 对角格 | `Q7` 中 FENCE DSB ALL 是否等于 barrier all 是原表疑问；不能当作已确认设计结论 |
| MTE4→S | `Q14:Q16` 的助记符与行标题冲突，需设计确认 |
| V↔MTE2 | 原表两格 `/` 的准确含义未定义 |
| 扩展 pipe | MTE1/MTE3/F 的编码和核内场景未定义 |
| 事件生命周期 | 初始状态、复位、wait 后消费/清零、重复 set 判定、event 重用及超时行为未完整定义 |
| 完成与可见性 | pipe commit 与其他 pipe 的数据可见性、S 的访问完成条件、FENCE 覆盖哪些存储路径需硬件定义 |
| 保留位与异常 | Xt 保留位的写入要求及非零处理、未定义 pipe 编码的行为、异常码、同步状态 CSR 地址未定义 |
| ALL | 有语义与编码；硬件需求导入下个版本，不表示当前硬件已经支持 |

## 修改记录

| 日期 | 版本 | 说明 |
| --- | --- | --- |
| 2026-12-08 | v0.2 | 按 core 内工作簿补全两张表的文档入口、方向矩阵、来源及待确认项；继承已有编码约定 |
