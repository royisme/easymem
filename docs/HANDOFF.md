# ai-memory — Session Handoff

> Single source of truth for cross-session **project** context. Read at session
> start; update before ending. Machine-specific deployment/ops state does NOT
> belong here — keep that in local notes.

**Last updated**: 2026-06-03 (session 1 — install-hooks clobber fix)
**Current phase**: v0.9.0 released (`115803c`); maintenance / bug-fix.

---

## What's been done

### 2026-06-03 — fix install-hooks clobbering existing agent hooks
- **Bug**: `install-hooks --apply` used `hooks.insert(event, our_array)`, which
  *replaced* the user's entire `hooks.<event>` array for every event ai-memory
  uses (PreToolUse, SessionStart, Stop, UserPromptSubmit, …), silently wiping
  unrelated hooks the user had wired to other tools. Only non-overlapping events
  survived — contradicting the "preserve every other hook" contract that
  `install-mcp` already honoured.
- **Fix**: added `merge_hook_events()` (append + drop-prior-ai-memory-entry for
  idempotency) and `is_ai_memory_hook_entry()` (nested Claude/Codex/Gemini +
  flat Cursor shapes, keyed on the inlined `AI_MEMORY_HOOK_URL` marker); routed
  the Claude/Codex/Cursor/Gemini apply paths through it; non-array event values
  are now refused rather than overwritten. `merge_antigravity_hooks` was already
  safe (namespaced under its own `ai-memory` group) and is unchanged.
- 4 regression tests added; `install_hooks` module suite green.
- Branch `fix/install-hooks-merge-not-clobber`, commit `c824624`,
  **PR #1**: https://github.com/royisme/easymem/pull/1 (open, not merged).

## Current state
- Work sits on branch **`fix/install-hooks-merge-not-clobber`**; `main` is still
  at **v0.9.0** (`115803c`). PR #1 is open against `main`, **not yet merged**.
- Validation done so far is **scoped to the cli crate only**:
  `cargo fmt --all`, `cargo clippy -p ai-memory-cli --all-targets -D warnings`,
  `cargo test -p ai-memory-cli` (install_hooks: 36 passed). The full-workspace
  `clippy --workspace` / `test --workspace` gate (CLAUDE.md workflow rule 3) has
  **not** been run yet for this change.
- Working tree carries one unrelated, pre-existing uncommitted change: `M .gitignore`
  (not part of this session's work; left unstaged).

## Open questions / decisions needed
- **PR #1 review + merge** — pending.
- **Audit for other clobber sites**: confirm no remaining `*.insert(event, …)`
  whole-array replacements elsewhere. (Checked: antigravity namespaces its own
  group → safe; OpenCode/OMP write whole generated TS files by design → out of
  scope.) Worth a quick grep before considering the pattern fully closed.

## Next concrete steps
1. Run the **full** gate before merge: `cargo fmt --all -- --check`,
   `cargo clippy --workspace --all-targets -- -D warnings`,
   `cargo test --workspace`.
2. Review + merge PR #1 into `main`; delete the branch after merge.
3. Decide whether the fix warrants a patch release (v0.9.1) or rides the next tag.

## Notes / scratchpad
- This session also stood up a local deployment (launchd server, Claude+Codex
  hooks/MCP, local Ollama LLM + embeddings) and exercised the Obsidian CLI
  against the wiki — all **machine-specific ops**, deliberately kept OUT of this
  file. That state lives in the maintainer's local notes, not the repo.
