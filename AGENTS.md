# Agent Instructions

This repo tracks the owner's Dungeons & Dragons worlds. Read this file before making any change.

## The worlds

- `worlds/vpl/` is the Vassalboro Public Library game. Its continent is Faerun. The setting started from Forgotten Realms but has grown into its own thing, so published canon is only a starting point. Treat what is written in this repo as the truth, and record places where it diverges from canon.
- `worlds/kee/` is Keenan's Tuesday game. Its continents are Sead, Xianhua, and Berksheland. Berksheland is a sub-game of the main Sead game: a winter adventure on a different continent in the same world. It shares the world's lore, so keep it in `worlds/kee/` rather than treating it as a separate world. Keep track of which game a session belongs to.

Each world is a distinct game played with different people. Never mix characters, places, factions, items, or events between worlds. If a request is ambiguous about which world it concerns, ask.

## Layout

```
worlds/<world>/
├── README.md
├── characters/
│   ├── pcs/                        # player characters
│   └── npcs/                       # non-player characters
├── sessions/
├── factions/
├── items/
├── ships/
├── creatures/                      # homebrew creatures and species
├── gods/                           # pantheon, one file per god (kee only so far)
├── species/                        # species available in the world (kee only so far)
└── continents/<continent>/
    ├── README.md
    ├── locations/                  # points of interest outside cities
    └── cities/<city>/
        ├── README.md
        └── locations/              # shops, taverns, points of interest
```

## Conventions

- **Overviews:** every folder's overview is a `README.md`.
- **Names:** lowercase kebab-case slugs for every file and folder (`old-mill-tavern.md`, `port-vale/`).
- **Character detail lives in one place:** `worlds/<world>/characters/pcs/<slug>.md` (player characters) and `worlds/<world>/characters/npcs/<slug>.md` (non-player characters) hold all detailed character information. A location file lists the characters found there with a one-line blurb and a relative link to the character file. Do not duplicate character detail in locations.
- **This is a public repo:** never record real player names or anything that could identify the people at the table. Refer to player characters by character name only. Pasted notes may map players to characters, or mention who attended, swapped characters, or stopped coming. Use the character names only and leave out everything about the players.
- **Sessions:** named `session-YYYY-MM-DD-dmN.md` by the date played and the DM who ran it. DMs are identified only by opaque codes (`dm1`, `dm2`, `dm3`, and so on). Never record which person a code belongs to, and never use initials or names. The owner keeps that mapping outside the repo, so ask the owner whose session is whose in each new chat. When a new DM comes up, ask, then give them the next unused code. All sessions recorded so far are `dm1`.
- **Unknowns:** when something is not recorded, write "not recorded" instead of guessing. Keep open questions visible. Character and place spellings sometimes vary between sessions (for example Ziri and Zuri). Keep every variant, note it in the file, and watch for more in future notes instead of picking one yourself.
- **Links:** use relative links between files, for example `../../../../../characters/npcs/mara-voss.md` from a city location file. Keep slugs short, since links get long at this depth.
- **Cities** are folders (`cities/<slug>/README.md` plus `cities/<slug>/locations/`). **Locations** are single files unless they need to grow into a folder.
- **Empty folders** hold a `.gitkeep`. Delete it once real content is added.

## Working rules

- Do not invent lore, characters, or rules and present them as established. When filling a gap, ask the owner or mark the text clearly as a proposal.
- Preserve the owner's wording and decisions when editing existing files.
- Do not create new top-level folders or restructure the layout without asking.
- When the owner pastes session notes, follow [skills/session-intake/SKILL.md](skills/session-intake/SKILL.md). Never write files before the owner has approved the plan.
- When generating a magic item that needs a value, follow [skills/magic-item-pricing/SKILL.md](skills/magic-item-pricing/SKILL.md).
- Reusable agent skills go in `skills/`. Add them only when the owner asks, and list each in `skills/README.md`.
