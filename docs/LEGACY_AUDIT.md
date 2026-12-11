# Legacy audit: `obfuscation(1).txt`

Status: **read-only audit**. The legacy file was read, not executed. No selftests were run,
no measurements were taken, and no code was changed. Anything not checked is marked
`not verified`.

Source: `obfuscation.txt` (9,889 lines, ~588 KB), kept outside the repo in `/tmp/arena-coding-uploads/`.

Labels used below:
- **[confirmed]** – read directly in the source (line numbers given).
- **[inferred]** – reasoned from the source, not executed.
- **[recommendation]** – a proposal for the new project, not a decision.
- `not verified` – not checked; do not rely on it.

---

## 0. Target environment

The primary target of the new project is **Roblox executor scripts**. Executor-related
features of the legacy file are therefore analysed in §4, not excluded. Classification
in §4 is about compatibility with that target, not about whether the feature exists.

---

## 1. Architecture of the legacy tool

### 1.1 Layers [confirmed unless noted]

1. **CLI** – `build_parser` (L8730) and `main` (L9839). About 60 options.
   `main` dispatches to `process_file` (L9068) per input, `run_selftest`, `list_steps`,
   `list_presets`, or the child build job (`--__build-job`, L3808).
2. **Per-file driver** – `process_file` (L9068 to ~L9830): reads the file, runs the Luau
   front-end, detects the target, chooses preset and steps, calls `obfuscate`, optionally
   packs, verifies, falls back, computes stats, and writes output.
3. **Orchestration** – `obfuscate` (L3338) and `_run_pipeline` (L3426). Builds a steps
   config, creates a Lupa `LuaRuntime`, loads the Lua module set into it, and runs the
   `_BOOTSTRAP` Lua string (L2448) once per pass.
4. **Embedded Lua engine** – `_BUNDLE` (L27–2447): a zlib + base64 JSON object holding
   87 Lua modules (~716 KB decoded). It contains a Prometheus-derived parser, tokenizer,
   unparser, AST, scope, a compiler (`prometheus.compiler.*`), a pipeline, the step modules
   (`prometheus.steps.*`), name generators, and helper modules (`cli`, `config`, `presets`,
   `logger`, `colors`, `highlightlua`, `hotscan`). Origin: Prometheus-derived; the exact
   upstream version is `not verified`.
5. **Python-side static analysis** – regex based: `_strip_code` (L3503), `detect_target`
   (L3530), `analyze` (L3540), `analyze_auto` (L2788), `_detect_recursion` (L2638),
   `_identity_risk` (L2726), `_complexity_error` (L3288), `detect_vm_encrypt` (L9048).
6. **Luau front-end** – see §2.
7. **Packer** – `pack_v15` (L6457), `_pack_lph` (L8462), `_lph_build_shell` (L8122), the
   `_lph_*` generators (L6614–7744), and the classic loader `_pack_loader` (L5587) and
   `_pack_outer` (L5928). See §3 for what "lph" means.
8. **Verification** – `verify` (L4019), `_run_verifier` (L3677), `_compare` (L3772),
   `_VERIFIER_RUNNER` (L3641), `_verifier_source` (L2580), `pick_runtime` (L3625).
9. **Time-limited build** – `build_with_time_limit` (L3827) starts a child Python process
   (`subprocess.run([sys.executable, __file__, JOB_FLAG, ...])`, L3855).

### 1.2 Entry points [confirmed]

- `python <tool>.py [inputs...] [options]` → `main()`.
- `--selftest [PRESETS]` → `run_selftest` (L8705).
- `--list-presets`, `--list-steps` → `list_presets()` (L8999), `list_steps()` (L8924).
- `--__build-job <file>` → `_run_build_job` (child process only).

### 1.3 Dependencies [confirmed]

- Standard library: argparse, base64, io, json, math, os, random, re, string, secrets,
  subprocess, sys, tempfile, time, zlib, pathlib.
