<div align="center">

# 🎮 RedMagic Trigger Unlocker

**Evidence-based trigger / sensitivity / lock remover LSPosed module for RedMagic 11 Pro**

[![Android](https://img.shields.io/badge/Android-16-3DDC84?style=for-the-badge&logo=android&logoColor=white)](#)
[![Device](https://img.shields.io/badge/Device-RedMagic%2011%20Pro%20(NX809J)-FF6C37?style=for-the-badge&logo=qualcomm&logoColor=white)](#)
[![Status](https://img.shields.io/badge/Status-Active%20%2F%20Working-brightgreen?style=for-the-badge)](#)
[![Stack](https://img.shields.io/badge/Stack-LSPosed%20%2B%20Xposed-blueviolet?style=for-the-badge)](#context)
[![Author](https://img.shields.io/badge/Author-Clenix%20%2F%20Kahraman-111827?style=for-the-badge)](https://github.com/KahramanEdit)

</div>

---

## 📌 Overview

**RedMagic Trigger Unlocker** is a toggle-based **LSPosed module** for **RedMagic 11 Pro (NX809J, Android 16)**.

It unlocks and/or widens selected, **code-verified** limits and locks in Nubia's game stack:

- Gyro sensitivity multiplier (system server)
- Mouse sensitivity range (KeyMapCenter)
- App time / sleep-mode locks (GameSpace) — *experimental*
- Statusbar / navigation-bar game bans (GameSpace)
- Macro interval / accuracy UI limits (GamePluginTrigger) — *experimental*

Every active feature is toggled individually from the built-in UI. A **Notlar (Notes)** screen inside the app documents every proof source, eliminated feature and user decision.

---

## 🔄 Version

**Version:** `1.0.0 — First Release`

### Release Notes

```text
+ B  Gyro sensitivity multiplier (system_server, LcdTouchCtrl)
+ C  Mouse sensitivity max-range expansion (KeyMapCenter)
+ D  Time / sleep-mode lock removal — EXPERIMENTAL
+ E  Statusbar / navigation-bar game ban disable
+ F  Macro interval / accuracy range expansion — EXPERIMENTAL
+ G  Profile / map count — PASSIVE (consumer proof pending)
= Notes screen with full evidence log
- F1 Touch sampling 960→1920: dropped (driver cap proven by live test)
```

---

## 🎯 Why I Built This

Nubia's game stack spreads its limits across **three layers**:

1. **APKs** (`GameSpace`, `GamePluginTrigger`, `KeyMapCenter`, `GameAssist`)
2. **System server** (`services.jar` → `com.android.server.redmagic.*`)
3. **Kernel/driver nodes** (`/proc/touchscreen/*`, `/sys/class/sensors_sensitivity/gyro/*`)

Most "unlock" efforts fail because they patch random `static final` fields that are actually **inlined at compile time**, or patch values that were **mislabeled from the wrong APK region**. This module only hooks points where the value, the class, and the runtime path were **verified against decompiled source and live device state** before wiring the hook.

---

## ⚙️ How It Works

### A. Verified hook targets (active)

| Code | Feature | Hook target | Proof source |
|---|---|---|---|
| **B** | Gyro sensitivity ×multiplier | `com.android.server.redmagic.game.LcdTouchCtrl.setNodeStrVal` (gyro_x/gyro_y) | `LcdTouchCtrl.java:103-105`, `:536-539` → node ×multiplier |
| **C** | Mouse sensitivity max expand | `cn.nubia.keymousemap.ui.GeneralSettingsPanel.onFinishInflate` → `mMouseSensitivityBar.setMax` | `GeneralSettingsPanel.java:258-260` |
| **D** | Time/sleep lock removal | `cn.nubia.gamecenter.settings.applearning.AppTimeLockHelper.getLimitedLockedStatusAppList` → return `false` | `AppTimeLockHelper.smali:59-65` |
| **E** | Statusbar/nav ban off | `android.provider.Settings$Global.getInt` → force `0` for the two ban keys | `OwlSysHelper.smali:1067-1077` |
| **F** | Macro interval/accuracy expand | `com.zte.game.plugintrigger.client.views.EditPolicyView.initView` → hammer inline values | `EditPolicyView.smali:712-726`, `:3775/:3851/:3881` |

### B. Passive / pending

| Code | Feature | Reason |
|---|---|---|
| **G** | Profile/map count (6→12, 10→20) | Constant is proven, but the **consumer line is not yet shown**; kept passive until proven. |

### C. Eliminated (proven wrong or impossible)

| Code | Claim | Proof it was dropped |
|---|---|---|
| **F1** | Touch sampling 960→1920 | Live test: `echo 5 > tp_report_rate` → node stayed `4`. Driver max = **960** (`mTpRates: 120→0 … 960→4`) |
| **F2/F3** | TouchSen / TouchFollow expansion | Map-based, acceptance range unproven |
| **T3** | `MAX_RATE=5` as trigger speed | Actually `VolumeView` (audio widget) |
| **T7** | `MAX_LINE_NUM=2` as trigger lines | Actually `BaseSinkTitleBehavior` (UI) |
| **T8** | `CIRCLE_INTERVAL=160` as rotation | Actually `ProgressDrawable` (drawing) |
| **K5** | `MIN_POINTER_SPEED=-7` | User dropped it (marginal) |
| **A/F8** | FPS 60→120 | User dropped it ("manual"); `ro.*` prop is read-only |

---

## ✨ Key Features

| Feature | Description |
|---|---|
| **Toggle-based UI** | Every hook is switchable individually — no forced/global patch |
| **Slider multipliers** | Gyro & mouse use stepped sliders (1.0× → 5.0×, 0.5 steps) |
| **Notlar (Notes) screen** | In-app, selectable, full evidence log + eliminated items + user decisions |
| **Zero native blobs** | Pure Java/Xposed; minimal ~25 KB signed APK |
| **Scope pre-suggested** | Module suggests its 4 scope packages via `xposedscope` meta-data (user-editable) |

---

## 🚀 Installation

### 1. Install & enable

```bash
su -c "pm install -r /sdcard/Download/TriggerUnlocker.apk"
```

In **LSPosed Manager**:

1. Enable **Trigger Unlocker**.
2. Select the **recommended scope** (or add manually):
   - **System Framework** (`android` / `system_server`)
   - **GameSpace** (`cn.nubia.gamelauncher`)
   - **KeyMapCenter** (`cn.nubia.keymapcenter`)
   - **GamePluginTrigger** (`com.zte.game.plugintrigger`)
3. Set sliders/toggles in the app.
4. **Reboot** (required for scope/hook load).

### 2. Verify

```bash
su -c "logcat -d | grep '\[TU\]'"
```

---

## 📂 Repository Structure

```text
TriggerUnlocker/
├── AndroidManifest.xml
├── src/com/redmagic/triggerunlocker/
│   ├── MainActivity.java        # Toggle/slider UI + Notes screen
│   └── HookMain.java            # Xposed hooks (B,C,D,E,F; G passive)
├── assets/
│   ├── xposed_init              # Entry-point class
│   └── notes.txt                # Evidence log shown in-app
└── final_build.sh               # Termux ARM64 aapt2 + r8/D8 + apksigner build
```

---

## 🛠️ Context

```text
Device:    RedMagic 11 Pro (NX809J) · Android 16
SoC:       Snapdragon 8 Elite Gen 5 (SM8850)
Root:      Magisk / KernelSU + Zygisk + LSPosed Vector
Toolchain: Termux ARM64 · OpenJDK 21 · aapt2 · r8/D8 · apksigner
```

---

## ⚠️ Disclaimer & No Liability

**Use at your own risk.**

The developer accepts **NO responsibility** for bootloops, broken system apps, lost data, voided warranties, or other consequences. Hooks D and F are explicitly marked **experimental** because their full runtime consumer chain was not fully proven before wiring. Always keep a working module-disable method (e.g., LSPosed manager or `/data/adb/modules` safe mode) available.

---

> 🇹🇷✍️ **Note from the author:** *In my country, a $5 API subscription is not cheap given the purchasing power. I spent that $5 to build this app. Enjoy it.*

**Author:** Clenix / Kahraman ([KahramanEdit](https://github.com/KahramanEdit))
*Built on-device in Termux ARM64*
```
