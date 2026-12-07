# Spring Lab

An interactive lesson on the mass-spring oscillator. It teaches three ideas in order: Hooke's law, the period of oscillation, and damping with energy loss. Each lesson has an explanation, a worked example, a hands-on task and a three-question quiz with an explanation for every answer.

**Live site:** [https://xlucastr.github.io/spring/](https://xlucastr.github.io/spring/)

## What you can do

- Drag the glowing mass and release it, or press **Pull and release**.
- Change the mass (m), spring constant (k) and damping (b) with sliders.
- Watch the position-time graph, the phase portrait, the energy bars and the live period (formula and measured).
- Use **Pause**, **Slow motion**, **Arrows** (force and velocity), **Wave trail**, **Zoom** and optional **Sound** (off by default).
- Zoom with Ctrl + scroll, the Zoom buttons, or a pinch on a touch screen. The page scrolls normally.

## The course

| Lesson | Topic | Task in the simulation |
|---|---|---|
| 1 | Hooke's law, F = −k·x | Drag the mass until the force is at least 15 N |
| 2 | Period, T = 2π·√(m/k) | Choose m and k for a period of 2.0 s |
| 3 | Damping and energy loss | Make the system overdamped |

A lesson unlocks when the three questions of the previous lesson are answered. A wrong answer shows why it is wrong and why the right answer is right, and the question can be tried again. A summary page shows the score and a recap.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole site: page, styles and code in one file |
| `README.md` | This file |
| `NOTES.md` | Goals, sources, assumptions, AI use, tests and improvements |

## Run it locally

Open `index.html` in a browser. No build step and no server are needed. The page loads three fonts from Google Fonts; without internet it falls back to system fonts and still works.

## Publish with GitHub Pages

Settings → Pages → Deploy from a branch → `main` and `/ (root)` → Save.

## Model in one paragraph

The mass moves in one dimension with a(t) = (−k·x − b·v) / m. Each frame is split into steps of 1 ms: first the velocity is updated, then the position (semi-implicit Euler). x is measured from the equilibrium position and is positive downward, so gravity does not appear in the equation. See `NOTES.md` for the assumptions and the measured accuracy.
