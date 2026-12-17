# MIM Troubleshooting Guide

Symptoms, what they mean, and what to do. Many of them are not faults: they are a setting, a design choice, or something fixed in a later release.

*Current for MIM 4.0.1.*

See also the [User Guide](mim-user-guide.md) and the [Configuration Guide](mim-config-guide.md).

---

## Start Here

- **Which version are you running?** It is the version link in the footer of every page. Several entries below were fixed in a particular release, and updating is often the answer (see "Updating MIM" in the User Guide).
- **MIM's own log.** The **Logs** link in the footer shows it live, if file logging is on (Config page, Logging, **Log to File**). Without file logging, read the container's log on the MIM host: `sudo docker logs mim`. Set **Log Level** to `DEBUG` while tracking a problem down, then set it back to `INFO`.
- **The Health page** (footer) shows how long MIM has been running. A short uptime means MIM restarted recently.
- **The Monitoring page** (pulse icon) says why a watched host is failing, in a few words.

> **A note on what kind of software this is.** MIM is its own product. It is not Portainer, Cockpit or Webmin, and their settings and behaviour do not apply to it. If advice names a setting that is not in the MIM guides, the setting does not exist in MIM.

---

## MIM Won't Start, or Its Pages Are Blocked

### The MIM container keeps restarting or exits at startup

MIM refuses to start when `servers.json` fails its checks. Read the log (`sudo docker logs mim`); the last lines name the problem:

| Log says | Meaning |
|-----|-----|
| `failed to parse config JSON` | The file is not valid JSON, usually after a hand edit (a missing comma or quote). |
| `no servers configured` | The `servers` list is empty. MIM needs at least one. |
| `name is required`, `ssh_host is required`, `ssh_user is required` | That server entry is missing the setting named. |
| `either ssh_password or ssh_key_path is required` | That server has neither a password nor a key. |

Fix the file (`/data/mim/config/servers.json` on a server set up by the CLI installer) and start MIM again.

### MIM would not start after I deleted my only server (before v4.0.0)

Before v4.0.0, deleting the only server on the Config page showed a failure but had already removed the server from `servers.json`. The next time MIM started it stopped with `no servers configured`.

To recover, put a server back in `servers.json` by hand (the Example in the Configuration Guide shows an entry; leave `id` out and MIM creates one), or restore the file from a backup, then start MIM. Update to v4.0.0 or later so it cannot happen again.

### Deleting a server fails with "Failed"

From v4.0.0, MIM refuses to delete the only server, because it will not start without one. The server and the file are left as they were. To replace your only server, add the new one first, then delete the old one.

### "Server Limit Exceeded" covers every page

More servers are **enabled** than your license allows. The Config page stays reachable: open it (gear icon), then disable or delete servers until you are within the limit, or install a license that covers them. Disabled servers do not count. Tiers and limits: https://www.mmfpsolutions.io/pricing.html

### Adding a server is refused with "Server limit exceeded"

The same limit, met when adding. Save the new server with **Enabled** unticked, disable another one first, or upgrade the license.

### Settings are gone after MIM restarts

MIM saves settings to its config folder. If that folder is mounted read-only (`:ro` on the `mim` service in `docker-compose.yml`), nothing can be saved. Remove the `:ro` and recreate the container.

---

## A Server Won't Connect

### A server's pages show a connection error

MIM reaches a server only over SSH. Check, in this order:

1. **The server is up and reachable** from the machine MIM runs on.
2. **SSH Host, Port and User** on the Config page are right.
3. **The password is current.** If it was changed on the server, edit the server on the Config page and type the new one.
4. **The user may use `sudo`,** and its `sudo` password is its SSH password. MIM runs Docker and system commands with `sudo`.

For a slow or distant server, raise **SSH Timeout** on the Config page.

### A server that logs in with a key connects, but nothing works

With a key and no password, MIM has no password to give `sudo`. Give that user passwordless `sudo` (`NOPASSWD`) on the server, or add its password to the server entry as well.

