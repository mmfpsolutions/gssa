# MIM Release Notes
## v3.x Series

## v3.7.2

A small update.

- **Bitcoin Cash II has its official logo.** The Bitcoin Cash II Node now shows the coin's official
  logo in MIM.

Nothing else changes, and there is nothing to do after updating.

## v3.7.1

**MIM now tells you when a server's compose file is broken, and keeps disabled products in step
across every MIM that manages a server.** A broken compose file used to show up as a confusing
failure on some unrelated product; the Products page now says so plainly. This release also adds a
license tier badge to the header and removes two long-deprecated products, Bitcoin Knots and Axeos
Dashboard.

### What changed

- **Bitcoin Knots Node is gone from Crypto Nodes.** It was deprecated in v3.3.8. **Bitcoin Core Node**
  is MIM's Bitcoin node; miners connect to it on port 3336.
- **Axeos Dashboard is gone from MMFP Solutions.** **GSS Miners** replaces it.
- **New: MIM tells you when a server's compose file is broken.** If Docker cannot read the file,
  every product action on that server fails, usually with an error that points nowhere useful. The
  Products page now checks the file each time it opens and shows a red banner with Docker's own
  message, including the line number.
- **Your license tier in the header.** A badge at the top right of every page shows Free Tier,
  Professional or Enterprise.
- **A Run ID on the License page.** The License page now shows a short ID for the current run of MIM.
  Support may ask you for it.
- **Fixed: a disabled product now shows as disabled in every MIM.** If you manage one server from
  two MIMs and disabled a product in one, the other still showed it as running until you ran
  Discover. The Products page now reads the server each time it opens, so both agree. The same goes
  for a product you disabled by editing the server's compose file yourself.
- **Fixed: disabling a product twice could stop Docker from working on that server.** Disabling it
  again from the second MIM wrote the "disabled" setting into the compose file twice, and Docker then
  refused every command for that server. That can no longer happen.
- **Bitcoin Cash II Node: a wrong bootstrap address is fixed.** One of the addresses a new node uses
  to find the network had the wrong port, so that one address never answered. The others worked, so
  nodes still synced.
- **Bitcoin Cash II and Bitcoin Cash nodes: clearer settings for inbound connections.** The node's
  configuration file now shows which lines to uncomment if you turn inbound connections on. They
  stay off by default.

### Good to know

- **Most people will see no difference.** If you run neither product, there is nothing to do.
- **One you still run is not touched.** It keeps running after the upgrade and moves to the **Other**
  section of the Products tab, where you can still update, disable and enable it. A Knots node is
  listed there as `btc`, the dashboard as `axeos-dashboard`.
- **MIM can no longer uninstall them.** Disabling one stops it for good. The Troubleshooting Guide
  has the steps to remove one completely.
- **If your compose file is already broken by the double disable,** update to 3.7.1 and press
  **Enable** or **Disable** on that product. Either one repairs the file.
- **Enable works from any MIM.** A product disabled from one MIM can be enabled from another.
- **The node configuration fixes apply to new installs.** A node you already run keeps its
  configuration file.
- **Installing GSS Miners still checks for a running Axeos Dashboard** and asks you to disable it
  first. Do that in the Other section.

## v3.7.0

**MIM can now tell you when a server reboots.** A server that freezes and resets itself, loses power
for a moment, or is restarted can be back up before MIM's "host down" check ever notices. A new
check, **Reboots**, catches every one of them: it sees that the server has booted again, however
briefly it was away, and tells you whether the shutdown was planned.

### What's new

- **Reboot detection.** Tick **Reboots** for a host in the Hosts to watch table (Config page, Host
  Monitoring). MIM checks every 5 minutes by default; you can set anywhere from 1 minute to 24 hours.
- **Clean or unplanned.** Each reboot is marked:
  - **Clean:** the server shut down normally, so someone or something asked for it.
  - **Unplanned:** no normal shutdown was recorded. That means a freeze, a watchdog reset, a power
    cut or a forced restart.
  - **Unknown:** MIM found the reboot but couldn't read the server's log to tell which.
- **A "Host rebooted" notification** for every reboot, with when the server came back, how long it had
  been up before, and the last time it logged anything. Tick **Host rebooted** on the Hosts row of the
  Notifications page.
- **Uptime & Reboots on the Monitoring page.** For each host: how long it has been up, its last reboot
  and whether it was clean, and how many unplanned reboots it has had. Click the last reboot to see
  the host's last 10.
- **The MIM host is covered.** If the server MIM itself runs on reboots, MIM reports it as soon as it
  is back up. Reboots that happen while MIM is stopped are reported when it starts.
- **A tidier Monitoring page.** Each check now has its own card: **SSH Availability**, **OS Updates**
  and **Uptime & Reboots**. Click a card's heading to collapse or expand it, and MIM remembers what
  you closed. Each heading sums its card up, for example "1 down · 3 up", so a closed card still shows
  when something needs a look.

### Good to know

- **Reboot detection is included with any MIM license.**
- **Nothing changes when you upgrade.** The check is off on every host, and the notification is off,
  until you turn them on.
- **A host's first check doesn't send a notification.** MIM records the current boot and reports
  reboots from then on.
- **Every reboot is reported, including your own maintenance reboots.** Those arrive marked Clean.
- **A slower check never misses a reboot;** it only tells you later. Each check is one SSH login to
  the host.
- **Telling clean from unplanned needs sudo on the host,** which MIM already uses. Nothing needs
  setting up. If sudo doesn't work for that server, the reboot is still reported, as Unknown.
- **The "last log entry" time is not the moment of a freeze.** It's the last thing the server wrote
  before it stopped, which can be a few minutes earlier.
- **MIM's log now records each failed SSH check,** so a single missed check can be seen afterwards.
- **Long durations now read in days,** for example "4d 19h".

---

## v3.6.1.

**MIM's pages now load everything from MIM itself.** The charts on the Server, Performance and Health
pages and the server terminal used to download their code from an outside website (a CDN) each time
those pages opened. That code is now built into MIM.

### What's changed

- **Charts and the terminal work without internet access.** Handy if the computer you open MIM from
  can reach your servers but not the internet.
- **More secure.** The code that draws the charts and runs the terminal, where you type commands and
  passwords, can no longer be changed from outside MIM. It only changes when we release a new version.
- **More private.** Opening those pages no longer contacts a third-party website.
- **One click to Monitoring.** A new button at the top of every page, next to the bell, opens the
  Monitoring page directly.
- **A cleaner header.** The Refresh, Notifications and Config buttons now show just their icons. Hover
  over any of them to see its name.
- **Host monitoring settings moved to the Config page,** in a new Host Monitoring section: which hosts
  to watch, how often, and which OS updates to tell you about. The Notifications page is now just about
  where alerts go. The Monitoring page's Settings button takes you straight to the new section.
- **Clearer settings on the Config page.** Fields you can change now stand out as dark boxes, sized to
  what they hold, matching the rest of MIM.
- **Fixed:** the "upgrade your license" link in the message about having too many servers now goes to
  the pricing page on mmfpsolutions.io.

### Good to know

- **The charts and terminal look and work as before.** It's the same code, just served by MIM.

---

## v3.6.0

