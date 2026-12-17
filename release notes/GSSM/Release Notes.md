# GSSM Release Notes
## v6.x Series

## v6.0.1

**GSSM is easier to use on a phone.**

> **No operator action required on upgrade.** If you use GSSM's sign-in, we recommend updating.

### Improved

- **Configuration tables on a phone.** The Miners, Pools and Nodes tables on the Configuration page now show everything on a phone. The order and name stay in view, the buttons come next, and you swipe for the rest: status, address, port, type and coin. The Coin Map tables work the same way. On a desktop, the buttons now come straight after the name there too.

- **Detail pages on a phone.** On the miner, pool and node detail pages, the first column of each table stays in view while you swipe, and a table keeps its place when the page refreshes. Long values no longer push the page sideways, and hashrates and balances fit their cards.

- **Historicals, Fleet View and Logs on a phone.** The tables on these pages work the same way: the miner, the time or the file name stays in view while you swipe. Fleet View shows the monthly cost on a phone again, and each log file's Download button sits next to its name.

- **Node and pool cards on a phone.** A closed card is now one row, like the miner cards, so more of them fit on the screen. Bulk Restart also shows each miner's type and uptime on a phone.

- **Charts on a phone.** The Statistics Chart and the Historicals charts are easier to read: thinner lines, shorter labels, and more room for the chart itself.

- **Sign-in.** Tightened for installs that have sign-in turned on. Nothing changes in how you sign in or use GSSM, and nothing changes if you run with sign-in off.

## v6.0.0

**Themes for the dashboard, including themes of your own, and a tighter Miners page on phones.**

> **No operator action required on upgrade.** Your dashboard looks as it did until you choose a theme.

### New

- **Themes.** The background setting now offers six themes as well as the animations: Violet Nebula, Northern Lights, Ember Silk, Hashgrid, Spiral Galaxy and Cosmic Cloud. A theme is a picture with its own colours: the dashboard title, the tabs, links, card titles, card borders and text all take the theme's colours, on every page including sign-in. Choose one under **Configuration > Application Settings > Background**. It shows on the next page you open. A new install starts on Hashgrid. All tiers.

- **Your own themes (Pro and Enterprise).** Make a theme from your own picture and your own colours, on the new **Your Themes** page, opened from the Configuration page. Pick three colours and GSSM works out the rest; choose a picture and GSSM suggests the three colours from it. The page you are editing on is the preview, so you see your colours and picture before you save. Keep up to five, beside the six that come with GSSM. A theme can also be colours only, with no picture.

- **Avg Temperature on Fleet View.** A sixth summary card shows the average temperature of the miners that are online, the same figure as on the Miners dashboard.

- **Total Shares on the Miners dashboard.** A sixth summary card adds up the accepted shares of the miners that are online, the same figure Fleet View shows. Hover it for rejected shares and the reject percentage.

### Improved

- **Summary cards on a phone.** On Miners, Pools and Nodes the summary cards now sit three to a row with shorter titles, so the first miner is near the top of the screen.

- **Fleet View summary on a phone.** The Fleet View summary cards also sit three to a row with shorter titles, and each shows one figure. The cost estimate under Total Power, the online percentage and the rejected share count are shown on wider screens; the cost by miner and the Share Distribution chart are on every screen.

- **Miner cards on a phone.** A collapsed miner card now takes one row instead of two, with everything it showed before: status, coin, name, hashrate, best share and performance. A long name is shortened to fit; open the card to see it in full.

- **Miners summary order.** Total Miners, Online, Total Hashrate, Total Shares, Blocks Found, Avg Temperature.

### Good to know

- **New installs start on the Hashgrid theme.** An install you upgrade keeps the background it has. Either way you can change it under **Background** at any time.
- **A theme or an animation, not both.** They are one setting. Choosing a theme turns the animation off. An animation, or Off, keeps the colours GSSM has always had.
- **Status colours do not change with a theme.** Red, green and amber mean what they always did. Badges, action buttons and chart lines also look the same in every theme.
- **Your own themes are dark themes.** GSSM lightens text that would be too faint, and does not accept a light page or card colour, because status colours, badges and charts are drawn for a dark page. It warns you, without stopping you, when tabs and links would be green or orange or device names red.
- **Your picture is shown on the sign-in page too,** like any theme. Anyone who can open your sign-in page can see it.
- **Pictures:** a JPEG, PNG or WebP. Your browser makes a large photo smaller before sending it, and GSSM keeps its own copy, without the photo's location data.
- **Deleting a theme you are using** puts the dashboard back on GSSM's own colours and the Nonce Hunt animation. The confirmation says so first.
- **Your themes are kept in a `user-themes` folder** next to `config.json`, so a backup of the config folder includes them.
- **The setting was called Animated Background.** It is now **Background**. In `config.json` the field is still `animatedBackground`; a theme is a value such as `image-aurora`.
- **Going back to 5.x with a theme chosen** shows the plain background and the usual colours until you choose an animation again.
- **Total Shares counts since each miner last started,** like the shares on its card. A restart sets that miner's part back to zero.

Earlier releases: [5.x](release_notes-5.x.md), [4.x](release_notes-4.x.md), [3.x](release_notes-3.x.md), [2.x](release_notes-2.x.md), [1.x](release_notes-1.x.md).
