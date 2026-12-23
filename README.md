<p align="center">
  <img src="docs/icon.svg" width="88" height="88" alt="MP3 Librarian icon: a white music note on a teal-to-blue rounded square">
</p>

<h1 align="center">MP3 Librarian</h1>

<p align="center">
  Tidy your entire MP3 library: correct metadata, real album art, organized folders.
</p>

<p align="center">
  <a href="https://hertn.github.io/mp3-librarian/"><img src="https://img.shields.io/badge/website-open-2ea44f?style=flat&amp;labelColor=15181e" alt="Website"></a>
  <a href="https://github.com/hertn/mp3-librarian/blob/main/CHANGELOG.md"><img src="https://img.shields.io/github/v/tag/hertn/mp3-librarian?sort=semver&amp;style=flat&amp;labelColor=15181e&amp;color=2b6cb0&amp;label=version" alt="Latest version"></a>
  <img src="https://img.shields.io/badge/platform-macOS-2b6cb0?style=flat&amp;labelColor=15181e" alt="Platform: macOS">
  <img src="https://img.shields.io/badge/agent-skill-2b6cb0?style=flat&amp;labelColor=15181e" alt="Agent skill">
  <a href="https://github.com/hertn/mp3-librarian/blob/main/LICENSE"><img src="https://img.shields.io/github/license/hertn/mp3-librarian?style=flat&amp;labelColor=15181e&amp;color=blue" alt="License"></a>
  <a href="https://ko-fi.com/hertn"><img src="https://img.shields.io/badge/support-%E2%9D%A4%20Ko--fi-ff5e5b?style=flat&amp;labelColor=15181e&amp;logo=kofi&amp;logoColor=white" alt="Support on Ko-fi"></a>
</p>

Point it at years of messy downloads and it does the hard work for you: fills in missing tags, fixes genres, years and track numbers, swaps blurry covers for real album art, merges albums that show up twice, sorts everything into clean folders, and more. Your Apple Music playlists get organized too, subscription songs included. It is an agent skill that runs on a Mac
and works through Music.app.

AI agents are good at writing JXA and AppleScript for Music.app: retagging albums, rebuilding
playlists, moving thousands of MP3s into a clean folder layout. Music.app is less forgiving than it
looks. It can **silently stop saving** while still answering every script, and a force-quit then
rolls the library back hours. This skill gives the agent the safety rules, the hard-won facts, a
restore recipe and nine small scripts, so a big cleanup doesn't end with a lost library.

It comes from a real reorganisation of a 14,000-song library, including the evening it went wrong
and the snapshot that brought it all back.

## Install

Pick one way. With two installs the skill shows up twice.

### With the skills CLI

```bash
npx skills add hertn/mp3-librarian
```

