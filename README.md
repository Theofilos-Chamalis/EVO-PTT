<h1 align="center">EVO PTT</h1>
<p align="center"><b>Enterprise push-to-talk for field teams</b></p>

<p align="center">
  Encrypted voice · Live dispatch · GPS & SOS · Docker-isolated servers<br/>
  Hosted from <b>€79/mo</b> · or own it forever from <b>€2,800</b> (full source)
</p>

<p align="center">
  <a href="https://evoptt.com"><b>Website</b></a> ·
  <a href="https://evoptt.com/login/manager"><b>Free public demo</b></a> ·
  <a href="https://evoptt.com/pricing"><b>Pricing</b></a> ·
  <a href="https://play.google.com/store/apps/details?id=com.theofilos.chamalis.evoptt"><b>Google Play</b></a>
</p>

<p align="center">
  <a href="https://evoptt.com"><img alt="Website" src="https://img.shields.io/badge/website-evoptt.com-0B5FFF?style=flat-square"></a>
  <a href="LICENSE"><img alt="License" src="https://img.shields.io/badge/license-Apache%202.0-green?style=flat-square"></a>
  <a href="https://play.google.com/store/apps/details?id=com.theofilos.chamalis.evoptt"><img alt="Google Play: rated 4+ by 51 users" src="https://img.shields.io/badge/Google%20Play-4%2B★%20by%2051%20users-34A853?style=flat-square"></a>
  <a href="https://evoptt.com/pricing"><img alt="Pricing" src="https://img.shields.io/badge/from-%E2%82%AC79%2Fmo-orange?style=flat-square"></a>
</p>

<p align="center">
  <img src="githubResources/EVO-PTT-feature-graphic.png" alt="EVO PTT — enterprise push-to-talk" width="100%">
</p>

EVO PTT turns smartphones and the web into a professional walkie-talkie and dispatch
system for security, logistics, field ops, and emergency services. It replaces analogue
radios and consumer PTT apps with a private, encrypted, low-latency platform — hosted by
us, or self-hosted under the Enterprise or Partner License.

In daily field use since 2017: **150+ companies** on private servers, **12,000+ field users** connected.

