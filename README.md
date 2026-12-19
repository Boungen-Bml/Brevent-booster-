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


⚠️ IMPORTANT NOTES BEFORE YOU START

• Performance & Battery Warning: Performance and FPS commands push your CPU/GPU to the limit, which will increase device warmth and battery drain. Note that the "compile" command may take 10–30 seconds to finish—this is normal, so please wait until it completes. Running Step 3 (Reset Commands) after your session is optional, though recommended to restore normal battery life. (Your device's thermal protection remains active).

• Compatibility & Errors: Some commands require Android 11/12+ and may be restricted by certain phone brands. If you see an error or "unknown command," simply skip it and continue—it will not harm your device.

• System-Level Commands (No Game File Edits): These are standard Android system commands that only adjust device performance. They do not modify game files, OBB, or memory. (Note: While this method does not alter the game itself, anti-cheat policies vary by game—use at your own discretion).

• If a Game Asks to Disable Developer Options / Debugging: If your game blocks you and asks to turn off Developer Options or Debugging, simply turn them off to play (The game only asks this as a standard security measure to prevent external PC connections or tampering while playing—it does not mean you are getting banned).
(Note: Turning this off will stop Brevent from running in the background, though your applied tweaks will remain active). Whenever you want to reset after playing, just turn Developer Options back on and run Step 3 (Reset Commands) below. 😊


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
