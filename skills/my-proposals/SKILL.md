---
name: my-proposals
description: Use when someone asks about changes they have sent for review in Habuild, such as "what's the status of my screen change", "was my campaign approved", "was my proposal approved", "why was it rejected", "change my proposal", "undo my last edit to it" or "cancel my proposal". Claude lists, explains, updates, rolls back or withdraws the user's own proposals, for screens and for campaigns. Claude cannot approve anything.
---

# My proposals

## What this does

Every change Claude makes for you in Habuild is a **proposal**: a request that a reviewer approves or rejects in the
admin panel. This skill lets you see where your proposals stand, read what a reviewer said, change a proposal that is
still waiting, go back to an earlier version of it, or withdraw it.

**Nothing goes live until the proposal is approved in the admin panel.** Claude cannot approve, reject or publish
anything. What approval means depends on the service:

- **Screens (`ux__`):** a reviewer other than you approves. An approved screen change becomes a draft, and it reaches
  members only when that draft is published through the normal flow.
- **Campaigns (`campaigns__`):** you may approve your own normal (non-marketing) campaign in the admin panel; on approval
  the campaign is created and goes out at its scheduled time. A marketing campaign needs an approver at level 380 or
  above (you may approve your own if you are at 380 or above); on approval it is created as waiting for approval, and a
  Super Admin must still approve it in Campaign Manager before anything is sent.

## Tools

The tools come from the Habuild connector. Their names end in the names below; the app you use may add a prefix in front
(for example `mcp__habuild__ux__list_my_proposals`). Match on the ending. Each Habuild service has its own set with its
own prefix: `ux__` is screens (UX-Service), `campaigns__` is campaigns. The proposal tools below exist for each service
under its own prefix, written here as `<prefix>__`: `<prefix>__get_proposal` is `ux__get_proposal` for a screen proposal
and `campaigns__get_proposal` for a campaign proposal. Always use the prefix of the service the proposal belongs to; a
campaign proposal id sent to a `ux__` tool fails. Ask which service when the user has not said, or check both. If a tool
you need is missing, tell the user which one and stop.

**Production or staging.** The same tools come from two connectors: `habuild` (production) and `habuild-staging`
(staging). Follow the `choose-environment` skill: settle the environment before the first tool call (ask "Production
or staging?" when both are connected and the user has not said), use only that connector's tools for the whole task,
and name the environment in every report. Ids and proposals never carry across environments.

| Tool | Used for |
|---|---|
| `<prefix>__list_my_proposals` | Your proposals, newest first. Filter with `status`. |
| `<prefix>__get_proposal` | One proposal in full: what it changes, status, version, who reviewed it and what they said |
| `<prefix>__list_proposal_versions` | Every version of a proposal: who changed it and when |
| `<prefix>__update_proposal` | Change a proposal that is still waiting for review |
| `<prefix>__revert_proposal` | Make an earlier version current again (kept as a new version; nothing is deleted) |
| `<prefix>__withdraw_proposal` | Cancel a proposal that is still waiting for review |
| `ux__get_authoring_guide` | The rules for writing a screen. Read before changing a proposal's screen. |
| `campaigns__get_authoring_guide` | The rules for writing a campaign. Read before changing a campaign proposal. |
| `campaigns__validate_campaign` | Check a changed campaign before updating the proposal |

## What the statuses mean

| Status | In plain words |
|---|---|
| `pending_review` | Waiting for a reviewer. You can still change, roll back or withdraw it. |
| `approving` | It was approved and is being applied. Wait. |
| `approved` | Approved. For a screen this means a draft was created; it is **not live** until published through the normal flow. For a campaign it means the campaign was created: a normal one goes out at its scheduled time, a marketing one waits for a Super Admin in Campaign Manager. `get_proposal` shows what happened. |
| `rejected` | A reviewer turned it down. `get_proposal` shows their reason. |
| `withdrawn` | You cancelled it. |

## Steps Claude follows

1. **List.** Call `ux__list_my_proposals` for screens or `campaigns__list_my_proposals` for campaigns (both when the user
   has not said which), with `status` if the user asks about, say, only waiting ones. Show each one's title, status and
   date in plain words, with its id.
2. **Explain one.** Call `<prefix>__get_proposal` with its `proposalId`. Say what it changes for members, its status,
   and for a rejected one the reviewer's reason. For an approved campaign, say what approval did, from the proposal's
   `result` when it has one, otherwise from whether the campaign is marketing (`is_marketing` in the payload): a normal
   one goes out at its scheduled time, a marketing one waits for a Super Admin. To see an older version, pass `version`;
   to see its history, call `<prefix>__list_proposal_versions`.
3. **Change one** (only while `pending_review`). Read the service's guide (`ux__get_authoring_guide` or
   `campaigns__get_authoring_guide`: `overview`, then the section for the change) first. Start from the proposal's
   current payload from `<prefix>__get_proposal`, make the change, explain it in plain words, then call
   `<prefix>__update_proposal` with the whole payload, not just the changed part. For a campaign, check the changed
   campaign with `campaigns__validate_campaign` until it answers `ok: true` before updating. A rejected proposal cannot
   be changed: start a new one with the edit-a-screen, create-a-screen or create-a-campaign skill.
4. **Roll back** (only while `pending_review`). Show the versions, confirm which one, then call
   `<prefix>__revert_proposal` with `proposalId` and `version`.
5. **Withdraw** (only while `pending_review`). Confirm with the user first, then call `<prefix>__withdraw_proposal`.
6. **Report back** the environment, the proposal id, its version and its status after any change.

## Rules

- **Never say a change is live.** `approved` is not live. Say "approved, waiting to be published" for an approved screen
  change, "approved, goes out at its scheduled time" for an approved normal campaign, "approved, waiting for Super Admin
  approval in Campaign Manager" for an approved marketing campaign, and "waiting for review" for `pending_review`.
- **A campaign approval can be refused.** The proposal goes back to `pending_review`. The approver saw the reason in the
  admin panel, and `campaigns__get_proposal` does not show it. Ask the user for the message, then follow "When approval
  is refused" in `campaigns__get_authoring_guide` section `errors`:
  - A level-380 marketing refusal needs no change, only an approver at 380 or above. Never switch `is_marketing` to get
    round it.
  - "already created campaign …" means withdraw the proposal, not update it.
  - Otherwise run `campaigns__validate_campaign` on the payload, fix the problem, validate again and update the
    proposal.
- Only the person who raised a proposal can change, roll back or withdraw it. A `403` means it is someone else's or the
  user's role cannot do this: tell them and do not retry.
- A `409` means the proposal is no longer waiting for review or changed since it was read: read it again with
  `<prefix>__get_proposal` and tell the user what changed.
- You can have up to 10 open proposals per service. A new one is refused with `429: open proposals limit reached` when
  you are at the limit: ask whether to withdraw one, fold the change into one, or wait for a reviewer.
- Never ask for, accept or paste a token. Sign-in is handled by the connector.