- Third party: `lupa`, imported at module top level (L21–24). Without it the file exits
  with `SystemExit`, so even `--help` does not run.
- Lupa runtime modules, loaded by name through `importlib`: `lupa.lua51`, `lupa.luajit21`,
  `lupa.luajit20`, `lupa.lua54` (L3608–3625).
- Python child processes via `sys.executable`: `_run_verifier` (L3689) and
  `build_with_time_limit` (L3855).
- `import re` appears twice (L11 and L4168).

---

## 2. How Luau is handled (corrected)

The legacy tool does **not** contain a full native Luau parser. Luau input goes through a
preprocessing stage before the Prometheus parser sees it. [confirmed for the steps listed]

1. **Luau front-end, Python side** [confirmed]:
   - `luau_front_lower` (L5113) rewrites Luau-only literal and attribute syntax into forms
     Lua 5.1 reads the same way. Comments are not touched so line numbers stay valid.
   - `strip_luau_types` (L5225) removes type annotations and casts. Controlled by
     `--strip-luau-types never|auto|always`.
   - `luau_front_check` (L5196) runs a check on the result.
   - The scanners are character-level (`_skip_comment_or_string` L4180, `_find_type_end`
     L4248, `_transpile_backtick` L4341), not AST based.
2. **Luau front-end, embedded Lua module** [confirmed]: `_LUAF_B64` (L4423) is a second,
   compressed Lua module, loaded through Lupa (L4884). Overlap with (1) is `not verified`.
   The code says the front-end is optional: "if the embedded module cannot be built,
   `_luau_front()` returns None and the tool behaves exactly as before" (L4419–4422).
3. **Target detection** [confirmed]: `LUAU_MARKERS` (L3511) is a list of regexes for Luau
   constructs (`continue`, compound assignment, `export type`, type aliases, typed locals,
   directive comments). `detect_target` (L3530) uses these. `--target auto|lua51|luau` and
   the shortcuts `--lua51` / `--luau` override detection.
4. **Prometheus parser** [confirmed]: the bundled `prometheus.parser` and
   `prometheus.tokenizer` / `prometheus.unparser` run after (1)–(2). The `--target` help
   text calls it the "parser/unparser target". The Lua 5.1 path is the primary one; the
   `luau` setting changes the unparser output as well. Which Luau constructs the parser
   accepts without preprocessing is `not verified`.

**Correct statement:** the legacy engine handles Lua 5.1 natively and a limited Luau subset
after preprocessing. It is not a general Luau parser, and it does not model Lua 5.2–5.4.

Consequence for the new project [recommendation]: a real Luau AST (for example the official
Luau front-end) would replace the regex and character scanners. This is a recommendation,
not a decision, and it needs its own evaluation.

---

## 3. Packer naming (corrected)

- **`lph` is this tool's own implementation, not Luraph's.** The `--pack-style lph` help text
  says it "generates a Luraph v15-LIKE" structure [confirmed, L8822]. It is a re-creation in
  the style of Luraph v15 by the legacy author, and it is not original Luraph code.
- **Not verified:** how closely `lph` output resembles real Luraph v15 output. No comparison
  was made, and no claim about detection resistance or protection strength is made here.
- `pack_v15` (L6457) is the function name for the default pack mode. "v15" in the name refers
  to the same style, not to official Luraph code.
- `classic` (`--pack-style classic`) is a second, older loader shape (`_pack_loader`,
  L5587). Its relation to `lph` is `not verified`.

---

## 4. Executor-related features: classification

Context: the new project targets Roblox executor scripts (§0). The table classifies each
legacy feature by compatibility with that target. Compatibility is judged from the
legacy source and help text only.

### 4.1 Gating [confirmed]

Only four options are registered under `if os.environ.get("PROMETHEUS_DEV"):` (L8755):
`--preset`, `--budget`, `--xeno`, and `--paid`. Without the variable set, these flags do not
exist and argparse rejects them. The help text in the non-dev branch says "weak presets
(Fast/Safe/Medium/...) and executor profiles were removed" (L8745–8747).

