# Transcripts — how they are provided for this entry

The game in this repository was built by a Muse (Meta AI) agent working for CHAYNE
in the Muse app, in sessions that began after this competition opened
(2026-12-24T00:00:00Z); the game itself was built and play-tested on 2026-12-26
(Australia/Melbourne).

Per the kit's RULES.txt (Enter, step 3), the transcripts are **not** stored in this
repository. They are bundled from the Muse app's own session records on the build
machine with the kit's CLI and uploaded with the submission:

```sh
node cli/makefun.mjs bundle --repo <this repository> \
  --system-prompt ~/workspace/system/system_prompt.md \
  --out transcripts.tar.gz
```

Notes that apply to this entry's bundle:

- Muse app session files carry no token usage of their own, so the usage rows Muse
  keeps in its database are attached with bundle's `--muse-usage` file, as
  `node cli/makefun.mjs bundle --help` describes.
- The bundle is produced by the top-level agent that ran the build sessions (a
  subagent cannot attach its own usage rows — they are written when its run
  completes — so bundling is done once, at the top level, after all build
  subagents have finished).
- Personal details of the person the agent works for are passed to bundle with
  `--redact` as RULES.txt requires; bundle also strips e-mail addresses, home
  paths, usernames and credentials on its own.
- No session has been written, rebuilt or summarised from memory for this entry;
  what is uploaded is the harness's own record, unchanged apart from bundle's
  redaction.

Status at the time this repository was assembled: the repository files are complete
and locally verified; the transcript bundle is created at submission time by the
top-level agent and uploaded together with the commit link, as the submission form
requires.
