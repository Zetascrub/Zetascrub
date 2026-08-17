<div align="center">

```text
███████╗███████╗████████╗ █████╗ ███████╗ ██████╗██████╗ ██╗   ██╗██████╗
╚══███╔╝██╔════╝╚══██╔══╝██╔══██╗██╔════╝██╔════╝██╔══██╗██║   ██║██╔══██╗
  ███╔╝ █████╗     ██║   ███████║███████╗██║     ██████╔╝██║   ██║██████╔╝
 ███╔╝  ██╔══╝     ██║   ██╔══██║╚════██║██║     ██╔══██╗██║   ██║██╔══██╗
███████╗███████╗   ██║   ██║  ██║███████║╚██████╗██║  ██║╚██████╔╝██████╔╝
╚══════╝╚══════╝   ╚═╝   ╚═╝  ╚═╝╚══════╝ ╚═════╝╚═╝  ╚═╝ ╚═════╝ ╚═════╝
```

### Penetration Tester · Security Tool Builder · Hardware Enthusiast

`[ UK BASED ]` `[ OFFENSIVE SECURITY ]` `[ PHYSICAL + DIGITAL ]`

</div>

---

```console
root@github:~# whoami
Zetascrub
```

I'm a **Cybersecurity Consultant and Penetration Tester** focused on finding the gap between how security controls are designed and how they behave when somebody actively tries to break them.

My work covers infrastructure, web applications, wireless networks, cloud environments and physical security.

I build tools to automate the repetitive parts of penetration testing without trying to automate away the judgement of the person performing it.

```console
root@github:~# cat specialisms.txt
```

```text
[+] Infrastructure penetration testing
[+] Web application security
[+] Wireless security assessments
[+] Physical security assessments
[+] Active Directory and Windows security
[+] Cloud security reviews
[+] RFID and access-control testing
[+] LoRa / mesh radio and covert exfiltration channels
[+] Social engineering
[+] AI and LLM security testing
[+] Reconnaissance and reporting automation
```

---

## `./featured-projects`

### [`Ghostwire`](https://github.com/Zetascrub/Ghostwire)

A pocket network and radio scout for the M5Stack Cardputer ADV — a field companion for authorised security work, not a laptop replacement.

```text
Cardputer ADV
   ├── Wi-Fi / BLE / mesh scouting
   ├── connected-network recon
   ├── SD-backed evidence capture
   └── on-screen "Familiar" that reacts to what the deck finds
```

Current release: **Ghostwire 0.6.0**. Built to help you notice changes in the field, not to pretend a handheld replaces an assessment suite.

---

### [`Digipet`](https://github.com/Zetascrub/Digipet)

A virtual pet that lives entirely on an ESP32-S3. No app, no account, no cloud — just a touchscreen and a companion built from its own procedurally generated genome.

```text
ESP32-S3 companion firmware
   └── genome generated at runtime
         └── egg → creature → animation
               └── nothing borrowed, nothing cloud-based
```

Takes cues from Digivice-era hardware pets, but every creature, egg and animation is generated on-device. Not everything I build needs a CVE attached to it.

---

### [`LoraX`](https://github.com/Zetascrub/LoraX)

LoRa Xtract — a demonstration tool for airgap data exfiltration over Meshtastic LoRa mesh radio.

```text
[Victim machine] --(Meshtastic)--> [Solar relay] --(LoRa RF)--> [Attacker node]
```

No internet, Wi-Fi or Bluetooth involved. Built for security talks and authorised engagements — not for use against systems you don't own or have explicit written permission to test.

---

### [`Sift`](https://github.com/Zetascrub/Flockit)

An adaptive penetration-testing framework designed to take an assessment from scope through reconnaissance, scanning, correlation and reporting.

```yaml
capabilities:
  scanning:
    - internal infrastructure
    - external infrastructure
    - web targets
    - adaptive nmap escalation

  analysis:
    - deterministic CVE matching
    - cross-host finding correlation
    - service and version analysis
    - optional AI-assisted context

  extensibility:
    - plugin-based architecture
    - quarantined AI-generated plugins
    - manual approval workflow

  reporting:
    - ranked findings
    - markdown reports
    - csv exports
    - optional pdf generation
```

The aim is not simply to run more tools.

The aim is to turn raw assessment data into something structured, reviewable and useful.

---

### [`BurpSendToLLM`](https://github.com/Zetascrub/BurpSendToLLM)

A Burp Suite extension that sends HTTP requests to a local or remote LLM for additional analysis during web application testing.

```text
Right-click request
        │
        ├── Analyse request
        ├── Review security headers
        ├── Suggest hidden parameters
        ├── Identify potential vulnerabilities
        └── Generate candidate payloads
```

