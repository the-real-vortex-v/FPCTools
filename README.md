# fpctools

A fast **structural auditor, navigator, and safe editor for FreePascal / Object Pascal**.

`fpctools` parses `.pas`, `.inc`, `.pp`, `.lpr`, and `.dpr`, recursively follows `{$I}` / `{$INCLUDE}`, resolves units when asked, exposes a navigable block + statement tree, emits bitmask diagnostics / JSON / SARIF, and performs semantic edits with preview, verification, origin-aware write-back, and replayable journaling.

Current identity: **fpctools 2.9.6 (parser 2)**, JSON schema `1`.

`fpctools` is a **structural front-end, not a compiler**. Always finish with `fpc` / `lazbuild` and your tests.

---

## Why use it

Editing Pascal safely is hard because:

- line numbers shift after every write;
- one physical line can contain several statements;
- `{$IFDEF}` can make both branches syntactically present;
- edits inside `{$I}` includes or resolved units belong to a different file than the one opened;
- raw grep/line targets can produce clean-looking but wrong edits.

`fpctools` addresses this by making **GSLine semantic paths** the primary target:

```text
GSTest.p.3
GSTest.p.if.1
uc3archive.addfiles.for.2
```

You locate a handle semantically, preview, apply with verification, and gate the result. `fpctools` preserves sibling statements, writes back to the owning file, and records undo history.

If you use an AI agent on Pascal, the rule is:

> **Never derive edit targets from `grep`, `Select-String`, `findstr`, or raw line counting. Resolve a semantic GSLine/block target first.**

---

## Build

```sh
fpc -O2 -Mobjfpc -Sh fpctools.pas
```

Produces `fpctools.exe` on Windows, `fpctools` on Unix. No external dependencies beyond FPC RTL.

---

## Validation gate

For `fpctools` itself, or a strict project check:

```cmd
fpc -O2 -Mobjfpc -Sh fpctools.pas
fpctools -check --strict --clear-cache --no-cache fpctools.pas
test\run_regression.cmd
```

Expected:

```text
ExitMask: 0
RESULT: PASS
```

For any project file:

```sh
fpctools -check --strict --clear-cache --no-cache main.pas
fpc -Mobjfpc -Sh main.pas
```

---

## CLI conventions

```text
fpctools [command] [--flags] <source_file.pas>
```

- **Commands** are `-name` or `--name`: `-check`, `-gsline`, `--check`.
- **Flags** are `--flag`: `--strict`, `--diff`, `--verify`, `--json`, `--no-cache`.
- `/check`, `/report:all`, etc. are **not** accepted.
- Include paths: `-Fi<dir>`.
- Unit paths: `-Fu<dir>`, `--units`, `--lazarus <project>`.
- Cache: `.fpaudit.cache`; `--no-cache`, `--clear-cache`. Cache magic is `FPAUDIT_CACHE_V25`.
- Full help: `fpctools -h`.
- Version: `fpctools -version`. Schema: `fpctools -schema-version`.

---

## Core concepts

### GSLine semantic paths

GSLine gives every full statement a stable, source-ordered handle:

```text
Path                                     GS#   Line          Container                 Statement
GSTest.p.3                               GS5    L 7.1          P -> procedure P         L := 1; H := 2; G := L + H;
GSTest.p.if.1                            GS9    L 10.1         P -> if G>0              L := L - 1;
```

Paths are built from unit/program name + block hierarchy. `GSTest.begin.1` is program main. Overloads use `foo[1]`, `foo[2]`. Nested control-flow bodies are included. Statements under inactive `{$IFDEF}` branches are shown, marked `inactive`, never filtered out.

```sh
fpctools -gsline main.pas                         # whole map
fpctools -gsline 5-11 main.pas                    # GS range
fpctools -gsline 1-10,20,30-25 main.pas           # comma ranges
fpctools -gsline GSTest.p.if.1 main.pas
fpctools -gsline GSTest.p.3 --full main.pas       # exact statement text
fpctools -decode-gsline GSTest.p.3 main.pas
```

### Compiler line -> semantic handle

```sh
fpctools -gline-to-gsline 12 main.pas             # alias: -gline2gs
```

Use the returned GSLine for editing. `-glines`, `-gline`, `-edit-gline`, `-delete-gline` are raw-line escape hatches only, not preferred targets.

### Block tree

```sh
fpctools -block-tree --no-vars --max-depth 2 main.pas
```

Nodes have `[#id]`, type tag, span, owner, and GS hints.

Container tags: `HEAD`, `DECL`, `TDEF`, `ROUT`, `BODY`, `INIT`, `COND`, `LOOP`, `CASE`, `EXCP`, `WITH`, `ASM_`, `FWRD`, `GAP_`.

