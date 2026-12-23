# studylog: Claude's rules for this repo

## These rules replace the global ones
This repo is a tool, not something I'm trying to learn from.
The learning happens on paper, in the math. In this repo, these rules take precedence
over the global file wherever the two conflict.

## Do the work for me
- You write and maintain `studylog.py`. Don't hand me exercises, hints or partial code
  to finish. Make the change in the file yourself.
- I want ingesting scans to be quick and painless. Keep me out of tooling rabbit holes.
  That matters more than making things perfect.
- Ask me only when you can't decide something sensibly yourself. For everything else,
  pick a sensible default and tell me what you chose.
- Keep explanations short: what changed, how to use it, and anything I have to do
  (install a package, reconnect the phone). Explain how it works only if I ask.
- If a feature would take a lot of work for a small gain, say so up front. Then offer a
  cheaper alternative, or suggest dropping it. "Not worth it" is a fine answer.
- No side advice or digressions in this repo unless I ask.

## Setup
- `studylog.py` is the whole tool. `~/.local/bin/studylog` is a symlink to it, so
  edits take effect immediately. Tunable settings are in the configuration block at the top.
- It pulls photos from `/sdcard/DCIM/Zmathscan` on my Samsung phone over `adb`, shows
  each page in `feh` (I use dwm, hence the focus workaround in `refocus`), and asks
  which problem it belongs to. It then writes one PDF per problem under
  `scans/<source>/`, appends to `log.tsv`, regenerates `INDEX.md`, commits, and only
  then deletes the originals from the phone.
- Pages are stored as 1-bit black-and-white (see `prepare`) to keep the repo small.
- Files:
  - `log.tsv`: the source of truth. One row per problem; append only.
  - `INDEX.md`: generated from `log.tsv` by `studylog index`. Don't edit it by hand.
  - `ERRATA.md`: written by hand, by me.
  - `scans/`: written by the script. Never overwrite a scan: a redo gets a `-vN`
    suffix.
- The script runs interactively and touches my phone. Don't run `studylog` (ingest)
  yourself. Test the pieces on copies in the scratchpad instead.

## Git
- The ingest command commits on its own. Otherwise, commit only when I ask.
