---
name: meta-ads-budget-and-status-management
description: "Changes Meta Ads budgets and statuses through the Pilot MCP server, after explicit approval: reads the campaigns or ad sets, their budgets, their results and Meta's minimum budget, then changes a daily or lifetime budget, pauses or activates a campaign, ad set or ad, or moves an end date, and reads the result back. Handles a series in one approved batch: up to 50 ad set budgets raised or cut by the same percentage or set to the same amount, up to 50 objects paused or activated, with the before and after of each. Proposes budget changes in steps of 20% at most. Use when the user asks to raise or lower Meta budgets, pause or restart campaigns, or stop ads. Triggers: change Meta budget, lower all budgets by 15%, pause Facebook campaigns, activate ad sets, stop Meta ads. Déclencheurs : changer le budget Meta, baisser tous les budgets de 15 %, mettre en pause des campagnes Facebook, activer des ensembles de publicités, arrêter des publicités Meta."
compatibility: "Requires the Pilot MCP server (https://app.pilot.braike.com/mcp) connected in the client and authorized on a workspace with a Meta ad account attached. Writes require the paid Pilot MCP plan."
metadata:
  pilot-mcp-server: "https://app.pilot.braike.com/mcp"
  pilot-mcp-tools: "meta_list_accounts meta_list_campaigns meta_list_adsets meta_list_ads meta_get_campaign meta_get_adset meta_get_account_insights meta_get_minimum_budgets meta_update_campaign meta_update_adset meta_update_ad meta_bulk_update_budgets meta_bulk_pause_ads meta_bulk_activate_ads"
  pilot-mcp-read-only: "false"
---

# Meta Ads budget and status management

Apply the budget or status changes the user asked for, safely: read first, show every change, wait for a yes, write, read back. One object or a series of fifty follow the same path. Answer in the user's language.

## Requirements

- **Required MCP server:** Pilot MCP (`https://app.pilot.braike.com/mcp`), authorized on the workspace that holds the account.
- **Optional MCP servers:** a team messaging server to log the change. None is needed.
- **Writes:** the write tools require the paid Pilot MCP plan and a workspace role that can write. If a write tool is not served, say so and return the list of changes for a person to apply by hand in Meta Ads Manager.

## Tools

- `meta_list_accounts`: the Meta ad accounts attached to the workspace.
- `meta_list_campaigns`: campaigns with status, objective and budget.
- `meta_list_adsets`: ad sets with status and budget.
- `meta_list_ads`: ads with status.
- `meta_get_campaign`: one campaign with its budget, to read before and after.
- `meta_get_adset`: one ad set with its budget, to read before and after.
- `meta_get_account_insights`: recent results of the object.
- `meta_get_minimum_budgets`: the lowest daily budget Meta accepts.
- `meta_update_campaign`: changes a campaign's status, budget, spend cap or stop time (write).
- `meta_update_adset`: changes an ad set's status, budget, bid or end time (write).
- `meta_update_ad`: changes an ad's status (write).
- `meta_bulk_update_budgets`: changes the daily budget of up to 50 ad sets in one call, by a percentage or to a fixed amount; each result gives the previous and the new budget (write).
- `meta_bulk_pause_ads`: pauses up to 50 objects of one type (ad, ad set or campaign) in one call (write).
- `meta_bulk_activate_ads`: activates up to 50 objects of one type in one call (write).

## Confirmation

Every write changes a live account and its spend. For each one:

1. Read the current state just before writing with `meta_get_campaign`, `meta_get_adset`, `meta_list_adsets` or `meta_list_ads`.
2. Show the person every change as a table: the exact object (name, ID, account), the current value, the proposed value and the difference in percent, with amounts in the account currency. For a series, the table holds one line per object and the total daily budget before and after.
3. Wait for an explicit yes. One yes covers the lines of the table shown, and nothing else. A change that is not in the table needs a new yes.
4. Activation is never bundled with another change: it starts spend, so it gets its own table, with the daily spend it unlocks, and its own yes.
5. Never delete or archive anything: `PAUSED` is the reversible way to stop. The statuses `ARCHIVED` and `DELETED` are out of this skill.
6. After the writes, show the before and the after of each object as the tools read them back; the tools also report when Meta did not apply a value.
7. A single write that is refused or fails stops the skill. In a series, the bulk tools go on with the other objects: report each failure with Meta's message, and do not retry it or try a workaround.

