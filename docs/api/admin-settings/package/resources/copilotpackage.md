---
title: copilotPackage resource type
description: Reference for the copilotPackage resource in the Copilot Package Management API.
author: pomuth
ms.author: pomuth
ms.topic: reference
ms.localizationpriority: high
ms.date: 12/11/2026
zone_pivot_groups: graph-api-versions
---

<!-- cSpell: ignore pomuth -->

# copilotPackage resource type

:::zone pivot="graph-v1"
:::zone-end

:::zone pivot="graph-preview"
[!INCLUDE [beta-disclaimer](../../../includes/beta-disclaimer.md)]
:::zone-end

Entity that represents a Copilot package available within a tenant, containing basic metadata and configuration information for package management.

[!INCLUDE [package-management-license](../../../includes/package-management-license.md)]

## Properties

| Property               | Type                                                                      | Description                                                                                                                                                                                                                                                                                                                                                                               |
|------------------------|---------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `agentIdentityId`      | String                                                                    | Identifier of the Microsoft Entra agent identity associated with the Copilot package. Read-only.                                                                                                                                                                                                                                                                                          |
| `appId`                | String                                                                    | Associated Microsoft Entra AD application registration ID for this package.                                                                                                                                                                                                                                                                                                               |
| `assetId`              | String                                                                    | Identifier used to reference this package in the asset store.                                                                                                                                                                                                                                                                                                                             |
| `availableTo`          | [packageAllowStatus](#packageallowstatus-enumeration)                     | Enum value specifying which users or groups within the tenant can access this package (`allowedForAll`, `allowedForSome`, `allowedForNone`).                                                                                                                                                                                                                                              |
| `catalogStatus`        | [copilotPackageStatusCategory](#copilotpackagestatuscategory-enumeration) | Nullable. Read-only. The Registry status category of a catalog package. Null on requested-package list results or when the category can't be determined. Request metadata doesn't clear a category determined from catalog information on keyed package reads. Supports `$filter` with `eq` on [List packages](../copilotpackages-list.md#filter-by-availability-category). Not sortable. |
| `createdDateTime`      | DateTimeOffset                                                            | The date and time that the agent package was created.                                                                                                                                                                                                                                                                                                                                     |
| `deployedTo`           | [packageAcquireStatus](#packageacquirestatus-enumeration)                 | Enum value indicating the current deployment scope of the package within the tenant (`acquiredForAll`, `acquiredForSome`, `acquiredForNone`).                                                                                                                                                                                                                                             |
| `displayName`          | String                                                                    | Human-readable name of the package shown to users and administrators.                                                                                                                                                                                                                                                                                                                     |
| `elementTypes`         | String collection                                                         | Collection of element types contained within this package (for example, `bot`, `declarativeAgent`). For tools, possible values include `AgentConnectors` and `AgentSkills`. Supports `$filter` on [List packages](../copilotpackages-list.md#filter-by-element-type).                                                                                                                     |
| `governanceMetadata`   | String                                                                    | The agentic classification of the agent. Possible values are: `PromptAgent`, `HostedAgent`, `WorkflowAgent`, `ManagedAgent`, `Unmanaged`, and `AIApp`.                                                                                                                                                                                                                                    |
| `id`                   | String                                                                    | Unique identifier for the Copilot package within the tenant.                                                                                                                                                                                                                                                                                                                              |
| `isBlocked`            | Boolean                                                                   | Boolean flag indicating whether the package is administratively blocked from use within the tenant.                                                                                                                                                                                                                                                                                       |
| `lastModifiedDateTime` | DateTimeOffset                                                            | Timestamp of the last modification made to the package configuration or metadata.                                                                                                                                                                                                                                                                                                         |
| `manifestId`           | String                                                                    | Unique identifier declared in the package manifest. Not updatable after creation.                                                                                                                                                                                                                                                                                                         |
| `manifestVersion`      | String                                                                    | Version of the manifest schema used to define this package. Not updatable after creation.                                                                                                                                                                                                                                                                                                 |
| `owners`               | [packageAccessEntity](packageaccessentity.md) collection                  | Collection of accountable users and groups that own the package. Not updatable after creation.                                                                                                                                                                                                                                                                                            |
| `platform`             | String                                                                    | The host platform this package targets (for example, `teams`, `outlook`, `web`). Supports $filter with eq.                                                                                                                                                                                                                                                                                |
| `publisher`            | String                                                                    | Name of the organization or entity that published this package.                                                                                                                                                                                                                                                                                                                           |
| `requestState`         | [copilotPackageRequestState](#copilotpackagerequeststate-enumeration)     | Nullable. Read-only. The combined State of a pending requested package. Null on ordinary catalog and keyed package reads. Supports `$filter` with `eq` on [List packages](../copilotpackages-list.md#filter-by-requested-package-state). Not sortable.                                                                                                                                    |
| `requestStatus`        | [copilotPackageRequestStatus](#copilotpackagerequeststatus-enumeration)   | Nullable. Status of the request associated with this package. Supports `$filter` with `eq` on [List packages](../copilotpackages-list.md).                                                                                                                                                                                                                                                |
| `requestType`          | [copilotPackageRequestType](#copilotpackagerequesttype-enumeration)       | Nullable. Kind of request associated with this package. Supports `$filter` with `eq` on [List packages](../copilotpackages-list.md).                                                                                                                                                                                                                                                      |
| `shortDescription`     | String                                                                    | Brief description providing an overview of the package's functionality and purpose.                                                                                                                                                                                                                                                                                                       |
| `supportedHosts`       | String collection                                                         | Collection of host applications where this package can be used (for example, `teams`, `outlook`, `sharePoint`).                                                                                                                                                                                                                                                                           |
| `type`                 | [packageType](#packagetype-enumeration)                                   | The type classification of the package, indicating whether it's first-party, third-party, shared, or LOB.                                                                                                                                                                                                                                                                                 |
| `version`              | String                                                                    | Version string of the package (for example, `1.2.3`). Not updatable after creation.                                                                                                                                                                                                                                                                                                       |
| `zipFile`              | Stream                                                                    | The Copilot package file.                                                                                                                                                                                                                                                                                                                                                                 |

### copilotPackageRequestState enumeration

| Value                | Admin center State    | Description                                                                                                                            |
|:---------------------|:----------------------|:---------------------------------------------------------------------------------------------------------------------------------------|
| `pendingReview`      | Pending review        | The package is awaiting review.                                                                                                        |
| `pendingActivate`    | Pending activate      | The requested agent is awaiting activation.                                                                                            |
| `pendingUpdate`      | Pending update        | A package update is awaiting review.                                                                                                   |
| `allowUserToInstall` | Allow user to install | A first-party package has a pending request to allow user installation.                                                                |
| `blocked`            | Blocked               | The requested package is blocked.                                                                                                      |
| `notAvailable`       | Not available         | The requested package is available to no users.                                                                                        |
| `available`          | Available             | No more specific review or availability state applies. This value doesn't promise availability to all users.                           |
| `allUsers`           | All users             | The requested package is available to all users.                                                                                       |
| `someUsers`          | Some users            | The requested package is available to selected users or groups.                                                                        |
| `unknownFutureValue` | Not a UI State        | [Evolvable sentinel value](/graph/best-practices-concept#handling-future-members-in-evolvable-enumerations). Not equivalent to `null`. |

This state describes one pending requested package, not an individual user's request or approval history. A first-party request to allow installation takes precedence over blocking. Blocking then takes precedence over pending review or activation, pending update, and availability. Availability distinguishes no users, all users, and selected users. License assignment alone doesn't imply the **Some users** state.

The state is `null` outside the requested-package list or when it can't be determined. Filtering on `unknownFutureValue` currently matches no states, never `null`. It doesn't expand the pending collection to include approved or rejected requests. For filter syntax, see [Filter by requested-package state](../copilotpackages-list.md#filter-by-requested-package-state).

### copilotPackageStatusCategory enumeration

| Value                | Admin center category | Description                                                                                                                            |
|:---------------------|:----------------------|:---------------------------------------------------------------------------------------------------------------------------------------|
| `available`          | Available             | The package isn't blocked or awaiting required activation, isn't a draft, and is available to at least one user.                       |
| `draft`              | Draft                 | The package is a draft and is neither blocked nor awaiting required activation. Draft takes precedence over user availability.         |
| `notAvailable`       | Not Available         | The package isn't blocked or awaiting required activation, isn't a draft, and is available to no users.                                |
| `unknownFutureValue` | Not a UI category     | [Evolvable sentinel value](/graph/best-practices-concept#handling-future-members-in-evolvable-enumerations). Not equivalent to `null`. |
| `blocked`            | Blocked               | The catalog package is blocked, regardless of activation, draft status, or user availability.                                          |
| `notActivated`       | Not activated         | The catalog package is an agent that requires activation, isn't blocked, and hasn't been activated.                                    |

Blocking takes precedence over required activation, activation takes precedence over draft status, and draft status takes precedence over user availability. The category is `null` on requested-package list results or when there isn't enough catalog information to determine the applicable category. On keyed package reads, request metadata doesn't clear a category determined from catalog information. A `null` category doesn't match any business category filter; missing data isn't the same as `notAvailable`.

The category uses current user availability, not a proposed assignment. It doesn't describe governance request history and doesn't guarantee that a particular user has the license or permissions needed to run the agent.

This is an evolvable enumeration. The `blocked` and `notActivated` members were added after `unknownFutureValue`. Filtering on either new member requires `Prefer: include-unknown-enum-members`; without it, the request returns `400 Bad Request`. The header also opts in to receiving their named values. In other requests, those values are returned as `unknownFutureValue` when the header is absent. Filtering on `unknownFutureValue` without the header selects these later members. With the header, none of the currently defined business members match the sentinel filter.

### copilotPackageRequestStatus enumeration

| Value                | Description                                                                                                    |
|:---------------------|:---------------------------------------------------------------------------------------------------------------|
| `pending`            | The request is open and waiting for an administrator to act on it.                                            |
| `approved`           | An administrator approved the request.                                                                         |
| `rejected`           | An administrator rejected the request.                                                                         |
| `unknownFutureValue` | [Evolvable sentinel value](/graph/best-practices-concept#handling-future-members-in-evolvable-enumerations).   |

### copilotPackageRequestType enumeration

| Value                | Description                                                                                                    |
|:---------------------|:---------------------------------------------------------------------------------------------------------------|
| `publish`            | A user asked for a new package to be published to the organization catalog.                                    |
| `activate`           | A user asked for a package that's present in the catalog to be activated for use.                              |
| `access`             | A user asked to be granted access to a package that's already active in the organization.                      |
| `update`             | A user asked for an already published package to be updated to a newer version.                                |
| `unknownFutureValue` | [Evolvable sentinel value](/graph/best-practices-concept#handling-future-members-in-evolvable-enumerations).   |

### packageAllowStatus enumeration

| Value                | Description                                                                                                  |
|:---------------------|:-------------------------------------------------------------------------------------------------------------|
| `allowedForNone`     | Not available to any users.                                                                                  |
| `allowedForSome`     | Available to some users/groups.                                                                              |
| `allowedForAll`      | Available to all users.                                                                                      |
| `unknownFutureValue` | [Evolvable sentinel value](/graph/best-practices-concept#handling-future-members-in-evolvable-enumerations). |

### packageAcquireStatus enumeration

| Value                | Description                                                                                                  |
|:---------------------|:-------------------------------------------------------------------------------------------------------------|
| `acquiredForNone`    | Not deployed to any users.                                                                                   |
| `acquiredForSome`    | Deployed to some users/groups.                                                                               |
| `acquiredForAll`     | Deployed to all users.                                                                                       |
| `unknownFutureValue` | [Evolvable sentinel value](/graph/best-practices-concept#handling-future-members-in-evolvable-enumerations). |

### packageType enumeration

| Value                | Description                                                                                                    |
|:---------------------|:---------------------------------------------------------------------------------------------------------------|
| `microsoft`          | Built by Microsoft.                                                                                            |
| `external`           | Built by partners.                                                                                             |
| `shared`             | Shared in your organization.                                                                                   |
| `custom`             | Built by your organization.                                                                                    |
| `unknownFutureValue` | [Evolvable sentinel value](/graph/best-practices-concept#handling-future-members-in-evolvable-enumerations).   |

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

```json
{
  "@odata.type": "#microsoft.graph.copilotPackage",
  "agentIdentityId": "String",
  "appId": "String",
  "assetId": "String",
  "availableTo": "String",
  "catalogStatus": "String",
  "createdDateTime": "DateTimeOffset",
  "deployedTo": "String",
  "displayName": "String",
  "elementTypes": ["String"],
  "governanceMetadata": "String",
  "id": "String",
  "isBlocked": "Boolean",
  "lastModifiedDateTime": "DateTimeOffset",
  "manifestId": "String",
  "manifestVersion": "String",
  "owners": [
    {
      "@odata.type": "microsoft.graph.packageAccessEntity"
    }
  ],
  "platform": "String",
  "publisher": "String",
  "requestState": "String",
  "requestStatus": "String",
  "requestType": "String",
  "shortDescription": "String",
  "supportedHosts": ["String"],
  "type": "String",
  "version": "String",
  "zipFile": "Stream"
}
```