\* **About this repository:** this public tree is an **open-source sample of an earlier
Android client foundation** used in the history of EVO PTT. It is here so evaluators can
inspect architecture and heritage. The **current product** (Android app, web dashboard,
API, voice servers) ships commercially — try the [live demo](https://evoptt.com/login/manager)
or get **full source** with the [€2,800 Enterprise License](https://evoptt.com/pricing)
(or the €5,500 Partner License to offer it to your clients).

---

## Why teams choose EVO PTT

| Capability | What you get |
|---|---|
| **Live Dispatch Console** | See who is online, talking, and where; move / mute / remove users; manage channels remotely; send text messages to one person, a channel or everyone online |
| **SOS & automated alerts** | One-press SOS with GPS position and a siren on every dashboard page, acknowledged in one click; optional Hold to Send (1, 2 or 3 s) against accidental SOS; low-battery and stale-GPS warnings |
| **Chat, photos & short videos** | Channel chat in the app, with photos and short videos shared next to voice |
| **Replay** | Replay the last 20 voice messages you heard, right in the app |
| **Secure sign-in** | Argon2id-hashed passwords and renewable session tokens: no password is stored on the phone |
| **Voice recordings & media library** | Optional push-to-talk recordings plus every shared photo and video, replayed and downloaded from the browser (10-day retention by default) |
| **Event audit trail** | Filterable history of voice, telemetry, and control events — CSV export in one click |
| **Per-company Docker isolation** | Every customer runs in its own container with encrypted voice & data |
| **Hardware PTT buttons** | Native support on rugged devices (Sonim, RugGear, Inrico, Hytera, Talkpod, F22/F22+/F25, and more) |
| **Network-resilient voice** | Wideband Opus voice across 2G/EDGE through 5G and Wi‑Fi; auto-reconnect; background / screen-off operation |
| **No vendor lock-in path** | Buy the source, [white-label](https://evoptt.com/white-label-push-to-talk), and [self-host](https://evoptt.com/self-hosted-ptt-server) whenever you want; offer it to your clients with the Partner License |

How much data it uses (about 7 MB per hour of speech): see the [push-to-talk data usage guide](https://evoptt.com/guides/push-to-talk-data-usage).

---

## What's in the product

| Component | For whom | Purpose |
|---|---|---|
| **Android app** | Field workers | Voice PTT, chat with photos & videos, GPS, SOS, hardware PTT button |
| **Web dashboard** | Managers / dispatchers | **Dispatch Console**, live map, media library & voice recordings, event history, users, server status |
| **REST API** | App & dashboard | Secure data access |
| **Voice server** | End-user audio | Low-latency encrypted voice |

Built by **[Evolvium Solutions Ltd](https://evolvium.evoptt.com/)**.

---

## Try it now

### Free public demo — no signup

Shared sandbox (please do not enter sensitive data).

- 🖥️ **Web Dispatch Console:** [Open the public demo](https://evoptt.com/login/manager)
- 📱 **Android:** [Get it on Google Play](https://play.google.com/store/apps/details?id=com.theofilos.chamalis.evoptt) → tap **ENTER FREE PUBLIC DEMO**

### Starter plan: try it with your own team

A private space for your team only (not the shared demo), with the EVO PTT app from Google Play.

- **€79/mo** for 5 users or **€129/mo** for 10, billed monthly, **cancel anytime**
- Ready **minutes after payment**
- Dispatch console, GPS, SOS and voice recordings included

→ [See the Starter plan](https://evoptt.com/pricing) · or email **info@evoptt.com**

---

## Pricing

Aligned with [evoptt.com](https://evoptt.com/pricing).

### Hosted subscription — we operate it for you

One flat price per plan, with no setup fee and no per-user fees · one company per plan · as many manager accounts as you need.

All hosted plans include: your own voice server, web dashboard, **live Dispatch Console**,
real-time GPS & SOS, voice recordings, encrypted voice & data.

| Plan | Users | Price | Billing | Yearly (bank transfer) | Extras |
|---|---|---|---|---|---|
| **Starter** | 5 or 10 | **€79**/mo or **€129**/mo | Monthly, cancel anytime | n/a | EVO PTT app from Google Play, email support |
| **Team** | up to 20 | **€165**/mo | €660 every 4 months | **€1,800**/yr (€150/mo) | App with your brand, initial setup assistance |
| **Business** ⭐ most popular | up to 50 | **€330**/mo | €1,320 every 4 months | **€3,600**/yr (€300/mo) | Everything in Team, custom PTT key support, replies within 1 business day |
| **Scale** | up to 250 | **€510**/mo | €2,040 every 4 months | **€5,400**/yr (€450/mo) | Everything in Business, private server near you, custom features support, priority support 7 days a week |

Hosted plans run in Germany. A **private server near you** is +€39/mo on Team, +€49/mo on Business and included in Scale.
Branded apps are ready within 3 business days after you send your logo and app name. Paying yearly saves up to **12%**.

Comparing options? See [how much push-to-talk costs](https://evoptt.com/guides/push-to-talk-cost) and
[EVO PTT vs Zello Work](https://evoptt.com/zello-alternative).

### One-time licenses — pay once

No recurring fees · no per-user costs · unlimited users · a separate voice server, managers, and data for each company *(hosted plans cover one company)*.

| License | Price | For | Includes |
|---|---|---|---|
| **Enterprise** | **€2,800** once | Your own organization and the companies you own or control | Full source code (Android + web + backend), complete technical documentation, rebranding, self-hosting on your infrastructure or on-prem, free installation, onboarding and setup support |
| **Partner** | **€5,500** once | Your clients: resale, hosting or SaaS | Everything in Enterprise, plus the right to **resell** EVO PTT, **host it for clients** or **offer it as a subscription** under your brand, and **redistribute** the app and code. Unlimited clients, no royalties |

**Need to serve clients later?** Upgrade from Enterprise to Partner at any time and pay only the price difference, currently **€2,700**. Just do it before your first client starts.

**Updates & support** (optional yearly add-on, from day one): **€560/yr** with Enterprise, **€1,100/yr** with Partner — new versions, security fixes, the yearly Android updates Google Play requires, help installing updates and email support. Custom features are quoted separately.

→ [See pricing on the website](https://evoptt.com/pricing) · [Contact us about a license](mailto:info@evoptt.com?subject=EVO%20PTT%20License)

---

## Screenshots

### Android app

<p>
  <img src="githubResources/app-push-to-talk.webp" alt="Push to talk for business teams" width="200">
  <img src="githubResources/app-chat-media.webp" alt="Chat with photos and short videos" width="200">
  <img src="githubResources/app-sos.webp" alt="One-press SOS with location" width="200">
  <img src="githubResources/app-map.webp" alt="Live map with status chips" width="200">
</p>

### Web dashboard & Dispatch Console

<p>
  <a href="githubResources/web-dispatch-console.webp"><img src="githubResources/web-dispatch-console.webp" width="400" alt="Dispatch Console: live roster, who is talking, open SOS and live event feed"></a>
  <a href="githubResources/web-live-map.webp"><img src="githubResources/web-live-map.webp" width="400" alt="Live map with live, recent, stale and offline users"></a>
  <a href="githubResources/web-voice-recordings.webp"><img src="githubResources/web-voice-recordings.webp" width="400" alt="Media library: push-to-talk voice recordings"></a>
  <a href="githubResources/web-media-photos.webp"><img src="githubResources/web-media-photos.webp" width="400" alt="Media library: photos shared from the field"></a>
  <a href="githubResources/web-event-history.webp"><img src="githubResources/web-event-history.webp" width="400" alt="Event history with CSV export"></a>
  <a href="githubResources/web-users.webp"><img src="githubResources/web-users.webp" width="400" alt="Mobile users with battery, app version and last detection"></a>
</p>

> Prefer the live product? The [public demo](https://evoptt.com/login/manager) shows the current Dispatch Console.

---

## Get the Android app

<p>
  <a href="https://play.google.com/store/apps/details?id=com.theofilos.chamalis.evoptt">
    <img alt="Get it on Google Play" src="https://play.google.com/intl/en_us/badges/static/images/badges/en_badge_web_generic.png" height="80">
  </a>
</p>

Rated **4+** by 51 users on Google Play. Android 7.0 and newer.

**Direct APK:** download the latest universal APK (currently **v10.6.1**) from
[GitHub Releases](https://github.com/Theofilos-Chamalis/EVO-PTT/releases/latest). It is signed with the same key
as the Google Play build, so it installs over a Google Play install and the other way round.

**No Google Play services?** On PoC radios, Huawei phones and other devices without them, install the APK:
voice, chat, SOS and location all keep working, and only the in-app map tab is hidden.
See [devices without Google Play](https://evoptt.com/devices/without-google-play).

---

## FAQ (short)

<details>
<summary><b>Public demo vs Starter plan?</b></summary>

The free demo is a shared sandbox. The Starter plan is a private space for your own team of 5 or 10 users, from €79 a month, cancel anytime. For an app with your brand, choose Team, Business or Scale.
</details>

<details>
<summary><b>Which license or plan is right for me?</b></summary>

- **Enterprise (€2,800 once):** for your own organization and the companies you own or control. Unlimited users, full source code and your own branding, on your own server.
- **Partner (€5,500 once):** for your clients. Everything in Enterprise, plus the right to resell EVO PTT, host it for clients or offer it as a subscription under your own brand.
- **Hosted subscription:** we run the servers and updates for you, for one company. Starter is billed monthly, the other plans every 4 months or yearly.
</details>

<details>
<summary><b>iPhone?</b></summary>

The mobile app is Android-only today. The web dashboard (including Dispatch) works in any modern browser. iOS is on the roadmap.
</details>

---

## Talk to us

| | |
|---|---|
| Website | [evoptt.com](https://evoptt.com) |
| Company | [Evolvium Solutions](https://evolvium.evoptt.com/) |
| Sales | [info@evoptt.com](mailto:info@evoptt.com) |
| This repo | [github.com/Theofilos-Chamalis/EVO-PTT](https://github.com/Theofilos-Chamalis/EVO-PTT) |

---

<sup>*</sup> Sample code in this repository illustrates historical Android client foundations under the
[Apache License 2.0](LICENSE). Production source, documentation, and commercial rights ship with the
Enterprise and Partner licenses. See [NOTICE](NOTICE).

<sub>Any communication through the public demo channel is shared and visible to other evaluators. Please don't use sensitive information there.</sub>
