# BIG-IP Virtual Lab – v1.0.1

An independent, open-source browser learning lab for network engineers studying BIG-IP administration (CAB1–CAB5), LTM and introductory DNS/GSLB. **No real appliance, license, server, or traffic is required.**

Open `index.html` locally or serve this repository through GitHub Pages. All configuration and lab completion stay in your browser using localStorage. Export a JSON configuration backup before clearing browser data. Never use production IPs, credentials or secrets.

## Features

- Distinct charcoal/red console theme, inline original line icons, collapsible navigation groups, location breadcrumbs, live device/sync status, compact tables and Basic/Advanced object forms.

- Dashboard, system settings, simulated license/provisioning and software/management configuration.
- CRUD for interfaces, VLANs, Self IPs, routes, nodes, monitors, pools, profiles, persistence, iRules, virtual servers and DNS/GSLB objects, including reference validation.
- Live traffic model with Round Robin, Ratio Member, Least Connections Member, persistence, backend availability, SNAT and simulated connection statistics.
- Network Map, DNS A-record resolution with pool/member selection and regional availability, one HA pair with trust, sync and failover state.
- Local configuration archive/restore and JSON import/export.
- Educational subset of TMSH; shared state between terminal and graphical forms.
- Four fault injection scenarios, event log, 17 guided labs and 22 original practice questions.

## Run / test

Open `index.html` in a modern browser; no dependencies or build required. For automated model tests:
```sh
node --test tests/core.test.js
```
For a local web server: `python -m http.server 8080`, then open http://localhost:8080.

## Deploy to Pages

In repository Settings → Pages select GitHub Actions as the source. The included workflow tests the model and deploys static assets on pushes to main. Alternatively publish from main / root using branch-based Pages.

## Limitations

This is a custom educational model, not TMOS, an emulator, an official exam, or an exact F5 UI reproduction. It does not access network devices, send actual packets/DNS queries, enforce access policies, provision licenses, execute Tcl/iRules, perform TLS cryptography, simulate a routing table, replicate independent HA appliances, validate real software upgrade paths or create real UCS archives. Its network model expects two available VLANs for proxy traffic. Health checks are state flags, not protocol probes. DNS supports a basic A-record model (round robin and global availability), not DNSSEC or authoritative DNS infrastructure. HA uses a shared configuration and peer snapshot; controlled failover blocks unsynced changes. TMSH supports a small explicitly documented subset with simplified list output and no shell execution. The UI uses English technical terminology; instructions and quizzes are in English. Use official documentation and actual VE labs for production skills.

## Official references

- [F5 Certified Administrator overview](https://support.education.f5.com/hc/en-us/articles/37607208476059)
- [F5 Education Services](https://education.f5.com/)
- [TMSH reference](https://clouddocs.f5.com/cli/tmsh-reference/latest/)

BIG-IP and F5 are trademarks of their respective owner. This project is not affiliated with, sponsored by, or endorsed by F5. All practice content is original.

MIT License. Contributions welcome.
