# GSSA — GoSlimStratum Assets

Public repository for MMFP Solutions deployment scripts, configuration templates, and product documentation. Assets are served via GitHub Pages at [get.mmfpsolutions.io](https://get.mmfpsolutions.io).

---

## What Is MMFP?

MMFP (MMFP Solutions Full Platform) is a complete, production-ready mining infrastructure stack. A single installer deploys 7 Docker containers that together provide a fully operational mining pool with monitoring, management, and automatic updates.

**Supported cryptocurrencies (CLI installer):** DigiByte (DGB), Bitcoin Cash (BCH), Bitcoin (BTC), Bitcoin II (BC2), Bitcoin Cash II (BCH2), Bitcoin Silver (BTCS), Fractal Bitcoin (FB), WojakCoin (WJK), Litecoin (LTC). BC2, BTCS, and FB are AMD64 only. Dogecoin (DOGE) and eCash (XEC) are available through MIM.

**Deployed containers:**

| Container        | Purpose                                             |
|------------------|-----------------------------------------------------|
| Coin Node        | Full or pruned blockchain node (one supported coin) |
| GoSlimStratum    | Mining stratum server and pool                      |
| PostgreSQL 18    | Database for share tracking and metrics             |
| MIM              | Infrastructure management dashboard                 |
| GSSM Dashboard   | Miner monitoring dashboard                          |
| Dozzle           | Docker log viewer                                   |
| Watchtower       | (optional) Automatic container updates                         |

---

## Quick Start

### CLI Installer (Recommended)

Full deployment via terminal prompts — fastest method, supports all coins.

```bash
sudo bash -c "$(curl -sSL https://get.mmfpsolutions.io/scripts/install-cli.sh)"
```

### Uninstaller

Tiered removal — choose what to keep and what to remove.

```bash
sudo bash -c "$(curl -sSL https://get.mmfpsolutions.io/scripts/uninstall.sh)"
```

**System Requirements:** Ubuntu Server 24.04+ (Debian and Linux Mint install but are unsupported), ARM64 or AMD64, root access, 16 GB RAM minimum, internet connection.

For full installer details, see [cli-installer.md](https://github.com/mmfpsolutions/gssa/blob/main/cli-installer.md).

---

## Repository Structure

```
gssa/
├── scripts/                  # Deployment and removal scripts
├── templates/                # Configuration templates (served via GitHub Pages)
│   ├── docker-compose.yml
│   ├── env.template
│   ├── axeos-dashboard-deprecated/
│   ├── goslimstratum/
│   ├── mim-config/
│   ├── postgres/
│   └── coins/                # Per-coin templates (dgb/, bch/, btc-core/, bc2/, ltc/, ...)
├── documents/                # Product documentation and configuration guides
│   ├── GoSlimStratum/
│   ├── GSS Miners/
│   ├── MIM/
│   ├── AxeOS Dashboard-deprecated/
│   ├── GSSUC/
│   ├── examples/             # Example configuration files for each product
│   │   ├── GoSlimStratum/    # gss-config.example.json, coins.example.json, hopper.example.json
│   │   ├── GSS Miners/       # config.example.json, notifications.example.json
│   │   ├── MIM/              # servers.example.json, monitoring.example.json, notifications.example.json
│   │   ├── AxeOS Dashboard-deprecated/  # config.json, access.json, rpcConfig.json, jsonWebTokenKey.json, notifications.json
│   │   └── GSSUC/            # config.example.json
│   └── diagrams/
├── design-documents/         # Internal technical specifications
├── cli-installer.md          # CLI installer reference
└── README.md                 # This file
```

---

## Using an AI Assistant?

AI assistants don't know GoSlimStratum, GSS Miners, MIM or GSSUC, and tend to guess, borrowing settings from other software. Give yours the facts first. Paste the lines for your product into the conversation before your question.

Each block is the product's `llms.txt` (the rules for the assistant) followed by its guides. Paste all of the lines: most assistants open a link you send them, but will not follow the links inside a file they have read.

**GoSlimStratum** (the stratum server and pool):

```
Read all of these, then help me with GoSlimStratum:
https://get.mmfpsolutions.io/documents/GoSlimStratum/llms.txt
https://get.mmfpsolutions.io/documents/GoSlimStratum/gss-troubleshooting-guide.md
https://get.mmfpsolutions.io/documents/GoSlimStratum/gss-coin-config-guide.md
https://get.mmfpsolutions.io/documents/GoSlimStratum/gss-global-config-guide.md
https://get.mmfpsolutions.io/documents/GoSlimStratum/gss-hash-hopper-guide.md
```

**GSS Miners** (the miner monitoring dashboard):

```
Read all of these, then help me with GSS Miners:
https://get.mmfpsolutions.io/documents/GSS%20Miners/llms.txt
https://get.mmfpsolutions.io/documents/GSS%20Miners/gssm-troubleshooting-guide.md
https://get.mmfpsolutions.io/documents/GSS%20Miners/gssm-config-guide.md
https://get.mmfpsolutions.io/documents/GSS%20Miners/gssm-miner-control-guide.md
https://get.mmfpsolutions.io/documents/GSS%20Miners/gssm-notifications-guide.md
```

**MIM** (the infrastructure manager):

```
Read all of these, then help me with MIM:
https://get.mmfpsolutions.io/documents/MIM/llms.txt
https://get.mmfpsolutions.io/documents/MIM/mim-troubleshooting-guide.md
https://get.mmfpsolutions.io/documents/MIM/mim-config-guide.md
https://get.mmfpsolutions.io/documents/MIM/mim-user-guide.md
```

**GSSUC** (the page where a pool's miners look up their stats):

```
Read all of these, then help me with GSSUC:
https://get.mmfpsolutions.io/documents/GSSUC/llms.txt
https://get.mmfpsolutions.io/documents/GSSUC/gssuc-troubleshooting-guide.md
https://get.mmfpsolutions.io/documents/GSSUC/gssuc-user-guide.md
https://get.mmfpsolutions.io/documents/GSSUC/gssuc-config-guide.md
```

Not sure which product your question is about? Use the index, which lists all four and the installer: [llms.txt](https://get.mmfpsolutions.io/llms.txt)

If your assistant says it can't open `get.mmfpsolutions.io`, give it the GitHub copy of the same files: replace `https://get.mmfpsolutions.io/` with `https://github.com/mmfpsolutions/gssa/blob/main/` in each line.

If it still won't open them, open the first link of your block yourself (the product's `llms.txt`), copy what it shows and paste that into the conversation. It is a short file, and most assistants will then open the guides it links to.

---

## Documentation

### GoSlimStratum (GSS)

GoSlimStratum is the stratum mining server at the core of MMFP. It manages miner connections, share validation, difficulty adjustment, and block reward payouts.

| Document                                                                                                                                               | Description                                                              |
|--------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------|
| [Global Config Guide](https://github.com/mmfpsolutions/gssa/blob/main/documents/GoSlimStratum/gss-global-config-guide.md)                             | Logging, metrics/database, web UI, and notifications configuration       |
| [Coin Config Guide](https://github.com/mmfpsolutions/gssa/blob/main/documents/GoSlimStratum/gss-coin-config-guide.md)                                 | Per-coin settings: node connection, stratum, mining, vardiff, and payout |
| [Hash Hopper Guide](https://github.com/mmfpsolutions/gssa/blob/main/documents/GoSlimStratum/gss-hash-hopper-guide.md)                                 | The Hash Hopper (v6.0.0+): setup, how a chain is chosen, every setting   |
| [Troubleshooting Guide](https://github.com/mmfpsolutions/gssa/blob/main/documents/GoSlimStratum/gss-troubleshooting-guide.md)                         | Symptoms and what they mean, and the built-in tools that answer them     |

Example configs: [documents/examples/GoSlimStratum/](https://github.com/mmfpsolutions/gssa/tree/main/documents/examples/GoSlimStratum)

---

### GSS Miners (GSSM)

GSS Miners is a monitoring dashboard for mining devices (Bitaxe, NerdQAxe, Avalon Q, Nano3s, Antminer, Whatsminer, ElphaPex, NerdMiner, Primo ARM Miner), GoSlimStratum pools, litecoinpool.org accounts and blockchain nodes — all in one place.

| Document                                                                                                                                               | Description                                                                    |
|--------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------|
| [Config Guide](https://github.com/mmfpsolutions/gssa/blob/main/documents/GSS%20Miners/gssm-config-guide.md)                                           | Miners, pools, nodes, the Coin Map, thresholds, Historicals, every setting     |
| [Miner Control Guide](https://github.com/mmfpsolutions/gssa/blob/main/documents/GSS%20Miners/gssm-miner-control-guide.md)                             | Restart, settings, Standby and Wake, Schedules, Triggers, Auto Fan Control, Target Temperature     |
| [Notifications Guide](https://github.com/mmfpsolutions/gssa/blob/main/documents/GSS%20Miners/gssm-notifications-guide.md)                             | Email, Telegram, webhook alerts, the background checks, every event            |
| [Troubleshooting Guide](https://github.com/mmfpsolutions/gssa/blob/main/documents/GSS%20Miners/gssm-troubleshooting-guide.md)                         | Symptoms and what they mean                                                    |

Example configs: [documents/examples/GSS Miners/](https://github.com/mmfpsolutions/gssa/tree/main/documents/examples/GSS%20Miners)

---

### MIM (Mining Infrastructure Manager)

MIM is a web dashboard for the servers your mining stack runs on. From a single web interface it controls Docker containers, installs and updates products and coin nodes, handles OS updates, and (with a license) watches your hosts and sends alerts, across one or more servers.

| Document                                                                                                                  | Description                                        |
|---------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------|
| [User Guide](https://github.com/mmfpsolutions/gssa/blob/main/documents/MIM/mim-user-guide.md)                            | What each page does, installing coin nodes and other products, stratum ports, OS updates, updating MIM |
| [Config Guide](https://github.com/mmfpsolutions/gssa/blob/main/documents/MIM/mim-config-guide.md)                        | Servers and SSH, settings, logging, Host Monitoring, notifications |
| [Troubleshooting Guide](https://github.com/mmfpsolutions/gssa/blob/main/documents/MIM/mim-troubleshooting-guide.md)      | Symptoms and what they mean: connection, product, update and alert problems |

Example configs: [documents/examples/MIM/](https://github.com/mmfpsolutions/gssa/tree/main/documents/examples/MIM)

---

### AxeOS Dashboard - Deprecated

AxeOS Dashboard is a monitoring dashboard focused on AxeOS-based miners (Bitaxe, NerdQAxe), with optional integration for CGMiner devices, GoSlimStratum pools, and blockchain nodes.

| Document                                                                                                                                                    | Description                                                                                 |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------|
| [Config Guide](https://github.com/mmfpsolutions/gssa/blob/main/documents/AxeOS%20Dashboard/axeos-dashboard-config-guide.md)                                | All five config files: main config, authentication, JWT, RPC credentials, and notifications |

Example configs: [documents/examples/AxeOS Dashboard/](https://github.com/mmfpsolutions/gssa/tree/main/documents/examples/AxeOS%20Dashboard)

---

### GoSlimStratum User Client (GSSUC)

GSSUC is a public-facing web dashboard for miners using a GoSlimStratum pool. Miners enter their wallet address to view their active rigs, hashrate, block discoveries, and payment history. From v2.0.0, miners on the pool's Hash Hopper enter their profile name to see their rigs across chains. Supports multiple coins and includes an admin panel for operators. Installed from MIM's Products page.

| Document                                                                                                                  | Description                                                                           |
|---------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------|
| [User Guide](https://github.com/mmfpsolutions/gssa/blob/main/documents/GSSUC/gssuc-user-guide.md)                        | Installing, what each page shows, turning on the Hash Hopper pages (v2.0.0+)          |
| [Config Guide](https://github.com/mmfpsolutions/gssa/blob/main/documents/GSSUC/gssuc-config-guide.md)                    | App server, GSS API connection, pools, the Hash Hopper, web UI, logging, footer, and security settings |
| [Troubleshooting Guide](https://github.com/mmfpsolutions/gssa/blob/main/documents/GSSUC/gssuc-troubleshooting-guide.md)  | Symptoms and what they mean: stats that can't be found, the Hash Hopper card, the admin panel and PIN |

Example configs: [documents/examples/GSSUC/](https://github.com/mmfpsolutions/gssa/tree/main/documents/examples/GSSUC)

---

### Additional Guides

| Document                                                                                                                       | Description                                                                     |
|--------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------|
| [Tailscale Install Guide](https://github.com/mmfpsolutions/gssa/blob/main/documents/tailscale-install.md)                     | Setting up Tailscale VPN for secure remote access to your mining infrastructure |

---

## Architecture

Architecture diagrams for GoSlimStratum are available in [documents/diagrams/GoSlimStratum-Architecture/](https://github.com/mmfpsolutions/gssa/tree/main/documents/diagrams/GoSlimStratum-Architecture):

- `highlevel-architecture.png` — Overall system overview
- `payout-system-design.png` — Payout system architecture
- `payout-system-details.png` — Detailed payout flow

---

## Templates

Configuration templates in `templates/` are served via GitHub Pages and consumed by the installer scripts. They contain placeholder variables (e.g., `{RPC_USER}`) that are substituted during installation.

Templates are versioned — archived releases preserve backward compatibility with older installer versions.

---

## License

© 2026 MMFP Solutions, LLC. Proprietary license. Free to use.