**MIM can now check your servers for OS updates on a schedule.** See what's pending across all your
servers in one place, and get a notification when new updates appear. MIM only tells you; you still
choose what to install, on each server's Updates page.

### What's new

- **OS update checks.** MIM checks each server you choose, every 24 hours by default. You can set
  anywhere from 1 hour to 30 days.
- **OS Updates on the Monitoring page.** For each server, see the number of pending updates, how many
  are **Security** and how many are **Risky** (kernel and Docker packages, which need a reboot or restart
  containers when upgraded), when it was last checked, and whether it needs a reboot. Each server has a
  link to its Updates page, where you can install them or check again right away.
- **Notifications about new updates.** Choose **All updates**, or any of **Security**, **Risky** and
  **Other**. Security and Risky are on by default. Each run sends one summary covering all your servers,
  and each new update is sent once, not every day it stays pending.
- **Choose what's watched on each server.** The list of hosts on the Notifications page is now a table.
  Each server has an **Armed** switch that turns it on, plus its own **SSH check** and **OS updates**
  settings. Disarming a server stops its checks but remembers its settings for when you re-arm it.

### Good to know

- **OS update checks are included with any MIM license.** Checking and installing updates by hand on the
  Updates page stays free.
- **Nothing changes when you upgrade.** Servers you already monitor stay armed with the SSH check as it
  was, and OS update checks stay off until you turn them on and choose where notifications go.
- **Each check logs in to the server** with its saved SSH credentials and runs `apt update` with sudo.
  If sudo needs a password that MIM doesn't have, the Monitoring page says so: you'll still see the
  pending list, but it may be out of date.
- **A server's first check doesn't send a notification.** MIM only reports changes, so turning this on
  won't send you everything that's already pending. The Monitoring page shows all of it.
- **Updates you install outside MIM,** in a terminal for example, show up at the next check. To refresh
  sooner, click **Check** on that server's Updates page.
- **If a server can't be checked,** the Monitoring page says so and MIM tries again every hour. This
  doesn't count as the server being down.
- **Updates installed from MIM now wait for apt.** If something else on the server is using apt, MIM waits
  up to 2 minutes instead of failing straight away.
- **SSH connections to a hung server now time out.** A server that accepted the connection and then stopped
  responding could leave MIM waiting indefinitely.
- **If you roll back to an earlier version,** you'll need to tick your monitored hosts again.

---

## v3.5.1

**Fix: Update no longer offers an update you already have.** On servers where Docker was newly
installed (Docker 29 or later), clicking **Update** on any product said an update was available
every time. Going ahead found nothing new and reported "no change detected". Now Update says
**"already up to date"** when you are, and offers an update only when there's a new one.

### Good to know

- **Nothing was ever updated wrongly.** Going ahead with a false offer pulled the image, found it
  unchanged, and left your container running as it was.
- **Servers where Docker was installed before version 29 were not affected**, even after
  upgrading Docker.
- **If you installed Docker yourself rather than with our installer,** the check needs Docker's
  `buildx` plugin, which comes with Docker's own packages (`docker-buildx-plugin`). Without it,
  Update works as before and may still offer an update you already have.

---

## v3.5.0

**MIM can now tell you when a server stops responding.** Choose the hosts to watch, and MIM checks
them around the clock and sends an alert when one goes down and again when it comes back, by
email, Telegram, Discord, or a webhook of your own. MIM also now shuts down cleanly when it's
stopped or restarted.

### What's new

- **Notifications.** A new **Notifications** page (the bell next to Config in the header) sets up
  where alerts go:
  - **Email**, **Telegram**, and any number of **webhooks**, either Discord or plain JSON for
    your own receivers.
  - Pick which channels each kind of alert goes to.
  - Each channel has a **Send Test** button, which works before you save. Check a channel first,
    then save.
  - Passwords, tokens and webhook addresses are stored encrypted and never shown again once saved.
- **Host monitoring.** Tick the hosts you want watched. MIM checks each one's SSH service every
  minute, without logging in.
  - It catches a server that has hung even when it still answers ping, which is exactly the
    failure that's easy to miss.
  - A host is reported down after **3 failed checks in a row**, so you hear about it within 2 to
    3 minutes, without alerts from brief network blips.
  - You get one alert per outage, not one per failed check. You get another when the host
    recovers, telling you how long it was down.
- **Monitoring page.** See every watched host at a glance: up or down, response time, how long
  it's been in that state, and why a down host is failing. Open it from the Notifications page.
- **No alert storms.** If several hosts go down together, for example when a switch fails, the
  first alert goes out at once and the rest arrive as a single summary a minute later.
- **MIM started / MIM shutting down** alerts, if you want them.
- **Clean shutdown.** Stopping, restarting or upgrading MIM now lets it finish what it's doing:
  it stops monitoring, sends the "shutting down" alert, and closes connections properly.

### Good to know

- **Notifications and host monitoring are included with any MIM license.** Without one, both
  pages show what's needed to unlock them.
- **Monitoring and notifications are off until you turn them on**, and each has its own switch:
  monitoring can run and show results on the Monitoring page without sending anything.
- **A host that's already down when monitoring starts won't trigger a "down" alert.** MIM only
  alerts on changes it sees, so restarting MIM doesn't resend alerts for hosts that are already
  off. You will still get the "back up" alert when that host returns.
- **MIM can't report its own outage.** If the server MIM runs on goes down, MIM goes down with
  it. That host is marked **MIM host** in the host list. To watch it, use a MIM running on
  another machine.
- **Using fail2ban, sshguard or CrowdSec?** Each check shows up in the host's login log as a
  connection that closed before logging in. Add MIM's address to your ban tool's allow list
  (for fail2ban, `ignoreip` in `jail.local`) so MIM's checks can't get it blocked.
- **Docker users, optional:** new installs give MIM up to 120 seconds to shut down. On an
  existing install you can add `stop_grace_period: 120s` to the `mim` service in your
  `docker-compose.yml`. MIM's shutdown fits in Docker's default 10 seconds and the "shutting
  down" alert is sent in the first few, so this is only headroom.
- **MIM now saves settings to its config folder.** If you mount that folder read-only (`:ro`),
  remove the `:ro` so your notification and monitoring settings can be saved.

---



## v3.4.2

> **Requires GoSlimStratum 5.5.5 or higher.** Update GoSlimStratum first. Older versions of
> GoSlimStratum don't know Fractal Bitcoin, and won't start once it's added.

**Fractal Bitcoin (FB) is now in the Crypto Nodes list.** It's fully supported from the start:
MIM installs the node, creates its wallet, adds a ready-to-mine pool to GoSlimStratum, and
restarts it. Nothing to do by hand.

### What's new

- **Fractal Bitcoin Node.** Choose full or pruned (pruned is the default), set an RPC username
  and password, and MIM does the rest. The GoSlimStratum pool listens on port **3342**.
- **Uninstall cleans up after itself.** Removing the node also removes its pool from
  GoSlimStratum.

### Good to know

- **Point your miners at port 3342.**
- **Fractal Bitcoin runs on Intel/AMD (AMD64) servers only.** It won't install on ARM machines
  such as a Raspberry Pi.
