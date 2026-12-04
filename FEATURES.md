# Planned features

Next features for Step Tracker, in the order we plan to build them. Each one ships as its own pull request. None of them changes the shape of the saved data: a walk stays `{id, ts, mins, steps, manual?}` in `S.logs`, so old data and backups keep loading as they are.

## 1. Quick repeat: "Same as last time"

Many people walk the same amount every day. Repeating it should take one tap.

- A **Same as last time** button on the main screen, under Log time and Log steps, labelled with the walk it repeats, e.g. "Again: 20 min" or "Again: 2,500 steps".
- It repeats the most recent walk: a timed walk by its minutes, worked out at the current pace; a hand-entered walk by its step count.
- It saves right away and shows the usual toast with **Undo**.
- It's hidden until there's at least one walk. Timed walks are skipped while no pace is set.

## 2. Edit a walk

Fix a mistake without deleting the walk and logging it again.

- Tap a walk in the list to open the log sheet with its values filled in. The title says "Edit walk" and the button says **Save changes**.
- You can change the amount, and for a timed walk switch between minutes and steps, as when logging.
- The walk keeps its `id` and its date and time (the date can be changed once feature 3 exists).
- If you change the minutes of a timed walk, its steps are worked out again at the **current** pace, because the pace used at the time isn't stored. If you don't change the minutes, the steps stay as they were.
- The toast says "Walk updated" with **Undo**, which brings back the old values.
- Deleting stays on the × button.

## 3. Log for a past day (done)

For a walk you forgot to log.

- Arrows ‹ › above the ring move the main screen one day back or forward, and **Back to today** jumps home. You can't go past today.
- Tapping a day in Last 7 days jumps to it too.
- The ring, stats, walk list and calories show the chosen day. Log time and Log steps add the walk to that day, at the current time of day, so it groups correctly by `dayKey()`.
- The log sheet title and the toast name the day ("1,000 steps logged for Thu 3 Dec") so it's clear the walk didn't land on today.
- Editing a walk (feature 2) can move it to another day the same way.

## 4. Longer history

Today and the last 7 days are all you can see now. This adds history further back.

- A **History** section below the week: a calendar month grid, each day shaded by its steps against the goal (empty, part way, goal met).
- Arrows move back and forth by month, from the month of the first walk up to the current one.
- Tap a day to see its walks (time, steps, minutes, calories when set up), with edit and delete as in today's list, plus that day's total.
- A line under the month: total steps, days at goal, and the daily average.
- Days are judged against the current goal, since past goals aren't stored.

## Ground rules

- Still one `index.html`: no new files, libraries or build step.
- Nothing about walks is sent anywhere. GoatCounter's counting doesn't change.
- Every change to `S.logs` gets `save()`, then `render()`, and an Undo toast where data changes.
- Check each feature on a phone-width screen as well as desktop.
