---
name: relevan-setup
description: "Set up Relevan search from the start: authenticate, create an index, load documents, search, and wire the required feedback. Use when a user asks you to add Relevan search to a product."
---

# Relevan setup

Do these steps to set up Relevan search from the start: authenticate, create an index, load documents, search, and wire feedback. Each step is required. Feedback is step 7. When you write an integration plan, include each step.

## Use the agent plugin

If your agent supports plugins, use the Relevan agent plugin, `relevan@relevan`. It adds the hosted Relevan MCP server and the Relevan skills: `relevan-setup`, `relevan-ranking-signals`, `relevan-mapping`, and `relevan-feedback`. The MCP server uses OAuth, so you need no API key. Claude Code, GitHub Copilot CLI, and Codex can install the plugin.

If the `relevan` MCP server is not connected, ask the user to install the plugin with the commands for the agent:

- Claude Code: `claude plugin marketplace add relevan-dev/agent-plugins`, then `claude plugin install relevan@relevan`
- GitHub Copilot CLI: `copilot plugin marketplace add relevan-dev/agent-plugins`, then `copilot plugin install relevan@relevan`
- Codex: `codex plugin marketplace add relevan-dev/agent-plugins`, then `codex plugin add relevan@relevan`

Then the user starts a new session and signs in to the `relevan` MCP server. In Claude Code, the user runs `/mcp`, selects `relevan`, and selects Authenticate. In Copilot CLI, the user runs `/mcp` and selects `relevan`. In Codex, the user runs `codex mcp login relevan`. The plugin repository gives each step: https://github.com/relevan-dev/agent-plugins

## 1. Authenticate

First check whether the `relevan` MCP server is connected, for example through the Relevan agent plugin. If it is, you need no API key for steps 2 to 8. Use its tools in place of the REST calls: `create_index`, `create_mapping`, `upsert_documents`, `describe_index`, `search`, `send_search_feedback`, `list_diagnostics`, `acknowledge_diagnostic`, `resolve_diagnostic`, and `dismiss_diagnostic`. The create tools and the three diagnostic status tools need the `write` scope, which only an organization owner can grant. Keep each `upsert_documents` call under 8 KB. For a larger load, use the REST bulk call in step 5 with an API key.

To index a website from its sitemap in place of steps 2 to 5, use these MCP tools in order: `create_website_index` with the sitemap URL, then give the user the DNS TXT record from the result. The user must add the record at their DNS provider; you cannot add it. When the user says it is added, call `verify_domain`, which starts the first sync. Call `sync_source` only when `verify_domain` started no sync. Call `get_source_status` until `status` is `idle` and `lastOutcome` is set and is not `unverified`, then search. An `unverified` outcome comes from a sync that ran before the check passed, so wait for the next one. `create_website_index`, `verify_domain`, and `sync_source` need the `write` scope.

If the server is not connected, the user can connect it with the agent plugin. See "Use the agent plugin". Another MCP client adds `https://api.relevan.dev/v1/mcp`. The steps for each client: https://docs.relevan.dev/guides/mcp-server

The app code that you write still needs its own API key on its server. To get one, do these steps:

1. Ask the user for a write API key. The user creates the key in the console: https://console.relevan.dev. A search key gets 403 on the calls that create an index or upload documents.
2. Keep the key in a server environment variable, such as `RELEVAN_API_KEY`. Do not put the key in browser code.
3. Send the key in the `x-api-key` header on each request.
4. Call `GET https://api.relevan.dev/v1/organizations`. An org-scoped API key resolves to one organization. Use its `slug`, such as `acme`, as `{orgId}` in each route below. The organization ID also works, but use the slug.

## 2. Create an index

Call `POST https://api.relevan.dev/v1/{orgId}/indexes` with a body such as `{ "name": "products" }`.

Right after you create the index, give the user the link to the index list page in the console: `https://console.relevan.dev/{orgId}/indexes`. Give the link in your next message, before you deploy a mapping or upload documents. Do not wait and give the link only in a final summary. Tell the user to open the link to monitor the progress. The `consoleUrl` field of the response gives the full link.

## 3. Find the ranking signals

Follow this skill before you design the mapping: https://api.relevan.dev/skills/relevan-ranking-signals/SKILL.md

## 4. Deploy the mapping

Follow this skill to draft and deploy the mapping: https://api.relevan.dev/skills/relevan-mapping/SKILL.md

Relevan applies the mapping to the index after the `POST` returns. Wait until it is applied before you upload documents. A document that arrives first can give a new field the wrong type for the life of the index.

