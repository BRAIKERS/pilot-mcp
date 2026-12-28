---
name: meta-ads-campaign-duplication
description: "Duplicates Meta Ads campaigns, ad sets or ads through the Pilot MCP server, after explicit approval of the written plan: reads the source and its results, counts what it holds, copies it paused (the tools copy object by object beyond three, up to 10 ad sets and 50 ads, and list each copy or its error), then adjusts the copy's name, budget, targeting or schedule and reads it back, to test a new audience, market or budget without touching what works. Use when the user asks to copy, duplicate or clone a Meta campaign, ad set or ad, or to copy several ads into another ad set. Triggers: duplicate Meta campaign, copy ad set, clone Facebook campaign, copy ads to another ad set. Déclencheurs : dupliquer une campagne Meta, copier un ensemble de publicités, cloner une campagne Facebook, dupliquer des publicités dans un autre ensemble."
compatibility: "Requires the Pilot MCP server (https://app.pilot.braike.com/mcp) connected in the client and authorized on a workspace with a Meta ad account attached. Writes require the paid Pilot MCP plan."
metadata:
  pilot-mcp-server: "https://app.pilot.braike.com/mcp"
  pilot-mcp-tools: "meta_list_accounts meta_list_campaigns meta_list_adsets meta_list_ads meta_get_campaign meta_get_adset meta_get_ad meta_get_account_insights meta_copy_campaign meta_copy_adset meta_copy_ad meta_update_adset"
  pilot-mcp-read-only: "false"
---

# Meta Ads campaign duplication

Copy a Meta campaign, ad set or ad to test a variation, leaving the original untouched, from one approved plan. Answer in the user's language.

## Requirements

- **Required MCP server:** Pilot MCP (`https://app.pilot.braike.com/mcp`), authorized on the workspace that holds the account.
- **Optional MCP servers:** none.
- **Writes:** the write tools require the paid Pilot MCP plan and a workspace role that can write. If a write tool is not served, say so and return the steps for a person to duplicate in Meta Ads Manager.

## Tools

- `meta_list_accounts`: the Meta ad accounts attached to the workspace.
- `meta_list_campaigns`: campaigns, to find the source.
- `meta_list_adsets`: ad sets with `campaign_id`, to find the source, count what a campaign holds and find the copies.
- `meta_list_ads`: ads with `adset_id` and `campaign_id`, to count what the source holds.
- `meta_get_campaign`: one campaign's settings.
- `meta_get_adset`: one ad set's budget and targeting.
- `meta_get_ad`: one ad, to read back a copy.
- `meta_get_account_insights`: the source's recent results.
- `meta_copy_campaign`: copies a campaign, with its ad sets and ads when `deep_copy` is true, paused by default (write).
- `meta_copy_adset`: copies an ad set, with its ads when `deep_copy` is true, into the same or another campaign, paused by default (write).
- `meta_copy_ad`: copies an ad, optionally into another ad set, paused by default (write).
- `meta_update_adset`: adjusts the copy's name, budget, targeting or schedule (write).

## Confirmation

Every write changes a live account. Nothing in this skill spends: every copy is created paused.

1. Read the source just before writing with `meta_get_campaign` or `meta_get_adset`, and count its ad sets and ads.
2. Show the person the whole plan as a numbered list of writes: the exact source (name, ID, account), each copy to make and where, and each adjustment to the copies with the current and the new value.
3. Wait for an explicit yes. One yes covers the writes of the list shown, and nothing else. If the person prefers a yes per write, do that.
4. Make the writes in the order of the plan. A write that is not in the approved list needs a new yes.
5. Create every copy paused (`status: "PAUSED"`). Never activate a copy or touch the source in this skill.
6. Never delete anything, the source or a copy.
7. After the writes, read the copies back and show their settings next to the source's.
8. Stop at the first write that is refused or fails, report what exists with Meta's message, and do not try a workaround.

## Steps

1. Call `meta_list_accounts` and pick the account. Find the source with `meta_list_campaigns` or `meta_list_adsets`.
2. Read it with `meta_get_campaign` or `meta_get_adset`, and its results with `meta_get_account_insights` at its level over `last_30d`.
3. Count what the source holds with `meta_list_adsets` and `meta_list_ads`, and say the count in the plan. Meta copies at most three objects in one call; beyond that the tools copy object by object for you, up to 10 ad sets and 50 ads in one call.
4. Agree on the test with the person: what changes in the copy (audience, country, budget, schedule), and how long it runs.
5. Copy the source with its content:
   - campaign: `meta_copy_campaign` with `campaign_id`, `name` (a prefix put in front of the copied names), `deep_copy: true` and `status: "PAUSED"`;
   - ad set: `meta_copy_adset` with `adset_id`, optional `campaign_id`, `deep_copy: true` and `status: "PAUSED"`.
   When the copy was made object by object, the result carries `mode` set to `one_by_one` and lists each ad set and each ad with its copy or its error. Read that list: `success` is false as soon as one object could not be copied, and the others are kept.
6. Copy a source larger than 10 ad sets or 50 ads piece by piece, and say so in the plan with the number of writes:
   1. the campaign alone: `meta_copy_campaign` with `deep_copy: false`;
   2. each ad set with its ads into the copied campaign: `meta_copy_adset` with `campaign_id` and `deep_copy: true`.
7. To copy several ads into another ad set: one `meta_copy_ad` per ad with the target `adset_id`.
8. Adjust each copied ad set with `meta_update_adset` and `updates` holding `name`, `daily_budget`, `targeting` or `end_time`.
9. Read back with `meta_get_adset` and `meta_get_ad`.

## Output

1. **Source**: settings, what it holds and recent results.
2. **Copy**: IDs, paused status and settings, next to the source's.
3. **Test plan**: what is tested, for how long, and on which metric to judge it.
4. **Not done**: refused or skipped writes, with Meta's message.

## Rules

- A copy starts its own learning: it does not inherit the source's history.
- A copy keeps the budget of its source: a campaign copied with its ad sets doubles the planned spend once activated. Say the total daily budget of the copy.
- Two ad sets targeting the same people compete in the same auctions: say so when the copy only changes the budget.
- Meta refuses to copy an ad whose creative still uses the retired "standard enhancements" setting. Report it as it is: the ad has to be rebuilt from a new creative, by a person in Meta Ads Manager.
- Copying an ad set into a campaign whose objective differs from its own is refused by Meta.
- A lead form ad copied to another Page needs that Page to have accepted Meta's lead ads terms: ask before the plan.
- Budgets are integers in the currency's minor unit.

## Examples

- "Duplicate our best ad set to test it in Belgium."
- "Copie la campagne Black Friday en pause pour la relancer à Noël."
- "Duplique les 12 publicités de l'ensemble Prospection dans l'ensemble Lookalike."
