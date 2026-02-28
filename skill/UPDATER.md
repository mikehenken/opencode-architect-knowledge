# OpenCode Knowledge Updater

**Purpose**: Single-agent executable workflow to update OpenCode knowledge with newer information.

## When to Run

- Periodic updates (weekly, after new releases)
- User requests ("update OpenCode knowledge")
- Agent detects missing or stale information

## Workflow Steps

### Step 1: Gate - Check for Updates

```bash
# Check current version
gh release list --repo anomalyco/opencode --limit 1
npm view @opencode-ai/sdk version

# Compare to CHANGELOGS.md and RELEASES.md
# If versions match → exit with log
# If versions differ → proceed
```

### Step 2: Fetch New Changelog

```bash
gh release view anomalyco/opencode --json tagName,body
npm view @opencode-ai/sdk time
```

Write new entries to CHANGELOGS.md and RELEASES.md with citations.

### Step 3: Fetch Updated Docs

For each area file (CLI.md, SDK.md, etc.):
1. Fetch from opencode.ai/docs/{area}
2. Compare to existing file
3. If changes detected, update with new content and citation date

### Step 4: Fetch GitHub Issues

```bash
# For each major repo
gh issue list --state all --repo anomalyco/opencode --limit 500 --json number,title,state,author,labels,createdAt,url,body

# GraphQL for discussions
gh api graphql -f query='query { repository(owner:"anomalyco", name:"opencode") { discussions(first: 100) { nodes { number title url createdAt author { login } } } } }'
```

Merge into EXTERNAL.md with dates and URLs.

### Step 5: Validate Integrity

```bash
grep -c "https://opencode.ai" *.md  # Ensure external docs referenced
grep -c "github.com/anomalyco/opencode" CHANGELOGS.md RELEASES.md EXTERNAL.md  # GitHub citations
```

### Step 6: Review Cycle (Self)

Ask: "Does this accurately reflect the source material? Are there gaps or hallucinations?"
- If gaps → mark for revision
- If passes → mark as updated

### Step 7: Update Index

Update KNOWLEDGE_INDEX.md with last-updated timestamps.

### Step 8: Completion Gate

Log summary: updated files, new versions, areas checked.

## Error Handling

| Error | Action |
|-------|--------|
| GitHub API failure | Log and skip, use cached version |
| Docs fetch failure | Mark area as stale, continue |
| Validation failure | Retry or mark for manual review |

## Time Estimate

5–15 minutes (single agent, sequential steps)

---

*Version: 1.0.0 | Created: 2026-03-01*
