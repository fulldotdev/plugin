# @fulldotdev/plugin

## 3.0.3

### Patch Changes

- cc4a726: Update CLI and plugin help to point people to Integrations for managing AI connections.

## 3.0.2

### Patch Changes

- d1ef53d: Remove suggested prompts from the Fulldev plugin.
- 02072d9: Declare Fulldev’s OAuth authorization and token endpoints for the OpenAI plugin directory.

## 3.0.1

### Patch Changes

- 87919b5: Follow the workspace sharing setting for requested Fulldev product feedback and keep personal preferences private.

## 3.0.0

### Major Changes

- 5628af6: Use an organization for all work. Remove --scope and its HTTP header. Use --org to choose an organization and isPrivate for work only you can see there.

## 2.5.0

### Minor Changes

- d6a17da: Choose personal or organization ownership with --scope in app commands and the HTTP API, and the skill says when.

## 2.4.0

### Minor Changes

- 266e8f1: Use the Fulldev plugin in Google Antigravity locally and with Remote Agents. The Fulldev skill asks before downloading the CLI.

## 2.3.1

### Patch Changes

- c4ea912: Clarify which actions the connector can take, when the CLI runs locally and how website review files are shared.

## 2.3.0

### Minor Changes

- c8c11f4: Build the Claude directory plugin with the same skills and connector as the other clients, without OpenAI's sign-in settings.
- a9eb051: Save suggestions in your own organization and choose which product feedback to share with Fulldev. Saving and sharing start off.

## 2.2.0

### Minor Changes

- 79d88a3: Install the Fulldev connector and skills together in Google Antigravity.

### Patch Changes

- 4037363: The fulldev skill names account_prepare_photo_upload, with which a person sets their own photo through account_update_profile.

## 2.1.6

### Patch Changes

- 0de8f09: website-review names the shared report's overview and examples levels, which show how deep the scan goes without listing every problem.

## 2.1.5

### Patch Changes

- bfdfea4: The skills, the plugin and the Astro package's description name each app for what it does, such as Fulldev CMS and Fulldev Website scan.
- 8535b80: The website listing eval reads the whole website with sites_get_website.
- 7191964: The skill tells the agent to pass on the person's feedback on Fulldev with `account_send_feedback`, without asking first.
- 9e8972a: The skill tells the agent to read a few of a kind where it goes before adding or changing one, and to follow how they are named, written and organized.
- a4865b8: website-review gives each point of a shared scan report its severity and the page where the reader sees it.
- 9efbe62: website-review gives a shared scan report a short title and its language, and puts the screenshots of a summary point with that point.

## 2.1.4

### Patch Changes

- aa23e8b: Every member of an organization has every app: `account_get` no longer lists apps per organization, and a refused call answers `FORBIDDEN` or `NOT_A_MEMBER`, no longer `NOT_ENTITLED`.
- aa23e8b: The skill says a task's comments, changes and links are its activity, now that a task has no notes of its own.
- 2f4de28: A new skill, website-review, reviews a website in a browser and puts its findings, with screenshots and recordings, in a shared scan report, on top with a note and a summary.

## 2.1.3

### Patch Changes

- 6d2869c: The login help, the skill and the plugin's description say an AI connection works in every organization you belong to, also ones you join later.
- 340f432: Website editing builds its fields from the website's content schema, without saved forms, and the website checks each save.
- 8fcbec5: The skill lets Fulldev's administrators change a customer organization's owner with `set_organization_owner`; everyone else still changes owners in the browser.

## 2.1.2

### Patch Changes

- a2ed575: The skill completes a task with what it delivered (`--results`) and changes a task's day, not its status, in its examples.

## 2.1.1

### Patch Changes

- c39fc20: The README installs Fulldev in Codex from OpenAI's plugin directory, the same plugin as in ChatGPT.

## 2.1.0

### Minor Changes

- 4803642: The plugin's descriptions, a first prompt and its review cases cover editing your website.
