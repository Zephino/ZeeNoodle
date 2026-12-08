# ZeeNoodle

ZeeNoodle is a Discord bot for a 3D printing community. It deletes lacewin-style crypto casino scam images and matching text, then logs the incident in `#bot-incendents`.

## Quick links

- [Quaxly](https://quaxly.com/) — primary hosting
- [Waifly](https://waifly.com/) — fallback hosting

It does **not** treat normal print photos, slicer screenshots, or real filament giveaways as spam.

Current version is in `VERSION` (`xx.xx.xx`).

## What it matches

- Pictures close to the files in `references/` (perceptual hash of **image pixels**, not the filename)
- Narrow text such as `lacewin.com` or crypto-casino bonus wording
- Not generic words like `giveaway` or “this print is EPIC”
- Same image or text posted by one user in **2+ channels** within `CROSSPOST_SECONDS` (default 120): run the spam filters; if they match, delete the copies and log every channel hit
- After deletes: wait 1 minute, warn the user by DM; 5 minutes later arm a **24-hour** auto-kick window; spam again in that window → kick. Delete stats are stored in local `config/stats.db` and backed up to GitHub when the kick window arms

`#bot-incendents` is always ignored. You can ignore more channels with commands.

## Windows start

1. Double-click `start.bat`. You can run it again anytime.
2. It installs Python packages if needed.
3. **Update ZeeNoodle from GitHub first? [y/N]** — optional `git pull` plus pip install, then refresh the bot you already host (new Quaxly zip/redeploy, or restart a local process).
4. **Use Quaxly? [Y/n]**
   - **Y** (default): Discord setup if `.env` is missing, then the Quaxly upload walkthrough.
   - **n**: self-host menu (setup, run on this PC, server steps, or update again).

`start.bat` never asks for a Quaxly password. You log in at [quaxly.com](https://quaxly.com/) in your browser.

## Discord application

Run `python setup.py` or use `start.bat`. A window opens with text boxes.

1. Create an application named **ZeeNoodle** at the [Developer Portal](https://discord.com/developers/applications).
2. Bot tab: copy the token, enable **Message Content Intent**, save.
3. Paste the token and Application ID into the setup window.
4. Click **Save and open invite**, then add the bot to your server.

Invite permissions: View Channels, Send Messages, Manage Messages, Embed Links, Attach Files, Read Message History.

Values are stored in `.env` on your PC only. Do not commit `.env` or upload it to Quaxly. Paste the same keys as secrets in the Quaxly panel.

## Commands

The prefix is set in setup (default `!`). Change it with `zeenoodletrigger`.

Anyone:

- `!help` — list commands

Administrators only:

**Pictures**

- `!picture add` — attach an image to start matching it
- `!picture remove <filename>` — stop matching that image
- `!picture list` — show reference images
- `!picture test` — attach an image to see if it would be deleted (and which reference it matched)

**Ignore list**

- `!ignore add #channel` — stop scanning that channel
- `!ignore remove #channel` — scan that channel again
- `!ignore list` — show ignored channels

**Cleanup**

- `!cleanup last <x>` — scan the last x messages in every public, non-ignored channel and delete any scam messages (max 10 000)
- `!cleanup since <YYYY-MM-DD>` — same scan but starting from a specific date
- `!cleanup here <x>` — same as `last` but scoped to the current channel only
- `!cleanup here` — clean the whole current channel: scam matches, every ZeeNoodle message, and every command or @mention sent to ZeeNoodle
- `!cleanup server` — the same full clean as `cleanup here`, in every public, non-ignored channel, but only messages from the last 24 hours

**Other**

- `!zeenoodletrigger <new>` — change the command prefix
- `!backup` — save pictures and ignore list (GitHub if you configured **your** remote)
- `!restore` or `!pull` — restore from that backup
- `!hostlink` — DMs you the hosting panel URL (set `HOST_URL` in `.env`)
- `!update` — check GitHub for a newer version and apply it; restarts automatically
- `!update manual` — wipe code files (keeps `.env`, `references/`, ignore list), stop the bot so you can upload/extract a zip and click Start
- `!stats` — DM you delete stats for all users (text + private HTML file)
- `!stats @user` — DM you delete stats for one user (text + private HTML file)
- `!notify on` / `!notify off` — opt in/out of DMs whenever a scam message is deleted (persists across restarts)
- `!kicklist clear @user` — remove a user from the auto-kick list once (tracked; spam again restarts the cycle)
- `!kickwindow` / `!kickwindow <hours>` — show or set the auto-kick window (saved to `.env`)
- `!memory` — show current RAM use, soft/hard limits, and uptime

## Hosting on Quaxly

[Quaxly](https://quaxly.com/) keeps the bot online 24/7. Free tier: 3 bots, 512 MB RAM, 1 GB disk.

1. Run `start.bat` and accept Quaxly, or run `python deploy.py`.
2. Upload `dist/zeenoodle-quaxly.zip` (no `.env`) or connect **your** GitHub repo.
3. Set secrets in the Quaxly panel. Start command: `python run.py`.
4. If Quaxly shows a volume path, set `DATA_DIR` so pictures survive deploys.
5. Click Start or Deploy, then stay on the logs. The first install can take several minutes. Wait for `ZeeNoodle logged in as ...` before you leave.

## Hosting on Waifly

[Waifly](https://waifly.com/) is the fallback when Quaxly nodes are full. Run `start.bat` and choose Waifly, or run `python deploy.py --waifly`.

1. Create a Python server named ZeeNoodle.
2. Upload `dist/zeenoodle-quaxly.zip` on the Files tab, then Unarchive.
3. Upload your local `.env` into the same folder as `bot.py`.
4. Leave `DATA_DIR` blank in `.env` unless Waifly gives you a separate volume path (unusual).
5. Confirm Startup Command 1 is `pip install -r requirements.txt` and Command 2 is `python run.py`.
6. Open Console and click **Start**. The bot stays offline until you do this.
7. Stay on Console. `pip install` can take several minutes. Do not click Start again.
8. Wait until you see `ZeeNoodle logged in as ...`. That line means login finished.

Waifly suspends free servers that stay offline for 3 days. `run.py` restarts the bot after crashes so it stays online. To stop the bot on purpose, use the panel **Stop** button or `!update manual`.

## GitHub backup (optional)

Leave `GITHUB_REMOTE` and `GITHUB_TOKEN` blank unless the repo is yours. Downloaders must not inherit someone else’s URL.

If both are set, `backup` and picture/ignore changes can push to that repo. Random Discord members cannot push. Seeing a public repo is not write access.

## Environment keys

See `.env.example`. Typical keys:

| Key | Purpose |
|---|---|
| `DISCORD_TOKEN` | Bot token |
| `INCIDENT_CHANNEL_ID` | Staff log channel |
| `COMMAND_PREFIX` | Command trigger (not `/`) |
| `HASH_DISTANCE` | Image match tightness (default `10`) |
| `CROSSPOST_SECONDS` | Window for same-content multi-channel spam checks (default `120`) |
| `KICK_WINDOW_HOURS` | Auto-kick window after warning arms (default `24`). Also settable with `!kickwindow` |
| `DATA_DIR` | Optional persistent folder. **Waifly: leave blank.** Quaxly: set to the volume path if the panel shows one, so pictures/config/stats survive redeploys |
| `GITHUB_REMOTE` | Your repo URL only |
| `GITHUB_TOKEN` | Your personal access token only |
| `GITHUB_BRANCH` | Branch for backup data — use `data`, not `main` (default `data`) |
| `HOST_URL` | Your hosting panel URL (sent via DM by `!hostlink`) |
| `UPDATE_REPO` | Raw GitHub URL to pull updates from (default: official repo) |
| `MEM_SOFT_LIMIT_MB` | RAM (MB) at which unused heap is freed (default `200`) |
| `MEM_HARD_LIMIT_MB` | RAM (MB) at which the bot restarts itself (default `260`) |

## Self-host

```text
python -m pip install -r requirements.txt
python setup.py
python run.py
```

`run.py` restarts the bot after crashes. Use `python bot.py` if you want a single run with no restarts.

Keep the process running (this PC, Task Scheduler, or systemd on a server).

## License

Use and change this for your own Discord server. Do not use it to run or spread scams.
