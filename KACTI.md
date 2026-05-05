# Kacti AI OpenCode Workflow

This document describes how the Kacti AI team works on the OpenCode fork.

## Repo Layout

This repository uses **Git worktrees** for clean separation of concerns:

| Worktree | Path (relative to repo root) | Branch | Purpose |
|----------|------------------------------|--------|---------|
| Main hub | `.` | `dev` | Git hub only. Do not commit here. |
| Upstream reference | `../opencode-upstream-dev` | detached `upstream/dev` | Clean reference to official OpenCode. Read-only. |
| Kacti local | `../opencode-kacti-local` | `kacti/local` | Shared team branch for immediate Kacti AI patches. |
| PR branches | `../opencode-pr-<name>` | `fix/*` or `feat/*` | Clean, focused branches intended for upstream PRs. |

## Remotes

| Remote | URL | Purpose |
|--------|-----|---------|
| `upstream` | `https://github.com/anomalyco/opencode.git` | Official OpenCode repository |
| `origin` | `https://github.com/Kacti-AI-Inc/opencode.git` | Kacti AI fork |

## Branch Naming Conventions

- **`kacti/local`** — Team branch for internal fixes we want to use immediately. May contain multiple related patches.
- **`kacti/<name>`** — Other internal branches (e.g., `kacti/experiment-xyz`).
- **`fix/<description>`** — Clean, focused branches for upstream PRs. Should contain only the fix.
- **`feat/<description>`** — Clean, focused branches for upstream feature PRs.

## Daily Workflow

### 1. Start from the correct worktree

```bash
# For Kacti internal work
cd ../opencode-kacti-local

# For an upstream PR
cd ../opencode-pr-web-ui-fix
```

### 2. Keep in sync with upstream

```bash
git fetch upstream
git rebase upstream/dev
```

### 3. Run typecheck before committing

```bash
cd packages/opencode && bun typecheck
cd packages/app && bun typecheck
```

### 4. Commit with conventional commits

```bash
git commit -m "fix(kacti): description of change"
```

### 5. Push to the Kacti fork

```bash
git push -u origin kacti/local
```

## Testing Local UI Changes

1. **Backend** (from `packages/opencode` in any worktree):
   ```bash
   bun run --conditions=browser ./src/index.ts serve --port 4096
   ```

2. **App dev server** (from `packages/app` in the worktree with your changes):
   ```bash
   bun dev -- --port 4444
   ```

3. Open `http://localhost:4444` (it targets the backend at `http://localhost:4096`).

> Note: `opencode dev web` proxies `https://app.opencode.ai`, so local UI/CSS changes will not show there. Always use `bun dev -- --port 4444` for UI work.

## Contributing Upstream

OpenCode requires an **Issue First Policy**:

1. Search existing issues before opening a new one.
2. All PRs must reference an existing issue (`Fixes #123` or `Closes #123`).
3. Use the PR template in `.github/pull_request_template.md`.
4. Follow conventional commit format for PR titles (`fix:`, `feat:`, etc.).
5. Do not include AI-generated walls of text in PR descriptions.
6. Blank issues are auto-closed after 2 hours by a compliance bot.

## Important Notes

- **Do not commit to the main repo working directory** (`/home/andrekreativ/repos/opencode`). It is only the Git hub for worktrees.
- **Do not force-push** to `origin` unless explicitly requested.
- **Keep `fix/*` and `feat/*` branches clean** — they should contain only the focused change intended for upstream.
- The `kacti/local` branch may contain multiple Kacti-specific patches that are not intended for upstream.