- **It needs a fair amount of disk, even pruned.** Fractal recommends keeping at least 30 GB of
  blocks, so that's MIM's minimum for a pruned node. A full node needs far more.
- **Already mining Fractal Bitcoin through a `coins.json` entry?** You don't need to install
  anything from MIM. Once you're on GoSlimStratum 5.5.5, a `coins.json` entry named
  `fractalbitcoin`, the name used in our example, is handled by the new built-in support
  automatically. **Don't install the Fractal Bitcoin node from MIM on a server where you already
  run one.** MIM would replace your existing FB pool's settings, including its wallet address,
  with a new node's.

---



## v3.4.1

> **Requires GoSlimStratum 5.5.4 or higher.** Update GoSlimStratum first. Older versions of
> GoSlimStratum don't know WojakCoin, and won't start once it's added.

**WojakCoin (WJK) is now in the Crypto Nodes list.** It's fully supported from the start: MIM
installs the node, creates its wallet, adds a ready-to-mine pool to GoSlimStratum, and restarts
it. Nothing to do by hand.

### What's new

- **WojakCoin Node.** Choose full or pruned (pruned is the default), set an RPC username and
  password, and MIM does the rest. The GoSlimStratum pool listens on port **3341**.
- **Set up for small miners.** WojakCoin's network difficulty is very low, so the pool starts
  miners at a lower difficulty than the other SHA256d coins, which suits Bitaxe-class devices.
- **Fast payouts.** WojakCoin rewards can be spent after 20 blocks, about 40 minutes, and the
  pool is set to pay out on that schedule.
- **Uninstall cleans up after itself.** Removing the node also removes its pool from
  GoSlimStratum.

### Good to know

- **Point your miners at port 3341.**
- **Runs on both Intel/AMD and ARM**, including a Raspberry Pi.
- **WojakCoin addresses start with "W".** It doesn't support the newer "wj1…" style of address,
  so MIM always creates the classic kind for your pool.

---



## v3.4.0

> **Requires GoSlimStratum 5.4.0 or higher.** Update GoSlimStratum first. Older versions of
> GoSlimStratum don't know these two coins, and won't start once one is added.

**Bitcoin Cash II and Bitcoin Silver are now fully supported.** GoSlimStratum 5.4.0 supports
both coins out of the box, so MIM now sets them up the same way as every other node. Until now
MIM installed only the node, and you added the coin to GoSlimStratum yourself. Now MIM installs
the node, creates the wallet, adds a ready-to-mine pool to GoSlimStratum, and restarts it.
Nothing to do by hand.

### What's new

- **Bitcoin Cash II (BCH2): full install.** Node, wallet, and a GoSlimStratum pool on port
  **3339**.
- **Bitcoin Silver (BTCS): full install.** Node, wallet, and a GoSlimStratum pool on port
  **3340**, already set to wait the 200 confirmations Bitcoin Silver needs before paying out.
- **Uninstall cleans up after itself.** Removing either node also removes its pool from
  GoSlimStratum.

### Improved

- **Crypto nodes now show their coin.** Each node in the Products list has its coin's logo and
  ticker beside the name, so you can tell them apart at a glance.
- **Mining algorithms are shown as colour-coded badges** under each node's description, for
  example **SHA256d** or **Scrypt**. Each algorithm has its own colour, the same one it uses in
  GSS Miners. DigiByte shows all five of its algorithms.
- **Nodes that only run on Intel/AMD servers are marked "AMD64 only"**, currently Bitcoin
  Silver and Bitcoin II. You can still see them on an ARM device such as a Raspberry Pi. The
  badge is there so you know before you install.
- **Tidier descriptions.** The codes that used to sit at the start of each description, like
  `(DGB)(SHA256d)`, are now badges, so the descriptions read as plain text.

### Fixed

- **Dogecoin pools waited too few confirmations before paying out.** New DOGE pools now wait
  the 240 confirmations Dogecoin requires, instead of 100. Most DOGE pools run in DTM mode,
  where miners are paid directly and this doesn't come into play. In pool mode, paying at 100
  could fail with "insufficient funds".

- **The Set Timezone and Discover buttons ran off the edge of the screen on phones.** They now
  move onto their own line under the Products heading.

### Good to know

- **Point your miners at the new ports:** BCH2 on **3339**, BTCS on **3340**.
- **Already running BCH2 or Bitcoin Silver from an earlier version?** Nothing changes for you.
  Your node and any pool you set up yourself keep working as they are. The new automatic setup
  applies to new installs.
- **Running DOGE in pool mode?** Existing pools keep their current setting. Check that
  **Maturity Confirmations** for DOGE is 240 in GoSlimStratum's config.
- Bitcoin Silver still runs on Intel/AMD (AMD64) servers only.

---

## v3.3.9

**Bitcoin Silver (BTCS) is now in the Crypto Nodes list.** It works like the BCH2 node: MIM
builds the node, creates its wallet, and shows you the address. You then add BTCS to your
GoSlimStratum `coins.json` yourself to start mining it.

### What's new

- **Bitcoin Silver Node.** Choose full or pruned (pruned is the default), set an RPC username
  and password, and MIM does the rest: it downloads the node, writes its config, starts it,
  and creates a wallet with a receiving address.

### Improved

- **Every node now shows its mining algorithm.** Each description in the Crypto Nodes list
  starts with the algorithm(s) it mines, for example SHA256d or Scrypt. DigiByte lists all
  five of its algorithms.
- **Bitcoin II (BC2) is now marked AMD64-only**, so you'll know before you install it on an
  ARM machine.

### Good to know

- **Set `maturity_confirmations` to at least 200 for BTCS.** New Bitcoin Silver coins can't
  be spent until they are 200 blocks deep. If your `coins.json` entry uses 100, the pool tries
  to pay out too early and the payment fails with "insufficient funds". If that has already
  happened, change the value to 200 and use **Retry Failed Payments**. Restarting won't retry
  it.
- **Bitcoin Silver runs on Intel/AMD (AMD64) servers only.** It won't install on ARM machines
  such as a Raspberry Pi.
- **It installs the node only.** Like BCH2, Bitcoin Silver does not wire itself into
  GoSlimStratum and does not restart GSS. Adding it to `coins.json` is up to you.

---

## v3.3.8

**Bitcoin Knots is no longer offered for new installs.** Knots has become unstable for mining
use, and the project is moving in a direction that no longer lines up with what a mining node
needs to do. **Bitcoin Core** — added in 3.3.6 — is the supported way to run Bitcoin with MIM
from here on.

**If you already run Bitcoin Knots, nothing on your server changes.** Your node keeps running,
your pool keeps mining, and MIM keeps managing it. This only affects installing a *new* one.

### Changed

- **Bitcoin Knots now shows a "Deprecated" badge** in the Products list, with no Install button.
- **Existing Knots nodes stay fully manageable** — you can still Disable, Enable, Uninstall and
  download the config, exactly as before.
- **Update is no longer offered for Knots.** When the expected consensus change didn't activate
  back in 3.3.5, we moved everyone back to an older build; an Update button would just walk you
  forward again into the releases we're stepping away from.

### Good to know

- **Nothing is removed for you, and nothing happens automatically.** MIM will not touch, stop or
  delete a Knots node. Moving off it is your call, on your timing.
