# The Prophet’s campaigns, in 3D

An interactive 3D website about six campaigns from early Islamic history: Badr (624), Uhud (625), the Trench / al-Khandaq (627), Khaybar (628), Mu'tah (629) and Tabuk (630), plus two later battles, Maritsa (1371) and the Conquest of Constantinople (1453).

- Start on the home page, pick a campaign, then step through it or press Play, and watch the armies move over 3D terrain with day, night and weather.
- Hover over an army to learn who it was, and double-click it to follow it with the camera.
- Press **T** to switch on the tactical view: zones of control, key ground, threats and lines of movement drawn on the ground.
- Read the fact file for each battle: background, forces and losses, key people, Quran and hadith references, tactics and lessons, and what happened next.

No people are depicted. The Prophet (ﷺ), his companions and all fighters are shown only as formation stands, flags and labels.

## Running it

It is a single file. Open `index.html` in a browser, or host it with GitHub Pages:
Settings → Pages → Deploy from a branch → `main` / root.

The 3D view uses [three.js](https://threejs.org) r128, loaded from a CDN, so an internet connection is needed.

## Sources and accuracy

Positions and movements are simplified reconstructions from the traditional sira and maghazi accounts (Ibn Ishaq, al-Waqidi, Ibn Sa'd) and the hadith collections. Terrain and distances are schematic, and troop numbers are approximate.

## Modern battles

- **Battle of the Somme (1916)**: twelve steps from the week-long bombardment and the mines of 1 July, through the woods, Pozières and the first tanks, to the mud and snow of November.
- **Battle of Stalingrad (1942–43)**: twelve steps from Operation Blue to the German surrender, with the ruined city, the factories, Mamayev Kurgan, the Volga crossings, Operation Uranus and the winter pocket.
- **The 1948 Arab–Israeli War**: twelve steps from the UN partition plan to the 1949 armistice lines, including the Palestinian refugee exodus (the Nakba).
- **Battle of Kursk (1943)**: eleven steps from the salient and its defence belts through Ponyri, Prokhorovka and the Soviet counter-offensives to the liberation of Kharkov.

## Liberation War 1971

- **Battle of Hilli**: the fortified villages of Morapara, Noapara and Basudebpur, the bypass to Bogra and the second battle.
- **Battle of Kamalpur**: six months of attacks on the border outpost, the siege and the surrender letters.
- **Battle of Akhaura**: Daruin, Operation Nut Crack, Gangasagar and the Titas bridge.
- **Battle of the Belonia Bulge**: the June battle and the November encirclement that ended in the first surrender to the Mukti Bahini.
- **Battle of Sylhet**: Z Force and Indian brigades close in, Gurkhas are flown in by helicopter, and the fortress town surrenders on 16 December.

## How the story is told

Each battle opens with a short card: who, where, why and what to watch for. Press **Start the story** and short, plain sentences appear one at a time while the armies move. The camera goes to whatever the sentence is about, names are coloured by side, hard words are explained, and the story can be read aloud. More detail for each step is under "More about this step".

## Visual upgrade (Dec 2026)
- Cinematic post-processing: bloom on fires, flashes and tracers; filmic (ACES) colour grade; vibrance, warm highlights, cool shadows, vignette.
- New sky with a glowing sun and drifting procedural clouds; cloud cover changes with time of day and weather.
- Richer water and more vivid day, dawn and dusk palettes.
- Team-coloured glow on the ground under each army, so sides read at a glance.
- Home page cards now show real 3D snapshots of each battle (in `thumbs/`), with a hover zoom; loading screens show the battle behind a dark veil.
