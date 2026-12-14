# Fulldev plugin

The Fulldev plugin connects Claude, ChatGPT, Codex and Google Antigravity (including Gemini Neon) to Fulldev. It includes the Fulldev connector (`https://app.full.dev/mcp`) and the `fulldev` skill. See [plugins/fulldev](plugins/fulldev) for what it does and how it handles data.

```sh
# Claude Code
/plugin marketplace add fulldotdev/plugin
/plugin install fulldev@fulldev

# Codex, from OpenAI's plugin directory, as in ChatGPT
codex plugin add fulldev@openai-curated-remote

# Google Antigravity
agy plugin install https://github.com/fulldotdev/plugin/tree/claude-directory/plugins/fulldev
```

In ChatGPT, open **Plugins**, search for Fulldev and click **Install plugin**. Codex signed in to the same account has it too.

In Antigravity, open `/plugin`, expand **fulldev** under **Installed** and choose **Sign in**. Choose what Antigravity may do in Fulldev. The plugin already includes the MCP server.

## T3 Code

To share one sign-in across agents, turn on **Settings → Labs → MCP gateway**. Under **Settings → Tools**, add `fulldev` with URL `https://app.full.dev/mcp` and OAuth client ID `https://full.dev/oauth/t3.json`. Leave the client secret empty and sign in.

The gateway provides the server. To add just the skill, copy the [fulldev folder](plugins/fulldev/skills/fulldev) into your agent’s skills directory and start a new session. Skip the plugin install above to avoid registering the server twice.

| Agent              | Skills directory           |
| ------------------ | -------------------------- |
| Claude Code        | `~/.claude/skills/`        |
| Codex              | `~/.agents/skills/`        |
| Google Antigravity | `~/.gemini/config/skills/` |

[T3 Code shows interactive cards](https://github.com/pingdotgg/t3code/blob/main/docs/user/html-renders.md) in Codex and Claude Code. In Antigravity sessions, the tools also return readable text.

## About this repository

Fulldev publishes this repository on each release. Changes made here are overwritten. For questions, email [contact@full.dev](mailto:contact@full.dev).
