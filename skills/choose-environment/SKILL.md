---
name: choose-environment
description: Use before the first call to any Habuild tool in a conversation (any tool whose name contains ux__, campaigns__ or another Habuild service prefix), and whenever the user mentions production, prod, staging or switching environment. Habuild has two connectors, production and staging, with identical tools; Claude asks which one to work on, then uses only that one's tools.
---

# Choose the environment

## What this does

The Habuild plugin connects to two separate environments with the **same tools**:

| Connector | Environment | What it touches |
|---|---|---|
| `habuild` | **Production** | Real member data and the production admin panel. Approved changes reach real members: a screen once published, a campaign at its scheduled time (a marketing one after Super Admin approval). |
| `habuild-staging` | **Staging** | Staging data and the staging admin panel (VPN only). Safe for trying things out. |

Each environment is completely separate: its own sign-in, its own data, its own proposals and its own reviewers.
A proposal raised on staging exists only on staging; a screen id, proposal id or commit id from one environment means
nothing in the other.

## Telling the tools apart

The app you use puts the connector name in front of each tool. A tool whose full name contains `habuild-staging` (or
`habuild_staging`) is **staging**. Any other Habuild tool (`habuild` alone, for example
`mcp__plugin_habuild-mcp_habuild__ux__list_surfaces`) is **production**.

## Steps Claude follows

1. **Before the first Habuild tool call in the conversation, settle the environment.**
   - If the user already said which one ("on staging", "in prod"), use it.
   - Otherwise, if tools from both connectors are available, ask one short question:
     "Production or staging?" Do not call any Habuild tool, not even a read, before the answer.
   - If only one connector's tools are available, use that one and say which environment it is in your first reply.
2. **Use only that environment's tools for the rest of the conversation.** Never mix: do not read from one and propose
   to the other.
3. **Name the environment whenever you report**, for example "Proposal raised on **staging**, waiting for review" or
   "This is the home screen on **production**".
4. **If the user asks to switch,** confirm the switch, then start again from the other environment's own data: find the
   screen again there, read it again there. Never carry an id, a tree or a proposal across.
5. **If the environment the user wants is not available** (its tools are missing, or it asks to sign in), tell them:
   - Claude Code: `/mcp` → `habuild-staging` (or `habuild`) → Authenticate. A connector that is turned off in `/mcp` must
     be turned on first.
   - Staging is reachable only on the Habuild VPN; a staging connector that fails to connect usually means the VPN is off.
   Then stop. Do not fall back to the other environment.

## Rules

- **Production changes affect real members.** When the user picks production for a change, say so once in plain words
  before sending the proposal.
- Every change in either environment is still a proposal waiting for a reviewer in **that environment's** admin panel.
- Never ask for, accept or paste a token. Sign-in is handled by the connector.
