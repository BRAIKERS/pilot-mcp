---
name: meta-ads-campaign-setup
description: "Sets up a new Meta Ads campaign through the Pilot MCP server, after explicit approval of the written plan: drafts the plan first (objective, budget, ad sets with locations, ages, interests or audiences, optimization goal, ads from existing creatives), checks the audience size and Meta's minimum budget, then creates the campaign, the ad sets and the ads, all paused, and reads them back. Creates a conversion, lead form, app or conversation ad set with the pixel, event, Page or app read from the account, or by copying an existing ad set, and says upfront what the account lacks for the goal. Use when the user asks to create or launch a Meta, Facebook or Instagram campaign. Triggers: create Meta campaign, launch Facebook ads, new Instagram campaign. Déclencheurs : créer une campagne Meta, lancer des pubs Facebook, nouvelle campagne Instagram, mise en place Meta."
compatibility: "Requires the Pilot MCP server (https://app.pilot.braike.com/mcp) connected in the client and authorized on a workspace with a Meta ad account attached. Writes require the paid Pilot MCP plan."
metadata:
  pilot-mcp-server: "https://app.pilot.braike.com/mcp"
  pilot-mcp-tools: "meta_list_accounts meta_get_account meta_list_campaigns meta_list_adsets meta_list_pixels meta_search_targeting meta_estimate_reach meta_get_minimum_budgets meta_list_ad_creatives meta_create_campaign meta_create_adset meta_copy_adset meta_update_adset meta_create_ad meta_get_campaign meta_get_adset meta_get_ad"
  pilot-mcp-read-only: "false"
---

# Meta Ads campaign setup

Build a new Meta campaign from one approved plan, everything paused, for a person to review and activate. Answer in the user's language.

## Requirements

- **Required MCP server:** Pilot MCP (`https://app.pilot.braike.com/mcp`), authorized on the workspace that holds the account.
- **Optional MCP servers:** a document server to share the plan. None is needed.
- **Writes:** the write tools require the paid Pilot MCP plan and a workspace role that can write. If a write tool is not served, say so and return the plan as settings for a person to build in Meta Ads Manager.

## Tools

- `meta_list_accounts`: the Meta ad accounts attached to the workspace.
- `meta_get_account`: currency, time zone and status.
- `meta_list_campaigns`: existing campaigns, to avoid duplicates and to find a model.
- `meta_list_adsets`: existing ad sets; `champs: ["optimization_goal"]` shows which ones optimize for conversions or leads.
- `meta_list_pixels`: the pixels of the account.
- `meta_search_targeting`: targeting options (interests, locations) by name.
- `meta_estimate_reach`: estimated audience of a targeting spec.
- `meta_get_minimum_budgets`: the lowest daily budget Meta accepts.
- `meta_list_ad_creatives`: existing creatives to use in the ads.
- `meta_create_campaign`: creates a campaign, paused by default (write).
- `meta_create_adset`: creates an ad set, paused by default (write).
- `meta_copy_adset`: copies an existing ad set into the new campaign, paused by default (write).
- `meta_update_adset`: sets the copy's name, budget, targeting and dates (write).
- `meta_create_ad`: creates an ad, paused (write).
- `meta_get_campaign`: reads back the campaign created.
- `meta_get_adset`: reads back each ad set created or copied.
- `meta_get_ad`: reads back each ad created.

## What the tools can and cannot create

Say this before the plan, so that the person approves something that can be built.

- `meta_create_adset` sets a name, a budget, a bid, a targeting, an optimization goal, dates, the European Union payer and beneficiary, and what the ad set promotes: `promoted_object`, `destination_type` and `attribution_spec`.
- An ad set that optimizes for a conversion (`OFFSITE_CONVERSIONS`, `VALUE`), a lead form (`LEAD_GENERATION`, `QUALITY_LEAD`), an app (`APP_INSTALLS`) or conversations (`CONVERSATIONS`) needs `promoted_object`. Without it the tool refuses before anything is sent, and says which object is expected.
- Take the promoted object from the account, never from memory: the pixel from `meta_list_pixels`, the event the account already optimizes for from `meta_list_adsets` with `champs: ["optimization_goal", "promoted_object"]`. If the account has no pixel, no Page or no app for the goal, do not create a look-alike with another goal: say what is missing.
- Copying an existing ad set of the account into the new campaign remains the surest way to reuse a setting that already delivers: the copy keeps the pixel, the event, the Page or the product set of its source.
- A catalog ad set needs a product set: give its settings in the plan and say that a person checks the catalog in Meta before activating.

