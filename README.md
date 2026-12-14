# Taiwan Night Market FPS

English | [繁體中文](README.zh-TW.md)

**臺灣夜市第一人稱射擊** — a DOOM-style first-person shooter set in a
Taiwan night market.

Current version: **v0.1.0** (2026-12-14)

Walk the night-market alleys in first person. Food enemies rush out from the
stalls and attack you, and three food bosses wait at the end of each area:
the Chicken Cutlet King, the Sausage King, and the Steak King.

Built with the [pixelcore](https://github.com/xikhar/pixelcore) skill.
Companion game: [Taiwan Night Market Snacks](https://github.com/renfu-her/taiwan-night-market-snacks)
(the side-scrolling version).

Play in the browser: https://renfu-her.github.io/taiwan-night-market-fps/

## Demo screenshots

Main menu, captured in the browser from the GitHub Pages build.

![Demo: main menu](screenshots/demo-menu.jpg)

First-person gameplay in Area 1, Chicken Cutlet Street — tanghulu skewer in
hand, Auto fire on, minimap and HUD visible.

![Demo: first-person gameplay](screenshots/demo-gameplay.jpg)

## Current status

v0.1.0 is playable:

- Main menu with title, Start, how to play, and weapon Auto on/off setting
- First-person raycasting (Wolfenstein/DOOM-style pseudo-3D) at 800×450
  (16:9), scaling down proportionally on mobile
- Night-market alley maze: stall sign walls （珍珠奶茶， 香雞排， 糖葫蘆，
  滷肉飯， 蚵仔煎， 夜市牛排）, lanterns, neon signs, night sky
- Enemies and bosses are billboard sprites, correctly hidden behind walls
- Three enemy types that pathfind toward the player and attack
- Three areas, each ending with a boss fight
- Three selectable night-market weapons, Auto attack on by default
- Healing drinks, pause menu, synthesized music and sound effects
- Ending sequence: "Congratulations!", "Winner", scrolling staff credits
- Touch controls on mobile: virtual joystick, swipe to turn, fire button

The game is a single self-contained file, `index.html` (exported from the
hosted web artifact in Muse where it was developed). To play, open
`index.html` in a browser, or serve this folder with any static file server:

```sh
python3 -m http.server 8000
# then open http://localhost:8000/
```

No build step and no dependencies are needed.

## Enemies and bosses

| Enemy | Behavior |
| --- | --- |
| Small chicken cutlet（小雞排） | Rushes in for melee bites |
| Chili monster（辣椒怪） | Keeps its distance and throws chili bombs |
| Stinky tofu（臭豆腐） | Slow, but very tanky |

Enemies pathfind (BFS) through the alleys toward the player. Getting hit
costs health; bubble tea（珍珠奶茶） and winter melon tea（冬瓜茶） pickups
restore it.

| Area | Boss | Look |
| --- | --- | --- |
| 1 | Chicken Cutlet King（大雞排王） | Wide, flat, golden fried cutlet with a crown |
| 2 | Sausage King（大香腸王） | Long, curved red-brown sausage, chef hat, garlic in hand |
| 3 | Steak King（大牛排王） | Thick deep-red steak with marbling, fork and steak knife |

Each boss looks completely different. Bosses have a health bar at the top
center, and attack with charges, spread shots, summoning minions, and an
enrage phase at low health.

## How to play

| Action | Controls |
| --- | --- |
| Move | W / A / S / D |
| Turn | Hold left mouse button to turn left, right mouse button to turn right, or ← / → |
| Fire | F (manual mode); Auto fire is on by default |
| Switch weapon | 1 / 2 / 3 or Q |
| Pause | Space or Esc |

Mobile: virtual joystick to move, swipe to turn, on-screen fire button.

Weapons are night-market items held in view at the bottom center of the
screen: tanghulu skewer（糖葫蘆串）, ring-toss ring（套圈圈）, and bubble
tea cannon（珍珠奶茶炮）. Ammo and remaining uses are shown in the HUD;
pickups in the alleys resupply you.

### Auto attack

Weapons use **Auto attack by default**: when an enemy or boss enters your
crosshair area and weapon range, you fire automatically. It can be turned
off in the settings (main menu or pause menu) to switch to manual fire.
Auto never moves or turns for you. The HUD always shows Auto or manual mode.

### Motion-sickness comfort mode

Some players get motion sick in first person, so a **comfort mode is on by
default**: narrower field of view (about 62°) to reduce fisheye distortion,
slower smoothed turning, gentler movement acceleration, no head bob, screen
shake reduced to about a tenth, weaker recoil, and a static vignette frame
with a fixed crosshair reference ring so your eyes have a stable anchor.
Frame timing uses a fixed timestep with capped frame gaps to avoid camera
jumps. The main menu and pause menu have anti-motion-sickness settings:
comfort mode on/off, FOV narrow/medium/wide, and turn sensitivity
slow/medium/fast (both default to medium). Settings persist across areas
and restarts. If you still feel dizzy, sit farther from the screen, do not
play fullscreen too large, and take breaks.

## Ending

Defeating the Steak King in area 3 plays the ending sequence:

1. **Congratulations!** pops up from the center of the screen
2. **Winner** appears in the center
3. Scrolling staff credits — who did what:

   - Game Design / Director — Ren
   - Programming / Pixel Art / Music — 阿晶 (Muse)
   - Level Design — Ren & 阿晶
   - Boss Design — the three Boss Kings
   - Engine / Skill — pixelcore
   - Special Thanks — Taiwan night market food stall vendors
   - Thanks for Playing!

## Changelog

- **2026-12-14 — Mouse-button turning**: turning changed from pointer-lock
  mouse look to holding the **left mouse button to turn left** and the
  **right mouse button to turn right** (release to stop; the right-click
  browser menu is suppressed). Arrow keys and mobile swipe turning remain.
  Manual fire moved to the **F** key only, since the left mouse button now
  turns; Auto fire remains on by default.
- **2026-12-14 — Motion-sickness comfort mode**: added after a player
  reported 3D motion sickness. Comfort mode is on by default (narrower FOV,
  smoothed slower turning, no head bob, reduced shake and recoil, static
  vignette and crosshair reference), with FOV and turn-sensitivity settings
  in the main and pause menus. See "Motion-sickness comfort mode" above.
- **2026-12-14 — v0.1.0**: first release. DOOM-style first-person night
  market, three enemy types, three boss areas, three night-market weapons
  with Auto fire on by default, healing drinks, pause menu, and the
  Congratulations / Winner / credits ending.

## How it was built

Built with the [pixelcore](https://github.com/xikhar/pixelcore) agent skill,
following the side-scrolling game
[Taiwan Night Market Snacks](https://github.com/renfu-her/taiwan-night-market-snacks)
(v0.2.1). The director asked for a DOOM-style version: first person, walking
the night market, other enemies attacking, and boss fights.

Implementation notes, honestly:

- Rendering is Canvas 2D raycasting (pseudo-3D), chosen because it is
  reliable in this environment: an earlier WebGL packaging of the
  side-scroller showed a black screen in preview, and headless Chrome cannot
  launch here (browser startup policy), so pixelcore's Chrome-based
  screenshot/recording scripts still cannot run in this environment.
  Visuals are verified by opening the game in a browser and by screenshots
  from the build's browser probe.
- Enemies use BFS pathfinding on the alley grid so they chase the player
  around corners instead of getting stuck on walls.
- Sprites are drawn as billboards with wall occlusion, scaled by distance.
- Music and sound effects are synthesized with Web Audio; there are no
  audio files.
- Verified with screenshots (menu, first-person gameplay, weapons, HUD,
  enemies, minimap) on desktop and mobile, a live probe run (start, switch
  weapon, pause/resume, mobile fire button, and an enemy walking into the
  crosshair being shot by Auto fire), and 17 automated logic tests (Auto
  fire hits, Auto off means no automatic fire, manual fire, damage, healing,
  weapon switching, boss spawn/defeat/next area, final boss ending, movement,
  turning).
- Not yet verified by hand: pointer-lock mouse-look feel, joystick drag
  feel, and how the sound effects actually sound. No close-up boss
  screenshot has been captured yet; boss spawn and ending logic are covered
  by tests, and bosses use the same sprite pipeline as the screenshotted
  regular enemies.

## Tech

- Canvas 2D raycasting, 800×450 internal resolution
- Plain JavaScript, single file, no build step
- Web Audio synthesized music and sound effects
- [pixelcore](https://github.com/xikhar/pixelcore) skill workflow

## Credits

- Game Design / Director — Ren
- Programming / Pixel Art / Music — 阿晶 (Muse)
- Level Design — Ren & 阿晶
- Boss Design — Chicken Cutlet King, Sausage King, Steak King
- Engine / Skill — [pixelcore](https://github.com/xikhar/pixelcore)
- Special Thanks — Taiwan night market food stall vendors

Thanks for Playing!
