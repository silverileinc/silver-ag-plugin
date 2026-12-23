# Silverile Plugin for Antigravity

Connects Antigravity to your [Silverile](https://www.silverile.com) workspace via the hosted Silverile MCP server (`https://mcp.silverile.com/mcp`).

## What You Can Do

- **Work & Sprint Tracking:** List assigned stories and defects, summarize the current sprint, inspect burndown/burnup, velocity, commitment reliability, and stalled stories.
- **Story & Defect Management:** Create, update, and assign stories and defects (with preview-before-save confirmation), add implementation remarks, and log time entries.
- **Test Case Workflows:** Generate, list, update, and record test case runs with evidence.
- **Development Context:** Pull a story's or defect's development specification, acceptance criteria, branches, and feature specs directly into your session.

## Bundled Skills

- **`silverile`** — Core Silverile context, authenticated identity checks, preview-before-save rules, and tool selection guidance.
- **`monty`** — Assistant entry point when addressing Monty for assigned work, sprints, stories, defects, test cases, and project planning.
- **`silverile-start`** (alias: `silverile-implement-story`) — Story and defect implementation workflow: loads development specs, feature context, and branches; verifies changes locally; then reports implementation, remarks, and status updates back to Silverile.
- **`silverile-test`** (alias: `silverile-qa-verification`) — QA verification workflow: runs existing reviewed tests against acceptance criteria, records pass/fail/blocked runs with evidence, and files defects for failures.
- **`silverile-plan`** — PentaPetal project map planning: reviews open decisions and suggestions, proposes map changes with preview/approval, and pulls features ready for development.
- **`silverile-sprint-briefing`** — Read-only sprint review and standup briefing combining sprint progress, health metrics, stalled stories, defect metrics, velocity, and commitment reliability.

## Prerequisites

- An active [Silverile](https://www.silverile.com) account with access to at least one project.

## Installation

### From the Antigravity Marketplace

Search for **Silverile** in the Antigravity Plugin Manager and click **Install**.

### From Source (CLI)

```bash
agy plugin install https://github.com/silverileinc/silver-ag-plugin
```

## Authentication

This plugin uses OAuth (`clientId`: `silverile-mcp`) against `https://mcp.silverile.com/mcp`. On first use, Antigravity will prompt you to sign in to your Silverile account. Access is scoped to the projects and permissions of your signed-in account.

## Example Prompts

- *"Show my assigned work in Silverile and start on the top story using its acceptance criteria and test cases"*
- *"Summarize the current sprint: velocity, stalled stories and open defects"*
- *"Generate test cases for my current Silverile story and file a defect for anything that fails"*

## Validation (For Maintainers)

```bash
agy plugin validate --strict .
```

## Links & Support

- **Website:** https://www.silverile.com
- **Support:** https://www.silverile.com/support-sla
- **Privacy Policy:** https://www.silverile.com/privacy
- **Terms of Service:** https://www.silverile.com/customer-agreement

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
python3 scripts/sync_plugins.py --write
python3 scripts/sync_plugins.py --check
```

Generated skill copies should not be edited separately. Authentication,
client IDs, manifests, and release versions remain platform-specific.
<!-- silverile-shared-workflows:end -->
