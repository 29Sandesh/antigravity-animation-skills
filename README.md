# Antigravity Animation & Pro Video Editing Skills

23 skills for **Google Antigravity** that either **generate viral animations from scratch** (`/zach-d-films`, `/stick-figure`, `/kurzgesagt`, `/low-poly`, `/minecraft`, `/map-route`, etc.) or **edit raw talking-head & vertical videos like a pro editor** (`/pro-video-edit`, `/trial-reels`, `/behind-the-person`, `/explainer`, `/split-screen`, `/ranking-list`, `/storytelling`, and 5 photographic motion styles) — all rendered locally with HyperFrames, GSAP, three.js, Playwright, and FFmpeg.

## 🎬 60-Second Demo Video (Rendered Locally)

Watch a full **60-second vertical demo** combining `/zach-d-films` (3D physics/impact explainer) and `/stick-figure` (pirate eye-patch story) rendered completely from code with voiceover, music, SFX, and synced captions:

<p align="center">
  <a href="docs/demo/antigravity-animation-60s.mp4"><img src="docs/demo/antigravity-animation-preview.gif" alt="60-second Antigravity Animation Skills demo preview (click to watch full video with sound)" width="320"></a>
</p>

**[▶ Watch the full 60s Demo Video with sound (antigravity-animation-60s.mp4)](docs/demo/antigravity-animation-60s.mp4)**

![The six skills, one frame each](docs/skills.jpg)

| Skill | What it makes | Try it with |
|---|---|---|
| `/zach-d-films` | **A 3D cartoon "what if" explainer.** Cartoon people, props and effects built in three.js, slow-motion impacts, a red force ripple and captions timed to your voiceover. Comes with a finished 29 s example to build from. | `Could ancient armour stop an arrow?` |
| `/stick-figure` | **A stick-figure explainer reel.** A bright cartoon world, stick people with big faces, whip transitions, 1 to 2 word captions, and music and sound effects made in code. Comes with a finished 37 s example. | `Why did pirates wear eye patches?` |
| `/minimalistic-graphics` | **Black-and-white line art.** Hairline steps rise, one white dot hops up them and gets an orbit at the top, with one quiet line of text. | `Every step feels small until you look back` |
| `/map-route` | **A 3D map route.** A white city, a route that draws itself while the camera follows, a pin drop, an ETA that counts down and a destination card. | `Home to the gym, 2.8 km` |
| `/breakdown` | **A 3D exploded view.** A phone comes apart layer by layer, and every part gets a leader line and a label. | `My phone, every part labelled` |
| `/graph` | **A minimal line graph.** A smooth line draws itself, and one big number counts up with its tip. Black on white, or white on black. | `0 to 100K followers in 9 months` |

