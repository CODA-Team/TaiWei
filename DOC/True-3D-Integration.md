# TaiWei True-3D Flow Integration

The [GCD quick start](TaiWei-QuickStart.md) uses 2D physical synthesis and partitioning, per-tier legalization, and two CTS passes. The three experiments below replace different parts of that flow. Run them independently. Only the 3D-Syn example needs a commercial synthesis license.

If your algorithm runs as a separate executable, use the [external stage interface](https://github.com/CODA-Team/TaiWei-Pin-3D/blob/7daf8131f678c356dc8962a32bfd6cc79c280957/DOC/stage_exchange.md) to exchange DEF, Verilog and SDC files. This guide covers algorithms built into the research versions of Yosys and OpenROAD.

## Choose an insertion point

| Experiment | Start from | Target or driver | Resume the standard flow at |
| --- | --- | --- | --- |
| 3D synthesis | RTL, constraints and the Genus environment | `scripts_3dsyn/run_3d_syn.sh` | `ord-3d-floorplan` |
| Native detailed placement | `3_global_place` in the GCD run | `ord-detail-place-3d` after adapting the filenames below | `ord-cts` |
| Native clock tree | `3_place` in the GCD run | `ord-cts-3d` | `ord-route-global` |

## Check the installation

Use the submodule revisions pinned by the **TaiWei Union branch**. Follow the [build instructions](TaiWei-QuickStart.md#2-准备工具) from a fresh checkout. The default build uses `tools/yosys-research` and installs under `ORFS-Research/tools/install/{yosys,OpenROAD}`. Options such as `--latest`, `--or_branch` and `--or_repo` can change the OpenROAD revision.

Run all commands in this guide from `TaiWei/TaiWei-Pin-3D/` in Bash. The placement and clock examples use `nangate45_3D/gcd/gcd_demo` from the quick start. If you named your run differently, change `src` in each example. Choose an unused variant for each output.

```bash
source ./env.sh
export NUM_CORES=4
"$YOSYS_EXE" -V
"$OPENROAD_EXE" -version
bash test/common/run_stage.sh nangate45_3D gcd_demo openroad gcd ord-show-config
```

| Feature | Implementation under `ORFS-Research/tools/` | Flow adapter |
| --- | --- | --- |
| Coarse synthesis passes | `yosys-research/passes/3dsyn/` | [scripts_3dsyn](https://github.com/CODA-Team/TaiWei-Pin-3D/blob/7daf8131f678c356dc8962a32bfd6cc79c280957/scripts_3dsyn/README.md) |
| `3d_detailed_placement` | `OpenROAD/src/3ddp/` | [scripts_3ddp](https://github.com/CODA-Team/TaiWei-Pin-3D/blob/7daf8131f678c356dc8962a32bfd6cc79c280957/scripts_3ddp/README.md) |
| `clock_tree_synthesis_3d` | `OpenROAD/src/3dcts/` | [scripts_3dcts](https://github.com/CODA-Team/TaiWei-Pin-3D/blob/7daf8131f678c356dc8962a32bfd6cc79c280957/scripts_3dcts/README.md) |

## 3D synthesis

The driver runs `cds-coarse-synth`, `ord-coarse-partition`, `cds-per-tier-synth` and `ord-3dsyn-handoff` when `SYN3D_BACKEND=ord`. Both synthesis steps use Cadence Genus. The backend setting selects OpenROAD for physical operations.

```bash
SYN3D_BACKEND=ord bash scripts_3dsyn/run_3d_syn.sh nangate45_3D gcd syn_trial
```

After a successful run, inspect `results/nangate45_3D/gcd/syn_trial/`. The handoff includes `gcd_3D.fp.v`, `gcd_3D.fp.def`, `1_synth.sdc` and `partition.txt`. The next stage builds a new 3D outline from the mapped Verilog and SDC. Resume at floorplanning to preserve the synthesis result.

```bash
START_FROM=ord-3d-floorplan bash test/openroad/ORD_3D_NEW_FLOW.sh nangate45_3D syn_trial openroad gcd
```

## True-3D detailed placement

The current `ord-global-place` writes a connected DEF, Verilog and SDC alongside the native ODB. The detailed placement adapter reads the older `<design>_3D.lg.{def,v}` and `2_floorplan.sdc` names. Global placement preserves the input SDC byte for byte, so copy all three files from the same completed GP checkpoint into a new variant.

```bash
(
  set -e
  src=results/nangate45_3D/gcd/gcd_demo
  dst=nangate45_3D/gcd/dp_trial
  test ! -e "$src/3_global_place.incomplete"
  for root in results logs objects reports; do
    if [[ -e "$root/$dst" || -L "$root/$dst" ]]; then
      echo "Choose a fresh variant. Found $root/$dst" >&2
      exit 1
    fi
  done
  mkdir "results/$dst"
  cp "$src/3_global_place.def" "results/$dst/gcd_3D.lg.def"
  cp "$src/3_global_place.v"   "results/$dst/gcd_3D.lg.v"
  cp "$src/3_global_place.sdc" "results/$dst/2_floorplan.sdc"
  bash test/common/run_stage.sh nangate45_3D dp_trial openroad gcd ord-detail-place-3d
  ls "results/$dst"/3_place.{def,v,sdc}
)
```

The adapter runs its own repair and detailed placement, then publishes `3_place.{def,v,sdc}`. This replaces **both** `ord-legalize` and `ord-design-opt`. Account for the different repair sequence when comparing results. The legacy `ord-gp2lg` target only copies `<design>_3D.tmp.{def,v}` from per-die placement. The example above needs no legacy placement run.

After the adapter succeeds, continue with standard CTS, routing and reporting.

```bash
START_FROM=ord-cts bash test/openroad/ORD_3D_NEW_FLOW.sh nangate45_3D dp_trial openroad gcd
```

## True-3D CTS

For a clock-only comparison, use the **same** `3_place` checkpoint as the standard CTS run. Starting from `dp_trial` would also change the placement method. The native target builds and refines the tree and legalizes both tiers.

```bash
(
  set -e
  src=results/nangate45_3D/gcd/gcd_demo
  dst=nangate45_3D/gcd/cts_trial
  test ! -e "$src/3_place.incomplete"
  for root in results logs objects reports; do
    if [[ -e "$root/$dst" || -L "$root/$dst" ]]; then
      echo "Choose a fresh variant. Found $root/$dst" >&2
      exit 1
    fi
  done
  mkdir "results/$dst"
  cp "$src"/3_place.{def,v,sdc} "results/$dst/"
  bash test/common/run_stage.sh nangate45_3D cts_trial openroad gcd ord-cts-3d
  ls "results/$dst"/4_cts.{def,v,sdc,odb}
)
```

After `ord-cts-3d` publishes `4_cts`, resume directly at global routing. Restarting at `ord-cts` would rebuild the clock tree. Keep the same routing switches as the control.

```bash
START_FROM=ord-route-global bash test/openroad/ORD_3D_NEW_FLOW.sh nangate45_3D cts_trial openroad gcd
```

For each completed variant, compare `openroad_final_summary.txt` under `logs/nangate45_3D/gcd/<variant>/` and `6_finish.rpt` under `reports/nangate45_3D/gcd/<variant>/`. Check setup and hold together with wire length, power and routing DRC. Record the input checkpoint and tool revisions with the results.
