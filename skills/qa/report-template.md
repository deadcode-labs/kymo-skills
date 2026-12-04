# QA report: {APP_NAME}

| Field | Value |
|-------|-------|
| Date | {DATE} |
| App URL | {URL} |
| Profile | {PROFILE, or temporary} |
| Scope | {SCOPE} |

## Summary

| Severity | Count |
|----------|-------|
| Critical | 0 |
| High | 0 |
| Medium | 0 |
| Low | 0 |
| **Total** | **0** |

## Issues

<!-- Copy this block for each issue. -->

### ISSUE-001: {Short title}

| Field | Value |
|-------|-------|
| Severity | critical / high / medium / low |
| Category | functional / ux / content / visual / console / performance / accessibility |
| URL | {page where it happens} |
| Repro flow | `flows/issue-001.json` (`run_flow` fails at step {N} while the issue exists) |

**What happens**

{What is wrong, what was expected, and what happened instead.}

**Steps to reproduce**

1. Go to {URL}
2. {Action, e.g. click "Save" in the order form}
3. **Expected:** {what should show}. **Actual:** {what shows instead}

![Result](screenshots/issue-001.png)

**Console and network**

{Errors from `console`, failed requests from `network` and what `request` shows of them, or "none".}

---