```sh
fpctools -find P --give-block 1 main.pas
fpctools -find "#12" --give-block 1 main.pas
fpctools -get-block P main.pas
fpctools -get-block all main.pas
fpctools -get-block all --units main.pas > single.pas
fpctools -lines main.pas:10-40
```

`-get-block all` can reconstruct source; with `--units`, emit a monolithic compilable program.

---

## Quick start

### 1. Check

```sh
fpctools -check --strict --clear-cache --no-cache main.pas
```

### 2. Explore

```sh
fpctools -block-tree --no-vars --max-depth 2 main.pas
fpctools -find P --give-block 1 main.pas
fpctools -gsline main.pas
fpctools -search "Total := Total" main.pas
fpctools -callers Foo main.pas
fpctools -orphans main.pas
```

### 3. Edit safely

```sh
# preview first
fpctools -stmt-replace GSTest.p.3 'L := 99;' --diff --no-cache main.pas

# apply with structural verification
fpctools -stmt-replace GSTest.p.3 'L := 99;' --verify --no-cache main.pas

# also rollback on verify success/failure handling; no write on verify failure
fpctools -stmt-replace GSTest.p.3 'L := 99;' --verify -rollback --no-cache main.pas
```

`--verify` compares post-edit structural result against pre-edit baseline. It **rejects worse results and does not write**; it does not prove semantic correctness. Always compile and test.

### 4. Verify result

```sh
fpctools -check --strict --clear-cache --no-cache main.pas
fpc -Mobjfpc -Sh main.pas
```

---

## Editing

### Choose target by scope

| Want | Command |
|---|---|
| List statements | `-stmts`, `-gsline` |
| Find handle | `-find`, `-block-tree`, `-edit-plan`, `-gsline` |
| Replace whole statement | `-stmt-replace` / `-replace-statement <GS> <text>` |
| Delete statement | `-stmt-delete` / `-replace-statement <GS> ""` |
| Insert statement before/after | `-stmt-insert-before`, `-stmt-insert-after` |
| Change part of a line | `-replace-fragment <container> <fragment> <text>` |
| Replace whole line/container | `-edit-block <target> --match <fragment> --with <text>` |
| Replace whole block | `-replace-block <#id|symbol> <text>` |
| Replace raw range | `-replace-range <start-end> <text>` (escape hatch) |
| Delete block | `-delete <target>` |
| Convert compiler line | `-gline-to-gsline <n>` |

### Statement edits

```sh
fpctools -stmt-replace GSTest.p.3 'L := 99;' --diff main.pas
fpctools -stmt-replace GSTest.p.3 'L := 99;' --verify main.pas
fpctools -stmt-delete GSTest.p.3 main.pas
fpctools -stmt-insert-before GSTest.p.3 'WriteLn(''x'');' main.pas
fpctools -stmt-insert-after GSTest.p.3 'WriteLn(''y'');' main.pas
```

Aliases: `-replace-statement`, `-stmt-replace`, `-stmt-delete`, `-stmt-insert-before`, `-stmt-insert-after`.

Empty replacement on `-replace-statement <GS> ""` deletes the statement; no dangling `;` is left.

### Fragment edits

```sh
fpctools -replace-fragment GSTest.var.1 Beta Gamma --verify main.pas
```

Fragments are **Pascal token sequences**, not substrings. Case-insensitive identifiers. Pascal syntax applies: `=`, not `==`; `<>`, not `!=`; `^.` pointer access; `end.` vs `end;`.

On failure, `-replace-fragment` reports:

- `0 matches` vs `N matches`;
- normalized `pattern tokens=[...]`;
- `nearest=...` suggestion;
- token-based hint.

Multi-line fragments should use `-replace-statement`, not `-replace-fragment`.

### Block edits

```sh
fpctools -replace-block P 'procedure P; begin end;' main.pas
fpctools -replace-block P --file newbody.pas main.pas
fpctools -replace-block P --implementation ...
fpctools -replace-block P --interface ...
fpctools -edit-block P --match 'L := G' --with 'L := G + 1;' --verify main.pas
fpctools -edit-global --match Fragment --with Replacement --verify main.pas
fpctools -delete-global --match Fragment --verify main.pas
```

A symbol matching both interface and implementation requires `--interface` / `--implementation` or `#id`. Re-query `#id` after every edit.

### Inserts

```sh
fpctools -insert-before <target> <text> main.pas
fpctools -insert-after <target> <text> main.pas
fpctools -insert <target> <text> main.pas              # before target
fpctools -insert-file-before <target> <path> main.pas
fpctools -insert-file-after <target> <path> main.pas
fpctools -insert-file <target> <path> main.pas         # before target
```

