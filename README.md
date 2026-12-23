# ConclU MCP server

**Connect Claude, ChatGPT, Gemini, Mistral Vibe, VS Code, Lovable, Bolt or any MCP client to your [ConclU](https://conclu.app) workspace, so your AI can work on your board as you: pick up and update tasks, plan work from a brief, draft help articles and send client questionnaires.**

ConclU is tasks, a branded client portal, a knowledge base, client questionnaires and plan approvals for small agencies and studios. Clients join free. Hosted in the EU (Frankfurt).

[Website](https://conclu.app) · [Setup guide](https://conclu.app/connect-ai) · [Privacy](https://conclu.app/privacy) · [Terms](https://conclu.app/terms) · [Support](mailto:hello@conclu.app)

## Quick start

ConclU's MCP server is hosted. You install nothing: add this address to your app and sign in with your ConclU account.

```
https://conclu.app/mcp
```

- **Transport:** Streamable HTTP
- **Sign-in:** OAuth 2.1 (dynamic client registration, client ID metadata documents and PKCE). Apps that take a bearer token can use an agent token instead.
- **Registry name:** `app.conclu/conclu`

You need a ConclU account. Solo is free for one person; Team has a 14-day free trial with no card.

## Connect your app

Step-by-step guides for each app are on the [setup guide](https://conclu.app/connect-ai) ([français](https://conclu.app/fr/connecter-ia), [Deutsch](https://conclu.app/de/ki-verbinden)).

| App | How |
| --- | --- |
| **Claude** (web, desktop, mobile) | **Customize → Connectors → Add custom connector**, paste the address, then **Connect** and **Allow**. On Team and Enterprise plans an owner adds it first. |
| **Claude Code** | `claude mcp add --transport http conclu https://conclu.app/mcp`, then `/mcp` and sign in. |
| **ChatGPT** (Business, Enterprise, Edu) | **Plugins → + → Add custom MCP server**, paste the address, pick **OAuth** and click **Create**. |
| **Gemini** (personal accounts) | **Settings → Connected Apps → Add a custom app**, paste the address, then type `@` in a chat and pick ConclU. |
| **Mistral Vibe** (Le Chat) | **Connectors → + Add Connector → Custom MCP Connector**, paste the address and **Connect**. |
| **VS Code** (GitHub Copilot) | Command Palette → **MCP: Add Server → HTTP**, paste the address and name it `conclu`. Use it from Copilot Chat in agent mode. |
| **Lovable** | **Connectors → Add custom → MCP server**, paste the address, keep **OAuth** and click **Add & authorize**. |
| **Bolt** | **+ → Connectors → Manage connectors → Custom MCP server**, paste the address, pick **HTTP** and **MCP OAuth**. |
| **Emergent** and other token-based apps | Make an agent token in ConclU under **Settings → Agents** and use the config below. |

```json
{
  "mcpServers": {
    "conclu": {
      "url": "https://conclu.app/mcp",
      "headers": { "Authorization": "Bearer ccu_your_token" }
    }
  }
}
```

Any other app that supports remote MCP servers over Streamable HTTP can use the same address. If it signs in with OAuth and ConclU doesn't know it yet, write to [hello@conclu.app](mailto:hello@conclu.app) and we'll add it.

## Example prompts

- "What's unblocked on ACME that nobody has taken?"
- "Pick my next task on ACME and tell me what done looks like."
- "Move ACME-42 to review and add a comment saying what I did."
- "Make a plan for adding dark mode to ACME, as tasks I can review."
- "Draft a help article for my clients from ACME-17."
- "Ask the client these questions about the homepage, and tell me when they answer."

## How it keeps you in control

- **You sign in as yourself.** The app sees only what you can see, in the one workspace you pick on the consent screen. To use another workspace, connect again.
- **Extra permissions are opt-in.** The support desk, and for owners, managing the team and the branding, stay off unless you tick them when you connect.
- **Everything is logged.** Each change appears under your name, marked "via MCP", like any other change.
- **People stay in the loop.** Plans become tasks only when a person accepts them. Replies to clients are saved as drafts for the team to send; the AI never emails a client.
- **No AI key of ours.** ConclU never calls an AI model with its own key. You bring the AI you already use.
- **Disconnect any time** under **Settings → Connect AI** in ConclU.

## Tools

Every tool has a title and a read-only or destructive hint. The list is also published, without signing in, at [`/.well-known/mcp/server-card.json`](https://conclu.app/.well-known/mcp/server-card.json).

**Tasks and projects**

| Tool | What it does | |
| --- | --- | --- |
| `list_projects` | The projects you can see, with keys, workflow statuses, members and task counts | Read |
| `list_tasks` | A project's tasks in board order, filtered and paged | Read |
| `get_task` | One task in full: description, done-when, subtasks, blockers, comments, changes and client plans | Read |
| `next_task` | The task to pick up next: open, unblocked and not someone else's | Read |
| `read_attachment` | The contents of a file attached to a task | Read |
| `create_task` | Adds a task or subtask to a project | Write |
| `update_task` | Changes status, assignee, priority, estimate, dates, done-when, parent and blockers | Write |
| `add_comment` | Adds a comment to a task's timeline | Write |
| `propose_plan` | Turns a spec into draft tasks for a person to review and accept | Write |
| `draft_client_plan` | Writes a plan with steps, dates and a price for a client to approve | Write |

**Clients and knowledge base**

| Tool | What it does | |
| --- | --- | --- |
| `search_kb` | Searches the knowledge base | Read |
| `draft_kb_article` | Drafts a help article for clients from a resolved task or ticket | Write |
| `list_questionnaire_templates` | The workspace's ready-made question sets | Read |
| `send_questionnaire` | Sends a client questions about a task, answered without an account | Write |
| `questionnaire_answers` | Reads the client's answers | Read |

**Support desk** (only if you tick it when connecting)

| Tool | What it does | |
| --- | --- | --- |
| `list_tickets` | Clients' support tickets, open ones first | Read |
| `get_ticket` | One ticket with its conversation | Read |
| `reply_to_ticket` | Saves a reply as a draft for a person to send, or adds an internal note | Write |
| `convert_ticket` | Turns a ticket into a linked task | Write |

**Team and branding** (workspace owners, only if ticked when connecting)

| Tool | What it does | |
| --- | --- | --- |
| `list_team` | The workspace's people and open invitations | Read |
| `invite_teammate`, `cancel_invitation` | Invites a member, or cancels an invitation | Write |
| `set_team_role`, `remove_teammate` | Makes someone an owner or a member, or removes them | Write |
| `get_branding`, `list_theme_presets` | The current theme and the ready-made ones | Read |
| `rename_workspace`, `brand_from_colours`, `update_colours`, `apply_theme_preset`, `set_nav_layout`, `reset_branding` | Change the workspace's name, colours, theme and layout | Write |

## FAQ

**Is there a local package?** No. ConclU runs only as a hosted server, so there is nothing to install or update.

**Where is my data?** In ConclU's database in Frankfurt, Germany. The MCP server reads and writes it as you; your AI app receives only what a tool returns. See the [privacy policy](https://conclu.app/privacy).

**Does it cost extra?** No. MCP access is included on every ConclU plan, Solo included.

**Something doesn't work.** Email [hello@conclu.app](mailto:hello@conclu.app). This repository holds the listing only, so issues opened here may be answered more slowly.

---

ConclU is made by Apptimal in France.
