# bar.{pipe}

## 基本信息

| 项目 | 定义 |
| --- | --- |
| ISA ID | 0 |
| 汇编 | `bar.{pipe}` |
| 长度 | 32 位 |
| 作用域 | 单 pipe / 全 AICore |
| 来源 | [core 内工作簿](../../sync-core内.xlsx)：同步场景梳理 `I3:M37`；同步指令编码 `B3:L3`、`C28:D33` |

本指令对应场景表“1. pipe内barrier，BAR.{Pipe}”。核内同步指令的选择与配对规则见 [core 内同步总览](core_sync.md)。

## 指令编码

| 位段 | `31` | `30:25` | `24:20` | `19:15` | `14:12` | `11:8` | `7` | `6:0` |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 位宽 | 1 | 6 | 5 | 5 | 3 | 4 | 1 | 7 |
| 值/字段 | `0` | `000000` | `00000` | `00000` | `001` | `pipe` | `0` | `0001011` |
| 含义 | 固定值 | 固定为 0 | 固定为 0 | 固定值 | 同步类别 | 执行当前指令的 pipe | wait/barrier | sync opcode |

pipe 编码：

| S | M | V | MTE2 | MTE4 | ALL |
| --- | --- | --- | --- | --- | --- |
| `0001` | `0010` | `0011` | `0100` | `0101` | `0110` |

其余 pipe 编码未定义；ALL 仅用于 barrier。“同步指令编码”页 `P4` 泛列的 MTE1、MTE3、F 未在当前编码表分配 pipe 值，不能据此生成相应 `bar` 编码。

`opcode=0001011` 沿用现有 v0.1 文档；新表 `L3` 只写 `opcode`。新表 `I3` 中的 `1` 按已有二进制编码规范写为 `001`。

## 操作语义

| pipe | 数据流 / 职责 | 行为 |
| --- | --- | --- |
| S（RTS） | `UB/3D -> RTS -> UB/3D`；读取 X 寄存器值并向其他 pipeline dispatch | `bar.S` 报错；工作簿注明由 RTS 乱序执行机制保证，无需 `bar.S`。S 的访存屏障使用 [fence](fence.md) |
| M（TCU） | `L0A + L0B -> Cube -> UB` | 等待本 pipe 在 barrier 之前的指令全部 commit，之后的指令才能 issue |
| V（VCU） | `UB -> Vector -> UB` | VCU 内部解依赖，功能上不需要 `bar.V`；编码预留，执行退化为 NOP |
| MTE2 | `UB -> MTE2 -> L0A + L0B` | 等待本 pipe 在 barrier 之前的指令全部 commit，之后的指令才能 issue |
| MTE4 | `NIU / BIU -> MTE4 -> UB / L0B` | 等待本 pipe 在 barrier 之前的指令全部 commit，之后的指令才能 issue |
| ALL | 上述全部 pipe | 等待 barrier 之前各 pipe 的所有指令全部 commit，之后的指令才能 issue；S 的标量运算和 dispatch 也被阻塞，相当于对整个 AICore 执行 barrier |

普通单 pipe barrier 的等待对象和后续 issue 约束都属于该 pipe；两个不同 pipe 之间的依赖使用 `set_flag` / `wait_flag` 配对表达。`bar.ALL` 覆盖本 AICore，不表示跨核 group 同步。

示例：

```asm
# M pipe 在此之前的指令全部 commit 后，后续 M 指令才可 issue。
bar.M

# VCU 内部解依赖；该编码按当前定义执行为 NOP。
bar.V

# 全 AICore barrier；工作簿将硬件实现需求列入下个版本。
bar.ALL
```

未定事项：

| 项目 | 状态 |
| --- | --- |
| `bar.S` 异常 | 源表定义 Error，未给出异常类型、异常码和处理方式 |
| `bar.ALL` 实现 | 场景页 `M36` 指明硬件实现需求导入下个版本；当前不能据此认定已有硬件支持 |
| commit 边界 | 源表未进一步定义 commit 与 UB、3D 或外部存储可见性的关系 |
| 未分配 pipe 值 | 非上述六种编码的解码和异常行为未定义 |

## 寄存器布局

| 项目 | 定义 |
| --- | --- |
| 源/目的寄存器 | 无 |
| `inst[19:15]` | 固定为 0，不读取 x0 |

## 与 RISC-V 同步指令的差异

| 项目 | 本指令 | 标准 RISC-V（含 V 扩展） |
| --- | --- | --- |
| 同步语义 | 按 pipe 的 commit/issue 边界同步 | FENCE 对所选内存/I/O 访问排序 |
| 编码 | `0001011`，自定义字段 | FENCE 使用 MISC-MEM 编码 |
| V 扩展 | 使用 AICore 同步对象 | 无对应的 pipe/event/group 接口 |

参考：[RV32I](https://docs.riscv.org/reference/isa/v20260120/unpriv/rv32.html)、[V 1.0](https://docs.riscv.org/reference/isa/v20260120/unpriv/v-st-ext.html)。

`bar.ALL` 的全 pipe commit / issue 约束属于本项目定义；不能由标准 FENCE 的访存排序语义推导出同样行为。S pipe 的 `DSB ALL` 映射意图及标准 FENCE 的边界见 [fence](fence.md)。

## 修改记录

| 日期 | 版本 | 说明 |
| --- | --- | --- |
| 2026-12-07 | v0.1 | 初始版本 |
| 2026-12-08 | v0.2 | 依据 core 内工作簿补全各 pipe 数据流、S/V 特例、ALL 阻塞范围和实现状态；关联 S pipe FENCE 说明 |
