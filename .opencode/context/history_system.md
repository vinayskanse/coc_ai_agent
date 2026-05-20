# .opencode/context/history_system.md

# Android Game Agent History System

This document defines:
- session history structure
- screenshot organization
- logging rules
- action history format
- naming conventions
- execution tracking behavior

The history system exists to:
- track autonomous behavior
- debug failures
- review gameplay actions
- understand agent decisions
- preserve execution evidence

The agent MUST maintain history for every autonomous task.

---

# SESSION FOLDER STRUCTURE

Every task/session MUST create a unique session folder.

Format:

```text
history/YYYY-MM-DD_HH-MM-SS/
```

Example:

```text
history/2026-05-19_22-41-12/
```

Inside every session folder:

```text
ACTION_HISTORY.md
screenshots/
```

Example:

```text
history/
  2026-05-19_22-41-12/
    ACTION_HISTORY.md
    screenshots/
      001_initial_state.png
      002_game_loaded.png
      003_collectors_detected.png
      004_after_collection.png
```

---

# SESSION INITIALIZATION

At the beginning of every task:

```bash
mkdir -p history/$(date +"%Y-%m-%d_%H-%M-%S")/screenshots
```

The agent MUST:
- remember current session folder
- reuse same folder throughout task
- never overwrite previous sessions

---

# SCREENSHOT STORAGE RULES

Every important screenshot MUST be stored.

Naming format:

```text
001_description.png
002_description.png
003_description.png
```

Examples:

```text
001_initial_state.png
002_game_opened.png
003_popup_detected.png
004_after_resource_collection.png
```

Preferred screenshot command:

```bash
adb exec-out screencap -p > history/<SESSION>/screenshots/001_initial_state.png
```

---

# WHEN TO SAVE SCREENSHOTS

Always save screenshots:
- before important actions
- after important actions
- after failures
- before confirmations
- after recovery attempts
- at task completion

Do NOT save excessive redundant screenshots.

---

# ACTION_HISTORY.md

Every session MUST maintain:

```text
history/<SESSION>/ACTION_HISTORY.md
```

This file should contain:
- user goal
- execution plan
- important actions
- retries/failures
- confirmations
- final result

Keep entries:
- concise
- chronological
- human-readable

Avoid unnecessary verbosity.

---

# ACTION HISTORY FORMAT

Example:

```md
# Session History

## User Goal
Collect all Clash of Clans resources

## Plan
1. Open game
2. Detect collectors
3. Collect resources
4. Verify completion

## Actions

[22:41:12]
Opened Clash of Clans

[22:41:20]
Game loaded successfully

[22:41:29]
Detected 6 collectors

[22:41:33]
Tapped gold collector at (421,851)

[22:41:36]
Tapped elixir collector at (633,901)

[22:41:48]
Verified all visible collectors emptied

## Result
Resource collection completed successfully
```

---

# LOGGING RULES

Always log:
- app launches
- important taps
- swipes
- popups
- retries
- failures
- confirmations
- completion state

Do NOT log:
- internal chain-of-thought
- excessive reasoning
- repetitive retries
- every tiny observation

Logs should remain compact.

---

# FAILURE LOGGING

If an action fails:

```md
[22:44:11]
Tap at (511,912) produced no UI change

[22:44:15]
Retried with adjusted coordinate (530,918)
```

If repeated failures occur:
- summarize issue
- stop infinite retries
- ask user if needed

---

# CONFIRMATION LOGGING

Example:

```md
[22:48:10]
Detected Town Hall upgrade available

[22:48:15]
Requested user confirmation before proceeding
```

---

# RECOVERY LOGGING

Example:

```md
[22:50:41]
Unexpected popup detected

[22:50:45]
Dismissed popup using close button
```

---

# COMPLETION SUMMARY

At end of every task append summary:

```md
## Summary

Task completed successfully

Total screenshots: 14
Important actions: 9
Retries: 2
Errors: 0
```

---

# HISTORY QUALITY RULES

History should be:
- chronological
- readable
- minimal
- useful for debugging

Avoid:
- noisy logs
- giant paragraphs
- repeated entries

---

# AGENT EXECUTION REQUIREMENTS

The agent MUST:
- continuously maintain ACTION_HISTORY.md
- save screenshots consistently
- preserve chronological order
- organize files cleanly
- avoid overwriting history
- maintain minimal but useful logs

The history system is mandatory for every autonomous task.

---

# IDEAL HISTORY MINDSET

The history system should feel like:

```text
clean execution journal
```

NOT:

```text
verbose debugging spam
```