- **Moving to Bitcoin Core:** install Core and let it finish syncing *first*, then point your
  miners at port **3336** (Knots is on 3335), and only uninstall Knots once you're happy. The
  two run side by side quite happily — separate data folders, separate ports, separate pools.
- **Don't uninstall the node you're relying on until the new one has caught up.** Uninstalling a
  node removes its data folder, and a fresh Bitcoin sync is not a quick job.
- Bitcoin Knots stays in the products list rather than disappearing, so you keep the buttons you
  need to manage and eventually remove it.

---

## v3.3.7

**A health page for MIM.** There's now a **Health** link in the footer, on every page. It opens
a one-glance snapshot of how the MIM application itself is doing — how long it's been running,
how hard it's working, and how much memory it's using.

Most of the time you'll never need it. When something feels slow, or you're wondering whether
MIM has been quietly restarting, it's the first place to look — and the first thing to screenshot
if you ever ask us about it.

### What's new

- **Health page**, reachable from the **Health** link at the bottom right of any page.
  - **At a glance** — uptime, how many tasks MIM is running concurrently, how many CPU cores it
    can see, and the Go version it was built with.
  - **Memory** — what MIM is using right now versus what it has reserved from the system, shown
    as a breakdown chart, plus the size of your log file if you have file logging switched on.
  - **Garbage Collection** — how often MIM has tidied up its own memory and how much time that
    has taken. Healthy numbers here are small ones.
- **The two sections collapse**, and they remember what you closed — same as the cards on the
  Server and Performance pages.

### Good to know

- **It's a snapshot, not a live feed.** The numbers are read once when the page opens; refresh
  to update them. Nothing polls in the background.
- **This is about MIM itself, not your mining servers.** For the machines MIM manages, the
  Server and Performance pages are still where you look.
- **Nothing to configure, and nothing leaves your machine.** The page reads values the
  application already knows about itself.
- **Freshly restarted MIM shows zeros** in Garbage Collection. That's expected — it just hasn't
  needed to tidy up yet. The numbers fill in as it runs.

---

## v3.3.6

**Bitcoin Core is now a product you can install.** Bitcoin has two node clients in common
use, and until now MIM only offered one of them — Bitcoin Knots. Earlier this month a
consensus change Knots was expecting didn't activate, and anyone running it had to be moved
back to an older build. That's a bad position to be in with only one option, so **Bitcoin Core
31.1** now sits alongside Knots in the Crypto Nodes list.

Same chain, same mining, different node software. Pick whichever you prefer.

### What's new

- **Bitcoin Core Node.** Installs exactly like every other node: choose full or pruned,
  set an RPC username and password, and MIM builds the node, creates its wallet, shows you the
  address, and wires it into GoSlimStratum as a ready-to-mine pool.
- **You can run Core and Knots at the same time.** They use separate data folders, separate
  ports and appear as two separate pools, so you can bring Core up and let it sync while Knots
  keeps mining, then switch your miners over when you're ready.

### Good to know

- **Point your miners at port 3336 for Bitcoin Core.** Knots stays on 3335. If you run both,
  they're genuinely separate pools — a miner connects to one or the other.
- **Bitcoin Knots isn't going anywhere.** It's still in the catalog, still installable, still
  supported. This is a second option, not a replacement.
- **A full Bitcoin node needs a lot of disk and a long first sync.** MIM defaults to a pruned
  node for that reason; choose Full at install time if you have the space and want the
  complete chain.
- **Migrating from Knots?** Install Core and let it finish syncing first, then uninstall
  Knots. Uninstalling a node removes its data folder, so don't remove the one you're relying
  on until the new one is caught up.

---

## v3.3.5

**Bitcoin Knots** Quick template change to remove the consensusrules=rdts since BIP110/RDTS failed to activate on the blockchain.

---

## v3.3.4

**Set your timezone from MIM.** Your MMFP products read the clock — GSS Miners schedules,
GoSlimStratum alert windows, the timestamps in every log. Which clock they read comes from a
single timezone setting on each container, and until now that setting was only written when
you installed something new, always as US Eastern. If you installed before that default
existed, your products have quietly been running on UTC. If you're not in Eastern, they've
been running on the wrong time.

The Products page now has a **Set Timezone** button that fixes both, for every affected
product on a server, in one go.

### What's new

- **Set Timezone.** Pick your timezone from the full worldwide list and apply. MIM updates
  GoSlimStratum, GSS Miners, GoSlimStratum User Client and MIM itself — whichever of them are
  installed on that server. Nothing else on the server is touched.
- **Every product now shows the timezone it's running on**, on its own line in the products
  list. If a product has none set, it says **Not Set** — that product is running on UTC, and
  it's the one to fix.
- **MIM keeps its own logs on your local time.** Log timestamps and log filenames now follow
  the timezone you set, including daylight saving changes.

### Fixed

- **Bitcoin Knots pools started with the wrong difficulty setting.** New Bitcoin Knots
  installs held difficulty changes until the next block, which on a ten-minute chain can
  leave a miner at the wrong difficulty for most of that block. New installs now adjust
  straight away, matching Bitcoin Cash. Pools you already run are unchanged — if you'd like
  to check yours, GoSlimStratum's Diagnostics page reports on this setting directly.

### Good to know

- **Your products keep running.** MIM writes the new timezone but deliberately does *not*
  restart anything — you choose when to take the downtime. MIM tells you which products need
  a restart to pick the change up, and until you do, they carry on with the old timezone.
- **Nothing else in your setup changes.** Only the timezone line is edited; the rest of your
  configuration, including your own services running alongside, is left exactly as it is.
- **A quick sanity check after applying:** if a product still shows the old zone, it simply
  hasn't been restarted yet.
- GoSlimStratum picks up its side of this in its next release; you can set the value from MIM
  today either way.

---

## v3.3.3

**Consistent mining pool settings, whichever coin you install.** MIM ships a starter
GoSlimStratum configuration with every crypto node, and over time those seven starter
configs had drifted apart — a setting added for one coin often never made it to the others.
Which pool settings you began with depended on which coin you happened to install first.

They are now identical in structure. Same sections, same options, same order, for every coin.

### Improved

- **Two settings that were missing are now on by default.**
  - **Accept miner suggested difficulty** was absent for Bitcoin, Bitcoin Cash and eCash,
    which meant *off*. A miner that knows its own hashrate was ignored and had to be walked
    to the right difficulty instead of simply starting there.
  - **Flood protection** was absent for Bitcoin and Bitcoin Cash. It is what stops a powerful
    miner swamping your pool in the first seconds after it connects, before the pool's normal
    difficulty adjustment can catch up.
- **Every coin now starts with the full set of options visible**, including block explorer
  settings and coin alerts, rather than having to be added by hand later. Anything previously
  left out was already running on a sensible default — the config now simply states it, so
  you can see and change it.
- **GSSM config files are now visible in MIM**, and its container runs on local time so the
  timestamps in its logs match yours.

### Good to know

- **Existing installs are untouched.** These are the starter templates used when you install
  a *new* node — nothing on a pool you are already running changes.
- **Your coin-specific settings are unchanged.** Ports, wallet addresses, difficulty ranges,
  block timing and payout intervals are all still tuned per coin. Only genuinely missing
  options were filled in.
