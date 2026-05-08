---
name: pulse
description: Generate a development health and velocity report — branch health, shipping cadence, DORA-like metrics, and active worktree status.
---

# Forge: Pulse

Generate a development health report — not a build command, a state observation tool. Think DORA metrics but qualitative, tailored to a repo using the Forge workflow.

## Process

Run the following data collection steps, then generate an HTML report.

### 1. Git Velocity (last 30 days)

```bash
# Commits per week
git log --since="30 days ago" --pretty=format:"%ad" --date=format:"%Y-W%V" | sort | uniq -c

# Feat/fix/chore ratio
git log --since="30 days ago" --pretty=format:"%s" | awk '{print $1}' | sort | uniq -c | sort -rn

# Active days
git log --since="30 days ago" --pretty=format:"%ad" --date=short | sort -u | wc -l

# Commits per active day
echo "total_commits / active_days"
```

### 2. DORA-ish Metrics (qualitative)

Calculate these from git history:

**Deployment Frequency:**
```bash
# Count releases/deploys (release tags + deploy-marker commits)
git log --since="30 days ago" --oneline --grep="release:" --grep="deploy:" | wc -l
git tag --sort=-creatordate | head -10
```

**Lead Time to Merge:**
```bash
# For each merged branch in last 30 days:
# Time from first commit on branch → merge to main
# Use: git log --merges --since="30 days ago" then for each, find the branch's first commit date
```

**Change Failure Rate:**
```bash
# Reverts and hotfixes as % of total
git log --since="30 days ago" --oneline --grep="Revert" --grep="hotfix" --grep="revert" -i | wc -l
```

**Time to Restore:**
```bash
# Time between a revert commit and the fix commit (manual assessment from git log)
```

### 3. Branch Health

```bash
# All local branches with last commit date
git for-each-ref --sort=-committerdate refs/heads/ --format='%(committerdate:short) %(refname:short)'

# Worktrees
git worktree list

# Merged vs unmerged (against the project's default branch — main, master, develop, etc.)
git branch --merged | wc -l
git branch --no-merged | wc -l

# Stale remote branches (>30 days, no open PR)
git for-each-ref --sort=committerdate refs/remotes/origin/ --format='%(committerdate:short) %(refname:short)' | head -20
```

### 4. Forge Contract Status

```bash
# Active contracts
ls .forge/contracts/ 2>/dev/null

# Evaluations
ls .forge/evaluations/ 2>/dev/null
```

Read each contract for progress (checked criteria count).

### 5. Worktree Status

For each worktree from `git worktree list`:
- Branch name
- Last commit date and subject
- Commits ahead of base branch
- Whether there's an open PR (check with `gh pr list --head <branch>` if `gh` is available)

### 6. Generate HTML Report

Write the report to `./pulse-report.html`. To view it locally, open it in a browser, or serve with:

```bash
python3 -m http.server 8787 --bind 127.0.0.1
```

The report should include:

**Header**: "<repo name> Pulse — {date}" with a one-line verdict (healthy / needs attention / stalling)

**Velocity Dashboard**:
- Commits/week sparkline (4 weeks)
- Feat:fix:chore ratio as stacked bar
- Active days out of period
- Average commits per active day

**DORA-ish Metrics** (scored qualitatively as Elite / High / Medium / Low):
- **Deployment frequency**: How often code reaches dev/prod
- **Lead time**: Branch creation → merge (median)
- **Change failure rate**: Reverts + hotfixes as % of deploys
- **Time to restore**: Time from failure to fix

**Branch Health Table**:
- Each local branch: name, age, ahead/behind base, status tag (Active / WIP / Stale / Dead)
- Color coding: green (<7 days), orange (7–21 days), red (>21 days)
- Summary: "X active, Y stale, Z should be deleted"

**Worktree Status**:
- Each worktree: branch, last commit, ahead of base, PR status
- Highlight idle worktrees (>7 days no commit)

**Forge Contracts**:
- Active contracts with progress bars
- Recent evaluations with verdicts

**Honest Assessment** (2–3 sentences):
- What's the trajectory? Accelerating, steady, or decelerating?
- What's the biggest risk right now?
- One actionable recommendation

## Output Style

- Dark theme HTML (GitHub dark palette: #0d1117 bg, #c9d1d9 text, #58a6ff accent)
- No external dependencies (inline CSS, no JS frameworks)
- Compact — one screen if possible, scrollable if not
- Use color to encode status: green=healthy, orange=attention, red=action needed

## Important

- This is an observation tool, not a build tool. It should not modify any files except the report HTML.
- Be honest in the assessment. Don't sugarcoat stalling branches or declining velocity.
- Include the raw numbers — don't just show "High", show "12 deploys in 30 days → High".
- If serving on a port, bind to 127.0.0.1 by default; only bind to 0.0.0.0 if the user asks.
- Kill any existing process on the chosen port first.