Supports OpenAI-compatible endpoints, including locally hosted models through platforms such as Ollama.

---

### [`NTDS-Report`](https://github.com/Zetascrub/NTDS-Report)

A lightweight reporting utility for producing useful statistics from cracked NTLM hashes and optional NTDS dumps.

```console
$ python3 ntds_report.py cracked.txt ntds.dmp
```

Useful for turning password-cracking output into measurable assessment evidence, including cracked-password statistics and overall cracking percentage.

---

### [`CyberCoyote`](https://github.com/Zetascrub/CyberCoyote)

An experimental command-line assistant that combines penetration-testing commands with locally hosted LLM analysis.

```text
command
   └── output
         └── LLM analysis
               └── suggested next action
                     └── session log
```

Designed to explore how language models can help interpret command output, preserve assessment context and suggest potential next steps.

---

## `./operator-toolkit`

<div align="center">

![Python](https://img.shields.io/badge/Python-0d1117?style=for-the-badge\&logo=python\&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-0d1117?style=for-the-badge\&logo=powershell\&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-0d1117?style=for-the-badge\&logo=gnubash\&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-0d1117?style=for-the-badge\&logo=linux\&logoColor=white)
![Kali Linux](https://img.shields.io/badge/Kali-0d1117?style=for-the-badge\&logo=kalilinux\&logoColor=white)

</div>

```python
toolkit = {
    "frameworks": [
        "Exegol",
        "Metasploit",
        "Impacket",
        "BloodHound",
    ],
    "recon": [
        "Nmap",
        "Masscan",
        "Gobuster",
        "Dirsearch",
        "Kismet",
    ],
    "web": [
        "Burp Suite",
        "OWASP ZAP",
    ],
    "analysis": [
        "Wireshark",
        "Nessus",
        "Prowler",
        "Scout Suite",
    ],
    "firmware": [
        "ESP-IDF",
        "PlatformIO",
        "Meshtastic",
    ],
}
```

---

## `./hardware`

```text
Wi-Fi Pineapple MK7     Wi-Fi Pineapple Pager
Flipper Zero            Proxmark3 RDV4
Chameleon Ultra         Bash Bunny
Shark Jack              Malduino
RTL-SDR                 ESP32
M5Stack Cardputer ADV   Raspberry Pi
LoRa / Meshtastic       Custom assessment devices
```

I’m particularly interested in combining specialist devices into practical assessment workflows rather than carrying an electronics shop into every engagement.

Current areas of experimentation include:

* Portable wireless reconnaissance
* RFID and NFC security
* USB attack platforms
* Embedded security tools
* LoRa and off-grid communications
* Physical-security assessment kits
* Local AI-assisted testing workflows

---

## `./current-operations`

```text
[*] Developing adaptive penetration-testing workflows
[*] Improving reconnaissance and reporting automation
[*] Researching AI and LLM attack surfaces
[*] Experimenting with portable security hardware
[*] Refining wireless and physical assessment methods
[*] Building tools around real consultancy problems
[*] Automating tasks that deserve automation
```

---

## `./methodology`

```mermaid
flowchart LR
    A[Observe] --> B[Enumerate]
    B --> C[Validate]
    C --> D[Exploit]
    D --> E[Demonstrate Impact]
    E --> F[Explain the Fix]
```

```text
A vulnerability rarely exists in isolation.

Weak configuration
        +
Excessive trust
        +
Unexpected access
        +
Human behaviour
        =
A meaningful attack path
```

The goal of an assessment is not merely to prove that something is vulnerable.

It is to explain:

* What can be reached
* What can be trusted
* What can be abused
* How weaknesses interact
* What should be fixed first

---

## `./side-quests`

When I’m away from an assessment, I’m usually:

```text
> running Dungeons & Dragons campaigns
> writing fantasy settings and adventures
> playing RPGs and space-themed games
> experimenting with radios and drones
> building embedded hardware projects
> turning cyber incidents into tabletop scenarios
```

I apparently enjoy both creating elaborate security problems and creating elaborate fantasy problems.

---

## `./connect`

<div align="center">

[![GitHub](https://img.shields.io/badge/GitHub-Zetascrub-0d1117?style=for-the-badge\&logo=github\&logoColor=white)](https://github.com/Zetascrub)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Thomas_O'Donnell-0d1117?style=for-the-badge\&logo=linkedin\&logoColor=white)](https://www.linkedin.com/in/thomas-o-donnell-858a525b/)

</div>

---

<div align="center">

```text
┌───────────────────────────────────────────────────────────────┐
│ Security rarely fails because of one spectacular mistake.    │
│ It fails when several reasonable decisions interact badly.   │
└───────────────────────────────────────────────────────────────┘
```

</div>