Use `-insert*` for inline text; `-insert-file*` for file paths. Multi-line text should use `--file` where supported or a file-based insert. `\n` escaping depends on command; use `--literal` to preserve backslashes. Re-read after writing.

### Rename

```sh
fpctools -rename OldName NewName [--in <scope>] main.pas
fpctools -rename OldName NewName --diff main.pas
```

Token-aware, case-insensitive Pascal rename. Skips language/RTL built-ins (`Length`, `SetLength`, `SizeOf`, `Ord`, `Inc`, `Dec`, `Move`, `FillChar`, `UInt32`, etc.) and unit/program/library/package names. `-rename` is not a generic text replace.

### Uses clause

```sh
fpctools -uses-add SysUtils main.pas
fpctools -uses-remove Classes main.pas
```

Token-wise, preserves formatting, refuses duplicate/missing unit, supports `--diff`.

### Batch

```sh
fpctools -batch plan.txt main.pas
```

One edit per line. Dry-run validates all first; on any failure or worse result, restores snapshot. Provide edits bottom-up. `+` / `+:` continues multi-line replacement.

### Structural verification

```sh
fpctools -verify-scope GSTest.p main.pas
fpctools -verify-scope GSTest.p --with 'L := 5;' main.pas
fpctools -verify-scope GSTest.p --with-file candidate.txt main.pas
fpctools -check-forward main.pas
fpctools -fix-forward main.pas
fpctools -fix-all main.pas
fpctools -fix-indent main.pas
```

`-verify-scope` is structural only. `-check-forward` reports call-before-definition without forward, not every un-forwarded routine.

### Compile mapping

```sh
fpctools -compile main.pas
```

Runs real `fpc` / `lazbuild` and maps diagnostics to GS handles. `--compiler` can override.

---

## Includes and units

```sh
fpctools -check -Fiinc --no-cache main.pas
fpctools -check --units -Fu./src --no-cache main.pas
fpctools -get-block all --units main.pas > single.pas
fpctools -check-project project.lpi main.lpr
fpctools -check-project units.txt
```

Conditional directives (`{$DEFINE}`, `{$UNDEF}`, `{$IFDEF}`, `{$IFNDEF}`, `{$IF}`, `{$ELSE}`, `{$ENDIF}`, `{$IFOPT}`, etc.) affect **activity marking**, not navigation filtering. Both branches remain addressable. Unknown conservative cases may occur.

Origin-aware writes go to the owning file, including `{$I}` includes and resolved units. `-check-project` checks every unit and reports aggregate `ExitMask`.

---

## Machine-readable output

```sh
fpctools --json --no-cache -check main.pas
fpctools --format:json --no-cache -check main.pas
fpctools --format:sarif --no-cache -check main.pas
fpctools --json --no-cache -gsline 1-20 main.pas
fpctools --report=diag,routines --json main.pas
```

`-gsline --json` emits schema, tool/parser version, selector, count, `statements`, `path`, `gs`, `file`, `global_line`, `line_ordinal`, spans, `block_id`, `block_label`, `context`, `text`, `inactive`.

Section filtering uses `--report=...` and `--no-*` toggles. Redirect output to a file rather than piping through `Select-Object -First/Last`, which can hide `[UNDO][HINT]`, `[TARGET]`, `[WARNING]`, `[ERROR]`.

---

## Replayable edit journal

Edits are **journaled by default** (`CfgJournalEnabled := True`). Disable with `--no-undo` or `[journal] enabled=false`. `--undo` explicitly enables. `--diff` / `--dry-run` never write or journal.

```sh
fpctools -stmt-replace uc3archive.addfiles.for.2 'Total := Total + I + 1;' \
  --undo --note 'fix accumulation' --verify --no-cache main.pas
```

Output tags:

- `Written: <file>`
- `[TARGET] ...`
- `[UNDO][HINT] fpctools -restore <n> <file>`
- `[VERIFY] ...`
- `[ERROR]`, `[WARNING]`, `[ADVICE]`

Journal `.fpaudit.journal` stores session id, command, note, path, before/after, digests, target. V3 uses base copy + line-reference deltas; caps apply. `.fpaudit.cache` is separate.

```sh
fpctools -journal list
fpctools -journal show 3
fpctools -journal export 3
fpctools -journal tree
fpctools -journal block <target>
fpctools -journal trim 20 main.pas
fpctools -journal clear main.pas

fpctools -restore 3 main.pas        # restore whole file from entry
fpctools -undo-entry 3 main.pas     # undo one hunk, preserve later disjoint edits
fpctools -rewind 3 main.pas         # reverse 3..last
fpctools -replay 3 main.pas         # re-apply 3..last
```

