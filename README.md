# Brevent-booster-

★ ADB Fix: Enable These Settings First!

SAMSUNG (All Galaxy Series) Go to: Settings Security and Privacy

Turn OFF: Auto Blocker

XIAOMI / REDMI / POCO /BLACK SHARK Go to: Developer Options

Turn ON: USB Debugging (Security Settings)

OPPO / REALME / ONEPLUS Go to: Developer Options

Turn ON: Disable permission monitoring

VIVO/IQOO Go to: Developer Options

Turn ON: USB Debugging

(Security Settings) & Simulate Input

## 🛡️ Safety & Performance Notes


* **Performance & Battery Warning:** Commands like `set-fixed-performance-mode-enabled true`, `cmd game set --fps 120`, and background whitelisting (`appops` / `deviceidle`) push your CPU/GPU for maximum stability and keep the game active in the background. This will increase battery drain and device warmth. Always run **Step 3 (Reset Commands)** after your gaming session to restore normal battery life. *(Hardware thermal protection remains active to keep your device safe).*
* **Compatibility & Errors:** Some commands (like Fixed Performance Mode or 120 FPS Intervention) require **Android 11/12+** and may be restricted by certain brands (e.g., MIUI/HyperOS, OneUI). If a command shows an error or "unknown command", simply skip it and continue—it will not harm your device.
* **100% Native & Ban-Safe:** Uses official Android shell commands (`cmd`, `pm`, `dumpsys`, `appops`) without modifying game files, OBB, or memory (**Zero ban risk**).
* **Optional (If a Game Blocks Debugging):** Most games work fine without this step. However, if a strict game (like PUBG or CODM) asks you to disable debugging before launching, simply turn off **Wireless Debugging** after running the commands—your tweaks will stay active. Turn it back on later only when you want to run **Step 3 (Reset Commands)**.



> ⚠️ IMPORTANT: Replace PACKAGE_NAME with your actual game's package name before executing.

1. Trim system caches to free up storage and speed up loading:

```pm trim-caches 999G```

2. Disable adaptive power saver to prevent sudden speed drops:

```cmd power set-adaptive-power-saver-enabled false```

3. Enable fixed performance mode for stable CPU/GPU clocks:

```cmd power set-fixed-performance-mode-enabled true```

4. Keep the game in the "Active" standby bucket:

```cmd activity set-standby-bucket PACKAGE_NAME active```

5. Activate Performance Mode for the game:

```cmd game mode performance PACKAGE_NAME```

6. Force-compile the game package ahead-of-time to eliminate stutter:

```cmd package compile -m speed -f PACKAGE_NAME```


7.Prevents background freezing. 

```cmd appops set <package_name> RUN_ANY_IN_BACKGROUND allow```


8.Bypasses battery limits & stops forced closing.

```dumpsys deviceidle whitelist +<package_name>```

9.Unlock 120 FPS & Force Performance Mode (Android 12+):
```cmd game set --mode performance --fps 120 PACKAGE_NAME```



---
## 🔄 Step 3: Reset to Default Commands (Run After Playing)

### 📋 Option B: Individual Reset Commands
1. Disable fixed performance mode:

```cmd power set-fixed-performance-mode-enabled false```

2. Re-enable adaptive power saver:

```cmd power set-adaptive-power-saver-enabled true```

3. Reset game overlay and mode settings:

```cmd game reset PACKAGE_NAME```

4. Reset package compilation back to default:

```cmd package compile --reset PACKAGE_NAME```


5.Resets background restrictions to default.

```cmd appops set <package_name> RUN_ANY_IN_BACKGROUND default```


6.Re-enables battery optimization.

```dumpsys deviceidle whitelist -<package_name>```

---
## 🎮 Popular Game Package Names

Game Title	Package Name

Free Fire	```com.dts.freefireth```

Free Fire MAX	```com.dts.freefiremax```

BGMI (Battlegrounds Mobile India)	```com.pubg.imobile```

PUBG Mobile (Global)	```com.tencent.ig```

Call of Duty: Mobile (Global)	```com.activision.callofduty.shooter```

Call of Duty: Mobile (Garena)	```com.garena.game.codm```

Arena of Valor / RoV	```com.garena.game.kgth```

Mobile Legends: Bang Bang (MLBB)	```com.mobile.legends```

Genshin Impact	```com.miHoYo.GenshinImpact```

Roblox	```com.roblox.client```

---
