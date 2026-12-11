# Legacy audit: `obfuscation(1).txt`

Scope: a read-only audit of the legacy single-file Python obfuscator (9,889 lines, ~588 KB).
No code was executed, no selftests were run, and `lupa` was not installed. Anything
marked **not verified** was only inferred from reading the source.

Source file attached by the user: `obfuscation.txt` (copy kept outside the repo in `/tmp/arena-coding-uploads/`).
This audit does not change any code.

---

## 1. Scope decision that shapes this audit

The user asked for an audit only. The user also said the new engine's primary target is
Roblox executor scripts. This audit therefore records executor-specific features in the
legacy file as **out of scope for migration**, pending a decision by the user. It does not
design, extend, or explain how those features work.

---

## 2. Architecture (as found)

The file is a Python CLI wrapped around an embedded Lua engine (a port of the Prometheus
obfuscator). Layers, top to bottom:

1. **CLI** (`build_parser` ~L8730, `main` L9839): argparse with about 60 options. `main`
   dispatches to `process_file` (L9068) per input, or to `run_selftest`, `list_steps`,
   `list_presets`, or the build-job child process (`--__build-job`).
2. **Per-file driver** (`process_file` L9068 - ~L9830): reads the file, runs the embedded
   Luau front-end, detects target and Luau types, chooses preset/steps, calls `obfuscate`,
   optionally runs pack, verify, fallback, and stats, and writes output.
3. **Orchestration** (`obfuscate` L3338, `_run_pipeline` L3426): builds a config
   (`build_steps_config`), creates a Lupa `LuaRuntime`, loads the Prometheus modules into
   it, and runs `_BOOTSTRAP` (a Lua string at L2448) for each pass.
4. **Embedded Lua engine** (`_BUNDLE`, L27-2447): a zlib+base64 JSON map of 87 Lua
   modules (decoded size ~716 KB). Modules are: `prometheus.parser`, `.tokenizer`,
   `.unparser`, `.ast`, `.scope`, `.compiler.*` (a full Lua-to-bytecode-style compiler,
   ~200 KB), `.pipeline`, `.steps.*` (see §3), `.namegenerators.*`, plus `cli`, `config`,
   `presets`, `logger`, `colors`, `highlightlua`, and `hotscan`.
5. **Static analysis in Python** (regex-based): `_strip_code` (L3503), `detect_target`
   (L3530), `analyze` (L3540), `analyze_auto` (L2788), `_detect_recursion` (L2638),
   `_identity_risk` (L2726), `_complexity_error` (L3288), `detect_vm_encrypt` (L9048).
6. **Luau front-end** (L4168-5450): a hand-written Python scanner that skips comments and
   strings, reads type annotations, and rewrites Luau-only syntax (backtick strings,
   number literals, generics, casts) into Lua 5.1 form. Also an embedded compressed Lua
   module `_LUAF_B64` (L4423, executed via Lupa at L4884) for the same job.
7. **Packer** (`pack_v15` L6457, `_pack_lph` L8462, `_lph_build_shell` L8122, plus about
   ~3,000 lines of `_lph_*` generators L6614-7744): LZ77 + base85 + custom S-box stream
   cipher + generated loader shell. Two pack styles: `lph` and `classic`
   (`_pack_loader` L5587, `_pack_outer` L5928).
8. **Verification** (`verify` L4019, `_run_verifier` L3677, `_compare` L3772,
   `_VERIFIER_RUNNER` L3641, `_verifier_source` L2580): runs original and obfuscated code
   through a Lua runtime and compares outputs. Runtime is picked from Lupa modules
   (`pick_runtime` L3625).
9. **Build-with-time-limit** (`build_with_time_limit` L3827, `_run_build_job` L3808): forks
   a child Python process (`subprocess.run([sys.executable, __file__, JOB_FLAG, ...])`)
   to enforce a time budget.

### Entry points (verified)

- `python obfuscation.py [inputs...] [options]` -> `main()`.
- `--selftest [PRESETS]` -> `run_selftest`.
- `--list-presets`, `--list-steps` -> `list_presets()`, `list_steps()`.
- Internal `--__build-job <file>` -> `_run_build_job` (child process only).

### Dependencies (verified by grep)

- Standard library: argparse, base64, io, json, math, os, random, re, string, secrets,
  subprocess, sys, tempfile, time, zlib, pathlib.
- Third party: `lupa` (required at import, L21-24; the file raises `SystemExit` without it).
- Runtime-specific imports: `lupa.lua51`, `lupa.luajit21`, `lupa.luajit20`, `lupa.lua54`
  (used only through `importlib`).
- Subprocess to `sys.executable` (Python) in `_run_verifier` (L3689) and
  `build_with_time_limit` (L3855).
- Duplicate `import re` at L4168 (already imported at L11).

---

## 3. Preset and step inventory (verified)

