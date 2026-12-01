# The Rooting

A frantic 2D survival game made in 3 days for the TUM Semester Game Jam 2026 (theme: ROOTS).
Hungry roots burst through the ground and claw at your door, and your reflexes are the only weapon.

**3rd Place** · Team of 7 · Godot 4.6, GDScript, pixel art

▶ Play it on itch.io: https://superc0mputer.itch.io/the-rooting

## Gameplay

Waves of Rootlings attack, and each one is fought off with a quick-time action: button mashing,
long presses, quick combinations and fake prompts meant to trip you up. A difficulty director
introduces the enemy types first, then cycles the pressure through build, peak and breather phases.

All art, music and monster sounds were made by the team, with no generative AI.

## My part

I set up the Godot project and built the quick-time events, the enemies and the difficulty director:

- [`Scripts/difficulty_director.gd`](Scripts/difficulty_director.gd): wave pacing
- [`Scripts/QTEs/`](Scripts/QTEs): mash, long press, combination, key and fake QTEs
- [`Scripts/Enemies/`](Scripts/Enemies): one enemy type per QTE

## Running it

Open `project.godot` in Godot 4.6 and press Play.

## Credits

Fork of the team repo [Kauzoo/sgj-2026-rootin-tootin](https://github.com/Kauzoo/sgj-2026-rootin-tootin).
Third-party sounds are listed in [credits.md](credits.md).
