# Physics Commons Problem 19 — Low-autocorrelation sequences in the Bernasconi model

## Result (n=455/493 search still running; results will follow as a comment on the issue)

| n | Our best E | Merit factor F | Frozen record R (2026-11-05) | Milestone |
|---|---:|---:|---:|---|
| 451 | 18401 | 5.5269 | 12625 | L0 (valid) |
| 455 | running | — | 13043 | — |
| 493 | running | — | 15622 | — |

Official checker verdict on `submission/sequences.json` (n=451, E=18401):

```
{"best_length": 451, "level": "A", "message": "exact finite energy upper bound verified; using built-in records fallback", "milestone": "L0", "records_version": "f1a47124ec73", "results": [{"energy": 18401, "length": 451, "merit_factor": 5.526900711917831, "merit_factor_exact": "203401/36802", "milestone": "L0", "score": 15.089669, "score_exact": "277665/18401"}], "score": 15.089669, "score_exact": "277665/18401", "valid": true}
```

Honest assessment: these are valid, exactly verified constructions above the frozen
2026 records (milestone L0). They do NOT improve on the records; beating E=12625 at
n=451 would require the bandit-partitioned parallel self-avoiding-walk apparatus of
arXiv:2607.09688 at GPU scale. We submit the verified partial result per the Commons
rule that honest partial results are worth submitting.

## Method

Own search engine written for this task (C#, ~1100 lines, `labs.cs` in the work folder):

1. **Exact evaluator** with incremental O(1)-per-flip energy updates
   (C_k maintained per lag; ΔE from 2C_kΔC_k + ΔC_k²), verified against naive
   recomputation, analytic identities, and the public n=527 witness (E=19199).
2. **Simulated annealing** and a **memetic algorithm** (population per thread, cycle
   crossover, SA polish, immigrants) over single-flip neighbourhoods.
3. **Self-avoiding walks (SAW)** after arXiv:2607.09688 (method prose only): at each
   pivot evaluate all one-flip neighbours, move to the minimum-energy UNVISITED
   neighbour; visited set via Bloom filter on Zobrist hashes; pair-flip delta-E math
   for the skew-symmetric subspace (all odd lags then vanish exactly).
4. **Brute-force subspace optima** (Gray-code exhaustive search) for small n, used to
   settle whether the skew subspace helps: it does not at these lengths
   (n=25: skew-optimum E=52 vs unrestricted E=36).

Observed plateau: all single-flip local methods land at E ≈ 16k–20k for n=451 on a
16-core CPU; the frozen record 12625 is outside this class.

## Sources used

- Problem statement and frozen record lines: Physics Commons problem page + official
  task package (statement/task.md).
- arXiv:2607.09688 (Pšeničnik, Bošković, Popić, Brest 2026) and arXiv:2409.07222
  (2024/2025): method prose only. No incumbent strings, answer tables, hex strings or
  supplementary sequence files were downloaded, transcribed or used as seeds.
- Community prior work noted for context: Lehn repo (E=16133 at n=451) — used only as
  a seed in one memetic experiment that produced ZERO improvement (all threads held
  the seed value); nothing submitted derives from it and 16133 appears in no
  submission file. Community issue #159 (n=527, E=19199) used only as an evaluator
  cross-check witness.
- Literature freeze date 2026-11-05 respected.

## Reproduction

```
# exact evaluation of any sequence file (one bitstring per line, 1 = +1 spin)
labs.exe eval <file>
# self-tests (evaluator identities, skew structure, public witness)
labs.exe verify
# reproduce our best: SAW, unrestricted subspace, 16 threads
labs.exe saw 451 180 79 16 saw451_best.txt full 20000
# official checker (needs Python 3; on Windows use the shim, the checker's open
# flags are POSIX-only):
python run_check.py submission/
```

## Files

- `submission/sequences.json` — exactly what the checker reads
- `check_output.txt` — full official checker output for that submission
- `log.md` — work log
- `trace/session_trace.md` — redacted work trace (tool calls, results, decisions)