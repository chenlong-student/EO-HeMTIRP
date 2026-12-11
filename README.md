# He-MTIRP-TSI

Code for the manuscript "He-MTIRP-TSI" (heterogeneous metro track-inspection
routing with target service intervals).

This repository contains the code only: the algorithm core, the experiment
runners, the table and figure generators, four independent verifiers, and the
unit tests. Instance data and raw results are not included (see
[Data](#data) below). A self-contained package with data, raw results and the
published tables was verified end to end by the authors: all 9 published tables
regenerate byte-identical, and the verifier suite passes 31,259 checks with
0 failures.

## Layout

```
├── code/                    # main chain (frozen production snapshot)
│   ├── hemtirp/             # algorithm core: instance, loaders, decode,
│   │                        #   schedule, metaheuristic, metrics, exact (MILP),
│   │                        #   sota_baselines (NRV-MOEA / HEA ports, new)
│   ├── run_experiments.py   # main / coupling / ablation runners (NSGA-II,
│   │                        #   I-LIP-ASD, AI-LIP-ASD)
│   ├── run_moead_baseline.py# MOEA/D baseline (main + Beijing)
│   ├── run_sota_baselines.py# NRV-MOEA + HEA baselines (main + Beijing; new raw only)
│   ├── stats_sota.py        # pooled six-config re-aggregation + BH/paired/external
│   ├── stats_sota_beijing.py# Beijing six-config pooled re-aggregation + BH/paired
│   ├── beijing_case.py      # Beijing real-world case (30-seed published protocol)
│   ├── param_sweep.py       # population-size x generations sweep
│   ├── exact_validation.py  # tiny-instance MILP <-> heuristic cross-validation
│   ├── exact_flow_validation.py  # flow re-formulation MILP cross-validation
│   ├── kshs1_position_size.py    # position-indexed model size (kshs1)
│   ├── kshs1_flow_probe.py       # flow model size + 1800 s MILP probe (kshs1)
│   ├── make_tables.py       # main/wdl/mean, flow-size, manual, exact(5-ε),
│   │                        #   realworld (dagger stage) tables
│   ├── make_tables_sota.py  # published six-algorithm main wdl/mean + Beijing Table 16
│   ├── make_supp_tables.py  # instance-characteristics table (runtime opt-in)
│   ├── gen_tables_v2.py     # per-instance coupling/ablation panels + param table
│   ├── gen_exact30_table.py # published exact table: 30/30 consistency overlay
│   ├── gen_realworld_marks.py # dagger -> published bold/underline scheme
│   ├── plot_fronts.py, plot_beijing.py, plot_beijing_schedule.py,
│   │   plot_problem_example.py  # data figures (matplotlib)
│   ├── plot_fronts_sota.py  # published six-algorithm fronts figure
│   ├── verify_results.py    # independent verifier (every published cell)
│   ├── verify5.py           # second independent verifier (panels + realworld)
│   ├── verify_sota.py       # third independent verifier (SOTA extension)
│   ├── tests/               # test_exact.py, test_metrics.py, test_sota_baselines.py
│   └── reproduce_chain.sh   # orchestration of the full chain
├── supplements/             # frozen-decoder supplement scripts (30 seeds / 30 ε)
│   ├── _multiarc_frozen30.py    # multi-arc benchmark variants
│   ├── _beijing_q30.py          # Beijing capacity Q x {0.8, 1.0, 1.2}
│   ├── _beijing100.py           # Beijing 100-seed robustness check
│   ├── _tiny_eps30.py           # tiny instances x 30 ε levels (90 MILP checks)
│   ├── _const_sensitivity.py    # design-constant sensitivity
│   ├── _beijing_anchor.py       # anchor quantities (S, slack, extreme agreement)
│   └── _verify30_partial.py     # independent check of the 30-seed/30-ε records
└── decoder_candidate/       # not adopted: position-aware decoder fix + probes
    ├── _probe_decoder_fix.py    # candidate-decoder probe on benchmarks/Beijing
    └── _tiny_eps30.py           # tiny x 30 ε under the candidate decoder
```

Each of `code/`, `supplements/`, `decoder_candidate/` carries its own copy of
`hemtirp/` and of the shared runners (`run_experiments.py`, `beijing_case.py`,
`exact_validation.py`), because the supplement scripts import them from their
own directory. The three snapshots differ only in the decoder and metaheuristic
constants they were frozen with. `code/` and `supplements/` use the frozen keeper
decoder; `decoder_candidate/` uses the candidate fix, which was not adopted: the
published results stay frozen with the keeper decoder, and the tinyM residual
(heuristic z1 @ z2 = 0 of 14 against the exact optimum 10, gap 0.4) is disclosed
in the manuscript.

## Requirements

- Python ≥ 3.11 (developed and verified on 3.11.15)
- `numpy`, `scipy` (MILP via `scipy.optimize.milp` / HiGHS; no external solver
  installation), `matplotlib`, `xlrd` (reads the Beijing `.xls` workbook)

```bash
pip install numpy scipy matplotlib xlrd
```

All paths are package-relative; no absolute paths remain in the code. Runners
create their output directories (`experiments/`, `paper/tables/`, `paper/`)
automatically.

## Data

The loaders expect a `data/` directory at the repository root:

```
data/
├── carp_benchmarks/     # CARP benchmark instances (gdb, val, egl, kshs, ...)
├── cpp_benchmarks/      # companion arc-routing data required by the loaders
├── synthetic_shift/     # synthetic shift data used by the loaders
└── beijing/弧属性.xls    # Beijing arc-attribute workbook
```

The benchmark families are standard CARP instances; the copies used in the paper
come from the authors' `carp_GPHH_BBRL_fast_exact` data directory, and both
`carp_benchmarks/` and `cpp_benchmarks/` are required. The Beijing workbook is
recovered real-world data and is available from the corresponding author on
reasonable request, consistent with the manuscript's data availability statement.

## Usage

Unit tests run without any data:

```bash
cd code
PYTHONPATH=. python3 tests/test_exact.py
PYTHONPATH=. python3 tests/test_metrics.py
PYTHONPATH=. python3 tests/test_sota_baselines.py
```

With `data/` in place, the full chain reproduces the experiments, tables and
figures (keeper configuration `--daysls2`, population 40, generations 60;
30 seeds for main / coupling / Beijing, 15 for ablation, 5 per parameter
setting):

```bash
cd code
bash reproduce_chain.sh           # log: ../experiments/reproduce_chain.log
```

A full run takes many hours: the main table alone is 30 seeds x 12 instances
x 6 algorithms (including the NRV-MOEA and HEA ports), before coupling,
ablation, Beijing (also six algorithms), the supplements and the MILP
probes. With raw results already present in `experiments/`, the runners'
seed-skip logic makes the chain a no-op refresh; the 1800 s MILP probe still
re-runs.

Individual stages:

```bash
cd code
export PYTHONPATH=.
python3 run_experiments.py --mode main --runs 30 --pop 40 --gen 60 --daysls2
python3 run_sota_baselines.py --mode main --runs 30 --pop 40 --gen 60
python3 beijing_case.py --runs 30 --pop 40 --gen 60 --daysls2
python3 run_sota_baselines.py --mode beijing --runs 30 --pop 40 --gen 60
python3 make_tables.py            # then make_supp_tables.py, gen_tables_v2.py,
                                  # gen_exact30_table.py, gen_realworld_marks.py,
                                  # stats_sota.py, stats_sota_beijing.py,
                                  # make_tables_sota.py (marks stage must precede
                                  # the sota tables, which emit the final Table 16)
python3 verify_results.py         # independent verification of every cell
python3 verify5.py                # second, independent code path
python3 verify_sota.py            # third, independent code path (SOTA extension)
cd ../supplements
PYTHONPATH=. python3 _verify30_partial.py
```

The verifiers read `experiments/` and `paper/tables/`; run them after the chain
(or against results obtained from the authors).

## Notes on the published protocol

- Significance: two-sided Wilcoxon rank-sum / Mann-Whitney, α = 0.05, values
  rounded to 12 decimals before testing. In the published mark scheme, underline
  means significantly worse than AI-LIP-ASD, bold means significantly better, and
  plain means not significant. The AI-LIP-ASD row is always plain.
- The published Beijing table uses the 30-seed protocol. `_beijing100.py` is a
  100-seed robustness check; it reads and writes `raw_beijing100.json` and emits
  `beijing100_*` files, so it never overwrites the published 30-seed set.
- The published exact table combines `exact_validation.csv` (5 ε levels: front,
  heuristic z1, gap) with `tiny_eps30_freeze.json` (30 ε levels: 30/30
  consistency). `gen_exact30_table.py` performs this overlay and asserts the two
  sources agree on every front; no number is hand-entered.
- The manuscript contains no runtime comparison table. `make_supp_tables.py`
  therefore emits no runtime table by default; set `HEMTIRP_EMIT_RUNTIME=1` to
  opt in. Raw `time` fields are still recorded in every raw JSON.
- Spacing is still computed in the CSVs but was removed from the manuscript
  scope.
- SOTA extension: NRV-MOEA (Hua et al., 2024) and HEA (Liu et al., 2023) are
  faithful ports of the authors' PlatEMO implementations (Tian et al., 2017,
  acknowledged and cited per its copyright terms), run under the identical
  shared protocol on the 12 benchmark instances (720 new runs) and on the
  Beijing case (60 new runs). The published main and Beijing tables therefore
  carry six algorithms (235 wins / 5 draws / 0 losses out of 240; 13 / 7 / 0
  out of 20). The coupling/ablation subsets and the Beijing 100-seed recheck
  retain the original four-algorithm protocol. The new baselines contribute no
  points to any pooled benchmark reference front, and on Beijing NRV-MOEA only
  shares the existing MOEA/D tail point while HEA contributes none, so all
  frozen four-algorithm indicators stay byte-identical. Three borderline
  Beijing Hypervolume marks (p = 0.042, BH-adjusted p = 0.070) do not survive
  FDR control and are downgraded in the manuscript prose; the published table
  marks keep the pre-registered rank-sum protocol.

## Release adaptations

Relative to the authors' frozen working directories, all differences are
non-algorithmic: absolute path constants were replaced by package-relative ones;
`verify_results.py` checks the published bold/underline mark scheme and skips the
5-ε exact and instance-averaged coupling/ablation checks (those tables are
covered by `gen_exact30_table.py`, `verify5.py` and `_verify30_partial.py`);
runtime emission is opt-in; `reproduce_chain.sh` and `gen_exact30_table.py` were
added for orchestration; and `aggregate_beijing` gained an optional `prefix=""`
parameter (default unchanged) to isolate the 100-seed robustness outputs. The
SOTA extension is purely additive (new `hemtirp/sota_baselines.py` module plus
the `*_sota*.py` runners/stats/tables/verifier and their tests; no frozen file
modified): `verify_results.py` and `verify5.py` read the six-config
`sota_beijing_*` CSVs for the published Table 16 while the frozen four-config
Beijing CSVs stay checked against `raw_beijing.json`, and `verify_sota.py`
re-derives the pooled main and Beijing results, BH/paired robustness and the
published six-algorithm table cells on a third code path. The
`hemtirp/` core is byte-identical to the frozen production snapshot in all three
directories.