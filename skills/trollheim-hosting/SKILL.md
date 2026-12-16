---
name: trollheim-hosting
description: Deploy, list, restart, start and stop container apps on Trollheim Hosting, and check their status and logs, through the Trollheim MCP server. Use when the user asks to ship a new image or version, roll back, restart an app, see which apps are running, or find out why an app is down on Trollheim Hosting.
---

# Trollheim Hosting: deploy, list and restart apps

Trollheim Hosting runs containers in Norway. You control the user's apps through the Trollheim MCP server. Every call is scoped to the one organization the user picked when they connected, and every change lands in their audit log.

## Before you start

The tools are `list_apps`, `get_app`, `get_logs`, `get_metrics`, `start_app`, `stop_app`, `redeploy_app`, `update_app` and `set_env`. Your client may prefix them, for example `mcp__trollheim-hosting__list_apps`.

If you have none of them, the server is not connected. Tell the user to add it and sign in, then stop:

- Claude Code with the `trollheim-hosting` plugin installed: the server is already added. Run `/mcp`, pick `trollheim-hosting` and choose Authenticate.
- Claude Code without the plugin: `claude mcp add --transport http trollheim-hosting https://www.trollheim-hosting.no/api/mcp`, then `/mcp`, pick `trollheim-hosting` and choose Authenticate.
- Other clients: add a remote (Streamable HTTP) MCP server with the URL `https://www.trollheim-hosting.no/api/mcp`. The client signs in with OAuth.

If a tool answers that the token is invalid or expired, ask the user to authenticate again. To work in another organization they must reconnect and pick it.

## Find the app

Tools take the app's `id` (a UUID), never its name.

1. Call `list_apps` and match the user's words to an app name.
2. Exactly one match: use its `id`. Several or none: show the names and ask. Never guess an id.

## List apps

Call `list_apps` and show a short table: name, status, URL. For one app's image, port, plan, linked database and env vars, call `get_app`.

Status is one of `pending` (being deployed), `running`, `stopped` or `failed`. Secret env values come back hidden; never ask the user for them to fill the gap.

## Deploy a new version

The app must already exist. Creating, deleting or changing the plan of an app is done in the dashboard at https://www.trollheim-hosting.no, not here; say so if asked.

1. `get_app` to read the current `image`. Tell the user the old and the new image.
2. Confirm with the user, naming the app and the new image.
3. New tag (for example `ghcr.io/acme/web:1.4.0`): call `update_app` with `id` and `image`. Leave out other fields; they stay the same. A running app is redeployed by this call; a stopped app stays stopped until `start_app`.
   Same tag with a new image behind it (for example `:latest` pushed again): call `redeploy_app` instead.
4. Verify (see below).

Prefer versioned tags over `latest`: the deploy is then visible in `get_app`, and rolling back is the same steps with the previous tag. Keep the old image name from step 1 so you can offer that rollback.

`update_app` also changes `port` or the linked database (`databaseId`, `null` unlinks). `set_env` sets or removes env vars and keeps the rest; pass `secret: true` for passwords and tokens. Both redeploy a running app, so confirm first, as for a deploy.

## Restart an app

- Running or failed: `redeploy_app`. It starts the app again with its current settings.
- Stopped: `start_app`.

Do not stop and start to restart: `redeploy_app` is the restart.

Stopping (`stop_app`) takes the app offline until it is started. Only do it when the user asks for it in so many words, and confirm first.

## Verify after every change

1. Call `get_app` until the status leaves `pending`; wait a few seconds between calls and give up after about two minutes.
2. `running`: report the URL and stop.
3. `failed`, or still `pending`: call `get_logs` with `range: "15m"` and show the last error lines. Common causes are a wrong image name or tag, a private image without a registry login, and the app listening on another port than the one set on the app. Offer to roll back to the previous image.

For "is it slow" or "is it using too much memory", use `get_metrics` (`1h`, `6h`, `1d` or `7d`). `get_logs` takes `15m`, `1h`, `6h` or `1d` and an optional plain-text `search`.

## Rules

- Confirm every change (deploy, env vars, start, stop, restart) with the user before the call, naming the app. Reading needs no confirmation.
- When a tool returns an error, show its message as it is: it is written for the user (for example a plan limit). Do not retry the same call unchanged.
- Never put secret values in your reply or in logs you quote.
