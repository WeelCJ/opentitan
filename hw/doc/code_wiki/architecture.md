# 整体架构

`hw/` 目录包含 OpenTitan 的硬件 RTL、顶层 SoC 集成、验证/形式/综合流程的公共基础设施，以及与 Bazel/FuseSoC 集成的构建入口。

从“数据与生成”角度看，硬件仓库的核心链路是：

```text
HJSON/YAML 规格数据
  ├─ IP 规格: hw/ip/<ip>/data/*.hjson
  ├─ Top 规格: hw/top_<top>/data/top_<top>.hjson (+ xbar_*.hjson, seed.*.hjson)
  └─ DV/生成配置: hw/**/dv/*sim_cfg*.hjson, hw/dv/tools/**, *.core
        ↓
生成工具 (util/*)
  ├─ regtool.py: 由 IP HJSON 生成寄存器 RTL/文档/DV RAL 等
  ├─ topgen.py: 由 Top HJSON 生成 top_*.sv / xbar / PLIC 等
  ├─ tlgen: 由 xbar HJSON 生成 crossbar RTL
  └─ cmdgen.py: 在文档中填充可执行命令片段（仓库级）
        ↓
可构建/可仿真的 RTL & DV 胶水代码
  ├─ 手写 RTL: hw/ip/*/rtl, hw/vendor/**, hw/dv/**
  └─ 生成 RTL: hw/top_<top>/rtl/autogen/**, hw/top_<top>/ip_autogen/**
        ↓
构建与运行
  ├─ Bazel: //hw:verilator (FuseSoC→Verilator)
  ├─ DV: dvsim + *_sim_cfg.hjson (商业仿真器)
  └─ FPGA: Bazel→FuseSoC→Vivado (bitstream / splice)
```

## 分层与边界

### 1) 构建系统层：Bazel + FuseSoC

- Bazel 是仓库级主构建系统；硬件侧入口聚合在 [hw/BUILD](../../BUILD)。
- FuseSoC 负责解析 `.core` 中的依赖图、收集 RTL/脚本、并在不同 target 下驱动后端（例如 Verilator 或 Vivado）。
- Bazel 通过 `fusesoc_build` 规则把 FuseSoC 纳入构建图：`//hw:verilator_real` → 输出 Verilator 可执行模型（`output_groups` 与 `systems` 由 top 选择决定）。

### 2) 配置/生成层：HJSON 为事实来源

OpenTitan 大量“硬件事实”（寄存器映射、地址空间、互联拓扑、interrupt/alert 列表等）不直接手写在 RTL 中，而是放在 HJSON 里生成：

- IP 规格与寄存器：`hw/ip/<ip>/data/<ip>.hjson`（由 `regtool.py` 消费）
- Top 集成：`hw/top_<top>/data/top_<top>.hjson` 与 `data/xbar_*.hjson`（由 `topgen.py`/`tlgen` 消费）

以 Earlgrey 为例，[hw/top_earlgrey/README.md](../../top_earlgrey/README.md) 明确指出：

- `rtl/top_earlgrey.sv`、crossbar、PLIC 等为生成文件，不建议手工修改。
- 生成命令示例：`../../util/topgen.py -t data/top_earlgrey.hjson -o . -v`

### 3) RTL 集成层：Top / IP / Prim / Vendor

- **Top（SoC 级）**：`hw/top_<top>/rtl/autogen/top_<top>.sv` 是 SoC 集成入口（实例化各 IP、互联、时钟复位、pad/pinmux、IRQ/alert 聚合等）。
- **IP（可复用模块）**：`hw/ip/<ip>/rtl/<ip>.sv` 通常是 IP 顶层 wrapper；内部按“寄存器文件 + core”分层。
- **Prim（底层原语库）**：`lowrisc:prim:*` 贯穿全仓，提供通用 flop/ram/clock/util 等实现与断言宏等（几乎所有模块依赖它）。
- **Vendor（第三方核）**：`hw/vendor/**` vendor 化引入 CPU（Ibex）与调试模块等，通过 `.core` 依赖被 Top 拉入。

### 4) 验证层：DV / Formal / Lint

- `hw/dv/`：公共 DV collateral（SV、DPI、verilator 配置、脚本）。
- `hw/**/dv/`：IP/Top 自身的 testbench、sequence、cfg（hjson）与 core 描述。
- `hw/formal/`、`hw/lint/`：形式验证与 lint 的公共流程入口，通常也由 `dvsim` 作为统一前端驱动（见 [hw/README.md](../../README.md)）。

## Top 选择机制（影响全仓编译图）

`//hw/top:top` 是一个 Bazel 的 `string_flag`，用来选择构建目标 SoC top（默认 `earlgrey`）。该机制会影响：

- 生成的 top-specific headers/DT/链接脚本等（供软件侧使用）
- Verilator/FuseSoC 选择的 `system`（即顶层 `.core`）

详情见 [hw/top/README.md](../../top/README.md)。

