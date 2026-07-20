# Thinspace

**Thinspace** is a shared narrative universe. This repository homes all stories set within it - across whatever medium each one happens to take.

The name comes from the physics of the setting: interstellar travel depends on *seams*, the "thin spots" where the ordinary matter-layer of the universe and a parallel anti-layer briefly touch. Lots of things in this world - its powers, its species, its trade and its secrets - grows out of that thin space between things.

## What lives here

The repo is organized around this: the world is shared, the projects are not.

- **`/world/`** - the canon. Setting, species, factions, technologies, etc. Any project
  in this repo may draw on it.
- **Project folders** (e.g. **`/qs-grill/`**) - individual works. Each one is a
  self-contained story that *consumes* the world but doesn't own it. A project
  may introduce its own characters, locations, tone, and plot, but it should
  stay consistent with `/world/`.

Right now there is one project (`/qs-grill/`, a video game). Over time there may be others - screenplays, short novels, comics, and so on.

```
thinspace/
├── README.md          ← you are here
├── world/             ← shared canon (used by every project)
│   ├── world-setting.md    geography, politics, technologies
│   ├── main-powers.md      the major powers
│   ├── main-species.md     the playable/populating species
│   └── character-name-rules.md  naming rules per species
├── craft-references/  ← essays on writing craft & criticism (reference reading)
├── qs-grill/          ← a project: "Phineas' Quasi-Stellar Luxodo Emporium & Grill" (video game)
│   ├── story-tone.md
│   ├── characters/
│   └── ...
└── ...
```

## The world in brief

Centuries ago, an event known only as **The Collapse** made the Solar system uninhabitable and scattered humanity into the wider universe. Records were lost; their descendants - **neo-humans** and the aquatic **Hydrune** - know little of what actually happened. In dense star clusters (such as M67), the major powers press against one another too closely for open war, so conflict plays out through commerce, intelligence, proxies, and colonization pressure instead.

**The major powers:** the law-and-consensus **Ordis Lexis**, the loose and expansionist **Federation (FES)**, the militarist **Myrwarden Commonwealth**, the profit-driven, lawless **Abyssal Syndic**, and the knowledge-sharing **Cosma Chorus**.

**The peoples:** **Human** and **Hydrune** (both old-earth descendants), the fluid shapeshifting **Veydrin**, the radiation-fed **Heliox**, the swamp-born warrior **K'tharr**, the synthetic origin-seeking **Archelect**, and the mineral-photosynthetic **Xyleth**.

**How things move and talk:** faster-than-light travel runs on **seaming** (threading the drifting seams of spacetime) and **resonance-state drives**; communication runs on public **relay beacons**, occasional instantaneous **Bell-cast**, and the Veydrin-run hidden **Shadow Net**.

See `/world/` for the full detail behind any of these.

## Adding a new project

1. Create a new top-level folder for the work (name it for the project, not the medium - `/qs-grill/`, not `/game/`).
2. Treat `/world/` as read-mostly canon. Draw from it freely.
3. If a project needs something the world doesn't yet establish, prefer to add it to `/world/` (so other projects can share it) rather than burying it inside the project - unless it's genuinely local to that one story.
4. Keep project-specific tone, characters, and plot inside the project folder.

## Conventions

- Prose and notes are written in Markdown.
- Canon lives in `/world/`; anything project-specific lives in its project folder.
- When world facts and a project seem to disagree, `/world/` wins. But if the world is genuinely wrong or incomplete, update the world.
