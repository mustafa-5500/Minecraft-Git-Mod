## Overview
The gitmatica addon mod already provides a lot of the functionality we want, we will improve upon it by adding our git mod chat commands and git friendly text based storage.

---

## What the in‑chat CLI option means

| Concern          | External CLI (previous)              | **In‑chat CLI (revised)**                                                       |
| ---------------- | ------------------------------------ | ------------------------------------------------------------------------------- |
| Process boundary | Separate tool ↔ mod via files/socket | **None**—everything runs in the client                                          |
| Command surface  | Shell + `/git`                       | **Chat commands with CLI ergonomics** (flags, subcommands, quoting, completion) |
| Maintenance      | Two products                         | **One product**                                                                 |
| Limit            | Full shell power                     | Chat line length, no pipes/stdin, no multiline                                  |

The design goal becomes: make `/mgit` (or `/gitmatica`) feel like `git` **inside chat**—subcommands, flags, quoted messages, tab completion, per‑subcommand help, paginated output, clickable suggestions.

---

## In‑chat CLI design

### Command grammar (git‑like)

```
/mgit <subcommand> [args] [flags]

Subcommands:
  status, add, commit, branch, checkout, switch, merge,
  diff, log, restore, remote, push, pull, export, import,
  selection, help

Examples:
  /mgit commit -m "add redstone clock"
  /mgit commit --amend -m "fix typo"
  /mgit branch -a
  /mgit checkout feature/clock --force
  /mgit log --limit 10 --oneline
  /mgit diff --stat
  /mgit export csv --chunk-radius 1
  /mgit help commit
```

### Parser architecture (recommended: hybrid)

Brigadier alone is awkward for `git`‑style flags because literal flag nodes are **order‑sensitive** and explode the node tree. Use a **hybrid**:

1. **Brigadier for the root and subcommand dispatch** — gives you `/mgit <subcommand>` literals, permission checks, and top‑level tab completion for free.
2. **A custom `CliArgs` parser for the remainder** — accept the tail as `StringArgumentType.greedyString()`, then parse it with a small tokenizer that handles:
   - quoted strings (`-m "message with spaces"`)
   - short flags (`-a`, `-m`, `-v`)
   - long flags (`--amend`, `--force`, `--limit=10`)
   - positional args (branch name, remote name, path)
   - `--` terminator
3. **Register a `SuggestionsProvider`** on the greedy argument that inspects the cursor position and suggests:
   - subcommand flags (`--amend`, `--force`, …)
   - branch names (from JGit’s ref database)
   - remote names
   - known file paths / chunk dirs

This gives you git‑like ergonomics without hand‑building a Brigadier node per flag.

### Output & UX inside chat

- **Formatted `Component` output** with `ClickEvent`:
  - `run_command` for suggested fixes (“did you mean `/mgit commit -m ...`?”)
  - `suggest_command` for partial completions
  - `copy_to_clipboard` for commit hashes, branch names, file paths
- **Pagination**: `--limit N`, `--page N` for `log`, `diff`, `status`; show `[next]` / `[prev]` clickable buttons.
- **Long diffs**: don’t dump to chat—write to `.minecraft/config/mgit/last-diff.txt` and print a clickable path + a summary (`--stat`).
- **Quiet/verbose**: `--quiet`, `-v`, `--oneline` for `log`.
- **Dry run**: `--dry-run` for `merge`, `checkout`, `restore`.
- **Commit message UX**: `-m "…"` works in chat; if `-m` is omitted, optionally open a **Litematica‑style GUI text field** (better than trying multiline in chat).
- **Command history**: Minecraft’s chat already supports ↑/↓ history for commands—free.
- **Help**: `/mgit help` and `/mgit help <subcommand>` print usage with clickable examples.

### Registration & permissions

- Register via Fabric’s **client command** callback (`ClientCommandRegistrationCallback`) so `/mgit` works in singleplayer and on servers (client‑side command, doesn’t require server permission).
- Mirror Litematica’s command feedback style (it already uses Brigadier + chat components) for visual consistency.
- Namespace choice: `/mgit` is short; `/gitmatica` is explicit. Avoid `/git` to prevent conflicts with other mods.

---

## Revised phased plan (Litematica add‑on + in‑chat CLI)

### Phase 0 — Add‑on skeleton (unchanged)
- [ ] Fork Minecraft‑Git‑Mod into a Litematica add‑on project.
- [ ] Adopt Gitmatica’s build stack: Fabric Loom, Java 25, MC 26.2, Litematica + MaLiLib as `modImplementation`.
- [ ] Add Mixin config if hooking Litematica selection/lifecycle.
- [ ] Pin Litematica 0.28.8 / MaLiLib 0.29.6 (Gitmatica’s targets).

### Phase 1 — In‑chat CLI layer (revised)
- [ ] **Enumerate** every Gitmatica and MC Git command; map to the unified `/mgit` namespace.
- [ ] **Choose parser**: Brigadier root + `greedyString` tail + custom `CliArgs` parser (recommended).
- [ ] **Implement `CliArgs`**: tokenizer, quoted strings, short/long flags, `--` terminator, positional args.
- [ ] **Define the flag vocabulary** per subcommand (e.g., `commit`: `-m`, `--amend`, `-a`; `checkout`: `--force`, `-b`; `log`: `--limit`, `--oneline`, `--page`).
- [ ] **Register `SuggestionsProvider`** for flags and branch/remote names.
- [ ] **Implement output helpers**: paginated `Component` lists, clickable buttons, `copy_to_clipboard` for hashes/paths.
- [ ] **Implement `help`** for root and every subcommand, with clickable examples.
- [ ] **Optional**: commit‑message GUI when `-m` is omitted.
- [ ] **No external CLI** — remove the file‑based working‑tree contract from the previous plan.

