# Notes for Spring Lab

## Goal and audience

Teach first-year physics students how a mass on a spring behaves, by letting them change the parameters and see the result at once, then check their understanding with tasks and quizzes. The page is not only an animation: every part of the simulation is tied to a formula and a question.

Learning goals. After the three lessons a student can:

1. Use F = −k·x to find the spring force and explain the minus sign.
2. Predict how the period changes with m and k, and explain why the amplitude does not matter.
3. Explain damping (energy loss, three regimes) and read it from the graphs.

## Sources

- OpenStax, *University Physics Volume 1*, Chapter 15 Oscillations: 15.1 Simple Harmonic Motion, 15.2 Energy in Simple Harmonic Motion, 15.5 Damped Oscillations. Free at openstax.org.
- R. Hooke, *De Potentia Restitutiva* (1678): the original statement of Hooke's law.
- Semi-implicit (symplectic) Euler method: standard numerical methods material.

## Assumptions of the model

- Ideal spring without mass, obeying F = −k·x (small stretch, elastic range, never slack).
- One-dimensional motion.
- Viscous damping, F = −b·v.
- Gravity is not in the equation. It only moves the equilibrium point by m·g/k, and x is measured from there. The axis is positive downward.
- SI units everywhere. Slider ranges: m 0.2 to 5 kg, k 5 to 100 N/m, b 0 to 3 kg/s.
- Time step 1 ms, semi-implicit Euler.

## How AI was used

The code, the lesson text and the quiz were written together with an AI assistant (Claude) over several rounds. The AI wrote the first versions and I tested, reviewed and asked for changes. Main rounds:

1. First version: drag and release, sliders, two graphs.
2. Second round: colours, 3D-looking spring, wave trail, English text.
3. Third round: trail behind the mass, sound.
4. Fourth round, after a review against the brief: three connected lessons, tasks, quizzes with explanations, worked examples, derivations, assumptions, sources, README and these notes. Fixes: sound off by default, duplicate function removed, page scrolling no longer blocked, axes with units and a note about the downward direction.

Checking the AI's work:

- Every formula was checked against the sources above and by hand (examples below).
- The numbers in the lessons were recalculated (1.26 s, 3.14 s, 8.94 kg/s, 37 %, 1.405 s).
- The simulation was compared with the formulas (test table below).

**My own decisions**

- **Why I chose the spring.** At first I looked at planetary orbits and fractals, but they felt too hard to explain to someone else. The spring is on the teacher's list and I already know the idea from physics class: pull the mass, let go, it bounces. I wanted a topic I can really explain in front of the class, not only show.
- **What I asked the AI to change, and what I rejected.** I asked for English text, a trail behind the mass, a sound when I release it, and later for lessons, tasks and quizzes, because the teacher wants the site to teach and not only move. I did not like the first neon design because it looked too much like something an AI makes, so I asked for a calmer style and we ended up with the blueprint look and one accent colour. I also asked for the sound to be off by default and for the page to scroll normally.
- **What I tested myself.** I opened the page in my computer browser and dragged the mass, moved the three sliders, used Ctrl + scroll and the Zoom buttons, and went through the lessons. I answered some quiz questions wrong on purpose to see the explanations. I also checked one period by hand: for m = 1 kg and k = 20 N/m, T = 2π·√(1/20) = 1.405 s, and the page shows the same value.

## Tests

The measurements were done in a headless browser by running the simulation code for 40 simulated seconds per case (after the release at x = 1 m). "Measured" is the period the page itself measures between two upward crossings of equilibrium.

| m (kg) | k (N/m) | b (kg/s) | Formula period (s) | Measured period (s) | Max energy deviation (b = 0) |
|---|---|---|---|---|---|
| 1 | 20 | 0 | 1.4050 | 1.4050 | 0.22 % |
| 2 | 50 | 0 | 1.2566 | 1.2566 | 0.25 % |
| 4 | 16 | 0 | 3.1416 | 3.1416 | 0.10 % |
| 5 | 5 | 0 | 6.2832 | 6.2832 | 0.05 % |
| 0.2 | 100 | 0 | 0.2810 | 0.2810 | 1.13 % |
| 1 | 20 | 0.2 | 1.4053 | 1.4052 | not applicable (energy is lost) |
| 5 | 5 | 0.2 | 6.2844 | 6.2844 | not applicable (energy is lost) |

Other checks:

| Test | Expected | Result |
|---|---|---|
| Amplitude after about 10 s, m = 1, k = 20, b = 0.2 | e^(−b·t/2m) = 0.3740 at t = 9.84 s | 0.3739 |
| Overdamped, m = 0.2, k = 5, b = 3 (critical value 2.00) | no oscillation, returns to 0 | 0 crossings of equilibrium, x = 0.00001 m after 6 s |
| Page shows "no oscillation" when k/m − (b/2m)² ≤ 0 | yes | yes |
| Quiz flow: wrong answer shows reason and correct answer, retry works | yes | yes |
| Next lesson stays locked until all 3 questions are answered | yes | yes |
| Task 1 does not complete on page load, only when dragging | yes | yes |
| Mouse wheel without Ctrl scrolls the page, with Ctrl zooms | yes | yes |
| Touch near the mass grabs it, touch elsewhere scrolls | yes | yes in a simulated touch event |
| No console errors, no horizontal scrolling at 375 px width | yes | yes |

Energy deviation grows a little for small mass and large k because the oscillation is fast (0.28 s) compared with the 1 ms step. It stays near 1 %, which is not visible in the bars.

## Edge cases

- Large damping: the period row shows "no oscillation" and the mass returns without crossing equilibrium.
- Changing a slider while the mass moves: the energy reference is raised, so the bars never show negative values.
- Very small and very large masses and spring constants (slider limits) work in the tests above.
- Reduced motion: if the system asks for it, sparks and flicker are turned off.
- Without internet: system fonts are used, everything else works.

## Known limits

- Real touch behaviour (scrolling and pinching) was tested with simulated events only, not on a physical phone. Please test on a phone.
- Sound was not listened to during development. It is off by default.
- The model is linear. Large stretches of a real spring are not modelled.

## Improvements made after review

| Problem found | Fix |
|---|---|
| No quiz or task | Three tasks and nine questions with explanations for every option |
| No lesson order | Three lessons that unlock one after another, plus a summary |
| Very short explanations | Longer text, worked examples, derivations, assumptions, sources |
| Tests not written down | Test table in this file |
| Sound on by default | Off by default |
| Duplicate function in the code | Removed |
| Page could not be scrolled over the simulation | Wheel zooms only with Ctrl, touch grabs only near the mass |
| Axis unclear and without units | Labels with units and a note that x is positive downward |

## Suggested commit history

Use several small commits so that the history shows real work, for example: "Add drag and release spring", "Add sliders and graphs", "Style the page", "Add trail and sound", "Add three lessons and quizzes", "Fix scrolling and defaults", "Add README and notes".
