# .opencode/context/adb.md

# Android ADB Reference For OpenCode Agent

This document defines:
- allowed adb workflows
- common adb commands
- screenshot handling
- coordinate handling
- app control
- emulator interaction rules

The agent should use these commands carefully and verify state after every action.

---

# GENERAL RULES

Always:
- verify emulator is connected
- take screenshot before important actions
- verify screen changed after actions
- retry carefully if UI did not change

Never:
- spam taps rapidly
- execute destructive actions blindly
- assume app state without screenshot verification

---

# OPEN APP

## Clash of Clans

```bash
adb shell monkey -p com.supercell.clashofclans 1
```

## YouTube

```bash
adb shell monkey -p com.google.android.youtube 1
```

## Chrome

```bash
adb shell monkey -p com.android.chrome 1
```

---

# FORCE STOP APP

Use ONLY after user confirmation or recovery situations.

```bash
adb shell am force-stop com.supercell.clashofclans
```

---

# TAP SCREEN

```bash
adb shell input tap X Y
```

Example:

```bash
adb shell input tap 500 1200
```

Rules:
- verify UI changed afterward
- avoid repeated identical taps rapidly
- retry carefully if nothing changed

---

# SWIPE SCREEN

```bash
adb shell input swipe x1 y1 x2 y2
```

Example:

```bash
adb shell input swipe 500 1500 500 500
```

Useful for:
- scrolling
- moving map
- camera movement

---

# LONG PRESS

```bash
adb shell input swipe X Y X Y DURATION_MS
```

Example:

```bash
adb shell input swipe 500 500 500 500 1000
```

---

# HOME BUTTON

```bash
adb shell input keyevent 3
```

---

# BACK BUTTON

```bash
adb shell input keyevent 4
```

---

# RECENT APPS

```bash
adb shell input keyevent 187
```

---

# ENTER KEY

```bash
adb shell input keyevent 66
```

---

# TAKE SCREENSHOT

Preferred method:

```bash
adb exec-out screencap -p > screenshots/current.png
```

Session-based method:

```bash
adb exec-out screencap -p > history/<SESSION>/screenshots/001_initial.png
```

Rules:
- always take screenshots before important decisions
- save screenshots sequentially
- verify screenshot updated correctly

---

# SAVE SCREENSHOT INSIDE EMULATOR

```bash
adb shell screencap /sdcard/screen.png
```

---

# PULL FILE FROM EMULATOR

```bash
adb pull /sdcard/screen.png
```

---

# SCREEN RECORDING

```bash
adb shell screenrecord /sdcard/demo.mp4
```

Stop recording:

```text
CTRL + C
```

Pull recording:

```bash
adb pull /sdcard/demo.mp4
```

---

# GET CURRENT APP

```bash
adb shell dumpsys window | grep mCurrentFocus
```

Useful for:
- verifying app opened
- detecting app switches
- recovery logic

---

# GET SCREEN SIZE

```bash
adb shell wm size
```

Example:

```text
Physical size: 1080x2280
```

---

# GET SCREEN DENSITY

```bash
adb shell wm density
```

---

# LIST INSTALLED APPS

```bash
adb shell pm list packages
```

Search example:

```bash
adb shell pm list packages | grep clash
```

---

# DUMP UI XML

```bash
adb shell uiautomator dump
```

Pull XML:

```bash
adb pull /sdcard/window_dump.xml
```

Useful for:
- accessibility-based apps
- text/button detection
- debugging

Games may not expose useful UI XML.

---

# ENABLE POINTER LOCATION

Enable:

```bash
adb shell settings put system pointer_location 1
```

Disable:

```bash
adb shell settings put system pointer_location 0
```

Useful for:
- finding coordinates
- debugging gestures
- gesture training

---

# PUSH FILE TO EMULATOR

```bash
adb push localfile.txt /sdcard/
```

---

# PULL FILE FROM EMULATOR

```bash
adb pull /sdcard/file.txt
```

---

# TARGET SPECIFIC EMULATOR

```bash
adb -s emulator-5554 shell input tap 500 500
```

Useful when multiple emulators are connected.

---

# CONTINUOUS SCREENSHOT LOOP

```bash
while true; do
  adb exec-out screencap -p > screen.png
  sleep 1
done
```

Use carefully to avoid excessive screenshots.

---

# CLASH OF CLANS PACKAGE

```text
com.supercell.clashofclans
```

Launch:

```bash
adb shell monkey -p com.supercell.clashofclans 1
```

---

# SCREENSHOT ANALYSIS WORKFLOW

Standard execution flow:

```text
1. Take screenshot
2. Analyze screen
3. Decide action
4. Execute adb command
5. Take screenshot again
6. Verify UI changed
7. Continue or recover
```

Never execute long blind action chains without verification.

---

# RECOVERY STRATEGY

If:
- app freezes
- wrong screen opens
- popup blocks flow
- UI did not change

Then:
1. capture screenshot
2. analyze current state
3. retry carefully
4. use back/home if needed
5. continue workflow

Avoid infinite retry loops.

---

# SAFETY RULES

Never automatically:
- spend gems
- buy items
- upgrade buildings
- delete files
- run sudo commands
- force stop apps unnecessarily

Always ask user confirmation for:
- upgrades
- purchases
- destructive actions
- important gameplay decisions

---

# EXAMPLE GAME AGENT FLOW

User goal:

```text
Collect all resources
```

Execution:

```text
1. Open Clash of Clans
2. Wait for loading
3. Capture screenshot
4. Detect collectors
5. Tap collectors
6. Verify collectors emptied
7. Save screenshots/history
8. Report completion
```