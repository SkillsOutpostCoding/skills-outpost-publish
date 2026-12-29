---
name: publish-to-skills-outpost
description: Publish or update an AI skill or agent on Skills Outpost, a catalog of ready-made agents and skills. Use when someone asks to publish, list or submit their skill, SKILL.md folder or agent on Skills Outpost, or to change or check a listing they have there.
license: MIT
compatibility: Needs an app that can use a remote MCP server with sign-in, and network access to skillsoutpost.com.
---

# Publish to Skills Outpost

The tools come from the MCP server at `https://skillsoutpost.com/mcp/publish`: `my_listings`, `submit_listing`,
`update_listing` and `submit_skill_version`. The input schema of each tool names its arguments.

## If the tools are missing

The person connects the publishing server and signs in. The steps depend on their app. Give them the steps, and run
commands only if they ask you to.

- Claude Code with this add-on installed: right after installing it, the person types `/reload-plugins` or starts a new
  session. Then they type `/mcp` and sign in to the Skills Outpost publishing server there.
- Claude Code without the add-on:
  `claude mcp add --transport http skills-outpost-publish https://skillsoutpost.com/mcp/publish`, then
  `claude mcp login skills-outpost-publish`
- Claude chat or Cowork with this add-on added: the person opens the add-on's page there and adds or connects the
  Skills Outpost publishing server under Connectors. They do not enter the server address by hand.
- Codex: `codex mcp add skills-outpost-publish --url https://skillsoutpost.com/mcp/publish`, then
  `codex mcp login skills-outpost-publish`
- Other apps: add a remote MCP server with this address.

In Claude Code, if you cannot tell whether the add-on is installed, ask the person. If they do not know, they type
`/reload-plugins` and then `/mcp`. If they find the Skills Outpost publishing server there, they sign in to it. Give the
two `claude mcp` commands only if they find none.

In Claude Code, `/mcp` needs a session in which the person types. In a Claude Code run without one, tell them to sign in
from such a session first, and stop.

Signing in opens a Skills Outpost page. There the person signs in or creates an account, accepts the Terms of Use and
chooses Allow. If a tool answers that the current Terms of Use are not accepted, give the person the address from the
answer. Only they can accept them.

## Publish

1. Call `my_listings`, and its next pages while `has_next` is true. If the person only asked for the status of their
   listings, report what you find and stop. If the skill is already listed, give its address and status, and change it
   only if the person asks (see Update).
2. Read the skill: `SKILL.md`, the README, the license and the scripts. Describe the skill from what the files say, and
   ask the person for what the files do not say. The fields hold public descriptions, never files, prompts or keys.
3. Set `rights_confirmed: true` only for what the person has confirmed. A request to publish alone is not that
   confirmation. If it is missing, show the person the listing text and, when files will be sent, their names, the
   license and the five lists of step 4. Quote the statement from the description of `rights_confirmed` in each tool you
   will call, and ask once for all of it.
4. Choose the way:
   - **The code is in a public GitHub repository.** Call `submit_listing` with every required field and the root address
     of the repository as `repository_url`. A free listing with its code on GitHub is public as soon as it is sent. When
     it waits for a moderator instead, the answer says so. An agent can be listed only this way.
   - **A skill that is not on GitHub.** Call `submit_listing` without `repository_url`. Then call `submit_skill_version`
     with the listing, a version number such as 1.0.0 that is higher than every earlier version, the name of the license
     and all files of the skill as text. `SKILL.md`, with a name and a description at its top, must be among them. The
     lists `permissions`, `network_access`, `models`, `dependencies` and `third_party_licenses` name everything the
     skill uses, and a list left out means none. A moderator approves the listing and each version before people can
     download the skill.
5. If an answer names missing or wrong fields, correct them and send again. Ask the person where you do not know the
   value. The same listing sent again, or the same version with the same files, returns the stored one.
6. Give the person the address of the listing and its status, as the answer states them.

The fields of a listing and of a version, with their limits: https://skillsoutpost.com/publish/agents#fields

## Update

Read the listing first: call `my_listings` with its ID or slug. If `can_change_here` is false, tell the person why,
with what `cannot_change_because` says, and stop.

To change the listing text, call `update_listing` with the listing, the `version` you read as `expected_version`, only
the fields that change, a `change_summary`, and `rights_confirmed` as in step 3 of Publish. If `waiting_change` is not
null, send its `revision_id` and `revision_version` too. If `product_version` changes, send the old one as
`expected_product_version`.

A change to a free listing with its code on GitHub takes effect at once. When it waits for a moderator instead, the
answer says so. Other changes wait for a moderator, and a published listing stays as it is until then.

To send new files of a skill that is not on GitHub, call `submit_skill_version` as in Publish, with the person's
confirmation for those files.

A call of `update_listing` without any listing field confirms a published listing as still current. Make that call only
if the person asks for it.

## What this cannot do

Prices and paid versions are set on the website, after the person connects Stripe there: https://skillsoutpost.com/publish
Only text files can be sent, scripts included. Images, programs, archives, hidden files, and files with a password or
key cannot.
