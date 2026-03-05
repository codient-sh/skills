---
name: codient
description: Codient is a code review agent designed to be called incrementally while you write code.
metadata:
  tags: review, code, agent, security, quality, performance
---

## When to use

Use this skill whenever you are writing code. Double check your code for errors, security vulnerabilities, and performance issues.

## Commands

### Initialize a project

```bash
npx codient init
```

### Review uncommitted local changes

```bash
npx codient review --json
```

### Review only selected paths

```bash
npx codient review --files "src/components,src/routes" --json
```

You can pass multiple filters. Matching is path-substring based.

## Recommended workflow

1. Make changes in your branch.
2. Run targeted review first:

```bash
npx codient review --files "path/to/changed/area" --json
```

3. Fix concrete findings.
4. Re-run full review:

```bash
npx codient review --json
```

## Common issues

### No changes detected

Message: `No uncommitted changes found against HEAD.`

Cause: Working tree has no diff against `HEAD`.

### Filter matched nothing

Message: `No changed files matched filters: ...`

Cause: `--files` values do not match current changed paths.

### Diff payload too large

Message: `Diff payload too large (...)`

Fix: Narrow scope with `--files` or split changes.

### Connection reset during upload

Message includes `connection reset` or `ECONNRESET`.

Fix: Retry with fewer files / smaller diff payload.
