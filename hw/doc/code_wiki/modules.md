# 模块与目录职责

本页从“目录即模块”的角度解释 `hw/` 组织方式，以及最常见的源码入口与改动点。

## 根目录关键入口文件

- [hw/BUILD](../../BUILD)：硬件侧 Bazel 聚合入口（`//hw:verilator_real` 等）
- [hw/Makefile](../../Makefile)：批量生成入口（regtool/topgen/cmdgen）
- [hw/check_tool_requirements.py](../../check_tool_requirements.py)：硬件工具链版本检查脚本入口
- [hw/tool_requirements.py](../../tool_requirements.py)：工具最低版本数据源
- [hw/check_tool_requirements.core](../../check_tool_requirements.core)：FuseSoC core 描述（工具检查相关）

## hw/ip：可复用 IP Blocks

位置：`hw/ip/<ip>/`

典型结构（不同 IP 会略有差异）：

- `rtl/`：RTL 实现；通常存在 `<ip>.sv`（顶层 wrapper）与 `<ip>_core.sv`（核心 datapath/control）
- `data/`：HJSON 规格（寄存器、参数、接口描述等），是 `regtool.py` 的输入
- `dv/`：UVM testbench 与 `*_sim_cfg.hjson`（由 `dvsim` 驱动）；也可能含 `sva/`、`cov/`
- `doc/`：设计规格 / DV 文档（不少 IP 的 README 会指向这里）
- `*.core`：FuseSoC core 描述，声明 sources / depend / targets
- `BUILD` / `defs.bzl`：Bazel 侧规则与宏封装（并非每个 IP 都一致）

导航入口：

- IP 总览表：[hw/ip/README.md](../../ip/README.md)
- 以 AES 为例：顶层 wrapper 在 [aes.sv](../../ip/aes/rtl/aes.sv)

常见改动点：

- 修改寄存器/CSR：优先改 `data/<ip>.hjson`，再通过 regtool 流程生成/更新 collateral。
- 修改功能逻辑：通常改 `rtl/<ip>_core*.sv` 或相关子模块。

## hw/top：Top 选择与 top-specific 产物导出

位置：`hw/top/`

职责：

- 提供 `//hw/top:top` 作为构建配置开关（默认 `earlgrey`）
- 向软件/规则层暴露 top-specific headers、DT、链接脚本、top 描述等
- 提供辅助宏（条件依赖/兼容性约束）

入口文档：[hw/top/README.md](../../top/README.md)

## hw/top_<top>：具体 SoC Top（Earlgrey / Darjeeling / EnglishBreakfast）

位置：`hw/top_earlgrey/`、`hw/top_darjeeling/`、`hw/top_englishbreakfast/`

典型结构：

- `data/`：Top HJSON（`top_<top>.hjson`）、crossbar HJSON（`xbar_*.hjson`）、seed 配置（`*_seed.<mode>.hjson`）
- `rtl/`：top-level RTL；其中 `rtl/autogen/` 为 TopGen 生成物（`top_<top>.sv`, `*_pkg.sv`, `xbar_*.sv`, `rv_plic*.sv` 等）
- `ip/`：top-local 的手写 IP 或 top-local xbar 描述（例如 `ip/xbar_main/`）
- `ip_autogen/`：由 TopGen/ipgen/regtool 生成的 top-specific IP（例如 `pinmux`, `rstmgr`, `rv_plic` 等）
- `dv/`：top-level DV（整机回归与 chip 级 testbench），入口配置如 `top_<top>_sim_cfgs.hjson`
- `*.core`：FuseSoC systems/cores（例如 `chip_<top>_verilator.core`, `chip_<top>_<board>.core`）

导航入口：

- Earlgrey 生成说明：[hw/top_earlgrey/README.md](../../top_earlgrey/README.md)
- SoC 顶层（生成）：`hw/top_earlgrey/rtl/autogen/top_earlgrey.sv`（与 top 同名）
- Verilator 平台封装：`hw/top_earlgrey/rtl/chip_earlgrey_verilator.sv`

常见改动点：

- 添加/移除外设：改 `data/top_<top>.hjson`（并同步 crossbar/interrupt 等字段），再跑 topgen。
- 修改互联拓扑：改 `data/xbar_*.hjson`（由 tlgen 生成 xbar RTL）。
- 芯片 IO 映射：通常在 `chip_<top>_*` 或 padring/pinmux 配置中改。

## hw/dv：公共 DV Collateral

位置：`hw/dv/`

职责：

- 提供通用 SV/DPI/verilator 支持代码，供各 IP/top DV 复用
- 提供 FuseSoC generators（例如 RAL 生成器）与仿真工具脚本

入口文档：[hw/dv/README.md](../../dv/README.md)

关键工具示例：

- `hw/dv/tools/ralgen/ralgen.py`：FuseSoC generator，通过调用 `util/regtool.py` 或 `util/topgen.py` 生成 UVM RAL 包。

## hw/formal / hw/lint / hw/syn：形式验证、静态检查与综合

- `hw/formal/`：形式验证流程入口与脚本（包括 sec_cm、prim、ip 等维度）
- `hw/lint/`：lint 公共 core 与配置（verible/ascentlint/verilator lint 等）
- `hw/syn/`：综合相关的公共入口（不同目标/后端可能有不同细节）

这些流程通常由 `dvsim` 作为统一前端进行调度（见 [hw/README.md](../../README.md)）。

## hw/bitstream：FPGA Bitstream 与 Splice 机制

位置：`hw/bitstream/`

职责：

- 管理预编译 bitstream、以及 ROM/OTP splice（替换默认值）相关规则
- 提供 `//hw/bitstream:*` 目标与 `opentitan_test` 的 bitstream 注入机制

入口文档：[hw/bitstream/README.md](../../bitstream/README.md)

## hw/vendor：第三方/外部依赖核

位置：`hw/vendor/`

典型内容：

- `lowrisc_ibex/`：Ibex CPU（RISC‑V 核）
- `pulp_riscv_dbg*`：RISC‑V Debug Module

这些模块通常也以 `.core` 描述依赖，并由 top 的 `.core` 间接拉入构建。

## hw/ip_templates / hw/data / hw/doc

- `hw/ip_templates/`：IP 模板（用于生成/派生新 IP，含 `.tpl`）
- `hw/data/`：项目级通用配置（例如 common_project_cfg.hjson）
- `hw/doc/`：硬件侧文档索引（本 Wiki 也位于该目录下）