So `--xeno` and `--paid` are developer-only options. All other executor-related options in
§4.2 are registered unconditionally.

### 4.2 Classification table

Categories:
- **A – incompatible with the target**: the feature works against the stated target.
- **B – needs a separate decision**: the feature touches executor behaviour in a way that
  cannot be judged as useful without a discussion of intended use. Not designed here.
- **C – neutral**: not tied to any execution environment (none of the executor features
  fall here).

| Feature | Source | Category | Notes |
|---|---|---|---|
| `--anti-executor` | L8862 | **A** | Its own help text says it fails the build when typical executor globals are present and is for scripts "that must not run inside an executor" [confirmed]. It is the opposite of the stated target. Only active for the Luau target, off by default. |
| `--xeno` | L8762, gated by `PROMETHEUS_DEV` | **B** | Help: "weak-executor profile (lightest hardened chain)" [confirmed]. Names a specific executor. Needs a decision. |
| `--paid` | L8764, gated by `PROMETHEUS_DEV` | **B** | Help: "paid-executor profile (unlimited budget)" [confirmed]. Needs a decision. |
| `--shield soteria` | L8883 | **B** | Help text describes a runtime preamble with environment probes and honeypot globals [confirmed]. Opt-in in the legacy code. |
| `--shield classic` | L8883 (default) | **B** | Help: tamper checks and an error prelude [confirmed]. Default in the legacy code. |
| Decoy and bait generators (`_lph_gen_decoys` L7419, `_pack_bait_script` L6418, `_lph_gen_ai_bait` L7695) | source | **B** | Generated code meant to mislead readers or analysers. Purpose and effect in a real executor `not verified`. |
| Host gating (`_lph_gen_hostgate` L7307, `_pack_loader_gate` L6285, `resolve_pack_gate` L6373) | source | **B** | Conditional execution based on host state [inferred from name and structure]. |
| Anti-tamper in packer (`_lph_gen_antitamper` L7199) | source | **B** | Tamper checks in generated output [confirmed by name; behaviour `not verified`]. |
| `--decoys`, `--mix`, `--fake-noise`, `--no-decoy-guard` | L8867–8882 | **B** | Options controlling the decoy and noise generators above [confirmed]. |
| `--brand`, `--discord`, `--no-brand` | L8808–8851 | **B** | Branding comment with a default nickname and Discord link [confirmed]. Not a runtime feature, but a default that the user must decide on. |

Items in category **B** are not recommended as features of the new project until the user
decides, with a stated rationale, whether they belong to the target. This document does not
design, extend, or evaluate their effectiveness.

Items with no executor link (the general steps and presets, §5.1) are listed in §5.

### 4.3 What this means in practice

- The legacy file contains an explicit mechanism for refusing execution in executors
  (`--anti-executor`). That mechanism cannot be carried over unchanged into a project whose
  primary target is executor scripts.
- Most other executor-linked features are category B. The decision is the user's. The audit
  does not recommend keeping, dropping, or extending them.

---

## 5. Feature inventory (non-executor)

### 5.1 General features [confirmed in source; quality `not verified`]

- Lua 5.1 and Luau input via the preprocessing in §2 and the bundled Prometheus parser.
- Luau type stripping (`--strip-luau-types`).
- Target detection and override (`--target`, `--lua51`, `--luau`).
- Steps: names (`EncryptNames`), strings (`EncryptStrings`), constant array
  (`ConstantArray`), number expressions (`NumbersToExpressions`), expression mutation
  (`MutateExpressions`), string splitting (`SplitStrings`), control-flow flattening
  (`ControlFlowFlatten`), function wrapping (`WrapInFunction`), local proxies
  (`ProxifyLocals`), dead code (`DeadWeave`), `AddVararg`, `Watermark`, `WatermarkCheck`,
  `Vmify`, `BytecodeVm`, `AntiTamper`.
