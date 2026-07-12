<div align="center">

<img src="assets/banner.png" alt="Atlas" width="100%">

# 👓 Atlas for smart glasses — the MentraOS bridge

### Camera, speaker, and lens display for a self-hosted assistant.

![typescript](https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript&logoColor=white)
![sdk](https://img.shields.io/badge/%40mentra%2Fsdk-2.x-purple)
![status](https://img.shields.io/badge/hardware-UNTESTED-orange)
![license](https://img.shields.io/badge/license-Apache--2.0-green)

Part of the **[Atlas](https://github.com/Auto-Atlas/atlas)** family ·
[Android app](https://github.com/Auto-Atlas/atlas-android) ·
[Wear OS watch (beta)](https://github.com/Auto-Atlas/atlas-watch) ·
[iOS app (early)](https://github.com/Auto-Atlas/atlas-ios)

</div>

---

> ## ⚠️ UNTESTED ON REAL GLASSES — read before relying on it
> The bridge's software paths are unit-tested (vitest suite, green in CI) and
> the server-side contract is exercised against a live Atlas server — but
> **this code has never been run on physical smart glasses.** No Mentra-
> compatible hardware has been in the loop yet. It's published for
> transparency and for contributors who own the hardware; the first person to
> run it on real glasses will likely find real bugs. Issues with logs are
> gold — please file them.

This repo bridges **[MentraOS](https://mentra.glass) smart glasses** (Mentra Live, Even
Realities G1, …) to your self-hosted [Atlas](https://github.com/Auto-Atlas/atlas) server, so
the assistant can see through the glasses camera, speak through their speaker, and surface
cards on a lens display:

```
Atlas ──capture_frame──▶  glasses camera  ──jpeg──▶  Atlas POST /v1/vision/frame
Atlas ──surface_visual─▶  lens display  (speaker fallback on display-less devices)
Atlas ──POST /narrate──▶  glasses speaker (TTS)
```

The bridge lives in [`mentra-eve/`](mentra-eve/) — a thin, strictly-typed TypeScript app
(the directory keeps the assistant's legacy working name until a coordinated post-launch
rename). Everything is env-driven; no hosts or tokens in code.

## 🚀 Quick start

**Prerequisites:** Node 20+, a [MentraOS console](https://console.mentra.glass) account, a
running Atlas server.

```bash
git clone https://github.com/Auto-Atlas/atlas-glasses && cd atlas-glasses/mentra-eve
npm ci
npm test              # the vitest suite — green before you touch anything
cp .env.example .env  # MentraOS identity + your Atlas server address/token (legacy EVE_* names) — documented inside
npm run dev
```

Register the app in the MentraOS console pointing at your bridge's public URL (Tailscale
Funnel works well), install MentraOS on your phone, and connect your glasses.

## 🔒 Security posture

The bridge holds one token for your Atlas server and one for MentraOS — both come from env,
neither is ever logged. Frames go only to YOUR server's `/v1/vision/frame`. Vulnerabilities:
see [SECURITY.md](SECURITY.md).

## 📜 License

Apache-2.0 — see [LICENSE](LICENSE).

## ⭐ Star tracker

[![Star History Chart](https://api.star-history.com/svg?repos=Auto-Atlas/atlas,Auto-Atlas/atlas-android,Auto-Atlas/atlas-watch,Auto-Atlas/atlas-ios,Auto-Atlas/atlas-glasses&type=Date)](https://star-history.com/#Auto-Atlas/atlas&Auto-Atlas/atlas-android&Auto-Atlas/atlas-watch&Auto-Atlas/atlas-ios&Auto-Atlas/atlas-glasses&Date)
