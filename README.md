# Demo build — sayso Wellness App – Your Personal Wellness & Self-Care Companion

Built bundle for the live demo. Source lives in the private client repo.

## What this is

A static production build of **sayso**, a calm, mobile-first wellness companion: a daily check-in
that takes a minute, a handful of habits and goals, guided practices, and a progress view — no
scores, no streaks pressure, nothing that turns how you feel into a number.

Live: <https://retsumdk.github.io/sayso-demo/>

The build is self-contained: `index.html`, one hashed JavaScript file and one stylesheet under
`assets/`, `.nojekyll` so Pages serves the hashed filenames untouched, and a `404.html` copy of the
shell so a deep link still opens the app.

## The demo store

Sample data only, held in this browser. There is no server and no account system: the demo signs
you in and everything you tick, write or complete is written to browser storage on this device.
Sign out and back in with `demo@sayso.app` / `demo-password`, or clear site data to start over.

## What you can do in it

| Screen | What it does |
|---|---|
| Home | the daily check-in, what is still open today, habits ticked or undone, a goal that moved a step, reminders |
| Discover | the guided practice library, each practice stating its length before you start |
| Track | habits and goals — add, tick, skip, look at the month |
| Progress | check-in history and how the week and month actually went |
| Profile | your details and preferences, including reminder settings and the notification opt-in |

A system notification is only requested from a click, once per reminder per day; the in-app list is
always there, and nothing is ever emailed or texted.

## Rebuilding it

The app's source is published as [Retsumdk/sayso](https://github.com/Retsumdk/sayso) — Hono + React +
TypeScript, with a SQLite store and a browser store for the local-first demo. Build it with the demo
store and the Pages base path, then copy its `dist/` over this repository's root.

## Layout

```
index.html            the app shell
assets/index-*.js     the built client (demo store, sample data)
assets/index-*.css    the stylesheet
404.html              the same shell, served for deep links
```

## Boundaries

sayso supports everyday wellbeing and is not medical care. It does not diagnose, score or treat
anything, and this build is sample data on your own device.

## License

[MIT](LICENSE) © Retsumdk
