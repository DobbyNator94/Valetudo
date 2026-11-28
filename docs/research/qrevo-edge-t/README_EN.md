# Analysis: Roborock Qrevo Edge (T) × Valetudo

> Research document in the fork `DobbyNator94/Valetudo`.
> As of 2026-11-28. Every statement is sourced. **No** support claims were
> invented and **no** robot code definitions were added for this device,
> because there is (yet) no basis for them (see below).

## TL;DR

- **The Roborock Qrevo Edge is NOT supported by Valetudo.**
- Valetudo's list of supported robots is **exhaustive**. Anything not on it is
  not supported. For Roborock, support ends at the **Q7 Max / S8 / S8 Pro
  Ultra** generation. There is **no** Qrevo, S8 MaxV or newer model on the
  list. [1][2][5]
- For the Qrevo Edge (model **QX0VIM**) there is **no public root path**. The
  model appears neither in Dennis Giese's hardware database (robotinfo.dev) nor
  in the teardown index (dontvacuum.me); the **SoC is unknown**. [3][4][6][7]
- **Without root, any Valetudo code change is pointless.** Valetudo runs as its
  own software *on the robot* and requires system-admin (root) access, which is
  only reachable via a security exploit. [1]
- **Conclusion: not feasible right now.** Therefore **no** robot/capability
  definitions were added to the fork on purpose — that would be a fabricated
  support claim. This document records exactly what is missing and what would be
  needed next.

## 1. What exactly is the Qrevo Edge (T)?

- US retail name **Qrevo Edge** → robot model **QX0VIM**, dock **EWFD30LRR**
  (US) / **EWFD30HRR** (EU/230 V). Battery 14.4 V / 6400 mAh. [4][7]
- Name confusion warning: there is also a **Qrevo Edge S5A** with a **different**
  robot model **RRE0VCM** (5200 mAh). That is *not* the same device, just a
  similar name. [8]
- A dedicated "Edge **T**" variant is **not** verifiable as a separate model in
  public sources (FCC manual, Matter certificate, retailer datasheets) — likely
  a regional/marketing label for the same QX0VIM. **Please read the real model
  code from the sticker on the underside of the device** (format `QX0...` or
  `RRE0...`); it is decisive for everything else. [4][8]
- Matter-certified (Vendor 0x1480, Product 0x0101), 2.4 GHz Wi-Fi only. Matter
  only covers basic functions though — no replacement for Valetudo. [9]

## 2. Why "unsupported" is meant definitively

Valetudo is **not** an alternative firmware you "just try". It is software that
replaces the vendor cloud and deeply hooks into the respective vendor firmware.
It requires **permanent root access** to the robot. That root comes exclusively
from security researchers (above all Dennis Giese) who find **0-day exploits**
for one specific model / hardware. Without such an exploit there is no path —
"porting" Valetudo without root is technically impossible. [1]

Quote from the official page (paraphrased): *"This list is exhaustive. If your
robot isn't on it, it is not supported. Please do not ask if someone 'tried'
it."* [1]

## 3. Root status of Roborock generations (for context)

| Model | Root possible? | Root method public? | Valetudo | SoC |
|---|---|---|---|---|
| Roborock Q7 Max | yes (Q2/2022) | **yes** | **yes (supported)** | Allwinner R16 |
| Roborock S8 / S8 Pro Ultra | yes (04/2023) | **yes** | **yes (supported)** | Allwinner MR813 |
| Roborock Q Revo (a75, 2023) | yes (Q2/2023) | **no** | WIP (not "supported") | Allwinner R16 |
| Roborock S7 Max Ultra (a65) | yes (03/2023) | **no** | yes (Builder) | Allwinner R16 |
| **Qrevo Edge (QX0VIM, 2024/25)** | **unknown** | **no** | **no** | **unknown** |

Source: robotinfo.dev rootability table. [3][5] Note: even the older "Q Revo"
(a75) is only **WIP** with a **non-public** root method — and the **Edge is even
newer and not even catalogued in the database**. [3][5]

## 4. Is the Edge Dreame- or Roborock-based?

The assumption "newer Qrevo = Dreame ODM" is **not substantiated** for this
model. The documented Roborock Qrevo/S8 devices use **Allwinner SoCs with
Roborock's own firmware** (partly Ubuntu-, partly OpenWRT/Tina-based), not the
Dreame platform. [3][5] But for the **QX0VIM specifically there is no SoC/firmware
info** — a teardown must clarify that. Do **not** transfer anything from other
models (brick risk). [6][7]

## 5. Possible root paths — and why none is confirmed here

