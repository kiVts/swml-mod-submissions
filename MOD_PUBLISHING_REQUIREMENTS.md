# Publishing a mod on SWML

Mods listed in the SWML launcher's Community tab come from public source code that SWML reviews and builds itself.
This page explains what you should have, be careful with or not have at all.

The review looks for harmful or hidden or undocumented behavior. It does not judge whether the mod works well, but the mod still has to compile.

This submission path is for C, C++ and Rust mods *only*. If you wish to have a mod published here in another language, reach out to me directly on [Discord](https://discord.gg/bX4RzunsxC) and we'll sort something out.

## How a submission goes

1. You open a [review request](https://github.com/kiVts/swml-mod-submissions/issues/new/choose) with your repository,
   the exact commit and your mod's ID and version.
2. A maintainer accepts the request. SWML fetches that commit.
3. Automatic checks review the source, then an AI review reads it. Your source and its details will be sent to a third-party AI provider with ZDR policy.
4. A maintainer reads the results and approves the source or declines it.
5. SWML compiles the approved source, checks the package it built, and a maintainer publishes it.

## Source and license

- Your source has to be in a public GitHub repository. Submit an exact commit, not a branch or tag.
- SWML builds every published DLL from that source. A DLL you built yourself is never distributed.
- By submitting your mod, you grant SWML a non-exclusive, royalty-free and revocable permission to review, compile, host and distribute the submitted mod through SWML's platforms.
- You retain ownership of your work and may revoke this permission at any time by requesting its removal. Revocation does not affect copies already distributed or rights independently granted under your mod's license.

## What the mod folder holds

| File or folder | |
|---|---|
| `mod.ini` | required: id, version, `dll = <id>.dll`, and an honest `multiplayer` and `server` setting |
| `README.md` | required; the launcher and the website show it to players |
| `LICENSE` | required (`LICENSE.md` and `LICENSE.txt` work too) |
| `src/` | required: your C or C++ source (`.c`, `.cpp`, `.h`, `.hpp`, `.inc`), or your Rust source (`.rs`, starting at `src/lib.rs`; C and C++ files may sit beside it). A third-party library goes in `src/third_party/<name>/` with its license file. |
| `Cargo.toml` | Rust only, optional: which crates from `src/third_party/` your mod uses, and with which features |
| `CHANGELOG.md` | optional; players see your version history when it's there |
| `settings.default.ini`, `settings.schema.json` | optional |
| a game data folder | optional; see below |
| an assets folder | optional: files the DLL reads while it runs (`assets = <folder>` in `mod.ini`): text, scripts, images, sounds, fonts and game formats, up to 16 MB a file and 64 MB in all |

Anything else in the repository (build scripts, tools, screenshots, release zips) is ignored. The build never reads it.

### Rust

Start from the [Rust template](https://github.com/kiVts/swml-rust-template): it has the `swml` crate, and it builds your mod the way SWML does.
A Rust mod may do what a C++ mod may, and the same rules below apply. A few things work differently:

- The standard library is available, except networking (`std::net`), starting programs, file links, file permissions and changing the current folder.
- SWML compiles with the Rust compiler alone. Cargo doesn't run and nothing is downloaded, so copy each crate you use into `src/third_party/<name>/`
  with its `Cargo.toml` and license, and the crates it needs too.
- Build scripts don't run, and crates with procedural macros don't work.
- C and C++ files in `src/` are compiled into the mod too, and follow the C++ rules.
- No inline assembly, `include_bytes!` or `env!`. Pictures and other data go in the assets folder.
- A hook's address and its function are written out once, in the same file.

### Game data

A mod can ship a Stormworks data mod, for example a new block with its mesh and definition. Name its folder in
`mod.ini` with `game_data = <folder>`. SWML copies that folder into Stormworks' mods folder while the mod is on.

| Type | Rule |
|---|---|
| `.mesh` `.phys` `.anim` `.txtr` `.ogg` `.png` | checked by the file's contents, not only its name |
| `.xml` `.lua` `.txt` `.glslv` `.glslf` `.glslh` | UTF-8 text, reviewed like source. The `.glsl` files are shaders. XML can't declare a DTD, entities or processing instructions. |
| `.bin` | a component mod from the game's `sdk/component_mod_compiler.com`, in `data/components/`. The whole file is read: its definition follows the XML rule and its meshes and sounds are checked by contents. |
| anything else | not accepted |

The folder needs a `mod.xml`. One file can be up to 32 MB, and all game files together up to 64 MB.

## What fails a mod

A mod is refused if it:

- starts other programs, loads code at run time or makes memory executable (an embedded script interpreter such as
  Lua or QuickJS is fine when every script it runs is a readable file in the repository)
- runs precompiled script bytecode instead of readable scripts
- looks up Windows functions by name, except OpenGL functions in `opengl32.dll`
- uses the network on its own instead of through the SWML SDK, or uses the game's network while set to
  `multiplayer = local`
- writes the Windows registry, installs services or startup entries, or asks for admin rights
- reads sensitive information, e.g. passwords, Steam login data, browser data or other personal data.
- captures or fakes keyboard or mouse input
- writes, renames or deletes files outside its own folder, or creates file links (in Rust, ask for that folder with `swml::mod_dir()`)
- hides code: invisible characters, code pushed off-screen, encoded blobs, linker tricks
- contains prompt injection or tries to steer or interfere with the review process
- unlocks paid content, breaks the Stormworks EULA, or gives an unfair advantage in multiplayer that other players
  didn't agree to
- does anything else harmful, listed here or not

If a mod was found to be intentionally malicious or have hidden behavior, the author may be prohibited from interacting with SWML platform. If you have legitimate reason to have any of those behaviors (within sensible reason), document it extensively in the "What the mod does" field of your request, and a maintainer can allow that check for that version. Missing files and `mod.ini` problems can't be allowed this way.

## Sensitive operations

While those won't outright stop the review, these are still sensitive and will be scrutinized. 

- reading files, opening web links, reading the registry, the clipboard, screen capture
- keyboard polling, threads, OpenGL function lookups, subclassing the game window
- embedded script interpreters, functions the DLL exports, third-party libraries in `src/third_party/`
- hooks on addresses found while the game runs

Hand-made addresses that are hardcoded to the current version (`game_base() + 0x...`) will cause the reviewer to issue a warning, but otherwise are allowed. They stop working when Stormworks updates, and the SWML SDK port signatures allow features to be more resilient to updates.
 
## Updates

Send new versions with the [update form](https://github.com/kiVts/swml-mod-submissions/issues/new/choose), from the
GitHub account that submitted the mod first. The version has to be higher than the last approved one, and a mod can
have up to 10 updates a day.

An update of a C or C++ mod whose checks pass and whose AI review finds nothing is approved without waiting for a maintainer. A
maintainer still publishes every version.

## Removal

If a severe vulnerability or malicious behavior was found in the code, your mod may have its distribution revoked and players notified. If applicable, the distribution may be reinstated once the issue is resolved.

You retain your right to request your mod to be pulled from SWML platforms and distributions
