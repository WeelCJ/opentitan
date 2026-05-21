# HW Code Wiki

本目录是一份面向代码阅读与二次开发的 `hw/` 代码维基，聚焦于“从哪里开始看、各模块怎么分层、关键入口在哪里、如何构建/运行/验证”。

如果你的目标是查某个 IP 的规格或 DV 文档，请优先从 [hw/README.md](../../README.md) 与 [hw/ip/README.md](../../ip/README.md) 进入；本 Wiki 更偏“源码导览”。

## 快速入口

- Top 选择（Bazel）：[hw/top/README.md](../../top/README.md)
- 构建与 Verilator 聚合入口（Bazel）：[hw/BUILD](../../BUILD)
- 生成入口（regtool/topgen/cmdgen）：[hw/Makefile](../../Makefile)
- 工具链版本检查：[`hw/check_tool_requirements.py`](../../check_tool_requirements.py) / [`hw/tool_requirements.py`](../../tool_requirements.py)
- TopGen 示例（Earlgrey）：[hw/top_earlgrey/README.md](../../top_earlgrey/README.md)

## Wiki 目录

- [整体架构](./architecture.md)
- [模块与目录职责](./modules.md)
- [关键符号索引（模块/包/脚本/类/函数）](./key_symbols.md)
- [依赖关系（内部 + 外部）](./dependencies.md)
- [运行与验证工作流](./workflows.md)

## 读码建议（从“可运行”反推“可理解”）

1. 先选一个 top（默认 `earlgrey`）：理解 top 的 HJSON → TopGen → `rtl/autogen/top_<top>.sv` 的生成链路。
2. 再选一个 IP（例如 AES、SPI Host）：从 `rtl/<ip>.sv` 入口看 TL-UL/CSR/Alert/EDN 等通用骨架。
3. 最后看验证/构建：从 `//hw:verilator_real`（Bazel→FuseSoC→Verilator）或 `dvsim`（DV 前端）去追构建图与仿真入口。

