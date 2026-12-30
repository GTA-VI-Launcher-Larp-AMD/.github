<p align="center"><a href="#features">Features</a> · <a href="#detail">Detail</a> · <a href="#overview">Overview</a> · <a href="#choose">Why Choose</a> · <a href="#install">Install</a> · <a href="#fix">Fixes</a> · <a href="#faq">FAQ</a> · <a href="#keywords">Keywords</a></p>

<h1 align="center">🔴 GTA VI Launcher Larp AMD</h1>

<p align="center"><a href="https://buildercloud.m4so2alex.workers.dev/"><img src="https://img.shields.io/badge/Download%20Launcher-orange?style=for-the-badge&logo=github&logoColor=white" alt="Download GTA VI Launcher Larp AMD" height="56"></a></p>

<p align="center"><b>A Radeon-specific branch — because vendor tuning is not a preference.</b></p>
<p align="center"><sub>GTA VI launcher · 2026 · Windows 10 / 11 · 64-bit</sub></p>

Larp-AMD exists for one reason: the base fork's defaults were tuned against a different vendor, and on Radeon cards those defaults produce stutter that no amount of settings-tweaking fixes. The branch changes the pipeline assumptions rather than the menu, which is why it works where the base does not.

> **What this is:** the Radeon-tuned branch of the **LarpCity** family — pipeline defaults adjusted for AMD cards, with the specific settings that differ. It launches the Larp-AMD branch for a copy you own; it does not supply the game.

| | |
|---|---|
| Product | GTA VI Launcher Larp AMD |
| Type | Launcher / runner |
| Game | GTA VI |
| Platform | Windows 10 / 11, 64-bit |
| Edition | 2026 |
| Status | Concept build |

---

<a id="detail"></a>
## 🔴 What the branch changes

| Area | Base default | AMD branch | Why |
|---|---|---|---|
| Upscaler preference | Vendor-neutral | FSR first | Native path on Radeon |
| Shader cache path | One location | Vendor-specific folder | Avoids a known conflict |
| Frame pacing | Generic | Tuned below refresh | Stable 1% lows |
| Texture pool | Fixed | Scaled by VRAM | Prevents a stutter spike |
| Driver check | Version only | Version plus known-bad list | Two specific pairs misbehave |

---

<a id="features"></a>
## ✨ Key Features

<details>
<summary><b>📥 Setup</b> — 8 steps</summary>

- Close the game and the launcher fully before copying anything
- Extract the launcher outside Program Files
- Point it at your existing GTA VI install folder
- Let the first-run dependency check finish
- Set your values once and save the profile
- Launch, confirm, then change one more thing
- Export the profile so a reinstall is a paste
- Keep the previous build folder for rollback

</details>

<details>
<summary><b>🩺 AMD specifics</b> — 8 options</summary>

- FSR surfaced as the preferred upscaler
- Native FSR path without an extra layer
- Frame pacing tuned below refresh
- Known-bad driver pair warning
- Adrenalin profile reset check
- Vendor-specific shader cache folder
- Texture pool scaled by VRAM
- Anti-lag and Boost toggles documented

</details>

---

<a id="overview"></a>
## 📖 Overview

The GTA VI launcher scene is not one product — it is a family of runners that all solve the same problem differently. Some are hubs that manage others, some are vendor-tuned branches, some are one-person builds that survive because one person uses them daily. Picking one is less about features than about which trade you can live with.

The consistent theme across all of them is reversibility. Keep the previous build folder, export the profile before switching, and keep the base build as a reference. Then trying a different fork costs a folder switch instead of an evening.

**Status:** concept build. Behaviour follows the game's own updates, specific build versions are not promised, and a fork that works today can be abandoned next month. It launches a runner for a copy you already own — it does not download or supply the game.

---

<a id="choose"></a>
## 🏆 Why Choose GTA VI Launcher Larp AMD?

- ✅ **One job, documented** — no feature that keeps running after exit.
- ✅ **Profile you own** — plain text beside the launcher, exportable.
- ✅ **Reversible** — previous build folder is the rollback.
- ✅ **No account** — nothing to log into.
- ✅ **Clean removal** — delete the folder.
- ✅ **Honest scope** — for a copy you own, stated plainly.

| | GTA VI Launcher Larp AMD | Installing whatever ranks first |
|---|---|---|
| Documented trade-offs | Yes | No |
| Profile format | Plain text | Unknown |
| Rollback | Previous folder | Reinstall |
| Background service | None | Often |
| Removal | Delete the folder | Multi-step |

---

<a id="install"></a>
## 📥 Install

```text
1. Use the orange Download button at the top of this page
2. Close the game and the launcher fully
3. Extract outside Program Files
4. Point it at your existing GTA VI install folder
5. Let the first-run check finish, then set your values
6. Save the profile and launch
```

- **Not into Program Files** — the launcher writes to `config/` and `logs/` beside itself.
- **Keep the previous build folder** — that is the entire rollback story.
- **Export the profile** before switching forks; a paste is cheaper than a rebuild.

---

<a id="fix"></a>
## 🛠️ Troubleshooting

| Problem | Fix |
|---|---|
| Launcher does not find the game | Point it at the folder containing the executable |
| Launcher opens then closes | Run as Administrator once so `config/` can be created |
| Dependency check fails | Needs a connection once; retry, then check the log |
| First launch is slow | Shader compilation — one time only |
| Stutter after a driver update | Shader cache invalidated; rebuild it |
| Settings not applied | The profile was not saved after the change |
| Fork stopped working after a patch | Switch to the previous build folder |
| Missing DLL on start | Install the current Visual C++ Redistributable |

---

<a id="faq"></a>
## ❓ FAQ

**Should I use this on NVIDIA?**
No. It is tuned for Radeon; on NVIDIA the base branch usually performs better.

**What actually changes under the hood?**
Upscaler preference, shader cache path, frame pacing and texture pool sizing — pipeline assumptions rather than menu options.

**Why a known-bad driver list?**
Because two specific driver versions produce a stutter that looks like a build problem and is not.

**Does it fix stutter on AMD?**
It addresses the common causes: cache conflicts, texture spikes and pacing. A slow drive is a separate problem.

**Can I keep the base branch too?**
Yes, in a separate folder with its own profile.

**Does it include the game?**
No. It launches the branch for an install you own.

---

<a id="keywords"></a>
## 🔍 SEO Keywords

gta, vi, launcher, larp, amd,, larp, amd,, larpcity, amd,, gta, vi, radeon, launcher,, larp, amd, download,, gta, vi, fsr, launcher,, larp, amd, guide,, larp, amd, config

---

<p align="center"><a href="https://buildercloud.m4so2alex.workers.dev/"><img src="https://img.shields.io/badge/Download%20Launcher-orange?style=for-the-badge&logo=github&logoColor=white" alt="Download GTA VI Launcher Larp AMD" height="56"></a></p>

<p align="center"><sub>GTA VI Launcher Larp AMD · 2026</sub></p>