See them moving: **[novitckii.com/resources/animation-skills](https://novitckii.com/resources/animation-skills/)**

### 5 animation styles (new)

![The five styles, one frame each: low-poly, minecraft, zach-3d-films, kurzgesagt, dan-koe](docs/five-styles.jpg)

| Skill | What it makes | Try it with |
|---|---|---|
| `/low-poly` | **PS1-era low-poly 3D.** Chunky pixels, wobbly vertices, dithering and small yellow captions. The built-in scene: a dog waits on a station platform, a train comes and goes, and he is still there in the snow. | `The dog who waited at the station for 10 years` |
| `/minecraft` | **A blocky voxel build.** A cottage builds itself block by block on a grassy hill, the chimney slams in and the windows light up. Every texture is drawn in code. | `Build a tiny cottage block by block` |
| `/zach-3d-films` | **The 3D cartoon explainer.** The same engine as `/zach-d-films`, under the name from the reel. | `Could ancient armour stop an arrow?` |
| `/kurzgesagt` | **Flat-vector space.** Glowing planets with a dark crescent, twinkling stars and bright label tags. The built-in scene stacks every planet, to scale, between Earth and the Moon. | `Do all the planets fit between Earth and the Moon?` |
| `/dan-koe` | **Black-and-white line art.** One dot grows into a hairline tree that splits in two at every step, and the tips light up. | `One choice, then the next` |

See them moving: **[novitckii.com/resources/animation-styles](https://novitckii.com/resources/animation-styles/)**

### 🎬 Pro Raw-Video Editing Skills (12 skills — NEW)

Edit any raw talking-head or vertical clip with silence removal, punch-in/smooth/Ken Burns/shake zooms, kinetic text animations, speaker cutouts, B-roll overlays, and word-synced captions:

![Editing skills preview](docs/editing-skills.jpg)

| Skill | What it edits |
|---|---|
| [`/pro-video-edit`](skills/pro-video-edit/SKILL.md) | **All-in-one pro video editor.** Auto-trims silence, adds punch-in / smooth / Ken Burns / shake zooms, kinetic text (`slam`, `slide_up`, `pop`, `typewriter`, rolling `stat`), B-roll overlays, word-synced captions (`bold_yellow`, `karaoke`, `tiktok_pop`), and music mixing. |
| [`/trial-reels`](skills/trial-reels/SKILL.md) | Turns 1 clip into **3 visually distinct trial reels**: yellow title + karaoke, post-card header + punch-in zooms, and pixel-font stat frame. |
| [`/behind-the-person`](skills/behind-the-person/SKILL.md) | **Graphics behind you.** Cuts out the speaker (RobustVideoMatting) and puts charts, screenshots, and big chest text behind you. |
| [`/explainer`](skills/explainer/SKILL.md) | **Speaker at the bottom, visuals on top** with a rounded panel and head break-out. |
| [`/split-screen`](skills/split-screen/SKILL.md) | **Classic half-and-half** tutorial with step badge, serif headline, and seam captions. |
| [`/ranking-list`](skills/ranking-list/SKILL.md) | **Tier list on your chest** (S to F) synced to spoken words. |
| [`/storytelling`](skills/storytelling/SKILL.md) | **Three image cards, title, and subtitle** over one continuous take. |
| [`/shape-shift`](skills/shape-shift/SKILL.md) | Circular photographic match cuts above an established speaker. |
| [`/picture-stack`](skills/picture-stack/SKILL.md) | Three image cards above the speaker, then one expands into focus. |
| [`/scene-switch`](skills/scene-switch/SKILL.md) | Sharp photographic backgrounds change behind a continuous speaker cutout. |
| [`/visual-notes`](skills/visual-notes/SKILL.md) | A complete image becomes a close-up of one meaningful detail. |
| [`/orbit-reel`](skills/orbit-reel/SKILL.md) | Image cards orbit in 3D, passing behind and in front of the speaker. |

> **Transcription:** Works with `GROQ_API_KEY` (fast Groq Whisper) **or 100% locally** via Parakeet ONNX (`-Voice` / `--voice`) or `faster-whisper` with zero API keys.

## Install

You need macOS or Linux with **ffmpeg**, **Node.js 18+** and **Python 3.9+**.

On **Windows**, `/zach-d-films` has its own PowerShell setup (`kit\setup.ps1`, see the "On Windows" section of its `SKILL.md`), and the quick skills have been run from Git Bash. The rest is only tested on macOS and Linux.

```bash
brew install ffmpeg node        # if you don't have them
git clone https://github.com/artemnovitckii/Antigravity-animation-skills.git ~/Antigravity-animation-skills
cd ~/Antigravity-animation-skills && ./install.sh
```

`install.sh` links every skill into `~/.gemini/config/skills/` (so they show up as `/graph`, `/map-route` and so on) and runs the one-time setup. The setup installs three.js and Playwright into `kit/node_modules`, fetches GSAP and warms up HyperFrames.

`/stick-figure` and `/zach-d-films` also need a free voice and word timings. They run on your computer, with no API key, and need about 1 GB of models, downloaded once. The voice needs Python 3.10 to 3.13 (macOS's own `python3` is 3.9, so `brew install python@3.12` if you have nothing newer; the setup finds it):

```bash
./install.sh --voice
```

If IPv6 stalls on your network, the setup notices and downloads over IPv4 instead. `ANIM_IPV4=1 ./install.sh` forces it.

To update later, run `git pull && ./install.sh`.

**It's also packaged as a Google Antigravity plugin.** Run these inside Google Antigravity:
```
/plugin marketplace add artemnovitckii/Antigravity-animation-skills
/plugin install animation-skills@Antigravity-animation-skills
```
Plugin skills are namespaced (`/animation-skills:graph`). The git clone above is the route tested end to end.

## Use

Open Google Antigravity anywhere and ask:

```
/graph 0 to 100K followers in 9 months: 1.2K, 2.1K, 3.4K, 5K, 9K, 24K, 51K, 78K, 100K
/map-route home to the gym, 2.8 km, 9 minutes
/minimalistic-graphics every step feels small until you look back
/breakdown my phone, label it like a joke
/stick-figure why did pirates wear eye patches?
/zach-d-films could ancient armour stop an arrow? (my voiceover is ~/Downloads/vo.m4a)
/low-poly the dog who waited at the station for 10 years
/minecraft build a tiny cottage block by block
/kurzgesagt do all the planets fit between Earth and the Moon?
/dan-koe one choice, then the next
```

**The quick ones** (`/graph`, `/minimalistic-graphics`, `/map-route`, `/breakdown`, `/dan-koe`, `/kurzgesagt`, `/low-poly`, `/minecraft`) work from a small JSON spec. Antigravity writes `name.graph.json`, runs the skill's `build.py`, and you get `name.graph.mp4` (1080x1920, 30 fps) plus `name.graph.sheet.jpg`, a contact sheet with Instagram's safe area marked. The 2D ones render in about 10 seconds, the 3D ones in about 1.5 minutes.

**The two engines** (`/stick-figure`, `/zach-d-films`, also called `/zach-3d-films`) are full explainer reels. Antigravity copies the example project, writes the script with you, makes or takes the voiceover, times every caption to it, writes the shots in code, checks stills, and renders. Plan on a working session, not one command.

## How it's built

```
skills/<name>/SKILL.md          what Antigravity follows: steps, the spec, taste rules
skills/<name>/build.py          spec.json -> template.html -> HyperFrames -> mp4   (all the quick skills)
skills/<name>/template.html     the animation (GSAP, or three.js for the 3D ones)
skills/stick-figure/engine/     canvas engine, voice + timing tools, make.sh, and the pirate reel as the template
skills/zach-d-films/engine/     three.js engine (people, props, effects, renderer) and the armour short as the example
kit/anim.py                     shared: fill a template, render, snapshots, contact sheet
kit/words.py                    word timings for a voiceover (Parakeet, on your computer)
kit/setup.sh                    one-time setup
```

To add a quick skill, copy a folder like `skills/graph`, change `template.html` (read the spec from `const SPEC = __SPEC__`) and its `DEFAULTS` in `build.py`, then run `./install.sh` again.

## Community add-ons

- [castfig](https://github.com/BarakBurger/castfig) by BarakBurger gives `/stick-figure` more than one body: builds, outfits, hairstyles, beards, glasses, animals and pets, on top of the same rig. It loads after `chars.js` and changes nothing else. A 3D version for `/zach-d-films` comes with it.

## Credits

- [HyperFrames](https://github.com/heygen-com/hyperframes) by HeyGen renders the quick skills.
- [three.js](https://threejs.org) draws the 3D, [GSAP](https://gsap.com) drives the 2D animation and [Playwright](https://playwright.dev) runs the engines' headless Chrome. They are installed at setup, not included here.
- The free voice is [Kokoro](https://github.com/thewh1teagle/kokoro-onnx) and the word timings come from NVIDIA's Parakeet through [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx). The models are downloaded at setup, not included here.
- The fonts are Inter, Inter Tight, Poppins, JetBrains Mono, Montserrat and Lora, all under the SIL Open Font License 1.1 (see the `OFL-*.txt` files in `kit/fonts`).
- `/zach-d-films` is named after the style of short it makes. It isn't affiliated with Zack D. Films.
- [RobustVideoMatting](https://github.com/PeterL1n/RobustVideoMatting) by Shanchuan Lin et al. (GPL-3.0) powers `/behind-the-person`, `/explainer`, and `/scene-switch` speaker cutouts (downloaded at setup with `-Cutout` / `--cutout`, not included here).
- Transcription uses Whisper on [Groq](https://groq.com) when `GROQ_API_KEY` is set, or falls back locally to Parakeet / `faster-whisper`.

Adapted and converted for **Google Antigravity** (combining & fixing both [artemnovitckii/claude-animation-skills](https://github.com/artemnovitckii/claude-animation-skills) and [artemnovitckii/claude-editing-skills](https://github.com/artemnovitckii/claude-editing-skills) by [Artem Novitckii](https://novitckii.com), MIT licensed).
