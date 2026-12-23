# Changelog

The version number lives in `.claude-plugin/plugin.json`. Raise it with every release; without that,
plugin users don't get the update.

## 1.3.1 (2026-12-23)

- Fixed: the speed advice named the wrong ID for fast tag edits. `track id N` needs the track's `id`,
  not its `database ID`.
- Big tag jobs: the agent now estimates the time and tells you before it starts, and leaves optional
  repairs out unless you ask.
- Background watchers and loops are stopped when a job ends.

## 1.3.0 (2026-12-23)

- Versions and updates: MP3 Librarian can now be installed as a Claude Code plugin, and the README
  says how to update each kind of install.
- Fixed: `npx skills add` skipped the skill, because its description wasn't valid YAML.

## 1.2.0 (2026-12-20)

- Renamed from Apple Music Scripting to MP3 Librarian, with a website.
- Playlists cover Apple Music subscription songs too.

## 1.1.0 (2026-12-05)

- Organising workflow, folder layout and file names, metadata and album art sources.
- New scripts: `apply_tags.js`, `find_covers.py`, `set_artwork.applescript`, `plan_layout.py`,
  `regroup.js`.

## 1.0.0 (2026-12-04)

- First release: safety rules, facts, restore recipe and four scripts.