| Path | Usable for QX0VIM? | Reason |
|---|---|---|
| OTA exploit (unsigned FW) | **No** | Only works on old Roborocks (< 2020-03). New FW is signed/encrypted. [10][3] |
| ADB over Wi-Fi/USB | **Unknown** | No public report; modern Roborocks lock ADB. |
| UART / solder points (teardown) | **Unknown** | No teardown/pinout published. [6] |
| "vinda" file method | **No/Unknown** | Model-specific, needs disassembly + soldering, voids warranty; not documented for QX0VIM. [10] |
| Dustbuilder (valetudo builder) | **No** | QX0VIM not listed there. [1][3] |

In short: **for the Qrevo Edge, not a single root path is publicly documented
right now.**

## 6. Feature comparison: what Valetudo *could* do (if root existed) vs. vendor app

For context only — applies to **supported** models. Valetudo maps generically via
"capabilities": start/stop, suction power, live map, rooms/segments, no-go zones,
virtual walls, zone cleaning, go-to-point, auto-empty dock, water grades, map
management, MQTT/Home Assistant integration. Robot-specific things (hot-water mop
washing, mop drying, self-refill, AdaptiLift threshold crossing, DuoDivide
brushes, Reactive-AI obstacle recognition) must each be reverse-engineered per
model and implemented as a capability — which requires root + protocol analysis
on the real device. For QX0VIM none of this exists. [11] (See e.g.
`backend/lib/robots/roborock/RoborockS8ValetudoRobot.js` in the repo — every such
class reads `/etc/rr-info` **on the robot**, i.e. root is mandatory.)

## 7. Risks (must read)

- **Brick risk:** a wrong flash/exploit on un-researched hardware can
  permanently ruin the robot.
- **Warranty void:** teardown/soldering breaks seals and warranty.
- **Cloud lockout / no way back:** wrong firmware operations can lock access.
- **No community basis:** without an existing exploit you'd have to find 0-days
  yourself — an unpredictable research effort.

## 8. Concrete next steps for Robin

1. **Read the real model code** (sticker underside): `QX0VIM` vs. `RRE0VCM` vs.
   something else. A photo is enough.
2. **Note the firmware version** (Roborock app → device info).
3. **Note the serial-number prefix** (first characters, full SN not needed).
4. Check whether **ADB** is reachable (only if technically confident) — usually
   locked.
5. **Decision:** since officially *not* supported and *no* public root path, the
   clean route today is: keep the robot stock and optionally integrate via
   **Matter / Home Assistant** (basic functions), or get a **supported** model
   (e.g. S8 / S8 Pro Ultra / Q7 Max) for real Valetudo. [1][2]
6. If you still want to research: file a request at `requests.valetudo.cloud` and
   await/initiate a **teardown** of the QX0VIM (SoC identification first). [1]

## 9. What was (deliberately) NOT changed in this fork

- **No** new `RoborockQrevoEdgeValetudoRobot.js` file, **no** capability/vendor
  definition, **no** map/MQTT change.
  Reason: it would fake **non-existent** support and cause malfunction/brick on
  real hardware. Only once root + protocol on the real QX0VIM are proven can a
  correct class be derived (analogous to `RoborockS8ValetudoRobot.js`).
- Upstream attribution/license (Apache-2.0) is kept unchanged.

## Sources

- [1] Valetudo – Supported Robots (exhaustive list): https://valetudo.cloud/pages/general/supported-robots/
- [2] Electronic Enzo – Valetudo Guide ("Roborock support tops out at Q7 Max"): https://electronicenzo.com/guides/valetudo-declouded-robot-vacuum/
- [3] robotinfo.dev – Roborock overview/rootability: https://robotinfo.dev/robotinfo_roborock.html
- [4] Roborock Qrevo Edge FCC manual (model QX0VIM): https://cdn.awsusor0.fds.api.mi-img.com/support/manuals/Roborock_Qrevo_Edge_FCC_user_manual.pdf
- [5] Privacy Smart Home – Valetudo 2026 Guide ("S8/Qrevo = Unsupported, Root path: None documented"): https://www.privacysmarthome.com/guides/valetudo-2026-robot-vacuum-guide-avoid-revision-traps/
- [6] dontvacuum.me – teardown index (no QX0VIM): https://dontvacuum.me/teardowns/
- [7] Roborock Qrevo Edge support manual (QX0VIM/EWFD30HRR): https://support.roborock.com/hc/en-us/article_attachments/46138238109337
- [8] Robot Vacuum Atlas – Qrevo Edge vs. Edge S5A (QX0VIM vs. RRE0VCM): https://robotvacuumscout.com/learn/roborock-qrevo-edge-vs-edge-s5a/
- [9] MatterDevices.io – Roborock Qrevo Edge (QX0VIM, Matter 1.4): https://matterdevices.io/wifi/roborock-qrevo-edge/
- [10] Valetudo – Roborock rooting/installation (OTA/vinda): https://valetudo.cloud/pages/installation/roborock/
- [11] Valetudo source, Roborock robot definitions: `backend/lib/robots/roborock/` (this repo)