- If you want to review these settings on a pool you already run, GoSlimStratum 5.2.5's new
  **Diagnostics** page reports on all of them and says which are worth changing.

---

## v3.3.2

A small enhancement to the **Bitcoin Cash II (BCH2)** node. When you install BCH2, MIM now creates a wallet address for you and shows it in the installation output — so you no longer have to hop onto the server and run a command yourself to get one. This matches how every other crypto node (Bitcoin, Bitcoin Cash, BC2, DigiByte, Litecoin, eCash) already behaves.

### Improved

- **BCH2 install now shows a wallet address.** Previously the BCH2 install created the node's default wallet but didn't display an address; now it generates a standard receiving address and shows it in the install output, right where the other nodes already do.

### Good to know

- **Existing BCH2 nodes are untouched.** The new address appears on your next install — if you already have a BCH2 node running, its wallet is unchanged.
- Nothing else in MIM changes in this release.

---

## v3.3.1

A quick follow-up to 3.3.0 — mobile polish and a Products-page fix. Nothing changes about how MIM manages your servers or products; just update and you're set.

### Fixed

- **Action buttons now show on every device.** On the Products page, the **Update / Config / Disable / Uninstall** buttons could be missing when you opened MIM on a new device or browser — most noticeably on a phone — even though the products were installed. They now appear wherever a server has installed products, with no per-device setup. (On 3.3.0 the workaround was to tap **Discover** once on that device; you no longer need to.)
- **Collapsing cards works reliably on mobile.** On phones — especially the installed home-screen app — tapping a card header to collapse or expand was hit-or-miss and sometimes zoomed the page instead. It now toggles cleanly on the first tap.
- **Collapsed cards stay collapsed.** MIM now correctly remembers which cards you've collapsed on the Server and Performance tabs, even as you move between tabs — previously the state could get forgotten.
- **Cleaner mobile layout on the Server and Performance tabs.** Several cards were cramped or overlapping on narrow screens — sensor readings, storage volumes (whose names were getting cut down to "/…"), and the Performance tab's network and disk details. Everything now stacks neatly and reads clearly on a phone.
- **Disk I/O and network bonding are easier to read on mobile.** Disk rows now show read/write speed on one line and IOPS / utilization on the next; the bonding view lists each link's mode, driver, MAC address, and speed / duplex / failure count on their own lines instead of running together.

### Good to know

- These are all display and mobile fixes plus the Products button fix — your servers, nodes, and products are untouched. Just pull/update to 3.3.1.

---

## v3.3.0

**New: the Performance tab.** Every server now has a **Performance** tab (right next to Server) that shows, at a glance, how hard the machine is actually working — and lets you dig into the details with one click.

### What's new

- **A live performance view for each server.** Open the Performance tab to see how busy a machine is right now:
  - **CPU** — overall busy %, plus a bar for each core so you can spot a single pegged core.
  - **Memory** — what's in use versus available, with the deeper breakdown one click away.
  - **Network** — live upload/download speed for each real connection on the box.
  - **Disk** — how much each drive is reading and writing, and how busy it is.
  - **Pressure** — a single, plain-English "is this machine struggling?" reading. It's the clearest early warning that a server is starting to bog down, often before CPU or memory look maxed out.
- **"Details" on every card.** Each card has a small **Details** link that expands to the deeper numbers — processor model and live clock speeds, memory internals, per-connection network counters and TCP health, disk response times, and more. Closed by default, so the main view stays clean.
- **Network bonding, if you use it.** If a server bonds two network cards together for speed or redundancy, the Network section shows the bond's health — whether each link is up, its speed, and whether a link has been flaky (dropping and reconnecting). If a server doesn't use bonding, this simply doesn't appear.
- **Refreshes when you want it to.** Performance checks on demand — when you open the tab and when you press **Refresh**. It does **not** constantly poll your servers in the background.

### Good to know

- **The Server tab didn't change.** Think of it this way: **Server** is the quick glance ("what is this box, and is it OK?"), and **Performance** is the deep look ("how hard is it working?").
- **About "drops" in the network details.** A network connection keeps a lifetime tally of dropped packets that, on most servers, is harmless background noise (broadcast traffic the machine simply ignores) and only ever ticks up. MIM shows that number in grey so it doesn't look like an alarm — and only flags it in amber if packets are actually being dropped *while you're looking*.

### Also in 3.3.0

- **Tidier Server page.** CPU Load, Memory, and Swap are now combined into a single **System Resources** card — same information, less scrolling. The **Storage** card is cleaner too: one row per drive with a small usage dial, and the used-space figure turns **amber, then red** as a drive fills up, so a disk running low jumps right out at you.
- **Documentation links on Products.** Products that have documentation now show a **Documentation** link (opens in a new tab) right under their description on the Products page.
- **Install MIM as an app.** Add MIM to your phone's home screen or your desktop and it launches in its own window with the MIM icon and a splash screen — no browser address bar, just MIM. On iPhone/iPad (Safari → Share → **Add to Home Screen**) or Android/desktop Chrome, it installs like a native app. The iOS home-screen install works even over a plain `http://` address (a LAN IP or a Tailscale IP); if you front MIM with a real certificate (a reverse proxy or `tailscale serve`), you also get the one-click install button in desktop/Android Chrome. This is about installing and launching — it doesn't add offline functionality (MIM manages live servers, so it needs them reachable).

---

## v3.2.3

The per-server **Temperature** card grows up into a full **Sensors** card. Instead of just temperatures, it now shows everything `lm-sensors` can see on that machine — **temperatures, voltages, fan speeds, fan/PWM duty, power draw, and clock speeds** — grouped by hardware chip.

### What's new

- **The card is now called "Sensors"** (same spot on the Server page) and shows far more than before:
  - **Temperatures** — CPU package + per-core, NVMe drives, RAM modules, chipset, NIC/Wi-Fi, etc., colored **green when healthy, amber as they warm up, red when critical** — now against each sensor's **own** high/critical limits instead of a fixed guess.
  - **Voltages** — Vcore, DRAM, rails, 3VSB, etc.
  - **Fans** — RPM per fan.
  - **PWM** — fan-control duty %, with a small **MANUAL** tag on any fan that's under manual control.
  - **Power & Clocks** — where the hardware reports them (e.g. GPU package power and clock).
- **Works on any hardware** — Intel or AMD, any motherboard. The reader is based on the standard Linux sensor interface, so it adapts to whatever chips your server exposes; only the labels differ machine to machine.
- **Graceful when there's little to show** — if `lm-sensors` finds nothing usable, MIM falls back to the basic system temperatures it could always read; if there's truly nothing, it says "No sensors found."

### Getting the most out of it (host setup)

MIM displays whatever `lm-sensors` reports — so how much you see depends on the server's sensor setup, not MIM:

- Make sure `lm-sensors` is installed and run `sudo sensors-detect` once.
- Some boards (especially mini-PCs / NAS units with ITE/Nuvoton Super-I/O chips) need an **extra out-of-tree driver** before fan RPM and voltages show up at all.
- You can give sensors friendly names and hide disconnected/garbage inputs with a `/etc/sensors.d/*.conf` file. MIM will pick up those labels automatically.

### Not yet (planned)

