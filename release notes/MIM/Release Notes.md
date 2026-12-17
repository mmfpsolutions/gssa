# MIM Release Notes
## v4.x Series

## v4.0.1

**Easier on a phone.** Every page of MIM now fits a phone's screen: wide tables keep their first
column in view while you swipe, buttons come first, and text wraps far less. A few things are tidier
on a desktop too.

> **No operator action required on upgrade.** There are no configuration changes.

### On a phone

- **Names stay in view.** Swipe a wide table sideways and its first column stays put, so you always
  know which row you are reading. Tablets do this too.
- **Containers** is a table, one line to a container, instead of a stack of cards. Start, Stop,
  Restart, Logs and Inspect come straight after the name. A long name is shortened to 14 characters.
- **Products** is a table for each section, about half as long to scroll. The version is under the
  name and the buttons are beside it. Swipe for the algorithm, timezone, description and
  documentation link.
- **Monitoring:** the host stays in view and values stay on one line. A table you have swiped stays
  where you left it when the page refreshes.
- **Configuration:** the Servers and Hosts to watch tables keep the name in view.
- **Inspect:** a container's details are one column. Long names no longer run over their values.
- **OS updates:** the tick box and the package stay in view, and versions stay on one line.
- **Less wrapping everywhere else,** with less empty space at the sides of the cards.

### On every screen

- **Storage is a table,** with the same usage dial. It now shows the **free** space on each volume as
  well as used and total.
- **Sensors is a table,** with the high and critical limits in columns of their own.
- **Buttons come straight after the name** in three more places: the Containers table, Servers on the
  Configuration page (Edit and Delete), and Log Files on the Logs page (Download).
- **SSH Availability on the Monitoring page starts with the host,** then its status, like the other
  two tables there.
- **Log lines break between words,** not in the middle of one.

### Good to know

- **Shortened names are only shortened on the screen.** A desktop shows a container's whole name, and
  the Start, Stop and Restart confirmations always name it in full.
- **A long volume path is cut from the front** on a phone or a tablet, because its end is what tells
  volumes apart: `/mnt/storage/backups/digibyte` shows as `…/digibyte`.

## v4.0.0

**Themes for MIM, including themes of your own.** A theme is a picture behind MIM's pages with its
own colours on every page. Six come with MIM, and with a license you can make up to five of your own
from your own picture and your own colours. This release also fixes two faults in saving settings
and one in installing GoSlimStratum from MIM.

> **No operator action required on upgrade.** MIM keeps the look it has until you choose a theme.

The settings are in the [Configuration Guide](../../documents/MIM/mim-config-guide.md), under
"Themes" and "Your Themes".

### What's new

- **Themes.** Six come with MIM: **Violet Nebula**, **Northern Lights**, **Ember Silk**,
  **Hashgrid**, **Spiral Galaxy** and **Cosmic Cloud**. A theme is a picture with its own colours:
  the page title, the tabs, links, card titles, card borders and text all take the theme's colours,
  on every page. Choose one on the Config page under **General Settings > Background**, then
  **Save Settings**. It shows on the next page you open. No restart. Available to everyone, with or
  without a license.
- **Your own themes.** Make a theme from your own picture and your own colours on the new
  **Your Themes** page, opened from the link under the Background field on the Config page.
  - **Three colours.** Pick a main, a second and a third colour, and MIM works out the page, card
    and text colours from them. **Advanced** shows the ones it worked out and lets you set any of
    them yourself.
  - **Your picture.** Choose a JPEG, PNG or WebP, and MIM suggests the three colours from it. Set
    how much the picture is dimmed, and which part of it stays in view on a narrow screen.
  - **The page is the preview.** While you edit, the page you are on takes your colours and your
    picture, so you see the theme before you save it. Nothing is saved until you choose to.
  - Keep up to five, beside the six that come with MIM. A theme can also be colours only, with no
    picture.
  - Your own themes are included with any MIM license. See
    [pricing](https://www.mmfpsolutions.io/pricing.html). The six themes that come with MIM need
    no license.

### Fixed

- **Save Settings no longer resets settings the Config page does not show.** A Save on the Config
  page removed the `updates` block from `servers.json`. If you had turned the update check off
  there, it was back on after the next restart. A Save now changes only the settings the page
  shows and leaves the rest of the file alone.
- **Deleting your only server can no longer stop MIM from starting.** The Config page reported
  the delete as failed, but the server had already been removed from `servers.json`, and MIM then
  refused to start. MIM now refuses the delete and leaves the file as it was. To replace your only
  server, add the new one first, then delete the old one.
- **A GoSlimStratum installed from the Products page got a configuration file it could not
  read.** Since v2.5.4 the file MIM wrote for a new GoSlimStratum had a stray quote in it, so
  GoSlimStratum would not start. The file MIM writes is now correct. A GoSlimStratum set up by
  the CLI installer, or one that is already running, was never affected.

### Good to know

- **An upgrade does not change MIM's look.** Only a new install starts on Hashgrid. Either way you
  can change it under **Background** at any time; **None** is MIM's own look.
- **One small difference without a theme:** the figures inside the gauges, and a few pieces of text
  on the License and Products pages, now use MIM's standard text colour, two shades from the grey
  they had.
- **A GoSlimStratum you install from MIM starts on Hashgrid too.** This needs GoSlimStratum 7.0.0
  or later. One you already run keeps the background it has.
- **Status colours do not change with a theme.** Red, green and amber mean what they always did.
  Badges, action buttons and chart lines also look the same in every theme. The terminal keeps
  its own colours.
- **Your own themes are dark themes.** MIM lightens text that would be too faint, and does not
  accept a light page or card colour, because status colours, badges and charts are drawn for a
  dark page. It warns you, without stopping you, when tabs and links would be green or orange, or
  titles red.
- **Pictures.** Your browser makes a large photo smaller before sending it, and MIM keeps its own
  copy as a JPEG, without the photo's location data.
- **Deleting a theme you are using** puts the pages back on MIM's own colours. The confirmation
  says so first.
- **Your themes are kept in a `user-themes` folder** next to `servers.json`, so a backup of the
  config folder includes them.
- **Without a license,** themes you made earlier are kept where they are, and the pages use MIM's
  own colours until the license is back.
- **In `servers.json`** the setting is `background` under `settings`. A theme is a value such as
  `image-hex`.
- **If you had turned the update check off** and saved the Config page on 3.7.2 or earlier, look
  at the `updates` block in `servers.json`. If it is gone, or says `"enabled": true`, set it to
  `false` again and restart MIM. From this version it stays as you set it.
- **Going back to 3.7.x** shows MIM's own look. The theme choice is removed from `servers.json`
  the first time you save a setting or change a server there. Your own themes stay in their folder
  and are back when you upgrade again.
- **The download is about 2 MB larger,** for the six pictures.

Earlier releases: [3.x](release_notes-3.x.md).
