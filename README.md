# Nmap Trainer

A local, offline practice sandbox for learning Nmap. No real scans are ever run — everything is simulated in the browser.

## How to use
- Open `index.html` in your browser (or double-click `Launch Nmap Trainer.bat` on Windows).
- Click **Learn Next Command** to get a lesson: the command, an explanation of what it does, and why you'd use it.
- Type the command yourself into the terminal prompt and press Enter.
- Get it right → a realistic simulated scan result prints out.
- Get it wrong → try again, or click **Show Command** for a hint.

## Features
- **35 lessons** total:
  - **Lessons 1–30 — core Nmap:** scan types (`-sS`, `-sT`, `-sU`), discovery (`-sn`, `-Pn`), port specs (`-p`, `-p-`, `-F`, `--top-ports`), detection (`-sV`, `-O`, `-A`), scripting (`-sC`, `--script vuln`), timing (`-T0`–`-T4`), evasion (`-D`, `-f`), output formats (`-oN`, `-oX`), and more.
  - **Lessons 31–35 — Exploit Recon toolkit:** the tools pentesters reach for right after Nmap finds something — `smb-vuln-ms17-010` (EternalBlue check), `vulners` (NSE CVE lookup), `ftp-anon` (anonymous-login check), `searchsploit` (Nmap version → Exploit-DB), and Metasploit's `db_nmap` (scan straight into the MSF database). These identify/confirm issues only — no payloads are ever run, real or simulated.
- **Progress bar + dots** — click any dot to jump straight to that lesson.
- **Cheat Sheet** button — see all 35 commands and your completion status at a glance.
- **Random Order** toggle — shuffle instead of going 1→35.
- **Resume where you left off** — closing mid-lesson and reopening the app picks the same lesson back up.
- Progress is saved automatically in the browser (`localStorage`) — closing and reopening keeps your place.

## Files
- `index.html` — the whole app (self-contained, no install/server needed)
- `Launch Nmap Trainer.bat` — Windows shortcut that opens `index.html` in your default browser

Everything runs 100% locally in your browser — no network requests, no data sent anywhere.

## Running it

Clone the repo and open `index.html` directly in any browser — no build step, no server,
no dependencies:

```bash
git clone https://github.com/ReaperTheRooster/nmap-training.git
cd nmap-training
```

Then just double-click `index.html` (or `Launch Nmap Trainer.bat` on Windows).
