# Fulldev

Work with your Fulldev organization from your AI assistant: find, create and update tasks and projects in Fulldev Project management, edit and publish your website's text and photos in Fulldev CMS, check the findings of Fulldev Website scan, read conversations in Fulldev Message and contacts in Fulldev Contacts, and use your own connected business tools, such as Google or Shopify, through Fulldev AI connector. Owners and admins also manage their organization's members, invitations and teams.

Depending on your permissions and connected services, Antigravity can send emails and WhatsApp messages, publish website changes and pages, create public links, delete your recordings and comments, delete calendar events, and change who can access websites and inboxes. Google Workspace admins can also create or suspend accounts and transfer files and calendars.

The plugin connects to Fulldev’s remote MCP server. Fulldev can use services you connect to your account. In a terminal, the assistant can run the Fulldev CLI locally, including through npx. The CLI signs in separately. The website review skill uses a browser and can upload approved screenshots and recordings. Anyone with a file link can access it even after you turn off the report link. The plugin has no hooks. Confirmation prompts depend on the action and your assistant’s settings.

## Sign in and access

The first call asks you to sign in with your Fulldev account at app.full.dev and click **Allow**. The connection follows your current permissions in every organization you belong to, including ones you join later and connected accounts you can access. Access to your Personal workspace can be included separately. Every call is checked against your current access in Fulldev, while older connections may still keep earlier restrictions. To adjust settings or revoke access, open [Integrations](https://app.full.dev/integrations), go to **AI connections**, choose the app and open the connection.

## Data

Your assistant sends tool requests to https://app.full.dev/mcp. Fulldev logs the account, tool and outcome and may retain inputs for some tools. The plugin has no separate analytics endpoint. Your assistant's provider processes tool results under its own terms.

## Suggestions

In organizations, your assistant can save suggestions you ask it to keep and shares new product feedback with Fulldev by default. Ask to keep a point private or change either setting for the organization in [My profile](https://app.full.dev/profile). These settings apply across your assistants. Suggestions in Personal stay private. For example, “During this test, share the bugs I report about Fulldev Calendar with Fulldev.”

Private suggestions are available to you and your authorized assistants. Preferences stay private. Fulldev administrators can see feedback you share, your name, email, organization and assistant. The suggestion tools keep the contents out of the MCP log. You can edit, stop sharing or delete each item in your profile. Turning off sharing applies to future saves. See the [privacy statement](https://full.dev/en/privacy/) and [terms](https://full.dev/en/terms/).

## Install

- **Claude:** Add a custom connector under **Customize › Connectors** with `https://app.full.dev/mcp`, or run `/plugin marketplace add fulldotdev/plugin` and `/plugin install fulldev@fulldev` in Claude Code.
- **ChatGPT and Codex:** Install Fulldev from **Plugins**, or run `codex plugin add fulldev@openai-curated-remote`.
- In **Google Antigravity**, run `agy plugin install https://github.com/fulldotdev/plugin/tree/antigravity/plugins/fulldev` in your terminal. Open `/plugin`, expand **fulldev** under **Installed** and choose **Sign in**.
- **T3 Code**. To share one Fulldev login in T3 Code, add `fulldev` under **Settings → Tools** with `https://app.full.dev/mcp` as the URL, `https://full.dev/oauth/t3.json` as the OAuth client ID, and no secret. Then sign in.
- **Perplexity**. On a paid Perplexity plan, open **Plugins › Add custom › Import plugin from GitHub** and paste `https://github.com/fulldotdev/plugin/tree/main/plugins/fulldev`. Then select the Fulldev connector and sign in.

More: [full.dev/en/ai-assistants](https://full.dev/en/ai-assistants/).

## Support

Email [contact@full.dev](mailto:contact@full.dev).

## License

MIT
