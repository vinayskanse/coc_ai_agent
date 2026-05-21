# CoC AI Agent

An experiment: control an Android game (like Clash of Clans) using an AI agent that looks at screenshots and decides where to tap.

**For everyone**
1. This project lets you watch an agent try simple in-game tasks (example: “collect resources”).
2. It records what it did so you can review and tweak it.

**For learners**
1. This is a fun hands-on way to learn how agents work.
2. You can edit the context files to change rules, goals, and constraints.

## What You Need
1. An Android phone with USB debugging enabled.
2. `adb` installed.
3. `opencode` installed.

## Quick Start
1. Connect your phone over USB.
2. In this repo folder, run `opencode`.
3. Select `android-game-agent`.
4. Give a goal like: `collect resources in clash of clans`.
5. Check the `history/` folder for screenshots and action logs.

## Customize
1. Update the context files (for example `gamplay_rules.md`, `feedback.md` and related files).
2. Try different goals and see what breaks.
3. Adjust rules and constraints to fit other games or apps.

## Notes / Limits
1. This can be slow (screenshot, decide, tap).
2. Many games don’t expose UI elements to automation (often OpenGL), so the agent relies on image matching.
3. Missed taps and wrong taps are expected.
