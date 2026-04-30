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

## Setup overview

There are six steps. Total time: ~30 minutes.

1. Add your SSH key to GitHub
2. Create the private `peri-wiki` repo on GitHub
3. Bootstrap the vault from `wiki-template/`
4. Install Obsidian and configure it
5. Create the Peri Gmail and connect it to OpenClaw
6. Fill in `TOOLS.md` with your real values

---

## Step 1 — SSH key on GitHub

You already have an SSH key on this machine (`~/.ssh/id_ed25519.pub`), but it's not yet registered with GitHub. Quick fix:

```bash
cat ~/.ssh/id_ed25519.pub | pbcopy
```

This copies your public key. Then:

1. Go to [github.com/settings/keys](https://github.com/settings/keys)
2. Click **New SSH key**
3. Title: `peri-mac` (or any label)
4. Paste, click **Add SSH key**

Verify:

```bash
ssh -T git@github.com
```

You should see `Hi <your-username>! You've successfully authenticated…`. If not, GitHub's docs cover the troubleshooting.

---

## Step 2 — Create the private `peri-wiki` repo

1. Go to [github.com/new](https://github.com/new)
2. Repository name: `peri-wiki`
3. **Visibility: Private** (important — this holds your research data)
4. Do **not** initialise with README, `.gitignore`, or licence (we'll seed from the template)
5. Click **Create repository**

Note the SSH URL: `git@github.com:<your-username>/peri-wiki.git`.

---

## Step 3 — Bootstrap the vault from the template

From this repo's root, run:

```bash
# 1. Copy the scaffold to its permanent home
mkdir -p ~/Documents
cp -R wiki-template ~/Documents/peri-wiki

# 2. Init git in the vault
cd ~/Documents/peri-wiki
git init -b main
git remote add origin git@github.com:<your-username>/peri-wiki.git

# 3. Initial commit and push
git add .
git commit -m "Bootstrap Peri wiki from template"
git push -u origin main
```

Replace `<your-username>` with your actual GitHub username.

You now have a private vault with the schema, empty folders, and inbox README — both locally and on GitHub.

---

## Step 4 — Install and configure Obsidian

### Install

1. Download from [obsidian.md](https://obsidian.md) (Mac app)
2. Open Obsidian → **Open folder as vault** → select `~/Documents/peri-wiki`
3. You should see `WIKI.md`, `index.md`, and the empty folders in the sidebar

### Install community plugins

**Settings → Community plugins → Turn on community plugins → Browse**, then install and enable:

| Plugin | Why |
|---|---|
| **Obsidian Git** | Sync vault to GitHub |
| **Dataview** | Query notes like a database (e.g. "all topics updated this week") |
| **Templater** | Apply templates to new notes |

### Configure Obsidian Git — push-only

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

### Gmail (already created)

The Peri Gmail is `perimenopause641@gmail.com`. In that account, create three labels:

- `inbox-unprocessed` — Peri reads from here
- `inbox-processed` — Peri moves successful items here
- `inbox-failed` — items Peri couldn't process or that came from a non-allowlisted sender

To add a label in Gmail: sidebar → **+ New label**.

### Connect Gmail to Peri (OpenClaw)

In OpenClaw, open the **Connectors** view, search for **Gmail**, click **Connect**, and authorise with the **Peri** account (not your personal Gmail). Make sure to grant read + modify (label) permissions.

### Sender allowlist

These are already set in `TOOLS.md`. Peri only processes emails from:
- `nskunca@gmail.com`
- `bellademedici1519@gmail.com`

Anything else is moved to `inbox-failed` and never read for content.

### Discord

You already have a Discord channel for Peri. Two things to confirm in `TOOLS.md`:

- The channel name (update `<update with channel name>` placeholder)
- The user ID allowlist (already set: `1498981912813768725` — you)

How to send things via Discord:
- Start a message with 📥 → captured as note
- React with 📥 to any message → that message captured as note
- Peri reacts ✅ / ⚠️ / ❌ once she's processed it

---

## Step 6 — Fill in `TOOLS.md`

Open `TOOLS.md` in this repo and replace the remaining placeholders:

- `<your-username>` → your GitHub username (in the vault repo URL)
- `<update with channel name>` → your Peri Discord channel

Commit and push the change so Peri's runtime config is correct.

---

## Step 7 — Schedule the cron jobs

Two recurring tasks (configured via OpenClaw's scheduled tasks / `schedule` skill):

| Task | Cron | What |
|---|---|---|
| Daily research brief | `0 7 * * *` (Europe/Zurich) | Research → wiki ingest → Discord post |
| Weekly wiki lint | `0 6 * * 1` (Monday 06:00) | Run lint checks, post summary if anything found |

Set these up using the `/schedule` skill — Peri can walk you through it.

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
→ Step 1 isn't complete — your public key isn't on GitHub yet.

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
