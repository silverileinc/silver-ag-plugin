# Silverile for Antigravity

Bring your team's project context into Antigravity with Monty, the Silverile assistant. Pick up assigned work, build from agreed requirements, check the results, and report progress back to your team from the same conversation.

## What is Silverile?

[Silverile](https://www.silverile.com) is an AI-native agile platform that connects project planning with the tools where developers build software. It brings together stories, acceptance criteria, sprints, defects, test cases, and delivery metrics so developers, QA, and project managers can work from shared project context.

PentaPetal, Silverile's visual project map, organizes features, expected behaviors, and decisions before they move into development. Monty helps you work with that information in plain language.

## How this plugin helps

The plugin brings your Silverile requirements and sprint information into Antigravity, so you can work with your team’s latest information without copying it between tools.

- **Find your next task.** See your assigned stories and defects, along with their requirements, acceptance criteria, and test cases.
- **Build from agreed requirements.** Ask Antigravity to work on a story or fix a defect, then share implementation notes and progress updates with your team.
- **Check what was built.** Review changes against acceptance criteria, run the tests available in your project, and record results or report defects.
- **Prepare for standups and sprint reviews.** Get a summary of progress, stalled work, and open defects so you know what needs attention.
- **Move plans forward.** Review decisions and suggestions on the PentaPetal map, pick up features ready to build, and write project documentation from the plan.

You review proposed changes to stories, defects, and project plans before they are saved.

## What you need

- Antigravity.
- A Silverile account with access to a project.

To develop or test code, open the relevant codebase in Antigravity and have its test tools available.

## Install

Silverile is available for Antigravity from its [official GitHub repository](https://github.com/silverileinc/silver-ag-plugin). It is not yet listed in the Antigravity Marketplace. With the Antigravity CLI installed, run:

```bash
agy plugin install https://github.com/silverileinc/silver-ag-plugin
agy plugin list
```

Confirm Silverile is enabled in the installed plugin list. For the full walkthrough, see the [Antigravity setup guide](https://www.silverile.com/antigravity-how-to).

## Connect your Silverile account

### 1. Open the plugin's Accounts tab

Open **Plugins > Installed** and select **Silverile**. Earlier Antigravity versions may label Plugins as **Customizations**. The **Added** label confirms the plugin is installed. Open **Accounts** and select **Sign in** on the silverile account card.

![Installed Silverile plugin with the Accounts tab selected and a Sign in button](assets/screenshots/silverile-plugin-accounts.png)

### 2. Sign in to Silverile in your browser

Complete sign-in on the Silverile page that opens. If an existing browser session signs you in automatically, check that it is the account you intend to use. Access follows that account's project permissions.

![Silverile browser sign-in page](assets/screenshots/silverile-sign-in.png)

### 3. Copy the authentication code

After sign-in, Google Antigravity displays an authentication code. Select **Copy to clipboard**, then return to Antigravity. Use the code from your own sign-in session; the example code is masked in this screenshot.

![Google Antigravity authentication page with the code masked and Copy to clipboard button visible](assets/screenshots/silverile-auth-code-masked.png)

### 4. Paste the code and submit

Back in Silverile's **Accounts** tab, paste the code into the field next to **Submit**, then select **Submit**. If the code is rejected or sign-in stalls, select **Restart sign-in** and repeat the browser sign-in with a newly issued code.

![Silverile Accounts tab with a masked authentication code beside the Submit button](assets/screenshots/silverile-submit-code-masked.png)

### 5. Confirm the connection

Wait for the account card to show **CONNECTED** and a **Sign out** button.

![Silverile Accounts tab showing CONNECTED status and a Sign out button](assets/screenshots/silverile-plugin-connected.png)

Start a new conversation and ask:

> Validate my Silverile connection and tell me which user and project are active.

Confirm both before changing work. If no project is selected, ask Monty to list your available projects and choose the one you want.

To switch accounts or reconnect, open the plugin's **Accounts** tab, select **Sign out**, then **Sign in**, and repeat the steps above.

If you used the previous standalone MCP setup, verify the plugin's bundled connection first. Then disable only the old standalone Silverile entry in Antigravity's MCP server settings and start a new conversation to avoid duplicate connections.

## Things you can ask

| Goal | Example prompt |
| --- | --- |
| Choose your next task | "Hi Monty, show my assigned stories and defects." |
| Implement a story | "Start work on story #42 using its acceptance criteria." |
| Verify an implementation | "Verify story #42 against its acceptance criteria and test cases." |
| Prepare a sprint briefing | "Summarize the current sprint, stalled stories, and open defects." |
| Review the project plan | "Show what needs my attention on the PentaPetal map." |
| Write project documentation | "Write a how-to-run guide from this project's PentaPetal brief." |

## Support

[Support](https://www.silverile.com/support-sla) · [Privacy](https://www.silverile.com/privacy) · [Terms](https://www.silverile.com/customer-agreement)
