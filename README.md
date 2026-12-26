# The Last Elf

A 3D Christmas action game you control with your head and hand, played in the browser.

**Play:** https://thelastelf.yoq.workers.dev

**Backup link:** https://thelastelf2.yoq.workers.dev

![The Last Elf](title.jpg)

## The game
Evil elves have broken into the North Pole. You are Santa’s last bodyguard: drive to base, defend it, chase the raiders and protect the city.

## Features
- Head aiming and fist-to-throw bombs through a webcam
- Ten themed regions, with hazards such as blizzards, lightning and UFOs
- Hundreds of enemies on screen, ragdoll physics and boss fights with Grimdall
- Illustrated storybook intro
- Keyboard play when there is no camera, and touch controls on phones

## Controls
| Action | Camera | Keyboard |
|---|---|---|
| Aim | Turn your head | Arrow keys / WASD (no-camera mode) |
| Throw bomb | Open hand, then fist | Space (no-camera mode) |
| Move at base | | WASD / arrows |
| Re-centre, pause | | C, P or Esc |

Headphones and good lighting are recommended. An internet connection is needed to load.

## Tech stack
- **JavaScript (vanilla), HTML, CSS**, with no framework or build step
- **Three.js 0.149** for 3D rendering, with custom GLSL shaders and instanced meshes
- **MediaPipe Tasks Vision 0.10.14**: Face Landmarker and Gesture Recognizer, running in the browser
- **Web Audio API** for generated sound effects, plus MP3 music
- **Canvas 2D** for the animated title screen
- **Cloudflare Workers** hosting

## Technical highlights
- Road, terrain and scenery generated procedurally for each level
- Instancing, level of detail and off-screen culling to draw large swarms
- Custom Verlet ragdoll physics
- Fist detection with hold timing, so flickering input never throws a bomb
- Automatic picture brightening for dark rooms

## Game jam note
The difficulty is deliberately easy so the game is simple to test and judge.

## Credits
- Models (modified): Santa by ktosnapewno13242, Elf Mage by micaelsampaio, Demon by Christopher. campos (CC BY 4.0)
- Kenney Holiday Kit and UI Audio, and soresa-assets
- All songs and music belong to their respective owners

Non-commercial project, made purely for a game jam.

## My role
_Describe what you built here, and list your teammates._
