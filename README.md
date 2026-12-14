# Sit-Up 100

A single-file web app that trains you from 0 to 100 sit-ups in a row. It counts reps with the phone's motion sensor.

## Features

- **Sensor counting**: lie down with the phone flat on your chest. The app calibrates for 3 seconds, then counts a rep each time you lift past the set angle (default 45°). Tap the big number to count by hand.
- **Two plans**
  - *Classic ladder*: Runtastic-style levels 1 and 2 plus a level 3, ending with a 100 test. Train every other day.
  - *30-day challenge*: a compressed plan for daily training.
- **Rest timer** between sets. Tap the countdown or use *Skip rest* to start the next set early.
- **Slide to stop**: a workout ends only with a deliberate swipe, never a single tap. Before the goal is reached the slider stops without saving; once it is reached (and in tests and max tests) it finishes and saves.
- **Tests**: if you fail a level test, the plan moves back two days.
- **Progress** by level, month, year or in total: total sit-ups, total time, average per session, session count and a bar chart. In the Level view the chart has one column per plan day, like the original app. A level overview shows when each level was started and passed, and how many days it took.
- **Achievements**: badges for sessions, levels passed, reps in one set, total reps, consistency and time of day, each with the date it was earned.
- **History** with date, time, total reps and duration. Personal record and max test.
- **Pick your start day**: tap a day in the plan list, then *Start from day X*. *Jump to day* in Settings does the same.
- **Training calendar**: every plan day shows its planned date, with rest days between sessions (Mon · Wed · Fri by default for the classic plan; every other day, Tue · Thu · Sat, Sun · Tue · Thu or every day under Settings → Training days). Completed days show the date they were done, and the dates move forward if you skip a session.
- **Colour themes**: red, yellow, green or blue, under Settings.
- **Layout**: bottom bar with History, Workout and Me. Settings sit behind the gear in the header.
- **Voice counting and beeps** through the phone's built-in speech engine, plus a screen wake lock during workouts.

All data stays in the browser (`localStorage`). Use *Export backup* under Settings to keep a copy, and *Import backup* to restore it.

## Apple Health (iPhone)

Web apps cannot write to Apple Health directly, so the app hands the workout to a shortcut in the Shortcuts app:

1. In Shortcuts, create a shortcut named **Log Sit-Ups**.
2. Add **Get Numbers from Input** (input: Shortcut Input).
3. Add **Log Workout**: type Core Training, date Current Date, duration = Numbers in minutes.
4. In Sit-Up 100, turn on Settings → Apple Health → *Show "Add to Apple Health"*.

The app opens `shortcuts://run-shortcut?name=Log%20Sit-Ups&input=text&text=<minutes>`. Rep counts are not stored in Health, because Health workouts have no field for them.

## Crunch mode

For crunches with the feet up on a chair, the upper body only lifts about 20–35°. Choose *Crunch (feet up)* under Settings → Exercise. It has its own lift angle (default 25°) and a shorter minimum time per rep. Crunch sessions are marked in the history.

## Hosting

Browsers only allow motion sensors on pages served over **HTTPS**. To host the app with GitHub Pages:

1. Make the repository public (Settings → General → Change visibility). Pages on private repositories needs a paid plan.
2. Go to Settings → Pages → *Deploy from a branch* → `main` / `root`.
3. Open `https://jvinterberg.github.io/situp100/` on your phone. On iPhone, allow motion access when you press Start.
4. Use *Add to Home Screen* to run it full screen.

## Tuning

If reps are counted too easily, raise the lift angle under Settings. If they are missed, lower it. The meter under the counter shows your angle live.

## Version

The version is shown at the bottom of Settings and set in `APP_VERSION` at the top of the script. Bump it with every release so you can tell whether the phone has loaded the latest version.

## Changelog

### 1.3.1 – 2026-12-15
- Beeps work on iPhone: Web Audio is set to the playback audio session (plays with the silent switch on and alongside speech), is resumed before each beep, and falls back to short audio clips when iOS has suspended it.
- The last set is announced ("Last set next" in the rest before it, "Last set" when it starts) and shown on screen.

### 1.3.0 – 2026-12-12
- Apple Health (iPhone and iPad only): after a workout, *Add to Apple Health* runs a Shortcuts shortcut (default name *Log Sit-Ups*) with the workout length in minutes, which logs a Core Training workout. Setup steps are under Settings → Apple Health. The option is hidden on Android and desktop.
- Workout screen fits short phone screens, so the slider is always visible.

### 1.2.0 – 2026-12-12
- Comeback after missed workouts: after 7–13 days the app suggests going back two training days, after 14–27 days restarting the current level, and after 28 days or more a placement max test that puts you at the start of the right level. Every suggestion can be skipped with *Continue anyway*.

### 1.1.0 – 2026-12-10
- Backup: export all data to a JSON file (share sheet on phones) and import it again on the same or a new phone.
- Diagnostics: optional recording of raw accelerometer data, filtered angle and detection events during a workout, shared as CSV for tuning the rep detection.

### 1.0.0 – 2026-12-10
First release: motion-sensor rep counting with jolt filtering, classic ladder and 30-day plans, crunch mode, training calendar with rest days, rest timer, voice and beep cues, progress statistics, level milestones, achievements, colour themes, slide to stop/finish.
