# Peri — Research Assistant Setup Guide

Peri is an automated research assistant that monitors perimenopause and menopause evidence and posts daily briefs to your Discord channel. This guide covers the full setup: Obsidian wiki, email intake, Discord inbox, and GitHub.

---

## Architecture

The wiki implements the LLM Wiki pattern (Andrej Karpathy's gist) — three layers, three operations.

```
                 ┌─ Layer 1: raw/         (immutable PDFs, HTML snapshots, images)
Vault layout ────┼─ Layer 2: topics/, sources/, syntheses/, qa/, notes/, briefs/
                 └─ Layer 3: WIKI.md       (schema)

Three operations:

  Ingest   ← email / 📥 Discord drop / file inbox / web clipper
              ↓
              Allowlist filter → Dedup check → Topic-vs-note rubric
              ↓
              Write to Layer 1 (raw/) AND Layer 2 (sources/, topics/, etc.)
              ↓
              Append to log.md, update index.md
              ↓
              Obsidian Git pushes to private GitHub repo

  Query    ← 🔍 question in Discord
              ↓
              Search wiki → Synthesise answer with citations → Save to qa/
              ↓
              Post answer to Discord
              (substantial answers also become syntheses/ pages)

  Lint     ← scheduled Mondays 06:00
              ↓
              Find contradictions, stale claims, orphans, promotable notes
              ↓
              Post summary to Discord if anything actionable
```

You browse, search, and explore in Obsidian. Knowledge compounds — every ingest, query, and lint pass leaves the wiki more useful than before.

---

## Two repos

| Repo | Contains | Visibility |
|---|---|---|
| `peri-researcher` (this repo) | Identity, soul, schema, scaffolding (`wiki-template/`) | Public-or-private — your call |
| `peri-wiki` (separate, new) | Live Obsidian vault — all your notes, sources, briefs | **Private — must be private** |

The schema (`wiki-template/WIKI.md`) lives here so it's version-controlled and shareable. Your actual research data lives in the private vault.

---

## Setup overview & current state

| # | Step | Status |
|---|---|---|
| 1 | SSH key registered with GitHub | ✅ Done |
| 1b | SSH key loaded into agent (passphrase) | ☐ **You need to do this** |
| 2 | Private `peri-wiki` repo created on GitHub | ✅ Done — [github.com/bellademedici/peri-wiki](https://github.com/bellademedici/peri-wiki) |
| 3 | Vault bootstrapped at `~/Documents/peri-wiki/` | ✅ Done |
| 4 | Obsidian installed | ✅ Done |
| 4b | Obsidian community plugins (Git, Dataview, Templater) | ☐ **You need to do this** |
| 4c | Obsidian Git configured push-only | ☐ **You need to do this** |
| 5 | Gmail labels (`inbox-unprocessed`, `inbox-processed`, `inbox-failed`) | ☐ **You need to do this** |
| 5b | Gmail connector authorised in OpenClaw | ☐ **You need to do this** |
| 6 | `TOOLS.md` GitHub username + email allowlist + Discord user ID | ✅ Done |
| 6b | `TOOLS.md` Discord channel name | ☐ **Tell me the channel name and I'll fill it in** |
| 7 | Cron jobs scheduled in OpenClaw | ☐ **You need to do this** |
| 8 | Backups configured (Time Machine etc.) | ☐ **You need to do this** |
| 9 | Obsidian Web Clipper browser extension | ☐ Optional |

The remaining setup is ~15 minutes of clicking through Obsidian, Gmail, OpenClaw, and one terminal command.

---

## Step 1 — SSH key on GitHub ✅ done

Your public key is registered on GitHub at [github.com/settings/keys](https://github.com/settings/keys).

### Step 1b — Load the SSH key into the agent ☐ pending

Your SSH key has a passphrase, and macOS's SSH agent doesn't have it yet. Without this, every `git push` (including Obsidian Git's auto-sync) will fail with `Permission denied (publickey)`. **One-time fix:**

```bash
ssh-add --apple-use-keychain ~/.ssh/id_ed25519
```

Enter the passphrase when prompted. macOS will store it in Keychain so it's loaded automatically on every login. Verify:

```bash
ssh -T git@github.com
```

You should see `Hi bellademedici! You've successfully authenticated…`.

---

## Step 2 — Private `peri-wiki` repo ✅ done

The repo exists at [github.com/bellademedici/peri-wiki](https://github.com/bellademedici/peri-wiki) — visibility: private.

> **For future reference / disaster recovery:** if you ever need to recreate this from scratch:
> ```bash
> gh repo create peri-wiki --private --description "Peri's research wiki"
> ```
> Or via web UI: [github.com/new](https://github.com/new) → name `peri-wiki`, visibility Private, no auto-init.

---

## Step 3 — Vault bootstrap ✅ done

The vault is at `~/Documents/peri-wiki/`, initialised, committed, and pushed to the GitHub repo. The structure includes all three layers: `raw/`, the wiki layer (`topics/`, `sources/`, `syntheses/`, `qa/`, `notes/`, `briefs/`), and the schema (`WIKI.md`).

> **For future reference:** to recreate from `wiki-template/`:
> ```bash
> mkdir -p ~/Documents
> cp -R wiki-template ~/Documents/peri-wiki
> cd ~/Documents/peri-wiki
> rm -f README.md  # the template README is scaffold-only
> git init -b main
> git remote add origin git@github.com:bellademedici/peri-wiki.git
> git add . && git commit -m "Bootstrap Peri wiki from template"
> git push -u origin main
> ```

---

## Step 4 — Install and configure Obsidian

### Install ✅ done

Obsidian is installed. Open it and **Open folder as vault** → select `~/Documents/peri-wiki`. You should see `WIKI.md`, `index.md`, and the folders in the sidebar.

### Step 4b — Install community plugins ☐ pending

**Settings → Community plugins → Turn on community plugins → Browse**, then install and enable:

| Plugin | Why |
|---|---|
| **Obsidian Git** | Sync vault to GitHub |
| **Dataview** | Query notes like a database (e.g. "all topics updated this week") |
| **Templater** | Apply templates to new notes |

### Step 4c — Configure Obsidian Git push-only ☐ pending

This is important. Peri writes files directly to the vault. If Obsidian Git auto-pulls while Peri is mid-write, you'll get conflicts. Configure it as **push-only**:

In **Settings → Obsidian Git**:

| Setting | Value |
|---|---|
| Auto pull interval (minutes) | `0` (disabled) |
| Auto push interval (minutes) | `15` |
| Pull on startup | ❌ disabled |
| Pull updates on startup | ❌ disabled |
| Auto backup after file change | ❌ disabled |
| Commit message | `vault: auto-sync {{date}}` |

To pull (e.g. if you edited from another machine), use the command palette: `Obsidian Git: Pull`. This is manual and intentional.

### Other Obsidian settings

**Settings → Files & Links:**
- Default location for new notes: `notes/`
- Use `[[Wikilinks]]`: ✅ enabled
- New link format: **Shortest path when possible**

---

## Step 5 — Peri Gmail and Discord allowlists

### Step 5a — Gmail labels ☐ pending

The Peri Gmail is `perimenopause641@gmail.com`. Sign in and create three labels (sidebar → **+ New label**):

- `inbox-unprocessed` — Peri reads from here
- `inbox-processed` — Peri moves successful items here
- `inbox-failed` — items Peri couldn't process or that came from a non-allowlisted sender

### Step 5b — Connect Gmail to Peri in OpenClaw ☐ pending

In OpenClaw, open the **Connectors** view, search for **Gmail**, click **Connect**, and authorise with **`perimenopause641@gmail.com`** (not your personal Gmail). Grant read + modify (label) permissions.

### Sender allowlist ✅ already in `TOOLS.md`

Peri only processes emails from:
- `nskunca@gmail.com`
- `bellademedici1519@gmail.com`

Anything else is moved to `inbox-failed` and never read for content.

### Discord

You already have a Discord channel for Peri. Two things in `TOOLS.md`:

- ✅ User ID allowlist set: `1498981912813768725` (you)
- ☐ Channel name placeholder still says `<update with channel name>` — tell Claude Code the channel name and it'll be filled in

How to send things via Discord:
- Start a message with 📥 → captured as note
- React with 📥 to any message → that message captured as note
- Start a message with 🔍 → query — Peri synthesises an answer from the wiki
- Peri reacts ✅ / ⚠️ / ❌ once she's processed it

---

## Step 6 — `TOOLS.md` ✅ mostly done

`TOOLS.md` already has:
- ✅ Vault path (`~/Documents/peri-wiki`)
- ✅ GitHub repo URL (`git@github.com:bellademedici/peri-wiki.git`)
- ✅ Email allowlist
- ✅ Discord user ID allowlist
- ☐ Discord channel name (one placeholder remaining)

---

## Step 7 — Schedule the cron jobs ☐ pending

Two recurring tasks need to be created in OpenClaw (these run as Peri, so they have to be set up in OpenClaw's interface — Claude Code can't create them).

In OpenClaw, run `/schedule` and create:

| Task | Cron (Europe/Zurich) | What |
|---|---|---|
| Daily research brief | `0 7 * * *` | Research → wiki ingest → Discord post |
| Weekly wiki lint | `0 6 * * 1` | Run lint checks, post summary if anything found |

---

## Day-to-day usage

| You want to… | Do this |
|---|---|
| Send Peri an article | Email it to `perimenopause641@gmail.com` from `nskunca@` or `bellademedici1519@` |
| Send Peri a PDF | Same — attach to the email |
| Send Peri a URL | Email it, or `📥 https://...` in Discord |
| Drop an informal note | `📥 some text` in Discord, or 📥 reaction on any message |
| Drop a file | Place it in `~/Documents/peri-wiki/inbox/` |
| **Ask Peri a question** | `🔍 Your question` in Discord — Peri synthesises from the wiki and saves the answer to `qa/` |
| Clip an article from your browser | Use Obsidian Web Clipper (see optional tooling below) |
| Browse the wiki | Open Obsidian, `Cmd+O` to search, `Cmd+G` for graph view |
| See ingest history | `~/Documents/peri-wiki/log.md` |
| See all topics + backlog | `~/Documents/peri-wiki/index.md` |

---

## Optional tooling

These extend the wiki and aren't required, but worth knowing about:

### Obsidian Web Clipper

A browser extension that converts a web article to clean markdown and saves it directly into a vault folder. Set it to save into `~/Documents/peri-wiki/inbox/` and Peri will process it on her next heartbeat.

Install: search for "Obsidian Web Clipper" in your browser's extension store. Configure it to point at `~/Documents/peri-wiki/inbox/` with a default filename like `clip-{date}-{title}.md`.

### qmd (optional)

A local hybrid BM25 + vector search tool for markdown vaults, available as a CLI and MCP server. Once the wiki has 50+ pages, qmd makes Peri's Query operation faster and more accurate. Skip until you have enough content to need it.

Install instructions: see [github.com/karpathy/qmd](https://github.com/karpathy/qmd) (or its successor — search "qmd markdown wiki").

---

## Backups

Obsidian Git is **sync, not backup**. If GitHub corrupts the repo or someone force-pushes, you lose everything. Set up a real backup of `~/Documents/peri-wiki`:

- **Time Machine** (recommended): include `~/Documents` in your Time Machine destination
- **iCloud snapshots** if `~/Documents` is iCloud-synced
- Optionally a periodic `git bundle` archived elsewhere

---

## Obsidian shortcuts

| Shortcut | What |
|---|---|
| `Cmd+O` | Open any note by name |
| `Cmd+Shift+F` | Full-text search |
| `Cmd+G` | Graph view |
| `Cmd+click` link | Navigate |
| Backlinks panel | Notes that link to current |

The graph view becomes useful around 20+ topic pages — clusters form around HRT, sleep, bone density, etc.

---

## What Peri does automatically

| When | What |
|---|---|
| Each heartbeat (~30 min, adaptive) | Check Gmail / Discord / file inbox if state file says due |
| 07:00 daily (Europe/Zurich) | Research run → wiki ingest → Discord brief |
| Monday 06:00 | Wiki lint pass |

---

## Troubleshooting

**`ssh -T git@github.com` says permission denied**
→ Most likely your SSH key isn't loaded in the agent. Run `ssh-add --apple-use-keychain ~/.ssh/id_ed25519` and enter your passphrase. If that doesn't fix it, your public key may not be on GitHub yet — check [github.com/settings/keys](https://github.com/settings/keys).

**`git push` fails with permission denied (publickey) — same fix**
→ Run the `ssh-add` command above. macOS Keychain remembers the passphrase across logins.

**Obsidian shows merge conflicts**
→ Auto-pull is on. Re-check Step 4: pull interval should be `0`.

**Peri's not picking up emails**
→ Verify Gmail connector is authorised against `perimenopause641@gmail.com`. Check that the sender is in the allowlist (`TOOLS.md`). Check `inbox-failed` for non-allowlisted bounces.

**Discord 📥 not captured**
→ Verify your user ID matches the allowlist in `TOOLS.md`. Heartbeat may take up to ~30 min on first cycle (state file resets cadence after each ingest).

**PDF not extracting cleanly**
→ Scanned/image PDFs need OCR and are likely to fail. Send a `.txt` summary, or note the URL if available online.

**Vault file shows up in Obsidian but not on GitHub**
→ Auto-push interval is 15 min by default. Run `Obsidian Git: Commit and sync` manually, or check the Obsidian Git source-control panel for errors.
