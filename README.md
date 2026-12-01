# The Rooting

A frantic 2D survival game made in 3 days for the Semester Game Jam 2026 (theme: ROOTS). Hungry
roots burst through the ground and claw at your door, and your reflexes are the only weapon.

**3rd Place** · Team of 9 · Godot 4.6, GDScript, pixel art

**[▶ Play it in the browser on itch.io](https://superc0mputer.itch.io/the-rooting)**

![Rootlings attacking the door](docs/screenshot.png)

## Gameplay

Waves of Rootlings attack, and each one is fought off with a quick-time action: button mashing,
long presses, quick combinations and fake prompts meant to trip you up. How long can you keep the
hut safe?

All art, music and monster sounds were made by the team, with no generative AI.

**Controls:** keyboard (WASD and Enter), mouse for the menus.

## The difficulty director

The director paces every run instead of a fixed wave list:

- **It teaches first.** For the first 30 seconds difficulty stays at zero, and every special enemy
  type is introduced once before the ramp starts.
- **It cycles the pressure** through build, peak and breather phases, so a spike is always followed
  by a short recovery.
- **It eases off when you're struggling.** Quick-time windows shrink less when the door is badly
  damaged, and enemies need fewer inputs when the screen is crowded.

All of its values (phase lengths, spawn delays, enemy caps and weights) are exported to the Godot
inspector, so the team could tune difficulty during the jam without touching code, and a debug
switch logs every phase change and spawn decision.

## My part

I set up the Godot project and built the quick-time events, the enemies and the difficulty director:

- [`Scripts/difficulty_director.gd`](Scripts/difficulty_director.gd): wave pacing
- [`Scripts/QTEs/`](Scripts/QTEs): mash, long press, combination, key and fake QTEs
- [`Scripts/Enemies/`](Scripts/Enemies): one enemy type per QTE

## Running it

Open `project.godot` in Godot 4.6 and press Play.

## Team

- **Art:** Dijansky, Anniibo
- **Programming:** Jennifer Wagner (superc0mputer), JustLiKeLisa, Abhatem, Unendlich, Minnie Luong,
  Leo, das_nyr
- **Sound:** Abhatem, Minnie Luong
- **Music:** das_nyr
- **Additional support:** Tweileit

Fork of the team repo [Kauzoo/sgj-2026-rootin-tootin](https://github.com/Kauzoo/sgj-2026-rootin-tootin).
Third-party sounds are listed in [credits.md](credits.md).