### Phase 2 — Chunk‑layered CSV storage (unchanged)
- [ ] Region → chunk slicer (`cx, cz` mapping).
- [ ] Decode Litematic `BlockStatePalette` + `BlockStates` → per‑position states.
- [ ] Define CSV schema: `x,y,z,block_state,block_entity_ref`.
- [ ] Emit `chunk_<cx>_<cz>/y_<y>.csv`; skip empty layers.
- [ ] Block entities: sidecar `block_entities/<cx>_<cz>/<x>_<y>_<z>.nbt` (or JSON).
- [ ] Round‑trip validator: Litematic → CSV → Litematic.

### Phase 3 — Git pipeline on CSV tree (unchanged)
- [ ] Stage CSV tree into JGit working directory.
- [ ] Text‑level diff from CSV changes (`--stat`, `--oneline`, full diff to file).
- [ ] Store `meta.json` with selection origin, region bounds, Litematica version.
- [ ] Preserve commit metadata compatibility with Gitmatica repos; provide converter if needed.

### Phase 4 — Litematica integration & UX
- [ ] Hook selection events to resolve the active region.
- [ ] `selection` subcommand: print bounds, chunk coverage, CSV layer count.
- [ ] In‑chat feedback reuse Litematica’s component patterns.
- [ ] Optional: a small “diff viewer” GUI using Litematica’s GUI framework for large diffs.

### Phase 5 — Testing & release
- [ ] Unit tests: `CliArgs` parser (quoting, flags, `--`), suggestions provider.
- [ ] Unit tests: chunk slicer, CSV round‑trip, block‑entity sidecars.
- [ ] Integration: selection → `export csv` → `commit` → modify → `diff` → `checkout` → reconstruct.
- [ ] Manual smoke test on clean Litematica + MaLiLib client, no MC‑Git standalone.
- [ ] Update README: dependency profile, `/mgit` command reference, CSV layout.

---

## ✅ Actionable checklist (focused)

### Build & scaffolding
- [ ] Create `litematica-addon` branch/repo.
- [ ] Add `modImplementation` for Litematica + MaLiLib.
- [ ] Set Java 25, Loom for MC 26.2.
- [ ] Add Mixin config if needed.

### In‑chat CLI
- [ ] Map all existing commands → `/mgit` subcommands.
- [ ] Implement `CliArgs` tokenizer + flag parser.
- [ ] Define per‑subcommand flag schemas and usage strings.
- [ ] Register `ClientCommandRegistrationCallback` for `/mgit`.
- [ ] Implement `SuggestionsProvider` (flags, branches, remotes).
- [ ] Implement paginated output (`--limit`, `--page`, `[next]/[prev]` buttons).
- [ ] Implement clickable output (`run_command`, `suggest_command`, `copy_to_clipboard`).
- [ ] Implement `/mgit help` and `/mgit help <sub>`.
- [ ] Optional: commit‑message GUI when `-m` absent.
- [ ] Ensure `/mgit` does not collide with Litematica’s `/litematica` tree.

### CSV pipeline
- [ ] Chunk slicer.
- [ ] Palette/`BlockStates` decoder.
- [ ] `ChunkCsvWriter` + `ChunkCsvReader`.
- [ ] Block‑entity sidecar format + writer/reader.
- [ ] Round‑trip test with block entities.

### Git integration
- [ ] Stage CSV tree instead of binary `.litematic`.
- [ ] `diff` from CSV; long diffs to `last-diff.txt`.
- [ ] `meta.json` with selection origin/bounds.
- [ ] Converter for existing Gitmatica repos (optional).

### Testing & docs
- [ ] Parser unit tests (quoting, flags, edge cases).
- [ ] Suggestions tests.
- [ ] CSV round‑trip tests.
- [ ] End‑to‑end manual test.
- [ ] README command reference + CSV layout doc.

---

## 🚧 Risks specific to the in‑chat CLI

| Risk | Mitigation |
|---|---|
| **Brigadier flag ergonomics are poor** | Use Brigadier only for root/subcommand dispatch; parse flags with a custom `CliArgs` on a `greedyString`. |
| **Chat line length truncates long messages** | Use `-m "…"` with quotes; for long messages, open a GUI text field or support `-F <path>` to read from a file. |
| **Tab completion of flags inside a greedy string is manual** | `SuggestionsProvider` can inspect the last token and suggest flags/branches; keep a registry of flags per subcommand. |
| **Too many flags → discoverability** | `/mgit help <sub>` + clickable examples + `suggest_command` on errors. |
| **Diffs too large for chat** | Write to file, print summary + clickable path; optional GUI viewer. |
| **Command collisions** | Use `/mgit` namespace; avoid `/git`; document aliases. |
| **No pipes/stdin** | Provide `--grep`, `--limit`, `--stat`, `--oneline` to emulate common shell filters. |

---

## 🎯 Verdict

With “CLI” meaning **in‑chat CLI**, the plan becomes cleaner: you drop the external‑tool burden and concentrate on **a git‑like parser, a suggestion provider, and rich chat output** on top of the Litematica‑add‑on architecture. The two improvements you want—**more chat commands with CLI ergonomics** and **per‑chunk layered CSVs for Git‑friendly diffs**—are both well‑scoped. The main engineering risk shifts from IPC to **flag parsing and completion**, which is contained and testable. This is arguably the most coherent of the options discussed so far.