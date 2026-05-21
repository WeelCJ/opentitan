# 依赖关系（内部 + 外部）

本页把 `hw/` 的依赖分成两类：

- 外部依赖：构建系统、Python 工具、EDA 工具等
- 内部依赖：Top/IP/Prim/Vendor 之间的 RTL 依赖边，以及构建聚合方式

## 外部依赖

### Bazel（Bzlmod）

- 仓库使用 Bazel 作为主构建系统，外部规则与工具链通过 Bzlmod 声明：
  - `MODULE.bazel`：`../../../MODULE.bazel`
  - `.bazelrc`：`../../../.bazelrc`
- 硬件侧主要入口包为 `//hw`（见 [hw/BUILD](../../BUILD)）。

### Python 工具依赖（生成/验证前端）

硬件相关的 Python 工具主要依赖以下包（以“运行硬件流程”为视角）：

- `fusesoc`：硬件 core 依赖解析与后端驱动
- `dvsim`：DV/FPV/lint 等流程的统一前端（驱动 HJSON cfg）
- `edalize`：FuseSoC 后端抽象层

对应依赖声明与锁定文件：

- `pyproject.toml`：`../../../pyproject.toml`
- `python-requirements.txt`（带 hash 锁定）：`../../../python-requirements.txt`

### EDA/外部工具（版本门槛）

硬件流程对工具版本敏感，最低版本由 [hw/tool_requirements.py](../../tool_requirements.py) 定义，并由 [hw/check_tool_requirements.py](../../check_tool_requirements.py) 检查：

- `python>=3.10`
- `verilator>=4.210`（按需）
- `verible`（按需，带 commit/hash 风格版本号）
- `vcs>=2022.06-SP2`（按需）
- `vivado>=2021.1`（按需）

## 内部依赖（RTL/模块维度）

### 依赖事实来源：FuseSoC `.core`

在硬件侧，“谁依赖谁”主要不是由 Bazel `deps` 表达，而是由 FuseSoC `.core` 中的 `depend:` 表达（Bazel 通过 `fusesoc_build` 把这张依赖图纳入构建）。

例：Earlgrey 顶层依赖列表位于 [top_earlgrey.core](../../top_earlgrey/top_earlgrey.core) 的 `filesets.files_rtl_generic.depend`，其中包含：

- 基础骨架：`lowrisc:ip:tlul`、`xbar_main/xbar_peri`
- 通用底座：`lowrisc:prim:all`（以及部分细分 prim）
- 外设与安全模块：`lowrisc:ip:aes/uart/spi_host/...`
- top-specific 生成 IP：`lowrisc:earlgrey_ip:pinmux/rstmgr/clkmgr/...`
- 可选 partner/macro：例如 `otp_macro`（通过条件选择）

### Bazel 聚合方式（//hw 的角色）

硬件侧 Bazel 目前以“聚合”方式组织 RTL（把 `//hw/...` 大量文件打包给 FuseSoC/Verilator），入口在 [hw/BUILD](../../BUILD)：

- `filegroup(name="rtl_files")`：glob `//hw/**` 并排除 `**/dv/**` 与 `doc/**`，再补回必要的 DV 宏
- `fusesoc_build(name="verilator_real")`：把 RTL + DV common + DPI + verilator 文件作为输入，构建 `target="sim"` 的 Verilator 模型
- `systems` / `output_groups`：由 top 选择（`//hw/top:top`）决定

### 高层依赖图（概览）

```text
//hw (Bazel 聚合)
  └─ fusesoc_build(verilator_real / vivado 等)
        └─ system = top_<top> (由 --//hw/top 选择)
              └─ top_<top>.core
                    ├─ prim:* (底层库)
                    ├─ tlul + xbar_* (互联骨架)
                    ├─ ip:* (外设/安全模块)
                    └─ vendor:* (CPU/Debug 等第三方核)
```

### 关键“高耦合”依赖点（改动影响面大）

- `tlul` + `xbar_*`：决定绝大多数 IP 的寄存器访问路径与互联拓扑；top 集成变化通常会牵动这里。
- `prim:*`：几乎所有模块共同依赖的实现底座（对综合/仿真/形式一致性影响最大）。
- top-specific `*_pkg.sv`：地址空间/常量包变化会影响软件侧生成 headers/DT、以及 testbench 中的地址/实例枚举。

