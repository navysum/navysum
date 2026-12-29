# Hi, I'm Craig 👋

### Cybersecurity · Software Engineering · AI Systems · Electronics

Third-year **Computer Science with Cyber Security** student at **City, University of London**. I build apps whose access control holds up against someone trying to break it, then test them the way an attacker would. I also run my own systems, build with AI, and solder my own boards.

I'm particularly interested in roles involving:

**Cybersecurity Engineering · Software Engineering · AI/Automation · Infrastructure**

📂 **[See what I'm building →](https://navysum-site.ataidecraig.workers.dev)** — project pages with live demos on sample data, a map of my homelab, and write-ups on how each one was built.

[![Portfolio](https://img.shields.io/badge/Portfolio-navysum-07182d?style=for-the-badge&logo=astro&logoColor=c5e0ff)](https://navysum-site.ataidecraig.workers.dev)

---

## 👨‍💻 What I'm doing right now

- 🐝 Building **Hive**, a native iPhone, iPad and Mac app to talk to my AI agents and see my whole day
- 🤖 Running **Hermes**, the agent setup behind it, on a Mac mini at home. The public write-up and demo is **[Pantheon](https://github.com/navysum/pantheon)**
- 🔌 Building **Atlas**, an ESP32 desk companion: C++ firmware, a host test suite, and boards I solder and check myself
- 📱 Shipping apps with React Native, Swift and SwiftUI, including one on the App Store
- 🧩 Maintaining **Notion Suite**, my Obsidian plugin: version 1.11 came out on 28 December
- 🛡 Testing access control and secure application design: Row Level Security, fuzzing and attacker-style test suites
- 🔭 Cyber PATH: OSINT and threat intelligence research

---

# ⭐ Featured Projects

## Atlas 🔒

**A desk companion on an ESP32: a small screen and a pixel character that show what my agents and my Mac are doing.**

**C++ · ESP32 · Bluetooth · Host test suite**

I write the firmware, solder the boards and check them with a multimeter before anything gets power. The firmware's real screen code is compiled and tested on a Mac, so every page and gesture is checked without touching the board.

### Engineering highlights

- 🔒 Private values never reach the screen while the privacy cover is on
- 📲 Phone link accepts a pairing only inside a short window, with a rotating passkey, and drops unauthenticated connections within five seconds
- 🧪 Page and gesture audits that fail on old code and pass on the fix
- 🖥 Nineteen host test suites that compile the real screen code, with the address and undefined-behaviour sanitisers on
- 💾 Full flash read-back before every flash, after finding out what someone with the board and a cable could read from it

## Hive 🔒

**One app to talk to my agents and see the whole day. It replaced three chat apps, my old phone app and the dashboard behind it.**

**Swift · SwiftUI · Python · SQLite**

A native SwiftUI app for iPhone, iPad and Mac, backed by a small Python server on my Mac mini. It replaced the Telegram and Discord chats I used before, and my Life Operating System dashboard is now part of it.

### Engineering highlights

- ✋ Approvals that show exactly what an agent is about to run, with allow once, for the session, always, or no
- 🔀 Hand-offs between agents, each with a usage budget
- 🔔 One alert endpoint that removes duplicates, ranks them and sends a push notification
- 📴 Works with no signal: everyday changes wait on the phone, go out in order, and carry an id so a resend is recognised
- ⌚ Reads a fitness strap over Bluetooth and estimates sleep stages on the phone
- 🧪 A fake agent that misbehaves on cue (asks for approval, fails, hands off, goes quiet) so every interface state can be tested
- ✅ More than 2,300 server tests, with a fake agent and a fake copy of the portal to test against

## Hermes 🔒

**My self-hosted AI infrastructure: model routing, scheduled jobs and connected services, with monitoring to keep an eye on all of it.**

**Python · Bash · macOS · launchd · Ollama**

An always-on agent with a cloud model as the main one and a local Ollama model as the fallback. It moved from a Linux server to a Mac mini at home in October, and one gateway now serves every agent profile.

The live setup is private. **[Pantheon](https://github.com/navysum/pantheon)** is the part I can show: the design, the decisions, what broke, and a demo you can run on made-up data.

[![Repository](https://img.shields.io/badge/GitHub-Pantheon-181717?style=for-the-badge&logo=github)](https://github.com/navysum/pantheon)

### Engineering highlights

- 🔒 Isolated profiles, each with its own credentials, skills, scheduled jobs and memory
- 🧱 Agents that don't need the machine itself run in containers, where my secrets don't exist
- ♻️ Idempotent scheduled jobs: a re-run or an overlap never posts twice
- 🩺 Layered self-healing, with a nightly AI review whose proposed actions are checked against a hard whitelist before anything runs
- 🗂 A shared memory with a quote and a source for every fact, [tested against prompt injection](https://navysum-site.ataidecraig.workers.dev/logs/testing-my-own-filter/)

## [Parables](https://apps.apple.com/gb/app/parables/id6816707525) · on the App Store

**One saying a day, your own reflection, a quiet journaling practice.**

[![App Store](https://img.shields.io/badge/App_Store-Parables-0D96F6?style=for-the-badge&logo=appstore&logoColor=white)](https://apps.apple.com/gb/app/parables/id6816707525)

**React Native · Expo · TypeScript · Supabase · SwiftUI · WidgetKit**

One saying a day from a library of 689 across seventeen traditions (Zen, Stoic, Taoist, Celtic, African and more). You write what it means to you before seeing the traditional meaning, and it's kept in a private journal. Runs on **iOS, Android, Web and Apple Watch**, in English, French and Spanish.

### Engineering highlights

- 📴 Offline-first: everything saves on the device immediately, with optional account sync
- 🔑 Passwordless sign-in with emailed one-time codes (Supabase)
- 🔐 PostgreSQL Row Level Security and a journal lock with Face ID, Touch ID or passcode
- ⌚ Standalone Apple Watch app in SwiftUI, plus iPhone and Android widgets
- 🧪 Fuzz tests (damaged data, 13 time zones, sync) and Playwright end-to-end stress tests

## [StreakMates](https://github.com/navysum/StreakMates)

**A social habit tracker built around accountability with friends.**

[![Repository](https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge&logo=github)](https://github.com/navysum/StreakMates)
[![Live App](https://img.shields.io/badge/Live-App-000000?style=for-the-badge&logo=vercel)](https://streak-mates.vercel.app)

**React Native · Expo · TypeScript · Supabase · PostgreSQL**

Private and shared habits, groups, realtime activity, leaderboards, offline check-ins and cross-platform deployment across **iOS, Android and Web**.

### Engineering highlights

- 🔐 PostgreSQL **Row Level Security** for database-level authorisation
- 🧪 Security attack suite testing access from multiple user roles
- 📴 Offline-first architecture with queued and replayed check-ins
- 🔑 Google OAuth with PKCE
- 📊 Fairness-aware leaderboard algorithms
- ✅ Automated unit, security and browser testing

[View the code →](https://github.com/navysum/StreakMates)

## [Notion Suite](https://github.com/navysum/notion-suite)

**Notion-style databases for Obsidian, kept as plain markdown.** In Obsidian's community plugin directory.

[![Repository](https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge&logo=github)](https://github.com/navysum/notion-suite)

**TypeScript · Obsidian · esbuild · Fuzzing**

Ten views over a folder of notes, from tables and boards to a calendar, a timeline and a map, with relations, rollups, formulas, charts and undo. Every row is still a plain markdown file.

### Engineering highlights

- 🧪 831 tests in CI, run in three time zones, plus a fuzzing suite that throws hostile input at every parser, view and chart
- 🚫 No `eval` and no network access without an opt-in, both enforced by build-failing tests
- 🔬 One command checks the plugin inside a real Obsidian on a throwaway vault
- 🔁 Releases reproduce byte-for-byte from the committed source

---

# 🚀 Projects

| Project | Description | Technologies |
|---|---|---|
| **Atlas** 🔒 | ESP32 desk companion that shows what my agents and Mac are doing | C++ · ESP32 · Bluetooth |
| **Hive** 🔒 | Native iPhone, iPad and Mac app for my agents and my day | Swift · SwiftUI · Python · SQLite |
| **Hermes** 🔒 | Self-hosted agent infrastructure with a local-model fallback, scheduled jobs and self-healing | Python · Bash · macOS · launchd · Ollama |
| [**Pantheon**](https://github.com/navysum/pantheon) | How my agent setup works and what broke, with a demo on made-up data | Python |
| [**Parables**](https://apps.apple.com/gb/app/parables/id6816707525) | A daily saying to reflect on, with widgets and an Apple Watch app. On the App Store | React Native · Expo · TypeScript · Supabase · SwiftUI |
| [**StreakMates**](https://github.com/navysum/StreakMates) | Social habit tracking and accountability platform | React Native · Expo · TypeScript · Supabase · PostgreSQL |
| [**Notion Suite**](https://github.com/navysum/notion-suite) | Notion-style databases for Obsidian, as plain markdown | TypeScript · Obsidian · esbuild |
| **Life Operating System** 🔒 | Personal dashboard and iPhone app, backed by an Obsidian vault. Now part of Hive | React · TypeScript · Capacitor · Python · SwiftUI |
| [**SoccerBet AI**](https://github.com/navysum/Sports-Betting-Analysis) | Football match models and Monte Carlo simulation (inactive: data subscription ended) | Python · FastAPI · XGBoost · React |
| [**FGH-FPS**](https://github.com/navysum/FGH-FPS) | Multiplayer first-person shooter, A-Level Computer Science project | Unity · C# · Photon |

> 🔒 Some projects remain private while they are actively being developed.

---

# 🧠 Technical Skills

### Software Engineering

- Cross-platform and native application development (React Native, SwiftUI)
- REST API integration
- Authentication and authorisation
- Offline-first application design
- Database design
- Testing, fuzzing and debugging
- Git-based development workflows and CI

### Cybersecurity

- Defensive security and secure application design
- Access-control design and PostgreSQL Row Level Security
- Attacker-style security testing and fuzzing
- Prompt-injection defence and sandboxing for AI agents
- OSINT and threat intelligence research
- Network analysis, Linux security and log analysis
- CTF and lab environments

### AI & Automation

- AI agent infrastructure and approval flows
- Multi-agent workflows and LLM integrations
- Local models (Ollama)
- Scheduled, idempotent workflows
- Monitoring and research automation

### Infrastructure & Electronics

- Self-hosted services on a Mac mini (launchd) and Linux
- Docker
- Deployment and monitoring
- ESP32 firmware in C++ with host-side tests
- Soldering and multimeter-checked builds

---

# 🛠 Tech Stack

### Languages

![Python](https://img.shields.io/badge/Python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Swift](https://img.shields.io/badge/Swift-F05138?style=for-the-badge&logo=swift&logoColor=white)

### Application Development

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![React Native](https://img.shields.io/badge/React_Native-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Expo](https://img.shields.io/badge/Expo-000020?style=for-the-badge&logo=expo&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![SwiftUI](https://img.shields.io/badge/SwiftUI-0D96F6?style=for-the-badge&logo=swift&logoColor=white)
![Astro](https://img.shields.io/badge/Astro-BC52EE?style=for-the-badge&logo=astro&logoColor=white)

### Infrastructure & Security

![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Kali Linux](https://img.shields.io/badge/Kali_Linux-557C94?style=for-the-badge&logo=kali-linux&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-121011?style=for-the-badge&logo=gnu-bash&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white)
![macOS](https://img.shields.io/badge/macOS-000000?style=for-the-badge&logo=apple&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white)

### Data & Databases

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)

### Tools

![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![Obsidian](https://img.shields.io/badge/Obsidian-7C3AED?style=for-the-badge&logo=obsidian&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)

---

# 📊 GitHub Activity

![Craig's GitHub Stats](./profile/stats.svg)

![Top Languages](./profile/top-langs.svg)

---

# 🤝 Connect

[![Portfolio](https://img.shields.io/badge/Portfolio-navysum-07182d?style=for-the-badge&logo=astro&logoColor=c5e0ff)](https://navysum-site.ataidecraig.workers.dev)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Craig_Ataide-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/craigataide/)
[![GitHub](https://img.shields.io/badge/GitHub-navysum-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/navysum)
