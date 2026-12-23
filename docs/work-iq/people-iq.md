---
title: People Tools for Work IQ
description: Learn about supported read scenarios, permissions, and resource paths for People Tools in Work IQ.
author: caskogst
ms.author: caskogst
ms.topic: overview
ms.localizationpriority: medium
ms.date: 12/23/2026
---

# People Tools for Work IQ

By using People Tools in Work IQ, agents can look up people, find the right colleague, and read Microsoft 365 profile data, including skills and expertise.

Work IQ exposes People Tools through resource paths under `/people`. Agents use the Work IQ Model Context Protocol (MCP) interface to discover available paths and inspect their schemas, rather than loading a separate catalog of people-specific tools. For more information about this model, see [Work IQ MCP entity model](mcp/entity-model.md).

## When to use `/people` instead of `/me` or `/users`

The `/me` and `/users` paths map to Microsoft Graph and return Microsoft Entra account data. That data doesn't include skills, projects, certifications, education, responsibilities, inferred profile data, or data from HR systems. Some fields, such as cost center, can be empty in Microsoft Entra ID but populated in the Microsoft 365 profile from connected HR sources.

Use `/people` for questions about a person, such as who they are, what they work on, what they know, and how to reach them. Don't write agent instructions or skills that steer the agent toward `/me` or `/users` for these questions.

## Permissions and path visibility

Before you use People Tools, [enable Work IQ in your organization](enable-work-iq.md). Your agent or application needs a Work IQ permission scope in its access token to discover and call the `/people` paths. For the available scopes and what each one allows, see the [Work IQ API permissions reference](permissions.md).

Work IQ returns only the `/people` paths that the scopes in the access token allow. To find out which operations your application can use, discover paths and inspect their schemas at runtime.

OAuth scopes don't grant access beyond what the signed-in user can already see in Microsoft 365. Profile visibility settings and tenant governance policies also apply to People Tools. For more information, see [Policy governance for Work IQ MCP](mcp/policy-governance-mcp.md).

## Covered scenarios

People Tools in Work IQ support the following scenarios. Availability depends on the granted scopes, the signed-in user's permissions, and applicable tenant policies.

| Scenario | Capabilities |
| --- | --- |
| Look up a known person | Read the full Microsoft 365 profile for the signed-in user or for a colleague identified by email address or Microsoft Entra object ID. |
| Find and resolve people | Search for people by name, skills, organization, location, projects, or education, and get a ranked list of candidates. Resolve a name to the right person before reading their profile. |
| Understand skills and expertise | Read a skills-only view of a profile to find out what someone knows about a topic. |

## Resource paths

The following table lists the read paths that People Tools support. The paths and parameters can change over time. Don't hard-code assumptions about them. Confirm availability at runtime with `search_paths` and `get_schema`.

| Path | Purpose |
| --- | --- |
| `/people/me` | Read the signed-in user's profile. |
| `/people/byEmail/{email}` | Look up a colleague by exact email address. |
| `/people/byObjectId/{objectId}` | Look up a colleague by Microsoft Entra object ID. |
| `/people/me/skills` | Read the signed-in user's skills. |
| `/people/byEmail/{email}/skills` | Read a colleague's skills by email address. |
| `/people/byObjectId/{objectId}/skills` | Read a colleague's skills by Microsoft Entra object ID. |
| `/people/search` | Find people who match a search query. |

## Calling pattern

Use the following pattern to work with People Tools. The examples show MCP tool arguments, not complete JSON-RPC requests. For the full parameter reference, see the [Work IQ MCP tool reference](mcp/tool-reference.md).

1. **Discover.** Call `search_paths` with the `/people` prefix to find available paths.

   ```json
   { "query": "/people" }
   ```

1. **Inspect.** Call `get_schema` on the selected path to confirm its parameters. For example, if discovery returns `/people/byEmail/{email}`, inspect its `fetch` schema.

   ```json
   { "path": "/people/byEmail/{email}", "operationType": "fetch", "format": "jsonschema" }
   ```

1. **Read.** Call `fetch` with input that matches the schema. In this example, replace `{email}` with the colleague's email address.

   ```json
   { "entityUrls": ["/people/byEmail/adele.vance@contoso.com"] }
   ```

To reduce tool calls for common people questions, write agent instructions or skills that direct the agent to the appropriate `/people` path after discovery.

## Look up a person

Use `/people/me` for questions about the signed-in user. Use `/people/byEmail/{email}` or `/people/byObjectId/{objectId}` when you already know who the person is. These lookups are exact and don't match on names.

A profile read returns the structured profile in a single call. For example, to answer "Summarize my current role, skills, education, and certifications," call `fetch` once on `/people/me`. You don't need to call `ask` or `retrieve`.

## Find and resolve people

Use `/people/search` when the user refers to someone by name or wants to find people, for example, "Who knows Kusto in my organization?" Don't filter `/users` by first name instead.

Call `get_schema` on `/people/search` to find out how to pass the user's query and page through results. Search returns a ranked list of candidates, not a complete directory listing.

If more than one candidate is a plausible match, ask the user which person they mean. To read the full profile, use `/people/byEmail/{email}` with the selected candidate's email address. The ID in a search result might not be a Microsoft Entra object ID.

## Read skills and expertise

Use the `/skills` view of a profile path when the question is only about skills, for example, "What does Adele know about Power BI?" If you know Adele's email address, call `fetch` on `/people/byEmail/{email}/skills` instead of reading the full profile.

## Related content

- [Work IQ overview](index.md)
- [Work IQ MCP entity model](mcp/entity-model.md)
- [Work IQ MCP tool reference](mcp/tool-reference.md)
- [Work IQ API permissions reference](permissions.md)
- [Policy governance for Work IQ MCP](mcp/policy-governance-mcp.md)
