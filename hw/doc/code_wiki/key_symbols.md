# 关键符号索引（模块/包/脚本/类/函数）

本页给出 `hw/` 中最常被“追调用链”的关键入口，帮助从一个可运行目标（仿真/FPGA/DV）快速定位到 RTL 与生成数据源。

## 顶层集成（Top / Chip）

### 生成的 SoC 顶层模块

- `module top_<top>`：SoC 集成入口（实例化 IP、xbar、PLIC、复位/时钟域、pinmux/padring 等）
  - Earlgrey：[`hw/top_earlgrey/rtl/autogen/top_earlgrey.sv`](../../top_earlgrey/rtl/autogen/top_earlgrey.sv)
  - Darjeeling：`hw/top_darjeeling/rtl/autogen/top_darjeeling.sv`（同目录结构）

典型特征：

- 文件头会标注生成命令（由 `util/topgen.py` 生成）。
- 参数列表按 IP 自动推导，常用于让不同平台/测试模式覆盖配置。

### Verilator 平台封装（chip_<top>_verilator）

- `module chip_earlgrey_verilator`：把仿真侧 GPIO/UART/SPI/USB 等 IO 映射到 top 的 mio/dio/pinmux，最后实例化 `top_earlgrey`
  - [`hw/top_earlgrey/rtl/chip_earlgrey_verilator.sv`](../../top_earlgrey/rtl/chip_earlgrey_verilator.sv)

从“软件跑在仿真上”的路径追踪时，`chip_*_verilator` 往往是硬件侧的第一站。

### Top 常量包（地址空间/枚举/尺寸）

- `package top_earlgrey_pkg`：Top 级常量（寄存器 base addr、memory map 等），是软件侧生成 headers/DT 的核心输入之一  
  - `hw/top_earlgrey/rtl/autogen/top_earlgrey_pkg.sv`（同 autogen 目录）

## IP 的通用骨架（TL‑UL → CSR → Core → IRQ/Alert/IO）

OpenTitan 的大多数 comportable IP 顶层 wrapper 都遵循类似结构：

1. TL‑UL 总线端口：`tlul_pkg::tl_h2d_t tl_i` / `tlul_pkg::tl_d2h_t tl_o`
2. CSR “桥接信号”：`<ip>_reg2hw_t reg2hw; <ip>_hw2reg_t hw2reg;`
3. 寄存器文件实例：`<ip>_reg_top`（通常由 regtool 生成）
4. Core 实现：`<ip>_core`（手写 datapath/control）
5. 安全侧带通道：`prim_alert_pkg::alert_rx_t/alert_tx_t` 等

### AES（示例：包含 EDN / LC / Key sideload）

- `module aes`：顶层 wrapper，汇聚 TL‑UL、alert、EDN、life cycle、keymgr sideload 等接口  
  - [`hw/ip/aes/rtl/aes.sv`](../../ip/aes/rtl/aes.sv)
- `aes_reg_top`：CSR 寄存器文件实例（`reg2hw/hw2reg` 的生产者/消费者）  
  - 直接在 [aes.sv](../../ip/aes/rtl/aes.sv) 中被实例化（`u_reg`）

读码切入点建议：

- 先看 `aes_reg_top` 的端口连接，确定哪些 CSR 控制了 core 的关键状态机与数据路径。
- 再沿着 `edn_req/edn_ack` 等信号进入 PRNG/EDN arbitration 逻辑，理解安全随机数的依赖边界。

### SPI Host（示例：寄存器 + FIFO window + Core）

- `module spi_host`：顶层 wrapper（TL‑UL + alert + 可选 RACL + SPI IO）  
  - [`hw/ip/spi_host/rtl/spi_host.sv`](../../ip/spi_host/rtl/spi_host.sv)
- `spi_host_reg_top`：寄存器文件 + FIFO window（`tl_win_o/tl_win_i`）  
  - 在 [spi_host.sv](../../ip/spi_host/rtl/spi_host.sv) 内实例化（`u_reg`）
- `module spi_host_core`：核心传输引擎（命令/数据路径、移位寄存器、FSM）  
  - [`hw/ip/spi_host/rtl/spi_host_core.sv`](../../ip/spi_host/rtl/spi_host_core.sv)

## 工具链与生成脚本入口（Python）

### 硬件工具链版本检查

- `check_tool_requirements.py`
  - `class ToolReq`：版本检查抽象（运行 `<tool> --version`，解析并比较语义版本）
  - `class VerilatorToolReq / VeribleToolReq / VivadoToolReq`：对不同工具定制版本解析策略  
  - [`hw/check_tool_requirements.py`](../../check_tool_requirements.py)
- 版本要求数据：[`hw/tool_requirements.py`](../../tool_requirements.py)

### RAL 生成器（FuseSoC generator）

- `hw/dv/tools/ralgen/ralgen.py: main()`
  - 输入：FuseSoC generator API 的 YAML（包含 `ip_hjson` 或 `top_hjson` 等参数）
  - 行为：调用 `util/regtool.py` 或 `util/topgen.py` 生成 UVM RAL package  
  - [`hw/dv/tools/ralgen/ralgen.py`](../../dv/tools/ralgen/ralgen.py)

## 构建/运行相关的关键目标

- Verilator 模型聚合目标（Bazel→FuseSoC→Verilator）：`//hw:verilator_real` 与 `//hw:verilator`
  - 定义位置：[`hw/BUILD`](../../BUILD)
- Top 选择开关：`//hw/top:top`（`--//hw/top=<earlgrey|darjeeling|...>`）
  - 文档：[`hw/top/README.md`](../../top/README.md)
- 生成入口（Makefile）：
  - `make -C hw regs`：对列出的 IP 运行 `util/regtool.py`
  - `make -C hw top`：对列出的 top 运行 `util/topgen.py`
  - `make -C hw cmdgen`：对仓库内所有 `*.md` 运行 `util/cmdgen.py`  
  - 定义位置：[`hw/Makefile`](../../Makefile)

## 依赖图事实来源（FuseSoC .core）

当你需要回答“某个 top 为什么把这个 IP 拉进来了”时，`.core` 的 `depend:` 是最直接的事实来源：

- Earlgrey top core：[`hw/top_earlgrey/top_earlgrey.core`](../../top_earlgrey/top_earlgrey.core)
- 其他 top 类似：`hw/top_<top>/top_<top>.core`

