# 12-Week Calisthenics Program

A static website containing a complete 12-week home calisthenics program built around a power cage. Five 30-minute sessions per week, progressing toward three skills: the bar muscle-up, the freestanding handstand, and the L-sit.

No build step, no dependencies, no JavaScript. Just HTML and one stylesheet.

## Contents

| File | Section |
|---|---|
| `index.html` | Starting assessment, honest timelines, equipment constraints, Week 1 baseline tests |
| `schedule.html` | Weekly schedule, volume breakdown, session time budget |
| `day-monday.html` … `day-friday.html` | The five daily workouts with sets, reps, rest, and timing |
| `exercises.html` | Exercise library — 30 movements with verified video, instructions, mistakes, variations, progression gates |
| `skills.html` | Muscle-up, handstand and L-sit roadmaps; when to add front lever / planche / pistol squat |
| `progression.html` | Progressive overload rules, plateau protocol, 12-week phase plan, adapting to your own numbers |
| `tracking.html` | Printable daily log and four-week reassessment sheet |
| `recovery.html` | Wrist/shoulder/elbow care, fatigue management, normal fatigue vs. warning signs |
| `style.css` | All styling. Light and dark mode, mobile-first, print styles for the tracking sheets |

## Video link verification

Every instructional video was checked against YouTube's oEmbed endpoint, which returns the live title and channel name and errors for removed or private videos. The channel shown beside each link is the real uploader.

Two caveats are stated inline in `exercises.html`:

- **E23** (freestanding handstand): the FitnessFAQs link's video page loads correctly, but the oEmbed endpoint returned an authorization error. A second, fully verified video is provided alongside it.
- **E3** and a handful of generic warm-up movements had no dedicated video meeting the verification bar. Those entries say so explicitly and point to a reliable alternative rather than linking something unverified.

Links were verified in December 2026. Videos can be removed at any time; the written instructions are complete enough to stand alone if one breaks.

## Publishing to GitHub Pages

1. Create a new repository on GitHub (public, no README — this folder already has one).
2. From this folder:

   ```bash
   git init
   git add .
   git commit -m "12-week calisthenics program site"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO.git
   git push -u origin main
   ```

3. In the repository on GitHub: **Settings → Pages → Source → Deploy from a branch**, select `main` and `/ (root)`, save.
4. The site appears at `https://YOUR-USERNAME.github.io/YOUR-REPO/` within a minute or two.

The `.nojekyll` file tells GitHub Pages to serve the files as-is rather than running them through Jekyll.

## Sharing it

Once published, the URL is all anyone needs. There are no accounts, no tracking, and no data collection — readers print the tracking sheet from `tracking.html` and log their own workouts on paper.

## Adapting it

The program was written for a specific starting point (3 strict pull-ups, 20 push-ups, 90-second plank, 150–185 lb bodyweight, no injuries, power cage with fixed pull-up bar). Anyone whose numbers differ should read **Adapting this to your own numbers** in `progression.html`, which covers the common cases.

## Disclaimer

Training guidance, not medical advice. It assumes no current injuries or physical limitations. The warning signs section in `recovery.html` explains which sensations mean "keep going" and which mean "stop."
