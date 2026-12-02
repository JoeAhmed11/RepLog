# REPLOG 3.1 — trial build

A free, mobile-first workout tracker. No account, paid API, or subscription is required.

## Start the trial
1. Extract this ZIP into a new folder (do not overwrite the earlier trial).
2. Open the folder in VS Code.
3. Start it with Live Server by right-clicking `index.html` → **Open with Live Server**.
4. Open the shown local address in Chrome on your phone or computer.

## Main workflow
- Home shows the next workout in your rotating split.
- Start workout opens the planned exercises. Enter weight and reps for each set, then tap the circle to mark it complete.
- Progress saves locally in this browser as you type. An unfinished workout is restored when the page is reopened in the same browser.
- History shows completed workouts. Expand a session to inspect it; use **Edit entry** to correct its date, note, weight, reps, or completion status.
- More contains backup export/import, optional measurements, custom exercises, exercise ordering, cycle reset, and full data reset.

## Backup and privacy
Workout data stays in the browser's local storage on this device. It is not synced to a cloud account. Export a JSON backup regularly. Importing replaces the current app data. Clearing browser data can erase REPLOG data.

## Important limitations for this trial
- This is a local web app, not a hosted account-based service.
- The next-session suggestion is a simple history-based reminder, not a training prescription.
- The calendar marks completed workout dates; rest days are not separately logged as dated events.
- Legs can be recorded in the cycle, but no leg exercise list is prefilled because your leg routine has not been defined.
- The app records the values you enter; it does not assess technique or determine safe training loads.

## Final clean start
After we finish testing, use **More → Delete all app data** to erase trial entries from this browser. Do not delete the project folder. Then begin the real log with an empty training history.

## What changed in 2.2
Discard-workout button; Legs is a real logged workout (add leg exercises in More); sessions sort by date; rest timer follows the real clock and shows a small bar; "+ Set" per exercise; streak; dated rest days in the calendar; safety copy + "Undo last import/reset"; stricter backup check; DELETE typed to erase all; service worker always fetches fresh files first.
Not yet in 2.2: session-vs-previous comparison, per-exercise chart, separate Notes page, add/remove sets inside the history editor.

## 3.0
Welcome/profile screen (required), coach card (calories, protein, water, on-track check), weekly challenges + levels, readable HTML report, plain-language words, glossary, modern look and animations, rest timer now stops when a workout is finished/discarded or a set is unchecked.

## 3.1
Two delete buttons (workouts only / everything) with optional backup first; weigh-in challenge no longer auto-completes at setup; coach formulas rebuilt (activity from real workouts, % goals, regression trend, exact calorie adjustment, calculation shown in app); animations on/off switch (old reduced-motion rule removed); count-up numbers, ripples, level-up screen, more motion; training-tools panel hidden; challenge week starts Saturday.

## 4.0
Warm-up system, ghost comparison per set, workout summary, badges, estimated max, detailed water tracker, sleep/recovery, sounds & vibration, 6-month heatmap, weekly grade, monthly boss, share button, backup nudge.

## 4.1
Marking a set updates only that card (no whole-screen flash); one warm-up set (60% x 8); calmer water/sleep/warm-up redraws; finish note no longer cleared while you log sets.

## 4.2
Fixed broken layout of a finished exercise card (class name clash with the small green dot style).
