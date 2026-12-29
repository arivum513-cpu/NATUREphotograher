# Nature Photographer — Wildwood Field Notes

A complete, single-player HTML5 Canvas stealth and nature-photography game. Explore Wildwood's connected trails, reach three field blinds, and take photographs without disturbing wildlife.

## Play

Open `index.html` in a modern desktop or mobile browser. No install, build step, library, or server is required. The game uses a single Canvas for the world and draws its scenery and wildlife in code. It has a medium difficulty curve: safe routes are visible, while noise, alertness, and focus reward deliberate play.

## Controls

| Input | Action |
| --- | --- |
| W A S D / Arrow keys | Walk the reserve |
| Hold Shift | Crouch-walk quietly (slower, much less noise) |
| Space | Take a photograph when a subject is in range and focus is ready |
| M | Open or close the trail map |
| P / Escape | Pause or resume |

Movement is continuous and responsive in all four directions. The photographer is bounded by the Canvas edges and solid tree trunks; collision resolution lets the character slide along an obstacle instead of passing through it.

The reserve is rendered as one continuous Canvas scene with layered grass, flowers, bushes, rocks, trees, reeds, water, a footbridge, and mossy ground variation. Wildlife is deliberately ambient: several deer, foxes, rabbits, and butterflies wander or flutter through the reserve with simple idle animation. Photography remains tied to the marked blinds, so animals are not click targets.

Each observation point is a bright numbered beacon with a circular blind zone. You must physically walk into the zone while keeping field presence quiet; a safe arrival is marked in-world and awards 100 field tokens. Only then can you settle, focus, and photograph the assignment subject.

Animals have a safety radius. Entering it causes the subject to react, flee away from the photographer, and increment the disturbance counter. The HUD reports `WILDLIFE CALM`, `WILDLIFE ALERT`, or `WILDLIFE FLEEING`; step back and wait for the animal to settle before continuing.

At a blind, hold still until focus locks and press **Space** to photograph the nearby assignment animal. A successful frame produces a Canvas flash and a `+250 PHOTO POINTS` burst. Space used outside the close-range focus window receives guidance but no points. Each observation subject is marked complete after its first successful frame, so repeated presses cannot score it twice.

This is a low-hazard, open exploration game: there is no countdown timer, health bar, combat, or forced failure. The only consequence of rushing is that wildlife becomes alert and flees. Explore at your own pace, reach all three observation points, and keep a respectful distance.

The top HUD shows the current level, observation progress, and combined score. Completing all three points displays a `LEVEL 1 COMPLETE` message, then automatically transitions into Level 2 with three new habitats and observation routes.

Level 2 is the challenge field: it has five observation points, six moving barriers that sweep across the trails, collision detection against those moving obstacles, and a 60-second countdown. The HUD turns the timer red and warns at 15 seconds. If the timer reaches zero before all five points are complete, the field day ends with a `GAME OVER` message.

The top HUD continuously shows the current level, score, observation progress, animal disturbance count (`ALERTS`), and the Level 2 timer. It is synchronized every frame and after state changes so scoring, arrivals, disturbances, transitions, warnings, and game over are reflected immediately.

The interface has four clear states: a start screen with the title, objective, and controls; the active gameplay screen; a victory screen after both levels; and a game-over screen if the Level 2 timer expires. The Restart button restores the original Level 1 route and resets score, photos, timer, disturbances, and progress.

The Canvas loop uses `requestAnimationFrame`, starts only from the Start button flow, cancels after victory/game over, and restarts from a clean Level 1 state. Arrow/WASD/Space key handling prevents browser scrolling during gameplay and ignores keyboard attempts to bypass the Start screen.

On touch screens, use the on-screen directional pad and shutter button.

## Field day

Follow the pale trails to three observation blinds. Each provides a different wildlife assignment: a deer, kingfisher, or fox. The nearest destination and distance appear at the top of the scene and in the assignment list. Stay on the trail and use a slow crouch approach as you near wildlife. Noise rises with speed and proximity; a startled animal flees, and it takes time to feel safe again. Stop at the blind's marked position, let your presence settle, then frame and photograph the animal. You have 12 frames, so choose your moments. Completing all three field assignments ends the day with a summary of your photos, quiet approaches, and time.

## Files

- `index.html` — game layout, HUD, overlays, and accessible controls
- `style.css` — responsive field-journal interface
- `script.jss` — Canvas renderer, game simulation, wildlife behavior, input, and progression

Everything is implemented with HTML, CSS, browser JavaScript, and the HTML5 Canvas API; there are no game libraries or frameworks.

## Difficulty

Wildwood is tuned for a medium challenge: short routes are easy to read, while noise, subject alertness, focus timing, and a limited 12-frame roll make each approach matter.
