<div align="center">

# 🎮 RedMagic Trigger Unlocker

> [!WARNING]
> **🇹🇷 Important Note from the Author — Future Development & Economic Reality**
> 
> I started developing this project with a **$5** API budget, and when that fell short, I had to push it to **$10** just to finish and polish this release.
> 
> Unfortunately, I currently have **no active source of income**. Even for someone earning a regular wage in Turkey, current purchasing power and inflation make foreign-currency expenses extremely heavy: **$10 (~510–530 TRY)** equals nearly **1.9% of the entire monthly minimum wage (28,075 TRY)**—almost half a full day of minimum-wage labor just for a small API credit.
> 
> Because funding development out-of-pocket under these conditions is unsustainable, **I will be developing and releasing apps very rarely from now on unless DeepSeek becomes free again.** Thank you for your understanding and support—enjoy the module!


**Evidence-based trigger / sensitivity / lock remover LSPosed module for RedMagic 11 Pro**

[![Android](https://img.shields.io/badge/Android-16-3DDC84?style=for-the-badge&logo=android&logoColor=white)](#)
[![Device](https://img.shields.io/badge/Device-RedMagic%2011%20Pro%20(NX809J)-FF6C37?style=for-the-badge&logo=qualcomm&logoColor=white)](#)
[![Status](https://img.shields.io/badge/Status-Active%20%2F%20Working-brightgreen?style=for-the-badge)](#)
[![Stack](https://img.shields.io/badge/Stack-LSPosed%20%2B%20Xposed-blueviolet?style=for-the-badge)](#context)
[![Version](https://img.shields.io/badge/Version-1.1.0-8A2BE2?style=for-the-badge)](#)
[![Author](https://img.shields.io/badge/Author-Clenix%20%2F%20Kahraman-111827?style=for-the-badge)](https://github.com/KahramanEdit)

</div>

---

## 📌 Overview

**RedMagic Trigger Unlocker** is a toggle-based **LSPosed module** for **RedMagic 11 Pro (NX809J, Android 16)**.

It unlocks and/or widens selected, **code-verified** limits and locks in Nubia's game stack:

- Game-specific TGK (shoulder-key) mode locks — **new in v1.1**
- Rapid Fire (multi-click) speed — **new in v1.1**
- AI Trigger per-app unlock — **new in v1.1**
- ZTE feature-flag force-enable — **new in v1.1**
- Macro trigger interval — **new in v1.1**
- Gyro sensitivity multiplier (system server)
- Mouse sensitivity range (KeyMapCenter)
- App time / sleep-mode locks (GameSpace)
- Statusbar / navigation-bar game bans (GameSpace)

Every feature is toggled individually. A **Notlar (Notes)** screen documents every proof source, eliminated feature and user decision.

---

## 🔄 Version

**Version:** `1.1.0 — TGK / Rapid-Fire / AI Trigger Unlock`

### Release Notes

```text
+ H      Unlock all game-specific TGK modes (PUBG Macro + Rapid Fire already)
+ H-Hiz  2x Rapid Fire (multi-click) speed
+ H-AI   Force-enable AI Trigger for any app
+ H-Flag Force-enable ZTE feature flags (TouchGameKey / AI Trigger)
+ H-Makro 2x faster macro trigger interval
= Notes screen expanded with full reverse-engineering proof log
= Scope now includes cn.nubia.gameassist (required for AI/flag hooks)

-- Investigated & eliminated (proven absent):
   - Country / region based locks      -> NOT in code
   - Model / hardware based locks      -> NOT in code
   - Remote AI model dependency        -> NOT in code (local aiagent)
   - Touch sampling 960->1920          -> impossible (driver cap, live-test proven)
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
| **B** | Gyro sensitivity ×multiplier | `LcdTouchCtrl.setNodeStrVal` (gyro_x/gyro_y) | `LcdTouchCtrl.java:103-105`, `:536-539` |
| **C** | Mouse sensitivity max expand | `GeneralSettingsPanel.onFinishInflate` → `setMax` | `GeneralSettingsPanel.java:258-260` |
| **D** | Time/sleep lock removal | `AppTimeLockHelper.getLimitedLockedStatusAppList` → `false` | `AppTimeLockHelper.smali:59-65` |
| **E** | Statusbar/nav ban off | `Settings$Global.getInt` → `0` | `OwlSysHelper.smali:1067-1077` |
| **F** | Macro interval/accuracy expand | `EditPolicyView.initView` | `EditPolicyView.smali:712-726` |
| **H** | Unlock all TGK game locks | `TgkHelper.getTgkDisableOpt` → `0` + `disableTgkFunction` → `false` | `TgkHelper.smali:7297` (bitmask), `:2582` |
| **H-Hiz** | Rapid Fire ×2 | `InputManagerProxy.setTgkRapidFireCount(count×2)` | `TgkHelper.smali:12714` |
| **H-AI** | AI Trigger any app | `AITriggerTile.isAppEnable` → `true` | `AITriggerTile.smali:669` |
| **H-Flag** | ZTE feature force-on | `ZteFeatureWrapper.getBoolean` → `true` | `ZteFeatureWrapper.smali`, `FeatureMethod` → `com.zte.feature.Feature` |
| **H-Makro** | Macro trigger interval ×2 | `EditPolicyView.mPolicyInterval` → `1` | `plugin_trigger_editpolicy_view.xml` (`min=2 max=60`) |

### B. TGK disable bitmask (decoded)

`TgkHelper.getTgkDisableOpt(pkg)` returns a bitmask per game:

| Bit | Value | Disabled feature |
|---|---|---|
| `0x01` | 1 | Single tap |
| `0x04` | 4 | Up/down (dual) |
| `0x08` | 8 | Move vision |
| `0x10` | 16 | Link / **Macro** |
| `0x20` | 32 | Long press |
| `0x40` | 64 | **Multi-clicks (Rapid Fire)** |

| Game | Package | Mask |
|---|---|---|
| CrossFire | `com.tencent.tmgp.cf` | `0x40` (rapid fire off) |
| 王者荣耀/HOK | `com.tencent.tmgp.sgame`, `...sgameGlobal`, `...sgamece` | `0x14` (macro + long press off) |
| **PUBG (all)** | `pubgmhd`, `com.tencent.ig`, `iglite`, `krmobile`, `vng`, `rekoo`, `imobile`, `projectg` | **`0x50`** (macro + rapid fire off) |
| Delta Force | `com.tencent.tmgp.dfm`, `com.garena.game.df`, `com.proxima.dfm` | partial |

The `H` toggle forces `getTgkDisableOpt` → `0`, re-enabling all modes for every game.

### C. Eliminated / proven absent

| Item | Verdict |
|---|---|
| Touch sampling 960→1920 | ❌ impossible — `mTpRates` max `960→4`, live test `echo 5` rejected |
| TouchSen / TouchFollow expansion | ⚠️ map-based, range unproven |
| `MAX_RATE=5` as trigger speed | ❌ actually `VolumeView` (audio) |
| Country / region based locks | ❌ absent — no `isChina/region/mcc/mnc/simCountry` in code |
| Model / hardware based locks | ❌ absent — TGK masks are package-based, not model-based |
| Remote AI model dependency | ❌ absent — `aiagent` is fully local (`GameAgentService`) |
| `MIN_POINTER_SPEED=-7` | 🗑️ dropped (marginal) |
| FPS 60→120 (`game_default_frame_rate_override`) | 🗑️ user choice (manual); `ro.*` read-only |

---

## ✨ Key Features

| Feature | Description |
|---|---|
| **Toggle-based UI** | Every hook switchable individually |
| **Slider multipliers** | Gyro & mouse use stepped sliders (1.0× → 5.0×) |
| **Notlar (Notes) screen** | In-app selectable evidence log |
| **Zero native blobs** | Pure Java/Xposed, ~29 KB signed APK |
| **Scope pre-suggested** | `xposedscope` meta-data (user-editable) |

---

## 🚀 Installation

### 1. Install & enable

```bash
su -c "pm install -r /sdcard/Download/TriggerUnlocker.apk"
```

In **LSPosed Manager**:

1. Enable **Trigger Unlocker**.
2. Select **recommended scope** (or add manually):
   - **System Framework** (`android` / `system_server`)
   - **GameSpace** (`cn.nubia.gamelauncher`)
   - **KeyMapCenter** (`cn.nubia.keymapcenter`)
   - **GamePluginTrigger** (`com.zte.game.plugintrigger`)
   - **GameAssist** (`cn.nubia.gameassist`) ← required for H-AI / H-Flag
3. Set toggles in the app.
4. **Reboot** (required).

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
│   ├── MainActivity.java        # Toggle/slider UI + Notes
│   └── HookMain.java            # All Xposed hooks
├── assets/
│   ├── xposed_init
│   └── notes.txt
└── final_build.sh               # Termux ARM64 aapt2 + r8/D8 + apksigner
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

The developer accepts **NO responsibility** for bootloops, broken system apps, lost data, voided warranties, bans in anti-cheat games, or other consequences. Hooks D, F and the rapid-fire / macro unlocks are explicitly **experimental** because their full runtime consumer chain was not fully proven before wiring. Always keep a working module-disable method available.

> ⚠️ **Anti-cheat warning:** Forcing macro / rapid-fire / AI-trigger into games that disable them may trigger anti-cheat detection and result in account bans. Use responsibly.

---

> 🇹🇷✍️ **Note from the author:** *In my country, a $10 API subscription is not cheap given the purchasing power. I spent that $10 to build this app. Enjoy it.*

**Author:** Clenix / Kahraman ([KahramanEdit](https://github.com/KahramanEdit))
*Built on-device in Termux ARM64*

**Repository:** https://github.com/KahramanEdit/RedMagic-Trigger-Unlocker
MDEOF
echo "v1.1 README yazildi:"; ls -l /sdcard/Download/README_TriggerUnlocker_v1.1.md
```
