# 3dpim-sync
set wait barrier design

## 同步指令说明

自定义同步指令按 ID 0–11 分为 12 份独立文档。ID 0–4 已依据 `sync-core内.xlsx` 的“1. pipe内barrier”及“2. AICore内部，pipe间同步”两张表补全；ID 5–11 继续以 `sync_跨核修改.xlsx` 为来源。每份包含基本信息、指令编码、操作语义、寄存器布局、与标准 RISC-V（含 V 扩展）的差异及修改记录。

core 内文档更新至 v0.2，其余自定义指令文档保持 v0.1。sync opcode=`0001011`（0x0B）；event/flag 为 5 位（0–31），group 为 6 位（0–63），pipe 为 4 位。Xt/rs1 为 64 位，索引位于指令 `[19:15]`；载荷布局见各指令文档。新 core 内工作簿未重新分配 opcode 或定义 Xt 载荷，这两项沿用现有文档。

核内场景的完整矩阵、使用示例及源表待确认项见 [AICore 内同步指令总览](docs/sync-isa/core_sync.md)。S / RTS 侧的标准 [FENCE](docs/sync-isa/fence.md) 单独说明，不占用自定义 sync ID。

| ISA ID | 指令形式 | 文档 |
| --- | --- | --- |
| 0 | pipe barrier | [bar](docs/sync-isa/bar.md) |
| 1 | 核内 set，立即数 | [set_flag_imm](docs/sync-isa/set_flag_imm.md) |
| 2 | wait，立即数 | [wait_flag_imm](docs/sync-isa/wait_flag_imm.md) |
| 3 | 核内 set，寄存器 | [set_flag_xt](docs/sync-isa/set_flag_xt.md) |
| 4 | wait，寄存器 | [wait_flag_xt](docs/sync-isa/wait_flag_xt.md) |
| 5 | 跨核点对点 set | [set_flag_remote_xt](docs/sync-isa/set_flag_remote_xt.md) |
| 6 | group set，立即数 | [SET_CROSS_CORE_imm](docs/sync-isa/SET_CROSS_CORE_imm.md) |
| 7 | group set，寄存器 | [SET_CROSS_CORE_xt](docs/sync-isa/SET_CROSS_CORE_xt.md) |
| 8 | 全核 group wait，立即数 | [WAIT_FLAG_DEV_imm](docs/sync-isa/WAIT_FLAG_DEV_imm.md) |
| 9 | 全核 group wait，寄存器 | [WAIT_FLAG_DEV_xt](docs/sync-isa/WAIT_FLAG_DEV_xt.md) |
| 10 | pipe 级 group wait，立即数 | [WAIT_FLAG_DEV_triggerp_imm](docs/sync-isa/WAIT_FLAG_DEV_triggerp_imm.md) |
| 11 | pipe 级 group wait，寄存器 | [WAIT_FLAG_DEV_triggerp_xt](docs/sync-isa/WAIT_FLAG_DEV_triggerp_xt.md) |

文件名后缀仅区分不同编码形式，不是新增汇编助记符。
