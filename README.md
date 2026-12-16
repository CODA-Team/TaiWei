<div align="center">
  <img src="images/logo.png" alt="太维 TaiWei" width="80">
</div>

# 太维（TaiWei）三维系统集成自主智能物理设计平台

太维是一套面向三维芯片物理设计研究的开源平台。给定 RTL 和时序约束，默认流程用 Yosys 和 OpenROAD 完成综合，将设计划分到两层面对面键合的芯片上，再完成布局、时钟树综合、布线和寄生参数提取。

**换一个布局算法，布线后的时序还会改善吗？** 你可以从同一份平面规划出发，只替换全局布局，让太维继续完成合法化、优化、时钟树和布线，再比较两次设计的时序、功耗和布线违例。

[跑通第一个设计](DOC/TaiWei-QuickStart.md) · [查看阶段和脚本](https://github.com/CODA-Team/TaiWei-Pin-3D/blob/7daf8131f678c356dc8962a32bfd6cc79c280957/DOC/openroad_3d_cooptimization_strategy.md#stage-map) · [用 GCD 做对照实验](DOC/TaiWei-QuickStart.md#6-对比两种布线设置) · [接入自己的算法](DOC/TaiWei-QuickStart.md#7-接入自己的算法) · [使用原生三维算法](DOC/True-3D-Integration.md)

## 从一个设计开始

[快速入门](DOC/TaiWei-QuickStart.md) 从克隆主仓 `Union` 分支和准备工具链开始。示例使用小型的最大公约数电路 GCD 和公开的双层 Nangate45 平台，全程使用开源工具。

工具就绪后，在 `TaiWei-Pin-3D/` 下运行以下命令。第一条显示二维和三维配置，成功后第二条命令会启动完整流程。**从头运行会清理同名实验的产物**，请给需要保留的每次运行选择不同的实验名（variant）。

```bash
NUM_CORES=4 bash test/common/run_stage.sh nangate45_3D gcd_demo openroad gcd ord-show-config &&
NUM_CORES=4 bash test/openroad/ORD_3D_NEW_FLOW.sh nangate45_3D gcd_demo openroad gcd
```

先看 `logs/nangate45_3D/gcd/gcd_demo/openroad_final_summary.txt` 中的时序、功耗和布线违例，再到 `reports/nangate45_3D/gcd/gcd_demo/6_finish.rpt` 检查具体路径。打开 [GCD 布局与布线示例](https://github.com/CODA-Team/TaiWei-Pin-3D/blob/7daf8131f678c356dc8962a32bfd6cc79c280957/DOC/gcd.md#inspect-placement-and-routing) 可以分别查看两层布局和全局布线拥塞。

## 一个设计怎样分成两层

1. **先取得二维布局。** 综合、平面规划、IO 放置和物理优化为划分器提供网表、时序约束和单元位置。
2. **确定每个实例所属的层。** TritonPart 在多个面积平衡约束下求解。流程选取划分结果，将实例映射到上、下层单元库，并检查 tie cell 的连接。
3. **分别安排两层的空间。** 两层共用平面边界，各自放置宏块、构建供电网络并进行布局和合法化。不同层的单元可以占用相同的平面坐标，重叠检查在各层内进行。
4. **用布线结果检验早期决策。** 分层优化之后构建时钟树，在完整金属堆栈上统一布线。报告分别统计跨层网和物理键合通孔，一条跨层网可能使用多个通孔。

![太维平台架构](images/taiwei.png)

## 在太维上可以研究什么

| 研究问题 | 可以改动的环节 | 需要一起观察的结果 |
| --- | --- | --- |
| 哪些逻辑应当放在同一层？ | 划分算法、宏块分配、IO 归属 | 每层面积、切网数、布线后的跨层网和键合通孔 |
| 供电网占用了多少信号布线资源？ | 分层 PDN 的金属层、间距和条带宽度 | 拥塞、可用走线资源、布线违例 |
| 布局和优化能否缩短关键路径？ | 全局布局、合法化、DesignOpt | 线长、单元面积、寄生提取后的时序和功耗 |
| 时钟信号怎样到达另一层？ | 时钟树综合（CTS）、跨层时钟拓扑 | 延迟、偏斜、setup 和 hold |
| 跨层连接怎样落到实际金属上？ | 全局布线、详细布线和接入策略 | 实际通孔数、绕线、DRC 和电气违例 |

**系统工艺协同优化（STCO）** 可以从一个具体问题开始。保持 RTL 和时钟目标一致，分别选用同构与异构堆栈，观察换用上层工艺后，哪些逻辑值得搬到上层。每次都要重新生成符合该工艺的单元映射、行和布线资源，记录单元库、RC 模型与活动率假设。仓库提供的模型用于研究比较，结论受模型适用范围限制。

## 怎样接入自己的算法

- **已有可执行程序。** 从 [13 个可替换的阶段](https://github.com/CODA-Team/TaiWei-Pin-3D/blob/7daf8131f678c356dc8962a32bfd6cc79c280957/DOC/stage_exchange.md#pick-a-boundary) 中选择一个。例如 `make external-global-place` 读取 `2_floorplan`，工具只需写回连接关系不变的 DEF。太维检查结果后，给出从 `ord-legalize` 继续的命令。
- **开发 Yosys 或 OpenROAD 内部算法。** [原生三维集成指南](DOC/True-3D-Integration.md) 给出三维综合、详细布局和时钟树的源码位置、输入和续跑命令。

## 代码和文档

| 目录 | 从这里开始 |
| --- | --- |
| [TaiWei-Pin-3D](https://github.com/CODA-Team/TaiWei-Pin-3D/tree/7daf8131f678c356dc8962a32bfd6cc79c280957) | `test/` 提供运行入口，`designs/` 保存案例设置，`platforms/` 定义工艺，Makefile 将各阶段连接到主 Tcl。 |
| [ORFS-Research](https://github.com/ieee-ceda-datc/ORFS-Research/tree/b9f301f1d7aed90b6c87555de5bcf02b3a81965b) | 构建配套的 OpenROAD 和 Yosys，开发底层算法。 |
| [TaiWei-flow-Agent](https://github.com/CODA-Team/TaiWei-flow-Agent/tree/deba808e28d37335b74beb8e3bbc28130dac1697) | 可选的自动化实验和参数搜索。 |

主仓库通过 Git 子模块固定依赖版本。复现实验时请同时记录主仓库、流程仓库和工具版本。[跨工具实验](https://github.com/CODA-Team/TaiWei-Pin-3D/blob/7daf8131f678c356dc8962a32bfd6cc79c280957/DOC/cadence_3d_cooptimization_strategy.md#switching-tools) 需要相应的商业工具和许可。

## 平台演示

![太维平台演示](images/taiwei-demo.avif)

[播放或下载演示视频](images/taiwei-demo.mp4)

## 产业合作

项目计划依托 EDA² 平台的工程环境与评测体系，与产业伙伴共同验证三维系统集成设计方法和工具。

<table style="border: none; border-collapse: collapse;">
<tr>
<td align="center" width="200" style="padding: 20px; border: none;">
<img src="images/Empyrean-logo.png" alt="华大九天" style="max-width: 180px; max-height: 100px;">
</td>
<td align="center" width="200" style="padding: 20px; border: none;">
<img src="images/pftn-logo.png" alt="培风图南" style="max-width: 180px; max-height: 100px;">
</td>
<td align="center" width="200" style="padding: 20px; border: none;">
<img src="images/univista-logo.svg" alt="上海合见工软" style="max-width: 180px; max-height: 100px;">
</td>
<td align="center" width="200" style="padding: 20px; border: none;">
<img src="images/EDA2-logo.png" alt="EDA²平台" style="max-width: 180px; max-height: 100px;">
</td>
</tr>
</table>

## 联系方式

欢迎就技术交流、科研合作及产业合作与我们联系。

[王志昂](https://icmne.fudan.edu.cn/97/b8/c48925a759736/page.htm)，复旦大学集成芯片与系统全国重点实验室、集成电路与微纳电子创新学院助理教授 · [zhiangwang@fudan.edu.cn](mailto:zhiangwang@fudan.edu.cn)
