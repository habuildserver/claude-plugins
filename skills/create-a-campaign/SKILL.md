---
name: create-a-campaign
description: Use when someone wants a new WhatsApp message or app push notification sent to members as a campaign in Habuild, such as a scheduled reminder or announcement. Claude builds the campaign from a template that already exists, checks it, and sends it as a proposal to approve in the admin panel. Nothing is created or sent to members from Claude. Not for changing what an app screen shows (edit-a-screen / create-a-screen), and not for changing an existing campaign.
---

# Create a campaign

## What this does

You describe a campaign: what it is for, which saved template it sends, who gets it and when. Claude finds the template,
fills in its variables, sets the schedule and the audience, checks the whole campaign, shows it to you in plain words,
and sends it as a **proposal**.

A proposal is a request, not a campaign. **Nothing is created and nothing is sent to members until the proposal is approved in the
admin panel.**

- **Normal (non-marketing) campaign:** you may approve your own proposal in the admin panel. On approval the campaign is
  created and goes out at its scheduled time.
- **Marketing campaign:** it needs an approver at level 380 or above (you may approve your own if you are at 380 or
  above). On approval it is created as waiting for approval (`approval_requested`), and a Super Admin must still approve
  it in Campaign Manager before anything is sent.

Claude cannot approve, send or skip review.

Campaigns are built only from **templates that already exist** (WhatsApp or push). Claude cannot create or edit a
template, and cannot change, pause or delete an existing campaign: those stay in the admin panel.

## Tools

The tools come from the Habuild connector. Their names end in the names below; the app you use may add a prefix in front
(for example `mcp__habuild__campaigns__list_templates`). Match on the ending. If a tool you need is missing, tell the user
which one and stop: do not work around it.

