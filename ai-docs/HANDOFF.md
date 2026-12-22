# Handoff

Last updated 2026-12-22.

## State

- v0.1.0: five skills (studio, project, checks, cloud, workflow), two scripts with 10 passing tests, CI on three operating systems plus a real-toolchain job, a size budget, and a release workflow.
- Research basis: a four-track pass on 2026-10-10, distilled into each skill's RESEARCH.md.
- v0.1.1 (2026-10-10): the studio skill's first live probe (server runs, 0 tools until a Studio with a place attaches) and the README banner.
- Wiki live at https://github.com/m4bwav/roblox-agent/wiki (10 pages, verified against v0.1.1); how to update it: [notes/2026-10-10-wiki-run/2026-10-10-github-wiki.md](notes/2026-10-10-wiki-run/2026-10-10-github-wiki.md).
- Eval runs: action and outcome cases for all five skills passed once each (T-20261010-2 in each TESTS.md).

- v0.1.2 (2026-10-11): `--defs` missing file is a usage error, `rbx_cloud.py` help text, narrower project description. Wiki updated for it the same day (wiki note, "Update for 0.1.2").
- v0.1.3 (2026-10-11): roblox-agent-studio SKILL.md trimmed back to green. 0.1.4 to 0.1.6: live Open Cloud findings, listing files, learnings and 3D-model guidance; released as v0.1.6 on 2026-10-18.
- 0.1.7 (2026-10-23, not tagged): roblox-agent-workflow Step 1 and `references/game-design.md` (design before code, playtest protocol); evals T-20261023-1 in its TESTS.md. Tagging waits for the owner.
- Up to 0.1.13 (2026-12-21): refreshes and the 0.1.8 to 0.1.13 releases; each skill's CHANGELOG.md says what changed. On 2026-12-22 roblox-agent-studio and roblox-agent-cloud were refreshed again (C-20261222-1 in each), not released yet.
- Cost rule: the maintainer pays Roblox nothing. Studio, Open Cloud keys and Luau Execution are free; every owed run must stay on that path.
- The next session's prompt is kept in the owner's private notes, outside the repository.

## Owed

1. Live Studio test done 2026-10-11 (T-20261011-1 stdio probe, T-20261011-2 native tools): connection, `multi_edit` with read-back, playtest loop; the 0.741 sandbox did not show in Edit, Server or Client on 0.742. The refresh found staff rolled it back on 2026-10-02 (R-20261011-3). Left: macOS, and the new eval case outcome-2.
2. Done 2026-10-11 (T-20261011-1 in roblox-agent-cloud): run, Saved publish and Jest 3.20.1 all passed against a real test place. The wiki still describes 0.1.2 (read 2026-12-22) and owes an update to the current version.
3. Run the eval suites three times per case (the first pass ran fewer; see each TESTS.md).
4. Re-check whether `/plugin` in Claude Code finds Roblox's "Roblox Studio" plugin (open question in roblox-agent-studio). In neither of Anthropic's two catalogs on 2026-12-22.
5. The hourly limit on Luau task creation is real (R-20261222-1 in roblox-agent-cloud). The probe of 2026-10-11 passed because it ran five days after a fix that did not last. `rbx_cloud.py` now reports the wait. Left: whether Roblox means to keep it (DevForum 4890044).
6. Listings (2026-10-13, [notes/2026-10-13-listings.md](notes/2026-10-13-listings.md)): awesome-copilot #5063 waits for a maintainer; Cursor and the DevForum post need the owner signed in; the Claude directory is held back until his earlier submissions clear review.
7. Move `rbx_cloud.py publish` to the Assets API. The recipe is in R-20261222-2 of roblox-agent-cloud; it needs a live key and a Saved upload to the test place.
8. Run the eval suites of roblox-agent-cloud and roblox-agent-studio: both descriptions changed on 2026-12-22, and four cases have never run (trigger-3 and outcome-429-wait; trigger-3 and outcome-start-page).
9. roblox-agent-studio's SKILL.md is yellow (3,190 tokens). Move a section to its reference before it grows further.
10. roblox-agent-project names `rojo upload`: add that it publishes live unless `--skip-publish` is given, and uses the login cookie without `--api-key` (R-20261222-2 of roblox-agent-cloud).

Related: [INDEX.md](INDEX.md)
