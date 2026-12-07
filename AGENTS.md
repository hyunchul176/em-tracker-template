# Setup guide for AI agents (Claude Code, Codex and others)

Someone gave you the link to this repository and asked you to set it up. Do it for them, from start to finish, using the GitHub CLI (`gh`). This file is the whole procedure. Talk to the person in their own language, keep your messages short, and do every step you can yourself.

When it works, the person gets these Slack messages:

- One "now tracking" message per journal.
- An alert whenever a manuscript's Current Status or Status Date changes.
- A table of all their manuscripts every morning at 09:05 Korean time.

GitHub Actions does the checking every 2 hours, so their computer does not need to stay on.

## Rules

1. **Passwords stay out of the chat.**
   - **EM passwords and `EM_ACCOUNTS`:** the person enters these. They run the `gh secret set` command you give them in their own terminal (it asks for the value with hidden input), or they use the repository's Settings page on GitHub. Do not ask for them in the chat.
   - **If they paste a password anyway:** set it for them through standard input (`printf '%s' '…' | gh secret set NAME -R OWNER/REPO`), do not repeat it, and never write it into files, commits or command arguments.
   - **The lab relay key:** `SLACK_RELAY_URL` and `SLACK_RELAY_KEY` from a TUPA Bot message are fine to handle. The key can only send alerts to that person, so you set those two yourself (step 4).
2. **The repository must be private.** It stores manuscript titles and statuses.
3. **Never retry a login that EM rejected.** Too many failed logins can lock the person's EM account. The workflow turns itself off after a rejected login. Turn it back on only after the person has fixed the account.

## What the person has to do themselves

Ask for these up front, in one message, so they can get them ready:

- **A GitHub account,** signed in to `gh` on this computer. If `gh auth status` fails, ask them to run `gh auth login` in their own terminal.
- **Their EM username and password** for each journal. These are Editorial Manager accounts, not ORCID or Elsevier accounts. If they always sign in with "Continue with Elsevier" or ORCID, they need to get a username and set a password once. They do this with **Send Login Details** on that journal's EM login page, under "Alternatively, use your username and password". Many people use the same username and password for every journal.
- **Where alerts go:**
  - **TUPA lab members:** alerts come as TUPA Bot direct messages, through the lab's relay. They need the TUPA Bot message "[EM 감시] 알림 키" ("[EM Watch] Your notification key"), which holds the relay address (`SLACK_RELAY_URL`) and their personal key (`SLACK_RELAY_KEY`).
    - **To get it:** they open the page "EM 투고 알림" (EM submission alerts) in the lab hub, choose their name and press "내 키 받기" (Send my key). TUPA Bot then sends the message to them. The lab admin can also send it.
    - **Then:** they paste that whole message to you. Carry on with the other steps while they get it. They need nothing else: no Slack app, no webhook, no Cloudflare account.
  - **Everyone else:** they need a Slack Incoming Webhook. Walk them through step 2 of [README.en.md](README.en.md). It takes about 5 minutes.

## Steps

Use `OWNER/REPO` for the new repository below. The default name is `em-tracker` under the person's own account (`gh api user --jq .login`).

### 1. Check the tools

```bash
gh --version && gh auth status
```

### 2. Create the private repository from this template

```bash
gh repo create OWNER/em-tracker --template hyunchul176/em-tracker-template --private
```

Do not clone it. Everything below runs against the repository on GitHub.

### 3. Find the journals

Ask which journals they have manuscripts in, as a submitter or as a co-author. Each journal has its own EM site, `https://www.editorialmanager.com/<code>/`.

- **Finding a code:** look in an email from `em@editorialmanager.com`, or check the journal's "Submit your article" link.
- **Checking a code:** this prints the journal's name, and prints nothing if the code is wrong.

```bash
curl -sL "https://www.editorialmanager.com/<code>/default2.aspx" | grep -o '<div id="journalName">[^<]*' | sed 's/.*>//'
```

Then save all the codes, comma-separated. The journal codes are not secret, so you set this one yourself:

```bash
gh secret set EM_SITE -R OWNER/REPO --body "safety,simpat"
```

### 4. Have the person enter their secrets

Give them these commands to run in **their own terminal**. Each one asks for the value with hidden input.

```bash
gh secret set EM_USERNAME -R OWNER/REPO
gh secret set EM_PASSWORD -R OWNER/REPO
```

Then set where alerts go:

- **TUPA lab relay:** take the two values from the TUPA Bot key message. The address ends in `/em/notify`, and the key starts with `em1.`. Set both yourself, through standard input:

  ```bash
  printf '%s' '<relay address>' | gh secret set SLACK_RELAY_URL -R OWNER/REPO
  printf '%s' '<em1.… key>' | gh secret set SLACK_RELAY_KEY -R OWNER/REPO
  ```

- **Their own webhook:** the person enters it:

  ```bash
  gh secret set SLACK_WEBHOOK_URL -R OWNER/REPO
  ```

