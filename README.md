# Shaheen

*Formerly FragCast. Already have FragCast 5.0.x? It updates itself to Shaheen and keeps your settings and license.*

**Live stream alerts for mobile FPS games — powered only by what's on your screen.**

Shaheen watches your gameplay video, recognises what happens in your match (eliminations, knocks, headshots, team wipes, long shots and more), and turns it into live stream alerts, counters, overlays and OBS actions — automatically, the moment it happens.

Shaheen **never touches the game, the phone, game files, game memory or network traffic.** It only looks at the video picture, exactly what your viewers see.

Supported game: **PUBG Mobile** (English game language). More games can be added later.

---

## ⬇ Download

**[Download the latest version](https://github.com/el-saqr/fragcast-releases/releases/latest)** — open "Assets" and download `Shaheen-Setup-<version>.exe`.

A license key is required to install and use Shaheen.

---

## How it works

Phone → capture card → PC → OBS. Shaheen reads the game picture, finds your events and sends them to your stream:

- **OBS WebSocket (recommended):** pick your game source by name. Shaheen reads only that source and never changes your scenes, Virtual Camera or TikTok LIVE Studio setup.
- **Capture card direct** or **camera source** (for example OBS Virtual Camera).
- Resolution is detected automatically (720p up to 4K).

---

## Events Shaheen detects

Only **your own** actions — teammates' actions are ignored.

| Event | What triggers it |
|---|---|
| **Elimination** | Your HUD elimination counter goes up (the official count) |
| **Knock** | Your squad-feed line shows you knocking an enemy |
| **Headshot** | Headshot knock or headshot elimination in your feed line |
| **Team wipe** | You eliminate the last member of a squad ("Team Eliminated") |
| **Long shot** | Your knock or elimination from at or above your chosen distance |
| **Elimination streak** | Several eliminations close together |
| **Knocked (me)** | You get knocked |
| **Eliminated (me)** | You are eliminated (feed, death screen or team panel) |
| **Match start** | The "Team Ready" countdown ends |
| **Match end / Placement / Chicken Dinner** | The results screen |

Smart protection against false alerts:
- **Knows your slot** in the squad (by matching your name image, or picked by hand / hotkey / Stream Deck).
- **Knows when you're dead:** while you spectate a teammate, his eliminations are **not** counted as yours. Counters and alerts pause until the next match.
- Every event fires **once** — no double alerts.

---

## Alerts & overlays

- **Alert designer:** build each alert from layers — video (with transparency), images, GIFs, sounds and text. Move, resize and rotate everything freely.
- **Text in English or Arabic** (right-to-left supported), with placeholders such as `{count}`, `{total}`, `{distance}`, `{weapon}`, `{placement}`.
- **Animations:** fade, pop, zoom, punch, slide, spin, bounce, flip — entrance and exit, with delays and durations.
- **Alert groups:** put several alerts on one Browser Source link and place them anywhere. Choose what happens when alerts overlap: queue, replace or play together.
- Templates, live preview and a Test button for every alert.
- Works as a **Browser Source** in OBS, TikTok LIVE Studio and Streamlabs. Transparent background, instant updates.

## Counters

- Elimination, Headshot, Knock, Team wipe and Longest shot.
- **This match** and **whole stream** totals (saved across restarts).
- Scoreboards with 1–4 counters, as a row or column.
- Themes (Classic, Neon, Gold, Red alert, Glass, Minimal), icons and number effects (roll, flip, pop, count-up, glow).
- +1 / −1 and resets by click, hotkey or Stream Deck.

## Favourite Weapon

- Measures how long you carry each weapon (this match and whole stream).
- Overlay card with weapon image, name and time; top 1 or top 3.
- **Top 3 rank badges** (gold, silver, bronze) next to your most-used weapons, with adjustable size and position.
- Add your own weapon skins as display images, with built-in crop, flip and background removal.

## Rules & OBS actions

"IF event THEN action", with ready-made presets:
- Switch OBS scene, show/hide a source, turn on effect filters for a few seconds.
- **Save the replay buffer** automatically (instant highlight clips).
- **Webhooks** for TikFinity, Stream Deck and bots.
- Conditions: headshot only, streak of N, placement, cooldown.

## Labels

Rename every event and counter (for example "Elimination", "Knock") in **English or Arabic**. Alerts and overlays use your names.

## Speed

Choose **Fast**, **Balanced** or **Safe**. A live monitor shows how many milliseconds it takes from the moment on screen to the alert on your stream.

---

## Look

Gold falcon logo, a night-blue interface with glossy gold buttons, a Live page with your counters and recent events, and a short falcon startup animation (click to skip, or turn it off in Settings).

## Automatic updates

Shaheen checks for new versions in the background. When one is out, a small **"Update"** button appears — one click downloads, verifies and installs it, then Shaheen reopens with your settings and license kept. No popups, and you can ignore it any time.

## Privacy

- Everything runs **locally on your PC**. The overlay server is reachable only from your own computer.
- The **only** internet request Shaheen makes is checking this page for updates. Nothing about you is sent.

---

## Install

1. [Download](https://github.com/el-saqr/fragcast-releases/releases/latest) `Shaheen-Setup-<version>.exe`.
2. Run it. If Windows shows "Windows protected your PC", click **More info → Run anyway**.
3. Enter your **license key** (starts with `FC1-`).
4. Start Shaheen, pick your game source, and turn on the detectors you want.

**Requirements:** Windows 10 or 11 (64-bit). OBS Studio with WebSocket recommended.

---

## Contact

Made by **Abdullah Sammour** — license keys and support: **sammourgames@gmail.com**

*Shaheen is an independent tool and is not affiliated with or endorsed by any game publisher.*
