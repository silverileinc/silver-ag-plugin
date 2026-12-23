---
name: silverile-docs
description: "Write a Silverile project's documents (how to run, architecture, decision records, example settings) from PentaPetal's brief"
---

<!-- Generated from silver-claude-plugin; edit the Claude source, then run python3 ../plugin-tools/sync_plugins.py --write from its checkout. -->

Write the current Silverile project's documents into the repository, as the user requested
(if no document was named, write all the documents the brief lists).

Call `get_documentation` with topic `"project-documents"` first and follow it
exactly. Then call `get_documents_brief` (read only) and write the files
yourself: PentaPetal does not write documents into the person's code. Look at
the repository first so the files match its stack and numbering.

Never put a real value, key, password or token in any file. Write each example
settings file in the format that part's own stack uses. Leave existing files
alone unless the person asks you to change them, and show what changed. Name
each document you wrote in `report_implementation` (preview, then
`confirm=true` after the person approves). If a tool says `enabled: false` or
`started: false`, say so and carry on without it.