**Only if some journal uses a different username or password,** add one more secret. It holds just the journals that differ; the rest use `EM_USERNAME`/`EM_PASSWORD`. They paste JSON like this:

```bash
gh secret set EM_ACCOUNTS -R OWNER/REPO
# value: {"undsp": {"username": "...", "password": "..."}}
```

Wait until they say they are done. Then check that the names are there (this does not show the values):

```bash
gh secret list -R OWNER/REPO
```

### 5. Optional settings (Variables, not secret)

You set these yourself.

- **English messages and logs:**

  ```bash
  gh variable set NOTIFY_LANG -R OWNER/REPO --body en
  ```

- **Manuscripts to skip,** for example ones already rejected:

  ```bash
  gh variable set EM_IGNORE -R OWNER/REPO --body "ABC-D-26-00123"
  ```

- **No morning table:**

  ```bash
  gh variable set DAILY_SUMMARY -R OWNER/REPO --body off
  ```

### 6. Test, in this order

Run each mode and wait for it to finish before the next:

```bash
gh workflow enable em-tracker.yml -R OWNER/REPO 2>/dev/null || true
gh workflow run em-tracker.yml -R OWNER/REPO -f mode=test-slack
sleep 5; RUN=$(gh run list -R OWNER/REPO --workflow em-tracker.yml -L 1 --json databaseId --jq '.[0].databaseId')
gh run watch "$RUN" -R OWNER/REPO --exit-status; gh run view "$RUN" -R OWNER/REPO --log | tail -n 40
```

1. **`test-slack`:** ask the person whether a test message arrived in Slack.
2. **`dry-run`:** the log should show a "no change" or `[dry-run]` line for every journal, listing its manuscripts. Nothing is sent or saved.
3. **`check`:** a "now tracking" message arrives for each journal.
4. **`summary`** (optional): sends the morning table now, so they can see it.

Then tell the person:

- It now checks every 2 hours and sends the table every morning at 09:05 KST.
- To add a journal later, ask an agent to add its code to `EM_SITE`.

## When something fails

Read the run log first (`gh run view <id> -R OWNER/REPO --log`).

| Log or message | Cause and fix |
|---|---|
| `does not match any records` / "rejected the login" | The username or password is wrong for that journal, and the workflow has turned itself off. The person gets a working username and password (Send Login Details on that journal's EM page) and runs `gh secret set` again, or adds `EM_ACCOUNTS` for that journal. Then `gh workflow enable em-tracker.yml -R OWNER/REPO` and run `dry-run`. |
| `EM_SITE is not an Editorial Manager journal address` | Fix the code with step 3's check. |
| "SLACK_RELAY_KEY is not valid" or "revoked" | The key was mistyped or has been replaced. The person presses "내 키 받기" (Send my key) on the hub page again, or asks the lab admin. Then you set `SLACK_RELAY_KEY` from the new message. |
| "blocked before it reached the relay" / `error code: 1010` | Not a key problem. Cloudflare in front of the relay blocked the request's User-Agent. The current `tracker.py` sends its own User-Agent; a repository made from an older template needs `tracker.py` replaced with the current one from this template. |
| "Slack webhook failed" | The webhook address is wrong or was deleted. Make a new one (README step 2). |
| A timeout, or the author menu does not appear | Run mode `debug`. The step-by-step screenshots appear under the run's Artifacts (`gh run download <id> -R OWNER/REPO -n debug`). They show a logged-in EM page, so look at them locally and do not share them. |
| `Skipped: the Secrets ... are not set yet` | Step 4 is not done yet. |

## Updating a repository made from an older template

If the person already has a tracker repository and asks you to update it, bring two files over from this template's `main`: `tracker.py` and `.github/workflows/em-tracker.yml`. Leave everything else alone: the `state*.json` files hold their history, and their Secrets and Variables stay as they are.

- **Why update:**
  - Repositories made before 2026-12-03 send Python's default User-Agent. The lab relay's Cloudflare blocks it with `403 error code: 1010`, and old versions report that as a revoked key.
  - Newer versions also add several journals, the morning table, and separate "status date updated" alerts.
- **How:**
  1. Clone their repository and copy the two files from this template.
  2. Commit and push.
  3. Pushing a change under `.github/workflows/` needs the `workflow` scope. If the push is refused for that reason, ask the person to run `gh auth refresh -s workflow` in their own terminal, then push again.
  4. Run `test-slack`, then `dry-run`.
- **What carries over:** the old single `state.json` is taken over by the first journal in `EM_SITE` on the next run, so no "now tracking" message is repeated.

## How it works (for reference)

- **The code:** `tracker.py` signs in to each journal in `EM_SITE` with headless Chrome, reads every author-menu folder, and compares the manuscripts with `state.<code>.json`. The workflow commits that file back to the repository.
- **The schedule:** `.github/workflows/em-tracker.yml` runs a check at minute 17 of every second hour, and the morning table at 00:05 UTC (09:05 KST). To change either time, edit the `cron` lines.
- **Cost:** a run takes 1–3 minutes. That stays well inside GitHub's free Actions minutes for a private repository.
