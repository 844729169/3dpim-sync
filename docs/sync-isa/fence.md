# fence {pred}, {succ}

## 基本信息

| 项目 | 定义 |
| --- | --- |
| ISA ID | 标准 RISC-V FENCE；工作簿未分配自定义 sync ISA ID |
| 汇编 | `fence {pred}, {succ}`；本项目 `DSB ALL` 意图采用 `fence iorw, iorw` |
| 长度 | 32 位 |
| 执行位置 | S（RTS） |
| 作用域 | 当前 hart 的所选内存 / I/O 访问排序；项目内存空间映射见下文待确认项 |
| 来源 | [core 内工作簿](../../sync-core内.xlsx)：同步场景梳理 `I5:M7`；标准编码与语义由 RISC-V 官方规范补充 |

场景表列出 `DSB #mem`，其中 `mem = ALL/DDR/UB/SEQ`，并注明借用 RISC-V fence 对应 `DSB ALL`。这里记录该项目意图，并展开其标准指令形式；工作簿尚未定义 DDR、UB、SEQ 的独立映射。相关指令见 [bar](bar.md) 和 [core 内同步总览](core_sync.md)。

## 指令编码

普通 FENCE 使用下列标准编码，不使用自定义 sync opcode `0001011`：

| 位段 | `31:28` | `27:24` | `23:20` | `19:15` | `14:12` | `11:7` | `6:0` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 位宽 | 4 | 4 | 4 | 5 | 3 | 5 | 7 |
| 值/字段 | `0000` | `pred` | `succ` | `00000` | `000` | `00000` | `0001111` |
| 含义 | 普通 fence 模式 `fm=0` | 前序访问集合 | 后序访问集合 | rs1 | funct3 | rd | MISC-MEM opcode，`0x0F` |

位段和 opcode 依据官方 [riscv-opcodes 指令定义](https://github.com/riscv/riscv-opcodes/blob/master/extensions/rv_i) 与 [字段位段表](https://github.com/riscv/riscv-opcodes/blob/master/arg_lut.csv)。`pred` 和 `succ` 各自按 `[3:0] = I,O,R,W` 编码：

| 掩码字符 | 含义 | 位值 |
| --- | --- | --- |
| `i` | 设备输入 | `1000` |
| `o` | 设备输出 | `0100` |
| `r` | 内存读 | `0010` |
| `w` | 内存写 | `0001` |
| `iorw` | 包含全部四类访问 | `1111` |

字段含义及顺序见 [RV32I Memory Ordering Instructions](https://docs.riscv.org/reference/isa/v20260120/unpriv/rv32.html)。因此 `fence iorw, iorw` 的指令字为 `0x0FF0000F`。不带操作数的 `fence` 是该形式的汇编伪指令，见 [RISC-V 汇编手册](https://github.com/riscv-non-isa/riscv-asm-manual/blob/main/src/asm-manual.adoc)。

## 操作语义

| 项目 | 行为 |
| --- | --- |
| 标准排序 | 约束 FENCE 之前由 `pred` 选中的访问，相对于 FENCE 之后由 `succ` 选中的访问的外部观察顺序 |
| `iorw, iorw` | 对两侧全部四类访问建立上述排序约束 |
| 地址分类 | 哪些地址访问属于 I/O、哪些属于普通内存，由执行环境定义 |
| 信号边界 | 不保证外部设备通过中断线等非内存信号机制观察到事件的时刻 |

这些保证来自 [RV32I 的 FENCE 定义](https://docs.riscv.org/reference/isa/v20260120/unpriv/rv32.html)。在 RVWMO 中，FENCE 为相关内存操作增加必须保留的程序顺序；它没有规定本项目各 pipeline 的 commit / issue 时序，见 [RVWMO 的 Preserved Program Order](https://docs.riscv.org/reference/isa/v20260120/unpriv/rvwmo.html)。因此不能将标准 `fence iorw, iorw` 直接认定为 [bar.ALL](bar.md) 的等价实现。

```asm
# S pipe：本项目 DSB ALL 意图使用的标准全掩码形式。
fence iorw, iorw

# 上一行的标准汇编简写，编码相同。
fence
```

未定事项：

| 项目 | 状态 |
| --- | --- |
| `DSB ALL` 项目保证 | 源表给出映射意图，但未定义是否要求超出标准 FENCE 排序的完成条件，以及相应硬件实现 |
| DDR / UB / 3D | 与标准 I/O、普通内存类别的对应关系，以及其他 pipe 访问如何纳入 S 的排序域，源表未定义 |
| `DSB DDR/UB/SEQ` | 源表未给出单独编码、标准掩码映射或展开序列；不得用 `pred/succ` 掩码猜测地址空间选择 |
| dispatch | 源表 `L7` 描述 S 读取 X 寄存器并 dispatch，但未定义 FENCE 对 dispatch 的额外阻塞规则 |

## 寄存器布局

| 项目 | 定义 |
| --- | --- |
| 源 / 目的寄存器 | 无通用寄存器数据操作数 |
| `inst[19:15]`（rs1） | 标准软件置 0 |
| `inst[11:7]`（rd） | 标准软件置 0 |
| `pred` / `succ` | 指令内嵌的访问类别掩码，不是寄存器索引、pipe 编号或 event |

基础实现忽略 rs1、rd 这两个为后续扩展保留的字段；此处编码按标准软件要求清零，见 [RV32I](https://docs.riscv.org/reference/isa/v20260120/unpriv/rv32.html)。

## 与 RISC-V 同步指令的差异

| 项目 | 本项目使用方式 | 标准 RISC-V |
| --- | --- | --- |
| 指令与编码 | S pipe 复用标准 `fence iorw, iorw` | FENCE，MISC-MEM opcode `0001111` |
| `DSB ALL` | 场景表中的项目映射意图 | 没有名为 `DSB ALL` 的该指令操作数 |
| pipe / event / group | 不由此指令编码表达；使用项目的 BAR、SET、WAIT 指令 | FENCE 字段选择访问类别 |
| 全 AICore barrier | 由 `bar.ALL` 的项目定义说明 | 标准 FENCE 不定义 AICore pipeline 状态 |

## 修改记录

| 日期 | 版本 | 说明 |
| --- | --- | --- |
| 2026-12-08 | v0.2 | 补充 core 内场景表 S pipe 的 FENCE 文档；明确标准编码、DSB ALL 映射意图与项目待定义边界 |
