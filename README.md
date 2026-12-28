<h1 align="center">Hey, I'm Carlos 👋</h1>
<p align="center">
  <b>IT Field Support Engineer</b> · I automate the IT work nobody wants to do by hand
</p>

<p align="center">
  <a href="https://w0x64.github.io"><img src="https://img.shields.io/badge/Portfolio-w0x64.github.io-3ddc97?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/carlos-cardona-019542276"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
</p>

---

### 🧑‍💻 About me

- 🛠️ 8 years in IT: service desk → business systems → field engineering
- ⚙️ Currently deploying client infrastructure and building automation for an IT support team
- 🎓 **CompTIA A+ · Network+ · Security+** ([verify](https://cp.certmetrics.com/comptia/en/public/transcript/0JBR9JSKMF14QJWF))
- 🔁 Motto: *if I do it twice, I automate it*
- 🗣️ English and conversational Spanish
- 📡 Hardware tinkerer: I learn how wireless, RFID and Bluetooth tech works (Flipper Zero, HackRF, Raspberry Pi) so I can secure it, always on my own gear

### 🚀 Things I've built

| Project | What it does | Stack |
|---|---|---|
| **[windows-environment-assessment](https://github.com/w0x64/windows-environment-assessment)** ⭐ | PowerShell toolkit to document an unfamiliar Windows environment end to end, plus optional authorized subnet discovery. **Open source** | PowerShell |
| **IT Ops Dashboard** | Turns new-hire and offboarding tickets into finished provisioning docs, with a live view of the ticket queue. 80+ releases. | Python · FastAPI · Zendesk API |
| **Offboarding Console** | Records everything a leaver had across seven admin systems, batch look-ups, guided removal with per-system confirmation, HR's 17-step checklist and a full audit trail. Now a Mac app with a native sign-in helper and a manager overview | Browser automation · Swift · M365 · Okta |
| **Onboarding Console** | New-hire tickets → step-by-step account setup: checks the username and rehire status first, fills the workflow form, posts and reads back the ticket note; each step locked until the last is confirmed | Browser automation · AD · Okta |
| **Equipment Return Tracker** | Client laptop returns and new-hire shipments: one-press sync, photo check-in that reads the serial, shipping labels a person finalizes, each teammate's own sign-in via a native helper; caught 10 returned laptops still assigned | Swift · macOS app · Zendesk |
| **Badge Console** | Badge photos → verified access-control records, with a dry run first and read-back verification; pairs a whole stack of badge photos at once | AI vision · Browser automation |
| **Door & Access Console** | Interactive map of 137 access-control devices from the integrator's drawings, with field-walk checks, vendor service and cost tracking, and AI answers from its own records | Access control · AI vision |
| **Team Ticket Board** | Shared live queue view with team claims, flags and notes, plus AI triage | Zendesk API · Claude |
| **Late Order Book** | Executive dashboard where one threshold drives every number, so it can't be misquoted | Dashboards · KPI design |
| **Laptop Build Timing Analysis** | Device log → build timeline; found a reboot collision and cut a build from 1h 51m to ~1h 20m | RMM logs · Root cause |
| **Chrome Side Panel for Tickets** | Playbooks, past fixes and reply templates beside every ticket; zero added API calls | JavaScript · Chrome extension |
| **In the Field** | Proved a door-station fault wasn't the network, found a stuck job blocking months of backups, cut alert noise from ~14,000 to under 1,000 | Troubleshooting · Cabling |
| **Auditing My Own Tools** | Read-only review of all 24 tools I'd built: ~100 issues found, 13 high severity, all but nine fixed the same day with an undo note for each | QA · Security review |
| **Print Queue Repair** | Two-step stuck-print-job fix: a read-only check, then clear one job only (dry run by default, refuses if the job changed) | PowerShell · Remote management |
| **Showroom Signage Panel** | One page to check the showroom TVs and drag a video onto any of them | JavaScript |
| **Local Media Converter** | Personal tool I use at work: H.264, trim, GIFs, frame grabs, audio and batch HEIC conversion, all in the browser so files never leave the computer | JavaScript · WebCodecs |
| **Home Watch** *(in progress)* | Home network sensor: new-device and ARP-spoofing alerts, honeypot tripwires, weekly port audit of my own devices, hardening checklist | Linux · Docker · nmap |
| **Control Board** | One page to health-check and restart my local dashboards; fixed commands only, localhost only | Python · launchd |
| **AI Agent Skills for IT** | Packaged agent workflows: onboarding/offboarding end to end, and screen recording → written SOP | Claude · Python |
| **Ticket Round-Robin** | Took over a teammate's auto-assigner and hardened it: staged rollout, 5-per-cycle cap, write log, 18 tests | Node.js · Zendesk API |
| **Reporting Deck Automation** | BI dashboard → validated 45-slide PowerPoint report; a week and a half of work down to ~20 minutes | Python · PowerPoint |
| **[tabscroll.lua](https://github.com/w0x64/tabscroll)** ⭐ | Mouse-wheel tab switching on Chrome's tab strip for macOS. **Open source** | Lua · Hammerspoon |
| **[python-toolkit](https://github.com/w0x64/python-toolkit)** ⭐ | Small single-purpose scripts for everyday IT/desktop tasks. **Open source** | Python |

<sub>Most of these are work tools, so the code is private; <b>windows-environment-assessment</b>, <b>tabscroll</b> and <b>python-toolkit</b> are open source. Write-ups are on <a href="https://w0x64.github.io">my site</a>.</sub>

### 🏬 Earlier work · retail & warehouse IT (2018–2023)

Started on the service desk, earned two promotions within a year, and the company later created a Business Systems Analyst role for me.

| Project | What it does | Stack |
|---|---|---|
| **Store Register Configuration** | Escalation point for register setup: versioned screen configs (v31 → v60) and universal change files any store could run | POS · XML |
| **Warehouse SQL Playbook** | Query library for orders stuck between store and warehouse systems; cleared 180+ failed purchase orders, every change rolled back until checked | SQL Server · T-SQL |
| **Warehouse & Retail Systems** | 20+ procedures: label printing, scanner fleet staging, EDI vendor onboarding and payments, release QA, server mapping | SQL · SOPs |
| **Keeping the Stores and DCs Running** | Day-to-day support across the DCs and stores: warehouse system and RF scanners, label and network printers, time clocks (built, rolled out and supported register clock-in at every store), POS and merchandising, signage, call-center phones, AD | Retail POS · Warehouse systems |

> *Shout-out to the best boss I've ever had. He saw more in me than I did, and everything I build still carries what he taught me.* — Thank you TM!

### 🧰 Toolbox

![Microsoft 365](https://img.shields.io/badge/Microsoft_365-D83B01?style=flat-square&logo=microsoft&logoColor=white)
![Azure](https://img.shields.io/badge/Azure_/_Entra-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![Okta](https://img.shields.io/badge/Okta-007DC1?style=flat-square&logo=okta&logoColor=white)
![Active Directory](https://img.shields.io/badge/Active_Directory-0078D6?style=flat-square&logo=windows&logoColor=white)
![Cisco](https://img.shields.io/badge/Cisco_/_Meraki-1BA0D7?style=flat-square&logo=cisco&logoColor=white)
![Zendesk](https://img.shields.io/badge/Zendesk-03363D?style=flat-square&logo=zendesk&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Lua](https://img.shields.io/badge/Lua-2C2D72?style=flat-square&logo=lua&logoColor=white)
![macOS](https://img.shields.io/badge/macOS-000000?style=flat-square&logo=apple&logoColor=white)
![Linux](https://img.shields.io/badge/Ubuntu-E95420?style=flat-square&logo=ubuntu&logoColor=white)

---

<p align="center"><i>When I'm not working on tech: time with my wife and son 🏡, working on my cars 🔧, trail running and hiking 🥾, and crime &amp; tech podcasts 🎧</i></p>