## Confirmation

Every write changes a live account. Nothing in this skill spends: everything is created paused.

1. Read the current state before writing: existing campaigns, so that nothing is duplicated.
2. Show the person the whole plan as a numbered list of writes: each object to create with its name, account and every setting, in the order they will be made.
3. Wait for an explicit yes. One yes covers the writes of the list shown, and nothing else. If the person prefers a yes per write, do that.
4. Make the writes in the order of the plan. A write that is not in the approved list needs a new yes.
5. Create everything paused: `status: "PAUSED"` on the campaign, the ad sets and the copies; ads are created paused. Never activate anything in this skill.
6. Never delete anything. If a piece is wrong, stop and tell the person.
7. After the writes, read each object back and show it.
8. Stop at the first write that is refused or fails, report what exists so far with Meta's message, and do not try a workaround.

## Steps

1. Ask for what is missing, three questions at most: objective, daily budget, market. Take the rest from the account and say which default was used.
2. Call `meta_list_accounts`, `meta_get_account`, `meta_list_campaigns`, `meta_list_pixels` and `meta_list_adsets` with `champs: ["optimization_goal"]`.
3. Build the targeting: `meta_search_targeting` with `type: "adinterest"` or `"adgeolocation"` and `q`, then `meta_estimate_reach` with the `targeting_spec`. Check the daily budget against `meta_get_minimum_budgets`.
4. Pick creatives with `meta_list_ad_creatives`. Creating a new creative is out of this skill.
5. Show the plan and get it approved: campaign name and objective, special ad categories if any, each ad set (name, budget in minor unit, targeting, optimization goal, schedule, created or copied from which ad set), each ad (name, creative).
6. Build:
   1. `meta_create_campaign` with `name`, `objective`, `status: "PAUSED"` and `special_ad_categories`. The tool sets no campaign budget: budgets live on the ad sets.
   2. Per ad set created from scratch: `meta_create_adset` with `campaign_id`, `name`, `daily_budget`, `targeting`, `optimization_goal`, `billing_event`, `status: "PAUSED"`, and `dsa_beneficiary` and `dsa_payor` when the ad set targets the European Union. For a conversion ad set add `promoted_object: { "pixel_id": "...", "custom_event_type": "PURCHASE" }` (or `{ "pixel_id": "...", "custom_conversion_id": "..." }`) and `destination_type: "WEBSITE"`; for a lead form, `promoted_object: { "page_id": "..." }` and `destination_type: "ON_AD"`. Set `attribution_spec` only when the person asks for a window other than Meta's default.
   3. Per ad set built from a model: `meta_copy_adset` with `adset_id` (the model), `campaign_id` (the new campaign), `deep_copy: false` and `status: "PAUSED"`, then `meta_update_adset` on the copy with `updates` holding `name`, `daily_budget`, `targeting`, `start_time` and `end_time`.
   4. `meta_create_ad` per ad with `adset_id`, `name` and `creative: { "creative_id": "..." }`.
7. Read back with `meta_get_campaign`, `meta_get_adset` and `meta_get_ad`.

## Output

1. **Plan**: every write, for approval.
2. **Built**: each object created, with its ID and paused status.
3. **Not built**: what the tools cannot create, as settings for a person.
4. **Before activating**: what a person should check (conversion event, ad review, budget), and that activating starts spend.

## Rules

- Budgets are integers in the currency's minor unit: 30.00 EUR per day is `3000`.
- In every `targeting`, set `advantage_audience` to `1` or `0` under the key `targeting_automation`: Meta asks for an explicit choice when an ad set is created. Use `1` unless the person wants strict targeting, and say which one was used.
- Do not put Instagram Explore, Messenger Stories or Facebook video feeds in a list of placements: Meta retired them. Leave placements out for automatic placements.
- Copying an ad set into a campaign whose objective differs from its source is refused by Meta: pick a model under the same objective.
- A campaign in a special ad category (housing, employment, financial products, social issues) needs the category on the campaign, and cannot use lookalike audiences: ask when the subject suggests it.
- Audience sizes are Meta's estimates, given as bounds.
- Never invent a claim or an offer for the ads.

## Examples

- "Create a Meta traffic campaign for our new collection, two ad sets, paused."
- "Monte une campagne Meta de prospection en France, 50 euros par jour, en pause."
- "Prépare la campagne de ventes de Noël sur le modèle de l'ensemble Prospection FR, je l'activerai moi-même."