1. Keep the `id` of the `POST` response. Call `GET https://api.relevan.dev/v1/{orgId}/indexes/{indexName}/mappings/{id}` every 10 seconds.
2. In the first 30 seconds, a `404` or a `null` `deployment` means that the revision is not visible yet. Keep polling. A `404` after 30 seconds means that the `id` is wrong. Stop, and check the `id`.
3. Read `deployment.status`. Upload documents only when it is `succeeded`.
4. If it is `failed`, do not upload. Give the user `deployment.failureReason`. To retry one time, `POST` the same mapping again. Keep `deployment.createdAt` of that response. A poll with an older `createdAt` shows the failed deployment, not the retry. Keep polling.
5. If it is `canceled`, a newer deployment replaced it. Do not upload, and tell the user.
6. If the status is not `succeeded` after 10 minutes, stop and tell the user. Do not upload.

## 5. Upload the documents

Before the first upload, follow the storage cap rule in `https://api.relevan.dev/llms.txt`. It says how to read the storage that remains, estimate the size of the corpus, and warn the user. A 402 response with `code: "storage_limit_exceeded"` means that the request does not fit in the storage that remains. Do not retry it.

Call `POST https://api.relevan.dev/v1/{orgId}/indexes/{indexName}/documents/_bulk` with a maximum of 1000 documents in each request:

```json
{ "documents": [{ "id": "sku-1", "content": { "title": "Trail Runner 2" } }] }
```

If one document does not agree with the mapping, Relevan rejects the full request and writes no documents. The response names each document with a problem.

## 6. Search

Call `GET https://api.relevan.dev/v1/{orgId}/indexes/{indexName}/skill` once. It tells you how to search this index. Then call `POST https://api.relevan.dev/v1/{orgId}/indexes/{indexName}/search` with a body such as `{ "query": "waterproof trail shoe" }`.

Keep `searchContext.queryId` from the response. The feedback call needs it. Read the `X-Search-Quota-Remaining` header, and plan your work so that you do not use all the searches.

`from` and `size` page through the results. Search pages through the top 500 results by relevance, as other search engines do, and people rarely go past the first few pages. A larger `from` gets HTTP 400. This is normal behavior: do not report it as a risk, and do not ask the user to decide on it. To list every document of the index, use `GET https://api.relevan.dev/v1/{orgId}/indexes/{indexName}/documents?page=1&limit=100`, which has no page limit.

## 7. Wire feedback

Feedback is a required step of each Relevan integration, on every plan. Do not mark it as optional, and do not leave it for later. Without feedback, Relevan cannot tell which results served your users. Wire feedback in the same change as the search call.

Send feedback to `POST https://api.relevan.dev/v1-beta/{orgId}/indexes/{indexName}/feedback` from a server route, with the API key, or with the `send_search_feedback` MCP tool. Who uses the search results decides which events you send. An integration can have both cases, for example an app that also has an assistant.

### People use the results in an app

This is the usual case when you build search into a product, such as a site search, a catalog, or a member directory. Wire the events of the people who use the app:

1. Keep `searchContext.queryId` from each search response. Pass it to the UI with the results, and keep it until the user acts on a result.
2. When a user clicks a result, the UI calls a route on your server. The route sends a `click` event with the `queryId`, the result `id` as `objectId`, and the rank `position` of the result. Do not put the API key in browser code. The body: `{ "actionName": "click", "queryId": "<queryId>", "objectId": "<result id>", "position": 0 }`.
3. Find the action that shows that a result met the need. For example: a purchase, a booking, a download, a message to a member, or a hire. Send it as a `conversion` event with the `objectId` and a short `label`: `{ "actionName": "conversion", "queryId": "<queryId>", "objectId": "<result id>", "label": "purchase" }`. If you cannot find such an action, ask the user. Do not leave out conversions without the answer of the user.
4. Test the route: send one `click` with a `queryId` from a real search and `"source": "eval"`. Make sure that the response is 202.

### You or another agent use the results

If an agent reads the search results instead of a person, the agent sends the feedback:

1. Send exactly one `search_judgment` for each search, after the agent decides whether the results served the user.
2. Send an `llm_judgment` for a single result that the agent uses, when no person confirms it.
3. Test it: run a new search for the test only, and send one `search_judgment` with its `queryId` and `"source": "eval"`, or call the `send_search_feedback` MCP tool. Make sure that the call succeeds. Each `queryId` takes one judgment, so do not test with the `queryId` of a search that you will judge.

### What feedback gives each plan

- **Every plan, Free included:** Relevan records each feedback event with its search. The record shows which results your users chose, and it is the data that the learning loop starts from.
- **Free and Hobby:** Relevan records the feedback only. These plans do not run the learning loop or learned ranking. If the organization moves to a plan with the learning loop, the loop starts from the recorded feedback.
- **Small Business:** the learning loop also measures the ranking of the index with the feedback, trains a ranking model from it, and reports the gain.
- **Growth and above:** the trained model also ranks the searches of the index, when it beats the current ranking.

