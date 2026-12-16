---
title: "copilotPackage: restore"
description: Restore an eligible previously soft-deleted Copilot package.
author: dmicrosoft
ms.author: digorgaz
ms.topic: reference
ms.date: 12/11/2026
ms.localizationpriority: medium
doc_type: apiPageType
zone_pivot_groups: graph-api-versions
---

<!-- cSpell:ignore dmicrosoft digorgaz -->
<!-- markdownlint-disable MD024 -->

# copilotPackage: restore

:::zone pivot="graph-preview"
[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]
:::zone-end

Restore an eligible, soft-deleted Copilot package by using the package title ID you retained before deletion.

This reference describes the reviewed beta and v1.0 contracts. Availability depends on rollout of the corresponding endpoint.

Restore is not [Unblock](copilotpackage-unblock.md). Changing a block setting doesn't reverse soft deletion. This action doesn't introduce a deleted-package discovery endpoint, retention period, recovery window, or permanent-deletion capability.

[!INCLUDE [package-management-license](../../includes/package-management-license.md)]

## Permissions

[!INCLUDE [permissions-intro](../../includes/permissions-intro.md)]

| Permission type | Least privileged permissions | Higher privileged permissions |
|:----------------|:-----------------------------|:------------------------------|
| Delegated (work or school account) | CopilotPackages.ReadWrite.All | Not available. |
| Delegated (personal Microsoft account) | Not supported. | Not supported. |
| Application | CopilotPackages.ReadWrite.All | Not available. |

The delegated and application forms of `CopilotPackages.ReadWrite.All` require admin consent. App-only access also depends on service support for the API version you call.

## HTTP request

:::zone pivot="graph-v1"

```http
POST https://graph.microsoft.com/v1.0/copilot/admin/catalog/packages/{packageId}/restore
```

:::zone-end

:::zone pivot="graph-preview"

```http
POST https://graph.microsoft.com/beta/copilot/admin/catalog/packages/{packageId}/restore
```

:::zone-end

Use a known recoverable package/title ID. Don't substitute a directory object, request, staged-version, bot, or environment identifier. The route is the only target input.

## Request headers

| Name | Description |
|:-----|:------------|
| `Authorization` | Bearer token. Required. Learn more about [authentication and authorization](/graph/auth/auth-concepts). |

## Request body

Don't supply a request body for this method.

:::zone pivot="graph-preview"

There are no additional body parameters or action-specific query options. Target-override query keys such as `titleId`, `identificationType`, `environmentId`, and `botId` are rejected rather than used to change the operation's target.

:::zone-end

## Response

If successful, this method returns `204 No Content` with no response body.

A successful response doesn't guarantee that the restored package is already visible everywhere it appears.

:::zone pivot="graph-preview"

Failures use a neutral Microsoft Graph error envelope with an HTTP status appropriate to the outcome. A missing target can return 404; a lifecycle conflict can return 409; an unavailable recovery target can return 410; a dependency failure can return 424 or 503. These are outcome mappings, not a universal retention-window or already-active contract. Earlier authentication and authorization failures have their own platform handling.

:::zone-end

An interrupted or partial restore doesn't establish that retry is safe. Reconcile the package's state before another mutation; don't assume rollback or idempotency.

## Example

### Request

The following example uses a fictitious package title ID.

:::zone pivot="graph-v1"

```http
POST https://graph.microsoft.com/v1.0/copilot/admin/catalog/packages/T_87654321-4321-4321-4321-210987654321/restore
```

:::zone-end

:::zone pivot="graph-preview"

```http
POST https://graph.microsoft.com/beta/copilot/admin/catalog/packages/T_87654321-4321-4321-4321-210987654321/restore
```

:::zone-end

### Response

```http
HTTP/1.1 204 No Content
```
