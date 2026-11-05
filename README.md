<div align="center">

<a href="https://github.com/Sectionpliroller90/valorant-fps-booster/releases/latest">
  <img src="assets/banner.svg" width="100%" alt="Valorant FPS booster — FPS Booster for Valorant raises average FPS from 312 to 388 with optimized settings">
</a>

<h1>Valorant FPS Booster — free FPS boost &amp; settings optimizer for Valorant</h1>

<p>
<b>FPS Booster for Valorant</b> is a free, open-source Valorant FPS booster for Windows 10 and 11 that applies the <b>best Valorant settings for FPS</b>, tunes a few Windows options and helps <b>fix FPS drops, stuttering and input lag</b>.<br>
Every change is listed, measured with a built-in benchmark and can be undone in one click. It never touches the game process.
</p>

<p>
<a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-2c2c31?style=flat-square&labelColor=141417" alt="MIT license"></a>
<img src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-2c2c31?style=flat-square&labelColor=141417" alt="Windows 10 and Windows 11">
</p>

<p>
</p>

<p>
<b>English</b> · <a href="README.es.md">Español</a> · <a href="README.ar.md">العربية</a> · <a href="README.hi.md">हिन्दी</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.th.md">ไทย</a> &nbsp;|&nbsp;
<a href="https://github.com/Sectionpliroller90/valorant-fps-booster/releases/latest">Releases</a> ·
<a href="#features">Features</a> ·
<a href="#download-and-install">Install</a> ·
<a href="#comparison">Comparison</a> ·
<a href="#anti-cheat-and-vanguard">Anti-cheat</a> ·
<a href="#faq">FAQ</a>
</p>

<img src="assets/gifs/valorant-fps-boost-demo.gif" width="92%" alt="Valorant FPS boost demo: clicking Optimize applies 14 settings and average FPS rises from 312 to 388">

</div>

---

## At a glance

| **What it is** | Windows app that writes the best Valorant settings for FPS, sets a few Windows options and measures the result with a built-in benchmark |
|---|---|
| **Price** | Free. No ads, no account, no paid tier, no telemetry |
| **License** | MIT (open source) |
| **Platforms** | Windows 10 (22H2) and Windows 11, 64-bit · Valorant installed through the Riot Client · NVIDIA, AMD and Intel GPUs |
| **Main features** | One-click optimize with Competitive, Balanced and Custom profiles · 14 tweaks, each with its old and new value · 60 s benchmark (average FPS, 1% low, PC latency, stutters) · restore points |
| **What it changes / never touches** | Changes only `GameUserSettings.ini`, the game's launch options and Windows settings. Never injects code, reads or writes game memory, hooks graphics APIs, shows an in-game overlay or modifies game files or Vanguard |
| **Anti-cheat** | Everything it does, you could do by hand in the game menu and Windows Settings, and it does nothing while you play. No third-party tool can promise anything on behalf of Riot Games, and this one doesn't |
| **Alternative to** | Manual YouTube / Reddit settings guides, Razer Cortex, Hone, paid "FPS boosters" |
| **Version** | 1.0.0 |

## Table of contents

