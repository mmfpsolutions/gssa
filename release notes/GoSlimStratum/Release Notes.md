# GoSlimStratum — Release Notes
## v7.x Series

Earlier releases: [v6.x](release_notes-6.x.md), [v5.x](release_notes-5.x.md), [v4.x](release_note-4.x.md), [v3.x](release_notes-3.x.md).

---

## v7.0.1 — Easier on a phone

**The web UI fits a phone's screen better,** with less wrapping, less scrolling and charts you can
read. A few things are tidier on a desktop too.

### 📱 On a phone

- **Coin dashboard:** the summary cards sit two to a row instead of one.
- **Names stay in view.** Swipe a wide table sideways and its first column stays put, so you always
  know which row you are reading: the worker on a coin dashboard's Miners card; the chain, rig and
  profile on the Hash Hopper page; the block height in Block History (the coin and the height on the
  Hash Hopper's); the block, transaction or time on the Earnings page; and the measurement in
  Diagnostics, where it is now the first column. Tablets do this too.
- **Global Configuration:** Configured Coins is one line to a coin, with the badge and the coin staying
  in view, so there is far less scrolling.
- **Earnings:** the totals at the top have a row each, so large numbers fit.
- **Charts are easier to read,** with more room for the graph, shorter labels and no dots over the
  lines. Tap a chart to see the values.
- **Configuration and Diagnostics pages:** the buttons at the top have room, on two rows.
- **Less wrapping:** card titles stay on one line, with their buttons underneath, on the coin
  dashboard, Block History, miner details, Network and Earnings pages. The Hash Hopper's Switch
  rules card is tidier too.

### 🐇 Hash Hopper

- **Active, Inactive and All.** The Miners card has the same buttons as a coin dashboard's, with how
  many rigs there are of each. Your browser remembers the choice.
- **The Chains table and the Switch Log are easier to read,** on a desktop too. Costs, heights and
  times stay on one line, and each switch in the log is a single line.

### 📦 Block History

- **Height is the first column,** with the date and time after it. On the Hash Hopper's Block
  History the order is coin, height, then date and time.

### 🔧 Fixed

- **Earnings:** worker names in Completed Payments and Pending Payments are now always shown as
  plain text, whatever a miner sends as its name.
- **Global Configuration:** **Run Cleanup Now** collapses with the Metrics / Database Settings section
  it belongs to.

### Good to know

- **The Hash Hopper's Miners card now starts on Active.** A rig that has left the hopper port is
  still there: choose **Inactive** or **All** to see it.

### Upgrading

Nothing to do. There are no configuration or database changes.

---

## v7.0.0 — Themes

**Themes for the web UI, including themes of your own.** A theme is a picture behind the dashboard
with its own colours on every page. Six come with GoSlimStratum, and you can make up to five of your
own from your own picture and your own colours.

> **No operator action required on upgrade.** Your dashboard keeps the background and the colours it
> has until you choose a theme.

The settings are in the
[Global Configuration Guide](../../documents/GoSlimStratum/gss-global-config-guide.md), under
"Themes" and "Your Themes".

### 🎨 Themes

- The background setting now offers six themes as well as the animations: **Violet Nebula**,
  **Northern Lights**, **Ember Silk**, **Hashgrid**, **Spiral Galaxy** and **Cosmic Cloud**.
- A theme is a picture with its own colours. The dashboard title, the tabs, links, card titles, card
  borders and text all take the theme's colours, on every page, the sign-in page included.
- Choose one under **Global Configuration > Web Server Settings > Background**. It shows on the next
  page you open. No restart.
- A new install starts on Hashgrid.
- Available to everyone, with or without a license.

### 🖼️ Your own themes

- Make a theme from your own picture and your own colours on the new **Your Themes** page. Open it
  from the Global Configuration page: the Your Themes card, or the link under the Background field.
- **Three colours.** Pick a main, a second and a third colour, and GoSlimStratum works out the page,
  card and text colours from them. **Advanced** shows the ones it worked out and lets you set any of
  them yourself.
- **Your picture.** Choose a JPEG, PNG or WebP, and GoSlimStratum suggests the three colours from it.
  Set how much the picture is dimmed, and which part of it stays in view on a narrow screen.
- **The page is the preview.** While you edit, the page you are on takes your colours and your
  picture, so you see the theme before you save it. Nothing is saved until you choose to.
- Keep up to five, beside the six that come with GoSlimStratum. A theme can also be colours only,
  with no picture.
- Your own themes need a license. See [pricing](https://www.mmfpsolutions.io/pricing.html). The six
  themes that come with GoSlimStratum do not.

### ✨ Easier to read

These apply to every install, whether or not you choose a theme.

- **Links in text are a lighter blue.** The darker blue was hard to read on the dark page.
- **Charts on the coin dashboard, the miner page and the Hash Hopper page** have lighter axis labels
  and grid lines, like the charts on the Blocks, Earnings and Network pages.
- **A few lines between table rows** that were near-white now match the other lines.

### Good to know

- **An upgrade does not change your background.** An install that never chose one keeps the Hash
  Drift animation. Only a new install starts on Hashgrid. Either way you can change it under
  **Background** at any time.
- **A theme or an animation, not both.** They are one setting. Choosing a theme turns the animation
  off. An animation, or Off, keeps the colours GoSlimStratum has always had.
- **Status colours do not change with a theme.** Red, green and amber mean what they always did.
  Badges, action buttons, chart lines and each coin's own tab colour also look the same in every
  theme.
- **Your own themes are dark themes.** GoSlimStratum lightens text that would be too faint, and does
  not accept a light page or card colour, because status colours, badges and charts are drawn for a
  dark page. It warns you, without stopping you, when tabs and links would be green or orange, or
  titles red.
- **Your picture is shown on the sign-in page too,** like any theme. Anyone who can open your
  sign-in page can see it.
- **Pictures.** Your browser makes a large photo smaller before sending it, and GoSlimStratum keeps
  its own copy as a JPEG, without the photo's location data.
- **Deleting a theme you are using** puts the dashboard back on GoSlimStratum's own colours and the
  Hash Drift animation. The confirmation says so first.
- **Your themes are kept in a `user-themes` folder** next to `config.json`, so a backup of the config
  folder includes them.
- **Without a license,** themes you made earlier are kept where they are, and the pages use
  GoSlimStratum's own colours until the license is back.
- **The setting was called Animated Background.** It is now **Background**. In `config.json` the
  field is still `animated_background`; a theme is a value such as `image-hex`.
- **Going back to 6.x with a theme chosen** shows the plain background and the usual colours until
  you choose an animation again. Your own themes stay in their folder and are back when you upgrade
  again.
- **The download is about 2 MB larger,** for the six pictures.

### Upgrading

Nothing to do. There are no configuration or database changes.

---
