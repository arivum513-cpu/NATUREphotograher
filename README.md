# Nature Photographer - Wildwood Field Notes

## Project description

Nature Photographer is a single-player 2D HTML5 Canvas stealth and photography game. Explore a living forest, reach marked observation blinds, respect wildlife safety distances, and capture field photographs without disturbing the animals.

## Objective

Complete every observation point in both levels. Move carefully, keep wildlife calm, reach each blind physically, hold still until the camera focuses, and press Space for a close-range photograph. Disturbances make animals flee and do not award photo points.

## Controls

| Input | Action |
| --- | --- |
| W, A, S, D | Move up, left, down, and right |
| Arrow keys | Move in all four directions |
| Hold Shift | Crouch-walk more quietly and slowly |
| Space | Photograph the nearby assignment animal after focus locks |
| M | Open or close the trail map |
| P or Escape | Pause or resume active gameplay |
| Touch controls | Use the on-screen direction pad, crouch, and shutter buttons |

Keyboard movement prevents browser scrolling during gameplay. The game starts only when **BEGIN YOUR FIELD DAY** is clicked. Keyboard input cannot bypass the start screen.

## Features

- Responsive Canvas game layout for laptop and desktop screens
- Visible photographer character carrying a camera
- Smooth WASD and arrow-key movement with Canvas-edge limits
- Collision detection for trees, bushes, rocks, and moving barriers
- Forest environment with grass, trees, bushes, rocks, flowers, reeds, water, and a footbridge
- Ambient deer, foxes, rabbits, birds, and butterflies with natural animation
- Wildlife safety radius, flee reactions, recovery behavior, and disturbance counter
- Clearly marked observation-point beacons and blind zones
- Safe-arrival rewards and observation progress HUD
- Space-bar camera controls with focus lock, flash effect, and +250 photo points
- Long-distance photographs receive no points
- Per-subject scoring protection prevents duplicate rewards
- Pause, map, restart, victory, and game-over screens
- requestAnimationFrame loop starts from the Start button and stops at game end

## Levels

### Level 1 - Beginner field training

Level 1 is a relaxed onboarding route with three clearly numbered observation points: Willow Meadow, Mirrorwater Bend, and Fern Hollow. There is no countdown. Follow the pale trail, use the training tips, learn crouching and wildlife distance, wait for focus, and practice photography before Level 2.

### Level 2 - Moving trail challenge

Level 2 introduces a different, denser route with five observation points, six smoothly moving barriers, crossing log hazards, and shadowy understory that makes navigation less predictable. Collision detection applies to every barrier and log, and a 60-second countdown warns at 15 seconds. Complete all five points before time expires to win. Reaching zero seconds first shows Game Over.

Completing both levels displays the Victory screen. Restart restores the original Level 1 route and resets level, score, photographs, timer, disturbances, and progress.

## HUD status

The HUD continuously displays the current level, observation progress, player score, Level 2 timer, and animal disturbance count. Wildlife status changes between calm, alert, and fleeing. Score, timer, progress, and alerts update as soon as the game state changes.

## Technologies

- HTML5
- CSS3 responsive layout and visual styling
- Vanilla JavaScript
- HTML5 Canvas 2D API
- requestAnimationFrame game loop

No external libraries, frameworks, build tools, or game engines are required.

## How to play

1. Open `index.html` in a modern browser.
2. Click **BEGIN YOUR FIELD DAY**.
3. Use WASD or arrow keys to walk through the forest.
4. Hold Shift near wildlife to reduce noise and movement speed.
5. Follow the numbered beacon to an observation blind.
6. Keep outside the animal safety radius and wait for the wildlife status to return to calm.
7. Stand still until focus locks, then press Space to take the photograph.
8. Complete all Level 1 points to transition automatically to Level 2.
9. In Level 2, avoid moving barriers and finish all five points before the 60-second timer expires.
10. Use Restart after Victory or Game Over to begin a clean Level 1 session.

## Project files

- `index.html` - game layout, HUD, overlays, controls, and accessible labels
- `style.css` - forest theme, responsive layout, buttons, HUD, overlays, and touch controls
- `script.jss` - Canvas renderer, game state, movement, collisions, animals, scoring, levels, timer, and input handling
