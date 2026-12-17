# A balance gap for NOTT posets

**Lean 4.19.0 · native_decide release · 16 December 2026**

[Research draft](proof/nott.pdf) · [Insertion addendum](proof/NOTT-insertion.pdf) · [Review instructions for an AI or referee](CHECK_WITH_AI.md) · [Final theorem source](native/NativeTheorem.lean)

## What Lean proves

For a finite nonchain that is not an ordinal sum of singletons and three-element orders with one relation, there are two incomparable elements such that each of their two relative orders occurs in **strictly more than 3337/10000** of the linear extensions. The development also gives the converse and the inclusive 1/3–2/3 conclusion for every finite nonchain.

**One mathematical hypothesis remains.** The final statements explicitly take `Insertion.Thirds.LogConcavity`, the positive rank-difference log-concavity theorem of Kahn and Saks (1984). It is stated using counts in [Statement.lean](formal/Statement.lean). The paper uses ranks starting at one. Lean starts at zero, which preserves the comparisons and differences.

**The computation is part of the formal proof.** [NativeCertificate.lean](native/NativeCertificate.lean) supplies a proof of `Insertion.Rows.Graph.check assembled.items = true` for the concrete list embedded in the Lean sources. There is no checker hypothesis, external result flag or certificate parameter in the four [final theorems](native/NativeTheorem.lean). Lean 4.19.0 uses `Lean.ofReduceBool` for `native_decide`, so this proof trusts Lean's compiler and runtime. The kernel does not independently reduce the entire computation. The exact reported dependencies are `propext`, `Classical.choice`, `Quot.sound` and `Lean.ofReduceBool`. The mathematical hypothesis appears in the theorem type, separately from those axioms.

Both PDF files are dated drafts and predate this formal verification. In particular, the progress note on the first page of the addendum refers to an earlier stage.

## Independent rebuild using only Lean

Install 64-bit Lean **4.19.0**, extract the archive into a writable directory, and run the following from the directory containing this guide. If using elan, the included `lean-toolchain` selects the release. No Mathlib, Python, C++ compiler, plugin, or network connection is needed for the proof once Lean is installed.

~~~sh
lean --version
lean --run Recheck.lean fresh-build 3
~~~

Use a directory name that does not exist. The final argument is the maximum number of concurrent Lean processes. Use 1 if memory is limited. Allow several hours for a clean build. Some of the earlier combinatorial proof modules can take more than half an hour apiece. Run in a persistent terminal and keep the logs. A timeout or incomplete build is inconclusive.

[Recheck.lean](Recheck.lean) is a build driver. It starts an ordinary Lean compilation for each module in [dependency order](modules.txt). The proof steps are declarations inside the source files, independent of the driver's status messages. There are 316 sources under `proof/formal`, 188 under `formal`, and 134 under `native`. All 638 are included, with no precompiled proof objects. The two optional review modules at the root are separate from this count.

Expect `PASS NativeTheorem. Compiled 638 modules, reused 0` followed by the elapsed time. Inspect `fresh-build/logs/NativeCertificate.log` and `fresh-build/logs/NativeTheorem.log`. Compare the theorem types and axiom names against the [certificate output](reports/native/NativeCertificate.log) and [final output](reports/native/NativeTheorem.log) supplied here. Exact timings and binary object hashes can differ across machines.

### Reusing a local build of the previous 504 modules

If you already have those same modules from the earlier verification package, the following command checks the 134 new Lean modules in a new directory. Replace `old-build` with the path to your compiled 504 modules.

~~~sh
lean --run Recheck.lean new-native 4 old-build
~~~

A short test is available as `lean --run Recheck.lean smoke trial 1 old-build`. It checks the common definitions, the first and last blocks, and the optional negative controls. A fresh 638-module build provides the strongest reproducibility check.

### Optional inspection and negative controls

After the clean rebuild, use these commands on a POSIX shell.

~~~sh
LEAN_PATH="$PWD/fresh-build" lean -s 64000 AuditEndpoints.lean
LEAN_PATH="$PWD/fresh-build" lean -s 64000 NativeControls.lean
~~~

Use these commands in PowerShell.

~~~powershell
$env:LEAN_PATH = (Resolve-Path .\fresh-build).Path
lean -s 64000 AuditEndpoints.lean
lean -s 64000 NativeControls.lean
~~~

If you reused an earlier build, put both `new-native` and `old-build` on `LEAN_PATH`, in that order. The path separator is a colon on POSIX systems and a semicolon on Windows. [AuditEndpoints.lean](AuditEndpoints.lean) displays the main definitions, proves existence of a nonempty enumeration of linear extensions, and spells out the two results in terms of filtered counts. [NativeControls.lean](NativeControls.lean) checks rejection of malformed data, wrong counts, corrupt numerical fields, and incomplete or duplicated coverage. Neither review module is needed by the proof.

## How the certificate enters Lean

1. The 131 `NativePart*.lean` files contain plain numerical strings. Each uses `by native_decide` to prove that its text decodes to the expected positive number of records and that every record passes `Graph.single`. [NativeBase.lean](native/NativeBase.lean) pairs each decoded list with that proof.
2. The ordinary Lean lemma behind `join` uses `List.all_append` to preserve acceptance when concatenating two blocks. The 131 blocks are joined in the original order.
3. A further `native_decide` proves exact equality of the ordered keys with the target generated by the formal stopping rule and checks the count of 11,102. This catches omissions, extras, duplicates and reordering relative to the target.
4. The lemma `sound` combines the two parts of [Graph.check](formal/Hybrid.lean). `NativeProof.checked` proves the requested Boolean equality. `NativeProof.excluded` applies the earlier coverage theorem. Finally `NativeProof.classification` and `NativeProof.conjecture` apply the earlier results to `checked`, so the finished statements have no Boolean premise.

## Provenance and optional Python tools

The archived run used Lean 4.19.0 with no external plugin and reused the earlier 504 compiled modules. The 134 new proof modules were compiled in stages. After 92 batches had passed, four computationally expensive batches were split into 39 smaller ones. The second stage reused the first 92 proofs and their common base after comparing their source, object, and log hashes. The wall clock in the second-stage log starts at that restart. The order of the 11,102 records did not change. The [native stage log](reports/native/build.log), [audit records](reports/native/audit.json) and per-module logs document that run. The two earlier stages are recorded in [the baseline audit](proof/logs/audit.csv) and [the staged audit](reports/staged.json). The archive does not claim a second clean build of all 638 modules.

Python was used to prepare the source files and schedule the archived run. The optional C++ code generated branch suggestions and performed additional cross-checks. The embedded inputs are data. Their generation need not be trusted for the formal implication. The original input expands to 102,090,313 bytes with SHA-256 `33cc75661a43c851c88f3364f3cb62c8f2e0dcafdc420ffe34cf839556ce9260`.

With Python 3.10+ and its standard library, `python -B check_native.py` checks the manifest, regenerates and compares all 131 Lean payload files and the combined certificate source, and audits the recorded reports and module order. This checks consistency only. It does not run Lean. To rerun the native stage using Python for scheduling, use `python -B native/rebuild.py --build old-build --out new-native --jobs 4`. This route requires an `audit.json` from the earlier build.

[Original hybrid instructions](HYBRID.md) explain the paper's self-contained Python verifier and the independent C++ checks. The legacy `run.py` commands, including `all`, refer only to those earlier checks. The Lean commands above verify the new formal proof.