Two more things about keys: the **SSH Key Path** is a path inside the MIM container (put the key in the config folder and use `/app/config/<file>`), and the key must not have a passphrase.

### The saved password shows as `****`

That is normal. MIM never shows a saved password. Leave `****` to keep it, or type a new one to change it.

### A server is missing from the tabs

It is disabled. Edit it on the Config page and tick **Enabled**.

### MIM hung on a server that had frozen (before v3.6.0)

A server that accepted the connection and then stopped responding could leave MIM waiting with no time limit. Fixed in 3.6.0: the wait now ends at the SSH Timeout.

---

## Settings That Seem to Do Nothing

### Changing Docker Timeout or Refresh Interval changes nothing

Neither is used by MIM 3.7.0. They are kept on the Config page and in `servers.json`, but nothing reads them. Pages load when you open them and when you press Refresh; the Monitoring page updates itself every 10 seconds.

### The update check came back on after I turned it off (before v4.0.0)

Before v4.0.0, **Save Settings** on the Config page removed the `updates` block from `servers.json`, so the check was on again after the next restart. From v4.0.0 a Save leaves the block as it is. After updating, look at the block in `servers.json`: if it is gone, or says `"enabled": true`, set it to `false` again (see "Update Check" in the Configuration Guide), then restart MIM.

### I edited `monitoring.json` or `notifications.json` and nothing changed

Those two files are read when MIM starts. Restart MIM after editing them by hand. (`servers.json` is different: **Reload from Disk** on the Config page re-reads it.) Changing these settings in the web UI needs no restart.

### The Logs page says file logging is not configured

The Logs page reads MIM's log file. Turn on **Log to File** on the Config page (Logging), give it a **Log File Path** such as `/app/logs/mim.log`, and save.

### Log times are in the wrong timezone

MIM's log follows its container's timezone. On the Products tab, use **Set Timezone**, then restart MIM. A product whose timezone reads **Not Set** is running on UTC.

### I can't find the Host Monitoring settings

They moved in 3.6.1, from the Notifications page to the **Config** page, in a section called Host Monitoring. The Monitoring page's **Settings** button goes straight there.

### I installed a license and nothing unlocked

Restart MIM. A license that is installed or deleted takes full effect only after a restart. This includes the Your Themes page and a theme of your own that was chosen before.

---

## Products

### A product has no Update, Config, Disable or Uninstall buttons

- **The server needs discovery.** If the page says discovery is needed, click **Discover** so MIM can record what is installed.
- **Before v3.3.1,** the buttons could be missing on a new browser or phone until Discover was clicked on that device. Fixed in 3.3.1.

### The MIM row has no Update or Config buttons

On versions before 3.2.2, MIM could get stuck after updating itself. Version 3.2.2 fixes it and repairs a stuck MIM when it starts. To get there, on the MIM host:

```
sudo docker compose -f /data/docker-compose/docker-compose.yml pull mim && \
sudo docker compose -f /data/docker-compose/docker-compose.yml up -d mim
```

### Update says an update is available, then "no change detected"

Nothing was updated wrongly: MIM pulled the image, found it unchanged, and left the container as it was.

- **On every product, every time:** fixed in **3.5.1**. It affected servers where Docker was newly installed at version 29 or later. Update MIM.
- **Still happening on 3.5.1 or later:** the check needs Docker's `buildx` plugin (`docker-buildx-plugin`). It comes with Docker's own packages and with the CLI installer. If you installed Docker another way, install the plugin.
- **Now and then on an ARM server** (a Raspberry Pi): the registry can report a different image than the one stored even when they are the same. Harmless.

### The install wizard's Next button does nothing

A bug in 3.2.0 when installing a coin node. Fixed in 3.2.1. Update MIM.

### Install fails with "missing dependencies"

