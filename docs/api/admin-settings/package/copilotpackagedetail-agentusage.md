---
title: "copilotPackageDetail: agentUsage"
description: Get user activity for one Copilot package or agent activity for one reporting user in beta.
author: rrpb
ms.author: rabansa
ms.topic: reference
ms.date: 12/16/2026
ms.localizationpriority: medium
doc_type: apiPageType
---

# copilotPackageDetail: agentUsage

Namespace: microsoft.graph

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Get user activity for one [Copilot package](resources/copilotpackagedetail.md), or get agent activity for one reporting user. These are two read-only bound functions with the same name, not a package property, directory relationship, or tenant-wide aggregate report.

[!INCLUDE [package-management-license](../../includes/package-management-license.md)]

## Permissions

[!INCLUDE [permissions-intro](../../includes/permissions-intro.md)]

The following permissions apply to both operations.

| Permission type | Least privileged permissions | Higher privileged permissions |
|:----------------|:-----------------------------|:------------------------------|
| Delegated (work or school account) | Reports.Read.All | Not available. |
| Delegated (personal Microsoft account) | Not supported. | Not supported. |
| Application | Reports.Read.All | Not available. |

Delegated access is also subject to administrator-role and tenant authorization requirements.

## HTTP request

For users who used one package:

```http
GET https://graph.microsoft.com/beta/copilot/admin/catalog/packages/{id}/agentUsage
```

For agents used by one reporting user:

```http
GET https://graph.microsoft.com/beta/copilot/admin/catalog/packages/agentUsage?userid={reportingUserId}
```

## Custom query options

| Option | Type | Package-bound report | Collection-bound report |
|:-------|:-----|:---------------------|:------------------------|
| `includeUserPrincipalName` | Boolean | Optional. `true` or `false`; default `false`. Permits source-provided user principal names and display names. | Not allowed. |
| `pageSize` | Int32 | Optional. Integer from 1 through 100; default 50. Keep the exact effective page size on continuation requests. | Not allowed. |
| `pageToken` | String | Optional. Opaque compatibility cursor; omit on the first request. | Not allowed. |
| `userid` | String | Not allowed. | Required. Nonempty GUID-shaped reporting user identifier, normalized to D format. Reuse a returned **userId** unchanged; Microsoft Graph doesn't validate its directory existence. |

The package path supplies the target for the package-bound report. Neither operation accepts a public `reportType` or query `agentId` selector. Missing `userid` doesn't select all-tenant usage.

Blank, unknown, repeated, conflicting, or inapplicable custom options return `400 Bad Request`. Query-name matching is case-insensitive; differently cased duplicates are also invalid.

These reports don't support `$select`, `$filter`, `$expand`, `$orderby`, `$top`, `$skip`, `$count`, `$search`, or delta queries. Neither `agentUsage` nor `usage` is a property to select or expand on a package.

## Request headers

| Name | Description |
|:-----|:------------|
| `Authorization` | Bearer token. Required. Learn more about [authentication and authorization](/graph/auth/auth-concepts). |

## Request body

Don't supply a request body for either function.

## Response

If successful, the function returns `200 OK` with one concrete complex report value, not a collection of reports or a `value` wrapper.

| Operation | Report type | Rows | Continuation |
|:----------|:------------|:-----|:-------------|
| Package-bound `agentUsage` | [copilotAgentUserUsageReport](resources/copilotagentuserusagereport.md) | **users**: [copilotUsageUser](resources/copilotusageuser.md) collection | Primary `users@odata.nextLink`; compatibility **nextPageToken**. |
| Collection-bound `agentUsage` with `userid` | [copilotUserAgentUsageReport](resources/copilotuseragentusagereport.md) | **agents**: [copilotUsageAgent](resources/copilotusageagent.md) collection | None; unpaged. |

The known **reportType** agrees with the derived `@odata.type`. Reports and rows have no independent item route, key, ETag, snapshot identity, or mutable lifecycle.

Unavailable metric counts remain `null`; measured zero remains `0`. An unreported measurement window remains `null`, not an invented lifetime total. **lastActivityText** preserves source text without a guaranteed format or time zone.

### Continue a package report

Follow the returned `users@odata.nextLink` URL unchanged. It is an annotation on **users** in the containing report, not a structural property or a new `/users` endpoint.