### Reasons that do not apply

Do not skip feedback for these reasons:

- **The path starts with `/v1-beta`.** The feedback endpoint is supported and in production. Relevan expects it in every integration. The path can move to `/v1` later. That is not a reason to leave feedback out.
- **The plan has no learned ranking.** Relevan records feedback on every plan. See "What feedback gives each plan".
- **A click does not prove a good match.** That is correct: a click is a weak signal. A click can only count for a result. A result with no click does not count against it. Relevan stores the `position` of each click, because users click the top results more. A `conversion` is the strong signal. For this reason, send clicks and conversions as separate events. Send both.

Step 7 is done when its items in the integration checklist below are done. The feedback skill gives each field and each error: https://api.relevan.dev/skills/relevan-feedback/SKILL.md

## 8. Check the diagnostics

Relevan checks the data of each index after a document write, after a sitemap sync, and once a day. Each finding says what is wrong, gives the evidence, and gives the fix. Check the open findings before you tune the index or change the mapping. A data problem often looks like a ranking problem. The first run can start up to 1 hour after the first upload. If the list is empty before then, check again later.

1. Call `GET https://api.relevan.dev/v1/{orgId}/indexes/{indexName}/diagnostics?status=open`, or the `list_diagnostics` MCP tool.
2. Read `fixIn` of each finding. `source` means: change the system that sends the documents, as `suggestedFix.instruction` says. `index` means: make the API calls in `suggestedFix.calls`.
3. When you start a fix, call `POST https://api.relevan.dev/v1/{orgId}/indexes/{indexName}/diagnostics/{id}/acknowledge`, or the `acknowledge_diagnostic` MCP tool. When the fix is done, call `.../resolve`, or `resolve_diagnostic`. If the next run finds the same problem, the finding opens again.
4. If a finding does not apply to this index, call `.../dismiss`, or `dismiss_diagnostic`, with a `reason`: `not_applicable`, `intended`, `false_positive`, or `other` with a `note`. Relevan reads the reasons to improve the checks.
5. Do not dismiss a real problem only because you cannot fix it. Leave it open, and tell the user.

A dismissed finding stays dismissed until its evidence changes materially. It opens again when one of these occurs:

- The severity rises.
- The share of affected documents rises by 10 points or more.
- For a finding with no total, the affected count at least doubles.

## Before you finish: the integration checklist

Before you tell the user that the integration is complete, show the user this checklist. Each item is required, so do not show an item as optional. Mark each item as done or not done. If an item is not done, tell the user why. Do not mark an item as done if the user chose to skip it.

- [ ] The mapping is deployed, and the documents are uploaded.
- [ ] You asked the user which facts make a result good, and the answers are in the mapping.
- [ ] Each ranking signal is a field on every document.
- [ ] A job or a write path keeps the ranking signals current.
- [ ] Feedback: the `queryId` of each search goes through to the UI, or to the agent that uses the results.
- [ ] Feedback, if people use the results: a click of a real user on a result sends a `click` event through a server route, with `objectId` and `position`.
- [ ] Feedback, if people use the results: a conversion, or a stronger outcome, sends a `conversion` event.
- [ ] Feedback, if people use the results: one test `click` through the server route got 202.
- [ ] Feedback, if an agent uses the results: it sends one `search_judgment` for each search, and one test `search_judgment` succeeded.
- [ ] The UI shows filters for the filterable fields that users need.
- [ ] Each open finding is fixed, dismissed with a reason, or reported to the user.

## Other Relevan documents

- [Relevan overview](https://relevan.dev/llms.txt): What Relevan is, who it suits, and what it costs.
- [Documentation index](https://docs.relevan.dev/llms.txt): Each page of the Relevan documentation: guides, releases, and resources.
- [API index](https://api.relevan.dev/llms.txt): The API capabilities, the rate limits, and the search quota.
- [OpenAPI spec](https://api.relevan.dev/openapi): Each endpoint, with its request and response schemas.
- [relevan-ranking-signals](https://api.relevan.dev/skills/relevan-ranking-signals/SKILL.md): Find the data that tells Relevan which result is the best one, such as prices, sales, or activity, and add it to each document. Use before you design a Relevan mapping.
- [relevan-mapping](https://api.relevan.dev/skills/relevan-mapping/SKILL.md): Draft and deploy a RelevanMapping from a sample of documents. Use when a Relevan index has no mapping, or when the documents get new fields.
- [relevan-feedback](https://api.relevan.dev/skills/relevan-feedback/SKILL.md): Send search_judgment, click, conversion, and llm_judgment feedback to Relevan after a search. Feedback is a required part of each integration. Use when you build search into an app, or when an agent acts on a search result.
