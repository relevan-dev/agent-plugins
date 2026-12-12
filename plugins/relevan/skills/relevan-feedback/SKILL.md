---
name: relevan-feedback
description: "Send search_judgment, click, conversion, and llm_judgment feedback to Relevan after a search. Feedback is a required part of each integration. Use when you build search into an app, or when an agent acts on a search result."
---

# Relevan feedback

Feedback is a required step of each Relevan integration, on every plan. Do not mark it as optional, and do not leave it for later. Without feedback, Relevan cannot tell which results served your users.

An agent that searches but never reports what happened teaches Relevan nothing. There are two cases, and an integration can have both:

- You build search into an app that people use. Wire the `click` and `conversion` events of the people. See "Add feedback to an app".
- You, or another agent, use the search results. Send `search_judgment` and `llm_judgment`. See "Feedback from an agent".

## The endpoint

`POST https://api.relevan.dev/v1-beta/{orgId}/indexes/{indexName}/feedback`

`{orgId}` is your organization slug, such as `acme` (the organization ID also works). Get it from the `slug` field of `GET https://api.relevan.dev/v1/organizations`.

The endpoint is supported and in production. Relevan expects it in every integration.

Send one of four feedback types:

- `search_judgment`: an agent judged the whole search. Send exactly one for each search.
- `click`: an end user picked this result.
- `llm_judgment`: an agent judged this result relevant, without a person to confirm it.
- `conversion`: a closing event, such as a purchase or a hire, confirmed this result.

A `queryId` must come from a search on the same index in the last 7 days. With a `queryId`, send feedback only on the results of that search: `objectId` and each `results[].objectId` must be a result `id` from that response. Otherwise the request gets 400 and Relevan records nothing. This rule does not apply to `conversion`: a conversion can come weeks after the search, or cover results of several searches.

## What feedback gives each plan

- **Every plan, Free included:** Relevan records each feedback event with its search. The record shows which results your users chose, and it is the data that the learning loop starts from.
- **Free and Hobby:** Relevan records the feedback only. These plans do not run the learning loop or learned ranking. If the organization moves to a plan with the learning loop, the loop starts from the recorded feedback.
- **Small Business:** the learning loop also measures the ranking of the index with the feedback, trains a ranking model from it, and reports the gain.
- **Growth and above:** the trained model also ranks the searches of the index, when it beats the current ranking.

## Reasons that do not apply

Do not skip feedback for these reasons:

- **The path starts with `/v1-beta`.** The feedback endpoint is supported and in production. Relevan expects it in every integration. The path can move to `/v1` later. That is not a reason to leave feedback out.
- **The plan has no learned ranking.** Relevan records feedback on every plan. See "What feedback gives each plan".
- **A click does not prove a good match.** That is correct: a click is a weak signal. A click can only count for a result. A result with no click does not count against it. Relevan stores the `position` of each click, because users click the top results more. A `conversion` is the strong signal. For this reason, send clicks and conversions as separate events. Send both.

## Add feedback to an app

When you build search into an app, add the feedback calls in the same change as the search call:

1. Keep `searchContext.queryId` from each search response. Pass it to the UI together with the results.
2. When an end user clicks a result, send a `click` event with the `queryId`, the result `id` as `objectId`, and the rank `position`.
3. When a closing event occurs, such as a purchase or a hire, send a `conversion` event with a short `label`. Each product has an action that shows that a result met the need. If you cannot find it, ask the user.
4. Send feedback from a server route. Do not put the API key in browser code.
5. Test the route: send one `click` with a `queryId` from a real search and `"source": "eval"`. Make sure that the response is 202.

```ts
// Server route. The browser calls this route when the user clicks a result.
await fetch("https://api.relevan.dev/v1-beta/{orgId}/indexes/{indexName}/feedback", {
  method: "POST",
  headers: { "content-type": "application/json", "x-api-key": process.env.RELEVAN_API_KEY },
  body: JSON.stringify({ actionName: "click", queryId, objectId, position }),
});
```

## Feedback from an agent

If an agent uses the search results instead of a person, send one `search_judgment` for each search:

1. Keep `searchContext.queryId` from the search response.
2. Decide whether the results served the user. Send the judgment after this decision, not before.
3. Send exactly one `search_judgment` with that `queryId`. A second one for the same `queryId` gets 409.

The judgment takes these fields:

- `grade`: how well the whole search served the user. 0 not at all, 1 in part, 2 well.
- `results`: optional grades of single results, each with `objectId` and `grade`.
- `description`: what the user wanted, and why the results did or did not match it. At most 2000 characters. Do not copy personal data that the user did not need to share, such as contact details or account numbers. Relevan keeps this text with the same retention as query text.

```ts
await fetch("https://api.relevan.dev/v1-beta/{orgId}/indexes/{indexName}/feedback", {
  method: "POST",
  headers: { "content-type": "application/json", "x-api-key": process.env.RELEVAN_API_KEY },
  body: JSON.stringify({
    actionName: "search_judgment",
    queryId,
    grade: 1,
    results: [{ objectId: "doc-1", grade: 2 }],
    description: "The user wanted the 2024 pricing. Only the first result had it.",
  }),
});
```

With the Relevan MCP server, call the `send_search_feedback` tool instead. Pass `indexName` and the same fields, without `actionName`.

You can also send `llm_judgment` for a single result that the agent uses. The `FeedbackRequest` schema in the OpenAPI spec gives all the fields: https://api.relevan.dev/openapi

## Grade a result

Add an optional `grade` to any feedback type when you know how useful the result was:

- `0`: not useful.
- `1`: a little useful.
- `2`: very useful.

A grade needs `objectId`. Send the grade after you used the result, not when you only saw it. Send `source: "eval"` from a test run. Relevan stores each grade with the feedback event. A grade does not change the ranking yet.

```ts
await fetch("https://api.relevan.dev/v1-beta/{orgId}/indexes/{indexName}/feedback", {
  method: "POST",
  headers: { "content-type": "application/json", "x-api-key": process.env.RELEVAN_API_KEY },
  body: JSON.stringify({ actionName: "llm_judgment", queryId, objectId, grade: 2 }),
});
```

## Other Relevan documents

- [Relevan overview](https://relevan.dev/llms.txt): What Relevan is, who it suits, and what it costs.
- [Documentation index](https://docs.relevan.dev/llms.txt): Each page of the Relevan documentation: guides, releases, and resources.
- [API index](https://api.relevan.dev/llms.txt): The API capabilities, the rate limits, and the search quota.
- [OpenAPI spec](https://api.relevan.dev/openapi): Each endpoint, with its request and response schemas.
- [relevan-setup](https://api.relevan.dev/skills/relevan-setup/SKILL.md): Set up Relevan search from the start: authenticate, create an index, load documents, search, and wire the required feedback. Use when a user asks you to add Relevan search to a product.
- [relevan-ranking-signals](https://api.relevan.dev/skills/relevan-ranking-signals/SKILL.md): Find the data that tells Relevan which result is the best one, such as prices, sales, or activity, and add it to each document. Use before you design a Relevan mapping.
- [relevan-mapping](https://api.relevan.dev/skills/relevan-mapping/SKILL.md): Draft and deploy a RelevanMapping from a sample of documents. Use when a Relevan index has no mapping, or when the documents get new fields.
