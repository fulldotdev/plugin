# Fulldev

Work with your Fulldev organization from your AI assistant: find, create and update tasks and projects in Fulldev Project management, edit and publish your website's text and photos in Fulldev CMS, check the findings of Fulldev Website scan, read conversations in Fulldev Message and contacts in Fulldev Contacts, and use your own connected business tools, such as Google or Shopify, through Fulldev AI connector. Owners and admins also manage their organization's members, invitations and teams.

Depending on your permissions and connected services, Claude can send emails and WhatsApp messages, publish website changes and pages, create public links, delete your recordings and comments, delete calendar events, and change who can access websites and inboxes. Google Workspace admins can also create or suspend accounts and transfer files and calendars.

The plugin connects to Fulldev’s remote MCP server. Fulldev can use services you connect to your account. In a terminal, the assistant can run the Fulldev CLI locally, including through npx. The CLI signs in separately. The website review skill uses a browser and can upload approved screenshots and recordings. Anyone with a file link can access it even after you turn off the report link. The plugin has no hooks. Confirmation prompts depend on the action and your assistant’s settings.

## Sign in and access

The first call asks you to sign in with your Fulldev account at app.full.dev. You then choose how far the assistant may go: Read, Make changes or Administer. Make changes is already chosen, so one click on Allow is enough. The connection works in every organization you belong to, also ones you join later. Every call is checked against that choice and your current access in Fulldev. Change or revoke the connection under Integrations in Fulldev.

## Data

Your assistant sends tool requests to https://app.full.dev/mcp. Fulldev logs the account, tool and outcome and may retain inputs for some tools. The plugin has no separate analytics endpoint. Your assistant's provider processes tool results under its own terms.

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