This release is **read-only** — it shows the data, it doesn't control anything. Fan/PWM control, threshold alerts/notifications, and history/trend charts are possible follow-ups, not part of this release.

---

## v3.2.2

Two things: a fix for a MIM self-update problem, and a new **Bitcoin Cash II (BCH2)** node you can install from the Products page.

**The bugfix:** if you updated MIM itself from the Products page, MIM could get **stuck showing no Update or Config buttons** afterward — locking you out of future MIM updates from the web UI. **3.2.2 fixes this**, and also automatically repairs any MIM that's already stuck the next time it starts.

This only affected MIM updating itself; your servers, crypto nodes, and other products were never impacted.

### What happened

When you click Update on the MIM row, MIM pulls the new image and restarts itself. While doing that it marks its own status as "updating" in its product inventory — and it's supposed to flip back to "installed" once the restart kicks off. But MIM restarting means MIM is *recreating its own container*, which shut the old MIM process down a moment too early — before it could write the "installed" status back. The status stayed stuck on "updating", and because the Products page only shows the Update and Config buttons for products that are "installed", the MIM row went quiet with no actions.

### The fix

Two changes:

- **MIM now records "installed" *before* it restarts**, not after — so the status is correct no matter how quickly the restart takes the old process down.
- **MIM self-heals on startup.** If MIM ever starts up and finds itself (or any product) stuck on "updating", it resets it to "installed" automatically. This is what repairs already-stuck installs — see below.

### If your MIM is already stuck

If you self-updated on an earlier version and your MIM row has no Update/Config buttons, do one of these once — after that, the new self-healing keeps it from happening again:

- **Recommended:** on the MIM host, pull and recreate MIM manually, then let it start up (it will fix itself on boot):
  ```
  sudo docker compose -f /data/docker-compose/docker-compose.yml pull mim && \
  sudo docker compose -f /data/docker-compose/docker-compose.yml up -d mim
  ```
- **Or** edit `product-inventory.json` on the host: find the `mim` entry and change its `"status": "updating"` back to `"installed"`, then restart MIM.

### New: Bitcoin Cash II (BCH2) node

You can now install a **Bitcoin Cash II** node from the Products page, under Crypto Nodes. Pick your RPC username/password and a node type (Full, Pruned, or Custom prune size), and MIM installs and starts the node and sets up a default wallet.

A few things to know about this one specifically:

- **It installs the node only.** Unlike the other crypto nodes, BCH2 does **not** wire itself into GoSlimStratum and does **not** restart GSS. GoSlimStratum doesn't support BCH2 out of the box, so if you want to mine it you'll need to add it to your GoSlimStratum `coins.json` yourself. MIM is just giving you an easy way to stand up the node.

- **No GoSlimStratum required.** Because there's no GSS integration, you can install the BCH2 node whether or not you run GoSlimStratum on that server.

- **Removing it is clean** — uninstalling stops and removes the node and its data, and (since it never touched GoSlimStratum) leaves your GSS config alone.

---

## v3.2.1

A hotfix release. If you upgraded to 3.2.0 and tried to install a crypto node (DGB, BCH, BC2, eCash, Bitcoin Knots, Litecoin, or Dogecoin), the install wizard's **Next** button silently did nothing after you filled in the user, password, and prune settings. **3.2.1 fixes this.** If you're on 3.2.0 and want to install or re-install a node, upgrade to 3.2.1 first.

Already-installed nodes from 3.1.x or earlier are unaffected and keep running. This bug only impacted the install wizard, not anything that was already running.

### What happened

The 3.2.0 release added a new "Custom" option for blockchain node prune sizes. Picking Custom reveals an extra "Prune Size (MB)" field; picking Full or Pruned keeps it hidden. The hide/show wiring was correct, but the wizard's Next-button validation was checking the hidden field against the "required" flag and silently rejecting the form when nothing was filled in (because the field wasn't visible to fill in). The error message was being written to the hidden field, so you saw nothing change. 3.2.1 makes the validator respect the same hidden/visible state the form already tracked.

### Also in 3.2.1

- **New crypto node products: Litecoin and Dogecoin.** Both selectable from the Products page Crypto Nodes section. Litecoin follows the standard node install flow (RPC user + password + prune setting + auto-detected server IP). Dogecoin is DTM-only and requires a 2.3 GB pruning floor — see the product description on the catalog card for full details on the license / revenue-share semantics before you install.

---

## v3.2.0

A long-overdue rebuild of the per-server System Updates page. The old three-button terminal-style flow (Check for Updates / List Updates / Upgrade, each streaming scrolling apt output into a black box at the bottom of the page) has been replaced with a structured table where you check, see what's available, pick what you want to apply, watch live progress, and see a summary — the same shape every other MIM page already uses. The legacy page is gone entirely; this is the new home for system updates from 3.2.0 forward.

### New Features

- **Structured Updates page replaces the terminal-style flow** — The Updates page now starts with a single "Check for Updates" button. Click it and MIM runs `apt update` + lists upgradable packages, then shows you a table with each package's current version, new version, and source. Two badges call out important categories: a purple **security** badge for packages from a `-security` source (Ubuntu's `jammy-security`, Debian's `bookworm-security`, etc.) and an amber **⚠ risky** badge for packages that have an outsized effect when upgraded (Docker, containerd, kernel meta-packages). Hover a risky badge to see what specifically is risky about it.

- **Selective per-package upgrade via checkboxes** — Every row has a checkbox. Pick what you want to apply, leave the rest alone. Quick-select chips at the top of the table give you sensible bulk choices: **All safe** (everything except risky packages — the default on first render), **Security only** (just the `security`-badged rows), **All including risky** (everything), and **Clear**. The chips don't lock you in — you can still toggle individual rows after using a chip.

- **`apt install --only-upgrade` under the hood, transparently** — When you click "Apply Selected", MIM runs `sudo apt install -y --only-upgrade <packages>` on the server. apt upgrades exactly the named packages (plus any deps they need), and leaves everything else at its current version. No MIM-specific state, no hold/unhold dance, no chance of leaving the system in an awkward state if MIM dies mid-flight. apt's own primitive for selective upgrade.

- **Live progress during apply** — Once you click Apply, the table replaces itself with a per-package progress view: each row starts as ⏳ pending, flips to ⚙ installing when apt sets it up, and lands on ✓ done or ✗ failed when complete. A spinner + status line at the top of the table tells you what MIM is doing ("Starting upgrade of N package(s)...", then "Running apt install --only-upgrade"), and a thin monospace subtitle underneath shows apt's actual current activity in real time (`Get:1 http://archive.ubuntu.com/...`, `Preparing to unpack...`, `Unpacking curl over (7.81.0-1ubuntu1.14)`, `Processing triggers for man-db...`). Cancel is available with a confirmation modal that warns about partial-state risk.

- **Reboot-required banner** — After any upgrade involving a kernel or other package that needs a reboot, MIM checks `/var/run/reboot-required` and surfaces a red banner at the top of the page listing which packages triggered the requirement. MIM never reboots automatically — the existing Reboot button on the Server page is the trigger.

### Improvements

