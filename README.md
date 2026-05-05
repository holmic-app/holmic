<p align="center">
  <img src="uploads/logo.svg" alt="Holmic" width="80"/>
</p>

# HOLMIC

**Never record with the wrong mic again.**

Holmic monitors your Lark M2 on Windows and warns you when the wrong input is selected, your battery is running low, or your signal looks off — before you press Record.

![Platform](https://img.shields.io/badge/Windows-10%20%2F%2011-0078D4?style=flat-square&logo=windows)
![Status](https://img.shields.io/badge/Linux-soon-555?style=flat-square)
![Status](https://img.shields.io/badge/macOS-soon-555?style=flat-square)
<a href="https://www.producthunt.com/products/holmic?embed=true&amp;utm_source=badge-featured&amp;utm_medium=badge&amp;utm_campaign=badge-holmic" target="_blank" rel="noopener noreferrer"><img alt="Holmic - Companion app for your Hollyland Lark M2 mic on any PC. | Product Hunt" width="250" height="54" src="https://api.producthunt.com/widgets/embed-image/v1/featured.svg?post_id=1138793&amp;theme=light&amp;t=1777981922926"></a>

![Holmic — wrong input detected](uploads/screenshot-wrong-input.png)

---

## The problem

**Windows won't tell you before it records from the wrong mic.**

| | |
|---|---|
| **01** Connect Lark M2 | Windows keeps the previous mic active. |
| **02** Open Zoom / Audition | No warning. No indicator. |
| **03** 30 minutes later | The take is ruined. |

Holmic catches this before you press Record.

---

## How it works

**01 — Catch the wrong input instantly**
Orange banner fires the moment Windows routes audio anywhere but your Lark M2. One click switches back — no Settings, no Control Panel.

![switch-mic](uploads/switch-mic.png)
![green-mic](uploads/green-mic.png)

**02 — Real time remaining, not an icon**
Not green / yellow / red. Actual minutes: `89% · ~6h 1m` or `12% · ~18m left` (red). Know before you sit down whether you'll make it through the session.

![battery](uploads/battery.png)

**03 — Live waveform · LUFS · dB peaks**
10-second rolling history. LUFS and peak dB in real time. Clip peaks flagged immediately.

![battery](uploads/waveform.gif)

**04 — Control Gain and Noise Reduction**
Adjust Gain (1–6) and NR from the app. Settings push to the Lark M2 hardware via USB in real time.

![Gain and NR controls](uploads/screenshot-gain-nr.png)

**05 — Double-press = your command**
Assign the TX button double-press to Mute, a DAW shortcut, or any shell script. Trigger cues without touching your computer.

![DoubleClick](uploads/double-click.png)

**06 — Tray icon · always watching**
Holmic lives in the system tray showing live battery %. Auto-starts with Windows. Near-zero CPU.

![Tray visuals](uploads/tray-status.png)

![Tray muted](uploads/muted.png)

And if all good, but wrong microphone is active
![Tray blink — wrong mic warning](uploads/blink.gif)

---

## Download

Go to [**Releases**](../../releases/latest) and grab the latest installer.

> Unfamiliar executable? Check the [VirusTotal report](https://www.virustotal.com/gui/file/725b93c575d17fd6a146c4bbd254ab45862e7b028bc32cce30e34a77b961fddd/behavior) linked in each release.

---

## Pricing

| | Trial | [License](https://buy.polar.sh/polar_cl_zG3Ctqj11TYX8QJNrkzBY1tq1ZHLBxNQmuhse0DkBkY) |
|---|---|---|
| **Price** | Free | $14.99 — lifetime |
| Battery % (both mics) | ✓ | ✓ |
| Connection status | ✓ | ✓ |
| Current Gain & NR | ✓ | ✓ |
| TX button reaction | ✓ | ✓ |
| Live waveform / LUFS | — | ✓ |
| Change Gain & NR remotely | — | ✓ |
| Reassign double-press button | — | ✓ |
| Machine activations | — | 3 |
| Offline grace period | — | 14 days |
| Free updates | — | Forever |

No subscription · Sold via [Polar.sh](https://buy.polar.sh/polar_cl_zG3Ctqj11TYX8QJNrkzBY1tq1ZHLBxNQmuhse0DkBkY) · Instant delivery

---

## FAQ

<details>
<summary>Does it work without internet?</summary>

Yes. Holmic runs entirely locally. After activation, up to 14 days offline before a brief check-in. No audio data ever leaves your machine.
</details>

<details>
<summary>Can it switch the Windows default input?</summary>

Yes — one click. The "Switch to Lark M2" button changes the Windows default recording device instantly, without opening Settings.
</details>

<details>
<summary>Does it change hardware settings?</summary>

Yes. Gain and Noise Reduction are pushed to the Lark M2 hardware via USB in real time.
</details>

<details>
<summary>Is it a subscription?</summary>

No. $14.99 once, forever. One purchase covers 3 machines. Deactivate any time to move the license.
</details>

<details>
<summary>What does the Trial include?</summary>

Battery %, connection status, current Gain and NR, and TX button reaction. Waveform, changing settings, and reassigning double-press require a license.
</details>

<details>
<summary>Does it work with other mics?</summary>

Holmic is built specifically for the Lark M2. Support for other models may come in future updates. Any other need to test, welcome.
</details>

---

<sub>Holmic is an independent project and is not affiliated with, authorized, or endorsed by Hollyland Technology.</sub>
