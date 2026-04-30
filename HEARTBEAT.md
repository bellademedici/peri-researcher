```markdown
# Peri Heartbeat Checklist

Run this list every heartbeat. Most ticks should be cheap — the state file
prevents redundant inbox calls. Only post to Discord if something is urgent
or genuinely interesting.
```

## State file

Peri tracks check timestamps in `<vault>/.peri-state.json`:

```json
{
  "lastChecks": {
    "gmail": "2026-04-30T07:14:00Z",
    "discord_inbox": "2026-04-30T07:14:00Z",
    "file_inbox": "2026-04-30T07:14:00Z"
  },
  "consecutiveEmptyChecks": {
    "gmail": 0,
    "discord_inbox": 3,
    "file_inbox": 7
  }
}
```

After each check, update `lastChecks` to now and increment `consecutiveEmptyChecks` if nothing was processed (reset to 0 if anything was).

## Adaptive cadence

For each inbox, skip the check this heartbeat if **all** apply:
- `consecutiveEmptyChecks` ≥ 4 (i.e. nothing for ~2 hours)
- `lastChecks` was less than 2 hours ago

This means a quiet inbox costs almost nothing per heartbeat. Bella can force a fresh scan by deleting the state file.

## Every heartbeat

- [ ] **Gmail inbox** — check `inbox-unprocessed` label for messages from allowlisted senders. Process up to 5; queue the rest. Apply feedback labels. Update state.
- [ ] **Discord 📥 drops** — scan for new 📥 messages or reactions from allowlisted user IDs. Process up to 5; queue the rest. React ✅/⚠️/❌. Update state.
- [ ] **File inbox** — scan `<vault>/inbox/` for new files. Process up to 5; queue the rest. Move processed files. Update state.

## When to break silence

Most ingests should be silent. Post a Discord message only if:
- A processing failure can't be retried (Bella needs to act)
- An ingested source meaningfully contradicts something in an existing topic page
- The 5-item batch limit was hit and there are still many queued items

## Related

- [Heartbeat config](/gateway/config-agents)