## Steps

1. Call `meta_list_accounts` and pick the account. Find the object with `meta_list_campaigns`, `meta_list_adsets` or `meta_list_ads`.
2. Find where the budget lives: on the campaign (campaign budget) or on each ad set. Changing the wrong level does nothing or is refused.
3. Call `meta_get_account_insights` at the object's level with `date_preset: "last_7d"` to show its recent results, and `meta_get_minimum_budgets` before any budget cut.
4. Present the change as in Confirmation and wait for the yes.
5. Write one object:
   - campaign: `meta_update_campaign` with `campaign_id` and `updates` holding `status`, `daily_budget`, `lifetime_budget`, `spend_cap` or `stop_time`;
   - ad set: `meta_update_adset` with `adset_id` and `updates` holding `status`, `daily_budget`, `lifetime_budget` or `end_time`;
   - ad: `meta_update_ad` with `ad_id` and `updates: { "status": "PAUSED" }` or `"ACTIVE"`.
6. Write a series in one call per kind of change:
   - ad set daily budgets: `meta_bulk_update_budgets` with `adset_ids` (50 at most) and `budget_change: { "type": "percent", "amount": -15 }` for the same percentage on each, or `{ "type": "fixed", "amount": 5000 }` for the same amount on each. An ad set without a daily budget of its own (lifetime budget, or campaign budget) is left untouched and reported, and so is an ad set whose change would exceed 20%;
   - pauses: `meta_bulk_pause_ads` with `object_type` (`ad`, `adset` or `campaign`) and `ids` (50 at most);
   - activations: `meta_bulk_activate_ads` with `object_type` and `ids`, after their own yes;
   - campaign budgets, lifetime budgets or a different amount per object: one `meta_update_campaign` or `meta_update_adset` per object, all listed in the same approved table.
7. Read back and show the result, object by object.

## Output

1. **Change proposed**: object, current value, new value, recent results.
2. **Change done**: before and after, read back from Meta.
3. **Not done**: anything refused, as a change a person can apply by hand.

## Rules

- Budgets are integers in the currency's minor unit: 50.00 EUR per day is `5000`.
- A budget moves by 20% at most in one change, up or down, and a bid or cost cap by 15% at most. The tools enforce it: a larger change is refused, nothing is sent, and the refusal gives the largest step allowed. Beyond that step an ad set can go back to learning and the effect of the change cannot be read. When the person asks for more (double it, cut it in half), say so and propose the step now and the next one a few days later, once delivery has settled. Do not split one large change into several writes on the same day.
- A budget is never set at a level that carries none: a daily budget on a campaign whose budget lives on its ad sets, or on an ad set that has a lifetime budget, is refused. Change the value where it lives, or say that a person changes the structure in Meta Ads Manager.
- To cut spend hard and at once, pause: do not divide a budget by two.
- Meta accepts about four budget changes per hour on one ad set: do not write the same budget twice in a row.
- Activating an object starts spend at once: say the daily spend it unlocks before the yes.
- Never cut a budget below Meta's minimum.

## Examples

- "Raise the daily budget of the Retargeting ad set to 60 euros."
- "Baisse de 15 % le budget de tous les ensembles de la campagne Prospection."
- "Mets en pause les 20 publicités qui n'ont rien vendu ce mois-ci."
- "Mets en pause la campagne Meta Notoriété hiver."
- "Coupe la publicité qui a le pire coût par achat dans l'ensemble Lookalike."
