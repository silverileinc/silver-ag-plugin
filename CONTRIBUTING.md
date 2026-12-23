# Maintaining the Silverile Antigravity plugin

From this plugin's directory, validate and try the local checkout:

```bash
agy plugin validate --strict .
agy plugin install .
agy plugin list
```

See [MARKETPLACE.md](MARKETPLACE.md) for submission details, OAuth checks,
smoke tests, and release packaging.

<!-- silverile-shared-workflows:start -->
## Shared Silverile workflows

Shared guidance is generated from `silver-claude-plugin`: Monty context,
development, QA verification, sprint briefings, PentaPetal planning, and
project documents (the agent writes them from `get_documents_brief`).
The `silverile-sprint-briefing` skill produces read-only sprint/project
summaries. Resolve signed-in identity from `authenticated_user` or
`validate_connection`; never infer it from assignees or prior sessions.
Development calls
`get_documentation("start-development")` first; QA calls
`get_documentation("start-testing")`; planning calls
`get_documentation("plan-with-claude")`; documents call
`get_documentation("project-documents")`. The plan topic name is shared by
all clients despite its historical name. Apply returned guidance within
the packaged execution boundaries and the user-authorized task. QA uses
existing reviewed tests; missing dependencies are reported as blocked.

Map changes preview before confirmation. Pull features with `get_ready_for_dev`;
do not promise push notifications. Report implementation as a claim; linked
passing test runs provide verification. Never send source code or diffs in
`report_implementation`. Code implementation and QA require codebase access.

The `silverile` skill supplies shared context; `silverile-start`,
`silverile-test`, `silverile-plan`, and `silverile-docs` are workflow shortcuts. Existing
implementation and QA skill names remain supported as aliases.

Maintainers: after editing Claude guidance, run from `silver-claude-plugin`:

```bash
python3 ../plugin-tools/sync_plugins.py --write
python3 ../plugin-tools/sync_plugins.py --check
```

Generated skill copies should not be edited separately. Authentication,
client IDs, manifests, and release versions remain platform-specific.
<!-- silverile-shared-workflows:end -->