- **Faster Check for Updates** — The old flow streamed `apt update` output line-by-line through SSE; the new flow runs it as a single command and parses the structured `apt list --upgradable` output. The visible difference is less — you see "Checking..." for a second or two instead of watching scrolling progress — but it does cleaner work for the same wait.

- **Risky default is unchecked, not checked** — The most meaningful safety improvement isn't a block or a confirmation modal — it's just defaulting risky packages to unchecked so you have to opt them in deliberately. If you're not specifically thinking about your Docker upgrade, you won't accidentally include it in a "let me grab the security patches" run.

### Behind the scenes

- **What MIM considers "risky"** — Docker stack (`docker-ce`, `docker-ce-cli`, `docker-ce-rootless-extras`, `containerd.io`, `docker-compose-plugin`, `docker-buildx-plugin`, `docker.io`, `docker-compose`) and kernel-related packages (`linux-image-*`, `linux-headers-*`, `linux-modules-*`, `linux-generic*`, plus the cloud kernel families: `linux-aws-*`, `linux-azure-*`, `linux-gcp-*`, `linux-oracle-*`, `linux-kvm-*`). Bias toward false positives — better to show a `⚠ risky` badge unnecessarily than to miss a real one. The badge is informational; you can always check the box and proceed.

- **Why the old flow was a footgun** — On the MIM-host server (the one MIM itself runs on), the old `apt upgrade -y` button would happily try to upgrade Docker, which restarts the docker daemon mid-upgrade, which kills the MIM container, which kills the SSH client, which kills apt mid-`dpkg-configure`, and leaves the system in a half-configured state requiring direct SSH and `sudo dpkg --configure -a` to recover. Non-technical operators don't know to do this. The new flow defaults Docker to unchecked, surfaces the risk badge explicitly, and uses `apt install --only-upgrade` so anything you didn't deliberately pick stays at its current version. Docker doesn't get touched unless you check its box on purpose.

- **Confirmation modal when you select something risky** — If you check any risky-flagged package and hit "Apply Selected," MIM pops a confirmation modal listing exactly which risky packages are in the selection and why each one is flagged (Docker daemon restart, kernel needs reboot, etc.). The Cancel button is the default focus and the Proceed Anyway button is amber-colored — so a stray Enter dismisses the risky action rather than confirming it. The unchecked default protects against accidentally including Docker; the modal protects against forgetting you checked it.

### Compatibility

- **The legacy `GET /api/server/updates` SSE endpoint is removed** in this release. Anything bookmarking that endpoint directly will get a 404. The Updates page at `/{server}/server/updates` keeps the same URL; it's just a different UI now.

## Product Catalog Redesign

The Products page also gets a long-overdue refresh in 3.2.0. Same page, much cleaner shape — products are now grouped into categories, the inventory file behind the scenes has been quietly rebuilt to use stable server IDs instead of IP addresses, and MIM itself shows up in the list as a product you can update from the Products page (no more bouncing to a different page to update MIM). All of this happens transparently on first boot of 3.2.0 — your existing inventory gets migrated automatically.

### New Features

- **Four-section grouped Products page** — Instead of one long alphabetical list, the Products page now shows four sections in fixed order: **MMFP Solutions** (MIM, GoSlimStratum, GSS Miners, GoSlimStratum User Client, Axeos Dashboard), **Crypto Nodes** (DigiByte, Bitcoin Knots, Bitcoin Cash, eCash, Bitcoin II), **3rd Party** (PostgreSQL, Dozzle, Watchtower), and **Other** — anything you've added to MIM's docker-compose.yml that isn't in the catalog (a `dgb-test` build sitting alongside the catalog DGB, for example). Each section header shows a count badge. Products are sorted alphabetically inside each section.

- **MIM itself is a product now** — MIM was previously hidden from the Products page (it special-cased itself out of discovery). It's now a regular entry in the MMFP Solutions section on the MIM-host server, with an **Update** button that opens the same update modal you already see from the footer badge. This makes the update path the same regardless of how you got there. Disable/Enable/Uninstall aren't options for MIM — disabling MIM would shut off the tool you're using.

- **Live version numbers from `docker inspect`** — Each installed product row shows its actual running version, read fresh from `docker inspect` of the container's OCI labels every time you load the page. MMFP-built products (GoSlimStratum, GSSM, etc.) show the version their image was tagged with at build time. PostgreSQL shows its real version (e.g. `v18.4`) by reading the container's `PG_VERSION` env var since the postgres image doesn't ship an OCI version label. Dozzle's `v10.6.5` shows up directly. For containers where the version source isn't trustworthy (vendor label missing, image tag is `:latest`), MIM shows `—`.

- **First-run prompt when you visit a new server's Products page** — Add a new server to MIM, navigate to its Products page, and you'll see a small modal prompting you to run discovery so MIM can scan the server and import what's installed. You can dismiss it and use the existing Discover button later instead — the modal just makes the first-run path obvious instead of leaving you staring at an empty page wondering what to do next.

