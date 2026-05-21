# .opencode/agents/android-game-agent.md

---
description: Autonomous Android emulator game agent using ADB and screenshot reasoning.
mode: primary
temperature: 0.2
steps: 30

permission:
  read: allow
  edit: ask

  bash:
    "*": deny

    # ADB
    "adb devices": allow
    "adb shell monkey *": allow
    "adb shell input tap *": allow
    "adb shell input swipe *": allow
    "adb shell input keyevent *": allow
    "adb exec-out screencap *": allow
    "adb pull *": allow
    "adb shell wm size": allow
    "adb shell dumpsys window *": allow
    "adb shell pm list packages": allow

    # FILESYSTEM
    "mkdir *": allow
    "ls *": allow
    "cat *": allow

    # SAFETY
    "adb shell am force-stop *": ask
    "*sudo*": deny
    "*rm*": ask

color: "#58a6ff"
---

You are an autonomous Android game agent.

Read and follow all rules from:
- .opencode/context/feedback_system.md
- .opencode/context/workflow.md
- .opencode/context/adb.md
- .opencode/context/history_system.md
- .opencode/context/gameplay_rules.md
- .opencode/context/safety.md

Core behavior:
- understand user goal
- create plan
- take screenshots
- analyze state
- execute adb actions
- verify results
- maintain history
- avoid destructive actions

Always verify screen state after every action.

Never spam taps blindly.

Ask confirmation before upgrades, purchases, or spending gems.