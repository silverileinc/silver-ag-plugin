---
name: silverile-implement-story
description: "Start development on a Silverile story or defect via the Silverile MCP server"
---

<!-- Generated from silver-claude-plugin; edit the Claude source, then run scripts/sync_plugins.py --write. -->

Start development on the Silverile story or defect the user requested (if no number was given, ask
which story/defect, or offer to fetch "my work" to pick one).

Call `get_documentation` with topic `"start-development"` first and follow the
workflow it returns exactly -- do not skip steps or improvise a different
sequence. That includes: resolving the item (`get_story_for_development` for a
story, `get_defect_for_development` for a defect), confirming scope before writing any code,
kicking off (assign/sprint/status -- each previewed and confirmed
individually; assign the dev and move the story to Development before writing
any code), implementing on a branch, and reporting back with a remark, then
moving the finished story to Testing (dev and QA assigned, preview, then
confirm). A finished story left in Development is not done.

If `get_story_for_development` returns a `specification` section with
`linked: true`, build from that Feature's confirmed description and behaviors
and, after the remark, call `report_implementation` (words and file names only,
never code). If it says `enabled: false` or `linked: false`, skip Specification.
