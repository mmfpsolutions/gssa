# MIM User Guide

What MIM (Mining Infrastructure Manager) does, page by page, and how to install and look after products with it.

*Current for MIM 4.0.1.*

See also the [Configuration Guide](mim-config-guide.md) (every setting) and the [Troubleshooting Guide](mim-troubleshooting-guide.md).

---

## What MIM Is

MIM is a web dashboard for the servers that run your mining stack. From one page you can:

- see and control the Docker containers on each server;
- watch a server's load, memory, storage, sensors and performance;
- install, update and remove products: coin nodes, GoSlimStratum, GSS Miners and others;
- check for and install operating system updates;
- open a terminal on a server;
- be told when a server stops responding, reboots, or has new OS updates (with a license).

**How it works.** MIM runs as one Docker container. It manages a server by logging in to it over SSH and running commands there. Nothing is installed on the servers for MIM itself: it needs only an SSH user with `sudo` (see "What the SSH User Needs" in the Configuration Guide). One MIM can manage several servers.

**Opening it.** A browser on port **3001** of the server MIM runs on: `http://<server-ip>:3001`.

**What MIM is not.** It is not the mining pool (that is GoSlimStratum) and not the miner dashboard (that is GSS Miners). It does not mine, hold coins or talk to miners. It manages the servers and containers those products run in.

---

## Finding Your Way Around

**Header, on every page:**

| Control | What it does |
|-----|-----|
| **MIM** (title) | Back to the first server's Containers page |
| Server tabs | One per enabled server. Click to switch server. On a phone this is a dropdown. |
| Refresh (circular arrow) | Reloads the page |
| Notifications (bell) | Where alerts go |
| Monitoring (pulse) | Status of watched hosts, their OS updates and their reboots |
| Config (gear) | Servers, settings, the theme (**Background**), logging, Host Monitoring |

The header buttons show icons only (v3.6.1+). Hover over one to see its name.

