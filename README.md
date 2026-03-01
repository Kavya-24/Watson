# Watson: MCP Security Marketplace

A comprehensive security and health validation plugin for MCP servers in **Claude Code** and **Cowork**.

## TLDR;
Watson provides intelligent discovery, configuration analysis, and security auditing for all connected MCP servers. Get a complete health and security posture assessment of your MCP infrastructure with zero security liability.

---

## 🚀 Installation & Setup

### For **Cowork** (Claude's Team Collaboration Tool)

#### Option-1 (Direct Installation)
[Install in Cowork](https://claude.ai/desktop/customize/plugins/new?marketplace=kavya-24/watson&plugin=health-security-validator)

#### Option-2 (Adding as Personal Local Plugin)
* Go to Cowork -> Customize -> Plugins -> Browse Plugins -> Personal
* Click on Browse Github Markeplaces and paste the slug `kavya-24/watson` to access the marketplace
* Install health-security-validator plugin from it

---

### For **Claude** (Claude Code)
#### Step-1 Add this plugin's marketplace
In Claude Code, run:
```
/plugin marketplace add Kavya-24/watson
```
#### Install the plugin
```
/plugin install health-security-validator@watson
```

#### Restart Claude Code
This ensures the MCP server starts correctly.

---
##### All the skills are user-revocable, meaning they can be accessed via `/` command or infered from context as well by Claude when needed. As of today, the skills offered by this plugin are
* `/list-servers`
* `/analyze-server`

---

## 📋 Overview

Watson provides intelligent discovery, configuration analysis, and security auditing for all connected MCP servers. Get a complete health and security posture assessment of your MCP infrastructure with zero security liability.

### Key Features
- **MCP Server Discovery** — Enumerate all connected servers with full configuration inventory
- **Security Analysis** — GitHub-backed vulnerability and advisory research
- **Health & Connectivity Checks** — Validate server status and configuration
- **Zero-Secret Exposure** — All sensitive data redacted in reports
- **Risk Rating Framework** — Evidence-backed security classifications

---

## 🎯 What Is Watson?

Watson is a **plugin marketplace** for Claude-based tools that bridges the gap between MCP server provisioning and security governance. It empowers:

- **DevOps Teams** — Monitor MCP server health across your Claude/Cowork environment
- **Security Engineers** — Audit MCP dependencies and vulnerability exposure
- **Developers** — Quickly validate server configurations before deployment
- **Organizations** — Establish an inventory of connected privileged services

---

## 💡 Skills Included

### 1. **list-servers**
Intelligent enumeration of all connected MCP servers with structured configuration snapshots.

**What it does:**
- Discovers MCP servers from config files (mcp.json, claude_desktop_config.json, docker-compose.yml, etc.)
- Normalizes server configurations into a structured inventory
- Extracts authentication requirements without exposing secrets
- Produces a clean, actionable server inventory table

**When to use:**
- Getting a baseline inventory of connected servers
- Identifying all MCP sources in your environment
- Auditing which servers have authentication enabled
- Understanding your MCP infrastructure scope

**Output:**
- Server inventory table (name, type, transport, auth, source)
- Per-server configuration snapshots (redacted)
- Authentication requirements analysis
- Auth exposure risk assessment

---

### 2. **analyze-server**
Security-focused audit with GitHub intelligence and vulnerability research.

**What it does:**
- Analyzes MCP server configuration risks and permissions
- Searches GitHub and web sources for recent security issues
- Identifies vulnerable dependencies and CVEs
- Evaluates supply chain integrity
- Produces a risk rating with remediation steps

**When to use:**
- Periodic security audits of existing servers
- Vendor/dependency security reviews
- Incident investigation and triage
- Compliance and governance reporting

**Output:**
- Configuration risk analysis
- Permission & blast radius assessment
- GitHub issue & advisory recon (last 90 days)
- Dependency vulnerability review
- Risk rating (Critical, High, Medium, Low) with evidence
- Concrete remediation plan

---

### Official Repository
- **GitHub:** https://github.com/Kavya-24/watson
- **License:** MIT

---

## 🔍 How It Works

### Discovery Phase
Watson scans standard MCP configuration locations:
- `mcp.json`
- `~/.claude.json`
- `claude_desktop_config.json`
- `docker-compose.yml`
- `Dockerfile`
- Package.json MCP references
- Environment variable patterns

### Analysis Phase
For each discovered server:
1. **Config Risk Review** — Permissions, secrets handling, version pinning
2. **GitHub Recon** — Recent issues, security advisories, CVE research
3. **Dependency Analysis** — Vulnerability scanning of dependencies
4. **Maintenance Signals** — Release cadence, response time, trust factors
5. **Risk Classification** — Critical, High, Medium, or Low

### Reporting Phase
Clean, actionable output with:
- Evidence-backed risk ratings
- Specific remediation steps
- No exposed secrets or credentials
- Structured data for downstream tooling

---

## 🛡️ Security Principles

Watson is built on zero-trust foundations:

✅ **Secrets Never Exposed** — All sensitive values replaced with `***REDACTED***`  
✅ **Evidence-Backed Ratings** — Every classification justified with facts  
✅ **Read-Only Discovery** — No modifications to your MCP configuration  
✅ **Offline Analysis** — Configuration review happens locally first  
✅ **Transparent Methodology** — All analysis steps documented and auditable  

---

## 🧬 Risk Rating Framework

| Rating     | Criteria | Action |
|-----------|----------|--------|
| **Critical** | Active RCE, secret exposure, known exploited vulnerability | Immediate remediation required |
| **High** | Serious unpatched vulnerability, wide permissions + weak validation | Patch within 24-48 hours |
| **Medium** | No known CVEs but weak hardening, slow maintenance | Plan remediation in sprint |
| **Low** | Pinned versions, narrow permissions, no recent advisories | Standard monitoring |

---

## 📊 Output Formats

### MCP Server Inventory Table
```
| Name | Launch Type | Version/Tag | Config Source | Transport | Auth Type | Auth Risk |
```

### Per-Server Configuration Snapshot
```
Name:
Display Name:
Source File(s):
Launch Type:
Command / Image / URL:
Args:
Env Keys (redacted):
Authentication (redacted):
Auth Type:
Auth Source:
Auth Exposure Risk:
```

### Risk Assessment Report
```
Configuration Risks:
Permission Analysis:
Secrets Posture:
Supply Chain Risks:
Recent GitHub Issues:
Advisories/CVEs:
Dependency Risks:
Maintenance Signals:

Risk Rating:
Evidence:
Recommended Actions:
```

---

## 🔧 Troubleshooting

### "No servers found"
- Ensure MCP servers are configured in standard locations
- Check that config files are readable by your Claude/Cowork process
- Verify MCP configuration syntax (JSON/YAML validity)

### "Authentication redacted" in report
- This is by design — secrets are never exposed
- Inspect local config files directly if you need the actual values

### "Outdated information"
- Watson queries nudges to index more on GitHub and web sources
- Rerun `analyze-server` to get the latest advisories

---

## 📝 Requirements
- Valid MCP server configurations in standard locations
- Network access for GitHub advisory lookups (analyze-server skill)

---

## 📄 License

MIT License — See [LICENSE](./LICENSE) file for details.

**Author:** Kavya Goyal  
**LinkedIn:** https://www.linkedin.com/in/kavyagoyal24/  
**Repository:** https://github.com/Kavya-24/watson

---

## 🤝 Support & Feedback

- **Issues & Bug Reports:** https://github.com/Kavya-24/watson/issues
- **Feature Requests:** https://github.com/Kavya-24/watson/discussions
- **Security Issues:** Contact via GitHub Security Advisories

---

**Stay secure. Stay informed. Use Watson (The AI Generated Ending we were waiting for)**
ThankYou for reading!
