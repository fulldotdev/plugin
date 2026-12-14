# Fulldev

Work with your Fulldev organization from your AI assistant: find, create and update tasks and projects in Fulldev Project management, edit and publish your website's text and photos in Fulldev CMS, check the findings of Fulldev Website scan, read conversations in Fulldev Message and contacts in Fulldev Contacts, and use your own connected business tools, such as Google or Shopify, through Fulldev AI connector. Owners and admins also manage their organization's members, invitations and teams.

This plugin holds two things:

- **The Fulldev connector**, the remote MCP server at `https://app.full.dev/mcp`, run by Fulldev. It is the only service the plugin connects to.
- **The `fulldev` skill**, which explains to the assistant how Fulldev works: use the tools of each app, such as work_list_tasks, update with the revision it read, confirm actions that send or invite with you first, and retry a write with the same idempotency key. In a terminal without the connector, the skill uses the [Fulldev CLI](https://www.npmjs.com/package/fulldev) instead.

The plugin runs no code on your computer and has no hooks.

## Sign in and access

The first call asks you to sign in with your Fulldev account at app.full.dev. You then choose how far the assistant may go: Read, Make changes or Administer. Make changes is already chosen, so one click on Allow is enough. The connection works in every organization you belong to, also ones you join later. Every call is checked against that choice and your current access in Fulldev. Change or revoke the connection under Integrations in Fulldev.

## Data

Your assistant sends tool requests to https://app.full.dev/mcp. Fulldev logs the account, tool and outcome and may retain inputs for some tools. The plugin has no separate analytics endpoint. If you approve sharing a website review, uploaded files are public to anyone with their links. Your assistant's provider processes tool results under its own terms.

## Suggestions

In [My profile](https://app.full.dev/profile), you can let your assistant save suggestions for the current organization and separately allow it to share new product feedback with Fulldev. Both are off initially. These settings apply across your assistants. Ask to save a specific point privately, or specify which product feedback to share during a task. For example, “During this test, share the bugs I report about Fulldev Calendar with Fulldev.”

Private suggestions are available to you and your authorized assistants. Preferences stay private. Fulldev administrators can see feedback you share, your name, email, organization and assistant. The suggestion tools keep the contents out of the MCP log. You can edit, stop sharing or delete each item in your profile. Turning off sharing applies to future saves. See the [privacy statement](https://full.dev/en/privacy/) and [terms](https://full.dev/en/terms/).

## Install

- **Claude**: add Fulldev from the directory, or in Claude Code run `/plugin marketplace add fulldotdev/plugin` and `/plugin install fulldev@fulldev`.
- **ChatGPT and Codex**: add Fulldev from the Plugins directory, or run `codex plugin marketplace add fulldotdev/plugin` and `codex plugin add fulldev@fulldev`.
- In **Google Antigravity**, run `agy plugin install https://github.com/fulldotdev/plugin/tree/claude-directory/plugins/fulldev` in your terminal. Open `/plugin`, expand **fulldev** under **Installed** and choose **Sign in**.

More: [full.dev/en/ai-assistants](https://full.dev/en/ai-assistants/).

## Support

Email [contact@full.dev](mailto:contact@full.dev).

## License

MIT
