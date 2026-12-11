# 👁️‍🗨️ Rinnegan — Bounty Programs Watcher

> _"The eye that sees everything."_

Rinnegan is a **bounty program watcher** built for hackers & bug hunters.
It monitors top bug bounty platforms and alerts you when **new programs** appear — so you can be the first to strike ⚡

---

## 🔥 Features

- Monitors **multiple platforms**:
  - **HackerOne**
  - **Bugcrowd**
  - **Intigriti**
  - **YesWeHack**
  - **Federacy**
  - **Lissy93/bug-bounties** (Platform + Independent programs, via YAML)
- Detects **newly added programs** in real-time
- Detects **scope additions** on existing programs (`🔁 New Scope Added`)
- Sends alerts to **Telegram** (Discord optional)
- Hacker-style HTML alerts with program names, bounty ranges, types (VDP/RDP), and scopes
- Snapshot system to avoid duplicate notifications
- Fully configurable via environment variables (no secrets hardcoded)

---

## 📦 Data Sources

| Source | Format | Repo |
|--------|--------|------|
| HackerOne | JSON | `pianomanx/bounty-targets-data` |
| Bugcrowd | JSON | `pianomanx/bounty-targets-data` |
| Intigriti | JSON | `pianomanx/bounty-targets-data` |
| YesWeHack | JSON | `pianomanx/bounty-targets-data` |
| Federacy | JSON | `pianomanx/bounty-targets-data` |
| Domains / Wildcards | TXT | `pianomanx/bounty-targets-data` |
| Platform Programs | YAML | `Lissy93/bug-bounties` |
| Independent Programs | YAML | `Lissy93/bug-bounties` |

> ℹ️ The original `arkadiyt/bounty-targets-data` repository has been removed.
> Rinnegan now uses an actively maintained fork with identical structure.

---

## ⚙️ Installation

```bash
git clone https://github.com/indra-031/Rinnegan.git
cd Rinnegan
pip install -r requirements.txt
```

If you prefer an isolated environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

---

## 🔐 Configuration (`.env`)

Rinnegan reads secrets from environment variables. Create a `.env` file next to `rinnegan.py`:

```env
# ── Telegram (required) ─────────────────────────
TELEGRAM_TOKEN="123456:ABC-DEF..."
TELEGRAM_CHAT_ID="-1001234567890"

# Optional: if your Telegram group uses topics
TELEGRAM_MESSAGE_THREAD_ID="42"

# ── Discord (optional) ──────────────────────────
DISCORD_WEBHOOK_URL="https://discord.com/api/webhooks/..."
```

