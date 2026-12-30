<p align="center">
  <img src="https://raw.githubusercontent.com/dominicferri/dominicferri/main/assets/banner.svg" width="100%" alt="Support, Systems Administration, AI Agent Engineering">
</p>

## Support

My day job is support and systems administration. These tools came out of that work, and they are the ones I have made public.

| Public support tools | What it does | Built with |
|---|---|---|
| [mactriage](https://github.com/dominicferri/mactriage) | A read-only command-line tool for Mac support work. It reads the crash reports, panic records, unified log and live state that macOS already keeps, then gives one list of problems sorted by severity, with a next step for each | Rust |
| [JamfSecurityAudit](https://github.com/dominicferri/JamfSecurityAudit) | Checks one Mac for 30 common security gaps in Jamf-managed Macs. It changes nothing and writes a private HTML report | JavaScript for Automation |
| [office-license-removal](https://github.com/dominicferri/office-license-removal) | A Rust replacement for the postinstall script in Microsoft's Office for Mac License Removal Tool 2.7. It runs as a native app, as a terminal UI or from the command line | Rust |
| [Dasypus](https://github.com/dominicferri/Dasypus) | A native cleanup app for Macs with Apple silicon. It shows where the space on the startup disk goes. It finds caches, leftover installers, large old files and build folders, and moves only what you review to the Trash. Homebrew items and the uv cache are the two exceptions, because their own tools remove them and you cannot put them back | Rust |
| [CUPS webui](https://github.com/dominicferri/cups-web-interface) | macOS 27 removed the CUPS web page at localhost:631, the place to manage printers and print queues in a browser. This is PaperCut's open-source replacement, packaged for the Mac. It is an unofficial packaging, not published or supported by PaperCut | Go, TypeScript |

These came out of the same work and are private, so they have no links.

| Private support tools | What it does | Built with |
|---|---|---|
| azure-graph-gui | One double-click file that opens a form in Terminal for Entra ID help-desk tasks. You type a username, pick an action such as a phone change, an MFA re-register or a new passkey, and check a preview. The change then runs through Microsoft Graph and leaves an audit line | Shell, Microsoft Graph |
| User offboarding | A PowerShell script disables each Active Directory account on its scheduled date. It saves the account's groups first, then removes them. An Apps Script then suspends the Google account, signs out every session and takes the user off the shared drives. When it runs out of time, it picks up where it stopped | PowerShell, Google Apps Script |
| PathifyScreenCloud | Pulls the approved events from Pathify, keeps the ones inside the signage window and publishes them as event feeds to ScreenCloud | Python, JavaScript, Docker |
| pdf2gform | Turns flat PDF forms that cannot be filled in into Google Forms. Two programs share one Rust parser, one through Apps Script and one through the Forms API, so both build the same questions | Rust, Apps Script, Google Forms API |
| USBInstaller | Keeps ten software installers current on a Mac and syncs them to the IT USB drives. It downloads over HTTPS only, checks each installer's code signature and uses a pairing step, so the wrong computer cannot sync to a drive | Python, shell |
| ShuttleGPS | Rebuilt a shuttle's route files from the schedule PDF and the old route CSV. It adds a point at least every 20 m and checks each route against OpenStreetMap and two separate routing engines | Python |

## Systems administration and security

These repositories are private, so the tables have no links.

| Systems and security tools | What it does | Built with |
|---|---|---|
| Rustoraptor | VM manager for Apple Silicon with three engines behind one library. It runs no background daemons and has a native app | Rust, Swift |
| IP Intel | Checks an address against 14 threat-intelligence sources and gives one verdict. A source that fails is never counted as clean | Rust |
| MetaScope | File metadata and forensic inspection in a terminal UI and a native app. Everything stays on the machine | Rust |
| nab | Wi-Fi and home network diagnostics in a terminal UI | Rust |
| Red-ARTEX | A penetration-testing platform. Agents plan the work and run the tools, under an operator's allow and deny lists. It runs inside a lab that can reach only the hosts I let out. A finding counts as verified only when the proof is in the response. Built on the open-source ARTEX | Go, Next.js, PostgreSQL |

The first three rows below are my work on a teaching cyber range.

| Security lab work | What it does | Built with |
|---|---|---|
| Malware Analysis Lab | Three blue-team labs, run in order. Each one has a replica of a real campaign under fake names, a fixed evidence set and a scored grader. The last lab has no attacker at all, so students judge the alert tools instead | Python, Sigma, YARA |
| Student lab kits | Scripts that give each student in a course a VM of their own, with accounts and a WireGuard peer. The exfiltration lab runs one shared instructor C2 and a firewall-isolated Windows victim for each student | Shell, Python, Proxmox VE |
| Range operator tools | Nine Rust tools that log logins and WireGuard sessions, check the HAProxy and Docker setups, mail each Wazuh alert and run a daily CVE scan. The set also has the VPN gateway manager and a generator for the topology docs | Rust, Python, Wazuh, Zabbix |
| Cyber Research Project | Studies how real attackers move through a system, and how AI agents decide whether a website's own text lets them test it. Visitor input never reaches a real shell | TypeScript, Python, PostgreSQL |

## AI agent engineering

### How an agent is kept in bounds

```mermaid
flowchart TD
  A["Agent asks to run a command"] --> H{"A hook reads it first"}
  H -->|"Deletes files"| D["A dialog asks me"]
  H -->|"Force push"| X["Refused"]
  H -->|"Anything else"| R["Command runs"]
  D -->|"I approve"| R
  R -->|"Needs an API key"| V["Locked vault asks me to unlock"]
  R -->|"Something goes wrong"| L["Mistakes log"]
  L -->|"Third time"| P["Rule that every agent loads"]
```

A rule in a file can be ignored, so hooks run before a tool call. A shell command that deletes files opens a dialog first, and a guard refuses a force push. API keys stay in an encrypted vault. When an agent needs a key and the vault is locked, I get the unlock popup. When something still goes wrong, it goes into a mistakes log. A mistake that shows up three times becomes a rule that every agent loads.

### Projects

These repositories are private too, so the table has no links.

| Project | What it does | Built with |
|---|---|---|
| Agent Wrangler | Desktop app that runs several coding agents at once, each in its own folder. Every permission request lands in one inbox, and each agent can get a token or dollar budget | TypeScript, Claude Agent SDK, Codex CLI |
| orange-mcp | MCP server that gives agents seven bounded analytics tools with provenance files. A Rust server owns the protocol and the limits, and a short-lived Python worker does the statistics | Rust, Python, Orange |
| Nucifraga | Shared memory MCP server for coding agents. Several agents read and write one store, so what one agent learns carries to the next and across sessions | Rust |
| Multi-model broadcast | Sends one prompt to 17 models from 6 providers in parallel, each with its own timeout. The answers land side by side in one file | Shell |
| UI-Test-Mac | Runs a program on a terminal that no window shows and sends it a script of steps. It captures the screen as an image, as text and as data | Rust |
| token-vault | GPG vault for API keys that unlocks with Touch ID or the Mac password. When an agent needs a key and the vault is locked, I get the unlock popup | Rust, shell, GPG |
| docrag | Turns PDFs, Office files and images into Markdown and JSON and checks every page on its own. It indexes the result for cited retrieval on the local machine | Python, Docling, LanceDB |
| mflux-mcp | MCP server for local image generation with Flux and Z-Image on Apple Silicon | Python, MLX |
| git-understand | Turns a repository's structure and git history into diagrams and charts | Rust |
| Log readers | Read-only scanner and MCP server for the Loki log store in my homelab | Rust |
| Product and stock finder | Finds the lowest verified price across more than 40 US retailers and six pharmacies. It checks the winning page again live and never buys or logs in | Rust |
| whisper-transcribe | Drag-and-drop transcription and summary on macOS with the large-v3 model | whisper.cpp, shell |
| AdvisingGrid | Degree planner for students and advisors. A student picks majors and drags courses into semesters. The planner refuses any placement that breaks a catalog rule and shows the reason | TypeScript, React, Python, Cloudflare Workers |
| AdvisingGrid for macOS | The same planner as an offline Mac app. It is one Rust binary that shows the built planner in a WebKit window, so it runs with no network connection | Rust, WebKit |

This is UI-Test-Mac, one of the private projects in the table above, testing the calculator bc. It runs bc on a terminal that no window shows, types 6*7 and waits until 42 is on the screen. Then it quits and prints what the screen held at the end, so the result can be read as text.

<p align="center"><img src="https://raw.githubusercontent.com/dominicferri/dominicferri/main/assets/demo.gif" alt="Terminal demo: UI-Test-Mac runs the calculator bc on a hidden terminal, types 6*7, waits for 42 and reports PASS with the final screen." width="720"></p>

## What I work with

<p>
  <a href="https://skillicons.dev"><img src="https://skillicons.dev/icons?i=apple,windows,linux,rust,py,bash,powershell,swift,go,js,ts,docker,postgres,nginx,cloudflare,git,github&perline=9" alt="Apple, Windows, Linux, Rust, Python, Bash, PowerShell, Swift, Go, JavaScript, TypeScript, Docker, PostgreSQL, nginx, Cloudflare, Git, GitHub"></a>
</p>
