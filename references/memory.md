# Author memory

Where the bundle keeps the author's own files, which copy a skill reads, and
where a new one is written. This file owns those rules; skills cite it rather
than restating them.

Contents
- Why a separate folder
- Location order
- Files
- Older files still read
- Chat mode (no disk)
- Keeping memory private

## Why a separate folder

A plugin update replaces the bundle's whole folder. Anything written inside it,
`references/voice-profile.md` included, is gone after the next release. So a
skill never writes the author's files into the bundle; it writes them to the
memory folder below.

## Location order

Memory is the first match of:

1. `./x-memory/` in the current working folder, if it exists;
2. `memory/` inside this bundle, if it exists and the bundle is a git clone
   (`.git` next to it);
3. the `X_MEMORY_DIR` environment variable, when set to an absolute path
   (skipped when empty or still a literal `${...}`);
4. `${CLAUDE_PLUGIN_DATA}/memory`, the plugin's data folder, when the skill
   text shows a real path there (a Claude Code plugin); it survives updates;
5. otherwise `./x-memory/`, or chat mode (below) where there is no disk.

Folders 3 to 5 are created from `memory.example/` on the first write. A task
that reads or writes memory starts by printing `memory: <absolute path>`.

The helper does all of this, with the standard library only:

```bash
python3 "<bundle root>/scripts/memory.py" where --plugin-data "<CLAUDE_PLUGIN_DATA path>"
python3 "<bundle root>/scripts/memory.py" init  --plugin-data "<CLAUDE_PLUGIN_DATA path>"
```

`where` prints the folder, the Voice Profile to read and the path to write;
`init` creates the folder. In Python: `lib.memory.resolve(plugin_data=...)`.

## Files

| File | Holds | Written by | Read by |
|---|---|---|---|
| **voice-profile.md** | the author's Voice & Brand Profile (template: `references/voice-profile.md`) | `x-humanizer --mode profile`, at `lib.memory.profile_target`; the author by hand | every writing skill, and the illustration sub-skill (brand overlay) |
| **story-bank.md** | the author's material: numbers, dated moments, turning points, positions (template: `references/story-bank.md`) | `x-humanizer --mode interview`, at `lib.memory.story_bank_target`; the author by hand | every writing skill, the planner |

Markdown only. `lib/memory.py` also carries the rubric and gold-post helpers
the LinkedIn bundle uses for its judge; no skill in this bundle writes those
files yet.

## Older files still read

A profile or Story Bank filled in place at `references/voice-profile.md` or
`references/story-bank.md` (a git clone, or before this folder existed) keeps
working. A skill reads the first copy marked `filled: yes`: the memory folder's
first, then `references/`, then the same file left behind in an earlier installed
version's folder (Claude Code keeps each version in its own folder) (`lib.memory.voice_profile_path`,
`lib.memory.story_bank_path`). The next refresh writes to the memory
folder, so nothing needs migrating by hand.

## Chat mode (no disk)

claude.ai and the mobile apps without a folder: keep the filled profile and Story Bank
as one file in the project, **x-memory.md**, each under a
`<!-- file: voice-profile.md -->` marker. At the end of a session that
changed it, hand back the whole file and say what changed.

## Keeping memory private

Every memory folder `init` creates gets its own `.gitignore` (`*`), so a
`./x-memory/` created inside your own project stays out of git even though
this bundle's `.gitignore` does not reach there. Delete that file only to keep
memory in a private repo. In this repo `x-memory/` and `memory/` are
gitignored as well. A fork of a public repo is public: never keep memory in a fork.