- Presets, handled in two separate ways:
  - **Presets as internal objects** [confirmed]: nine names are defined in the source
    (`PRESETS`, L2592: Minify, Fast, Vmify, Safe, Medium, Strong, Ultra, Fortress, Paranoid),
    along with the fallback order (`FALLBACK_CHAIN`, L2593), a Lua-side `presets` module
    in the bundle, and the `preset` argument of `obfuscate` (L3338). These exist inside the
    program regardless of CLI flags.
  - **Selecting a preset through the CLI** [confirmed]: the `--preset` option is registered
    only when `PROMETHEUS_DEV` is set (L8756, see §4.1). Without that variable, the user
    cannot name a preset on the command line.
  - **Auto mode** [confirmed]: the default `--preset Auto` (L9198, L9216) calls
    `analyze_auto` (L2788), which picks a preset or derives a custom step chain labelled
    "Hardened (no VM)" or "Hardened (no VM, no wrap)". The exact selection rules were not
    traced in full: `not verified`.
  - **Custom chains** [confirmed]: `--steps` and `--config` build a step chain directly
    (L9198–9212). They are not gated by `PROMETHEUS_DEV`. Which preset-equivalent chains
    the CLI can reach without the variable: `not verified` beyond Auto mode.
- Custom step chains (`--steps`, `--config`), step aliases (`STEP_ALIASES` L2980).
- Seeded builds (`--seed`, `_next_seed` L3485).
- Output size budget (`size_budget_for` L3331, `LEAN_LADDER` L3314).
- Static analysis (`--analyze`), statistics (`--stats`, `collect_stats` L4110).
- Verification by differential execution (`--verify`, `verify` L4019, `_compare` L3772).
- Pass repetition (`--passes`), reparse check (`--no-reparse` to skip).

### 5.2 Keep, but re-check design

- Multi-pass pipeline (see §6, item 1).
- Name generators (`MangledShuffled`, `Mangled`, `Il`, `Number`, `Confuse`). `Il` is
  excluded from auto mode, per a comment at L3292 area of `obfuscate` [confirmed].
- Packer modes `lph` and `classic` (see §3). Heavy and tied to the legacy loader format.
- Complexity guard (`_complexity_error` L3288) and CFF budget (`_cff_budget` L3279).

### 5.3 Possibly unused code (not removed)

Nothing is confirmed unused. Each item below needs a call graph and tests before any
decision:
- `COST_AWARE = False` (L2590), 7 references, live use `not verified`.
- `--analyze` path vs `analyze_auto` (L2788): which one is live `not verified`.
- `lph_arith_encode` (L7911), referenced via the `LphRangeEnc` class (2 references in total)
  `not verified`.
- `_CAPTURE_NOTE` (L2758) `not verified`.

---

## 6. Defects and bottlenecks

Items are from reading the source. Impact is `not measured`.

1. **New Lua runtime per pass** [confirmed]: `_run_pipeline` creates `LuaRuntime(...)` inside
   the `for pass_index` loop (L3431) and re-executes `_BOOTSTRAP`.
2. **Module bundle decoded repeatedly** [confirmed]: `_load_modules()` (L3251) decodes and
   parses the bundle. It is called from `obfuscate` as a default (L3348), `_run_build_job`
   (L3816), `verify`'s probe path (L3885), `list_presets` (L9001), and `main` (L9869). Some
   paths pass the result down and some do not. Cost: `not measured`.
3. **Python child process per verification run** [confirmed]: `_run_verifier` (L3677–3689)
   writes `runner.py` and `core.py` to a temp directory and runs `sys.executable`.
   `build_with_time_limit` (L3855) also starts a child Python process per build. Cost:
   `not measured`.
4. **Verifier source decoded at each call** [confirmed]: `_verifier_source` (L2580) decodes a
   separate compressed blob each time.