The product needs another one installed on that server first. A coin node needs **GoSlimStratum**, and GoSlimStratum needs **PostgreSQL**. Install those, then try again.

### A node won't install on a Raspberry Pi or other ARM server

Bitcoin II, Bitcoin Silver and Fractal Bitcoin run on Intel/AMD (AMD64) servers only. They carry an "AMD64 only" badge in the list.

### GoSlimStratum won't start after I installed a coin node

Your GoSlimStratum is older than that coin's support. Bitcoin Cash II and Bitcoin Silver need GoSlimStratum 5.4.0 or later, WojakCoin 5.5.4, Fractal Bitcoin 5.5.5. An older GoSlimStratum does not know the coin and refuses to start once it is in its configuration. Update GoSlimStratum (the **Update** button on its row) and it will start.

### GoSlimStratum won't start right after I installed it from MIM (before v4.0.0)

From v2.5.4 to v3.7.2, the configuration file MIM wrote for a new GoSlimStratum had a stray quote in it, and GoSlimStratum could not read the file. Its log says `failed to parse config file`. A GoSlimStratum set up by the CLI installer was not affected.

Update MIM to v4.0.0 or later before installing GoSlimStratum from it. If one is already installed and will not start, open `/data/goslimstratum/config/config.json` on that server, find the line that begins `""zmq_block_notify"`, remove one of the two quotes at its start, and start GoSlimStratum again.

### Miners on my other coins disconnected when I installed or removed a node

Expected. MIM adds or removes the coin's pool in GoSlimStratum and restarts GoSlimStratum, which serves every coin on that server. Miners reconnect by themselves.

### After installing a node, my existing pool for that coin has different settings

Installing a coin's node from MIM writes that coin's pool into GoSlimStratum, replacing any pool of the same name, including its wallet address. Do not install a node from MIM for a coin you already run on that server. If it has happened, put your settings back in GoSlimStratum's web UI.

### Bitcoin Knots or Axeos Dashboard is missing from the product list

Both were removed from MIM in v3.7.1. Bitcoin Knots had been deprecated since v3.3.8 and Axeos Dashboard for longer. Neither can be installed from MIM any more.

One that is still on a server is not touched by the upgrade. It keeps running, and it now appears in the **Other** section of the Products tab: a Knots node as `btc`, the dashboard as `axeos-dashboard`. From there it can be **Updated**, **Disabled** and **Enabled**. **Disable** stops it and keeps it from starting again.

What replaces them:

- **Bitcoin Knots:** install **Bitcoin Core Node**. Miners connect to it on port **3336** (Knots was on 3335). To move over: install Core, let it finish syncing, point your miners at 3336, and only then disable Knots.
- **Axeos Dashboard:** install **GSS Miners**. Disable the dashboard first; the GSS Miners install refuses to start while the dashboard is running or enabled.

MIM can no longer uninstall either one. Disabling is enough to stop it for good. To remove it completely, this is one of the few jobs done by hand on the server. Keep a copy of the file before you edit it:

1. Disable it in the **Other** section.
2. Delete its service (`btc` or `axeos-dashboard`) from `/data/docker-compose/docker-compose.yml`. Leave `btc-core` alone: that is Bitcoin Core.
3. For Knots, remove the `BTC` coin in GoSlimStratum's own web UI. Bitcoin Core's coin is `BTC-CORE`; leave that one.
4. Delete its data folder if you want the disk space back: `/data/btc` for Knots (`/data/btc-core` is Bitcoin Core's), `/data/axeos-dashboard` for the dashboard.

### A red banner says "This server's compose file has an error"

From v3.7.1 the Products page asks Docker on that server to read `/data/docker-compose/docker-compose.yml` each time it opens. The banner means Docker refused the file. The text in the box is Docker's own message, and it usually names the line.

While the banner shows, Install, Update, Disable and Enable fail for **every** product on that server, not only the one with the mistake, because Docker reads the whole file for each command. Containers that are already running keep running.

What to do:

- **The message says `mapping key "profiles" already defined`:** a product was disabled twice by an older MIM. Press **Enable** or **Disable** on that product; either one repairs the file. See "Docker commands fail on a server after a product was disabled from two MIMs" below.
- **Anything else:** the file was edited by hand and has a mistake. This is fixed on the server. Keep a copy of the file, correct the line Docker names, and reload the Products page. The banner goes as soon as Docker accepts the file.
- **The message is about a missing file**, such as an `env_file` that is not there: the compose file is fine but points at something that does not exist. Put the file back or remove the line that refers to it.

MIM does not change the file for you, apart from the repair above.

### A product I disabled in one MIM still shows as running in another

Fixed in v3.7.1. Before that, each MIM kept its own note of which products were disabled and only compared it with the server when you ran **Discover**. From 3.7.1 the Products page reads the server every time it opens.

On an older version, run **Discover** on that server in the MIM that is out of date. Do not press Disable there: see the next entry.

### Docker commands fail on a server after a product was disabled from two MIMs

Before v3.7.1, disabling a product from a second MIM that did not know it was already disabled wrote the "disabled" setting into the server's compose file twice. Docker then reports a syntax error in the compose file and refuses every command for that server, so products there will not start, stop or update.

Update MIM to 3.7.1 or later, open that server's Products tab, and press **Enable** or **Disable** on the product that was disabled twice. Either one repairs the file.

### Uninstalling a node deleted my blockchain

Uninstalling a coin node removes its data folder. To stop a node and keep its data, use **Disable**.

### Uninstall fails saying it can't find the product's configuration

MIM reads what it needs for an uninstall from the product's files on the server. If those were deleted by hand, MIM cannot finish and says so. Remove what is left over SSH.

### An amber banner says products from unknown IPs need attention

MIM holds a record of products under a server address it no longer knows, usually after a server changed IP. Click **Resolve** and either assign the record to one of your servers or delete it.

### A product's version shows as a dash

MIM shows the version the running container reports. Where the image does not report one it can trust, it shows a dash.

### A product's timezone still shows the old zone

**Set Timezone** writes the setting but does not restart anything. Restart that product to pick it up.

### Payouts fail with "insufficient funds" on a pool MIM created

This is a GoSlimStratum setting, **Maturity Confirmations**, set lower than the coin requires. Dogecoin needs 240: Dogecoin pools created by MIM before 3.4.0 were given 100. Bitcoin Silver needs 200. Correct the value in GoSlimStratum; see the GoSlimStratum guides.

---

## OS Updates

### Check for Updates fails or lists nothing

The Updates page uses `apt`, so it works on Debian-family servers such as Ubuntu. It also needs `sudo`: see "A Server Won't Connect".

### An update failed because something else was using apt

Another process (often the system's own automatic updates) held `apt`. From 3.6.0 MIM waits up to 2 minutes for it. On an earlier version, try again in a few minutes.

### MIM went down in the middle of an upgrade and the server's packages are half-installed

This happens when Docker is upgraded on the server MIM itself runs on: restarting Docker stops MIM, which stops the upgrade. Log in to that server over SSH and run:

```
sudo dpkg --configure -a
```

To avoid it, leave Docker packages unticked on the MIM host (they are unticked by default and marked **risky**) and upgrade Docker there from a terminal session.

### A red banner says a reboot is required

One of the upgraded packages, usually a kernel, takes effect only after a reboot. MIM never reboots by itself. Use **Restart** on the Server tab when it suits you.

### Why are some updates unticked?

Packages marked **risky** (kernel and Docker) start unticked so they are not upgraded by accident. Tick them deliberately; MIM asks you to confirm.

---

## Monitoring and Notifications

### The Monitoring or Notifications page says "License required"

Notifications, Host Monitoring and scheduled OS update checks need a MIM license. See https://www.mmfpsolutions.io/pricing.html. Checking and installing OS updates by hand stays free.

### I get no alerts at all

Every one of these must be true. Work down the list:

1. **Notifications page:** **Send notifications** is ticked.
2. **Notifications page, Events:** the event is ticked, and at least one channel is ticked under it.
3. **Notifications page, Channels:** that channel is itself enabled. A channel shown as "(off)" under an event is selected but not enabled.
4. **Config page, Host Monitoring:** **Monitor hosts** is ticked.
5. **Config page, Host Monitoring:** the host is **Armed**, with the check you expect ticked: **SSH check**, **OS updates** or **Reboots**.

Then press **Send Test** on the channel. Send Test works even when "Send notifications" is off, so a test that arrives proves the channel only, not the rest of the list. If the test fails, the message says why.

### A host is down but I got no "host down" alert

- **It was already down when MIM started** (or when monitoring was switched on). MIM alerts on changes it sees, so it does not report a host that was down from the start. You will get "host back up" when it returns.
- **It is the server MIM runs on.** If that server goes down, MIM goes down with it and cannot send anything. To watch it live, use a MIM on another machine. With **Reboots** on for it (v3.7.0+), MIM does tell you afterwards that it rebooted.
- **The outage was shorter than the check allows.** See "A host froze or rebooted and I got no alert".
- **Not enough time has passed.** See the next entry.

### A host froze or rebooted and I got no alert

The SSH check reports a host down only after `failures_to_down` failed checks in a row. A host that hangs and is reset, or reboots, within that time never reaches the count, so no "host down" is sent. With a long **Check every (seconds)**, that window is several minutes: at 300 seconds and 3 failures it is about 10.

Turn on **Reboots** for that host (Config page, Host Monitoring, v3.7.0+), and tick **Host rebooted** under Events on the Notifications page. Reboot detection does not depend on catching the outage: it sees that the host has booted again, however short the gap, and says whether the shutdown was clean or unplanned.

From 3.7.0 MIM's log also records each failed SSH check ("check failed (1 of 3)"), so a single miss can be seen afterwards.

### The alert took several minutes

By design. A host is reported down after `failures_to_down` failed checks in a row (3 by default), one every `interval_seconds` (60 by default), so 2 to 3 minutes with the defaults. This keeps a brief network blip from alerting. Both are on the Config page under Host Monitoring.

### A host shows "Checking" on the Monitoring page

MIM has not decided yet. A host shows Checking from the moment monitoring starts until its first successful check, or until it has failed enough checks in a row to be called Down.

### Several hosts went down but I got one alert and then a summary

That is rate limiting. The first alert goes out at once, and the rest arrive as one summary when the batch window closes (60 seconds by default). Settings are on the Notifications page under Rate Limiting.

### What the Detail column means for a failing host

| Detail | Meaning |
|-----|-----|
| `timed out connecting` | No answer at all: the host is off, frozen, or unreachable on the network |
| `connection refused` | The host is up but nothing is listening on the SSH port |
| `host unreachable` | No network route to the host |
| `cannot resolve host` | The host name could not be looked up |
| `connected but no SSH banner` | The connection opened but the SSH service never answered: the sign of a hung server |
| `unexpected banner` | Something other than SSH answered on that port |

### A reboot alert says "Unknown", or that MIM couldn't read the journal

MIM found the reboot but could not tell whether the shutdown was clean. To read the previous boot's journal it uses `sudo`:

| Reason given | Meaning |
|-----|-----|
| `sudo failed` | `sudo` did not accept the password MIM has for that server, or the server uses a key with no password and has no passwordless `sudo`. See "A Server Won't Connect". |
| `no earlier boot in its journal` | The host keeps no journal from before this boot (the journal is not stored on disk, or the host does not use systemd). |
| `timed out reading its journal` | The host did not answer in time. |

The reboot itself is real in every case. Nothing needs changing on the host beyond `sudo` working for the SSH user.

### A reboot is marked "Unplanned" but I restarted the server myself

MIM calls a reboot clean when the system logged a normal shutdown. A reboot that skips that, such as `reboot -f`, the SysRq key, holding the power button, or a reset from a hypervisor, logs nothing and is marked unplanned. A normal `sudo reboot`, the **Reboot** button on the Server tab, and an update's restart are all clean.

### I turned on reboot detection and got no alert for a reboot

- **A host's first check is silent.** It records the current boot. Reboots after that alert.
- **The event is off.** After upgrading to 3.7.0, **Host rebooted** on the Hosts row (Notifications page, Events) is off until you tick it.
- **It is reported at the next check,** not at once. **Check every (minutes)** under Reboot detection on the Config page sets how soon; the default is 5.

### The "last log entry" time doesn't match when the host froze

It is the last thing the previous boot wrote to its log, which can be minutes before a hang. It tells you the host was still alive then, not the exact moment it stopped.

### MIM's address got banned by fail2ban, sshguard or CrowdSec

Each SSH check appears in the host's login log as a connection that closed before logging in. Add MIM's address to the tool's allow list (for fail2ban, `ignoreip` in `jail.local`).

### I turned on OS update checks and got no notification

- **A host's first check is silent.** It records what is already pending without sending it. The Monitoring page shows all of it. You are told about updates that appear after that.
- **The event is off.** After upgrading from 3.5.x, **OS updates** under Events on the Notifications page is off until you tick it and choose a channel.
- **Only Security and Risky updates alert by default.** Tick **All updates** (Config page, Host Monitoring) to hear about the rest.
- **An update is reported once,** not every day it stays pending.

### The OS Updates section says "Couldn't check"

The check could not log in or list packages. The host keeps its last figures and MIM tries again every hour. This is separate from the host being down.

| It says | Meaning |
|-----|-----|
| `can't connect` | The host did not accept the SSH connection |
| `login failed` | The saved SSH user, password or key was refused |
| `timed out` | The check took longer than 5 minutes |
| `couldn't list packages` | `apt` could not list the pending updates |

### The OS Updates section says package lists couldn't be refreshed

MIM listed the pending updates but `apt update` did not run, so the list may be out of date. `sudo failed` means `sudo` did not accept the password MIM has for that server (or, on a key-only server, there is none: see "A Server Won't Connect"). `apt update failed` means `apt` itself reported an error; run `sudo apt update` on the server to see it.

### I installed updates in a terminal and the Monitoring page still shows them

MIM cannot see updates installed outside it. The figures catch up at the next scheduled check. To refresh now, click **Check** on that server's Updates page.

### I rolled back to an older MIM and my monitored hosts are unticked

The way watched hosts are stored changed in 3.6.0. After rolling back to 3.5.x, tick your hosts again.

### I didn't get the "MIM shutting down" alert

- **The event is off by default.** Tick **MIM shutting down** under Events on the Notifications page and choose a channel.
- **MIM can only send it when it is stopped in an orderly way** (stopped, restarted or updated). A power cut or a crash gives it no chance.
- MIM sends the alert in the first few seconds of shutting down, which fits inside Docker's default 10 seconds. New installs allow 120 seconds as headroom; on an install made before 3.5.0 you can add `stop_grace_period: 120s` to the `mim` service in `docker-compose.yml`.

---

## Themes (v4.0.0+)

### I chose a theme and the page did not change

A theme shows on the next page you open, not on the page you chose it on. Check that you clicked **Save Settings** after picking it under **Background**, then open any other page. If you set `background` in `servers.json` by hand, click **Reload from Disk** on the Config page or restart MIM.

### The Your Themes page says "License required"

Themes of your own need a MIM license. See https://www.mmfpsolutions.io/pricing.html. The six themes that come with MIM need none: choose one on the Config page under **General Settings > Background**.

### MIM went back to its own colours, or Background shows "Your theme (not available)"

The theme that was chosen is one of your own and MIM cannot use it now. The usual causes:

- **There is no valid license.** The Your Themes page will say "License required". Your themes are still in their folder, and the choice is kept. Once a license is installed and MIM has restarted, the theme is back without choosing it again.
- **The theme was deleted,** or its folder is missing from `user-themes` in the config folder (after restoring an older backup, for example). Choose another under **Background** and save.

While the list shows **Your theme (not available)**, saving the Config page for another reason does not change the choice.

### Background shows "Theme not in this version"

`background` in `servers.json` names a theme this MIM does not have: one from a newer MIM, or a mistyped value. MIM shows its own colours and keeps the value. Choose a theme from the list and click **Save Settings**, or update MIM.

### Add Theme is greyed out

You have five themes, which is the limit. Delete one to add another.

### My picture was refused

| Message | Meaning |
|-----|-----|
| `That file is not a picture this browser can read` | Your browser could not open the file. Use a JPEG, PNG or WebP. |
| `That picture could not be made small enough` | Your browser shrinks a large photo before sending it, and this one stayed over the limit. Crop it or save it smaller first. |
| `The picture is too large. The limit is 2 MB.` or `The picture can be up to 2560 pixels on its longest side.` | The limits for a stored picture. Your browser normally makes a photo fit before it is sent. |
| `The picture must be a JPEG.` | MIM stores pictures as JPEG, and the page converts a PNG or WebP for you. You will only see this if a picture is sent to MIM some other way. |

### A colour was refused, or my text colour changed

- **"The background and card colours must be dark."** MIM's status colours, badges and charts are drawn for a dark page, so a light page or card colour is not accepted. Pick a darker one, or use **Back to worked-out values** under Advanced.
- **"Text was lightened so it stays readable on the cards."** Not an error. The text colour you set was too faint against the cards, so MIM uses a lighter one.
- **"Tabs and links will be green…", "…orange…" or "Titles will look red…"** These are warnings. You can save anyway; MIM uses those colours for running, warning and stopped, so the theme may be harder to read at a glance.

### Text is hard to read over my picture

Raise **Dimming** for the theme on the Your Themes page (it goes up to 80%), or use a darker picture. **Keep in view** changes which part of the picture a narrow screen shows, which can move a bright area out from behind the text.

### I restored my config folder and my themes are missing

MIM reads the `user-themes` folder when it starts. Restart MIM after restoring or copying the folder. No more than five themes are used.

---

## Display

### A container's name or a volume's path is cut short

On a phone or a tablet, from v4.0.1, a name on the Containers page is shortened to 14 characters, ending in "…", and a long volume path on the Server page is cut from the front, starting with "…". Only the display is shortened. Open MIM on a desktop to see it in full; for a container, **Inspect** shows the whole name too.

### I can't see all of a table's columns on my phone

Swipe the table sideways. From v4.0.1 the name stays in view while the other columns move.

### Text runs together on the Inspect page on a phone (before v4.0.1)

Long label names ran over their values. Fixed in 4.0.1. Update MIM.

### Charts or the terminal are blank

Before 3.6.1 the charts and the terminal loaded their code from an outside website each time, so they did not appear when the browser had no internet access. From 3.6.1 that code is part of MIM. Update MIM.

### Copy buttons do nothing

Before 3.2.0 the Copy buttons (Inspect page, log viewers) did not work when MIM was opened over plain `http://`. Fixed in 3.2.0.

### The Sensors card is empty or shows little

MIM shows what `lm-sensors` reports on that server. Install `lm-sensors`, run `sudo sensors-detect` once, and reload. Some boards need an extra driver before fan speeds and voltages appear at all.

### There is no update badge, or the Version page says Unknown

MIM could not reach `get.mmfpsolutions.io`, or the update check is turned off in `servers.json`. Either way MIM carries on working. See "Update Check" in the Configuration Guide.

### The Health page shows zeros under Garbage Collection

MIM has only just started. The figures fill in as it runs.