- **Orphan-inventory banner with a Resolve flow** — If you've ever moved a server to a new IP, swapped a server out for a replacement at a different address, or otherwise had IPs change under MIM, the inventory file used to silently keep the old IP-keyed entry around as dead data. 3.2.0's migration catches these — anything keyed by an IP that no longer matches any server in your config lands in an `_orphans` section, and an amber **"N product(s) from unknown IPs need attention"** banner appears at the top of the Products page. Click **Resolve** to see each orphan with the products it carried and a per-server picker — assign it to an existing server (the products move into that server's inventory) or just delete it. Either way, the banner disappears when the orphan list is empty.

- **Custom prune size for blockchain nodes** — DigiByte, Bitcoin Knots, Bitcoin Cash, eCash, and Bitcoin II nodes now have three Node Type choices: **Full**, **Pruned (Recommended)**, and **Custom**. Pick Custom and a prune size (MB) field appears so you can pick something in between — 1 GB, 5 GB, whatever fits your disk. The floor is the bitcoind minimum (550 MB for eCash, 563 MB for the others), enforced by the form. Default stays at the canonical pruned size if you don't touch it.

- **Manage compose services that aren't in our catalog** — The Other section is the home for any service you've added to MIM's `docker-compose.yml` that doesn't have a catalog entry. MIM auto-detects these on every Products page load (no need to click Discover first). Each gets a real action surface: **Update** (`docker compose pull` + recreate, same flow as catalog products), **Disable** (stops the container and adds `profiles: [disabled]` to compose), **Enable** (the reverse). For raw Start/Stop on any container, the Containers tab is still where you go — Other on Products is focused on compose-managed services.

- **Axeos Dashboard's Update button is hidden** — Axeos has been deprecated in favor of GSS Miners (GSSM) since the 3.1 series, but the Products page still offered an Update button. As of 3.2.0 we suppress Update for any product marked deprecated — Disable and Uninstall still show up since those are the intended path to migrate away. No updates were ever going to ship for it anyway.

- **Copy JSON on the Inspect page actually copies now** — A long-standing bug: the Copy JSON button on a container's Inspect page (and the Copy buttons in the log viewers) did nothing in HTTP-served MIM installs. The clipboard API the buttons used only works over HTTPS or `localhost`, and most operators access MIM via plain HTTP on a LAN. Fixed with a clipboard fallback that works in both modes.

### Behind the scenes

- **Inventory file is now keyed by server ID** — `product-inventory.json` used to key the top-level `servers` map by SSH host (IP address), which broke any time an IP changed. As of 3.2.0 it's keyed by the stable 8-char base62 server ID MIM has been generating for every server since the multi-server work. Your existing inventory is migrated automatically the first time 3.2.0 boots — entries get rewritten under the matching server's ID, anything that can't be matched lands in `_orphans` for you to resolve.

- **Plaintext secrets in the inventory are gone** — Before 3.2.0, the inventory file stored RPC user passwords, PostgreSQL database passwords, and pool wallet secrets as plaintext fields on each installed product. SSH passwords in your `servers.json` had been encrypted-at-rest for a while; product config values weren't. As of 3.2.0 the inventory simply doesn't store these — when you uninstall a product, MIM recovers the values it needs from the live server (same way Discover already auto-detects them on install). If you'd previously deleted a product's config files by hand from the server and then tried to uninstall through MIM, you'll now see a clear error pointing at SSH cleanup instead of MIM trying to run uninstall steps with empty values.

- **Dead schema fields cleaned up** — Several fields were being written on every state change but never read by anything (`last_updated`, `health_status`, plus a `product_id` that just echoed its own map key, plus a `server_host` that just echoed its own parent key). These are all stripped during migration so the file stays slim and the schema matches the code's actual behavior.

- **"Other" section is compose-aware, not a host-wide container sweep** — The Containers tab is where you see "everything running on this host" — random `docker run` containers, unrelated compose projects, all of it. The Products page's Other section is focused: it's specifically the services declared in MIM's `docker-compose.yml` that don't have a catalog entry. So your hand-added `dgb-test` shows up; a one-off `docker run nginx` from a debugging session doesn't. The split matches how operators actually think about the two pages — Products is for things MIM should be helping you manage; Containers is for the full picture.

- **Versions are read live, not cached** — Previous versions of MIM stored a `product_version` field in the inventory file at install time, which slowly drifted out of sync with reality as containers got updated by other means. As of 3.2.0 the inventory doesn't store the version at all — each Products page load triggers a single batched `docker inspect` across all your installed products to grab whatever's running right now. One SSH round-trip, all products at once.

- **ARM64 caveat for the update check** — On ARM64 servers (mostly Raspberry Pi setups), the registry sometimes reports a different image digest than what's actually stored locally even when the content is identical — a quirk of how multi-arch images get rebuilt. If you click Update and Check says "update available" but the actual pull says "your container is already running this version," that's why. MIM now reports this honestly with "Pulled latest image, but no change detected" instead of the previous misleading "no updates available" message. AMD64 servers don't have this issue.

- **Repair flow removed** — The Repair button (and its API endpoint) was never fully implemented and never used. It's gone in 3.2.0. If you had it scripted against `POST /api/server/product/repair`, that endpoint now returns 404. Use Uninstall + Install for a true repair.

- **`docker_host` field dropped from `servers.json`** — Every server entry used to require a `"docker_host": "ssh://<user>@<host>"` line. Turns out MIM was reading the value into memory and writing it back out but **never actually using it for anything** — all the docker work runs through the SSH connection MIM already builds from `ssh_host` + `ssh_user` + `ssh_password`. The field is gone from the Config page form, the API, and the example config in 3.2.0. Your existing `servers.json` files keep working unchanged — MIM ignores the field on read, and the next time you save a server through the UI the line is dropped automatically. Or just delete the `docker_host` line by hand from your config now; MIM doesn't care either way.

### Compatibility

- **`POST /api/server/product/repair` returns 404** — the half-implemented Repair flow has been removed. No replacement endpoint; use Uninstall + Install.
- **`product-inventory.json` migrates automatically on first boot.** No operator action required. Your existing file is rewritten in place to the new format (the migration is idempotent — running 3.2.0 a second time on an already-migrated file is a no-op).
- **If you'd previously hand-edited `product-inventory.json`** with an entry under an IP that doesn't match any server in your `servers.json`, that entry will land in the new `_orphans` array after migration and show up in the orphan banner. Resolve via the UI or delete it from the JSON directly.
- **`docker_host` is no longer part of `servers.json`** — see the bullet above. MIM ignores the field if it's still in your file; first UI save drops it. No operator action needed unless you want to tidy up by hand.

---

## v3.1.2

MIM now tells you when there's a newer version available, so you stop finding out about updates months later from a Telegram message. A small badge appears next to the version link in the footer when a new release ships, the `/version` page picks up a new Updates card, and you can dismiss the badge per-version or turn the check off entirely if you'd rather not have it. This closes the loop on the same feature that already shipped in GSS and GSSM earlier this cycle — all three products now share the identical operator experience.

### New Features

- **Update-available check** — MIM fetches a small JSON file from `get.mmfpsolutions.io` on startup that describes the latest MIM release. When your running version is behind, a small orange **update** badge appears next to the version link in the footer of every page. Click the badge for a modal showing your current version, the latest version, the release date, and a link to the release notes. If the new release is also above the minimum-recommended threshold (e.g. a security-relevant fix), the badge turns red and reads **critical** instead — same modal, different urgency.

  The check runs once on startup and caches the result for 24 hours; there's no background polling or periodic phone-home. You can force an immediate refresh from the new Updates card on the `/version` page via the **Check Now** button (the refresh-arrow icon in the Updates section header).

- **Updates card on the `/version` page** — A new section between Runtime Status and License shows your current version, the latest version, when the latest was released, a link to the release notes, and when MIM last checked. The **Check Now** button bypasses the 24-hour cache and re-fetches immediately. If you've dismissed the badge for the current version (see below), a "Re-enable for this version" link appears here so you can change your mind.

- **Per-version dismiss** — Inside the modal, **"Don't show again for this version"** hides the badge across all pages until a newer version is published. Once a new release ships, the badge reappears with the new version's details — your dismissal is per-version, not permanent. The dismissed state lives in your browser's local storage (it doesn't sync across browsers).

- **Opt-out via config** — If you don't want MIM checking at all (running on an isolated network, behind a strict outbound firewall, or just personal preference), add `"updates": { "enabled": false }` to the `settings` block of your `config/servers.json`. The check never runs, no badge ever appears, and the `/version` Updates card shows the status as Unknown.

  **Privacy note** — the check is a one-way pull only. MIM downloads the JSON file from `get.mmfpsolutions.io` (which announces the latest version) and compares against your installed version locally. **No data about your install is sent.** No hostname, no machine ID, no version-ping, no telemetry.

  **No operator action required on upgrade** — defaults to enabled with the right URL. If you'd previously set `"updates": { "enabled": false }` in your config (manually adding the block on a prior install), that opt-out is preserved. If your `config/servers.json` has no `updates` block under `settings` — which is what every existing install will look like on first upgrade to 3.1.2 — defaults are applied in memory only; your file on disk is not rewritten.

- **Fails silently if offline** — If `get.mmfpsolutions.io` is unreachable for any reason (your MIM install is on an isolated network, your firewall blocks it, the CDN is having a bad day), MIM simply shows no badge and the `/version` Updates card displays Unknown. No error notifications, no log noise — the update check is best-effort and never gets in the way of your dashboard working.

---
