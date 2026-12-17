# 太维快速入门

用 Linux、Bash、Yosys 和 OpenROAD，在公开的双层 Nangate45 平台上跑通 GCD。第一次运行的目标是得到布线结果、寄生参数和时序报告。后面两节分别演示如何固定时钟树做布线对照，以及如何用自己的程序替换一个阶段。整个示例无需商业工具。

## 1. 获取配套版本

在新目录克隆主仓的 `Union` 分支。主仓已固定流程和工具的提交，直接使用这些版本即可。

```bash
git clone --branch Union --recurse-submodules https://github.com/CODA-Team/TaiWei.git
cd TaiWei
git rev-parse HEAD
git submodule status --recursive
```

保留版本输出。子模块行首的 `-` 表示尚未初始化，`+` 表示实际提交与主仓记录不同。需要复现指定版本时，核对主仓和子模块的提交，避免在有本地改动的工作树上强制切换版本。已有可用工作树的读者可以直接从下一节开始。

## 2. 准备工具

从 `TaiWei/` 开始。已有配套工具链时，跳过构建。新机器先参考 [ORFS-Research](https://github.com/ieee-ceda-datc/ORFS-Research/tree/b9f301f1d7aed90b6c87555de5bcf02b3a81965b) 准备依赖。若需系统级安装，可由管理员在 `ORFS-Research/` 下运行 `sudo ./setup.sh`。

```bash
(cd ORFS-Research && ./build_openroad.sh --local --threads 4)
```

进入流程目录后再加载环境。`env.sh` 以当前目录为 `FLOW_HOME`，默认从 `../ORFS-Research/tools/install/` 找工具。若工具装在其他位置，请先导出 `ORFS_DIR` 或 `OPENROAD_EXE`、`YOSYS_EXE` 的绝对路径。

```bash
cd TaiWei-Pin-3D
source ./env.sh
"$OPENROAD_EXE" -version
"$YOSYS_EXE" -V
command -v make tclsh python3
```

后续命令在这个目录的同一个 Bash 会话中执行。需要三维综合、原生三维详细布局或时钟树时，另见[原生三维集成指南](True-3D-Integration.md)。

## 3. 跑通 GCD

`variant` 是实验名。**从头启动会清理同名实验在 `results/`、`logs/`、`reports/` 和 `objects/` 下的内容。** 已有 `gcd_demo` 时，请换一个名字，或只执行下面的配置检查再跳到第 4 节。按可用 CPU 数调整 `NUM_CORES`。

```bash
export NUM_CORES=4
variant=gcd_demo
bash test/common/run_stage.sh nangate45_3D "$variant" openroad gcd ord-show-config
```

这一步只打印配置。先核对 `designs/nangate45_3D/gcd/` 下两份配置的生效值。`config2d.mk` 用于二维物理综合与划分，默认核心利用率为 60%。`config.mk` 用于三维后端，默认核心利用率为 40%，`SKIP_GRT_REPAIR=1`。确认后启动完整流程。

```bash
bash test/openroad/ORD_3D_NEW_FLOW.sh nangate45_3D "$variant" openroad gcd
```

## 4. 检查运行结果

先确认启动脚本成功退出，再检查同一 variant 下的文件。以下命令使用默认报告设置和平台自带的 OpenRCX 规则。

```bash
run=nangate45_3D/gcd/$variant
cat "logs/$run/openroad_final_summary.txt"
grep -E '^(worst slack|tns max|setup violation count|hold violation count)' "reports/$run/6_finish.rpt"
cat "reports/$run/5_route_drc_count.txt"
ls "results/$run"/6_final.{odb,def,v,sdc,spef}
ls "reports/$run/openroad_eval.json"
```

| 要检查什么 | 在哪里看 |
| --- | --- |
| setup 和 hold 是否满足约束 | `6_finish.rpt` 中的 `worst slack max` 和 `worst slack min` 分别对应 setup 和 hold。负值表示存在违例。 |
| 布线和电气规则 | `5_route_drc_count.txt` 给出布线 DRC 数量。最终汇总中的 ERC 另列最大转换时间、电容和扇出违例。 |
| 跨层互连 | 最终汇总中的 `Cross-Tier Nets` 按网计数，`HB VIA Count (Phys)` 按物理通孔计数。[划分切网数](https://github.com/CODA-Team/TaiWei-Pin-3D/blob/a092de281764881c917c86eebd154c85af06f2a8/DOC/gcd.md#three-different-counts) 还取决于划分时的网表和 IO 策略。 |
| 布局和布线图 | 默认保存在 `reports/$run/images/`。可在启动前执行 `export SKIP_STAGE_IMAGES=1` 跳过出图。 |

流程成功退出表示完成了执行步骤。即使布线 DRC 为零，仍需检查时序、电气违例和未约束端点。若发现 `.incomplete` 标记，请查对应阶段日志并修复后重跑该阶段，保留标记直到阶段成功完成。

可在[公开设计结果索引](https://github.com/CODA-Team/TaiWei-Pin-3D/blob/a092de281764881c917c86eebd154c85af06f2a8/DOC/baselines.md#published-runs-for-2026-12-17)中查看 12 组实验和单独的 Nangate45 GCD 发布验证。每个设计目录下的 `openroad_eval_2026-12-17.json` 保留实测值、单位、输入阶段和文件摘要。核验前请先确认起点和工艺一致。

## 5. 查看或重跑中间阶段

用 `--check` 打印将要读取的文件，无需显示器。下面两条命令分别查看 DesignOpt 的输入 `3_legalize` 和输出 `3_place`。去掉 `--check` 会打开 GUI，需要图形会话和支持 GUI 的 OpenROAD。

```bash
bash test/common/open_gui.sh nangate45_3D "$variant" gcd ord-design-opt --input --check
bash test/common/open_gui.sh nangate45_3D "$variant" gcd ord-design-opt --check
```

单步运行和连续续跑都会更新当前 variant。按目的选择其中一种。

- 已有 `5_route`，只重做寄生提取和最终报告。

```bash
bash test/common/run_stage.sh nangate45_3D "$variant" openroad gcd ord-final
```

- 已有 `4_cts`，从全局布线连续执行到最终报告。

```bash
START_FROM=ord-route-global bash test/openroad/ORD_3D_NEW_FLOW.sh nangate45_3D "$variant" openroad gcd
```

## 6. 对比两种布线设置

GCD 默认启用电阻感知全局布线（`TIMING_DRIVEN_ROUTING=1`），跳过全局布线后的分层增量修复（`SKIP_GRT_REPAIR=1`）。保留第 3 节的结果作为对照。下面从同一份 `4_cts` 出发，在新实验中只开启增量修复，并重新执行全局布线、详细布线和终评。

```bash
(
  set -e
  src=results/nangate45_3D/gcd/$variant
  trial=gcd_grt_on
  dst=nangate45_3D/gcd/$trial
  test ! -e "$src/4_cts.incomplete"
  for root in results logs objects reports; do
    if [[ -e "$root/$dst" || -L "$root/$dst" ]]; then
      echo "$root/$dst 已存在，请更换 trial 名称" >&2
      exit 1
    fi
  done
  mkdir "results/$dst"
  cp "$src"/4_cts.{def,v,sdc} "results/$dst/"
  SKIP_GRT_REPAIR=0 START_FROM=ord-route-global \
    bash test/openroad/ORD_3D_NEW_FLOW.sh nangate45_3D "$trial" openroad gcd
  cat "logs/$dst/openroad_final_summary.txt"
)
```

对照两份汇总中的 setup、hold、功耗、线长和 DRC，并在 `5_1_grt.log` 核对修复开关。`REUSE_2DPART_FROM_VARIANT` 只复用二维结果和划分，后续会重新布局和建树，适合从更早的阶段开始比较。流程仓库的 [GCD 历史实验](https://github.com/CODA-Team/TaiWei-Pin-3D/blob/a092de281764881c917c86eebd154c85af06f2a8/DOC/gcd.md#reference-run) 记录了当时的提交与工具版本，数值仅供参考。

## 7. 接入自己的算法

先用随仓库提供的示例检查接口。它从 `3_legalize` 读取布局和网表，原样复制到 `3_place`，不执行优化。使用新的 `FLOW_VARIANT`，保留原始运行。

```bash
make external-design-opt DESIGN_CONFIG=designs/nangate45_3D/gcd/config.mk \
  SOURCE_VARIANT="$variant" FLOW_VARIANT=gcd_trial \
  EXTERNAL_TOOL=./util/example_design_opt.py
```

工具写回 DEF 和 Verilog，太维沿用原始 SDC，检查结构并调用 OpenROAD 做物理检查。查看 `results/nangate45_3D/gcd/gcd_trial/3_place.{def,v,sdc}` 后，按终端打印的命令从 `ord-cts` 续跑。接入真实优化器时替换 `EXTERNAL_TOOL`，按需要[启用逻辑等价检查](https://github.com/CODA-Team/TaiWei-Pin-3D/blob/a092de281764881c917c86eebd154c85af06f2a8/DOC/stage_exchange.md#logic-equivalence)。[阶段表](https://github.com/CODA-Team/TaiWei-Pin-3D/blob/a092de281764881c917c86eebd154c85af06f2a8/DOC/stage_exchange.md#pick-a-boundary) 列出了所有接口的输入、必交文件和续跑位置。

## 8. 预览批量任务

批量实验可先用 `python3 run_experiments.py --flow ord --tech nangate45_3D --case gcd --run-only --list` 查看任务。去掉 `--list` 才会运行，默认实验名为 `openroad`。保留 `--run-only` 即可使用 OpenROAD 原生报告，省略该选项还会启动依赖 Innovus 的评测。

## References

Please cite the following paper when using TaiWei.

Liwen Jiang, Andrew B. Kahng, **Zhiang Wang** (corresponding author), and Zhiyu Zheng. [Invited: Toward Sustainable and Transparent Benchmarking for Academic Physical Design Research](https://doi.org/10.1145/3764386.3779611). *Proceedings of the 2026 International Symposium on Physical Design (ISPD ’26)*, pp. 245–253.

## Acknowledgments

The work of Liwen Jiang, Zhiang Wang and Zhiyu Zheng is supported partly by AI for Science Program, Shanghai Municipal Commission of Economy and Informatization (2025-GZL-RGZN-BTBX-02038), and partly by Fudan Kunpeng&Ascend Center of Cultivation. Experimental studies are performed at the Fudan Kunpeng&Ascend Center of Cultivation, Fudan University.
