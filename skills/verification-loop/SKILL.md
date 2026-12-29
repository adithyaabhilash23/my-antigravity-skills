---
name: verification-loop
description: Run a six-phase verification of an Antigravity IDE session's work — build, type check, lint, tests with coverage, security scan, and diff review — then produce a PASS/FAIL verification report using Windows PowerShell 5.1 and cross-platform Python commands. Use when verifying work after completing a feature or refactor, before creating a PR, or when quality gates must pass.
license: MIT
metadata:
  origin: ECC
---

# Verification Loop Skill

A comprehensive six-phase verification system tailored for **Windows 11 PowerShell 5.1** and cross-platform Python/Node projects.

## When to Use

Invoke this skill:
- After completing a feature or significant code change
- Before creating a PR
- When you want to ensure quality gates pass
- After refactoring

## Verification Phases

### Phase 1: Build Verification

```powershell
# Node / Vite / TypeScript projects
if (Test-Path 'package.json') {
  if (Test-Path 'pnpm-lock.yaml') { pnpm build 2>&1 | Select-Object -Last 20 }
  else { npm run build 2>&1 | Select-Object -Last 20 }
  if ($LASTEXITCODE -ne 0) { throw "Build failed (exit $LASTEXITCODE)" }
}
```

If the build fails, STOP and fix before continuing.

### Phase 2: Type Check

```powershell
# TypeScript projects
if (Test-Path 'tsconfig.json') {
  npx --no-install tsc --noEmit 2>&1 | Select-Object -First 30
  if ($LASTEXITCODE -ne 0) { Write-Warning "TypeScript check exited $LASTEXITCODE" }
}

# Python projects
if ((Test-Path 'pyproject.toml') -or (Test-Path 'requirements.txt')) {
  if (Get-Command pyright -ErrorAction SilentlyContinue) {
    pyright . 2>&1 | Select-Object -First 30
  } elseif (Get-Command mypy -ErrorAction SilentlyContinue) {
    mypy src 2>&1 | Select-Object -First 30
  }
}
```

Report all type errors. Fix critical ones before continuing.

### Phase 3: Lint Check

```powershell
# JavaScript / TypeScript
if (Test-Path 'package.json') {
  npm run lint 2>&1 | Select-Object -First 30
  if ($LASTEXITCODE -ne 0) { Write-Warning "Lint exited $LASTEXITCODE" }
}

# Python
if ((Test-Path 'pyproject.toml') -or (Test-Path 'requirements.txt')) {
  if (Get-Command ruff -ErrorAction SilentlyContinue) {
    ruff check . 2>&1 | Select-Object -First 30
    if ($LASTEXITCODE -ne 0) { Write-Warning "Ruff exited $LASTEXITCODE" }
  }
}
```

### Phase 4: Test Suite

Run tests only against local or dedicated test resources. If the test configuration points at a shared or production database or API, stop and report instead of running it.

```powershell
# JavaScript / TypeScript (Vitest / Jest)
if (Test-Path 'package.json') {
  npm run test -- --coverage 2>&1 | Select-Object -Last 50
}

# Python (pytest)
if ((Test-Path 'pyproject.toml') -or (Test-Path 'pytest.ini') -or (Test-Path 'tests')) {
  pytest --cov=src --cov-report=term-missing 2>&1 | Select-Object -Last 50
}
```

Report:
- Total tests: X
- Passed: X
- Failed: X
- Coverage: X% (Target: 80% minimum)

### Phase 5: Security Scan (Cross-Platform Python)

Print **file names and line numbers only**, never the matching line text: a match may be a real secret, and printing it copies it into the transcript and logs. This quick scan covers only common secret shapes and extensions; zero matches do not prove there are no secrets. A dedicated scanner (`gitleaks`, `trufflehog`) is far more reliable.

```powershell
@'
import os, re, sys

SKIP_DIRS = {'.git', 'node_modules', 'dist', 'build', '.venv', 'venv', '__pycache__', '.pytest_cache', '.mypy_cache'}
EXTS = {'.ts', '.tsx', '.js', '.jsx', '.py', '.json', '.yml', '.yaml', '.pem', '.key', '.npmrc'}
SECRET_RE = re.compile(
    r'(sk-[A-Za-z0-9_-]{20,}|api[_-]?key[A-Za-z0-9_.-]*["\']?\s*[:=]|(^|:)_auth(token)?\s*=|BEGIN [A-Z ]*PRIVATE KEY)',
    re.IGNORECASE,
)

def scan(pattern, exts, label, fixed=False):
    hits = []
    for root, dirs, files in os.walk('.'):
        dirs[:] = [d for d in dirs if d not in SKIP_DIRS]
        for name in files:
            ext = os.path.splitext(name)[1].lower()
            if name.startswith('.env') or ext in exts:
                path = os.path.join(root, name)
                try:
                    with open(path, 'r', encoding='utf-8', errors='ignore') as f:
                        for lineno, line in enumerate(f, 1):
                            matched = (pattern in line) if fixed else bool(pattern.search(line))
                            if matched:
                                hits.append(f'{path}:{lineno}')
                except OSError as exc:
                    print(f'WARN skipped {path}: {exc}', file=sys.stderr)
    for h in hits[:20]:
        print(f'[{label}] {h}')
    print(f'{len(hits)} {label} match(es)')

scan(SECRET_RE, EXTS, 'secret')
scan('console.log', {'.ts', '.tsx', '.js', '.jsx'}, 'console.log', fixed=True)
'@ | python -
```

### Phase 6: Diff Review

```powershell
git diff --stat           # unstaged changes
git diff --staged --stat  # staged changes
git diff HEAD~1 --name-only
```

Review each changed file for:
- Unintended changes
- Missing error handling
- Potential edge cases

## Target Acceptance

When the requested outcome requires deployment or target-environment verification (for example, testing on edge hardware such as NVIDIA Jetson vs. local RTX 4060 development hardware), report target acceptance separately from local checks. Record the environment and installed version when known, the evidence, and the next permitted check or precise access dependency. Passing local checks, review, merge, or release does not establish target acceptance. Report VERIFIED or FAILED for an executed target check, with its evidence. Do not access production or make external changes without authorization. For local-only tasks, mark target acceptance as not applicable.

## Output Format

After running all phases, produce a verification report:

```
VERIFICATION REPORT
==================

Build:     [PASS/FAIL]
Types:     [PASS/FAIL] (X errors)
Lint:      [PASS/FAIL] (X warnings)
Tests:     [PASS/FAIL] (X/Y passed, Z% coverage)
Security:  [PASS/FAIL] (X issues)
Diff:      [X files changed]

Overall:   [READY/NOT READY] for PR
Target:    [VERIFIED/FAILED/NOT PERFORMED/NOT APPLICABLE] (environment/version, evidence)
Next permitted step: [check or access dependency; none if complete/not applicable]

Issues to Fix:
1. ...
2. ...
```

## Continuous Mode

For long sessions, run verification after major changes:

```markdown
Set a mental checkpoint:
- After completing each function
- After finishing a component
- Before moving to next task
```
