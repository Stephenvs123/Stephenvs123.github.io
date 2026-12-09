# Monthly blog post workflow (n8n)

`monthly-blog-post.workflow.json` is an n8n workflow that drafts one post a month using Claude on AWS Bedrock. Nothing is published until you approve it.

The workflow already exists on the homelab instance as **Monthly blog post** (https://n8n.steve-home-lab.com/workflow/h80LNFTHmlzEIGPI). This file is a copy, for backup or for importing into another instance.

## What it does

1. **1st of every month, 07:00 SAST:** reads recent articles from tech news feeds (Hacker News, InfoQ, the .NET Blog, The New Stack, dev.to), the list of existing posts in `_posts/`, and `PERSONA.md`.
2. **Proposes 3 topics:** Claude suggests three ideas that connect current trends to your experience and don't repeat earlier posts. You get an email with the ideas and a button that opens a form where you pick one (or skip the month) and add notes.
3. **Drafts the post:** Claude writes the blog post and the LinkedIn summary in your voice. You get both by email with a button that opens a review form.
4. **You decide:**
   - **Publish** commits `_posts/<date>-<slug>.md` and `_linkedin/<date>-<slug>.md` to `main`. The Pages workflow then deploys the site, and you get a "Published" email with the link.
   - **Revise** sends your feedback back to Claude and emails you a new draft.
   - **Discard** ends the run.

Each form stays open for 7 days. If you don't answer by then, the run ends without publishing.

## Setup

1. **Open or import:** on the homelab instance, open the existing workflow. On another instance, go to *Workflows > Import from File* and choose `monthly-blog-post.workflow.json`.
2. **Credentials:** n8n's MCP server can't create credentials, so create each one below under *Credentials* in the n8n UI and select it on the nodes listed.
3. **Bedrock access:**
   - In the AWS console, enable access to **Claude Haiku 5.5** and **Claude Sonnet 5.5** in Bedrock.
   - Create a **Bedrock API key**.
   - In n8n, create a **Custom Auth** credential named `Bedrock API key` that sends the header `Authorization: Bearer <your key>`. For example:
     ```json
     { "headers": { "Authorization": "Bearer <your key>" } }
     ```
   - Select this credential on both **Ask Bedrock** nodes.
4. **Email:** create an **SMTP** credential and select it on the three email nodes. For Gmail, use an app password.
5. **GitHub:**
   - Create a fine-grained personal access token with **Contents: Read and write** on this repository only.
   - In n8n, add it as a **GitHub API** credential and select it on both **Commit** nodes.
6. **Config node:** check these values:
   - `fromEmail` and `toEmail`.
   - `awsRegion`: the region your API key belongs to. The `global.` model ID routes requests to available capacity, so any supported region works.
   - `topicModelId`: the model that suggests topics. Defaults to Claude Haiku 5.5 (`global.anthropic.claude-haiku-5-5`), the cheapest option, which is enough for picking ideas from headlines.
   - `draftModelId`: the model that writes the post. Defaults to Claude Sonnet 5.5 (`global.anthropic.claude-sonnet-5-5`), which writes better. To spend more for higher quality, use `global.anthropic.claude-opus-5-5`. To spend less, use Haiku.
7. **Persona:** the workflow downloads the style guide from `personaUrl`. By default that points at `PERSONA.md` in this repo, but the file is gitignored, so the download fails until you do one of these:
   - commit `PERSONA.md`. The repo is public, so the guide becomes public too.
   - put it in a secret GitHub Gist and set `personaUrl` to the Gist's raw URL.
8. **Reachability:** the form links point at your n8n instance (its `WEBHOOK_URL`), so they only work where that address can be reached, for example from your phone.
9. **Test, then publish:** click *Execute workflow* to run it once by hand. When it works, click **Publish** so the schedule starts running it.

## Changing it

- **News feeds:** edit the list in the **Feed list** node.
- **Prompts:** edit the **Build topic request** and **Build draft request** nodes.
- **Schedule:** edit the **Monthly trigger** node.

## Not included

- **Cover images:** posts have no `image:` in their front matter. To add one, commit an image and update the post's front matter afterwards.
