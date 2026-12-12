# BJJ Mind Map

A phone-first web app for organizing your Brazilian Jiu-Jitsu game. Add it to your iPhone home screen and it runs full-screen like a normal app, offline.

## Features

- **Library**: every move, grouped **by type** (positions, guards, grips, submissions, sweeps, passes, escapes, takedowns, transitions) or **by position** (each guard and position shows its grips, submissions, sweeps, passes and where it leads). Search covers names, notes, tags and clip titles. You can star favorites.
- **Grips & variations**: any move can be marked as a *variation of* a guard or position. For example, the Collar & Sleeve grip can sit under Closed Guard. Variations are listed on the parent's screen and first on its Library card, and on the map they're joined to the parent by a dashed tan line. This is separate from flows.
- **Paths (game plans)**: break your game into **parts** in order (e.g. *Takedown → Get on top → Finish*). Each part has alternative sequences **A, B, C…** that get you to the next part. You only need one of them in a given roll. For example, Part 1 option A is *Standing → Guard Pull → Closed Guard* and option B is *Standing → Double Leg → Side Control*. Name, reorder or delete parts and options, and give each option a name (e.g. *If they posture up*); use **Make this option A** to promote your favorite. Star a path as your **main plan** and it stays at the top. **Show on map** traces the plan in gold, with each box labeled by part and option (e.g. *2AB* means part 2, options A and B). Paths made before this update become Part 1, option A. Find them under **Library → Paths**.
- **Mind map**
  - **Web**: the whole game as a spider web. Tap a box and the moves that flow **in** light up blue, the moves that flow **out** light up orange, and everything else fades. Pinch to zoom, drag the background to pan, drag boxes to arrange them. Tap the selected box again to open its details.
  - **Flow**: a focused view with the chosen move in the middle, what flows into it above and what flows out of it below. Tap any box to follow the chain.
  - **Max**: follows every chain to the end. Everything that eventually leads into the move is shown above it and everything that can follow is shown below, as an indented tree. Each move appears once, so loops like armbar ⇄ triangle don't repeat.
- **Move details**: flows in and out (each connection has a **Why** note such as *they posture up*, shown on the map, and a **How** note for the details), notes, clips, and the course chapters that cover the move.
- **Clips**: paste a YouTube, BJJ Fanatics, Submeta or any other link, with an optional timestamp. YouTube clips play inside the app starting at the timestamp. BJJ Fanatics and Submeta don't allow embedding, so those open in their own site or app.
- **Journal**, in three sections:
  - **Lessons**: what you learned in class (date, school, coach, topic, notes), linked to the moves it covered.
  - **Rolling**: reflections after sparring, covering which school and who you rolled with, how it felt (1–5), what worked, where you struggled or got caught, and a focus for next time. Your latest focus stays pinned at the top.
  - **Goals**: what you're working on, like "work on guard retention". Sort goals into **★ Primary** and **Secondary** with the ⋯ button on a goal card or the switch at the top of a goal. Each goal has focus notes (tap them on the card to expand), a checklist of milestones with a progress bar, linked moves and an optional target date. Tag lessons and rolls with the goals they worked on (the 🎯 Working on chips). Each goal keeps a **training log**: roll reflections show their *focus for next time* as the main text, with the session title underneath. Put the log in priority order with ⋯ (move to top/up/down/bottom), or move old sessions into the collapsed **Other** section to keep it tidy. Tick a goal off when you've got it and it moves to the Achieved list.
  - Every move's detail screen lists the journal entries that mention it.
- **Courses**: track instructionals, split them into chapters with timestamps, tick chapters off and link each one to the moves it teaches.
- **Backup to iCloud**: one tap saves a backup file to iCloud Drive through the share sheet (always the same file name, so each backup replaces the last), and the app reminds you when you have changes that are not backed up yet (daily, every 3 days, weekly, or never).

## Put it on your iPhone

The app is a set of static files, so any static host works. GitHub Pages is free:

1. In this repo on GitHub, open **Settings → Pages**.
2. Under **Build and deployment**, pick **Deploy from a branch**, choose the branch with this code and the `/ (root)` folder, then **Save**.
3. After a minute your app is at `https://<your-username>.github.io/BJJ-Mind-Map/`.
4. Open that link in **Safari** on your iPhone, tap **Share**, then **Add to Home Screen**.

> Your data lives only on the device, in the app's local storage. The home-screen app and Safari keep **separate** storage, so start using the app from the home-screen icon. Export a backup now and then (to iCloud Drive, for example).

## Run locally

```sh
python3 -m http.server 8000
# open http://localhost:8000
```

There's no build step and no dependencies: it's plain HTML, CSS and JavaScript modules.

## Files

| Path | What it is |
| --- | --- |
| `index.html` | App shell |
| `css/styles.css` | Styles (dark and light mode) |
| `js/app.js` | UI: tabs, library, detail sheets, courses, settings |
| `js/graph.js` | Spider-web and flow renderer: force layout, pan, zoom, drag |
| `js/store.js` | Data model and local-storage persistence |
| `js/clips.js` | Link source detection, YouTube and timestamp parsing |
| `js/seed.js` | Starter game loaded on first launch |
| `sw.js`, `manifest.webmanifest`, `icons/` | Offline support and home-screen install |
