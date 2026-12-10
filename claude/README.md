# Supademo for Claude

Work with everything in your Supademo workspace from Claude: interactive Demos, Videos, Showcases, Demo Hubs, Route Hubs, and Demo Agents, along with the themes, folders, and tags that organize them.

Create and edit in plain language. Build a Demo from uploaded screenshots or video, or have Supademo record one in your app with AI. Rewrite steps, hotspots, and chapters, restore earlier versions, translate into other languages, and add voiceovers. Polish Videos with backgrounds, zooms, and captions. Assemble Showcases and Demo Hubs, set up Route Hubs with forms and branching paths, and train and publish Demo Agents on your own content. Apply themes, schedule automations that re-record Demos as your product changes, and create share links and embed codes.

Then see how it all performs: views, engagement, completion, hotspot clicks, leads, and Demo Agent conversations.

This plugin includes 25 workflow skills and a connection to Supademo's hosted MCP server. The skills guide longer jobs such as Demo QA, localization, and prospect Showcases.

## Install

Add the Supademo plugin from Claude's plugin directory. In Claude Code, install it from the Supademo marketplace:

```text
/plugin install supademo --marketplace Supademo/supademo-plugins
```

## Connect your account

1. Open the plugin's **Connectors** tab and add or connect **Supademo**. Sign in to your Supademo account and approve the connection through the sign-in flow.
2. On Team and Enterprise plans, your organization owner may need to add the connector first; each member then connects their own account.
3. Start a new conversation and describe what you want to accomplish. If you have several workspaces, name the one to use.

The plugin references `https://mcp.supademo.com/mcp`, the same endpoint as the Supademo connector. If that connector is already connected, use the existing connection. Installing skills does not sign you in or grant additional Supademo permissions. Never paste an access token into a conversation.

## Try a workflow

- **Find:** “Find the onboarding demos in my Sales workspace and suggest which one to send to a finance buyer.”
- **Edit:** “Tighten the step copy and hotspot text in my product tour, add chapters, and show me the changes before saving.”
- **Localize and narrate:** “Translate my onboarding demo into Spanish and German and generate a voiceover for each language.”
- **Share:** “Build a showcase for Acme from these three demos, with an introduction, clear sections, and a trackable link.”
- **Publish a library:** “Create a demo hub from my product demos, grouped into categories, and give me the embed code.”
- **Polish a video:** “Set the background and captions on my product walkthrough video and add zooms on the key clicks.”
- **Analyze:** “Show which demos performed best last month and where viewers dropped off, and recommend one improvement.”
- **Organize:** “Tag my demos by product area, move old drafts into an Archive folder, and list likely duplicates.”

Where your workspace has the feature enabled:

- **Demo Agents:** “Set up a Demo Agent with my onboarding demos as knowledge and tell me what is missing before it can be published.”
- **Route hubs:** “Create a route hub that asks visitors their role and sends each one to the matching demo.”
- **Themes:** “Apply our brand theme to every demo in the Onboarding folder.”
- **Automations:** “Create an automation that keeps my onboarding demos up to date, and check which demos it covers.”
- **Record with AI:** “Record a demo of creating a new project in our app.”

Describe whether you want a plan or saved edits. Include publication, deletion, or external delivery in the request when those actions are intended. The skills use the tools and permissions available to your connected account, and explain an unavailable action or measurement instead of inventing a result.

## Included skills

| Skill | Workflow |
| --- | --- |
| supademo-onboarding | Connect the intended account and resolve workspaces and assets. |
| brand-voice-editor | Align demo copy with brand voice and terminology. |
| chapter-pacing-organizer | Improve chapters, order, and pacing. |
| deal-stage-demo-matcher | Select demos for a prospect's stage and needs. |
| demo-agent-builder | Configure and check a Demo Agent using accessible knowledge. |
| demo-localizer | Manage translations and localization. |
| demo-personalizer | Apply prospect variables with fallbacks. |
| demo-qa-checklist | Review a demo before publication. |
| device-experience-auditor | Review device, browser, and country view shares. |
| exec-analytics-summary | Explain demo performance for a leadership audience. |
| feature-launch-demo-updater | Identify demo updates for a feature launch. |
| hotspot-dropoff-analyzer | Investigate engagement and hotspot activity. |
| persona-script-adapter | Adapt a demo's narrative for a buyer persona. |
| product-change-mapper | Map product changes to affected demos. |
| prospect-showcase-builder | Assemble a prospect's demo showcase. |
| share-link-follow-up | Draft follow-up using observed viewer engagement. |
| staleness-triage | Prioritize demos for refresh. |
| ticket-to-demo-script | Turn a ticket or product brief into a capture script. |
| top-performer-patterns | Extract patterns from successful demos. |
| trackable-link-generator | Create and organize sharing links. |
| translation-qa-reviewer | Review and correct translated copy. |
| video-to-demo-converter | Create a demo from uploaded video or prepared screenshots. |
| voiceover-producer | Prepare and generate demo voiceovers. |
| weekly-performance-digest | Prepare a periodic performance summary. |
| workspace-librarian | Organize the workspace library. |

## Availability and account access

Plugins are available on paid Claude plans. These skills work in Claude chat, Claude Desktop, Cowork, and Claude Code. Supademo workspace roles, subscription entitlements, and feature availability determine which tools the connected account can use. Some workflows require existing demo content, analytics, uploaded media, or enabled Demo Agents.

Selecting a workspace for a task does not restrict the connection to that workspace. The connection can reach workspaces accessible to your Supademo account. To revoke access, disconnect Supademo in Claude and revoke the corresponding connected-app/token authorization in Supademo.

## Data handling

The plugin supplies Markdown instructions and a reference to Supademo's remote MCP server. It includes no executable scripts, local MCP server, hooks, API keys, or separate plugin data store. Its workflow files do not send data to additional services on their own. Supademo is called through your authenticated connection to read or change the assets needed for your request.

Requested Supademo actions can publish a demo or showcase, create sharing links, crawl supplied websites, generate media, or use connected integrations. Viewer/session investigations can return personal information, and enabled Agent automations can deliver information to configured recipients. Those actions remain subject to your request and Supademo's permissions. Supademo processes and retains service data according to its [Privacy Policy](https://supademo.com/privacy-policy).

If you explicitly request sending a follow-up or digest, a skill may use an available, separately connected messaging tool to send the requested text, demo links, or analytics summary to email or Slack. Supademo Agent automations can deliver conversation data to configured email recipients, Slack, CRM integrations, or webhook endpoints through the Supademo connection. These optional deliveries require authorization for the content and recipients; destinations and connections come from your request and account configuration.

## Support and license

- [Supademo help](https://supademo.com/help)
- [Supademo](https://supademo.com)
- [Terms of service](https://supademo.com/terms)

The plugin's distributable files are licensed under the MIT License in `LICENSE`. Access to the Supademo service is governed separately by its terms and account permissions.
