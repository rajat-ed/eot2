# Earth Over Time 2: Living Worlds

**4.54 billion years, one step at a time.**

Earth Over Time is a free, browser-based 3D time machine for students. You walk, swim and fly through 13 slices of Earth's history, from the molten Hadean to the Ice Age. Along the way you meet 64 fossil organisms, each with real evidence, size comparisons and quiz questions.

Version 2.0, *Living Worlds*, is the realistic edition: smooth landscapes with mountains, plateaus and valleys, real lighting, water and sky, 3D plants, and animals built from their anatomy that move at their real speeds. The earlier releases (1.0 to 1.23) were the voxel, or block, edition.

It is a small static web app (HTML, CSS, JavaScript and a bundled copy of Three.js). There is nothing to install and no account, and it works on phones, tablets and computers.

> Designed by Rajat Thapa, science and makerspace teacher, Kathmandu, Nepal.

---

## Play

- **Online:** open the GitHub Pages link for this repository (see [Publishing](#publishing-on-github-pages)).
- **On your own computer:** the app uses JavaScript modules, which browsers will not load from a file opened by double-click. Serve the folder instead, for example with `python3 -m http.server` in the folder, then open `http://localhost:8000`.
  - Wikipedia pictures appear only when you are online.

Press **Enter the time machine** and you start in the Hadean.

## What students can do

| | |
|---|---|
| **Travel through time** | Two-row navigation: Eons and Eras on top, periods underneath. The ranks follow the Nepal CDC Grade 8 science textbook (Cryptozoic / Phanerozoic Eon; Archaeozoic, Proterozoic, Palaeozoic, Mesozoic and Cenozoic Eras), and dates are shown in both textbook and current ICS values. |
| **Explore biomes** | Every era has its own habitats, such as coal swamps, red-bed badlands, savanna, mammoth steppe, reefs, lakes and shallow seas. Each has its own plants and animals. |
| **Watch living animals** | Animals graze, browse, drink, hunt, flee, forage, fish and perch in trees. They ignore you, so you can walk right up to them. |
| **Examine organisms** | The card shows age, size, habitat and what the animal is doing now. It also gives "How we know" fossil evidence, a size diagram beside a 1.75 m person, a live Wikipedia picture and a field question. |
| **Move freely** | Walk, run, jump, wade, swim and dive, or fly the survey drone. |
| **Ray-traced light** | Screen-space ray tracing adds soft shading in creases, light shafts through trees and clouds, and reflections of the banks in rivers and lakes. It can be switched off in Settings. |
| **Day, night and weather** | 5-minute days and 2-minute nights with Moon phases, random weather (rain, snow, dust, ash), thunder, shooting stars and fireflies. |
| **Sound** | Wind, surf, rain, footsteps and splashes, plus calls of each era. All sound is generated live in the browser; there are no audio files. |
| **Learn and return** | XP and ranks, a field journal, a daily mission with streaks, a "Which came first?" game, Nepal connections for each era, and a guided tour for projecting in class. |

See [docs/CONTROLS.md](docs/CONTROLS.md) for every key and button. Teachers can start with [docs/TEACHER-GUIDE.md](docs/TEACHER-GUIDE.md).

## Scientific approach

- Dates follow the **International Chronostratigraphic Chart** (ICS). Simplified textbook dates are shown beside them for comparison.
- Every organism lists **how we know**: the fossil sites and the strength of the evidence.
- What is **uncertain** (colours, soft tissue, behaviour, dinosaur calls) is labelled as a reconstruction or a hypothesis.
- Myths are corrected, for example:
  - Dimetrodon was not a dinosaur.
  - Velociraptor was turkey-sized and feathered.
  - Hallucigenia was first drawn upside down.

Full notes and sources are in [docs/SCIENCE.md](docs/SCIENCE.md).

## Repository layout

```
index.html              page structure and start screen
css/app.css             interface styles
js/app.js               the app: eras, data, behaviour, learning features, sound, controls
js/terrain.js           smooth terrain, generated ground textures
js/creature.js          code-built smooth animals (skinned meshes)
js/flora.js             code-built 3D plants, corals and rocks
js/flora-tex.js         painted leaf, frond, grass and flower textures
vendor/                 Three.js 0.187 (bundled, MIT licence)
README.md               this file
docs/CHANGELOG.md       version history
docs/CREDITS.md         libraries, data and picture sources
docs/CONTRIBUTING.md    how to report errors or improve the app
docs/CONTROLS.md        keyboard, mouse and touch controls
docs/TEACHER-GUIDE.md   classroom use and lesson ideas
docs/SCIENCE.md         eras, organisms, sources and known simplifications
docs/ARCHITECTURE.md    how the code works, for developers
```

## Publishing on GitHub Pages

1. Create a repository and upload these files, keeping `index.html` and the `css`, `js` and `vendor` folders at the top level.
2. Go to **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, then branch `main` and folder `/ (root)`.
3. After a minute, the app is live at `https://<your-username>.github.io/<repository-name>/`.

## Requirements

- A current browser with WebGL 2: Safari 16.4 or newer (iPhone and Mac), Chrome, Edge or Firefox.
- Optional internet connection, used for Wikipedia pictures.
- Recommended: headphones for the sound design, and landscape orientation on phones.

On slower devices, open **Help → Quality → Low**. "Auto" lowers the detail by itself if the frame rate drops.

## Privacy

- No accounts, no analytics and no tracking.
- Progress (XP, discoveries, streak) and settings (quality, sound, volume, reduced motion) are stored only in the browser's `localStorage`, under keys starting with `eot-`.
- The only network requests are:
  - Picture lookups from the Wikipedia REST API and Wikimedia Commons.

## Licence

*Choose a licence before publishing.* For an educational project, a common choice is MIT for the code and CC BY 4.0 for the written content. Add it as a `LICENSE` file.

Third-party parts keep their own licences; see [docs/CREDITS.md](docs/CREDITS.md).
