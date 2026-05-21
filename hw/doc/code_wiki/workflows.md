# 运行与验证工作流

本页把 `hw/` 常见工作流整理成“可复制粘贴”的命令清单，并给出每条路径的入口文件/配置文件指向。

## 0. 环境准备（系统依赖 + Python）

官方新手入口在 `doc/getting_started/`，其中与硬件最相关的三份文档：

- Verilator：`../../../doc/getting_started/setup_verilator.md`
- DV：`../../../doc/getting_started/setup_dv.md`
- FPGA：`../../../doc/getting_started/setup_fpga.md`

典型安装步骤（Ubuntu）：

```sh
cd $REPO_TOP
sed '/^#/d' ./apt-requirements.txt | xargs sudo apt install -y

sudo apt install python3-venv
python3 -m venv .venv
source .venv/bin/activate
pip3 install "setuptools<66.0.0"
pip3 install -r python-requirements.txt --require-hashes
```

## 1. 工具链版本自检（推荐）

```sh
cd $REPO_TOP
python3 hw/check_tool_requirements.py
```

版本门槛定义在 [hw/tool_requirements.py](../../tool_requirements.py)。

## 2. 生成（regtool / topgen / cmdgen）

硬件侧批量生成入口在 [hw/Makefile](../../Makefile)：

- 生成列出的 IP 寄存器 collateral：

```sh
make -C hw regs
```

- 生成列出的 top：

```sh
make -C hw top
```

- 生成 + 更新文档命令片段（仓库内所有 `*.md`）：

```sh
make -C hw cmdgen
```

## 3. Bazel Top 选择（影响构建图）

默认 top 为 `earlgrey`。切换 top 的方式：

```sh
cd $REPO_TOP
./bazelisk.sh build --//hw/top=darjeeling //hw/top:uart_c_regs
```

说明见 [hw/top/README.md](../../top/README.md)。

## 4. Verilator：在仿真 SoC 上跑软件测试（开源路径）

典型“一键跑”方式（Bazel 会自动构建 Verilator 模型 + ROM/Flash/OTP 镜像，并通过 `opentitantool` 连接 UART 输出）：

```sh
cd $REPO_TOP
bazel test --test_output=streamed //sw/device/tests:uart_smoketest_sim_verilator
```

如果需要先单独构建 Verilator 模型（不跑测试）：

```sh
cd $REPO_TOP
./bazelisk.sh build //hw:verilator
```

硬件侧 Verilator 聚合入口在 [hw/BUILD](../../BUILD) 的 `//hw:verilator_real` / `//hw:verilator`。

## 5. DV：dvsim + *_sim_cfg.hjson（商业仿真器路径）

DV 的入口是 `dvsim` 命令 + DUT 对应的 `*_sim_cfg.hjson` 配置文件。

- 跑 top 级 smoke（CI 常用示例）：

```sh
cd $REPO_TOP
dvsim hw/top_earlgrey/dv/top_earlgrey_sim_cfgs.hjson -i smoke --fixed-seed=1
```

- 跑某个 IP 的单测（示意）：

```sh
dvsim hw/ip/<dut>/dv/<dut>_sim_cfg.hjson -i <testname> --fixed-seed=<seed>
```

DV 方法论与参数含义见 `../../../doc/getting_started/setup_dv.md`。

## 6. FPGA：bitstream 构建与 splice（板级路径）

FPGA 入口在 `//hw/bitstream`，同时 Bazel 支持把 ROM/OTP 镜像“拼接”进缓存 bitstream（推荐）。

- 从零综合（示例：test ROM）：

```sh
cd $REPO_TOP
export BOARD=cw340
bazel build //hw/bitstream/vivado:fpga_${BOARD}_test_rom
```

- splice（示例：指定 OTP + exec_env）：

```sh
cd $REPO_TOP
bazel build \
  --//hw/bitstream/universal:otp=//hw/top_earlgrey/data/otp:img_dev \
  --//hw/bitstream/universal:env=//hw/top_earlgrey:fpga_cw310_rom_with_fake_keys \
  //hw/bitstream/universal:splice
```

Bitstream 与 splice 机制说明见 [hw/bitstream/README.md](../../bitstream/README.md) 与 `../../../doc/getting_started/setup_fpga.md`。

