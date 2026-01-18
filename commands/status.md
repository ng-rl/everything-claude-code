---
description: Get a plain English overview of your project's health, what's working, and what needs attention.
---

# Status

See your project's health at a glance.

## What You Get

### 1. Overall Health

```
PROJECT STATUS: 🟢 GREEN (Healthy)
```

| Status | Meaning |
|--------|---------|
| 🟢 GREEN | Everything working, ready to ship |
| 🟡 YELLOW | Minor issues, but functional |
| 🔴 RED | Needs attention before continuing |

### 2. Quick Checks

```
Build:     ✓ Passes
Tests:     ✓ 15 of 15 passing
Security:  ✓ No issues found
```

### 3. Recent Changes

```
Last changes (today):
- Added user profile page
- Fixed login bug
- Updated homepage design
```

### 4. What's Next

```
Ready to deploy? Run /ship
```

## Example Output

```
User: /status

Claude:
═══════════════════════════════════════
PROJECT STATUS: 🟢 GREEN (Healthy)
═══════════════════════════════════════

HEALTH CHECKS
─────────────
Build:     ✓ Passes
Tests:     ✓ 23 of 23 passing
Security:  ✓ No issues found
Types:     ✓ No errors

RECENT ACTIVITY
───────────────
Today:
  • Added invoice PDF export
  • Fixed email sending
  • Updated dashboard layout

Yesterday:
  • Created payment tracking
  • Added client management

STATS
─────
Pages:     8
API routes: 12
Database tables: 5

NEXT STEPS
──────────
Your app looks ready! Options:
  • /ship - Deploy to production
  • Add more features - just describe what you want
  • /explain [anything] - Learn about any part

═══════════════════════════════════════
```

## When There Are Issues

```
═══════════════════════════════════════
PROJECT STATUS: 🟡 YELLOW (Minor Issues)
═══════════════════════════════════════

HEALTH CHECKS
─────────────
Build:     ✓ Passes
Tests:     ⚠ 21 of 23 passing (2 failing)
Security:  ✓ No issues found

ISSUES FOUND
────────────
1. Two tests failing in payment module
   → Related to recent changes to invoice totals
   → I can fix this - say "fix the tests"

RECOMMENDATION
──────────────
Fix the failing tests before deploying.
Say "fix the tests" and I'll handle it.

═══════════════════════════════════════
```

## What Gets Checked

| Check | What It Means |
|-------|---------------|
| Build | Can the app be prepared for production? |
| Tests | Do automated checks pass? |
| Security | Any obvious vulnerabilities? |
| Types | Is the code internally consistent? |
| Dependencies | Are required packages installed? |

## Use This When

- Starting a work session (see where you left off)
- Before deploying (make sure everything's ready)
- After making changes (verify nothing broke)
- Feeling lost (get oriented)

## Related Commands

- `/ship` - Deploy when status is green
- `/fix` - Address any issues found
- `/explain` - Understand any part of the project
