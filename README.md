# LEDBoard

A scoreboard for Raspberry Pi RGB LED matrices: **live sports scores, Spotify, Plex, and Home Assistant**, all managed from a **web UI with a live preview** of the panels.

It's built for two chained 64×32 panels (128×32), and the layouts scale to other sizes.

| Board | What it shows |
|---|---|
| **Sports** | One board per league, using ESPN's free API (no key needed): NFL, NBA, MLB, NHL, college football and basketball, WNBA, MLS, EPL, La Liga, Bundesliga, Serie A, Ligue 1, Champions League. See [Sports](#sports) for the settings and the live-game details each sport shows. |
| **UFC** | The next event's countdown, the fight card with fighter headshots (or flags) and records, live round and clock, results (KO/TKO, submission, decision with the round and time), a winner celebration for your favorite fighters, and the upcoming event schedule. See [UFC](#ufc). |
| **Now Playing** | Album art, scrolling title and artist, and an animated wavy progress bar (Material 3 style; a straight bar is an option), from a **Home Assistant media player** (HA's Spotify integration, Sonos and so on) or directly from the Spotify API. It's skipped when nothing is playing and can take over the display while music plays. |
| **Xbox** | What you're playing on Xbox or PC Game Pass, with game art and a session timer, plus your profile and stats (gamerscore and more), from Home Assistant's Xbox integration. Just enter your gamertag. |
| **Steam** | What you're playing on Steam: the game icon, name, session time and total hours. It can take over the display while you play, and supports several players. Also "friend now playing" and "achievement unlocked" (with how rare it is) screens. |
| **Plex** | Active streams (movies, TV, music) with the poster, title, S/E or artist, who's watching, and a wavy (or straight) progress bar. You can filter by user. Plus a carousel of recently added movies and episodes. |
| **Gaming PC** | A live graph of your PC's stats (load, temperatures, memory, power, fans, clocks, network) from LibreHardwareMonitor or Home Assistant. You pick up to 4 lines and their colors. |
| **Server Status** | Your Uptime Kuma monitors: green/red dots and response times, and an automatic critical alert when one goes down that clears when it's back. |
| **Home Assistant** | Any entities (sensors, locks, doors, lights, thermostats, and so on) at 1, 2 or 3 per screen, with automatic formatting and colors. |
| **3D Printer (Klipper)** | Print progress from Klipper via Moonraker: the model thumbnail or a live camera snapshot, progress, time left or finish time, layer, nozzle and bed temperatures, and paused, finished and error states. |
| **Weather** | Animated icons (spinning sun, drifting clouds, falling rain and snow, lightning flashes, fog, wind), current conditions, a 4-day forecast and a 24-hour temperature and rain graph. Data comes from Open-Meteo (free, no key) or your Home Assistant weather entity. |
| **Clock** | The time and date. Every piece of text (time, AM/PM, date, an optional extra line) has its own font size, color and format. It's also the fallback when nothing else has content. |
| **Custom message** | Your own text in the rotation. You can also flash a one-off message from the UI or API. |
| **Ambient** | Relaxing animations: fireplace, Matrix rain, starfield warp, plasma, lava lamp, Game of Life. Use them in the rotation, as the "nothing to show" screen, or during quiet hours. |
| **Severe Weather Alerts (US)** | National Weather Service warnings for your location interrupt the display. Extreme ones, such as tornado warnings, repeat and wake the display until dismissed. |

Also included:
- **[Alerts](#alerts)**: animated, prioritized interruptions such as the doorbell, washer finished or garage open.
- **[Home Assistant control over MQTT](#home-assistant-control-mqtt)**.
- **[One-click updates and backups](#updates-and-backups)**.
- **[Next-game countdowns, standings and the playoff picture](#sports)**.
- **[Scoring play recaps](#sports)** after favorite-team celebrations.
- **[A UFC board](#ufc)**: event countdowns, fight cards, live rounds and results.
- **[Transitions](#global-settings-settings-tab)** between boards: slide, push up, wipe, fade or dissolve.
- **[Sun-following brightness](#global-settings-settings-tab)**.
- **[A combined ticker](#global-settings-settings-tab)**: all boards in one continuous scroll.

A compact live preview stays pinned under the header as you scroll down. Tap it to jump back to the controls. The web UI also covers: board order, enable and disable, per-board settings, "show now", next and pause, power, a brightness slider, quiet hours (dim, off or ambient on a schedule), global scroll defaults, hardware settings, optional password protection, and a status page with errors.

## Install on the Pi

```bash
sudo git clone <this repo> /opt/ledboard
cd /opt/ledboard
sudo ./install.sh
```

The installer does the following:

- Creates a Python venv and installs the [hzeller/rpi-rgb-led-matrix](https://github.com/hzeller/rpi-rgb-led-matrix) Python bindings. It downloads a pre-built copy from this repo's `rgbmatrix-wheels` release, which takes seconds. It only compiles on the Pi if no pre-built copy matches your OS. To rebuild the pre-built copies, run the **Build rgbmatrix wheels** workflow from the Actions tab.
- **Imports your panel settings from `/etc/sportsmatrix.conf`** if you were running rgb-led-matrix-sports-premium. This covers the hardware mapping, chain length, brightness and so on.
- Offers to **stop and disable the `sportsmatrix` service**, because only one program can drive the panels at a time. To go back later, run `sudo systemctl disable --now ledboard && sudo systemctl enable --now sportsmatrix`.
- Blacklists the onboard sound driver if it's loaded, which the matrix library requires. That step needs a reboot.
- Installs and starts the `ledboard` systemd service.

Then open **`http://<pi-ip>:8080`**.

Useful commands:

```bash
journalctl -u ledboard -f          # logs
sudo systemctl restart ledboard
sudo nano /etc/ledboard/config.json  # everything in the UI is stored here
```

## Install the web UI as an app (Android / iPhone)

The web UI is an installable app (a PWA) with its own icon, a full-screen window and offline start-up. Browsers only install apps from **https://** addresses, though, and the Pi serves plain `http://`. Pick one of these options.

### Option A: Tailscale (recommended)
This gives a real HTTPS address that also works away from home.

1. In the Tailscale admin console, open **DNS** and turn on **MagicDNS** and **HTTPS Certificates**. This is a one-time step.
2. On the Pi, run:
   ```bash
   sudo tailscale serve --bg 8080
   ```
   It prints an address like `https://pisports.your-tailnet.ts.net`, and keeps serving it after reboots.
3. On your phone, with the Tailscale app connected, open that address in **Chrome**.
4. Tap **Install app**, either in LEDBoard's header or in Chrome's ⋮ menu.

On an iPhone, open the address in Safari and use Share → **Add to Home Screen**.

### Option B: Home Wi-Fi only, no Tailscale
1. In Chrome on the phone, open `chrome://flags/#unsafely-treat-insecure-origin-as-secure`.
2. Enter `http://<pi-ip>:8080`, set the flag to **Enabled**, and relaunch Chrome.
3. Open LEDBoard and choose **Install app**.

### Option C: A plain shortcut
Chrome's ⋮ menu → **Add to Home screen** works on `http://` too. It opens in a normal browser tab instead of its own app window.

The app always loads the latest UI from the Pi, so updating LEDBoard updates the app as well.

## Setting up integrations

All of this is done in the web UI under **Boards → ⚙**. Enabled boards are listed first, in rotation order. Disabled boards sit below them and are hidden until you click **Show disabled boards**. Turning a board on adds it to the end of the rotation.

### How the settings are organized

Every board's settings follow the same order, under four headings:

- **Basics**: what the board is about (teams, fighters, server address, location…) and the **Preview** buttons. Only these sections start open.
- **Screens**: one section per kind of screen, in the order you'd see them. Each holds that screen's on/off switch, design and options.
- **Look**: pictures, logos and text colors.
- **Advanced**: refresh intervals, seconds per screen and scroll mode.

Each section remembers whether you left it open or closed. On the **Boards** tab, the chips above the list filter it by category (Sports, Media, Home & status, Display). The rotation order is the same whichever filter is on.

### Scroll mode (every board)
Every board has a **Scroll mode** switch. When it's on, the board's slides scroll across the display one after another, like a ticker, instead of showing one at a time.

The speed (20 px/s by default) and the gap between slides are set once for all boards under **Settings → Defaults for all boards**. If you fill in a board's own speed or gap, that board uses its own value.

**Run neighboring scroll-mode boards back to back** (also under **Defaults for all boards**, off by default): when boards next to each other in the rotation are all in scroll mode, they become one continuous ticker. The next board follows right behind the last slide instead of after a blank screen.
- Boards with nothing to show are skipped, so they don't break the run.
- Each board keeps its own gap between its own slides. The space between one board and the next is **Gap between boards in a run**, which appears once the switch is on. Leave it blank to use the global gap; 0 butts the boards right up against each other.
- **Speed of a run** (appears once the switch is on) gives every run one speed. Left blank, a run uses its boards' own speed, or the global speed if their speeds differ.
- **Show** on a board in the middle of a run starts the ticker from that board.

### Global settings (Settings tab)
- **Defaults for all boards**: scroll mode speed and gap.
- **Transitions**: how the display changes from one board to the next: slide, push up, wipe, fade (through black), dissolve, random, or off. Set the length (0.4–0.8 s looks smooth) and whether to use it between boards only or between every screen. Alerts and takeovers always cut in instantly.
- **Combined ticker**:
  - All enabled boards' slides scroll by as one continuous line, with fresh data on every pass.
  - You can set the speed and gap, and a pause on each slide once it's fully on screen.
  - Alerts, scoring celebrations and team takeovers still interrupt it.
- **Automatic brightness**:
  - **Follow the sun**: uses the brightness slider during the day and eases down to a night level after sunset, through twilight.
  - The sun's position is calculated for your location, or the Weather board's location if you don't set one.
- **Quiet hours**: dim the display, turn it off, or show ambient animations (dimmed) between two times. Critical alerts still wake the display.
- **General**:
  - the board shown when nothing else has content (the clock by default)
  - the web UI port
  - an optional web UI password

The **Display** tab has brightness, frame rate and panel hardware settings. Brightness is also the slider at the top of the page.

### Sports
Each league is its own board, so it has its own place in the rotation and its own settings. Turn on the leagues you want, then open one with ⚙.

Every board's settings are in collapsible sections: tap a section's name to open or close it (the number shows how many settings it holds). The first section starts open, and the web UI remembers which ones you leave open. A league board's sections, top to bottom:

| Section | What's in it |
|---|---|
| **Teams** | favorites, favorites only, take over, spoiler mode |
| **Preview** | sample live / upcoming / final games and the next-game countdown |
| **Which games** | live only, how long finals stay, how far ahead upcoming games show, most games per rotation |
| **Between games** | next-game countdown and its design, standings, playoff picture |
| **Upcoming games** | team color accents, records, TV network (and its logo), betting line |
| **Live games** | layout, team color accents (Classic layout), detailed info, last play, score flash, goal animation |
| **Final scores** | team color accents, updated records |
| **Celebrations** | celebrations, extra scoring types, scoring play recap, Simulate |
| **Logos** | abbreviations, LED color enhancement, edges, dark-background logos |
| **Text colors** | scores, clock, info, loser's score, abbreviations |
| **Timing** | seconds per screen, refresh intervals |
| **Scroll mode** | ticker-style scrolling for this board |

In more detail:

- **Teams**
  - Favorite teams, as ESPN abbreviations such as `BUF, KC`. Favorites are shown first.
  - Only show favorites.
  - **Take over** the display while a favorite is playing.
  - **Spoiler mode**: hides the scores of your favorites' games.
- **Which games** and **Between games**: live only, final scores and how long they stay, upcoming games as game cards and how far ahead, the next-game countdown, and the maximum number of games. For a favorite team it goes:
  1. **Live**: the game card.
  2. **Final**: the final score, for the set number of hours **after the game ends** (24 by default).
  3. **Next-game countdown**: once the final is gone, your team's next game (logos, countdown, kickoff time, opponent, TV) until...
  4. **Upcoming**: ...kickoff is within the "game cards" window (48 hours by default), when it shows as a regular upcoming game card.

  The countdown appears per team: with the default setting it shows whenever *your team* has no game on the board, even if other teams' games are showing.

  **Playoffs:** postseason games show like any other game (as upcoming cards and in the countdown). The info line adds the round and series, shortened to fit (for example "WEST RD1 G4" and "STL LEADS 2-1"). The next-game lookup checks the playoff schedule as well as the regular season, for soccer also the upcoming fixtures, and the league's scoreboard for the next three weeks (which catches newly scheduled playoff games). In the offseason it looks at next season's schedule, as soon as ESPN has published it.

  **Count down through the offseason** (per league, under **Between games**, on by default):
  - **On**: between seasons the countdown shows your team's next game, including spring training / preseason (labelled as such).
  - **Off**: preseason games are skipped, and the countdown to the **season opener** only appears in the last days before it, set with "...otherwise start counting down this many days before the opener" (14 by default). In-season and playoff countdowns are not affected. The Status tab shows when a hidden opener countdown will start.

  **Countdown design** (under **Between games**):
  - **Classic**: logos at the sides, the countdown, and a rotating line (time, opponent, TV).
  - **Flip clock**: split-flap digit tiles for days / hours / minutes (hours / minutes / seconds in the last day).
  - **Ticket**: a game ticket with the matchup, date, time and TV, and a tear-off stub with the countdown. The outline is your team's main color, and the team abbreviations use each team's accent color.
  - **Matchup**: each half of the panel in its team's colors, with the countdown on a center plate.
  - **Road to kickoff**: a ball travels along a one-week road toward the opponent's logo, with the time to kickoff (first pitch, tip-off, puck drop).
  - **Game day hype**: on the day of the game, a flashing "GAME DAY" in your team's colors with the time to kickoff; before that, the flip clock.
  - **Stadium scoreboard**: amber light-bulb digits (days / hours / minutes) in a frame, with the occasional flicker.
  - **Calendar**: a calendar page (month, day, weekday) in your team's color, with "IN 3 DAYS" / "TOMORROW" / "TODAY" and the time.
  - **Countdown ring**: your logo inside a ring that fills up over the last week before the game.
  - **Minimal**: just a huge countdown over a two-team color bar.

  To see your chosen design, use **Preview → Next-game countdown** on the league's board. It shows two sample countdowns for 3 minutes: one a few days out, and one later today (game day).
- **Upcoming games**: team records, TV network, betting line and over/under, and AP Top 25 rankings (college leagues only).
- **Live games**: detailed live info, scroll the last play, and flash the score when it changes.
- **Timing**: seconds per game, and how often scores refresh, normally and during live games.
- **Logos**: prefer logos designed for dark backgrounds.

With **detailed live info** on, the bottom line rotates through the game clock and these extras:

| Sport | Extras |
|---|---|
| Football | Possession marker (red in the red zone), timeouts left (dots), down and distance with field position (e.g. `3&4 KC35`), last play |
| Baseball | Base runners (diamond), outs (dots), ball and strike count, pitcher, batter, hits and errors, last play |
| Basketball | Each team's top scorer, last play |
| Hockey | Shots on goal, last play |
| Soccer | Red cards, latest goal scorer and minute |

**Football live layouts.** On the NFL and College Football boards, **Live game layout** chooses how live games look:

| Layout | What it shows |
|---|---|
| **Classic** | Logos at the edges, the score, and a rotating info line |
| **Field** | Classic plus a mini football field: team-colored end zones, yard lines, the ball (blue line of scrimmage), a yellow first-down line and red-zone shading. One line combines the clock with down and distance. |
| **Scorebug** | TV-style solid team-color panels with the score, timeout bars and a football icon for possession. The center shows the clock, down and distance, the spot and a mini field. |
| **Drive** | Small logos and big scores, an arrow for the drive direction, a win-probability bar in team colors (when ESPN provides it), and a full-width field along the bottom |

**Baseball live layouts.** The MLB board has the same **Live game layout** setting:

| Layout | What it shows |
|---|---|
| **Classic** | Logos, the score, a small diamond with outs, and a rotating info line |
| **Scorebug** | TV-style: stacked teams, each with its logo, team-color bar and score (a pointer marks who's batting); a big diamond with base runners; a right-hand column with the inning (▲/▼) and large B/S/O count dots; plus a pitcher / batter / last-play ticker |
| **Line Score** | Runs by inning plus R/H/E, with the current inning highlighted. A strip underneath shows the inning, base runners, count and outs. |
| **Matchup** | Small logos and big scores, then pitcher vs. batter (with their stats for the game when ESPN sends them), a diamond and the count. It alternates with the last play. |

**Hockey live layouts.** The NHL board has the same **Live game layout** setting:

| Layout | What it shows |
|---|---|
| **Classic** | Logos, the score, and a rotating info line |
| **Scorebug** | Stacked team-color bars with small logos, the score and shots on goal; the period and a big game clock; a ticker with the last play and top scorers |
| **Period Score** | Goals by period (1st / 2nd / 3rd / OT / SO) with the total and shots on goal, and the current period highlighted |
| **Rink** | A mini hockey rink drawn across the display (boards, red and blue lines, goal creases), with each team's logo and score in its own end and the period, clock and shots in the neutral zone |

**Soccer live layouts** (MLS, Premier League, La Liga, Bundesliga, Serie A, Ligue 1, Champions League). Each league has its own **Live game layout** setting:

| Layout | What it shows |
|---|---|
| **Classic** | Logos, the score, red cards, and a rotating info line |
| **Scorebug** | TV-style: each team's logo, a color bar and a big score, with the match clock (or HT / FT) in the middle. Below that are a possession bar in team colors, yellow and red cards under each team, and a ticker of goal scorers (with penalty/own-goal markers) and match stats. |
| **Match Stats** | A compact scoreline, then head-to-head comparison bars for possession, shots, shots on target, corners, fouls and saves. It pages through them if there are more than three. |
| **Timeline** | The match as a line from 0 to 90 minutes (120 in extra time), filled in up to the current minute, with goals and cards at the minute they happened: one team above the line, the other below |

Match stats and events come from ESPN when it provides them. If it doesn't, those parts are simply left out.

**Goal celebration.** When a team scores, an NHL or soccer game shows a flashing **GOAL!** with the team's logo and colors for a few seconds. Turn it off with **Goal celebration** on the league's board.

**Previewing games.** Every league board has **Preview** buttons: Live game, Upcoming, Final, and All three. They're useful in the off-season.
- They show realistic sample games for 3 minutes, drawn with your current settings and live layout.
- They use your favorite teams, with real team colors and logos from ESPN's teams list.
- Preview games ignore your filters, and never trigger takeover or celebrations.

**Scoring celebrations.** When one of your **favorite teams** scores, the animation plays right away (within a second), whatever is on screen: normal rotation, scroll mode, a run of back-to-back scroll boards, or the ticker. Then the scoring play recap, then that league's games, and the rotation carries on:

| Sport | Celebrated | Animation |
|---|---|---|
| Football | Touchdowns, plus field goals if you turn that on | A football spirals across the field into the end zone, or through the uprights, then flashing "TOUCHDOWN!" with fireworks and confetti |
| Hockey | Goals | The puck slides into the net, then a spinning red goal light with "GOAL!" |
| Soccer | Goals | The ball curls into a rippling net, then confetti |
| Baseball | Home runs (and grand slams), plus every run if you turn that on | The ball sails over the outfield wall, then a fireworks show |

How it works:
- Each animation uses the scoring team's colors and logo, and ends on the new score.
- The extra point after a touchdown doesn't trigger a second celebration.
- Celebrations are skipped in spoiler mode, and when the score was already on the board as LEDBoard started.
- Up to three can queue, and they expire after 30 minutes.
- To see one now, use the **Simulate** buttons on the league's board (under Celebrations). Simulate uses a live game with your favorite if there is one, or a sample game otherwise.
- **Scoring play recap** (on by default): right after the celebration, a team-colored "TOUCHDOWN PACKERS" banner with the clock, the play scrolling by ("J. Love 24 yd pass to C. Watson"), the new score and, for football, the drive. The play comes from ESPN's game summary; if that isn't available yet, the scoreboard's last play is used.

**Playoff picture.** Turn on **Show the playoff picture** (under **Between games**, for NFL, NBA, WNBA, NHL, MLB and MLS) to add your favorite team's conference seeds, with clinch status (clinched top seed / division / playoffs, play-in, eliminated) and up to three teams "in the hunt". Your team is highlighted. For the NFL, once the playoffs start, a bracket shows wild-card results, the divisional games with their times, and the conference championship.

**Classic view.** Every sport's standard view puts each team's abbreviation (and AP rank for college) under its logo. Two settings change this:
- **Show team abbreviations** (under **Logos**): turn it off to make the logos fill the whole 32×32 space. College ranks then sit in a small corner badge.
- **Show each team's updated record** (under **Final scores**): shows each team's updated record under the score once a game ends.

**Logos on the panel.**
- **Same size:** in every matchup, both logos are scaled to the same visual size, so a round logo doesn't dwarf a wide one.
- **Enhance logo colors for LEDs** (on by default, under **Logos**): finds each logo's real colors from a larger copy, then:
  - snaps the shrunken logo to them for crisp edges, with no muddy blended shades
  - brightens dark team colors (such as Packers green or navy) so they show up
  - keeps black truly black (only colors that are dark but not black get lifted)
- **Logo version** (under **Logos**): where logos come from.
  - **Automatic**: MLB's official cap logos (from mlbstatic.com) for MLB, ESPN's full logos for everything else.
  - **ESPN full team logos** / **ESPN small-size logos**, and for MLB **MLB official cap logos** / **MLB official team logos**. ("Prefer logos designed for dark backgrounds" picks ESPN's dark-background versions.)
  - Whatever is chosen, if a team doesn't have that version, its ESPN full logo is used.
  - **Preview → Logos** shows every version of your favorite team's logo on the panel, one per screen, at 30, 16 and 10 px, with the setting that selects it.
- **Custom logos** (under **Logos**): use your own image for any team, one per line as `ABBR=image URL` (a PNG with a transparent background works best; SVG needs the optional `cairosvg` package).
- **Logo detail** (under **Logos**): **Clean** keeps each logo's 4 main colors, hard edges and no stray pixels, and drops the white outline that dark-background logos add around colored parts (all-white logos are left alone), so busy logos read better. Off by default.
- **Team colors on the panel:** wherever a board uses a team's second ("accent") color (trim lines, recap stripes, celebrations), a white, black or gray alternate color is never used; the team's other real color is, or a darker shade of the main color if the team only has one.
- **Logo edges** (under **Logos**):
  - **Automatic**: crisp hard pixel edges for big logos, smooth anti-aliased edges for small ones, where the soft edge pixels carry the detail.
  - **Smooth**: soft edges at every size, like the clock's "Smooth edges".
  - **Crisp**: hard edges in the logo's exact colors at every size.
- **Team color accents** for finals (per league, under **Final scores**):
  - **Plain**: no accents (the original look).
  - **Winner color**: the winning score, an underline and FINAL in the winner's color, with the loser dimmed.
  - **Team split bar**: a bar under the score split by points in both teams' colors, and records in team colors.
  - **Team split bar + border**: the same, plus a thin rounded border around the panel, each half in that team's main color (logos are inset so they never touch it).
  - **Tinted halves**: each side of the panel washed in its team color, brighter for the winner.
  - **Winner banner**: a team-colored "GB WINS" banner on the bottom line and an arrow at the winning score.
  - **Winner banner + border**: the same, plus the thin rounded border in both teams' main colors.
  - **Team trim lines**: team-color lines above and below the score, records in team colors and FINAL in the winner's color.

  With "hide favorite's score" on, the accents never give away who won. Use **Preview → Final** to try each one.
- **Upcoming game design** (per league, under **Upcoming games → Design**), all in one list:
  - **Classic**: the standard view, plain or with one of the team color accents below (**Classic + Matchup badge / Team split bar / Team split bar + border / Tinted halves / Info banner / Team trim lines**). "Split bar + border" adds a thin border with rounded corners around the whole panel (logos are inset so they never touch it), the away half in the away team's main color (e.g. Packers green) and the home half in the home team's.
  - **Versus**: logos on a diagonal split in both teams' colors, a pulsing "VS" badge, and the start time.
  - **Tale of the tape**: logos and abbreviations at the top, then records, rankings, betting line, series and TV side by side.
  - **Marquee**: a chasing light-bulb border like a theater sign, "TONIGHT" / "TODAY", the matchup and the time.
  - **Broadcast**: TV-style team bars with names and records, and a box with the time and network.
- The **Classic +** team color accents for upcoming games:
  - **Plain**: no accents (the original look).
  - **Matchup badge**: the "@" sits in a badge colored half and half in both teams' colors, and records are in team colors.
  - **Team split bar**: a half-and-half team-color bar under the start time, and records in team colors.
  - **Tinted halves**: each side of the panel washed in its team color.
  - **Info banner**: the bottom line (TV network, odds, date) sits on a two-team color banner.
  - **Team trim lines**: team-color lines along the top and bottom, and records in team colors.

  Use **Preview → Upcoming** to try each one.
- **Team color accents** for live games (per league, under **Live games**). These apply to the Classic layout; the graphical live layouts (Scorebug, Drive, Diamond...) are unchanged:
  - **Plain**: no accents (the original look).
  - **Leader color**: the leading team's score in its color, with team-color underlines.
  - **Team split bar**: a bar under the score split by points.
  - **Tinted halves**: each side washed in its team color, the leader brighter.
  - **Info banner**: the clock / info line on a two-team color banner.
  - **Team trim lines**: team-color lines along the top and bottom.
- **TV network** (under **Upcoming games**, on by default): every upcoming-game layout and every next-game countdown design shows the game's TV network, in its rotating info line or alternating with the start time or matchup. Turning **Show the TV network** off hides it everywhere.
- **TV network logos** (under **Upcoming games**, on by default): shows the network's logo instead of its name, on upcoming games and the next-game countdown. Built-in pixel logos cover ESPN (ESPN2, ESPNU, ESPN+), ABC, CBS, NBC, FOX, FS1, NFL Network, NFL+, Prime Video, Peacock, Apple TV, Netflix, TNT, TBS, truTV, USA, Max, MLB/NHL/NBA networks, SEC/ACC/Big Ten networks and Paramount+. Any other network still shows as text.
- **Text colors** (per league): pick the colors for scores and start times, the live clock, records / TV network / FINAL, and the losing team's score on finals. Team abbreviations can use team colors (default) or one color for all. These apply to the standard game view; the special live layouts keep their own colors.

> **Note:** The live details read optional fields from ESPN's unofficial API. If ESPN doesn't send a field for a game, that detail is simply left out.

Upgrading from an earlier LEDBoard with a single "Sports" board moves your settings over automatically. Each league keeps its favorites and on/off state, and the old config is saved as `config.json.bak`.

### UFC

The UFC board uses ESPN's free MMA data (no key needed), like the other sports boards. It shows:

- **Countdown to the next event**: starts a set number of days before (7 by default) and counts down to the main card or the first prelim. Every design shows the TV / streaming network (turn off **Show the TV / streaming network** to hide it). There are seven designs:
  - **Event**: the UFC logo with the event number (or FIGHT NIGHT), who's fighting in their corner colors, the weight class and title, and the date and start time.
  - **Fight week**: DAYS / HRS / MIN / SEC tiles.
  - **Versus**: big names on red and blue corners, with the date and countdown underneath.
  - **Fight poster**: the main event's fighters at the edges.
  - **Octagon**: the days to go inside an eight-sided cage.
  - **Minimal**.
  - **Official banner**: the event's official banner from [TheSportsDB](https://www.thesportsdb.com) across the board, with the countdown and date underneath. It works with TheSportsDB's free public key (paste your own if you have one). Events without a banner there use the Event design.

  The logo is ESPN's UFC logo. You can paste a link to any image (for example the event's own logo) under **Event logo image**. If no logo can be downloaded, a pixel "UFC" is drawn instead.
- **The fight card**: the main event only, the main card (default) or the full card including prelims. Bouts start showing a set number of days before the event (2 by default). Each bout shows:
  - the fighters with their records and red / blue corner colors
  - the weight class, and MAIN EVENT / CO-MAIN / TITLE tags
  - the start time, the number of rounds and the network
- **Live bouts**: the round and clock with a blinking live dot. A separate **Live design** can be used while a bout is on:
  - **TV scorebug**: red and blue name bars with pictures and records, plus a round / clock box with round dots.
  - **Big clock**: ROUND 2 OF 5 over a large clock, with the fighters at the edges.
  - **Octagon**: the round number inside the cage, with the names, records, flags and clock around it.
  - **Round tracker**: one segment per round, with finished rounds in gold and the current one pulsing red.

  Between rounds, the designs show END R1 instead of the clock. Live bouts go first, and the board checks every 30 seconds while fights are on.
- **Results**: the winner in gold and the loser dimmed, plus the method (KO/TKO, SUB, U DEC / S DEC, and so on) with the round and time. Results stay up for 24 hours after the event by default.
- **Upcoming events list**: date, event and headline bout, three to a page. It can show always, or only when there's no fight card to show.

**One screen at a time** (on by default): the board shows a single screen instead of rotating through every bout and the schedule.
- **Before the event:** the countdown. It keeps counting down to the main card while the prelims are on, unless you chose the full card.
- **During the event:** the bout that's live right now, changing as each fight starts. Between fights, the result that just came in shows for 5 minutes (adjustable), then the next bout up.
- **After the event:** the main event result, for as long as results are set to show.
- **When nothing's coming up:** the first page of the upcoming events list, if that's turned on.

Turn the setting off to see every bout plus the schedule again.

Bout designs:
- **Fight card**: pictures at the edges, names and records stacked.
- **Face-off**: red and blue corner halves with VS (or a belt for title fights).
- **Tale of the tape**: names, records and country flags side by side.

Fighter pictures can be ESPN headshots (with the country flag when there's no photo), flags only, or none.

**Favorite fighters**: list them by name; last names are enough. Favorites get:
- a ★
- a **winner celebration** when they win
- their bouts shown even when they're on the prelims

You can also show only bouts with a favorite, and have the board **take over the display** while a favorite (or the main event) is fighting.

**Preview** shows the upcoming, live, results, countdown, schedule or winner screens for 3 minutes, using the next real event's fighters when one is loaded.

### Now Playing

**Through Home Assistant (recommended if HA already has your Spotify):**
1. Set the URL and token on the **Home Assistant** board.
2. On **Now Playing**, choose **Home Assistant media player**.
3. Enter your media player entity, for example `media_player.spotify_yourname`. The **Load from HA** button fills in suggestions. You can list several players; each one that's playing gets its own slide.

**Directly from Spotify** (choose **Spotify Web API**): Spotify only allows `http://` redirect addresses for `127.0.0.1`, so there's one copy-and-paste step.

1. Create an app at <https://developer.spotify.com/dashboard> and select **Web API**.
2. Add the redirect URI `http://127.0.0.1:8080/spotify/callback` to the app.
3. In LEDBoard, paste the **Client ID** and **Client Secret**, then click **Save**.
4. Click **Connect Spotify** and approve.
5. Your browser lands on a `127.0.0.1` page that fails to load. That's expected. Copy that page's full URL from the address bar, paste it into the box, and click **Finish**.

LEDBoard saves the refresh token, so you only do this once.

Spotify limits how often an app can ask for the current song. With the Spotify Web API source, the board checks at most every 2 seconds while music plays and every 10 seconds when nothing is playing. If Spotify still says "too many requests", the board waits as long as Spotify asks before checking again; the Status tab shows how long, and the current song stays on screen. Use a separate Spotify app for LEDBoard rather than Home Assistant's, so the two don't share a limit.

**How quickly songs update:** the progress bar moves smoothly on its own, but the title, artist and art change when the board checks. That happens every **Check every** seconds (5 by default) and again right after the current song should end, so songs that change on their own show up almost instantly. A skip shows up at the next check: lower **Check every** to 2–3 seconds to see skips sooner.

**Live updates from Home Assistant** (on by default): the board keeps a live connection to Home Assistant (its WebSocket API, using the same URL and token), so a new song, skip or pause shows up the instant the player changes in Home Assistant. The regular checks keep running as a backup and take over if the connection drops; it reconnects by itself, for example after Home Assistant restarts. The Status tab shows "live updates on" when it's connected.

With live updates off, Home Assistant's Spotify integration only asks Spotify about every 30 seconds by itself. **Ask Home Assistant to refresh the player on every check** works around that. The **Spotify Web API** source is the most direct, if you'd rather skip Home Assistant.

Right at a song change, Spotify and Home Assistant sometimes briefly report an older song. The board only switches once it sees the same new song twice in a row (it re-checks a second later), so that brief wrong song never shows.

**Layouts** (Screens → Layout), all made from the album art the board already downloads:
- **Classic**: album art, title, artist and the progress bar.
- **Backdrop**: the album art, blurred and dimmed, fills the board behind outlined text.
- **Album colors**: the title, artist and progress bar take the album's own colors, over a faint wash of its main color.
- **Vinyl**: the album art is the label of a record that spins with the song (it stops when paused).
- **Visualizer**: animated equalizer bars in the album's colors instead of the progress bar (a thin progress line runs along the bottom). They're for show: they don't follow the actual audio.
- **Big title**: the song title in large letters across the whole board, the artist below, and the time and progress along the bottom.

**Progress bar color** (Look → Style): the layout's usual color (Spotify green on Classic), **a color you pick**, or **Dynamic**, which takes a color from each song's album cover (its most prominent bright, colorful color) so the bar changes with every album. A black-and-white cover keeps the layout's usual color. It applies to every layout.

### Weather
1. Turn on **Weather**.
2. Choose a source:
   - **Open-Meteo**: type a city or ZIP code under Location, click **Search**, pick the right place, then **Save**.
   - **Home Assistant**: enter your weather entity, for example `weather.forecast_home`. It uses the Home Assistant board's URL and token, and gets forecasts through `weather.get_forecasts`. Night icons follow `sun.sun`.
3. Optionally:
   - switch units (°F/mph or °C/km/h)
4. Under **Screens**, switch screens on or off and use the ▲ ▼ arrows to set the order they're shown in. The new screens are all off by default:
   - **Sun arc**: where the sun is in its path, sunrise/sunset and daylight left (sunrise countdown at night).
   - **Rain soon**: rain (or snow) for the next 2 hours in 15-minute bars, e.g. "RAIN IN 25 MIN". Only shows when rain is coming.
   - **Wind**: compass arrow, speed, gusts and a plain-English description.
   - **Week at a glance**: 7 days of high/low bars on one scale, colored by temperature.
   - **Living scene**: a city skyline under the real sky (day, sunset, night with lit windows) with the current weather animated: clouds, rain, snow, fog, lightning.
   - **More scenes** with the same real sky and live weather: **Countryside** (rolling hills, a farmhouse lit at night, trees swaying with the real wind speed), **Lakeside** (the sky reflected in the water with a shimmering sun / moon reflection, waves, a drifting sailboat and rain ripples), **Mountains** (snowcapped peaks and a pine forest that goes white when it snows) and **Cozy window** (the weather seen through a window: raindrops running down the glass, frost in the corners when it's freezing, snow piling up on the sill).
   - **UV + air quality**: color scales with markers, today's UV peak and sunscreen hours. Air quality uses Open-Meteo's free air-quality API (US or European scale).
   - **Moon phase**: the moon drawn in its real phase, % lit, and the next full/new moon.
   - **Today in 4 parts**: morning / afternoon / evening / night, starting from now.
   - **Compared to yesterday**: shows only when today's high differs from yesterday's by at least the set number of degrees.
   - **Live radar**: the last hour of weather radar around you, animated over a dark map, holding on the newest frame. A blinking dot marks your location; the top-left corner shows how old each frame is ("-40M" … "NOW") and the dots in the bottom-right corner show where the loop is. When nothing is falling in view it says NO RAIN NEARBY.

   **24-hour graph rain bars** (under Screens): the blue bars along the bottom show each hour's chance of rain (taller = more likely). Settings: turn them off, show only hours with at least a set chance (20% by default, which hides the faint 1-pixel line small chances made), and a legend in the top-right corner with a raindrop and the day's highest chance (that hour's bar is drawn lighter).

   **Radar settings** (under Screens → Radar): the **area shown** (about 40, 100, 250, 500 or 1,000 miles across), the **source**, and **only show when there's rain or snow in view**. Sources: **NEXRAD** for the US (the National Weather Service radars as combined by Iowa State University's Iowa Environmental Mesonet; a frame every 5 minutes in the classic green / yellow / red colors) and **RainViewer** for everywhere else (every 10 minutes). **Automatic** picks NEXRAD for locations in the mainland US. **Map**: **Satellite** (the default; real colors from Esri World Imagery, darkened so the radar stands out), **Streets in color** (Esri's World Street Map turned into a night map: land black, highways orange / yellow, water blue, parks green; its labels are removed), **Dark** (Esri's Dark Gray Canvas: land a dim gray, water black, borders, coasts and roads a little brighter) or **No map**. No text shows on any of them. Both are free and need no key. With the radar on, the board checks every 5 minutes. The Status tab shows the radar source, frame count and any error.

   With the Home Assistant source, Rain soon and Compared to yesterday aren't available, and air quality isn't either; UV shows if your weather entity reports it.

### Clock
The time, AM/PM, date and an optional extra line each have their own font, size and color.

Every clock font is scalable (any size):
- **Basic bold**: Inter (the default), Roboto, Roboto Condensed, Open Sans, Lato, Montserrat, Poppins, Work Sans, DM Sans, Barlow and Nunito (rounded)
  - Bebas Neue, Anton, Oswald, Big Shoulders and Teko (tall and condensed styles)
  - Orbitron (futuristic)
  - DSEG7 and DSEG14 (7- and 14-segment "digital clock" displays)
  - Doto (dot matrix)
  - Pixelify Sans, Press Start 2P, VT323 and Silkscreen (pixel and retro)
  - Share Tech Mono and Righteous
  - Russo One, Archivo Black and Bungee (bold and heavy)
  - Black Ops One and Wallpoet (stencil)
  - Audiowide, Michroma, Rajdhani, Chakra Petch and Quantico (techy and futuristic)
  - Fjalla One (narrow headline)
  - Space Mono, Major Mono and Comfortaa (mono, thin and rounded)

Leave the time's size blank and it grows as large as fits around the other lines. The date defaults to size 10 and the extra line to 9, the smallest sizes that stay crisp. **Smooth edges** turns on anti-aliasing. Clocks set up with the old pixel fonts switch to Inter Bold at a matching size. Font licenses are in `ledboard/fonts/ttf/LICENSES.txt`. You can also set:
- the date format, from presets or a custom `strftime` pattern
- 24-hour time, seconds, a leading zero and a blinking colon
- uppercase or lowercase
- left, center or right alignment, and the spacing between lines

### 3D printer (Klipper / Moonraker)
1. Turn on **3D Printer (Klipper)**.
2. Set **Moonraker URL** to the address Mainsail or Fluidd uses, normally `http://<printer-ip>:7125`.
3. **API key**: only needed if Moonraker's `[authorization]` doesn't already trust the Pi's network. Mainsail and Fluidd show the key under their settings.
4. **Picture**: the model thumbnail, or a **live camera snapshot** refreshed on every poll, with a blinking red dot while printing. The camera is found automatically from the webcam set up in Mainsail or Fluidd; enter a snapshot URL only if that doesn't work. If the camera can't be reached, the thumbnail is shown instead.
   **Thumbnails**: turn on G-code thumbnails in your slicer to see the model on the panel. PrusaSlicer, OrcaSlicer and SuperSlicer all support this; include a 32×32 size if you can. Without one, a printer icon is shown instead.
5. **Options**:
   - take over the display while printing
   - show temperatures when idle
   - how long a finished print stays up
   - show time left, or the clock time it will finish

Time left averages the file-progress estimate and the slicer's estimate, the way Mainsail does.

**When the board shows:**
- **Printing or paused:** always.
- **Finished:** for the configured number of minutes after the print *actually* ended. The end time comes from Moonraker's job history, so restarting LEDBoard or power-cycling the printer doesn't restart the timer.
- **Switched off:** never. That covers Klipper being unable to reach the printer and the printer's computer being unreachable.
- **Failure:** if Klipper loses the printer in the middle of a print, the error shows for the same window.

### Server status (Uptime Kuma)
1. In Uptime Kuma, go to **Status Pages → New Status Page**, give it a slug (for example `home`) and add the monitors you want on the panel. Save.
2. Turn on **Server Status** and paste the page's address, for example `http://192.168.1.10:3001/status/home`. No login or API key is needed.
3. **Options:**
   - **Show these monitors on the board**: which monitors appear in the rotation (blank = all).
   - only show the board when something is down
   - **Critical alert when a monitor goes down** (on by default): the alert stays on screen until the monitor is back up (then it clears itself) or you dismiss it. If you set up the Home Assistant Plex automation earlier, you can turn that off, or you'll get two alerts.
   - **Critical alerts for these monitors**: which monitors raise that alert (blank = all). This list is separate from the one above, so a monitor can be on the board without alerting, or alert without being on the board. For example, show Plex in the rotation but take over the display when the NAS or router goes down.

   The Status tab lists your monitors' exact names. Names aren't case-sensitive.

Monitors that are down are always listed first; maintenance shows in blue and pending in amber. **Design** options:
- **Grid**: 6 per page, each with a status dot, name and response time, plus the average 24-hour uptime.
- **Status wall**: 8 colored tiles per page with name and response time; a down monitor's tile flashes red.
- **Heartbeat bars**: 3 monitors per page, each with its 24-hour uptime and a row of its recent checks as green / red bars, like Uptime Kuma's own page.
- **One at a time**: a big check / cross badge, the name, status and response time, 24-hour uptime, and a graph of recent response times (red lines where a check failed). With "only show when something is down", it cycles through just the broken ones and shows the error message.
- **Summary**: a single screen: "ALL SYSTEMS OPERATIONAL" with a shield, or "OUTAGE" with what's down.

### Gaming PC (HASS.Agent or LibreHardwareMonitor)

Shows your PC's stats: CPU and GPU load and temperatures, memory, and network. **Get the stats from** either Home Assistant (below) or **LibreHardwareMonitor** directly:

1. In LibreHardwareMonitor on the PC: **Options → Remote Web Server → Run** (port 8085). Allow it through the Windows firewall when asked. Run LibreHardwareMonitor as administrator so it can read CPU temperatures, and turn on **Options → Run On Windows Startup** (and **Start Minimized**) so it's always there.
2. On the board, choose **LibreHardwareMonitor** and enter the PC's address, e.g. `http://192.168.1.50:8085`.

It picks the right sensors automatically (CPU Total, CPU Package or Tctl/Tdie, GPU Core, memory load, the busiest network adapter). It also reads extras: GPU and CPU power, the GPU fan, GPU and CPU clocks, and GPU memory. Each box can be changed; click into one to see every sensor LibreHardwareMonitor has. The board reads it every 3 seconds, and hides itself 30 seconds after the PC stops answering.

With Home Assistant instead: Any Home Assistant sensors work; [HASS.Agent](https://github.com/hass-agent/HASS.Agent) on the PC is the easy way to get them. It uses the Home Assistant board's URL and token, and follows the sensors live.

1. In HASS.Agent, add sensors: **CpuLoad**, **GpuLoad**, **GpuTemperature**, **MemoryUsage**, plus a CPU temperature and network sensors if you have them. Set their update interval to 5–10 seconds for a lively board.
2. On the **Gaming PC** board, click **Find my PC's sensors**, check what it filled in, and **Save**.

**The graph.** Pick up to **4 lines** under **Screens → Graph**, and give each one a color. Turn off a line's **Show on the graph** to list just its number with the others, without drawing a line. In Lanes, it shows the stat's name and number instead of a strip. The stats you can graph:
- GPU load, CPU load, memory used
- GPU and CPU temperature
- network download and upload
- with LibreHardwareMonitor also: GPU memory used, total power (GPU + CPU), GPU power, CPU power, GPU fan speed, GPU clock and CPU clock.

Loads and temperatures share a fixed scale (0–100%, 30–100°C). Everything else scales to the busiest moment on screen. Each line's label is in its color. Load and temperature numbers turn yellow and then red as they climb: loads at 60% and 85%, temperatures at 65°C and 80°C.

**Layouts:**
- **Graph**: the lines, with a number for each line on the right.
- **Wide graph**: the lines across the whole board, with the numbers small in the corners.
- **Area graph**: like Graph, with each line filled in underneath.
- **Lanes**: each line in its own strip with its number beside it. With 3–4 lines, the number alone in the line's color.

**Graph time span** sets how far back the graph looks: 2, 5, 10 or 30 minutes, or 1 hour. History starts when LEDBoard starts, so the graph fills in over its first few minutes.

A temperature sensor that reads 0 (HASS.Agent reports that when it can't read the sensor, for example an unsupported GPU) shows as "--" instead of a fake 0°C / 32°F, and the Status tab points it out.

**Show the board**: while the PC is on (the default; it hides when the sensors go unavailable), only while gaming, or always. It can also take over the display while you game.

### Xbox

Shows what you're playing on Xbox (a console, or Game Pass / the Xbox app on PC), your profile and your stats. Everything comes from Home Assistant's **Xbox** integration (**Settings → Devices & services → Add integration → Xbox**), using the Home Assistant board's URL and token.

1. On the **Xbox** board, click **🔍 Find my gamertag** and tap yours, or type it in. Then **Save**.
2. The board finds every entity the integration made for your gamertag and works out what each is: in game, online, party, multiplayer, status, gamerscore and gamerpic. Everything else becomes a stat. It follows them live. The Status tab shows what it recognized.

**Screens:**
- **Now playing**: the game's artwork, its name, a session timer, your gamertag and your gamerscore. The timer keeps running through Rich Presence changes and short blips in the status; it only restarts when you start a different game or come back after 10+ minutes away.
- **Profile**, when you're online but not in a game: your gamerpic, gamertag, status and gamerscore.
- **Stats**: every other stat Home Assistant has for you (gamerscore, account tier, followers, last online…), four to a page.

**Now playing layouts** (Look → Layout), like the Steam board's:
- **Classic**: the screen above, drawn exactly like the Steam board's Classic.
- **Cinema**: the game's hero banner, bright, with a slim bar for the name and session time.
- **Banner**: the hero on the right fading into black, the text on the left.
- **Session timer**: a big play-time clock next to the game art.
- **Stats card**: the game, your gamerscore in big numbers, the session time, and account tier / followers.
- **Friends**: you and every Xbox friend Home Assistant tracks who is online, one per row, with the game they're in (or ONLINE). Your row is in gold. It switches to Classic when nobody else is on.

Hero banners come from SteamGridDB (the Steam board's key, and your picks in its Custom artwork list); games without one use Classic. **Game hero banner as the background** puts the dimmed hero behind Classic, Session timer and Stats card, exactly as the Steam board's hero background looks. **Show gamerscore** turns the gamerscore off on the Now playing and Profile screens.

**Game art** (Look → Pictures): game icon or cover art (from SteamGridDB, or your pick in the Steam board's Your games list), Xbox's own game picture from Home Assistant, or your gamerpic.

**Friends & achievements** (Screens), like the Steam board's:
- **Friend now playing**: when a friend Home Assistant tracks starts a game (checked every refresh). **Only these friends** narrows it to the gamertags you list.
- **Achievement unlocked**: Home Assistant's Xbox integration doesn't list achievements, so this appears when your gamerscore goes up, with the points you just earned and the game.
- **Show these screens for**: how many minutes they stay in the rotation.

The game's name comes from the integration's status ("Playing ARC Raiders" works too). What you're doing in the game (Xbox Rich Presence, e.g. "Grand Theft Auto VI - Exploring Port Gellhorn") is split off the name and shown on the PLAYING line, so it doesn't count as a new game. The Xbox Home screen isn't counted as a game. Artwork comes from Home Assistant if it has a picture, otherwise from SteamGridDB using the Steam board's key. Xbox games join the Steam board's **Custom artwork** list, so you can rename them or pick their artwork there. **Show the board**: while online or playing (default), only while playing, or always. It can also take over the display while you play.

### Steam
1. Get a free **Steam Web API key** at <https://steamcommunity.com/dev/apikey>. Any domain name works, for example `ledboard`.
2. On the **Steam** board, paste the key and your **profile URL** (`https://steamcommunity.com/id/yourname`), custom URL name or 17-digit Steam ID. Add more, comma-separated, for others in the house.
3. In Steam, open **Profile → Edit Profile → Privacy Settings** and set **Game details** to **Public**. Without that, Steam doesn't report the game you're playing.

**Layouts:**
- **Classic**: game art, name, session time and total hours.
- **Cinema**: the game's hero banner, bright, with a slim bar along the bottom for the name and a ticking session clock.
- **Banner**: the hero on the right, fading into black, with the game, session time and hours on the left.
- **Session timer**: a big play-time clock that ticks up by the second, next to the game art.
- **Stats card**: total hours, hours in the last 2 weeks, and achievement progress (earned / total, with a gold bar).
- **Party**: when two or more people in the house are online, everyone at once, one per row: avatar, name, game and session time (or their status). With one person it shows Classic.

Cinema and Banner fall back to Classic for games without a hero. The hero background switch below applies to Classic, Session timer and Stats card.

**Options:**
- game icon or cover art. Cover art comes from Steam's current store artwork, with fallbacks to the header image and the icon.
- **game hero banner as the background**: the wide banner from the top of the game's Steam library page fills the board, dimmed, with the icon or cover in front and outlined text on top. Games without a hero keep the plain background.
- take over the display while playing
- also show your avatar and status when you're online but not in a game

The session timer counts from when LEDBoard first sees you in a game.

**Non-Steam games** (games added to Steam as shortcuts, for example Game Pass / UWP games through UWPHook) show as playing too, by name. Steam has no hours, achievements or store art for them. With a SteamGridDB API key (below), their artwork comes from SteamGridDB automatically (the top match for the game's name), and you can pick your own like any other game. Steam only reports a non-Steam game while you launch it through Steam and your profile's game details are public. The log shows a line like `Steam: adam is playing 'ARC Raiders' (… a non-Steam game)` each time Steam reports a game.

**Games outside Steam (via Home Assistant):** for games Steam doesn't report, such as Game Pass or Epic games, or shortcuts launched through UWPHook. Let Home Assistant tell the board instead, for example with [HASS.Agent](https://github.com/hass-agent/HASS.Agent) on your gaming PC. Under **Steam → Screens → Games outside Steam**, list entities as `entity=Game name`:
- `sensor.gaming_pc_arc_raiders=ARC Raiders`: a HASS.Agent **ProcessActive** sensor. The game counts as running while it's above 0, or on/true.
- `sensor.gaming_pc_activewindow=Hades II|Balatro`: an **ActiveWindow** sensor. Whichever listed name appears in the window title counts as running.

- `binary_sensor.gamertag_in_game=sensor.gamertag_status`: an on/off "in game" sensor, plus a second entity that holds the game's name. This fits Home Assistant's **Xbox** integration. The game counts as running while the first is on, and its name is the second one's text, with "Playing " removed. With no name available it shows "In game", with your avatar.

The board shows the game for the first Steam ID, like a non-Steam game: session timer, SteamGridDB artwork, and every layout. It follows the entities live, using the Home Assistant board's URL and token. The Status tab shows what Home Assistant sees. If you leave out `=Game name`, the board uses the entity's name minus its device's name, so "GamingPC Arc Raiders" from a PC called GamingPC becomes "Arc Raiders".

**Custom artwork (SteamGridDB):** pick community artwork for any game you've played.
1. Get a free API key at <https://www.steamgriddb.com> (log in, then **Preferences → API**).
2. Paste it under **Steam → Look → Custom artwork**.

The board remembers every game it sees anyone play, and lists them there, newest first. For each game:
- **Name**: type your own name for the game. It's shown on the board and used to search SteamGridDB.
- **Search**: find the right game on SteamGridDB yourself (for example the full game rather than its demo), and pick it from the results. ↺ goes back to the automatic match.
- **✕** removes a game from the list. It comes back if it's played again.

Each game also has **Icon**, **Cover** and **Hero** buttons. Tap one to see SteamGridDB's artwork for that game, tap the one you like, then **Save**. The board uses it from then on: the icon or cover as the game art (depending on the **Game art** setting), and the hero wherever the hero banner shows. **↺** goes back to Steam's own artwork. The list of games is kept in `steam_games.json` next to the config file.

**Friends & achievements** (both on by default):
- **Friend now playing**: when a friend starts a game. It uses the first Steam ID, and needs your friends list (and their game details) to be public. You can limit it to certain friends.
- **Achievement unlocked**: a trophy, the achievement, the game and how rare it is (from Steam's global stats). Achievements you already had are never announced.
- Each shows for 10 minutes by default (adjustable).

### Plex
1. Enter your server URL, for example `http://192.168.1.10:32400`.
2. Enter your **X-Plex-Token**. To find it, open Plex Web, go to any item → **⋯** → **Get Info** → **View XML**, and copy the `X-Plex-Token=…` value from the URL.
3. Click **Test connection**.

**Recently added** (on by default): new movies, episodes, seasons (and optionally music albums) from the last 24 hours, with the poster, title, season/episode or year/runtime/rating, and how long ago they were added. Set how far back and how many to show.

**Now playing layouts** (Screens → Now playing → Now playing layout):
- **Classic**: poster, title, episode or year, who's watching and the progress bar.
- **Cinema**: the movie or show's background art from Plex, bright, with a slim bar along the bottom for the title and time left (the bar's top edge is the progress).
- **Backdrop**: the background art, dimmed, behind the poster and the Classic text.
- **Ends at**: what time it'll finish, in big numbers (12 or 24-hour, following the Clock board), with the time left and a progress line.
- **Stream details**: the quality (4K, 1080P, or the audio format for music), DIRECT PLAY / DIRECT STREAM / TRANSCODE, REMOTE for streams from outside your network, and who's watching on what device.
- **All streams**: when two or more streams are going, one row per stream (who, what, and a progress line), three to a screen. With one stream it uses Classic.

Cinema and Backdrop use Classic for anything without background art.

**Recently added layouts** (Screens → Recently added): **Classic**; **Backdrop**, the background art behind the poster and text; or **Poster wall**, every new poster side by side on one screen with their titles scrolling along the bottom.

### Home Assistant
1. Enter your HA URL, for example `http://homeassistant.local:8123`.
2. Create a **long-lived access token** in HA under Profile → Security, and paste it in.
3. Click **Save**, then **Load entity list from Home Assistant**. This gives you autocomplete in the Entity ID boxes.
4. Add the entities you want to show. Each entity has these optional settings:
   - **Label**: overrides the friendly name.
   - **Attribute**: shows an attribute instead of the state, for example `current_temperature` on a `climate.` entity.
   - **Color**: a fixed color for the value.
   - **Decimals**: the number of decimal places.

#### Controlling the board from Home Assistant
The easiest way is [MQTT](#home-assistant-control-mqtt), which needs no YAML. LEDBoard also has a small REST API that Home Assistant automations can call:

```yaml
# configuration.yaml
rest_command:
  ledboard_message:
    url: "http://<pi-ip>:8080/api/message"
    method: POST
    content_type: "application/json"
    payload: '{"text": "{{ text }}", "seconds": {{ seconds | default(10) }}, "color": "{{ color | default("#ffffff") }}"}'
  ledboard_power:
    url: "http://<pi-ip>:8080/api/control"
    method: POST
    content_type: "application/json"
    payload: '{"action": "power", "on": {{ on }}}'
```

Then you can use it in automations, for example: `service: rest_command.ledboard_message` with `data: {text: "Doorbell!", color: "#ff0000"}`.

## Alerts
Alerts interrupt the display with an animated icon, a title, an optional message and a border in the alert's color.

| Priority | Behavior |
|---|---|
| `low` | Waits until the current board finishes |
| `normal` | Interrupts now |
| `high` | Interrupts now, with a flashing border |
| `critical` | Interrupts now, repeats every minute, and wakes the display (even during quiet hours or when it's off) until dismissed |

How they behave:
- Alerts queue up instead of overwriting each other.
- If a more urgent alert interrupts one, the interrupted alert plays again in full afterwards.
- Repeating alerts show in a banner under the preview, with **Dismiss** buttons.
- **Settings → Send an alert** lets you try them out.

**Icons:** `bell`, `doorbell`, `washer`, `dryer`, `garage`, `door`, `warning`, `info`, `check`, `printer`, `mail`, `package`, `car`, `lock`, `unlock`, `storm`, `tornado`, `fire`, `water`, `phone`, `trash`, `calendar`, `timer`, `thermometer`.

Send one from anywhere:

```bash
curl -X POST http://<pi-ip>:8080/api/alert -H 'Content-Type: application/json' \
  -d '{"title": "Garage open", "message": "Open for 30 minutes", "icon": "garage", "priority": "critical", "color": "#ff8c00"}'
```

**Keep on screen:** add `"hold": true` to keep an alert on the display until it's dismissed (from the web UI, Home Assistant, or by key), instead of returning to the normal rotation. If several held alerts are active they take turns; a more urgent alert still interrupts.

**Alert keys (auto-clearing alerts):** give an alert a `"key"`. Sending again with the same key replaces it instead of stacking a duplicate, and `/api/alert/dismiss` with `{"key": "..."}` clears it. Use this for "something is down" alerts that should go away on their own when it recovers. Critical alerts with a key repeat until dismissed and never expire on their own.

```bash
curl -X POST http://<pi-ip>:8080/api/alert -H 'Content-Type: application/json' \
  -d '{"key": "plex_down", "title": "PLEX DOWN", "message": "Plex server is not responding", "icon": "warning", "priority": "critical", "color": "#ff2020", "hold": true}'
curl -X POST http://<pi-ip>:8080/api/alert/dismiss -H 'Content-Type: application/json' -d '{"key": "plex_down"}'
```

Over MQTT, add `"key"` to the alert JSON; send `{"dismiss": "plex_down"}` to `<base>/alert/set` to clear it.

## Home Assistant control (MQTT)
1. In Home Assistant you need an MQTT broker, for example the **Mosquitto broker** add-on, and the MQTT integration.
2. In LEDBoard, go to **Settings → Home Assistant (MQTT)**. Turn it on and enter the broker host (your Home Assistant's IP), port 1883, and an MQTT username and password.
3. LEDBoard appears automatically under **Settings → Devices & services → MQTT** as **LEDBoard**, with these entities:

| Entity | What it does |
|---|---|
| `light.ledboard_display` | On/off and brightness |
| `select.ledboard_board` | Shows the current board; choose one to jump to it |
| `switch.ledboard_pause` | Pause the rotation |
| `button.ledboard_next`, `button.ledboard_dismiss` | Next board, dismiss alerts |
| `text.ledboard_message` | Flash a message |
| `notify.ledboard_alert` | Send an alert |
| `sensor.ledboard_alerts` | Number of active alerts |

Example automation actions:

```yaml
- action: notify.send_message
  target: { entity_id: notify.ledboard_alert }
  data:
    message: '{"title": "Doorbell", "message": "Front door", "icon": "doorbell", "priority": "high"}'
- action: light.turn_on
  target: { entity_id: light.ledboard_display }
  data: { brightness_pct: 20 }
- action: select.select_option
  target: { entity_id: select.ledboard_board }
  data: { option: "NFL" }
```

A plain-text message, such as `"Washer done"`, becomes a normal-priority alert with a bell icon. The entities show as unavailable while LEDBoard is off.

## Updates and backups
**Settings → Software** shows your version, checks GitHub for updates (also automatically every 6 hours, with an **Update available** badge in the header), and lists what changed. **Update now** does the following:
1. Runs `git pull`.
2. Installs any new Python packages.
3. Restarts LEDBoard.

It refuses to run if files in `/opt/ledboard` were edited by hand, so it never overwrites your changes.

**Settings → Backup & restore** downloads all your settings as a JSON file and restores them from one. The file includes your passwords and tokens, so keep it private.

## API

| Method | Path | Body |
|---|---|---|
| GET | `/api/state` | Returns the current board, fps, per-board status and errors |
| GET | `/api/frame.png` | Returns the current frame |
| POST | `/api/message` | `{"text": "...", "seconds": 10, "color": "#ff0000", "font": "7x13B"}` |
| POST | `/api/control` | `{"action": "next"}`, `"pause"`, `"resume"`, `"refresh"`, `{"action": "power", "on": false}`, `{"action": "brightness", "value": 40}`, `{"action": "jump", "board": "nfl"}` |
| GET/POST | `/api/config` | GET returns the config with secrets masked. POST takes a partial config and merges it in. |
| POST | `/api/restart` | Restarts the process |
| POST | `/api/alert` | `{"title", "message", "icon", "color", "priority", "seconds", "repeat_minutes", "until_dismissed", "key", "hold", "expires_in"}` |
| GET | `/api/alerts` | Returns the active alerts and the available icons |
| POST | `/api/alert/dismiss` | `{"id": 3}`, `{"key": "plex_down"}` or `{"id": "all"}` |
| GET/POST | `/api/update`, `/api/update/check`, `/api/update/apply` | Software update status, check, apply |
| GET/POST | `/api/config/export`, `/api/config/import` | Backup download and restore |

If you set a web password, use HTTP basic auth with any username.

## Running without hardware (development)

```bash
pip install -r requirements.txt
python3 -m ledboard -c ./config.json --simulate
```

Open <http://localhost:8080> to see the live LED preview. If the `rgbmatrix` module isn't installed, LEDBoard falls back to the simulator automatically.

## Troubleshooting

**A board briefly shows an error, or the Status tab says "Drawing error at …"**: the board failed to draw a frame. A one-off failure is hidden: the panel keeps the last good frame. Only an error lasting more than 3 seconds shows on the panel. The Status tab lists the last drawing error for each board for an hour, and the full details are in `journalctl -u ledboard`. Send them along if one keeps happening.


**"invalid literal for int() with base 16" on boards, or a "Fonts" line on the Status tab**: a font file on the Pi's SD card got damaged (usually a power cut or an aging card). LEDBoard restores a damaged font from its git copy automatically when it starts, and the Status tab notes the repair.

If the Status tab still shows a red "Damaged font file" line, restore the fonts by hand. Delete them first: a single flipped bit changes neither a file's size nor its timestamp, so a plain `git checkout` thinks the file is fine and skips it.

```bash
cd /opt/ledboard && sudo rm ledboard/fonts/*.bdf && sudo git checkout -- ledboard/fonts && sudo systemctl restart ledboard
```

If that fails with a "corrupt" or "bad object" error, git's own copy is damaged too. Check with `sudo git fsck`, and reinstall if it reports errors. If files keep getting damaged, check the SD card (or replace it) and make sure the Pi has a solid power supply.


| Symptom | Fix |
|---|---|
| Flicker | See [Reducing flicker](#reducing-flicker) below. |
| Random sparkles or garbage pixels | Raise **GPIO slowdown** under Display by 1. |
| Wrong colors | Change the **RGB sequence** setting. |
| Some panels need an init sequence | Set **Panel type** to `FM6126A`. |
| Panels only half-lit, or wrong layout | Check **rows**, **cols**, **panels chained**, and the **multiplexing** / **row address type** settings. |
| "snd_bcm2835" error in the logs | Reboot after running the installer (it blacklists the sound module). |
| Board shows in the UI preview but not on the panels | The pill at the top says "Simulator". Check `journalctl -u ledboard` for the matrix init error. Usually it's a wrong hardware mapping or the service isn't running as root. |
| Sports shows nothing | Check the Status tab for errors. Off-season leagues simply have no games. |

## Reducing flicker

Work through these in order, checking the panels after each step.

1. **Check the Status tab.** The Performance row shows:
   - frame times
   - CPU temperature
   - whether the Pi has reported **under-voltage** or throttling

   Under-voltage makes the refresh uneven, so fix the power supply first if it's flagged.
2. **Set GPIO slowdown** (Display tab): 2 for a Pi Zero 2 W or Pi 3, 3–4 for a Pi 4. A value that's too high slows the refresh rate and causes flicker. A value that's too low causes sparkles. Use the lowest value that looks clean.
3. **Adafruit RGB Matrix Bonnet or HAT: add the PWM wire.** By default the bonnet's brightness timing is done in software, which is the biggest source of flicker. Adafruit's fix:
   1. Solder a short wire between the **GPIO4** and **GPIO18** pads on the bonnet. Adafruit's "Reducing flicker" guide for the bonnet shows where they are.
   2. Set **Hardware mapping** to **adafruit-hat-pwm** on the Display tab.

   This needs the Pi's onboard audio off. `install.sh` already does that (the snd_bcm2835 blacklist). If the panels stay dark after switching, also add `dtparam=audio=off` to `/boot/firmware/config.txt` and reboot.
4. **Reserve a CPU core for the panels.** LEDBoard already keeps its own work off the last core. For the full effect, have the kernel keep everything else off it too. `install.sh` offers this, or you can do it by hand:
   ```bash
   sudo sed -i '1 s/$/ isolcpus=3/' /boot/firmware/cmdline.txt && sudo reboot
   ```
5. **Raise the refresh rate.** Turn on **Print refresh rate to log** and watch `journalctl -u ledboard -f`. Then try these, one at a time:
   - **PWM bits** 8–9: this roughly doubles the refresh rate.
   - **PWM dither bits** 1.
   - **PWM LSB nanoseconds** around 100.
6. **Make the brightness steady.** Set **Limit refresh rate** a little below the lowest rate you saw in step 5.
7. **Lower Render FPS** to 20–25. That's plenty for scrolling at 20 px/s and frees up CPU.

LEDBoard only sends the pixels that changed to the panels, and skips frames that are identical. A scrolling line of text is typically under 10% of the screen per frame.

## Project layout

```
ledboard/
  engine.py        render loop, rotation, takeover, quiet hours
  display.py       rpi-rgb-led-matrix driver + simulator
  fonts.py         BDF bitmap font renderer (crisp pixel text)
  gfx.py           drawing helpers, marquee text, image cache
  config.py        JSON config + sportsmatrix.conf importer
  ha_ws.py         live state updates from Home Assistant (WebSocket, no extra packages)
  boards/          sports (one board per league) + layouts, playoffs, recap; ufc; weather (+ extra screens), spotify,
                   plex, steam, uptime, klipper, homeassistant, clock, ambient, message
  transitions.py   slide / push / wipe / fade / dissolve between boards
  web/             Flask API + single-page UI (static/)
```

### Adding a board
1. Subclass `Board` in `ledboard/boards/`.
2. Fetch data in `update()`. It runs in a background thread every `refresh` seconds.
3. Return the screens to show from `slides()`.
4. Draw in `render(canvas, slide, t)`.
5. Declare `DEFAULTS` and `FIELDS`. The web UI builds the settings form from `FIELDS`.
6. Register the class in `boards/__init__.py`.

## Credits
- Matrix driver: [hzeller/rpi-rgb-led-matrix](https://github.com/hzeller/rpi-rgb-led-matrix).
- Fonts: public-domain X11 fonts from that repo. `tom-thumb` is MIT licensed, by Robey Pointer.
- Scores: ESPN's public scoreboard endpoints. These are unofficial and could change.
