# Antigravity Marketplace preparation

Release candidate: **Silverile 1.0.2**. Checked on **2026-12-23 UTC**.
Prepared locally; not submitted or published.

## Remaining release requirements

1. Complete the local and Remote Agents smoke tests below. CLI validation and
   callback acceptance alone do not verify authenticated tool use.
2. Supply the submitter email, primary technical contact name, and primary
   contact email for the partner intake form.
3. Review the candidate, commit and push the release files, and make the tested
   revision available in the public repository before submitting its URL.
4. An authorized company representative must review and accept the form's
   company commitments and submit the form.

## Verified preparation

- Antigravity CLI 1.5.20: `agy plugin validate --strict --json .` passed
  with an empty findings list: nine skills, one rule, and one MCP server.
- Shared workflow synchronization: ten managed files checked, zero out of
  sync. `git diff --check` passed.
- The prepared ZIP contains 15 files. Its contents match the candidate files;
  extraction and strict validation passed with an empty findings list and the
  same component counts.
- The public repository `https://github.com/silverileinc/silver-ag-plugin`
  returned HTTP 200 without credentials.
- The bundled logo is a 192 x 192 PNG with an alpha channel.
- Required listing fields, README, logo, and the Apache 2.0 license are present.
- `https://mcp.silverile.com/.well-known/oauth-protected-resource` returned
  HTTP 200 and advertised `https://secure.silverile.com/realms/prod` as its
  authorization server.
- Unauthenticated authorization requests using `prompt=none` and the configured
  client ID returned HTTP 302 with `login_required` directed to the accepted
  callbacks: `https://antigravity.google/oauth-callback` (local) and
  `https://antigravity.google.com/oauth/callback` (Remote Agents). The Remote
  Agents callback was rechecked successfully after the administrator added it
  to the production client. The earlier `Invalid parameter: redirect_uri`
  blocker is resolved. No user credentials or tokens were used; authenticated
  sign-in remains untested.
- The plugin bundles no lifecycle hooks, executable installers, or sidecars.
  `rules/AGENTS.md` keeps remote workflow guidance subordinate to the user's
  task, local customizations, and Antigravity permissions, and scopes data
  sharing to requested Silverile actions.

## Partner intake draft

Use the official [Antigravity Plugin Interest Form](https://forms.gle/2EX5RFYPoJe1UgxR9)
linked from Google's [publishing guide](https://antigravity.google/docs/build-plugins/#publish-to-the-antigravity-marketplace).

| Form field | Prepared value |
| --- | --- |
| Email | Needed from submitter |
| Company Name | Silverile Inc. |
| Company Primary Website (Domain) | https://www.silverile.com |
| Primary Contact Name | Needed from submitter |
| Primary Contact Email | Needed from submitter |
| Public-facing support | support@silverile.com; https://www.silverile.com/support-sla |
| Plugin Description | Manage Silverile stories, sprints, defects, test cases, and PentaPetal project maps with Monty. Guide development and QA using acceptance criteria. |
| Documentation URL | https://github.com/silverileinc/silver-ag-plugin#readme (push the tested candidate first) |
| Company commitments | Authorized representative must review and accept in the form |

The commitments cover scoped data sharing, respecting local customizations,
and explicit permission and visibility for host changes and tool actions.

Additional release details:

- Plugin identifier: `silverile`
- Display name: Silverile
- Repository: https://github.com/silverileinc/silver-ag-plugin
- MCP endpoint: https://mcp.silverile.com/mcp
- OAuth client ID: `silverile-mcp`
- Privacy: https://www.silverile.com/privacy
- Terms: https://www.silverile.com/customer-agreement
- License: Apache-2.0 (plugin files; hosted service terms are linked above)

## Smoke test before submission

Use a designated Silverile test project. Run commands from this plugin's root:

```bash
agy plugin validate --strict .
agy plugin validate --strict --json .
agy plugin install .
agy plugin list --json
```

1. Confirm Silverile 1.0.2 is installed with nine skills, one rule, and one MCP
   server. Inspect the bundled README and logo in light and dark themes.
2. Sign in through Silverile's connection controls in **Plugins > Installed**.
   Ask to validate the connection; confirm the authenticated identity.
3. List projects and assigned work. Select a project explicitly if needed;
   confirm returned work belongs to that project and user.
4. Run `/silverile-sprint-briefing` and verify it reads sprint information
   without changing any work items.
5. In the test project, request a story update preview. Decline it and verify
   nothing changed. Then approve a harmless update and verify only that
   approved change was saved.
6. Disconnect and reconnect through Antigravity's controls. Confirm sign-in
   and a read-only tool call succeed again.
7. Repeat sign-in and a read-only tool call in Remote Agents. Its exact callback
   is now accepted by Keycloak. Record the client versions and observed results.

Do not mark these checks passed until performed. Authentication and functional
smoke tests are still pending.

## Create the release bundle

After validation, run from this plugin's root:

```bash
zip -r silverile-antigravity-1.0.2.zip \
  plugin.json mcp_config.json README.md LICENSE assets skills rules \
  -x '*/.DS_Store' '*/Thumbs.db'
```

The archive places `plugin.json` at its root and excludes Git metadata and the
maintainer guides (`CONTRIBUTING.md` and `MARKETPLACE.md`). ZIP files are ignored
by Git. Extract the archive
to a temporary directory and run `agy plugin validate --strict` on that
directory before distributing it. Rebuild the bundle after any release edit.

After Marketplace publication, update README installation instructions. Use the
partner catalog install command only once the listing is live:

```bash
agy plugin install silverile@antigravity-plugins-partners
```
