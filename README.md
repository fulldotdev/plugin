# Fulldev plugin

The Fulldev plugin connects Claude, ChatGPT, Codex, Google Antigravity (including Gemini Neon) and Perplexity to Fulldev. It includes the Fulldev connector (`https://app.full.dev/mcp`) and the `fulldev` skill. See [plugins/fulldev](plugins/fulldev) for what it does and how it handles data.

```sh
# Claude Code
/plugin marketplace add fulldotdev/plugin
/plugin install fulldev@fulldev

# Codex, from OpenAI's plugin directory, as in ChatGPT
codex plugin add fulldev@openai-curated-remote

# Google Antigravity
agy plugin install https://github.com/fulldotdev/plugin/tree/antigravity/plugins/fulldev
```

In ChatGPT, open **Plugins**, search for Fulldev and click **Install plugin**. Codex signed in to the same account has it too.

In Antigravity, open `/plugin`, expand **fulldev** under **Installed** and choose **Sign in**. The plugin already includes the MCP server.

## Perplexity

On a paid Perplexity plan, open **Plugins › Add custom › Import plugin from GitHub** and paste `https://github.com/fulldotdev/plugin/tree/main/plugins/fulldev`. Then select the Fulldev connector and sign in.

## T3 Code

To share one Fulldev login in T3 Code, add `fulldev` under **Settings → Tools** with `https://app.full.dev/mcp` as the URL, `https://full.dev/oauth/t3.json` as the OAuth client ID, and no secret. Then sign in.

The gateway provides the server. To add just the skill, copy the [fulldev folder](plugins/fulldev/skills/fulldev) into your agent’s skills directory and start a new session. Skip the plugin install above to avoid registering the server twice.

| Agent              | Skills directory           |
| ------------------ | -------------------------- |
| Claude Code        | `~/.claude/skills/`        |
| Codex              | `~/.agents/skills/`        |
| Google Antigravity | `~/.gemini/config/skills/` |

[T3 Code shows interactive cards](https://github.com/pingdotgg/t3code/blob/main/docs/user/html-renders.md) in Codex and Claude Code. In Antigravity sessions, the tools also return readable text.

## About this repository

Fulldev publishes this repository on each release. Changes made here are overwritten. For questions, email [contact@full.dev](mailto:contact@full.dev).