From v3.7.1 a badge at the right of the header shows your license tier: **Free Tier**, **Professional** or **Enterprise** (shortened to Free, Pro and Ent on a phone). The Free Tier badge opens the [pricing page](https://www.mmfpsolutions.io/pricing.html).

**Tabs for the selected server:** Containers, Server, Performance, Products.

**Footer, on every page:**

| Link | What it opens |
|-----|-----|
| The version number | The Version page: version, runtime status, the update check and your license. The License page reached from it also shows a **Run ID** (v3.7.1+), a short ID for the current run of MIM; support may ask you for it. An **update** badge appears beside it when a newer MIM is out. |
| Logs | A live view of MIM's own log. Needs file logging turned on (Config page, Logging). |
| Health | How the MIM application itself is doing: uptime, memory, garbage collection (v3.3.7+) |

**Wide tables on a phone or tablet (v4.0.1+).** Swipe a table sideways to see the rest of its columns. The first column, the name, stays in view. Long container names and volume paths are shortened there; a desktop shows them in full.

**MIM does not refresh pages in the background.** A page reads its data when you open it and when you press Refresh. The exception is the Monitoring page, which updates itself every 10 seconds.

---

## Containers

Every Docker container on the selected server, whether MIM installed it or not: its image, status, CPU and memory. From v4.0.1 the buttons are beside the name. On a phone they show icons only: start or stop, restart, logs, inspect.

- **Start, Stop, Restart** a container. Each asks you to confirm.
- **Logs:** the container's log.
- **Inspect:** the container's full details, with a **Copy JSON** button.
- **Prune:** removes dangling (unused, untagged) Docker images to free disk space. It shows how many and how much space before you confirm.

---

## Server

A quick look at the machine itself.

- **System Resources:** CPU load, memory and swap.
- **Storage:** one row per volume with a usage dial, and how much is used, free (v4.0.1+) and in total. The used figure turns amber, then red, as a drive fills.
- **Sensors (v3.2.3+):** temperatures, voltages, fan speeds, fan duty, power and clock speeds, grouped by chip, with the high and critical limits of a temperature that reports them. MIM shows whatever `lm-sensors` reports on that server, so how much you see depends on the server. Install `lm-sensors` and run `sudo sensors-detect` once to get the most out of it. This is read-only: MIM does not control fans.

Buttons at the top:

| Button | What it does |
|-----|-----|
| **Terminal** | A command line on the server, in the browser |
| **Updates** | The server's OS updates (see below) |
| **Restart** | Restarts the server, after you confirm |
| **Power Off** | Powers the server off, after you confirm |

---

## Performance (v3.3.0+)

How hard the server is working right now: CPU (overall and per core), memory, network speed per connection, disk activity per drive, and **Pressure**, a plain reading of whether the machine is struggling. Each card has a **Details** link for the deeper numbers. If the server bonds network cards, the bond's health shows too.

It reads the server when you open the tab and when you press **Refresh**, not continuously.

---

## Products

Install and manage software on the selected server. Products are grouped:

| Section | What is in it |
|-----|-----|
| **MMFP Solutions** | MIM, GoSlimStratum, GSS Miners, GoSlimStratum User Client |
| **Crypto Nodes** | The coin nodes in the table below |
| **3rd Party** | PostgreSQL, Dozzle, Watchtower |
| **Other** | Services you have added to the server's `docker-compose.yml` yourself that are not in MIM's catalog |

Each installed product shows the version it is actually running, read from the container.

**On a phone (v4.0.1+)** each section is a table. The version is under the product's name and its buttons are beside it, as icons. Swipe sideways for the algorithm, timezone, description and documentation link.

**Compose file check (v3.7.1+).** Every time the page opens, MIM asks Docker on that server whether it can read the server's `docker-compose.yml`. If it cannot, a red banner at the top says "This server's compose file has an error" and shows Docker's message. Until the file is fixed, Install, Update, Disable and Enable fail for every product on that server. See the Troubleshooting Guide.

### Buttons on a Product

| Button | What it does |
|-----|-----|
| **Install** | Opens the install wizard |
| **Update** | Checks the registry for a newer image. If there is one, pulls it and restarts the container. If not, says "already up to date". |
| **Config** | Downloads the product's configuration files |
| **Disable** | Stops the container and keeps it from starting |
| **Enable** | The reverse of Disable |
| **Uninstall** | Removes the product. **For a coin node this deletes its data folder, including the downloaded blockchain.** |

**Disabled is recorded on the server** (in its `docker-compose.yml`), not in MIM. From v3.7.1 the Products page reads it each time it opens, so a product disabled from another MIM, or by editing that file yourself, shows as disabled here too, and can be enabled from any MIM.

Not every product has every button. MIM itself and PostgreSQL cannot be installed or uninstalled from this page: MIM has **Update** only, and PostgreSQL has Update, Disable and Enable.

### Buttons at the Top of the Page

- **Discover:** scans the server and records which products are already installed there. A new server's Products page offers this the first time you open it.
- **Set Timezone (v3.3.4+):** sets the timezone for MIM, GoSlimStratum, GSS Miners and GoSlimStratum User Client on this server, whichever are installed. MIM writes the setting but does **not** restart anything; it tells you which products need a restart to pick it up. Each of those products shows its timezone in the list; **Not Set** means it is running on UTC.

### Where Things Live on the Server

- Every product is a service in one compose file: `/data/docker-compose/docker-compose.yml`.
- Each product keeps its files in its own folder under `/data` (for example `/data/mim`, `/data/goslimstratum`, `/data/ltc`).

### Installing a Coin Node

A coin node needs **GoSlimStratum installed on that server first** (and GoSlimStratum needs PostgreSQL). The wizard asks for:

- an **RPC username** and **RPC password** for the node;
- a **Node Type**: **Full**, **Pruned (Recommended)**, the default, or **Custom** with a prune size in MB;
- the **Server IP Address**, filled in for you.

Then MIM does the rest:

1. creates the node's folders and configuration;
2. adds the node to the compose file and starts it;
3. creates a wallet and shows you its address (not for Dogecoin, see below);
4. adds a ready-to-mine pool for that coin to GoSlimStratum's configuration;
5. restarts GoSlimStratum.

After that, point your miners at the stratum port in the table. **Restarting GoSlimStratum briefly disconnects miners on every coin on that server.**

Uninstalling reverses it: the node is stopped and removed, its pool is removed from GoSlimStratum, GoSlimStratum is restarted, and the node's data folder is deleted.

### Coin Nodes

| Node | Coin | Algorithm | Stratum port | Runs on | Smallest pruned size |
|-----|-----|-----|-----|-----|-----|
| DigiByte Node | DGB | SHA256d (the pool MIM creates) | 3333 | AMD64, ARM64 | 563 MB |
| Bitcoin Cash Node | BCH | SHA256d | 3334 | AMD64, ARM64 | 563 MB |
| Bitcoin Core Node | BTC | SHA256d | 3336 | AMD64, ARM64 | 563 MB |
| eCash Node | XEC | SHA256d | 3337 | AMD64, ARM64 | 550 MB |
| Bitcoin II Node | BC2 | SHA256d | 3338 | **AMD64 only** | 563 MB |
| Bitcoin Cash II Node | BCH2 | SHA256d | 3339 | AMD64, ARM64 | 563 MB |
| Bitcoin Silver Node | BTCS | SHA256d | 3340 | **AMD64 only** | 563 MB |
| Wojakcoin Node | WJK | SHA256d | 3341 | AMD64, ARM64 | 563 MB |
| Fractal Bitcoin Node | FB | SHA256d | 3342 | **AMD64 only** | 30000 MB |
| Litecoin Node | LTC | Scrypt | 4335 | AMD64, ARM64 | 563 MB |
| Doge Node | DOGE | Scrypt | 4040 | AMD64, ARM64 | 2300 MB |

Notes:

- **"Pruned (Recommended)" uses the smallest pruned size** in the table. A full node needs far more disk and a long first sync.
- **AMD64 only** nodes will not install on ARM servers such as a Raspberry Pi. The list marks them with an "AMD64 only" badge.
- **Bitcoin Knots and Axeos Dashboard were removed in v3.7.1.** Bitcoin Core is MIM's Bitcoin node, and GSS Miners replaces Axeos Dashboard. One that is still on a server keeps running and moves to the **Other** section. See [the Troubleshooting Guide](mim-troubleshooting-guide.md) for how to remove it.
- **Dogecoin is Direct-to-Miner only.** MIM creates no wallet for it, and installing it accepts GoSlimStratum's 0.5% revenue share unless you have a GoSlimStratum license. Read the product's description before installing.
- **GoSlimStratum version needed:** Bitcoin Cash II and Bitcoin Silver need GoSlimStratum 5.4.0 or later, WojakCoin 5.5.4 or later, Fractal Bitcoin 5.5.5 or later. Update GoSlimStratum first: an older GoSlimStratum does not know the coin and will not start once it is added.
- **Already running a coin yourself?** Do not install the same coin's node from MIM on that server. MIM would replace that coin's pool settings in GoSlimStratum, including its wallet address, with the new node's.
- **The pool MIM creates is a starting point.** Tune it afterwards in GoSlimStratum's own web UI.

### The Other Section

Services in the server's compose file that MIM's catalog does not know. Each can be **Updated**, **Disabled** and **Enabled** from here. For plain start and stop, use the Containers tab.

From v3.7.1 this is also where a Bitcoin Knots node (listed as `btc`) or an Axeos Dashboard (`axeos-dashboard`) appears, because MIM no longer has them as products.

### Orphaned Inventory

If a server's address changed in the past, MIM may hold a record of products under the old address. The Products page then shows an amber banner, "N product(s) from unknown IPs need attention". Click **Resolve** to assign the record to one of your servers or delete it.

---

## OS Updates

Open a server's **Server** tab and click **Updates**. This uses `apt`, so it is for Debian-family servers such as Ubuntu.

1. **Check for Updates** runs `apt update` and lists every package that can be upgraded, with its current and new version.
2. Two badges mark packages worth a second look:
   - **security:** the package comes from a `-security` source.
   - **⚠ risky:** kernel and Docker packages. Upgrading a kernel needs a reboot to take effect; upgrading Docker restarts the containers on that server. Hover the badge to see why.
3. Tick what you want. The quick choices are **All safe** (everything except risky, the default), **Security only**, **All including risky** and **Clear**.
4. **Apply Selected** upgrades exactly those packages and shows progress for each. Choosing a risky package asks you to confirm first.
5. If a reboot is needed afterwards, a red banner says so and lists the packages. MIM never reboots by itself: use **Restart** on the Server tab.

> **Upgrading Docker on the server MIM runs on stops MIM itself** part-way through, which can leave the upgrade half-finished. That is why Docker packages are unticked by default. Upgrade Docker on the MIM host from a terminal session instead.

From v3.6.0, if something else on the server is using `apt`, MIM waits up to 2 minutes instead of failing straight away.

Checking and installing updates here is free. Having MIM check on a schedule and tell you about new updates is part of Host Monitoring, which needs a license.

---

## Monitoring (licensed)

The **Monitoring** page (pulse icon) shows what Host Monitoring has found. It has three cards, one per check: **SSH Availability**, **OS Updates** and **Uptime & Reboots**. Each shows only the hosts that have that check turned on.

From v3.7.0, click a card's heading to collapse or expand it; MIM remembers which you closed. The right side of each heading sums the card up ("1 down · 3 up", "2 with updates", "1 with unplanned reboots"), so a closed card still tells you when something needs a look.

**SSH Availability:** one row per host with the SSH check on.

| Column | Meaning |
|-----|-----|
| Status | **Up**, **Down**, or **Checking** (not decided yet) |
| Latency | How long the last check took |
| Avg (min-max) | Over the last 20 successful checks |
| Since | How long the host has been in this state |
| Detail | Why a down host is failing, or how many checks have failed so far on an up host |

**OS Updates (v3.6.0+):** totals across your servers, then one row per host with the OS update check on: how many updates are pending, how many are Security and Risky, when it was last checked, whether a reboot is needed, and an **Updates** button that opens that server's Updates page. A host with nothing pending shows **Up to date**. If a host could not be checked, its row says so and keeps its last figures.

**Uptime & Reboots (v3.7.0+):** one row per host with reboot detection on.

| Column | Meaning |
|-----|-----|
| Up since | How long the host has been up, and when it booted |
| Last reboot | How long ago, with a badge: **Clean**, **Unplanned** or **Unknown**. Click it to list that host's last 10 reboots: when it came back, the kind, the last log entry before it, and how long it had been up. "None seen" until the first one. |
| Unplanned | How many of the stored reboots were unplanned |
| Detail | "Couldn't check: …" when MIM could not log in to read the boot ID |

Hosts with an unplanned reboot on record are listed first. **Clean** means a normal shutdown was logged. **Unplanned** means none was: a hang, a watchdog reset or a power cut. **Unknown** means MIM could not read the host's journal; hover the badge for the reason.

There is no "check now" button here. To check a server right away, use **Check** on its Updates page.

Which hosts are watched, and how, is set on the Config page under **Host Monitoring**; the **Settings** button on this page goes there. Where alerts are sent is set on the Notifications page. Both are described in the [Configuration Guide](mim-config-guide.md).

---

## Notifications (licensed)

The **Notifications** page (bell icon) sets up where alerts go: email, Telegram, and any number of webhooks (Discord, or JSON for your own receiver), and which events go to which. Each channel has a **Send Test** button that works before you save.

Events MIM can send: host down, host back up, host rebooted, OS updates available, MIM started, MIM shutting down. See the [Configuration Guide](mim-config-guide.md#notifications-notificationsjson) for every setting.

---

## Themes (v4.0.0+)

A theme is a picture behind MIM's pages with its own colours: the page title, the tabs, links, card titles, card borders and text all take the theme's colours, on every page. Six come with MIM, for everyone, with or without a license: **Violet Nebula**, **Northern Lights**, **Ember Silk**, **Hashgrid**, **Spiral Galaxy** and **Cosmic Cloud**.

To choose one: open the **Config** page (gear icon), pick it under **General Settings > Background**, and click **Save Settings**. It shows on the next page you open. **None** is MIM's own look.

- **Status colours do not change with a theme.** Red, green and amber mean what they always did. Badges, action buttons and chart lines also look the same in every theme, and the terminal keeps its own colours.
- **A new install starts on Hashgrid.** An install upgraded from an earlier version keeps MIM's own look until you choose a theme.

---

## Your Themes (licensed, v4.0.0+)

The **Your Themes** page is where you make themes of your own: your picture behind the pages and your colours on every page. Open it from the link under the Background field on the Config page. You can keep up to five, beside the six that come with MIM.

1. Click **+ Add Theme** and give the theme a name.
2. Optionally choose a picture (a JPEG, PNG or WebP; dark pictures work best). **Colours from the picture** fills in the three colours for you. **Dimming** sets how much the picture is darkened, and **Keep in view** sets which part of it stays in view on a narrow screen.
3. Pick the three colours: **Main**, **Second** and **Third**. MIM works out the page, card and text colours from them; **Advanced** shows those and lets you change any of them.
4. Look at the page. It is the preview: while you edit, it takes your colours and your picture. Nothing is saved yet.
5. Click **Add Theme** to save it, or **Cancel** to put the page back as it was.

A saved theme is not in use until you click **Use** in the list, or pick it under **Background** on the Config page. **Edit** changes a theme, and **Delete** removes it and its picture. Deleting the theme you are using puts the pages back on MIM's own colours; the confirmation says so first.

Your own themes are dark themes: MIM lightens text that would be too faint, and does not accept a light page or card colour. Limits, what MIM checks and where the themes are kept are in the [Configuration Guide](mim-config-guide.md#your-themes-v400).

---

## Updating MIM

MIM shows an **update** badge beside the version in the footer when a newer release is out (red and reading **critical** when the release is one you should not skip). Click it for the details and a link to the release notes.

To update: open the **Products** tab of the server MIM runs on and click **Update** on the MIM row. MIM pulls the new image and restarts itself. The page will be unavailable for a few moments.

From a terminal on the MIM host, the same thing is:

```
sudo docker compose -f /data/docker-compose/docker-compose.yml pull mim && \
sudo docker compose -f /data/docker-compose/docker-compose.yml up -d mim
```

---

## Installing MIM as an App (v3.3.0+)

MIM can be added to a phone's home screen, or installed on a desktop, where it opens in its own window with its own icon and no browser address bar. Nothing comes from an app store and there is nothing to set up in MIM.

**iPhone and iPad**

1. Open MIM in Safari.
2. Tap **Share**, then **Add to Home Screen**.
3. Tap **Add**.

This works over a plain `http://` address, such as `http://192.168.1.50:3001`.

**Android**

1. Open MIM in Chrome.
2. Tap the three-dot menu, then **Add to Home screen** (some versions of Chrome say **Install app**).
3. Tap **Install**.

Chrome offers **Install** only when MIM is served over HTTPS (a reverse proxy, or `tailscale serve`). Over a plain `http://` address Chrome adds a shortcut instead, which opens MIM in an ordinary browser tab.

**Desktop**

In Chrome or Edge, use the install icon in the address bar. This also needs HTTPS.

It is the same MIM either way. It shows live data, so the phone still has to reach the server: on your own network, or from outside over a VPN such as [Tailscale](../tailscale-install.md).
