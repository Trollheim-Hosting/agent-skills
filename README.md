# Trollheim Hosting agent skills

Skills that let AI assistants work with your apps on [Trollheim Hosting](https://www.trollheim-hosting.no), Norwegian cloud hosting where your data stays in Norway.

| Skill | What it does |
| --- | --- |
| [`trollheim-hosting`](skills/trollheim-hosting/SKILL.md) | Deploy a new image, list apps, restart, start and stop them, and read status and logs. |

The skills use the Trollheim MCP server at `https://www.trollheim-hosting.no/api/mcp`. You sign in with your Trollheim account and pick one organization; the assistant can only reach that organization. It can change your existing apps, but it cannot create or delete apps or change plans. Every change shows up in your audit log.

## Install

### Claude Code

The plugin adds the MCP server and the skills in one step:

```
/plugin marketplace add Trollheim-Hosting/agent-skills
/plugin install trollheim-hosting@trollheim-hosting
```

Then run `/mcp`, pick `trollheim-hosting`, choose Authenticate and sign in in the browser.

### Other agents (Cursor, Codex, Copilot, …)

Install the skills with the [skills CLI](https://github.com/vercel-labs/skills):

```
npx skills add Trollheim-Hosting/agent-skills
```

Then add the MCP server to your agent as a remote (Streamable HTTP) server with the URL `https://www.trollheim-hosting.no/api/mcp`. It signs in with OAuth.

### Claude.ai and Claude Desktop

Download [`skills/trollheim-hosting`](skills/trollheim-hosting) as a zip and upload it under Settings → Capabilities → Skills. Add the MCP server under Settings → Connectors → Add custom connector, with the URL above.

## Try it

- "Which of my apps are running?"
- "Deploy ghcr.io/acme/web:1.4.0 to the web app."
- "Restart the api app and tell me if it comes back up."

The assistant asks before it changes anything.

## More

- Docs: https://docs.trollheim-hosting.no
- Privacy: https://www.trollheim-hosting.no/en/privacy