Presets (`PRESETS`, L2592): Minify, Fast, Vmify, Safe, Medium, Strong, Ultra, Fortress,
Paranoid. Fallback chain (`FALLBACK_CHAIN`, L2593) and strength order (`STRENGTH_ORDER`,
L2605) are hard-coded. Relative cost multipliers are in `PERF` (L2595) and `COST` (L2600).

Steps in the bundled Lua engine (`prometheus.steps.*`, all present in `_BUNDLE`):
`AddVararg`, `AntiTamper`, `BytecodeVm`, `ConstantArray`, `ControlFlowFlatten`,
`DeadWeave`, `EncryptNames`, `EncryptStrings`, `MutateExpressions`,
`NumbersToExpressions`, `ProxifyLocals`, `SplitStrings`, `Vmify`, `Watermark`,
`WatermarkCheck`, `WrapInFunction`.

Step aliases (`STEP_ALIASES`, L2980) map short names such as `vm`, `enc`, `names`,
`const`, `num`, `expr`, `split`, `cff`, `at`, `wrap`, `weave`. Settings knobs are in
`STEP_KNOB` (L3031) and risky steps in `STEP_RISKY` (L3042).

Feature sets are hard-coded lists: `_NO_VM_STEPS` (L2751), `_FRAME_STEPS` (L2780),
`_NO_VM_HUGE` (L2774), and similar. These are not verified to match the presets at
runtime; a per-preset check was not performed.

---

## 4. Feature inventory

### 4.1 Keep (general-purpose functionality)

- Lua 5.1 and Luau parsing via a Lua-based tokenizer/parser/unparser (Prometheus engine).
- Luau type stripping (`strip_luau_types` L5225, `--strip-luau-types never|auto|always`).
- Luau-to-Lua 5.1 normalisation (`luau_front_lower` L5113, `luau_front_check` L5196).
- Target detection (`detect_target` L3530, `--target auto|lua51|luau`).
- Steps: names, strings, constant array, number expressions, expression mutation,
  split strings, control-flow flattening, wrap in function, proxify locals, dead code.
- Presets Minify through Fortress and their step chains (`--steps`, `--config`).
- Fixed-seed reproducible builds (`--seed`, `_next_seed` L3485).
- Output size budget logic (`size_budget_for` L3331, `LEAN_LADDER` L3314).
- Static analysis report (`--analyze`, `analyze`, `analyze_auto`).
- Stats (`--stats`, `collect_stats` L4110).
- Verification by differential execution (`--verify`, `verify` L4019, `_compare` L3772).
- Pass repetition (`--passes N`) and reparse check (`--no-reparse` to skip).

### 4.2 Keep, but re-check design

- Multi-pass pipeline (`--passes`): each pass re-creates the Lua runtime (see §5).
- Name generators (`MangledShuffled`, `Mangled`, `Il`, `Number`, `Confuse`). `Il` is
  excluded from auto mode for size reasons (see comment at `obfuscate`).
- Packer `v15` (`pack_v15`) and `classic` style. Heavy and tied to the legacy loader format.
- Complexity guard (`_complexity_error` L3288) and CFF budget (`_cff_budget` L3279).

### 4.3 Executor-specific or deployment-specific: out of scope pending user decision

These features exist in the legacy file and are not migrated. The user's stated primary
target is Roblox executor scripts, so these need an explicit decision before any work.

- `--xeno` and `--paid` executor profiles (mutually exclusive, L8762-8765).
- `--anti-executor` (L8862): fails the build when executor globals are present; help text
  says it is for scripts "that must not run inside an executor".
- `--shield soteria` (L8883): a runtime preamble with environment probes and honeypot
  globals, marked in the help text as loud and opt-in.
- AI-bait and decoy generators: `_lph_gen_ai_bait` (L7695), `_pack_bait_script` (L6418),
  `_lph_gen_decoys` (L7419), `_lph_gen_hostgate` (L7307).
- Anti-tamper and host gating in the packer: `_lph_gen_antitamper` (L7199),
  `_lph_gen_tail` (L7495), and `_pack_loader_gate` (L6285).
- Branding defaults: `--brand Neverluse` and `--discord <URL>` (L8808-8811) are embedded
  in every output unless `--no-brand` is passed. These are a configuration choice.

### 4.4 Remove candidates (not removed; need call graph and tests first)

- `COST_AWARE = False` (L2590) is referenced 7 times. Usage not verified in detail.
- `--analyze` vs `analyze_auto` overlap. Not verified which path is the live one.
- `_arith`/`lph_arith_encode` (L7911 area): referenced only via `LphRangeEnc` (2 refs).
  Not verified whether it is live.

Per the spec, nothing is removed without a call graph and a test that proves it unused.

---

## 5. Defects and bottlenecks (verified by reading)

1. **New Lua runtime per pass.** `_run_pipeline` creates `LuaRuntime(...)` inside the
   `for pass_index` loop (L3431). Each pass also re-executes `_BOOTSTRAP`.
2. **Module bundle decoded repeatedly.** `_load_modules()` decodes and JSON-parses the
   ~716 KB bundle. It is called in `obfuscate` as a default (L3348), in `_run_build_job`
   (L3816), in `verify`'s probe path (L3885), and once in `main` (L9869) and
   `list_presets` (L9001). The result is passed down in some paths and not others.
