# EO-HeMTIRP
# He-MTIRP-TSI code release

Reproduction package for the manuscript "He-MTIRP-TSI" (heterogeneous metro
track-inspection routing with target service intervals, IEEE Open Journal of
Intelligent Transportation Systems).

The package contains the algorithm code, the instance data, the raw per-run
results, the table and figure generators, and three independent verifiers.
Together these re-derive every published number, table and figure. The algorithm
core (`hemtirp/`) is byte-identical to the frozen production snapshot. All other
differences are non-algorithmic and are listed in
[Release adaptations](#6-release-adaptations-a1a5).

The package was verified end to end before release:

- all 9 published tables regenerate byte-identical to the shipped copies;
- `verify_results.py`: 31,235 checks, 0 failures (ALL PASS);
- `verify5.py` (second, independent code path): ablation 30 rows, coupling
  12 rows, real-world 16 cells, with every cell and significance mark reproduced;
- `supplements/_verify30_partial.py`: 30-seed / 30-ε supplements re-checked;
- unit tests (`code/tests/`) and tiny-instance MILP cross-validation pass in
  all three code snapshots.

---

## 1. Layout

```
code_release/
├── code/                    # main chain (frozen production snapshot)
│   ├── hemtirp/             # algorithm core: instance, loaders, decode,
│   │                        #   schedule, metaheuristic, metrics, exact (MILP)
│   ├── run_experiments.py   # main / coupling / ablation runners (NSGA-II,
│   │                        #   I-LIP-ASD, AI-LIP-ASD)
│   ├── run_moead_baseline.py# MOEA/D baseline (main + Beijing)
│   ├── beijing_case.py      # Beijing real-world case (30-seed published protocol)
│   ├── param_sweep.py       # population-size x generations sweep
│   ├── exact_validation.py  # tiny-instance MILP <-> heuristic cross-validation
│   ├── exact_flow_validation.py  # flow re-formulation MILP cross-validation
│   ├── kshs1_position_size.py    # position-indexed model size (kshs1)
│   ├── kshs1_flow_probe.py       # flow model size + 1800 s MILP probe (kshs1)
│   ├── make_tables.py       # main/wdl/mean, flow-size, manual, exact(5-ε),
│   │                        #   realworld (dagger stage) tables
│   ├── make_supp_tables.py  # instance-characteristics table (runtime opt-in)
│   ├── gen_tables_v2.py     # per-instance coupling/ablation panels + param table
│   ├── gen_exact30_table.py # published exact table: 30/30 consistency overlay
│   ├── gen_realworld_marks.py # dagger -> published bold/underline scheme
│   ├── plot_fronts.py, plot_beijing.py, plot_beijing_schedule.py,
│   │   plot_problem_example.py  # data figures (matplotlib)
│   ├── verify_results.py    # independent verifier (every published cell)
│   ├── verify5.py           # second independent verifier (panels + realworld)
│   ├── tests/               # test_exact.py, test_metrics.py
│   └── reproduce_chain.sh   # release-added orchestration of the full chain
├── supplements/             # frozen-decoder supplement scripts (30 seeds / 30 ε)
│   ├── _multiarc_frozen30.py    # multi-arc benchmark variants
│   ├── _beijing_q30.py          # Beijing capacity Q x {0.8, 1.0, 1.2}
│   ├── _beijing100.py           # Beijing 100-seed robustness check
│   ├── _tiny_eps30.py           # tiny instances x 30 ε levels (90 MILP checks)
│   ├── _const_sensitivity.py    # design-constant sensitivity
│   ├── _beijing_anchor.py       # anchor quantities (S, slack, extreme agreement)
│   └── _verify30_partial.py     # independent check of the 30-seed/30-ε records
├── decoder_candidate/       # not adopted: position-aware decoder fix + probes
│   ├── _probe_decoder_fix.py    # candidate-decoder probe on benchmarks/Beijing
│   └── _tiny_eps30.py           # tiny x 30 ε under the candidate decoder
├── data/
│   ├── carp_benchmarks/     # CARP benchmark instances (gdb, val, egl, kshs, ...)
│   ├── cpp_benchmarks/      # companion arc-routing data required by the loaders
│   ├── synthetic_shift/     # synthetic shift data used by the loaders
│   └── beijing/弧属性.xls    # recovered Beijing arc-attribute workbook
├── experiments/             # raw per-run results + aggregated CSV/JSON (see §4)
└── paper/
    ├── tables/              # the 9 published tables (.tex, shipped copies)
    ├── *.pdf                # the 8 published figures (publication-ready)
    └── drawIo/              # editable draw.io sources of the concept figures
```

Each of `code/`, `supplements/`, `decoder_candidate/` carries its own copy of
`hemtirp/` and of the shared runners (`run_experiments.py`, `beijing_case.py`,
`exact_validation.py`), because the supplement scripts import them from their
own directory. The three snapshots differ only in the decoder and metaheuristic
constants they were frozen with. `code/` and `supplements/` use the frozen keeper
decoder; `decoder_candidate/` uses the candidate fix, which was not adopted.

## 2. Requirements

- Python ≥ 3.11 (developed and verified on 3.11.15)
- `numpy`, `scipy` (MILP via `scipy.optimize.milp` / HiGHS; no external solver
  installation), `matplotlib`, `xlrd` (reads the Beijing `.xls` workbook)

```bash
pip install numpy scipy matplotlib xlrd
```

No absolute paths remain in the package. Every runner resolves data, results and
tables relative to its own location.

## 3. Quick start

### 3.1 Verify the shipped results (minutes, no re-runs)

```bash
cd code
PYTHONPATH=. python3 verify_results.py        # 31,235 checks -> ALL PASS
PYTHONPATH=. python3 verify5.py               # independent second code path
cd ../supplements
PYTHONPATH=. python3 _verify30_partial.py     # 30-seed / 30-ε supplements
```

### 3.2 Regenerate every published table (minutes)

```bash
cd code
export PYTHONPATH=.
python3 make_tables.py            # main/wdl/mean, flow, manual, exact(5-ε), realworld(dagger)
python3 make_supp_tables.py       # instance characteristics
python3 gen_tables_v2.py          # per-instance coupling/ablation panels (+ param table)
python3 gen_exact30_table.py      # exact table -> published 30/30 consistency
python3 gen_realworld_marks.py    # realworld marks -> published bold/underline
```

The regenerated files in `paper/tables/` are byte-identical to the shipped
published tables. `gen_tables_v2.py` also emits `table_param.tex`; that table is
generated for completeness and is not part of the manuscript.

### 3.3 Full reproduction chain

```bash
cd code
bash reproduce_chain.sh           # log: ../experiments/reproduce_chain.log
```

With the shipped raw results present, the runners' seed-skip logic makes this a
no-op refresh; the 1800 s MILP probe still re-runs. To reproduce from scratch,
delete `experiments/raw_*.json` first. A full re-run takes many hours: the main
table alone is 30 seeds x 12 instances x 3 algorithms, before coupling, ablation,
Beijing, the supplements and the MILP probes.

Unit tests:

```bash
cd code
PYTHONPATH=. python3 tests/test_exact.py
PYTHONPATH=. python3 tests/test_metrics.py
```

## 4. Experimental protocol and data provenance

### Protocol (keeper configuration)

- Keeper algorithm: AI-LIP-ASD with `daysls2=True`.
- Budget: population 40, generations 60 for all metaheuristic runs.
- Seeds: main / coupling / Beijing = 30 (seeds 0–29); ablation = 15; parameter
  sweep = 5 per setting; supplement robustness runs = 30.
- Indicators: hypervolume (HV), proportion, ε-indicator, IGD+. Spacing is still
  computed in the CSVs but was removed from the manuscript scope.
- Significance: two-sided Wilcoxon rank-sum / Mann-Whitney, α = 0.05, values
  rounded to 12 decimals before testing. In the published mark scheme, underline
  means significantly worse than AI-LIP-ASD, bold means significantly better, and
  plain means not significant. The AI-LIP-ASD row is always plain.

### Frozen main results (re-derived by the verifiers)

- Main benchmark suite: 141 wins / 3 draws / 0 losses out of 144 comparisons.
- Beijing real-world case: 8 wins / 4 draws / 0 losses. AI-LIP-ASD produces a
  fully regular plan (296,970 m deadheading, max deviation 0) in 30/30 runs. The
  best deviating alternatives are MOEA/D 285,460 m @ z2 = 5, NSGA-II 322,450 m,
  and I-LIP-ASD 344,066 m. The manual baseline anchor is S = 924,530 m.
- Tiny-instance MILP cross-validation: 30/30 consistency for tiny4, tinyC, tinyM.

### `experiments/` provenance

| File group | Source protocol | Role |
|---|---|---|
| `raw_main/coupling/ablation.json`, `perrun_*`, `summary_*`, `wilcoxon_*` | production, 30/30/15 seeds | published main/coupling/ablation tables |
| `raw_beijing.json`, `beijing_table4/5.csv`, `beijing_wilcoxon.csv`, `beijing_summary.md` | production, 30 seeds | published Beijing table |
| `raw_beijing100.json`, `beijing100_*.csv/md` | sandbox, 100 seeds | robustness check only (not the published table) |
| `exact_validation.csv` | frozen decoder, 5 ε levels | exact front / heuristic z1 / gap |
| `tiny_eps30_freeze.json` | frozen decoder, 30 ε levels | published 30/30 consistency |
| `exact_validation_candidate.csv`, `tiny_eps30_code.json`, `probe_decoder_*` | candidate decoder | disclosure only; not adopted |
| `kshs1_flow_probe.csv` | build-only size row + 1800 s probe row | flow-size table + probe statement |
| `multiarc_frozen30_*`, `beijing_q30_*`, `const_sensitivity*`, `beijing_anchor.json` | sandbox supplements, 30 seeds (5 for constants) | supplement statements |
| `raw_param_dls2.json`, `summary_param.csv` | keeper param sweep | parameter figure / table |

The published Beijing table retains the 30-run protocol. The 100-seed run is a
robustness check and does not replace it: reference-box hits go from 4/30 to
18/100 for AI-LIP-ASD, and all four comparisons remain significant at p < 0.006.

### Instance data

- `data/carp_benchmarks/` + `data/cpp_benchmarks/`: standard CARP benchmark
  families (gdb, val, egl, kshs, ...), copied from the authors'
  `carp_GPHH_BBRL_fast_exact` data directory. The loaders require both trees.
- `data/beijing/弧属性.xls`: recovered arc-attribute workbook of the Beijing
  case, from the authors' MATLAB archive. The original manual baseline
  (902,598 m / 1.00 day) could not be independently reproduced from the recovered
  workbook. It is flagged as non-reproducible in `beijing_summary.md` and is not
  used as a ground-truth comparator.

### Figures

- Data figures (`fronts_comparison.pdf`, `param_sensitivity.pdf`,
  `beijing_schedule.pdf`, `problem_example.pdf`) are produced by the four
  `plot_*.py` scripts from the shipped CSV/JSON.
- Concept figures (`overallFramework.pdf`, `chromosomeEncoding.pdf`,
  `rollingSorting.pdf`, `tableExample.pdf`) are manual draw.io exports; their
  editable sources are in `paper/drawIo/`. The shipped PDFs are the
  publication-ready versions. Re-running the plot scripts overwrites the four
  data-figure PDFs in `paper/` with freshly rendered equivalents.

## 5. Disclosures

1. tinyM residual. Under the frozen decoder the heuristic's best z1 @ z2 = 0 on
   tinyM is 14 against the exact optimum 10 (gap 0.4). The candidate
   position-aware decoder fix in `decoder_candidate/` closes this gap
   (`tiny_eps30_code.json`, `probe_decoder_fix.csv`). It was not adopted: the
   main results stay frozen with the keeper decoder, and the residual is
   disclosed in the manuscript.
2. Coupling fixed-off. On some instances the fixed-off coupling variant
   outperforms the optimized one. The per-instance panel table reports each
   instance separately rather than an average.
3. gdb1 self-pool means. In the multi-arc supplement, NSGA-II leads the mean on
   some indicators for gdb1 under the self-pooled reference front. This is
   reported as-is.
4. Beijing low-deadheading point. MOEA/D's 285,460 m @ z2 = 5 point is not
   covered by AI-LIP-ASD's front. The manuscript states this.
5. Runtime comparison removed. The manuscript contains no runtime comparison
   table. `make_supp_tables.py` therefore emits no runtime table by default; set
   `HEMTIRP_EMIT_RUNTIME=1` to opt in. Raw `time` fields are still recorded in
   every raw JSON.
6. Spacing removed from the manuscript scope; still present in the CSVs.

## 6. Release adaptations (A1–A5)

All differences from the frozen working directories are non-algorithmic and
audited. `hemtirp/` is byte-identical in all three snapshots. Every other changed
line belongs to one of the following:

- A1: path constants. Hardcoded absolute paths (`CARP`, `XLS`, `FROZEN`, `EXP`,
  `OUT`, `TBL`, `BAK`) replaced by package-relative equivalents in:
  `run_experiments.py`, `param_sweep.py`, `kshs1_flow_probe.py`,
  `kshs1_position_size.py`, `beijing_case.py`, `plot_beijing_schedule.py`,
  `_beijing_anchor.py`, `_const_sensitivity.py`, `_probe_decoder_fix.py`,
  `gen_tables_v2.py`, `verify5.py`, `gen_realworld_marks.py`.
- A2: verifier scope. `verify_results.py`: (i) the real-world mark check now
  tests the published bold/underline scheme instead of the historical dagger
  scheme; (ii) the 5-ε exact CSV-vs-tex check is skipped because the published
  exact table carries the 30-ε freeze (checked by `gen_exact30_table.py` +
  `_verify30_partial.py`); (iii) the instance-averaged coupling/ablation
  mean-table checks are skipped because the published tables are per-instance
  panels (checked by `verify5.py`). All numeric checks are untouched.
- A3: runtime emission opt-in. `make_supp_tables.py` writes `runtime.csv` /
  `table_runtime.tex` only when `HEMTIRP_EMIT_RUNTIME=1` (manuscript scope:
  runtime comparison removed).
- A4: release-added files. `reproduce_chain.sh` (orchestration only) and
  `gen_exact30_table.py` (reuses `make_tables.emit_exact_table` verbatim,
  overriding only the consistency counts with the 30-ε freeze and asserting
  front agreement; no number is hand-entered).
- A5: 100-seed isolation. `aggregate_beijing` gains an optional `prefix=""`
  parameter; the default preserves the frozen 30-seed output names exactly.
  `_beijing100.py` reads and writes `raw_beijing100.json` and aggregates with
  `prefix="beijing100_"`, so the robustness run does not overwrite the published
  30-seed CSVs. This was verified in-package: re-running `_beijing100.py` leaves
  the published set byte-identical and reproduces `beijing100_table4.csv` exactly.

Historical iteration scripts (balanced/grid/explore chains, precheck/smoke/
setup/restore utilities) are not included; they remain in the authors' working
directories. Only the chains used by the manuscript are shipped.

## 7. Table → generator → data map

| Published table | Generator | Input data |
|---|---|---|
| `table_main_wdl.tex` | `make_tables.py` | `perrun_main.csv` |
| `table_main_mean.tex` | `make_tables.py` | `summary_main.csv` |
| `table_coupling.tex` | `gen_tables_v2.py` | `perrun_coupling.csv` (+ `summary_`/`wilcoxon_` cross-checks) |
| `table_ablation.tex` | `gen_tables_v2.py` | `perrun_ablation.csv` (+ `summary_`/`wilcoxon_` cross-checks) |
| `table_exact.tex` | `make_tables.py` → `gen_exact30_table.py` | `exact_validation.csv` + `tiny_eps30_freeze.json` |
| `table_flow_size.tex` | `make_tables.py` | `kshs1_position_size.csv` + `kshs1_flow_probe.csv` |
| `table_manual.tex` | `make_tables.py` | `beijing_table5.csv` (AI-LIP-ASD self-consistent trade-off points) |
| `table_instances.tex` | `make_supp_tables.py` | `instance_characteristics.csv` |
| `table_realworld.tex` | `make_tables.py` → `gen_realworld_marks.py` | `beijing_table4.csv` + `beijing_wilcoxon.csv` (30 seeds) |
