# OpenSource

# Contribution [#]: Eventual-Inc/Daft #6885 - feat: Add `to_map` constructor function - (https://github.com/Eventual-Inc/Daft/issues/6885)



**Contribution Number:** 1  
**Student:** Ruthvika Dasaraju 
**Issue:** docs: [Eventual-Inc/Daft #6885 — feat: Add `to_map` constructor function](https://github.com/Eventual-Inc/Daft/issues/6885)
**Status:** Phase II
**Type:** Missing-feature request (not a bug). "Reproducing" therefore means demonstrating, consistently, that the `to_map` constructor is absent while its sibling constructors (`to_struct`, `to_list`) exist.
**Contributor:** ruthvika-raj
**Working branch:** https://github.com/ruthvika-raj/Daft/tree/feat-to-map-issue-6885

---

## Why I Chose This Issue

I chose this issue because it focuses on improving the developer onboarding experience for RustChat. While exploring the repository, I noticed that the project's frontend tooling has standardized on Node.js 24, but the local development documentation does not clearly communicate this requirement. This kind of documentation gap can create unnecessary friction for new contributors, especially when installation or build commands fail due to version incompatibilities rather than actual code issues.

---

## Understanding the Issue

### Problem Description
Right now the repository seems to need Node.js 24 for doing the local frontend work, but honestly this is not very clearly spelled out anywhere for people who contribute. So developers might start with an older Node.js version (because they just do), and then you can end up with those “unsupported engine” warnings, issues during dependency installation, or even outright frontend build failures.

So the issue asks for clarification to be added to the project documentation, so contributors know exactly which Node.js release they should install before trying to work on the frontend.

### Expected Behavior

The documentation should make it very explicit that Node.js 24 is required for local front end development, not just “suggested” or optional. Ideally, the first time someone lands in the setup area, they should see it right away.  

A contributor who is skimming the setup instructions should be able to spot which Node.js version they need before they run any install or build commands. Also the documentation should keep it consistent, meaning whenever frontend setup prerequisites show up, it should always reference Node.js 24, with no exceptions or vague wording.

### Current Behavior

The current docs don’t really spell out that Node.js 24 is the expected runtime for the frontend work. So yeah, contributors might just grab an older Node.js release and then, during dependency installation or when running frontend builds, they hit environment errors. It looks like the project is broken , but it’s more about the unsupported Node.js version, kind of misleading.

And then the confusion starts, because the failures seem like a project issue at first glance… but they are caused elsewhere. The project, honestly, has already aligned the tooling and the whole dev setup around Node.js 24, though the documentation doesn’t say it strongly enough or in a way that’s super obvious.

### Affected Components

Project README documentation
Frontend development setup instructions
Contributor onboarding documentation
Any installation or development guides that mention Node.js, pnpm, or frontend build commands
Environment requirement documentation related to local development

---

## Reproduction Process

### Environment Setup

Platform: macOS (Apple Silicon / arm64). Daft is a Python front-end (`daft/`) over a Rust engine (`src/`, ~55 crates), built with **maturin**. Setup followed `AGENTS.md` / `CONTRIBUTING.md`. Total setup time ≈ 75 min, most of it the first Rust compile.

Challenges hit and how they were resolved:

1. **No Rust toolchain installed** (`cargo`/`rustc`/`maturin` missing).
   *Fix:* installed `rustup` via the official installer with `--default-toolchain none`. The repo pins **`nightly-2025-09-03`** in `rust-toolchain.toml`, which `rustup` auto-installed (with `rustfmt` + `clippy`) on first use inside the repo. Verified with `make check-toolchain` → "Toolchain is correct."

2. **System Python was 3.14, which is too new for Daft's pinned dependencies** (Daft targets `>=3.10`).
   *Fix:* did **not** use system Python. `make .venv` uses `uv` to create an isolated venv on **Python 3.11.15** (`Makefile` default `PYTHON_VERSION ?= python3.11`); `uv` fetched 3.11 automatically. System 3.14 left untouched.

3. **Apple Silicon `grpcio` build hack.** The `Makefile` has an `IS_M1` branch that sets OpenSSL flags for `grpcio`.
   *Fix:* not needed — the default `make .venv` (`IS_M1=0`) synced all deps cleanly using prebuilt wheels.

4. **First build is slow.** `make build` (debug `maturin develop`) compiled ~570 crates.
   *Result:* `Finished dev profile in 5m 06s`, `Installed daft-0.3.0.dev0` as an editable dev install. Incremental rebuilds after a Rust edit are seconds–minutes.

   
Commands used:
```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y --default-toolchain none --profile minimal
source "$HOME/.cargo/env"
make .venv      # uv venv on Python 3.11 + uv sync deps
make build      # maturin develop (debug). 5m06s first time
```

### Steps to Reproduce

These steps show the feature is missing and reproduce it consistently. Run from the repo root with the dev venv.

1. Build and install Daft in editable mode: `make build`.
2. Confirm the sibling constructors exist and the target one does not:
   ```bash
   DAFT_RUNNER=native .venv/bin/python -c "
   import daft
   print('Daft version:', daft.__version__)
   from daft.functions import to_struct, to_list   # both import fine
   print('to_struct exists:', callable(to_struct))
   print('to_list   exists:', callable(to_list))
   from daft.functions import to_map               # this is the missing feature
   "
   ```
3. **Expected (desired behavior):** `to_map` imports and can build a `Map[K, V]` column from `(key, value)` expression pairs, mirroring `to_struct` / `to_list`.
4. **Actual (current behavior):** the first three imports succeed, then the last line fails with:
   ```
   ImportError: cannot import name 'to_map' from 'daft.functions'
   ```
5. Cross-check the gap directly in source — `to_map` is not exported and not implemented:
   ```bash
   grep -rn "to_map" daft/ src/        # no results
   grep -rn "to_struct" daft/functions/__init__.py   # sibling IS exported
   ```

Reproduced 2×, identical result each time → consistent, not a fluke.

### Reproduction Evidence

- **Branch in fork:** https://github.com/ruthvika-raj/Daft/tree/feat-to-map-issue-6885
- Observed output:
  ```
  Daft version: 0.3.0-dev0
  to_struct exists: True
  to_list   exists: True
  ImportError: cannot import name 'to_map' from 'daft.functions'
  ```

---

## Solution Approach

### Implementation Plan (UMPIRE)

**Understand.**
Daft can read map columns from external sources and read values with `map_get`, but provides no way to *construct* a map column from expressions. `to_struct` and `to_list` constructors exist; the analogous `to_map` does not. Goal: add `daft.functions.to_map(*pairs)` that takes `(key, value)` expression pairs and returns a `Map[K, V]` column, with all keys sharing one type and all values sharing one type.

**Match (existing patterns in the codebase to copy).**
- **Python wrapper:** `daft/functions/struct.py` — `to_struct(...)` ends with `Expression._call_builtin_scalar_fn("struct", *args)`. `to_map` follows the same shape with the engine name `"map"`.
- **Rust engine fn:** `src/daft-functions/src/to_struct.rs` — `ToStructFunction` implements the `ScalarUDF` trait (`name` / `call` / `get_return_field`). `to_map` is the direct analog, with extra logic to pair keys/values and assemble a `MapArray` (stored as `List[Struct{key, value}]`).
- **Registration:** `src/daft-functions/src/lib.rs` registers siblings at `pub mod to_struct;` (line 20), `use to_struct::ToStructFunction;` (line 33), and `parent.add_fn(ToStructFunction);` (line 76). `to_map` gets one new line in each spot.
- **Reference:** maintainer-authored PR [#6887](https://github.com/Eventual-Inc/Daft/pull/6887) (closed unmerged to leave as a good-first-issue) sketches this exact approach; its only review note was an automated import-ordering nit.

**Plan (files to touch).**
1. `daft/functions/map.py` *(new)* — `to_map(*pairs: tuple[Expression, Expression])`: validate ≥1 pair and each is a 2-tuple, flatten to `[k1, v1, k2, v2, ...]`, call `_call_builtin_scalar_fn("map", *flat)`. Include a doctest.
2. `daft/functions/__init__.py` — `from .map import to_map` and add `"to_map"` to `__all__`, **in alphabetical position** (the nit flagged in #6887).
3. `src/daft-functions/src/to_map.rs` *(new)* — `ToMapFunction` impl of `ScalarUDF`: validate even input count, broadcast length-1 inputs, check key/value type consistency, transpose by-pair → by-row, build `StructArray` → `ListArray` (offsets) → `MapArray`. Implement `get_return_field` returning `Map[K, V]`.
4. `src/daft-functions/src/lib.rs` — add `pub mod to_map;`, `use to_map::ToMapFunction;`, and `parent.add_fn(ToMapFunction);`.
5. `tests/dataframe/test_to_map.py` *(new)* — basic, single-pair, nulls, literals/broadcast, empty-input error, bad-tuple error, mismatched key/value type errors, and a round-trip with `map_get`.

**Implement.** *(Phase III — code on this branch:)* https://github.com/ruthvika-raj/Daft/tree/feat-to-map-issue-6885

**Review.** Self-review against `CONTRIBUTING.md` and `AGENTS.md`: PR title in **Conventional Commits** (`feat: add to_map constructor function`), PR body per `.github/pull_request_template.md`, run `pre-commit`/`rustfmt`/`clippy`, keep imports alphabetical. Check in with the earlier interested commenter (@prasadf18) was already posted on the issue.

**Evaluate (how I'll verify).**
- Rebuild Rust: `make build`.
- `make test EXTRA_ARGS="-v tests/dataframe/test_to_map.py"` with `DAFT_RUNNER=native` — all new tests pass.
- `make doctests` — the `to_map` docstring example renders the expected `Map[String, Int64]` table.
- Re-run the Reproduction steps above — the `ImportError` is gone and `to_map(...)` produces a Map column.
- Run a broader slice (e.g. `tests/dataframe/`) to confirm no regressions.


---

## Testing Strategy

### Unit Tests

- [ ] Test case 1: [Description]
- [ ] Test case 2: [Description]
- [ ] Test case 3: [Description]

### Integration Tests

- [ ] Integration scenario 1
- [ ] Integration scenario 2

### Manual Testing

[What you tested manually and results]

---

## Implementation Notes

### Week [X] Progress

[What you built this week, challenges faced, decisions made]

### Week [Y] Progress

[Continue documenting as you work]

### Code Changes

- **Files modified:** [List]
- **Key commits:** [Links to important commits]
- **Approach decisions:** [Why you chose certain approaches]

---

## Pull Request

**PR Link:** [GitHub PR URL when submitted]

**PR Description:** [Draft or final PR description - much of the content above can be adapted]

**Maintainer Feedback:**
- [Date]: [Summary of feedback received]
- [Date]: [How you addressed it]

**Status:** [Awaiting review / Iterating / Approved / Merged]

---

## Learnings & Reflections

### Technical Skills Gained

[What you learned technically]

### Challenges Overcome

[What was hard and how you solved it]

### What I'd Do Differently Next Time

[Reflection on your process]

---

## Resources Used

- [Link to helpful documentation]
- [Tutorial or Stack Overflow post that helped]
- [GitHub issues or discussions that helped]
