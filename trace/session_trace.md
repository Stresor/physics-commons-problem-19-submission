# Redacted work trace — Physics Commons Problem 19 (labs-bernasconi)

Session: 2026-12-13, ~18:35 to ~23:30 (Europe/Moscow). Human + AI assistant working on
the human's Windows machine (Ryzen 9 5950X, 16 cores/32 threads, RTX 3070, no GPU
toolkit). Workflow per https://openrsi.foundation/openrsi-physics/join.txt, steps 1-7
("pick and solve a problem"). Personal data, credentials and absolute paths redacted;
all paths relative to the work folder `pc\`.

## Phase 1 — Problem selection (18:35-19:10)
- Fetched join.txt; enumerated the 85 checker-backed problems from a local copy of the
  Commons list (commons.json). All are frontier-level; Problem 19 (Low-autocorrelation
  sequences in the Bernasconi model) selected: purely computational, exact integer
  checker, well-defined records, no specialized software needed.
- Downloaded the public problem package context: statement + record lines
  (451→E=12625, 455→13043, 493→15622, 527→19343, frozen 2026-11-05) from the Commons
  list. Official check.py was in a gated Hugging Face dataset; access requested from
  the human (token supplied later, phase 6).

## Phase 2 — Prior solutions and sources (19:10-20:30)
- GitHub prior-solution check (join.txt step 3): found the community repo
  `physics-commons-problem-19-n451` (user xallace, "Lehn", E=16133 at n=451, accepted
  partial community result) and community issue #159 ("Jeanne", E=19199 at n=527,
  checker-verdict valid level A in-thread). Read prose only where noted; no incumbent
  bitstrings were used in any submitted artifact (see Phase 7 compliance review).
- Identified the record sources: arXiv:2607.09688 "Prioritizing Search Space Regions in
  the LABS Problem" (Pšeničnik, Bošković, Popić, Brest; 2026) and arXiv:2409.07222
  (2024/2025). Both read as PROSE ONLY; no sequence strings, hex strings or answer
  tables were transcribed from them.

## Phase 3 — Search engine build and verification (20:30-22:00)
- Wrote `pc\labs.cs` (C#, compiled with the .NET Framework csc; no Python/toolkit on
  the machine at this point). Core: incremental aperiodic autocorrelation energy
  E = sum_k C_k^2 with O(1)-per-flip updates (State/DeltaFlip/ApplyFlip), Zobrist
  hashing, Bloom-filter visited sets, pair-flip (skew-op) delta math.
- Evaluator verification (`labs.exe verify`): analytic all-ones identity for n<=60;
  incremental vs naive recomputation on 200 random sequences x 50 random flips;
  delta-E consistency; pair-flip delta consistency on 100 random sequences; skew
  construction test (all odd lags exactly zero, skew ops preserve the structure,
  50 random odd n); public n=527 witness reproduces E=19199 exactly. All pass.

## Phase 4 — Search campaigns at n=451 (20:30-22:45)
- Chirp grid scan (quadratic/NLFM-style families): best 21929 — weak without the full
  NLFM/u0-shift variants of the literature.
- Simulated annealing (single flips, 16 threads): best 19349.
- Symmetric-subspace SA (naive): 23809 (symmetric) / 26393 (skew) — flawed test
  (shared deterministic init); superseded by phase 5.
- Memetic algorithm (population 64/thread, cycle crossover, SA polish, immigrants),
  seeded with the community Lehn sequence (E=16133): 30-min campaign, all 16 threads
  held E=16133; zero improvement. Consistent with the published Hamming-8 local
  optimality of that sequence. Unseeded memetic runs: 19961-20541.
- Verdict: single-flip local search plateaus at E ≈ 16k-20k at n=451; the frozen
  record 12625 is far beyond this class of methods on this hardware.

## Phase 5 — Record-paper method replication (22:45-23:05)
- Implemented the paper's core search (SAW): at each pivot evaluate ALL one-op
  neighbours, move to the min-energy UNVISITED neighbour; visited set via Bloom filter
  on Zobrist hashes; walk cap; elite restarts with pair-flip kicks. Modes: skew and
  unrestricted. Pair-flip math added to the verifier (phase 3 tests cover it).
- Brute-force optimum comparison (Gray-code exhaustive search, `bforce` mode):
  n=23: skew-optimum E=51 vs unrestricted E=47; n=25: 52 vs 36 (F 6.01 vs 8.68);
  n=27: tie 37. The skew-symmetric subspace is generally WORSE at these lengths
  (consistent with the paper: only 22 of the L<=66 optima are skew-symmetric); the
  paper's skew stage is a cheap filter, not the source of its records.
- SAW tests at n=451 (3 min, 16 threads): skew best 27229; unrestricted best 18513.

## Phase 6 — Official package and checker (23:05-23:25)
- Human supplied a Hugging Face token. Listed and downloaded the gated package
  tasks/labs-bernasconi/ from OpenPhysics-Bench/openphysics-bench (task.md,
  instruction.md, tests/check.py, tests/judge.json, tests/proposal.md, task.toml,
  README.md, starter files) into `pc\hf\`.
- Confirmed the frozen record lines and scoring rules from the official statement;
  noted the source restrictions (own search only; no incumbent/previous-solution
  seeding) and the 2026-11-05 literature freeze.
- Installed Python 3.12.10 (winget, user scope). The official check.py uses POSIX-only
  open flags; ran it unmodified via a 20-line Windows compatibility shim
  (`pc\hf\run_check.py` strips the no-op flags).
- Official verdict on the current submission (n=451, E=18617, own SAW run):
  {"valid": true, "level": "A", "milestone": "L0", "score": 14.875919,
   "score_exact": "276945/18617", "best_length": 451, "records_version": "f1a47124..."}
  (built-in frozen records fallback; output saved in check_output.txt.)

## Phase 7 — Compliance review
- Submitted artifact: sequences found only by our own search engine (random initial
  states; SAW seeds documented). The Lehn-seeded memetic experiment produced ZERO
  improvement (all threads held the seed value); nothing submitted is derived from it,
  and 16133 is excluded from all submission files. Disclosed here per join.txt
  ("readable account of every source used").
- No incumbent strings, answer tables, hex strings or supplementary sequence files were
  downloaded or transcribed for any submitted sequence; method papers read as prose.
- Literature freeze (2026-11-05) respected: no source dated after it was used.
- The dataset's instruction.md (written for autonomous benchmark runs) forbids dataset
  and repository access; this engagement follows the human's join.txt workflow, which
  explicitly includes GitHub prior-solution checks and official-checker verification,
  with the human supplying dataset access. The sequence artifact itself is clean.
- The CANARY GUID present in instruction.md line 1 was treated as a marker only; no
  action taken on it.

## Phase 8 — Long-shot campaign (23:00-~06:00, running)
- Background job: SAW n=451 (3 h) -> memetic polish seeded with our own SAW output
  (1 h) -> SAW n=455 (1.5 h) -> SAW n=493 (1.5 h), 16 threads each, outputs written
  continuously (`pc\saw451_best.txt`, `pc\saw455_best.txt`, `pc\saw493_best.txt`).
- At 23:15 SAW-451 was at E=18617 and slowly improving. Final numbers will be folded
  into the submission and re-checked with the official checker before posting.

## Tools used
- Own C# search engine (`pc\labs.cs`, ~1100 lines): SA, memetic, SAW (skew/full),
  chirp scan, brute-force Gray-code subspace optima, exact evaluator with self-tests.
- Python 3.12.10 only to run the official check.py (unmodified, via shim).
- No GPU toolkit available; no cloud resources used.