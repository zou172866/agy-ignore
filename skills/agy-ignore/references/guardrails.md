# agy-ignore Guardrails & Anti-Patterns

Ignore files are **soft context filters**, never a security boundary.

## 1. Three-Layer Boundary

| Layer | Mechanism | Security? | Scope & Goal |
|---|---|---|---|
| **L1: Hard Wall** | Antigravity 2.0 Project Settings (overrides global) or `permissions.deny` + Strict Mode; DSH: sandbox/presets + `agy-dart` guard | **Yes** | Blocks `.env*`, keys, `secrets/`, dumps, CLI creds, profiles, local `config.json` |
| **L2: Repo Baseline** | `.gitignore` (root + nested) | Commit guard | Blocks staging secrets, profiles, deps, weights, exports |
| **L3: Context Filter** | `.antigravityignore` / `.dshignore` (opt-in sync: `.geminiignore`, `.aiexclude`, `.cursorignore`, `.claudeignore`) | **No** | Cuts caches, lockfiles, weights, archives, state, corpora |

## 2. Caveats

- **L1 & Project Settings:** Never auto-edit `~/.gemini/config/config.json`. In **Antigravity 2.0**, per-project Settings (left sidebar) override global config without editing JSON: set `Non-Workspace File Access: deny`, `Project Permission Grants` (deny `.env*` / `*.key` / `secrets/`), `Sandbox Mode`, and `Auto-Execution Policy`. Shell/direct reads bypass L3—pair L1 + **Strict Mode**; keep `.env.example` readable.
- **DSH:** `glob`/`grep` use `--no-ignore --hidden`; `.dshignore` serves `dsh-plugin-ignore`/`agy-dart`, never replaces `.gitignore`/L1.
- **Nested repos:** Root `.gitignore` skips nested `sub-repo/.git`; patch separately.
- **Nested worktrees:** Subdir `.git` → `.../worktrees/...` (never root) goes to `# ` toggles; run `git worktree list` & merge before ignoring or `git worktree remove`.
- **Tracked files:** `.gitignore` won't untrack—confirm `git rm --cached`; rotate pushed secrets.
- **Leaks vs hardening:** Unignored/tracked → **fix now**; missing secret rules (0 leaks) → **quick win**.
- **False positives:** Public CA `.pem` (no `PRIVATE KEY`), zero-secret ML `config.json`, empty/placeholder `auth.json`/`.npmrc`, and AI rule dirs (`.claude/rules/`, `.agents/`, `.gemini/rules/`) skip `permissions.deny`.
- **Cross-tool sync:** Opt in to Cursor / Claude Code via `sync_ignores.mjs --targets .geminiignore,.aiexclude,.cursorignore,.claudeignore --backup` (default `--sync` stays `.geminiignore,.aiexclude`).
- **`.geminiignore` & `.aiexclude`:** In Gemini CLI, `.geminiignore` stacks on top of `.gitignore` (adds exclusions without overriding `.gitignore`); some `.aiexclude` parsers restrict `!pattern` (`!.env.example`)—check synced files.

## 3. Anti-Patterns (Never Emit)

| Anti-Pattern | Failure Mode | Safe Alternative |
|---|---|---|
| `*.png`, `*.svg`, `*.jpg` | Hides diagrams, icons | Scope bulky dirs (`assets/raw-photos/`) |
| `*.json` | Hides `package.json` | Scope private files (`app/config.json`) |
| `*.md` | Hides `README.md` | Scope raw/chunk dirs (`txt/01-raw/`) |
| Global `bin/` or `env/` | Hides CLI/code dirs | Scope per project (`dotnet-app/bin/`) |
| Mixed dir (`data/`, `models/`) | Hides scripts (`data/*.ps1`) or ORM | Require `codeFiles === 0`; ignore runtime subpaths |
| `.env.*` w/o `!.env.example` | Hides env templates | Pair `!.env.example`/`.sample`/`.template` |
| Ignoring outputs | Blinds deliverables (`04-cleaned/`) | Use `# ` toggles |

## 4. Delivery

Lead with reassurance (active, 0 deleted, reversible) + `--verify` savings; rank steps (**Fix now / Quick win / Optional**); contrast L3 vs L1 in one line (signpost vs lock); omit sync unless asked/present; end with one reply choice.
