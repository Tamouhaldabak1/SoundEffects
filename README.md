# Sound Effects Library

2275 sounds in 52 categories. All sounds are CC0 or public domain according to their sources: ads and commercial use are allowed and no credit is needed. The licence of every file is in the index.

Format: MP3, 192 kbps, 48 kHz (compressed copy of the WAV library). Short sounds sit at about -16 LUFS at most (or a -1.5 dBFS peak), ambiences and loops at about -23 LUFS.

## Files
- `index.csv`: the master list, with tags, duration, hit point, loop flag, source and licence.
- `sound_library.xlsx`: the same list for Excel, with filters and a category summary.
- `licenses/`: licence texts and source notes.

## Finding a transition
| Need | Folder | Tags to search |
|---|---|---|
| Quick cut or swipe | whoosh, transition | fast, swipe, swish, slide |
| Zoom, spin or warp | transition | zoom, spin, warp, glide |
| Digital or glitch cut | glitch, transition | glitch, stutter, static, hologram |
| Rewind, tape stop, record scratch | transition | rewind, tape, scratch |
| Build-up before a reveal | riser | build, swell, reverse |
| Hit on the reveal | impact, cinematic | hit, boom, braam, trailer |
| Funny cut | transition, cartoon | whistle, funny |

## For Claude: how to use this library
- Every video in this project takes its effects from here. Do not generate new SFX unless the person agrees.
- Search `index.csv` by `tags`, `category` or `description`. Paths in `file` are relative to this folder.
- `hit_point_s` is where the loudest moment falls. Put that moment on the frame of the action (start = action time minus hit_point_s).
- `loop=yes` files are marked by their source as loops.
- Levels were measured, but the sounds were not auditioned by ear. Vary takes (_01, _02) when repeating a sound.
- This is a copy. Add new sounds to the WAV library first, then rebuild this one.

## Categories
| Folder | Category | Sounds |
|---|---|---|
| whoosh | Whooshes & Fast Movement | 216 |
| click | Clicks & Buttons | 127 |
| ui | UI Alerts, Success & Error | 126 |
| transition | Transitions | 106 |
| impact | Impacts & Hits | 86 |
| glitch | Digital Glitch | 76 |
| riser | Risers & Tension | 73 |
| cinematic | Cinematic & Bass | 72 |
| paper | Paper & Books | 66 |
| metal | Metal | 63 |
| water | Water | 62 |
| footstep | Footsteps | 60 |
| ambience | Ambience & Places | 58 |
| typing | Keyboard Typing | 58 |
| vehicle | Vehicles | 55 |
| money | Money & Coins | 49 |
| animal | Animals | 45 |
| magic | Magic & Sparkle | 45 |
| logo | Logo Stings & Endings | 44 |
| door | Doors & Keys | 41 |
| scifi | Sci-Fi & Tech | 41 |
| writing | Handwriting & Drawing | 41 |
| kitchen | Kitchen | 39 |
| cartoon | Cartoon & Funny | 38 |
| pop | Pops & Appear | 38 |
| bell | Bells | 32 |
| cloth | Cloth & Zippers | 31 |
| explosion | Explosions & Fireworks | 30 |
| glass | Glass | 30 |
| human | Human Sounds | 30 |
| tools | Tools | 28 |
| wood | Wood | 28 |
| crowd | Crowds & Applause | 26 |
| mechanical | Mechanical | 25 |
| motion | Element Motion | 25 |
| weather | Weather | 25 |
| fire | Fire | 24 |
| packaging | Packaging & Unboxing | 24 |
| data | Data & Charts | 23 |
| phone | Phone | 22 |
| camera | Camera | 21 |
| plastic | Plastic | 18 |
| drum | Drums & Percussion | 17 |
| machine | Machines | 16 |
| retro | Retro Games | 14 |
| alarm | Alarms | 13 |
| clock | Clock & Countdown | 13 |
| celebration | Celebration | 8 |
| stone | Stone | 8 |
| nature | Nature | 7 |
| toys | Toys | 6 |
| vinyl | Vinyl Records | 6 |
