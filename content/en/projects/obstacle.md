---
title: "Obstacle course (multimedia course, 2019)"
type: projects
url: /en/projects/obstacle/
---
A browser game written in 2019 for a university multimedia course. The
player collects the blue boxes and avoids the red ones across three levels.

## The brief

The course asked for a game with at least three levels, lives, scoring, a
bonus item, animations, a sound effect, background music and a leaderboard
with name entry. jQuery was allowed.

## What I built

- **Canvas game loop** in plain JavaScript, with jQuery for the page around it.
- **Player:** an orange ball with eyes.
- **Controls:** W/A/S/D or the arrow keys.
- **Levels:** three, with the current level shown on the canvas.
- **Score and leaderboard:** collected boxes and deaths are counted; the name
  and score are kept in the browser's `localStorage` and listed in a table.
- **Sound:** music by Rolemusic and CC0 effects from Freesound.

## Looking back

The score is boxes divided by deaths, so a run with no deaths divides by
zero.
