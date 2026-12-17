# COS 452 Capstone: First-Person Maze

**Live demo:** https://pllomba90.github.io/cos452-plombardo/capstone/

## Proposal

For my capstone I am building a simple first-person maze in WebGL2, building on the cube code
from earlier in the semester. The player walks through the maze using the arrow keys or W/A/S/D,
and the only light comes from a headlamp-style light that moves with the camera, so nearby walls
are lit and distant ones fade into darkness. Reaching the finish shows a message that the player
has escaped. The project uses model, view and projection transformations, a first-person camera
built with lookAt, per-fragment Phong lighting with distance falloff, and grid-based collision
detection.

## Controls

| Input | Action |
|---|---|
| W / Up arrow | Move forward |
| S / Down arrow | Move backward |
| A / Left arrow | Turn left |
| D / Right arrow | Turn right |

## What I Would Improve With More Time

- Randomly generated walls so every run is different
- Pressing "R" to restart if you get lost
- An optional hint for when you are truly lost