**Production or staging.** The same tools come from two connectors: `habuild` (production) and `habuild-staging`
(staging). Follow the `choose-environment` skill: settle the environment before the first tool call (ask "Production
or staging?" when both are connected and the user has not said), use only that connector's tools for the whole task,
and name the environment in every report. Ids and proposals never carry across environments.

| Tool | Used for |
|---|---|
| `campaigns__get_authoring_guide` | The rules for writing a campaign. Always read first. |
| `campaigns__find_campaigns` | Existing campaigns: avoid duplicates and follow the naming in use |
| `campaigns__list_templates`, `campaigns__get_template` | Which saved templates exist, their text, variables and readiness |
| `campaigns__list_dynamic_values` | Member data a variable can be filled from (such as the member's name) |
| `campaigns__list_audience_columns` | What the audience can be filtered on |
| `campaigns__list_segments` | Saved audiences (segments) to reuse |
| `campaigns__preview_audience` | How many members the audience reaches |
| `campaigns__validate_campaign` | Check the whole campaign before sending it for review |
| `campaigns__send_test_to_me` | Send a test of the message to your own phone or devices |
| `campaigns__propose_campaign` | Send the campaign as a proposal |
| `campaigns__list_my_proposals`, `campaigns__get_proposal`, `campaigns__update_proposal` | Check or change your open proposals |

## Steps Claude follows

1. **Get the brief.** Ask for anything missing, a few questions at a time:
   - the campaign's **name** and **identifier** (its short id, such as `yoga-everyday-orientation-day3`)
   - **type**: free or paid
   - **tag** (such as `orientation`)
   - **channel**: WhatsApp or push
   - whether it is **marketing**
   - the **template** to send and what goes in each of its variables
   - the **schedule**, in IST: once on a date and time, between two dates, or ongoing, at which times and on which days
   - the **audience**: either conditions (such as "day 3 members of challenge 412") or a saved segment
2. **Read the guide first.** Call `campaigns__get_authoring_guide` with `section: "overview"`, then the sections the
   campaign needs: `templates`, `variables`, `schedule`, `audience`, plus `push` for push, `marketing` for marketing and
   `testing` before a test. When a check fails, read `errors`.
   Never write a campaign before reading the guide.
3. **Look for duplicates.** Call `campaigns__find_campaigns` with the name or identifier. If a similar campaign exists,
   tell the user and ask whether to go on. Follow the naming the existing campaigns use.
4. **Pick the template.** `campaigns__list_templates` for the channel, then `campaigns__get_template` for the one chosen.
   Show its text and its variables. If the template is not ready on some WhatsApp accounts, say so plainly. If no
   template fits, say so: Claude cannot make one.
5. **Fill the variables.** Each variable is either fixed text or member data from `campaigns__list_dynamic_values`. Every
   variable the template has needs an entry; use only the names the template returns.
6. **Set the audience.** Build conditions from `campaigns__list_audience_columns`, or pick a segment from
   `campaigns__list_segments`. Call `campaigns__preview_audience` and tell the user how many members it reaches (for push
   this counts members who pass the device-status filter, not devices).
7. **Check the campaign.** Call `campaigns__validate_campaign` with the whole campaign. Until it answers `ok: true`, explain
   each error in plain words, fix it (asking the user when the fix is their choice), and check again. Also tell the user
   every warning, the first send time in IST, the reach, and the message as members will see it.
8. **Describe the campaign in plain words** and confirm before sending: name, type, channel, marketing or not, template
   and filled message, schedule in IST, audience and reach, warnings.
9. **Offer a test.** Ask whether they want a test message. Only on a yes, call `campaigns__send_test_to_me`: it goes to
   the user's own phone (WhatsApp) or own devices (push). Member-data variables need a sample `value` for the test. Report
   what came back: delivered (accepted for sending, not proof it arrived: ask the user to check), no phone on file (an
   admin must add one to their account), no device (sign in to the Habuild app and allow notifications), or failed. If
   the call fails with `502` or times out, ask the user to check their phone before trying again: every call sends again.
10. **Send the proposal** with `campaigns__propose_campaign`: the campaign as `payload`, a short `title` that starts with a
    verb and says what members get, and a `description` the approver can act on (who it reaches, when, anything to
    check, such as accounts where the template is not ready).
11. **Report back:** the environment, the proposal id and its status, `pending_review`. Say it is waiting for review in
    the admin panel, and what approval will do: a normal campaign goes out at its scheduled time once approved; a
    marketing one also needs a Super Admin in Campaign Manager.

## Rules

- **Until the proposal is approved, never say the campaign is live, created, scheduled or sent.** It is a proposal
  waiting for review. Use the words "waiting for review".
- **Always validate before proposing.** Never call `campaigns__propose_campaign` until `campaigns__validate_campaign`
  answers `ok: true` for exactly what you send.
- **Use only what the tools return.** Templates, variable names, audience columns, operators, segments and dynamic values
  all come from the tools. If something the user wants does not exist, say so plainly instead of guessing.
- **Never ask for, accept or show a phone number or email address.** The test goes to the user's own phone or devices;
  there is no way to send it to someone else from Claude.
- **Times are IST.** Ask for and show every time in IST.
- You can have up to 10 open proposals per service. If the request belongs in one you already have open, ask whether to
  fold it in with `campaigns__update_proposal` or raise a new one. If the proposal is refused with
  `429: open proposals limit reached`, show the user their open proposals (`campaigns__list_my_proposals`) and ask
  whether to withdraw one, fold this change into one, or wait for a reviewer.
- If a tool answers `403`, the user's role cannot do this: tell them and do not retry. `422` names the field to fix:
  fix it and validate again. Other `429`s mean a limit was reached: tell them when it resets.
- If approval is refused, the proposal is back to `pending_review` and the reason shows only in the admin panel. Ask the
  user for it and follow the guide's `errors` section: usually fix the campaign, validate again and send
  `campaigns__update_proposal`; a marketing refusal for the approver's level needs no fix, only another approver: never
  switch `is_marketing` to get round it.
- Never ask for, accept or paste a token. Sign-in is handled by the connector.
