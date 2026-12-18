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

### ⚡ Option A: All-in-One Single Line Command (Copy Once & Run)
> ⚠️ HOW TO USE: Copy the entire command below, replace every PACKAGE_NAME with your game's actual package name, and run it all at once.

```pm trim-caches 999G && cmd power set-adaptive-power-saver-enabled false && cmd power set-fixed-performance-mode-enabled true && cmd activity set-standby-bucket PACKAGE_NAME active && cmd device_config put game_overlay PACKAGE_NAME mode=2,downscaleFactor=0.9,fps=:mode=3,fps=30 && cmd game mode performance PACKAGE_NAME && cmd package compile -m speed -f PACKAGE_NAME && cmd appops set <package_name> RUN_ANY_IN_BACKGROUND allow dumpsys deviceidle whitelist +<package_name>```


### 📋 Option B: Individual Commands (Run Step-by-Step)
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



---
## 🔄 Step 3: Reset to Default Commands (Run After Playing)
### ⚡ Option A: All-in-One Reset Command (Copy Once & Run)
```cmd power set-fixed-performance-mode-enabled false && cmd power set-adaptive-power-saver-enabled true && cmd game reset PACKAGE_NAME && cmd package compile --reset PACKAGE_NAME```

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
## 🛡️ Safety & Performance Notes
* Performance Mode Warning: set-fixed-performance-mode-enabled true locks CPU/GPU clocks at a higher level for maximum stability, which will increase battery drain and device warmth. Always run Step 3 (Reset Commands) after your gaming session to restore normal battery life. (Hardware thermal protection remains active to keep your device safe).
  Native & Safe: Uses official Android shell commands (cmd & pm) without modifying game files, OBB, or memory (Zero ban risk).
