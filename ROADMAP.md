# 🚀 ROADMAP: gsux (Git Stash Utility Extended)

## 🧾 Project Identity

- **Name:** gsux  
- **Meaning:** Git Stash Utility Extended  
- **Type:** CLI Tool (Entiqon Ecosystem)  
- **Language:** Go  
- **Goal:** Replace raw `git stash` usage with a safer, structured, and extensible interface  

---

# 🧱 v0.x — Foundation Phase

> Focus: correctness, structure, testability  
> No fancy features yet—just **solid core**

---

## 🔹 v0.1 — Core Bootstrap

**Goal:** Minimal working CLI with clean architecture

### Features
- Repo initialization
- Runner abstraction (`exec.Runner`)
- CLI parsing (manual, strict)
- Mode dispatching

### Commands
- `stash`
- `apply`
- `pop`
- `drop`
- `clear`
- `list`

### Flags
- `-m, --message`
- `-i, --index`
- `-u, --untracked`
- `-v, --verbose`

### Non-functional
- No panics (error-driven flow)
- Unit tests for:
  - runner
  - parser

---

## 🔹 v0.2 — Git Service Layer

**Goal:** Proper separation of concerns

### Features
- `git.Service` (use-case layer)
- Command → service mapping
- Centralized stash reference builder (`stash@{n}`)

### Improvements
- Remove CLI logic from execution
- Standardize output handling

---

## 🔹 v0.3 — Output & UX

**Goal:** Improve usability and feedback

### Features
- Structured logs (info, success, error)
- Verbose mode improvements
- Consistent output formatting

### Additions
- Clear success/failure messaging
- Better error surfacing from git

---

## 🔹 v0.4 — Safety Layer 🛡️

**Goal:** Prevent destructive mistakes

### Features
- Confirmation prompts:
  - `clear`
  - `drop`
- `--force` flag to bypass prompts

### Behavior
- CI-safe (auto-confirm if non-interactive)

---

## 🔹 v0.5 — Stash Intelligence

**Goal:** Reduce friction with indices

### Features
- `--latest` (alias for `-i 0`)
- `gsux latest` (shortcut command)
- Auto-detect latest stash when index omitted

---

## 🔹 v0.6 — Filtering & Search 🔍

**Goal:** Make stashes discoverable

### Features
- `gsux list --filter <text>`
- `gsux search <text>`

### Internals
- Parse `git stash list`
- Apply filtering logic

---

## 🔹 v0.7 — Advanced Operations

**Goal:** Extend beyond native git ergonomics

### Features
- `gsux show -i <n>` → show diff
- `gsux diff -i <n>`
- `gsux rename -i <n> -m "new msg"`

---

## 🔹 v0.8 — Automation

**Goal:** Smart workflows

### Features
- `gsux auto-clean --days <n>`
- `gsux prune` (remove old stashes)

---

## 🔹 v0.9 — Observability Hooks

**Goal:** Align with Entiqon ecosystem

### Features
- Hookable logging (future integration)
- Execution timing
- Debug traces (via verbose mode)

---

# 🧱 v1.0 — Stable CLI

> Production-ready, predictable behavior

---

## 🎯 Criteria for v1.0

- Full command coverage
- Stable flags (no breaking changes)
- Cross-platform verified
- ≥90% test coverage
- Clean error messages
- CI-ready

---

# 🔮 Future (Post v1.0)

## 🔹 Integration Layer
- Git hooks integration
- Pre-commit stash automation

## 🔹 Multi-repo Support
- Run across multiple repositories (monorepo support)

## 🔹 Plugin System
- Extend gsux with custom commands

---

# 🧠 Design Principles

- ❌ No panic in domain/CLI layers
- ✅ Error-first flow
- ✅ Small composable layers
- ✅ CLI ≠ business logic
- ✅ No hidden side effects
- ✅ Test critical paths

---

# 📦 Versioning Strategy

| Version | Meaning |
|--------|--------|
| v0.x | Rapid iteration |
| v1.0 | Stable CLI |
| Patch | Bug fixes |
| Minor | Features |
| Major | Breaking CLI changes |

---

# 🧭 Current Status

**Version:** v0.1.0 (in progress)

### Completed
- Repo initialized
- Roadmap defined

### Next Step
- Implement Runner (execution layer)