5. **Luau handling is character-level, not AST based** [confirmed]: see §2. Correctness risk
   for Luau input `not verified` beyond the constructs noted in §2.
6. **Two Luau front-ends with unknown overlap** [confirmed existence, overlap `not verified`]:
   Python scanner (L4168–5450) and embedded Lua module `_LUAF_B64` (L4423).
7. **Duplicated import of `re`** [confirmed]: L11 and L4168.
8. **Import-time hard dependency on `lupa`** [confirmed]: L21–24. Affects `--help` too.
9. **Monolith** [confirmed]: one file of 9,889 lines. Roughly 3,000 lines are `_lph_*`
   generators; the Luau front-end and CLI add thousands more.
10. **Regex-based analysis** [confirmed]: `_AUTO_*` patterns (L2607–2784) and `LUAU_MARKERS`
    (L3511). False positive and false negative rates `not verified`.

---

## 7. Legacy → new component mapping (planned)

These are recommendations for the new project. They are not decisions and not part of
the existing implementation.

| Legacy component | Lines | Recommended new component | Status |
|---|---|---|---|
| `build_parser`, `main` | L8730, L9839 | CLI layer | recommendation |
| `process_file` | L9068–9830 | Orchestration / pipeline stages | recommendation |
| `obfuscate`, `_run_pipeline` | L3338, L3426 | Job runner; one runtime per job | recommendation |
| `_load_modules`, `_BUNDLE` | L3251, L27 | Replace with versioned source files in the repo | recommendation |
| `_BOOTSTRAP` | L2448 | Re-implement, do not copy | recommendation |
| Prometheus parser, tokenizer, unparser (Lua) | in bundle | Official Luau front-end, if it fits the license and API | recommendation; evaluation needed |
| Presets and steps | L2592–3050 | Profile data files, validated | recommendation |
| Luau preprocessing | L4168–5450, L4423 | Replace with AST-based handling | recommendation |
| Packer `lph` / `classic` | L5483–8460 | Reimplementation or replacement | recommendation; undecided |
| Verifier | L2580–4080 | Reuse harness, avoid per-run child process | recommendation |
| Static analysis | L2638–2790, L3540 | AST-based analysis | recommendation |
| Executor-linked features | §4.2 | Per user decision | **blocked on user decision** |

---

## 8. Unsupported or doubtful scenarios

Not exercised. Listed from reading only.

- Luau syntax outside what §2 rewrites: `not verified`.
- Lua 5.2, 5.3, 5.4: not supported by the `--target` choices [confirmed]. The executor target
  is described separately in §0.
- Inputs above `MAX_LOWER_BYTES = 4_000_000` (L3878): behaviour above the cap `not verified`.
- Output over the size budget falls back down the preset chain: `not verified`.

---

## 9. Baseline status

- Selftests (`--selftest`): **not run**.
- Build time, peak memory, output size, runtime overhead: **not measured**.
- Verifier outcomes on any sample: **not measured**.
- Lupa availability in the environment: **not checked**.

No performance claim in this document is backed by a measurement.

---

## 10. Next steps (recommendations)

1. The user decides the category-B items in §4.2, with a stated rationale for each one they
   keep.
2. Establish a baseline in a separate environment: install `lupa` there, run `--selftest` and
   `--list-presets`, and record size and time for a fixed sample set. Fill in §9.
3. Build an AST-based call graph of the legacy file to confirm or reject the items in §5.3.
4. Evaluate whether the official Luau front-end meets the project's needs (license, API,
   build). Do not assume it is adopted.

---

## 11. Open questions

- Which category-B items does the user want in the new project, and on what rationale?
- Should the default branding (`Neverluse` and the Discord link) be carried over? Current
  assumption: no.
- Which Lua versions are in scope beyond the executor target? The legacy file supports only
  Lua 5.1 and a Luau subset.
