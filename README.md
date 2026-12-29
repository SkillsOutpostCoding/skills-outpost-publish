# Skills Outpost Publishing

Publish your AI skill or agent on [Skills Outpost](https://skillsoutpost.com) from the AI agent you already use. Skills Outpost is a
catalog of ready-made agents and skills.

This add-on holds two things: the address of our publishing server, and a short skill that tells your agent how to use it.

## Install

**Claude Code**

```
/plugin marketplace add SkillsOutpostCoding/skills-outpost-publish
/plugin install skills-outpost-publish@skills-outpost
```

Then type `/reload-plugins` or start a new session, and type `/mcp` to start signing in.

**Claude chat and Cowork**

If you added this add-on in Claude chat or in Cowork, open the add-on's page there and add or connect its server under Connectors.

**Codex**

```
codex mcp add skills-outpost-publish --url https://skillsoutpost.com/mcp/publish
codex mcp login skills-outpost-publish
```

**Other apps:** add `https://skillsoutpost.com/mcp/publish` as a remote MCP server.

In Codex and in other apps where you add the server by address, connect to it and sign in to use the publishing tools. To add the skill as well:
`npx skills add SkillsOutpostCoding/skills-outpost-publish`

Signing in opens a Skills Outpost page. There you sign in or create an account, accept the Terms of Use and choose Allow.

## Use

If your app can open local folders, open the folder of your skill. Then ask, for example:

- "Publish this skill on Skills Outpost."
- "Change the setup instructions of my listing."
- "What is the status of my listings?"

A free listing with its code on GitHub is public as soon as you send it. When it waits for a moderator instead, your agent tells you.
A moderator approves every other listing, and each package version, before it is shown or released.

Each send carries your confirmation that you have the rights to what is sent and that the listing is accurate. Unless you have
already said so, the skill tells your agent to ask you once before it sends. Whether your app also asks you depends on the app.

## What it can read, change and send

- **Reads:** your agent reads the skill folder you point it to. From Skills Outpost it gets the listings of your own account.
- **Sends:** the listing text to skillsoutpost.com and, for a skill that is not on GitHub, its files.
- **Changes:** your own listings. It cannot buy, sell, set prices or change your account.
- **To stop:** open [Connected apps](https://skillsoutpost.com/account/apps) in your account and choose Disconnect.

## More

- [Every step and every field](https://skillsoutpost.com/publish/agents)
- [Sell a skill](https://skillsoutpost.com/publish)
- [Privacy Policy](https://skillsoutpost.com/privacy) and [Terms of Use](https://skillsoutpost.com/terms)
- Help: support@skillsoutpost.com

MIT License.