This works for Claude Code, Codex, Cursor and the other agents the [skills CLI](https://skills.sh)
supports. Add `-g` to install it for your user instead of one project.

### Claude Code plugin

```bash
claude plugin install mp3-librarian --marketplace hertn/mp3-librarian
```

Installed this way, the command is `/mp3-librarian:mp3-librarian`.

### Claude Code, by hand

```bash
git clone https://github.com/hertn/mp3-librarian.git ~/.claude/skills/mp3-librarian
```

The skill loads by itself before any bulk Music.app change, and is also available as
`/mp3-librarian`.

### Other agents

Point your rules file (`AGENTS.md`, `.cursorrules`, `GEMINI.md` or similar) at `SKILL.md`, and tell
the agent to follow it before scripting Music.app.

## Updating

What changed in each version is in the [changelog](CHANGELOG.md).

**Skills CLI:** `check` shows whether there is a new version, `update` installs it. Add `-g` to
`update` if you installed with `-g`.

```bash
npx skills check
npx skills update mp3-librarian
```

**Claude Code plugin:** turn on auto-update once, in `/plugin` > **Marketplaces** >
**mp3-librarian**. Or update by hand with both commands, in this order, then restart Claude Code:

```bash
claude plugin marketplace update mp3-librarian
claude plugin update mp3-librarian@mp3-librarian
```

`claude plugin list` shows the version you have.

**By hand:**

```bash
git -C ~/.claude/skills/mp3-librarian pull
```

With the skills CLI or by hand, your version is the top entry of `CHANGELOG.md` in the skill's folder.

## Use it

You don't need a special command. The skill switches on by itself when you ask your agent to change
your Music library or MP3 folder. In Claude Code you can also type `/mp3-librarian`.

Things you can say:

- *"Clean up my music library"* or *"Organise my MP3 folder"*
- *"Rename my MP3s so the file names match the songs"*
- *"Fix the genres in Apple Music"* or *"Fix the years on my albums"*
- *"Find album art for everything that has no cover"*
- *"This album shows up twice in Music. Fix it."*
- *"Find and remove duplicate songs"*
- *"Retag these compilations and fix the track numbers"*
- *"Put my playlists into folders by genre"*
- *"Finder shows old playlists when I sync my iPhone. Why?"*
- *"Music won't quit. Is it safe to force-quit?"*
- *"Is this 'VA - Summer Hits (2022)' folder a real album or a saved playlist?"*

## What happens when it runs

For a full cleanup the agent works in this order, one step at a time, and asks before it deletes
anything:

1. **Snapshot** the whole library (tags, file locations, playlists, folders) so every change can be
   undone, and keep an undo file for every batch.
2. **Albums:** checks which folders are real albums and which are download packs or saved playlists.
   Songs from a pack get their real album; the pack becomes a playlist.
3. **Tags:** fixes titles, artists, albums and track numbers.
4. **Years:** sets the first release year (only ever moves a year earlier).
5. **Genres:** one genre per song from one fixed list, looked up per artist or album.
6. **Album art:** finds the real cover and embeds it in each file.
7. **Duplicates:** removes only true duplicates: same song **and** same recording. Live versions and
   remasters stay.
8. **Files:** renames and moves the files into the layout below and points Music at the new paths.
9. **Albums shown twice:** fixes albums Music splits into two tiles.
10. **Playlists:** checks every playlist and also saves it as an `.m3u8` file next to the music.
11. **Checks** that no song is missing its file, the playlists are right, and Music actually saved.

If you already have your own folder layout or naming, tell the agent and it keeps yours.

## Folder layout and file names

```text
MP3/
├── Rock/
│   ├── Goo Goo Dolls/
│   │   ├── Dizzy Up the Girl (1998)/
│   │   │   ├── 02 - Slide.mp3
│   │   │   └── 11 - Iris.mp3
│   │   └── Goo Goo Dolls - Name.mp3                   a single, or a song from an album you have only a few songs of
│   └── Various Artists/
│       └── Britpop Anthems (1997)/
│           └── 01 - Blur - Song 2.mp3                 on compilations the file name includes the artist
├── Playlists/
│   └── Road Trip.m3u8                                 a playlist file that other music players can open too
└── _Not in Apple Music/                               music files that aren't in your Apple Music library
```

- An album gets its own folder, `Genre / Artist / Album (Year) / 01 - Title.mp3`, when you have
  more than half of its songs. On a set of two CDs, the first song of CD 2 is `2-01 - Title.mp3`.
- Singles, and songs from albums you have half or fewer of, go straight into the artist folder as
  `Artist - Title.mp3`.
- File names always match the tags. If a tag gets fixed, the file is renamed too.
- Characters that FAT and exFAT drives refuse (`/ \ : * ? " < > |`) are replaced. Accents stay.
- Songs bought in the iTunes Store stay where Music keeps them.

## Where metadata and album art come from

| Source | Used for |
|---|---|
| [Deezer API](https://developers.deezer.com/api) | albums, tracklists, track numbers, covers (no key needed) |
| [iTunes Search API](https://performance-partners.apple.com/search-api) | first release years, album names, covers (no key) |
| [Discogs API](https://www.discogs.com/developers) | genres and styles, rare and regional releases, covers (free token) |
| [MusicBrainz](https://musicbrainz.org/doc/MusicBrainz_API) | genres only (its titles are often wrong for tagging) |
| [Cover Art Archive](https://coverartarchive.org/) | covers by MusicBrainz release |
| Local record-shop sites | regional releases the databases don't have (you suggest one) |

- Matches need the artist **and** the title to agree, with accents and case ignored.
- Covers are tried in the order Deezer, Cover Art Archive, iTunes, Discogs. Songs that already have the
  same picture are skipped, and the agent looks at each replacement before applying it.
- Songs with no cover anywhere get one placeholder image that you choose. Nothing is made up.

## What it covers

1. **Safety rules:** snapshot before every big change; check that `Library.musicdb` was actually
   saved; never force-quit a Music that has stopped saving without a fresh snapshot; never re-point
   files in bulk with `set location` (it crashed Music's saving); one job at a time with bounded
   waits.
2. **Facts that are not obvious:** empty playlists throw `-1728`; folders can share a name with a
   playlist; scripts cannot move a playlist out of a folder; playlist deletes can report `-1708`
   and still work; tags come back in NFD Unicode; Finder's device sync reads only the saved
   library; leave Store purchases alone.
3. **Restore from a snapshot:** rebuild tracks, tags, playlists and folders in a safe order, then
   prove the result with a clean quit and a diff.
4. **Organising workflow:** the step order above, the folder layout, metadata and cover sources,
   genre and duplicate rules, and the fix for albums Music shows twice.
5. **Real album or download folder:** check against Deezer, iTunes Search and Discogs before
   turning a folder into an album.

## What's inside

```text
mp3-librarian/
├── SKILL.md                    # The skill: safety rules, facts, restore recipe, organising workflow
├── CHANGELOG.md                # What changed in each version
├── .claude-plugin/             # Plugin files for Claude Code, with the version number
└── scripts/
    ├── snapshot.js             # Full library snapshot: tracks, tags, locations, playlists, folders
    ├── check_saved.sh          # When Music last saved its library
    ├── rebuild_playlist.js     # Set a playlist to exactly these songs, in order, and check it
    ├── folders.applescript     # Make folders and move playlists into them
    ├── apply_tags.js           # Write tag changes by persistent ID, and check each one landed
    ├── find_covers.py          # Find a cover per album (Deezer, Cover Art Archive, iTunes, Discogs)
    ├── set_artwork.applescript # Embed those covers in the songs
    ├── plan_layout.py          # Plan the folder layout and file names (moves nothing)
    └── regroup.js              # Fix an album that Music shows twice
```

```bash
osascript -l JavaScript scripts/snapshot.js ~/music-snapshot.json
sh scripts/check_saved.sh
osascript -l JavaScript scripts/rebuild_playlist.js "Road Trip" ids.json
osascript scripts/folders.applescript folders.tsv    # lines: folder<TAB>playlist
osascript -l JavaScript scripts/apply_tags.js changes.json    # [[persistentID, {"genre": "Britpop"}], ...]
uv run --with pillow --with mutagen scripts/find_covers.py ~/music-snapshot.json covers/
osascript scripts/set_artwork.applescript covers/art.tsv covers/ art-log.txt
python3 scripts/plan_layout.py ~/music-snapshot.json /Volumes/Music/MP3 plan.json
osascript -l JavaScript scripts/regroup.js progress.txt "Back to Black"
```

Scripts that control Music ask for macOS Automation permission the first time.

## Limits

- Written for Music.app on macOS with a local library (files on disk).
- Streamed Apple Music songs (subscription) can be put in playlists, but their metadata and covers
  can't be fixed and they have no files to move.
- Smart playlists can't be created or edited by script; they can only be moved into folders.
- Always test on a copy, or with a snapshot ready.

## Support

MP3 Librarian is free and open source. If it saved your library, you can
[buy me a coffee on Ko-fi](https://ko-fi.com/hertn).

## License

MIT. Not affiliated with or endorsed by Apple. Apple Music and Music.app are trademarks of Apple Inc.
