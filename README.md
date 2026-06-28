# 🛡️ SOC Study Hub · Complete Learning System

<p align="center">
  <img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&weight=700&size=30&pause=1000&color=F7C948&center=true&vCenter=true&width=700&lines=🔐+Security+Operations+Center;🚨+Threat+Detection+%26+Response;📊+SIEM+%7C+EDR+%7C+SOAR;⚡+HomeLab+Corp+%7C+30-Day+Plan;🎯+Job+Ready+in+30+Days!" alt="Typing SVG" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/SOC-Analyst-blue?style=for-the-badge&logo=datadog&logoColor=white" />
  <img src="https://img.shields.io/badge/SIEM-Wazuh%20%7C%20Splunk-orange?style=for-the-badge&logo=elastic&logoColor=white" />
  <img src="https://img.shields.io/badge/Certifications-Security%2B%20%7C%20ISC2%20CC-brightgreen?style=for-the-badge&logo=isc2&logoColor=white" />
  <img src="https://img.shields.io/badge/Status-🚀%2030--Day%20Plan-red?style=for-the-badge&logo=rocket&logoColor=white" />
</p>

---

## 📖 Table of Contents

- [🧠 What is a SOC?](#-what-is-a-soc)
- [🏗️ SOC Models](#️-soc-models)
- [👥 People · Process · Technology](#-people--process--technology)
- [🎯 SOC Roles](#-soc-roles)
- [🔍 SOC Analyst Deep Dive](#-soc-analyst-deep-dive)
- [📡 SIEM & Analyst Relationship](#-siem--analyst-relationship)
- [📚 Terminology Glossary](#-terminology-glossary)
- [🏠 My HomeLab Setup](#-my-homelab-setup)
- [📊 My Current Progress](#-my-current-progress)
- [🗓️ 30-Day Roadmap to Job Ready](#️-30-day-roadmap-to-job-ready)
- [🔗 Resources](#-resources)

---

## 🧠 What is a SOC?

> 💡 *"A Security Operation Center (SOC) is the **nerve center** of an organization's cybersecurity defense."*

A **SOC** is a facility where the information security team continuously **monitors**, **analyzes**, and **defends** the organization's assets. The primary mission:

🎯 **Detect** · **Analyze** · **Respond** · **Recover**

```mermaid
graph LR
    A[📡 Data Sources] --> B[🔍 SIEM]
    B --> C[🚨 Alerts]
    C --> D[👨‍💻 SOC Analyst]
    D --> E{🕵️ Threat?}
    E -->|✅ Yes| F[⚡ Incident Response]
    E -->|❌ No| G[📝 False Positive]
    F --> H[🔒 Contain & Remediate]
    H --> I[📋 Report & Learn]
    G --> I
```

---

## 🏗️ SOC Models

| # | 📌 Model | 🔥 Description | ✅ Best For |
|---|---------|----------------|------------|
| 1 | **🏢 In-House SOC** | Full internal team with dedicated facility | Large enterprises with significant budget |
| 2 | **☁️ Virtual SOC** | Remote/distributed team from various locations | Cost-conscious organizations |
| 3 | **🤝 Co-Managed SOC** | Internal staff + external MSSP partnership | Hybrid approach, mid-size companies |
| 4 | **👑 Command SOC** | Oversees multiple smaller SOCs across regions | Telecom, defense, global enterprises |

```mermaid
graph TD
    subgraph "🏗️ SOC Models Comparison"
        A[In-House SOC] -->|🏢 Full Control| B[💰 High Budget Required]
        C[Virtual SOC] -->|☁️ Remote Workforce| D[💸 Cost Effective]
        E[Co-Managed SOC] -->|🤝 Partnership| F[🔄 MSSP + Internal]
        G[Command SOC] -->|👑 Oversight| H[🌍 Global Scale]
    end
```

---

## 👥 People · Process · Technology

> 🔗 *"The golden triangle of SOC success — all three must work in harmony."*

### 👤 People
A strong SOC team requires highly trained personnel who are familiar with security alerts and attack scenarios. Because attack types are constantly changing, you need team members who can:
- 🎯 Easily adapt to new attack types
- 🔍 Conduct thorough research
- 🧠 Think like an attacker
- 📊 Communicate effectively under pressure

### 📋 Processes
To further develop your SOC structure, you need to align it with security requirements:
- 📜 **NIST** (National Institute of Standards and Technology)
- 💳 **PCI-DSS** (Payment Card Industry Data Security Standard)
- 🏥 **HIPAA** (Health Insurance Portability and Accountability Act)
- 🌐 **ISO 27001** (Information Security Management)

> ⚠️ *All processes require extreme standardization of actions to ensure nothing is left out.*

### 💻 Technology

| Category | Tools | Purpose |
|----------|-------|---------|
| **Detection** | SIEM (Wazuh, Splunk), IDS/IPS | 🚨 Alert generation and correlation |
| **Response** | EDR, SOAR | ⚡ Automated remediation and orchestration |
| **Analysis** | Threat Intel, Sandbox, Wireshark | 🔍 Investigate IOCs and malware behavior |
| **Testing** | Kali Linux, Nmap, Burp Suite | 🧪 Validate security controls |

---

## 🎯 SOC Roles

| Role | Level | Responsibilities | Skills Required |
|------|-------|------------------|-----------------|
| 🟢 **SOC Analyst** | L1/L2/L3 | Alert triage, initial investigation, escalation | SIEM, log analysis, networking |
| 🔴 **Incident Responder** | Mid-Senior | Threat detection, breach assessment, containment | Forensics, malware analysis, IR |
| 🟣 **Threat Hunter** | Senior | Proactive threat seeking, APT detection | Advanced analytics, TTP knowledge |
| 🔵 **Security Engineer** | Mid-Senior | Build/maintain SIEM/SOAR, security infrastructure | Scripting, system administration |
| 🟠 **SOC Manager** | Leadership | Budget, strategy, staffing, operations | Leadership, communication, planning |

### 📊 Role Hierarchy

```mermaid
graph TD
    A[👑 SOC Manager] --> B[🔵 Security Engineer]
    A --> C[🟣 Threat Hunter]
    C --> D[🔴 Incident Responder]
    D --> E[🟢 SOC Analyst L3]
    E --> F[🟢 SOC Analyst L2]
    F --> G[🟢 SOC Analyst L1]
```

---

## 🔍 SOC Analyst Deep Dive

### Who is a SOC Analyst?

> 🥇 *"The **first line of defense** — investigating threats and escalating when needed."*

A SOC Analyst is the first person to investigate threats to a system. If the situation demands it, they escalate incidents to their supervisors so they can mitigate threats. The SOC Analyst plays an important role on the SOC team because they are the first person to respond to a threat.

### ✅ Advantages of Being a SOC Analyst

| Advantage | Why It Matters |
|-----------|----------------|
| 🎯 **Variety** | Different incidents every day — no two days are the same |
| 🧩 **Problem-Solving** | Like being a digital detective solving puzzles |
| 📈 **Career Growth** | Clear progression path from L1 to L3 and beyond |
| 💡 **Continuous Learning** | Always evolving with new threats and technologies |
| 🌍 **High Demand** | Cybersecurity skills are in huge demand globally |

> 💭 *"Even though the operating systems and security products you use will be the same, the job will feel less monotonous because you will be analyzing different incidents."*

### 📅 A Day in the Life of a SOC Analyst

```mermaid
graph LR
    A[☕ Morning] --> B[📊 Review SIEM Dashboard]
    B --> C[🚨 Triage New Alerts]
    C --> D[🔍 Investigate with EDR/Logs]
    D --> E{🕵️ Threat?}
    E -->|Yes| F[⚡ Escalate/Respond]
    E -->|No| G[📝 Document False Positive]
    F --> H[📋 Write Report]
    G --> H
    H --> I[🔄 Review & Repeat]
```

### 🛠️ Essential Skills

| Skill | Why It Matters | What to Learn |
|-------|----------------|---------------|
| **🖥️ Operating Systems** | Know what "normal" looks like on Windows/Linux | Windows Event Logs, Linux Syslog, processes, services |
| **🌐 Networking** | Investigate malicious IPs, URLs, data leaks | TCP/IP, DNS, HTTP, network protocols |
| **🧪 Malware Analysis** | Understand malicious software behavior, C2 communication | Static/dynamic analysis, sandboxing |
| **📊 SIEM Proficiency** | Navigate alerts, queries, and dashboards | Search queries, correlation rules, dashboards |
| **📝 Log Analysis** | Spot anomalies in massive datasets | Regex, log parsing, pattern recognition |
| **🔍 Threat Intelligence** | Understand attacker TTPs | MITRE ATT&CK, IoCs, threat feeds |

---

## 📡 SIEM & Analyst Relationship

### What is SIEM?

> 🔍 *"Security Information and Event Management — the **central brain** of SOC operations."*

SIEM is a security solution that combines security information and event management, which involves real-time logging of events in an environment. The ultimate purpose of event logging is to **detect security threats**.

### Key Functions of SIEM

- 📥 **Real-time log collection** from various sources
- 🧮 **Data normalization** and correlation
- 🚨 **Alert generation** based on rules and thresholds
- 📊 **Dashboard and reporting** for visibility
- 🔍 **Search and investigation** capabilities

### Popular SIEM Solutions

| Tool | Vendor | Key Features | My Experience |
|------|--------|--------------|---------------|
| **Splunk** | Splunk | Powerful search, flexible licensing | ✅ Built dashboards, SPL queries |
| **Wazuh** | Open Source | Free, extensible, great for labs | ✅ Deployed, tuned rules, ingested logs |
| **QRadar** | IBM | Strong correlation engine | 📖 Learning |
| **Elastic Stack** | Elastic | Open-source, highly customizable | 📖 Exploring |

### How Analysts Use SIEM

```mermaid
graph TD
    A[📡 Log Sources] --> B[🔧 SIEM Rules]
    B --> C[🚨 Alert Created]
    C --> D[👨‍💻 Analyst Takes Ownership]
    D --> E[🔍 Investigate Using EDR/Logs/Threat Intel]
    E --> F{Real Threat?}
    F -->|✅ Yes| G[⚡ Escalate to Incident Responder]
    F -->|❌ No| H[📝 Mark as False Positive]
    H --> I[📤 Provide Feedback to SIEM Team]
    I --> J[🔧 Optimize Rule]
```

### 💡 Pro Tip: Handling False Positives

> A good SOC analyst would be able to identify false positives and provide feedback to the team, thereby contributing to the efficiency of the SOC team.

**Example:**
If a user searches using `https://www.google.com/search?q=sql+union+usage` and an alert is created because the keyword "union" is included in the URL, this is likely a false positive. Share these anomalies with the SIEM team to optimize the alerting process.

---

## 📚 Terminology Glossary

| Term | Definition |
|------|------------|
| **SIEM** | Security Information and Event Management |
| **EDR** | Endpoint Detection and Response |
| **SOAR** | Security Orchestration, Automation, and Response |
| **MSSP** | Managed Security Service Provider |
| **IOC** | Indicator of Compromise |
| **TTP** | Tactics, Techniques, and Procedures |
| **APT** | Advanced Persistent Threat |
| **C2 (C&C)** | Command and Control infrastructure |
| **NIST** | National Institute of Standards and Technology |
| **PCI-DSS** | Payment Card Industry Data Security Standard |
| **HIPAA** | Health Insurance Portability and Accountability Act |
| **IDS/IPS** | Intrusion Detection/Prevention System |
| **Phishing** | Social engineering attack via email |
| **Ransomware** | Malware that encrypts files and demands payment |
| **DDoS** | Distributed Denial of Service attack |
| **Zero-Day** | Attack exploiting unknown vulnerabilities |
| **Kerberos** | Network authentication protocol used in Active Directory |
| **LDAP** | Lightweight Directory Access Protocol |

---

## 🏠 My HomeLab Setup

### HomeLab Corp - Enterprise SOC Simulation

> 🏢 *"Building a complete SOC environment from scratch to understand every component."*

**Stack:** Windows Server 2022 · Ubuntu Server · Kali Linux · Wazuh · Splunk · Wireshark · Active Directory · VirtualBox

```mermaid
graph TD
    subgraph "🌐 HomeLab Corp Network"
        A[🖥️ DCO1 - Windows Server 2022] -->|DNS/DHCP/AD| B[👥 Domain Controller]
        C[🌐 WEBO1 - Ubuntu Server] -->|Web Server| D[📡 Logs to SIEM]
        E[🐧 KALIO1 - Kali Linux] -->|Attack Machine| F[💻 Wazuh Agent]
        G[📊 Wazuh Server] -->|SIEM| H[📈 Splunk]
        I[🔍 Wireshark] -->|Packet Capture| J[📁 Network Analysis]
    end
```

### ✅ What I've Built

| Component | Details | Status |
|-----------|---------|--------|
| **Active Directory** | homecorp.local, 7 accounts, 3 security groups, OU hierarchy, GPO hardening | ✅ Complete |
| **DNS/DHCP** | Fully configured Windows Server services | ✅ Complete |
| **Wazuh SIEM** | Deployed across 3 nodes, custom detection rules, tuned thresholds | ✅ Complete |
| **Splunk** | Threat dashboards, SPL queries, brute-force/port-scan detection | ✅ Complete |
| **Attack Simulations** | Nmap, Hydra, ARP spoof, Gobuster, Nikto from KALIO1 | ✅ 50+ completed |
| **Wireshark Forensics** | SYN scans, ARP poisoning, DNS exfiltration, TLS anomalies | ✅ Complete |
| **TryHackMe Labs** | SOC Level 1 Path, AD attacks, Kerberoasting, BloodHound | ✅ 50+ labs |

---

## 📊 My Current Progress

### Certifications

| Certification | Status | Year |
|---------------|--------|------|
| 🎓 **ISC2 Certified in Cybersecurity (CC)** | ✅ Achieved | 2026 |
| 🔒 **CompTIA Security+ (SY0-701)** | ✅ Achieved | 2026 |
| 📚 **Google Cybersecurity Professional Certificate** | ✅ Achieved | 2025 |
| 🎯 **TryHackMe — SOC Level 1 Path** | ✅ 50+ Labs | 2025 |
| 🎯 **Azure Fundamentals (AZ-900)** | 📖 In Progress | 2026 |

### Knowledge Progress

```mermaid
pie title SOC Knowledge Progress
    "SOC Fundamentals" : 85
    "SIEM (Wazuh/Splunk)" : 70
    "Alert Triage" : 60
    "Incident Response" : 50
    "Threat Hunting" : 35
    "To Learn" : 20
```

### Skills Matrix

| Skill Area | Level | Progress |
|------------|-------|----------|
| SIEM & Monitoring | 🟢 Advanced | ████████░░ 80% |
| Threat Detection | 🟢 Proficient | ███████░░░ 70% |
| Network Analysis | 🟢 Proficient | ███████░░░ 70% |
| Active Directory | 🟢 Proficient | ████████░░ 80% |
| Security Tools | 🟡 Intermediate | ██████░░░░ 60% |
| Incident Response | 🟡 Intermediate | █████░░░░░ 50% |
| Compliance & GRC | 🟡 Intermediate | █████░░░░░ 50% |
| Cloud Security | 🟠 Beginner | ███░░░░░░░ 30% |
| Threat Hunting | 🟠 Beginner | ███░░░░░░░ 30% |

---

## 🗓️ 30-Day Roadmap to Job Ready

> 🎯 *"From HomeLab to Job Offer — a structured plan to land your first SOC role."*

### Week 1: Solidify the Foundations (Days 1-7)

**Goal:** Refresh core theory and align lab documentation with industry best practices.

| Day | Focus Area | Task | Status |
|-----|------------|------|--------|
| 1-2 | 📚 Review Core Concepts | Create Cheat Sheet (OSI, CIA, Attacks, Ports) | ⬜ |
| 3-4 | 🖥️ Windows Event Logs | Deep dive: Security, System, Application logs | ⬜ |
| 5-7 | 📝 Repurpose Home Lab | Write 1 Professional Incident Report from your lab | ⬜ |

### Week 2: Specialize on Key Skills (Days 8-14)

**Goal:** Build "deep" skills that make you stand out.

| Day | Focus Area | Task | Status |
|-----|------------|------|--------|
| 8-10 | 📊 SIEM Queries | Write 10 Advanced Splunk/Wazuh Queries | ⬜ |
| 11-13 | 🎣 Phishing Analysis | Complete a Phishing Analysis Lab on LetsDefend/CyberDefenders | ⬜ |
| 14 | ✍️ Write Blog Post | Publish Short Analysis on LinkedIn/Twitter | ⬜ |

### Week 3: Practice the Interview (Days 15-21)

**Goal:** Get comfortable answering questions in a structured way.

| Day | Focus Area | Task | Status |
|-----|------------|------|--------|
| 15-17 | 🗣️ Interview Questions | Write Answers to 20 Common SOC Interview Questions | ⬜ |
| 18-19 | 👥 Peer Review | Conduct a Mock Interview (Discord community) | ⬜ |
| 20-21 | 📧 Apply | Apply to 10 Tier 1 SOC Jobs | ⬜ |

### Week 4: Final Polish & Go (Days 22-30)

**Goal:** Ensure you are presenting yourself as a professional candidate.

| Day | Focus Area | Task | Status |
|-----|------------|------|--------|
| 22-24 | 🎯 Prepare "Case Study" | Refine Top Incident Report for 5-Minute Interview Walk-through | ⬜ |
| 25-27 | 🔄 Lateral Movement Lab | Simulate & Investigate with BloodHound/Mimikatz | ⬜ |
| 28-30 | 🚀 Apply & Network | Apply to 10 More Jobs & Connect with Hiring Managers | ⬜ |

---

## 🎯 Detailed Daily Tracker

| Date | Day | Topic | Activity | Completed | Notes |
|------|-----|-------|----------|-----------|-------|
| Day 1 | Day 1 | OSI Model | Review & create cheat sheet | ⬜ | |
| Day 2 | Day 2 | CIA Triad & Attacks | Review & create cheat sheet | ⬜ | |
| Day 3 | Day 3 | Windows Logs | Security/System/App log analysis | ⬜ | |
| Day 4 | Day 4 | Windows Logs | Practice with Event Viewer | ⬜ | |
| Day 5 | Day 5 | Incident Report | Start writing lab incident report | ⬜ | |
| Day 6 | Day 6 | Incident Report | Add IOCs & timeline | ⬜ | |
| Day 7 | Day 7 | Incident Report | Final review & publish to GitHub | ⬜ | |
| Day 8 | Day 8 | Splunk Queries | Basic searches & time ranges | ⬜ | |
| Day 9 | Day 9 | Splunk Queries | Advanced SPL & stats commands | ⬜ | |
| Day 10 | Day 10 | Splunk Queries | Dashboard creation | ⬜ | |
| Day 11 | Day 11 | Phishing Analysis | Identify email headers & IOCs | ⬜ | |
| Day 12 | Day 12 | Phishing Analysis | URL & attachment analysis | ⬜ | |
| Day 13 | Day 13 | Phishing Analysis | Write investigation report | ⬜ | |
| Day 14 | Day 14 | Blog Post | Publish analysis on LinkedIn | ⬜ | |
| Day 15 | Day 15 | Interview Prep | Research common questions | ⬜ | |
| Day 16 | Day 16 | Interview Prep | Write STAR answers | ⬜ | |
| Day 17 | Day 17 | Interview Prep | Practice out loud | ⬜ | |
| Day 18 | Day 18 | Mock Interview | Find partner, practice | ⬜ | |
| Day 19 | Day 19 | Mock Interview | Record & review | ⬜ | |
| Day 20 | Day 20 | Apply | Customize resume, apply to 5 jobs | ⬜ | |
| Day 21 | Day 21 | Apply | Apply to 5 more jobs | ⬜ | |
| Day 22 | Day 22 | Case Study | Select best incident report | ⬜ | |
| Day 23 | Day 23 | Case Study | Refine & format | ⬜ | |
| Day 24 | Day 24 | Case Study | Practice 5-minute walkthrough | ⬜ | |
| Day 25 | Day 25 | Lateral Movement | BloodHound setup & usage | ⬜ | |
| Day 26 | Day 26 | Lateral Movement | Mimikatz simulation | ⬜ | |
| Day 27 | Day 27 | Lateral Movement | Investigate in SIEM | ⬜ | |
| Day 28 | Day 28 | Apply | Apply to 5 jobs | ⬜ | |
| Day 29 | Day 29 | Network | Connect with hiring managers | ⬜ | |
| Day 30 | Day 30 | Review | Plan next steps & celebrate | ⬜ | |

---

## 🛠️ Job Application Tracker

| Company | Role | Date Applied | Status | Notes |
|---------|------|--------------|--------|-------|
| | | | | |
| | | | | |
| | | | | |
| | | | | |
| | | | | |

---

## 📊 Interview Preparation Tracker

| Question | Answer Ready | Practice Notes |
|----------|--------------|----------------|
| Tell me about yourself | ⬜ | |
| What is the difference between a vulnerability, threat, and risk? | ⬜ | |
| How would you investigate a brute-force attack? | ⬜ | |
| Walk me through your HomeLab | ⬜ | |
| What is the difference between IDS and IPS? | ⬜ | |
| How do you handle a phishing alert? | ⬜ | |
| What is the CIA Triad? | ⬜ | |
| Explain the OSI Model | ⬜ | |
| How do you prioritize alerts? | ⬜ | |
| What would you do if you received an alert at 3 AM? | ⬜ | |

---

## 🔗 Resources

### 📘 Learning Platforms
- [LetsDefend](https://letsdefend.io) — SOC simulation platform
- [TryHackMe](https://tryhackme.com) — SOC learning paths
- [CyberDefenders](https://cyberdefenders.org) — Blue team challenges
- [BlueTeam Lab](https://blueteamlabs.online) — Defensive security

### 📖 Books
- *"The Practice of Network Security Monitoring"* — Richard Bejtlich
- *"Incident Response & Computer Forensics"* — Jason Luttgens
- *"Security Operations Center"* — Joseph Muniz
- *"Blue Team Handbook"* — Don Murdoch

### 📄 Standards & Frameworks
- [NIST SP 800-61](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-61r2.pdf) — Incident Response Guide
- [MITRE ATT&CK](https://attack.mitre.org) — TTP framework
- [CIS Controls](https://www.cisecurity.org/controls/) — Security best practices
- [OWASP Top 10](https://owasp.org/www-project-top-ten/) — Web application security

### 🎥 YouTube Channels
- [The Cyber Mentor](https://youtube.com/@TheCyberMentor)
- [John Hammond](https://youtube.com/@JohnHammond)
- [NetworkChuck](https://youtube.com/@NetworkChuck)
- [Security Weekly](https://youtube.com/@SecurityWeekly)

### 📋 Job Boards
- [CyberSecJobs](https://cybersecjobs.com)
- [Indeed](https://indeed.com)
- [LinkedIn](https://linkedin.com)
- [SimplyHired](https://simplyhired.com)

---

## ✨ Final Thoughts

> 🚀 *"The SOC is where cybersecurity comes alive — every alert is a puzzle, every incident is a lesson, and every analyst is a guardian."*

### 📝 Quick Takeaways

- 🔐 SOC is the heart of organizational cybersecurity
- 👥 People, Process, Technology must work in harmony
- 📡 SIEM is the primary tool for SOC analysts
- 🎯 Alert triage is the core responsibility
- 📈 Continuous learning is essential
- 🏠 Your HomeLab is your biggest asset

## 📊 Stats & Badges

<p align="center">
  <img src="https://img.shields.io/badge/Total_Hours-200+-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Alerts_Analyzed-50+-brightgreen?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Labs_Completed-50+-blueviolet?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Certifications-3-ff69b4?style=for-the-badge" />
  <img src="https://img.shields.io/badge/HomeLab_Nodes-4-success?style=for-the-badge" />
</p>

<p align="center">
  <sub>✦ Made with ☕ · 🔐 · ❤️ by HomeLab Corp ✦</sub>
</p>

<p align="center">
  <sub>📅 Last Updated: 2026-06-28 | 🏷️ Version 2.0.0 | 🎯 30-Day Plan Active</sub>
</p>

---

### 📋 Quick Reference: Essential Ports

| Port | Protocol | Service |
|------|----------|---------|
| 22 | TCP | SSH |
| 25 | TCP | SMTP |
| 53 | UDP/TCP | DNS |
| 80 | TCP | HTTP |
| 88 | TCP/UDP | Kerberos |
| 110 | TCP | POP3 |
| 135-139 | TCP/UDP | NetBIOS |
| 143 | TCP | IMAP |
| 389 | TCP/UDP | LDAP |
| 443 | TCP | HTTPS |
| 445 | TCP | SMB |
| 514 | UDP | Syslog |
| 636 | TCP | LDAPS |
| 1433 | TCP | MSSQL |
| 3306 | TCP | MySQL |
| 3389 | TCP | RDP |
| 8080 | TCP | HTTP Proxy |

---

**🚀 You've got this! Keep grinding, keep learning, and land that SOC role!** 🔐