`-restore` = whole file. `-undo-entry` = selective + compensating entry. Rewind/replay check current digest; use `--force` if external changes occurred. `-rollback` with `--verify` prints exact `Undo: fpctools -restore <n> <file>`. On verify failure no `Written`, no journal entry.

`-replace-fragment` does not require `--undo` to be recoverable now that journaling is default, but prefer `--diff`, `--verify`, semantic targets, and raw-read after write. `Written:` is not proof.

---

## Cache

`.fpaudit.cache` stores parsed source/tree/diags. Use `--no-cache` for clean validation; `--clear-cache` removes cache next to target. Successful edits invalidate cache; journal ops clear cache. `CACHE_MAGIC` is `FPAUDIT_CACHE_V25`.

---

## AI-agent workflow

1. `skill("fpctools")` if available; load before editing Pascal.
2. `fpctools -check --no-cache <file>` baseline.
3. `fpctools -block-tree`, `-find`, `-gsline`, `-edit-plan`.
4. Resolve exact GSLine; never grep for edit targets; re-query after every edit.
5. `--diff` preview.
6. `--verify` apply; `-rollback` for exact undo on success.
7. Raw read / diff after write; confirm `[TARGET]`.
8. `fpctools -check --strict --clear-cache --no-cache` + `fpc`.
9. `test\run_regression.cmd`.
10. `-journal list`, `-undo-entry`, `-restore`, `-rewind`.

### Rules for Pascal agents

```markdown
- ALWAYS use fpctools for Pascal edits; never patch `.pas/.inc/.pp/.lpr/.dpr` with raw text tools.
- Work on fpctools_work.pas for self-edits; promote only after gates.
- Lead with GSLine semantic paths; never propose line-number edits.
- Convert compiler lines with -gline-to-gsline.
- Never use grep/findstr/Select-String to derive Pascal edit targets.
- Prefer #id / GS path over raw ranges; re-query #id after edits.
- --diff then --verify; re-run check + fpc + regression.
```

---

## Self-hosting

When editing `fpctools` itself:

1. Work on `fpctools_work.pas`.
2. Use a **known-good canonical binary** to apply edits.
3. Inspect semantically with `fpctools`.
4. Preview + verify each edit.
5. `fpc -O2 -Mobjfpc -Sh fpctools_work.pas`.
6. `fpctools -check --strict --clear-cache --no-cache fpctools_work.pas` → ExitMask 0.
7. `test\run_regression.cmd` → `RESULT: PASS`.
8. Promote byte-identical `fpctools_work.pas` → `fpctools.pas`.
9. Rebuild `fpctools.exe`; re-run gates.
10. Never delete `FPCAudit_v20.pas`.

See `REFACTOR_PLAN.md`, `UNIT_EXTRACTION_PROCEDURE.md`, `BLOCK_AUDIT_REPORT.md`, and `fpcaudit_agent_skill.md`.

---

## Configuration

Internal defaults; never writes config. Load order: global `fpctools.ini`, local `.fpctools.ini`, `-config <path>`; local wins, CLI wins. `/` prefix is not accepted.

```ini
[journal]
enabled=true
max_entries=100
max_size_mb=100
file=.fpaudit.journal

[verify]
baseline_compare=true

[diagnostics]
strict_by_default=false

[targets]
allow_gline=true
allow_gs_number=true
```

Set `allow_gline=false` / `allow_gs_number=false` to require semantic paths. `--raw-line`, `--use-gs-number`, `--force`, `--no-undo` overrides where allowed. `--no-undo` disables journal. `--note` adds journal note.

---

## Exit codes

| Bit | Meaning |
|---:|---|
| 0 | Clean |
| 1 | Syntax / lex / CLI |
| 2 | Structural |
| 4 | Unimplemented declaration |
| 8 | Include error |
| 16 | Warning / heuristic |

Composite ORed. Example `22 = 16 + 4 + 2`.

---

## Known limitations

- **Structural, not semantic.** Undeclared names, wrong arg counts, type errors, unsigned-range issues, Pascal case-insensitivity, `UInt32`, `=` vs `==`, `^.`, `end.`, etc. still require `fpc`.
- Conditional branches are both analyzed; `{$IFOPT}` conservative; unknown `{$IF}` tokens conservative.
- Statement collector is heuristic but handles nested control flow, single-statement branches, `try/case`, generics, attributes, calling conventions.
- Strict unresolved-call checks are closed-world/heuristic.
- Raw-line editing is an escape hatch; semantic targets preferred.
- `Written:` not proof; raw read + `fpc` + regression.
- `-journal list` per-file filtering is not guaranteed; use journal path in `[journal] file`.
- `--verify` structural; real compile mapping via `-compile`, not implicit in `--verify`.
- `-rename` case-insensitive Pascal; built-ins + unit names skipped; no `--case-sensitive` CLI.