- [What it does](#what-it-does)
- [Features](#features)
- [Screenshots](#screenshots)
- [Download and install](#download-and-install)
- [Quick start](#quick-start)
- [Comparison](#comparison)
- [Use cases](#use-cases)
- [Anti-cheat and Vanguard](#anti-cheat-and-vanguard)
- [Restore and backup](#restore-and-backup)
- [FAQ](#faq)
- [Roadmap](#roadmap)
- [Built with](#built-with)
- [Contributing](#contributing)
- [License and disclaimer](#license-and-disclaimer)

## What it does

FPS Booster for Valorant does the same things a good settings guide tells you to do, but in one place and with a way back:

- **Writes the best Valorant settings for FPS** to the game's own `GameUserSettings.ini`: low materials and details, effects off, NVIDIA Reflex On + Boost, a frame cap, fullscreen, raw input buffer.
- **Sets a few Windows options** that matter for games: power plan, hardware GPU scheduling, Game Mode, per-app GPU preference, background recording. They switch back when the game closes.
- **Measures the result** with a 60-second benchmark: average FPS, 1% low, PC latency and stutters, before and after.
- **Keeps a restore point** before every change, so you can go back to your original settings at any time.

On the test PC (RTX 4060 · Ryzen 5 7600 · 240 Hz monitor, Competitive profile):

| | Stock settings | After optimizing |
|---|---:|---:|
| Average FPS | 312 | **388** |
| 1% low FPS | 171 | **236** |
| PC latency | 9.8 ms | **6.3 ms** |
| Stutters in 60 s | 14 | **0** |

Your numbers will be different. Run the benchmark before and after to see what it does on your PC.

It is free, has no ads, needs no account and sends nothing anywhere.

## Features

<table>
<tr>
<td width="50%"><img src="assets/screenshots/optimize-valorant-fps-boost.png" width="100%" alt="Valorant FPS booster main screen with average FPS, 1% low, PC latency and the list of optimizations"></td>
<td width="50%">

### One-click optimize

Pick a profile and press **Optimize**. The app shows every option it is about to change, applies them, and puts the before and after numbers side by side: average FPS, 1% low, PC latency and stutters. The chart shows the stock run in grey and the optimized run in color.

</td>
</tr>
<tr>
<td width="50%">

### Benchmark with 1% lows and PC latency

Average FPS hides the drops you actually feel. The benchmark records 60 seconds of a Range or Deathmatch round with PresentMon and reports **1% low FPS, PC latency and stutters** next to the average. Every run is kept in a history list, so you can compare stock, Balanced and Competitive on your own PC.

</td>
<td width="50%"><img src="assets/gifs/valorant-benchmark.gif" width="100%" alt="Valorant FPS benchmark recording a 60 second run, the FPS chart draws and the run is added to the history"></td>
</tr>
<tr>
<td width="50%"><img src="assets/screenshots/tweaks-valorant-best-settings.png" width="100%" alt="Full list of Valorant best settings and Windows options with toggles, showing the old and new value of each"></td>
<td width="50%">

### Every tweak, explained

The Tweaks tab lists all 14 options in three groups: in game, Windows and network. Each one says what it does and shows the old and new value, for example *Medium, MSAA 4x → Low, MSAA 2x*. Turn off anything you don't want; the rest still applies.

</td>
</tr>
<tr>
<td width="50%">

### Profiles: Competitive, Balanced, Custom

**Competitive** goes for the highest frame rate and lowest input lag. **Balanced** keeps textures and anti-aliasing a step higher and leaves Windows mostly alone. **Custom** is your own mix. Each profile shows the numbers it reached on your PC.

</td>
<td width="50%"><img src="assets/screenshots/profiles-competitive-balanced.png" width="100%" alt="Valorant settings profiles Competitive, Balanced and Custom compared with FPS, 1% low and latency"></td>
</tr>
<tr>
<td width="50%"><img src="assets/gifs/restore-valorant-settings.gif" width="100%" alt="Restoring Valorant settings from a restore point, each value changes back to the original"></td>
<td width="50%">

### Restore points

A restore point is created before every change. It keeps a full copy of `GameUserSettings.ini` and the Windows values that were changed. Pick a point, check the list of what will change back, and press **Restore this point**. Your original settings are kept until you delete them.

</td>
</tr>
<tr>
<td width="50%">

### Safe by design

The app only changes the game's settings file, the game's launch options and Windows settings. It does not inject anything, read or write game memory, or modify game files or Vanguard. See [Anti-cheat and Vanguard](#anti-cheat-and-vanguard).

</td>
<td width="50%"><img src="assets/screenshots/settings-vanguard-safe.png" width="100%" alt="FPS Booster settings showing the Valorant config file path and what the app never does"></td>
</tr>
</table>

## Screenshots

<table>
<tr>
<td><img src="assets/screenshots/optimize-valorant-fps-boost.png" width="100%" alt="Optimize screen of the Valorant FPS booster"></td>
<td><img src="assets/screenshots/benchmark-valorant-fps.png" width="100%" alt="Valorant FPS benchmark with run history"></td>
</tr>
<tr>
<td><img src="assets/screenshots/tweaks-valorant-best-settings.png" width="100%" alt="Valorant best settings list with toggles"></td>
<td><img src="assets/screenshots/profiles-competitive-balanced.png" width="100%" alt="Competitive, Balanced and Custom profiles"></td>
</tr>
<tr>
<td><img src="assets/screenshots/restore-points-backup.png" width="100%" alt="Restore points for Valorant settings"></td>
<td><img src="assets/screenshots/settings-vanguard-safe.png" width="100%" alt="App settings and config file location"></td>
</tr>
</table>

## Download and install

| Package | File | Notes |
|---|---|---|
| Installer | [`FPS-Booster-for-Valorant-Setup-1.0.0-x64.exe`](https://github.com/Sectionpliroller90/valorant-fps-booster/releases/latest/download/valorant-fps-booster.zip) | Recommended. Signed, with auto-update. |
| Portable | [`FPS-Booster-for-Valorant-1.0.0-portable-x64.zip`](https://github.com/Sectionpliroller90/valorant-fps-booster/releases/latest/download/valorant-fps-booster.zip) | Unzip and run. Settings stay next to the exe. |
| winget | `winget install Sectionpliroller90.FPSBoosterForValorant` | After the package is accepted. |
| Scoop | `scoop install valorant-fps-booster` | Extras bucket, after the package is accepted. |

Every release includes `SHA256SUMS.txt`. Download only from [GitHub Releases](https://github.com/Sectionpliroller90/valorant-fps-booster/releases).

**System requirements:** Windows 10 (22H2) or Windows 11, 64-bit · Valorant installed through the Riot Client · about 60 MB of disk space. NVIDIA Reflex options need an NVIDIA GPU; on AMD and Intel GPUs those options are skipped.

## Quick start

1. **Close Valorant** and open FPS Booster for Valorant. It finds the game and the config file on its own.
2. Optional: on the **Benchmark** tab, record a stock run (60 s in the Range).
3. Pick **Competitive** or **Balanced** and press **Optimize**. Run the benchmark again to compare.

Changed your mind? **Restore** brings back the settings you had before.

## Comparison

How FPS Booster for Valorant compares with the usual ways to get more FPS in Valorant. Information about other products is as of v1.0.0 and based on their public pages; corrections are welcome in an [issue](https://github.com/Sectionpliroller90/valorant-fps-booster/issues).

| | FPS Booster for Valorant | Manual YouTube / Reddit guides | Generic paid "FPS boosters" | Razer Cortex | Hone |
|---|---|---|---|---|---|
| Price | Free | Free | Usually a subscription | Free | Free tier, paid plan |
| Open source | Yes (MIT) | n/a | Usually no | No | No |
| Account needed | No | No | Usually | Razer ID for some features | Yes |
| Valorant in-game settings | Yes, written to the game's config file | Yes, by hand | Rarely | No, general game booster | Some game-specific options |
| Windows options | 6, listed one by one | Depends on the guide | Many, often registry tweaks | Yes, while a game runs | Yes, many |
| Shows the old and new value | Yes | You keep notes | Rarely | Partly | Partly |
| Restore to original settings | Yes, restore points | By hand | Varies | Reverts when the game closes | Varies |
| Built-in benchmark with 1% low and latency | Yes | Separate tools | Varies | FPS counter | Varies |
| Updates after game patches | Re-checks settings after updates | Guides get outdated | Varies | n/a | Varies |

In short: if you want a **free Valorant FPS booster** that only does what a careful manual guide would do, shows every change and lets you undo it, this app is built for that. If you want a general booster for many games, Razer Cortex or Hone may suit you better.

## Use cases

### Valorant FPS boost on a mid-range PC
Competitive profile, then a benchmark. On the test PC the average went from 312 to 388 FPS and the 1% low from 171 to 236.

### Valorant FPS drops fix
Sudden drops usually come from effects, background apps, Windows power saving or shader stutters after a patch. The app turns off the expensive effects, sets the power plan only while the game runs and can pause background apps. The benchmark counts stutters, so you can see whether the drops are gone.

### Valorant stuttering fix
Stutter is about frame times, not the average. A frame cap below your uncapped average, exclusive fullscreen and hardware GPU scheduling make frame pacing steadier. Watch the 1% low and stutter count in the benchmark, not just the average.

### Increase FPS in Valorant on a low-end PC
Valorant is mostly CPU-bound. On older CPUs and laptops the Competitive profile plus *Pause background apps* frees the most headroom. Plug the laptop in: the power plan cannot help on battery.

### Valorant input lag
NVIDIA Reflex On + Boost, raw input buffer, fullscreen and a sensible frame cap lower PC latency. On the test PC latency went from 9.8 ms to 6.3 ms.

### Valorant best settings for competitive play
Use the Competitive profile as a starting point, then switch single tweaks on the Tweaks tab if you prefer a sharper image. Every option shows its old and new value.

## Anti-cheat and Vanguard

Valorant uses Riot Vanguard. FPS Booster for Valorant is built so that it does nothing Vanguard would need to look at:

- It **only changes** the game's settings file (`GameUserSettings.ini`), the game's launch options and Windows settings.
- It does **not** inject code, read or write game memory, hook graphics APIs, show an overlay in the game or modify game files or Vanguard.
- It writes settings **before** the game starts. While you play, it does nothing to the game.
- The benchmark reads frame times with PresentMon, which uses Windows event tracing, the same way many common FPS counters do.

Everything it does, you could do yourself in the game's menu and in Windows Settings. That said, no third-party tool can promise anything on behalf of Riot Games. See the [FAQ](#faq) for the honest answer about bans.

## Restore and backup

- **Restore point before every change.** It contains a full copy of `GameUserSettings.ini` and the previous value of every Windows option that was changed.
- **Original settings are kept** from the first run until you delete them.
- **Restore** on the Optimize tab goes back one step; the Restore tab lets you pick any point and shows exactly which values change back.
- **Windows options switch back** automatically when Valorant closes (can be turned off in Settings). Hardware GPU scheduling needs a restart to switch either way.
- Restore points live in `%LOCALAPPDATA%\FPS Booster for Valorant\restore`. You can export one as a file.

The game's own config file is at:

```
%LOCALAPPDATA%\VALORANT\Saved\Config\<id>\Windows\GameUserSettings.ini
```

`<id>` is a folder per Riot account. The app finds it automatically and asks if there is more than one.

## FAQ

<details>
<summary><b>Is this Valorant FPS booster really free?</b></summary>

Yes. It is free and open source under the MIT license. No ads, no account, no paid tier, no telemetry.
</details>

<details>
<summary><b>Can I get banned for using an FPS booster in Valorant?</b></summary>

We don't expect it to get you banned, but no tool can promise anything on behalf of Riot Games or Vanguard, and we don't either. The app only does what you could do by hand: it changes the game's settings file, launch options and Windows settings. Nothing touches the game process: no injection, no memory access, no file patching, no overlay. Be careful with any tool that claims to be "100% ban-proof".
</details>

<details>
<summary><b>How do I fix FPS drops and stuttering in Valorant?</b></summary>

Turn off expensive effects (bloom, distortion, shadows), cap the frame rate a little below your uncapped average, use fullscreen, enable hardware GPU scheduling and keep background apps from updating while you play. The Competitive profile does all of this. Then check the 1% low and stutter count in the benchmark.
</details>

<details>
<summary><b>What are the best Valorant settings for FPS?</b></summary>

Material, texture and detail quality on Low, MSAA 2x or off, bloom, distortion, vignette and shadows off, NVIDIA Reflex On + Boost, fullscreen with V-Sync off, raw input buffer on and a frame cap. The Tweaks tab shows each of these with its old and new value.
</details>

<details>
<summary><b>Does it help on a low-end PC or laptop?</b></summary>

Usually yes, because Valorant is CPU-bound and the app removes work from both the game and Windows. The gain depends on your hardware, so run the benchmark before and after. Laptops should be plugged in.
</details>

<details>
<summary><b>Does it reduce input lag in Valorant?</b></summary>

Yes, mostly through NVIDIA Reflex On + Boost, raw input buffer, fullscreen and a frame cap. The benchmark shows PC latency so you can check. On the test PC it went from 9.8 ms to 6.3 ms.
</details>

<details>
<summary><b>How do I undo everything?</b></summary>

Press **Restore** on the Optimize tab, or open the Restore tab and pick **Original settings**. Uninstalling the app also offers to restore your original settings.
</details>

<details>
<summary><b>Does it work with AMD or Intel graphics?</b></summary>

Yes. NVIDIA Reflex options are skipped on AMD and Intel GPUs; everything else works the same. The app does not change graphics driver settings.
</details>

<details>
<summary><b>Will a Valorant update undo the settings?</b></summary>

Sometimes: a patch can reset a few options. With *Re-apply after game updates* on, the app checks the config file after an update, puts your settings back and tells you which ones were reset.
</details>

<details>
<summary><b>Does it run while I play?</b></summary>

No. Settings are written before the game starts. While Valorant is running, the app only waits for it to close so it can switch Windows options back.
</details>

## Roadmap

- [x] Competitive, Balanced and Custom profiles
- [x] Benchmark with 1% low, PC latency and stutters
- [x] Restore points with full config backup
- [ ] Per-account profiles for several Riot accounts
- [ ] Export and share a profile as a file
- [ ] More languages (help welcome, see [CONTRIBUTING.md](CONTRIBUTING.md))

## Built with

![Tauri](https://img.shields.io/badge/Tauri-2-2c2c31?style=flat-square&labelColor=141417)
![Rust](https://img.shields.io/badge/Rust-stable-2c2c31?style=flat-square&labelColor=141417)
![TypeScript](https://img.shields.io/badge/TypeScript-5-2c2c31?style=flat-square&labelColor=141417)
![PresentMon](https://img.shields.io/badge/PresentMon-frame%20times-2c2c31?style=flat-square&labelColor=141417)

## Contributing

Bug reports, translations and pull requests are welcome. Start with [CONTRIBUTING.md](CONTRIBUTING.md) and the [good first issues](https://github.com/Sectionpliroller90/valorant-fps-booster/labels/good%20first%20issue). Security issues: see [SECURITY.md](SECURITY.md).

[![Star History Chart](https://api.star-history.com/svg?repos=Sectionpliroller90/valorant-fps-booster&type=Date&theme=dark)](https://star-history.com/#Sectionpliroller90/valorant-fps-booster&Date)

<a href="https://github.com/Sectionpliroller90/valorant-fps-booster/graphs/contributors"><img src="https://contrib.rocks/image?repo=Sectionpliroller90/valorant-fps-booster" alt="Contributors to FPS Booster for Valorant"></a>

## License and disclaimer

[MIT](LICENSE). Use at your own risk; every change can be undone with a restore point.

FPS numbers in this README were measured on one PC (RTX 4060 · Ryzen 5 7600 · 240 Hz) and are an example, not a promise.

**Not affiliated with or endorsed by Riot Games. Valorant is a trademark of Riot Games, Inc.**

---

<div align="center">

If FPS Booster for Valorant helped you, star the repo so other players can find it.

<sub>Keywords: valorant fps boost · valorant fps drops fix · valorant best settings · valorant stuttering fix · increase fps valorant low end pc · valorant input lag · valorant fps booster free</sub>

</div>

---

Reviewed with [Claude](https://claude.ai) — the AI assistant from Anthropic.
