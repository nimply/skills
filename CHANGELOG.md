# Changelog

Each release lists what changed in the skill and the Nimply snapshot date it describes.

## 1.2.0 — 2026-12-08

Nimply snapshot: 2026-12-08.

- `references/developer-platform.md`: the AI label now covers Instagram (not stories), Threads
  and Facebook text and multi-photo posts, alongside YouTube and TikTok; a refused label never
  blocks the post.

## 1.1.0 — 2026-12-08

Nimply snapshot: 2026-12-08.

- `references/developer-platform.md`: idea cards (`ideas:read`, MCP `list_ideas` / `get_idea`);
  a `client` tag on posts; proposing the publish time when requesting approval; the latest
  approval decision and note on each post; late approvals refused with
  `APPROVAL_TIME_PASSED` until confirmed; views in post analytics; waiting for an agent's
  next run; the AI label (YouTube and TikTok only); publish-now counts toward the monthly
  published posts.
- `SKILL.md`: operating rule for late approvals.

## 1.0.1 — 2026-11-27

Nimply snapshot: 2026-11-26 (unchanged).

- `SKILL.md`: says where to read the reference files (the repository's raw GitHub URLs) when the skill was installed from a directory that stores only the one file.
- `README.md`: shell install commands for Claude Code.

## 1.0.0 — 2026-11-26

First release. Nimply snapshot: 2026-11-26.

- `SKILL.md`: product overview, the rails, a solution-design method with a proposal template, rules for operating a workspace through the MCP server, where Nimply fits and where it does not.
- References: product map and network matrix, the 17 agents, automations (including Comment-to-DM and Everywhere), developer platform, integrations, plans and AI credits, ten business playbooks, and a guide to checking live sources.
- Claude Code plugin and marketplace manifests, bundling the hosted MCP server.
