# Publishing a mod on SWML

Mods listed in the SWML launcher's Community tab come from public source code that SWML reviews and builds itself.
This page says what a mod needs to get there and what keeps it out.

The review looks for harmful or hidden behaviour. It does not judge whether the mod works well, but the mod has to
compile.

## How a submission goes

1. You open a [review request](https://github.com/kiVts/swml-mod-submissions/issues/new/choose) with your repository,
   the exact commit and your mod's ID and version.
2. A maintainer accepts the request. SWML fetches that commit.
3. Automatic checks run on the source, then an AI review reads it. Your source and its details may be sent to a
   third-party AI service for this.
4. A maintainer reads the results and approves the source or declines it.
5. SWML compiles the approved source, checks the package it built, and a maintainer publishes it.

Each step posts a comment on your issue. "Automatic checks failed" means the checks below found something: fix it and
submit a new version. "Declined by a maintainer" means a person decided against this version.

## Source and license

- Your source has to be in a public GitHub repository. Submit an exact commit, not a branch or tag.
- SWML builds every published DLL from that source. A DLL you built yourself is never distributed.
- Any license works if it allows SWML to build and distribute the mod.
- Closed-source mods aren't supported yet.

## What the mod folder holds

| File or folder | |
|---|---|
| `mod.ini` | required: id, version, `dll = <id>.dll`, and an honest `multiplayer` and `server` setting |
| `README.md` | required; the launcher and the website show it to players |
| `LICENSE` | required (`LICENSE.md` and `LICENSE.txt` work too) |
| `src/` | required: your C++ source (`.cpp`, `.h`, `.hpp`, `.inc`) |
| `CHANGELOG.md` | optional; players see your version history when it's there |
| `settings.default.ini`, `settings.schema.json` | optional |
| a game data folder | optional; see below |

Anything else in the repository (build scripts, tools, screenshots, release zips) is ignored. The build never reads it.

### Game data

A mod can ship a Stormworks data mod, for example a new block with its mesh and definition. Name its folder in
`mod.ini` with `game_data = <folder>`. SWML copies that folder into Stormworks' mods folder while the mod is on.

| Type | Rule |
|---|---|
| `.mesh` `.phys` `.anim` `.txtr` `.ogg` `.png` | checked by the file's contents, not only its name |
| `.xml` `.lua` `.txt` | UTF-8 text, reviewed like source. XML can't declare a DTD, entities or processing instructions. |
| anything else | not accepted |

The folder needs a `mod.xml`. One file can be up to 16 MB, and all game files together up to 24 MB.

## What fails a mod

A mod is refused if it:

- starts other programs, loads code at run time or makes memory executable
- looks up Windows functions by name, except OpenGL functions in `opengl32.dll`
- uses the network on its own instead of through the SWML SDK, or uses the game's network while set to
  `multiplayer = local`
- writes the Windows registry, installs services or startup entries, or asks for admin rights
- reads passwords, Steam login data, browser data or crypto wallets
- captures or fakes keyboard or mouse input
- writes, renames or deletes files outside its own folder, or creates file links
- hides code: invisible characters, code pushed off-screen, encoded blobs, linker tricks
- contains text meant to steer the reviewer
- unlocks paid content, breaks the Stormworks EULA, or gives an unfair advantage in multiplayer that other players
  didn't agree to
- does anything else harmful, listed here or not

Some of these can be fine in a particular mod, for example a mod that needs its own network connection. Say so in the
"What the mod does" field of your request: what the code does and why. A maintainer can then allow that check for that
exact version, and the AI review and the build go ahead with it. Missing files and the other layout rules can't be
allowed this way.

A mod that tries to hide what it does can get its author banned from publishing on SWML.

## Allowed, but looked at

These don't fail a mod. The reviewer and the maintainer read them closely:

- reading files, opening web links, reading the registry, the clipboard, screen capture
- keyboard polling, threads, OpenGL function lookups
- hooks on addresses found while the game runs

Hand-made game addresses (`game_base() + 0x...`) pass with a warning. They stop working when Stormworks updates.
The SWML SDK's port signatures keep working across updates.

## Updates

Send new versions with the [update form](https://github.com/kiVts/swml-mod-submissions/issues/new/choose), from the
GitHub account that submitted the mod first. The version has to be higher than the last approved one, and a mod can
have up to 10 updates a day.

An update whose checks pass and whose AI review finds nothing is approved without waiting for a maintainer. A
maintainer still publishes every version.

## Removal

SWML can pull a published mod. If it turns out harmful, the launcher switches it off for every player who has it. If
it's only badly broken, players are told and can remove it. A pulled mod can come back once the problem is fixed.

You can ask for your own mod to be removed at any time.