Partial pages, including pages with an empty **users** collection, carry this annotation. Final pages omit it. The absolute URL uses the same public service root and version and the same complete package `agentUsage` path. It preserves the package, name option, exact effective page size, and other accepted context, changing only `pageToken` to the URL-encoded opaque cursor.

**nextPageToken** remains a compatibility cursor. Token-only callers send it unchanged as the URL-encoded `pageToken` on the same operation with the same options and stop at `null`. When both representations are present, they describe the same next request. Don't interpret, edit, or reuse a cursor for a different package, report, or query context. An empty **users** collection alone doesn't mean completion.

### Errors

Invalid custom options or a cursor used with a different package or query context return `400 Bad Request`. Authentication, authorization, missing targets, and dependency failures return errors, not reports with zero activity. For information about the error response format, see [Microsoft Graph error responses](/graph/errors).

## Examples

The following examples use fictitious identifiers, values, and continuation tokens.

### Example 1: Get user activity for one package

#### Request for one package

```http
GET https://graph.microsoft.com/beta/copilot/admin/catalog/packages/T_11111111-1111-4111-8111-111111111111/agentUsage
```

#### Final-page response

Names are `null` by default. This is a final page, so `users@odata.nextLink` is absent.

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "@odata.type": "#microsoft.graph.copilotAgentUserUsageReport",
  "reportType": "agentUsers",
  "users": [
    {
      "userId": "11111111-2222-4333-8444-555555555555",
      "userPrincipalName": null,
      "displayName": null,
      "lastActivityText": "synthetic raw activity text",
      "metrics": [
        { "name": "invocations", "value": null, "reportingWindowDays": 7 },
        { "name": "invocations", "value": 0, "reportingWindowDays": 30 },
        { "name": "exceptions", "value": 2, "reportingWindowDays": null }
      ]
    }
  ],
  "nextPageToken": null
}
```

### Example 2: Continue an empty partial page

#### Request with name opt-in

```http
GET https://graph.microsoft.com/beta/copilot/admin/catalog/packages/T_11111111-1111-4111-8111-111111111111/agentUsage?pageSize=1&includeUserPrincipalName=true
```

#### Empty partial-page response

Continue even though **users** is empty. Follow the returned URL unchanged. Opting into names permits source-provided values but doesn't guarantee either name is populated.

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "@odata.type": "#microsoft.graph.copilotAgentUserUsageReport",
  "reportType": "agentUsers",
  "users": [],
  "users@odata.nextLink": "https://graph.microsoft.com/beta/copilot/admin/catalog/packages/T_11111111-1111-4111-8111-111111111111/agentUsage?pageSize=1&includeUserPrincipalName=true&pageToken=usage1.synthetic%2Bcursor%2F%3D",
  "nextPageToken": "usage1.synthetic+cursor/="
}
```

### Example 3: Get agents used by a reporting user

#### Request for one reporting user

Reuse a reporting **userId** from the package report. It isn't a directory lookup.

```http
GET https://graph.microsoft.com/beta/copilot/admin/catalog/packages/agentUsage?userid=11111111-2222-4333-8444-555555555555
```

#### Unpaged response

This report is unpaged. An unresolved **agentId** doesn't remove the row or cause **observabilityId** to be substituted.

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "@odata.type": "#microsoft.graph.copilotUserAgentUsageReport",
  "reportType": "userAgents",
  "agents": [
    {
      "agentId": null,
      "observabilityId": "synthetic-reporting-agent",
      "observabilityIdType": "FutureIdentifierKind",
      "agentName": null,
      "platform": " SyntheticPlatform ",
      "lastActivityText": null,
      "metrics": [
        { "name": "sessions", "value": 0, "reportingWindowDays": 7 },
        { "name": "sessions", "value": 1, "reportingWindowDays": 30 },
        { "name": "invocations", "value": 2, "reportingWindowDays": 7 },
        { "name": "invocations", "value": 3, "reportingWindowDays": 30 },
        { "name": "exceptions", "value": 4, "reportingWindowDays": 7 },
        { "name": "exceptions", "value": 5, "reportingWindowDays": 30 }
      ]
    }
  ]
}
```