3. **Verifier spawns a Python subprocess per run.** `_run_verifier` (L3677-3689) writes
   `runner.py` and `core.py` to a temp dir and runs `sys.executable` for each verification.
   Combined with `build_with_time_limit` (L3855), which forks a whole Python child for each
   build, this is expensive on every file.
4. **Verifier source is compressed twice.** `_verifier_source` (L2580) decodes a separate
   zlib/base64 blob at each call.
5. **Luau front-end is regex/hand-scanner based.** Analysis of syntax is done with
   character-level scanners (`_skip_comment_or_string` L4180, `_find_type_end` L4248,
   `_transpile_backtick` L4341), not from the AST. This is a correctness risk for Luau.
6. **Two Luau front-ends.** The Python scanner (L4168-5450) and the embedded Lua module
   `_LUAF_B64` (L4423) both normalise Luau. Their coverage overlaps; this is not verified
   for differences.
7. **Duplicated import** of `re` at L4168.
8. **Dead-looking compile-time constants**: `COST_AWARE` and `_CAPTURE_NOTE` (L2758) are
   present but their live use was not verified.
9. **Monolith.** One file of ~9,900 lines, with about 3,000 lines of packer generators
   and about 5,000 lines of Luau front-end and CLI code.
10. **Hard `lupa` dependency at import time** (L21-24). The file cannot even show `--help`
    without `lupa`. (Verified: the import is at module top level.)
11. **Recursion and identity analysis use regex** (`_AUTO_*` patterns L2607-2784).
    Not verified for false positives.

---

## 6. Legacy -> new component mapping (planned, not implemented)

| Legacy component | Lines | Planned new component | Notes |
|---|---|---|---|
| `build_parser`, `main` | L8730, L9839 | `apps/cli` (`args.ts`, `index.ts`) | Keep general flags; executor flags see §4.3 |
| `process_file` | L9068-9830 | `packages/orchestrator/pipeline.ts` | Split into stages |
| `obfuscate`, `_run_pipeline` | L3338, L3426 | `packages/orchestrator/job-runner.ts` + native core | One runtime per job, not per pass |
| `_load_modules`, `_BUNDLE` | L3251, L27 | Not carried over | Replace with pinned source of truth in repo |
| `_BOOTSTRAP` | L2448 | Native core `engine/src/transforms` | Re-implement, do not copy |
| `prometheus.parser` etc. (Lua) | in bundle | `native/luau-vendor` (official Luau AST) | Per spec, prefer official parser |
| Presets and steps | L2592-3050 | `profiles/*.json` | Data only, validated by schema |
| Luau front-end | L4168-5450, L4423 | Official Luau parser + AST | Remove regex scanners |
| Packer v15 | L5483-8460 | `native/engine/src/packer` | Not started; see §4.2 |
| Verifier | L2580-4080 | `native/engine/src/verifier` + harness | Reuse harness, no per-run subprocess |
| `analyze*`, `_detect_*` | L2638-2790, L3540 | `native/engine/src/analysis` | Use AST |
| Executor features | see §4.3 | Not migrated | Awaiting user decision |

---

## 7. Unsupported or doubtful scenarios (from reading, not from running)

- Luau syntax the regex scanners do not cover (not enumerated; not verified).
- Lua 5.2, 5.3, 5.4 input: the legacy `--target` only accepts `auto`, `lua51`, `luau`.
  Multi-version support is not present.
- Very large inputs: `MAX_LOWER_BYTES = 4_000_000` (L3878) caps some paths; behaviour
  above this cap is not verified.
- Output that exceeds `size_budget_for` budgets falls back down the preset chain. The
  fallback behaviour was not executed.

---

## 8. Baseline status (not performed)

- Selftests (`--selftest`): **not run** (no `lupa` available in this environment, and
  installing it was out of scope for this audit).
- Build time, memory, output size, and runtime overhead: **not measured**.
- Verifier results: **not measured**.

---

## 9. Migration plan (summary)

1. Get user decision on §4.3 (executor and deployment features) before any design work.
2. Stage A baseline: install `lupa` in a throwaway environment, run `--selftest` and
   `--list-presets`, record size and time for a fixed sample set. Fill in §8.
3. Build a call graph of the Python file (AST-based) to confirm the §4.4 remove candidates.
4. Implement the TypeScript CLI and native parse/emit slice per spec phases B-C, using the
   official Luau parser.
5. Re-implement transforms one at a time with regression tests (spec phase D).
6. Packer and VM work (spec phases E-F) only after §4.3 is decided.

---

## 10. Open questions for the user

- Confirm whether executor-specific features (§4.3) are in scope. Current assumption: no.
- Confirm the default branding (`Neverluse`, Discord link) should not be carried over.
- Confirm the Lua version scope (spec asks for 5.1-5.4 plus Luau; legacy only has 5.1 and Luau).