Make sure `.env` is **never committed** (it's already listed in `.gitignore`).

Alternatively, export the variables in your shell:

```bash
export TELEGRAM_TOKEN="123456:ABC-DEF..."
export TELEGRAM_CHAT_ID="-1001234567890"
export TELEGRAM_MESSAGE_THREAD_ID="42"
export DISCORD_WEBHOOK_URL="https://discord.com/api/webhooks/..."
```

---

## 🚀 Usage

```bash
# Preview what would be sent — nothing is posted
python rinnegan.py --dry-run

# Send alerts to Telegram (and Discord if configured)
python rinnegan.py

# Debug mode — verbose logging
python rinnegan.py --verbose

# Only watch HackerOne (useful for debugging)
python rinnegan.py --just-hackerone
```

On first run, no alerts are sent — Rinnegan saves a snapshot to `data/prev.json`.
From then on, only **new programs** and **newly-added scope items** trigger alerts.

---

## 🛰️ Example Alert

```
🚨 New Program Detected 🚨

🕷 HackerOne: 2
🐞 Bugcrowd: 1

━━━━━━━━━━━━━━━━━━━━━━

🎯 Tesla Motors
🔗 Platform: HackerOne
💰 Bounty: $500 – $10000
🛡️ VDP: ❌ NO
🔐 RDP: ✅ YES
📂 Scope: domain 4, wildcard 2, subdomain 8
━━━━━━━━━━━━━━━━━━━━━━

🔁 New Scope Added — 🎯 Stripe VDP
🔗 Platform: HackerOne
💰 Bounty: —
🛡️ VDP: ✅ YES
🔐 RDP: ✅ YES
🔁 Change: New scope items: 3 — api.stripe.com, dashboard.stripe.com, status.stripe.com
📂 Scope: domain 2, subdomain 5
━━━━━━━━━━━━━━━━━━━━━━
```

---

## 🧠 Automation (Cron)

Run Rinnegan every hour on Linux:

```bash
crontab -e
```

Add:

```cron
0 * * * * /usr/bin/python3 /opt/rinnegan/rinnegan.py >> /opt/rinnegan/rinnegan.log 2>&1
```

If you use a virtualenv, point cron to that interpreter:

```cron
0 * * * * /opt/rinnegan/.venv/bin/python /opt/rinnegan/rinnegan.py >> /opt/rinnegan/rinnegan.log 2>&1
```

> ⚠️ `cron` runs with a minimal `PATH` / `HOME`. If `.env` isn't picked up,
> either hard-code `EnvironmentFile` (systemd) or load it in your cron command.

### Systemd (preferred over cron)

`/etc/systemd/system/rinnegan.service`:

```ini
[Unit]
Description=Rinnegan — Bounty Program Watcher
After=network-online.target
Wants=network-online.target

[Service]
Type=oneshot
WorkingDirectory=/opt/rinnegan
EnvironmentFile=/opt/rinnegan/.env
ExecStart=/usr/bin/python3 /opt/rinnegan/rinnegan.py

[Install]
WantedBy=multi-user.target
```

`/etc/systemd/system/rinnegan.timer`:

```ini
[Unit]
Description=Run Rinnegan hourly

[Timer]
OnBootSec=5min
OnUnitActiveSec=1h
Persistent=true

[Install]
WantedBy=timers.target
```

Enable:

```bash
sudo systemctl enable --now rinnegan.timer
sudo journalctl -u rinnegan -f
```

---

## 🕶️ Hacker Notes

- **First blood matters.** Speed + accuracy = impact.
- Always test with `--dry-run` while tuning alert templates — avoid spamming your groups.
- If Telegram refuses messages, check:
  - Token validity (via `https://api.telegram.org/bot<TOKEN>/getMe`)
  - Chat ID correctness (get it from `@userinfobot` or `@getidsbot`)
  - Bot permissions — the bot must be **admin** in the target channel/group, or have privacy mode disabled via **@BotFather → /setprivacy**
- Keep tokens secure:
  - Use a `.env` file (already in `.gitignore`)
  - Or store secrets in CI/CD environment variables
  - **Never commit tokens publicly**
- Snapshot file (`data/prev.json`) is the source of truth for diffing. If you delete it, the next run will consider every program "new".

---

## 🛡️ Security & Etiquette

- Respect platforms' **Terms of Service**.
- Prefer official APIs when available.
- Don't abuse frequency — keep requests polite, rate-limited, and cached.
- Use responsibly and follow each program's **disclosure policy**.
- This tool helps **discover** programs — what you do next is your responsibility.

---

## 🗂️ Project Structure

```
rinnegan/
├── rinnegan.py            # main script
├── requirements.txt       # dependencies
├── .env                   # secrets (NOT committed)
├── .gitignore
└── data/
    └── prev.json          # snapshot of last-seen programs
```

---

## 🧪 Troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `ModuleNotFoundError: yaml` | PyYAML missing | `pip install pyyaml` |
| `Telegram send failed with status 400` | Invalid chat/thread ID | Verify `TELEGRAM_CHAT_ID` and `TELEGRAM_MESSAGE_THREAD_ID` |
| `Telegram send failed with status 403` | Bot not admin / no permission | Promote bot to admin, or disable privacy mode |
| `429 Too Many Requests` | Rate limit | Rinnegan retries automatically with backoff |
| `Content at ... was not JSON` | Fork moved / file renamed | Update `BASE_RAW` in `rinnegan.py` |
| No new programs ever detected | `data/prev.json` missing → first run baseline | Run once, then subsequent runs will diff |
| Alerts contain "No new programs" only | Snapshot from last run already current | Normal — nothing new |

---

## 🧑‍💻 Author

Built with ⚡ by **Indra**

> _"The world shall know pain — but first, it shall know bugs."_
