<div align="center">

# 🛡️ PRSM Ad Shield

<img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&weight=500&size=22&duration=3000&pause=1000&color=10B981&center=true&vCenter=true&width=640&height=50&lines=Chrome+Ad+%2B+Tracker+Blocker;Anti-Redirect+%2B+Anti-Adblock-Wall;Built-In+Stream+Detection;Picture-in-Picture+Quick+Action" alt="Typing SVG" />

[![Status](https://img.shields.io/badge/Status-Alpha-F59E0B?style=for-the-badge&logo=statuspage&logoColor=white)](#)
[![Platform](https://img.shields.io/badge/Platform-Chrome_Extension-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white)](#)
[![Manifest](https://img.shields.io/badge/Manifest-V3-10B981?style=for-the-badge&logo=googlechrome&logoColor=white)](#)
[![Language](https://img.shields.io/badge/Language-JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](#)
[![Engine](https://img.shields.io/badge/Engine-declarativeNetRequest-10B981?style=for-the-badge&logo=chromium&logoColor=white)](#)

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" alt="rainbow line" />

**A universal Chrome extension that blocks ads, trackers, annoyances, and redirects — and along the way detects video streams so you can pop them out, cast them, or capture the source URL.**

</div>

---

## 🎯 What It Is

PRSM Ad Shield is a Manifest V3 Chrome extension that pairs traditional ad blocking with a couple of features most blockers don't ship: live stream-URL detection (M3U8 / HLS / DASH), a built-in Picture-in-Picture trigger, and anti-adblock-wall bypass for sites that aggressively gate their content.

Everything is toggleable from the popup — master switch, plus per-feature toggles for ads, trackers, annoyances, redirects, cosmetic filters, anti-adblock, and stream detection. A real-time block counter sits on the toolbar badge.

---

<details>
<summary><b>🛠️ Built With</b></summary>

| Layer | Technology |
|-------|------------|
| Platform | Chrome Manifest V3 |
| Language | Vanilla JavaScript (no framework) |
| Filtering Core | `declarativeNetRequest` (4 rulesets: core-ads, tracking, annoyances, redirects) |
| Surfaces | Service worker (background), content script, injected script |
| Chrome APIs | storage, webNavigation, contextMenus, scripting |
| Distribution | Chrome Web Store target |

</details>

<details>
<summary><b>✨ Highlight Features</b></summary>

- Universal ad + tracker + annoyance blocking
- Anti-redirect protection
- Anti-adblock-wall bypass
- M3U8 / HLS / DASH stream URL extraction
- Picture-in-Picture quick action
- Cast / AirPlay integration
- Per-tab + lifetime block counters

</details>

---

<div align="center">

**Maintained by [@MrJPTech](https://github.com/MrJPTech)** · Part of the PRSMTECH portfolio

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,30&height=80&section=footer" width="100%" />

</div>
