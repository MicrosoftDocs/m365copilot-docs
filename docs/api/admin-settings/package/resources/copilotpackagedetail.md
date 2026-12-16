---
title: copilotPackageDetail resource type
description: Reference for the copilotPackageDetail resource in the Copilot Package Management API.
author: pomuth
ms.author: pomuth
ms.topic: reference
doc_type: resourcePageType
ms.localizationpriority: high
ms.date: 12/16/2026
zone_pivot_groups: graph-api-versions
---

<!-- cSpell: ignore pomuth -->

# copilotPackageDetail resource type

:::zone pivot="graph-preview"
[!INCLUDE [beta-disclaimer](../../../includes/beta-disclaimer.md)]
:::zone-end

Extended entity that inherits from [copilotPackage](copilotpackage.md) and provides comprehensive detailed information about a Copilot package.

[!INCLUDE [package-management-license](../../../includes/package-management-license.md)]

## Methods

:::zone pivot="graph-v1"

| Method                                      | Return type                                                     | Description                                                               |
|---------------------------------------------|-----------------------------------------------------------------|---------------------------------------------------------------------------|
| [List](../copilotpackages-list.md)          | `copilotPackageDetail` collection                               | Get the available Copilot packages.                                       |
| [Get](../copilotpackagedetail-get.md)       | `copilotPackageDetail`                                          | Read the properties and relationships of a `copilotPackageDetail` object. |

:::zone-end

:::zone pivot="graph-preview"

| Method                                      | Return type                                                     | Description                                                               |
|---------------------------------------------|-----------------------------------------------------------------|---------------------------------------------------------------------------|
| [List](../copilotpackages-list.md)          | `copilotPackageDetail` collection                               | Get the available Copilot packages.                                       |
| [Get](../copilotpackagedetail-get.md)       | `copilotPackageDetail`                                          | Read the properties and relationships of a `copilotPackageDetail` object. |
| [Update](../copilotpackagedetail-update.md) | `copilotPackageDetail`                                          | Update a `copilotPackageDetail` object.                                   |
| [Block](../copilotpackage-block.md)         | None                                                            | Block a Copilot package to prevent its usage.                             |
| [Reassign](../copilotpackage-reassign.md)   | None                                                            | Reassign ownership of a Copilot package to a different user.              |
| [Reject](../copilotpackage-reject.md)       | None                                                            | Reject a pending package title submission.                                |
| [Unblock](../copilotpackage-unblock.md)     | None                                                            | Unblock a Copilot package to allow its usage.                             |
| [Publish](../copilotpackagepublishresult-publish.md) | [copilotPackagePublishResult](copilotpackagepublishresult.md) | Publish a pending version with availability, a policy template, and optional regular-package acquisition. |
| [Approve](../copilotpackage-approve.md) | None | Reviewed beta contract for one individual request, using its identifier and stored version. |
| [Activate](../copilotpackageactivationresult-activate.md) | [copilotPackageActivationResult](copilotpackageactivationresult.md) | Reviewed native template activation for a manager audience, not individual approval. |
| [Restore](../copilotpackage-restore.md) | None | Reviewed beta contract to restore an eligible soft-deleted package. |
| [Get user activity for a package](../copilotpackagedetail-agentusage.md#example-1-get-user-activity-for-one-package) | [copilotAgentUserUsageReport](copilotagentuserusagereport.md) | Get a page of user activity for one package. |
| [Get agents used by a reporting user](../copilotpackagedetail-agentusage.md#example-3-get-agents-used-by-a-reporting-user) | [copilotUserAgentUsageReport](copilotuseragentusagereport.md) | Get unpaged agent activity for one reporting user. |

:::zone-end

## Properties

:::zone pivot="graph-v1"

| Property                   | Type                                                                                       | Description                                                                                                                                                                                                                                                                                                                                                                                                              |
|----------------------------|--------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `acquireUsersAndGroups`    | [packageAccessEntity](packageaccessentity.md) collection                                   | Collection of users and groups that have acquired or installed this package for use within the tenant.                                                                                                                                                                                                                                                                                                                   |
| `activeUsers`              | Int32                                                                                      | The number of active users in the last 30 days.                                                                                                                                                                                                                                                                                                                                                                          |
| `agentIdentityId`          | String                                                                                     | Identifier of the Microsoft Entra agent identity associated with the Copilot package. Read-only. Inherited from copilotPackage.                                                                                                                                                                                                                                                                                          |
| `allowedUsersAndGroups`    | [packageAccessEntity](packageaccessentity.md) collection                                   | Collection of users and groups that are currently permitted to access and use this package within the tenant.                                                                                                                                                                                                                                                                                                            |
| `appId`                    | String                                                                                     | Associated Azure AD application registration ID for this package. Inherited from copilotPackage.                                                                                                                                                                                                                                                                                                                         |
| `assetId`                  | String                                                                                     | Identifier used to reference this package in the asset store. Inherited from copilotPackage.                                                                                                                                                                                                                                                                                                                             |
| `availableTo`              | [packageAllowStatus](copilotpackage.md#packageallowstatus-enumeration)                     | Enum value specifying which users or groups within the tenant can access this package. Inherited from copilotPackage.                                                                                                                                                                                                                                                                                                    |
| `catalogStatus`            | [copilotPackageStatusCategory](copilotpackage.md#copilotpackagestatuscategory-enumeration) | Nullable. Read-only. The Registry status category of a catalog package. Null on requested-package list results or when the category can't be determined. Request metadata doesn't clear a category determined from catalog information on keyed package reads. Supports `$filter` with `eq` on [List packages](../copilotpackages-list.md#filter-by-availability-category). Not sortable. Inherited from copilotPackage. |
| `categories`               | String collection                                                                          | Collection of category tags that classify the package by functionality or domain (e.g., Development, Productivity).                                                                                                                                                                                                                                                                                                      |
| `createdDateTime`          | DateTimeOffset                                                                             | The date and time that the agent package was created. Inherited from copilotPackage.                                                                                                                                                                                                                                                                                                                                     |
| `deployedTo`               | [packageAcquireStatus](copilotpackage.md#packageacquirestatus-enumeration)                 | Enum value indicating the current deployment scope of the package. Inherited from copilotPackage.                                                                                                                                                                                                                                                                                                                        |
| `displayName`              | String                                                                                     | Human-readable name of the package shown to users and administrators. Inherited from copilotPackage.                                                                                                                                                                                                                                                                                                                     |
| `elementDetails`           | [packageElementDetail](packageelementdetail.md) collection                                 | Collection of detailed information about each element contained within the package, including type and configuration.                                                                                                                                                                                                                                                                                                    |
| `elementTypes`             | String collection                                                                          | Collection of element types contained within this package (for example, `bot`, `declarativeAgent`). For tools, possible values include `AgentConnectors` and `AgentSkills`. Supports `$filter` on [List packages](../copilotpackages-list.md#filter-by-element-type). Inherited from copilotPackage.                                                                                                                     |
| `exceptionRate`            | Double                                                                                     | The number of exceptions encountered by the agent in the last 30 days.                                                                                                                                                                                                                                                                                                                                                   |
| `governanceMetadata`       | String                                                                                     | The agentic classification of the agent. Possible values are: `PromptAgent`, `HostedAgent`, `WorkflowAgent`, `ManagedAgent`, `Unmanaged`, and `AIApp`. Inherited from copilotPackage.                                                                                                                                                                                                                                    |
| `id`                       | String                                                                                     | Unique identifier for the Copilot package within the tenant. Inherited from copilotPackage.                                                                                                                                                                                                                                                                                                                              |
| `isBlocked`                | Boolean                                                                                    | Boolean flag indicating whether the package has been administratively blocked. Inherited from copilotPackage.                                                                                                                                                                                                                                                                                                            |
| `lastModifiedDateTime`     | DateTimeOffset                                                                             | Timestamp of the last modification made to the package. Inherited from copilotPackage.                                                                                                                                                                                                                                                                                                                                   |
| `lastUsedDateTime`         | DateTimeOffset                                                                             | The date and time the agent was last used.                                                                                                                                                                                                                                                                                                                                                                               |
| `longDescription`          | String                                                                                     | Comprehensive description providing detailed information about the package functionality, features, and usage.                                                                                                                                                                                                                                                                                                           |
| `manifestId`               | String                                                                                     | Unique identifier declared in the package manifest. Not updatable after creation. Inherited from copilotPackage.                                                                                                                                                                                                                                                                                                         |
| `manifestVersion`          | String                                                                                     | Version of the manifest schema used to define this package. Not updatable. Inherited from copilotPackage.                                                                                                                                                                                                                                                                                                                |
| `owners`                   | [packageAccessEntity](packageaccessentity.md) collection                                   | Collection of accountable users and groups that own the package. Not updatable after creation. Inherited from copilotPackage.                                                                                                                                                                                                                                                                                            |
| `platform`                 | String                                                                                     | The host platform this package targets (e.g., teams, outlook, web). Inherited from copilotPackage.                                                                                                                                                                                                                                                                                                                       |
| `publisher`                | String                                                                                     | Name of the organization or entity that published this package. Inherited from copilotPackage.                                                                                                                                                                                                                                                                                                                           |
| `requestState`             | [copilotPackageRequestState](copilotpackage.md#copilotpackagerequeststate-enumeration)     | Nullable. Read-only. The combined State of a pending requested package. Null on ordinary catalog and keyed package reads. Supports `$filter` with `eq` on [List packages](../copilotpackages-list.md#filter-by-requested-package-state). Not sortable. Inherited from copilotPackage.                                                                                                                                    |
| `requestStatus`            | [copilotPackageRequestStatus](copilotpackage.md#copilotpackagerequeststatus-enumeration)   | Nullable. Status of the request associated with this package. Supports `$filter` with `eq` on [List packages](../copilotpackages-list.md). Inherited from copilotPackage.                                                                                                                                                                                                                                                |
| `requestType`              | [copilotPackageRequestType](copilotpackage.md#copilotpackagerequesttype-enumeration)       | Nullable. Kind of request associated with this package. Supports `$filter` with `eq` on [List packages](../copilotpackages-list.md). Inherited from copilotPackage.                                                                                                                                                                                                                                                      |
| `sensitivity`              | String                                                                                     | Sensitivity classification level indicating data handling requirements or compliance restrictions for the package.                                                                                                                                                                                                                                                                                                       |
| `sharedWithUsersAndGroups` | [packageAccessEntity](packageaccessentity.md) collection                                   | Collection of users and groups the agent has been shared with.                                                                                                                                                                                                                                                                                                                                                           |
| `shortDescription`         | String                                                                                     | Brief description providing an overview of the package's functionality. Inherited from copilotPackage.                                                                                                                                                                                                                                                                                                                   |
| `supportedHosts`           | String collection                                                                          | Collection of host applications where this package can be used. Inherited from copilotPackage.                                                                                                                                                                                                                                                                                                                           |
| `totalRunTimeInHours`      | Double                                                                                     | The total run time in hours for the agent in the last 30 days.                                                                                                                                                                                                                                                                                                                                                           |
| `totalSessions`            | Int32                                                                                      | The number of sessions for the agent in the last 30 days.                                                                                                                                                                                                                                                                                                                                                                |
| `type`                     | [packageType](copilotpackage.md#packagetype-enumeration)                                   | The type classification of the package. Inherited from copilotPackage.                                                                                                                                                                                                                                                                                                                                                   |
| `version`                  | String                                                                                     | Version string of the package (e.g., 1.2.3). Not updatable after creation. Inherited from copilotPackage.                                                                                                                                                                                                                                                                                                                |
| `zipFile`                  | Stream                                                                                     | The Copilot package file. Inherited from copilotPackage.                                                                                                                                                                                                                                                                                                                                                                 |

:::zone-end

:::zone pivot="graph-preview"

| Property                   | Type                                                                                       | Description                                                                                                                                                                                                                                                                                                                                                                                                              |
|----------------------------|--------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `acquireUsersAndGroups`    | [packageAccessEntity](packageaccessentity.md) collection                                   | Collection of users and groups that have acquired or installed this package for use within the tenant.                                                                                                                                                                                                                                                                                                                   |
| `activeUsers`              | Int32                                                                                      | The number of active users in the last 30 days.                                                                                                                                                                                                                                                                                                                                                                          |
| `agentIdentityId`          | String                                                                                     | Identifier of the Microsoft Entra agent identity associated with the Copilot package. Read-only. Inherited from copilotPackage.                                                                                                                                                                                                                                                                                          |
| `allowedUsersAndGroups`    | [packageAccessEntity](packageaccessentity.md) collection                                   | Collection of users and groups that are currently permitted to access and use this package within the tenant.                                                                                                                                                                                                                                                                                                            |
| `appId`                    | String                                                                                     | Associated Azure AD application registration ID for this package. Inherited from copilotPackage.                                                                                                                                                                                                                                                                                                                         |
| `assetId`                  | String                                                                                     | Identifier used to reference this package in the asset store. Inherited from copilotPackage.                                                                                                                                                                                                                                                                                                                             |
| `availableTo`              | [packageAllowStatus](copilotpackage.md#packageallowstatus-enumeration)                     | Enum value specifying which users or groups within the tenant can access this package. Inherited from copilotPackage.                                                                                                                                                                                                                                                                                                    |
| `catalogStatus`            | [copilotPackageStatusCategory](copilotpackage.md#copilotpackagestatuscategory-enumeration) | Nullable. Read-only. The Registry status category of a catalog package. Null on requested-package list results or when the category can't be determined. Request metadata doesn't clear a category determined from catalog information on keyed package reads. Supports `$filter` with `eq` on [List packages](../copilotpackages-list.md#filter-by-availability-category). Not sortable. Inherited from copilotPackage. |
| `categories`               | String collection                                                                          | Collection of category tags that classify the package by functionality or domain (e.g., Development, Productivity).                                                                                                                                                                                                                                                                                                      |
| `createdDateTime`          | DateTimeOffset                                                                             | The date and time that the agent package was created. Inherited from copilotPackage.                                                                                                                                                                                                                                                                                                                                     |
| `deployedTo`               | [packageAcquireStatus](copilotpackage.md#packageacquirestatus-enumeration)                 | Enum value indicating the current deployment scope of the package. Inherited from copilotPackage.                                                                                                                                                                                                                                                                                                                        |
| `displayName`              | String                                                                                     | Human-readable name of the package shown to users and administrators. Inherited from copilotPackage.                                                                                                                                                                                                                                                                                                                     |
| `elementDetails`           | [packageElementDetail](packageelementdetail.md) collection                                 | Collection of detailed information about each element contained within the package, including type and configuration.                                                                                                                                                                                                                                                                                                    |
| `elementTypes`             | String collection                                                                          | Collection of element types contained within this package (for example, `bot`, `declarativeAgent`). For tools, possible values include `AgentConnectors` and `AgentSkills`. Supports `$filter` on [List packages](../copilotpackages-list.md#filter-by-element-type). Inherited from copilotPackage.                                                                                                                     |
| `exceptionRate`            | Double                                                                                     | The number of exceptions encountered by the agent in the last 30 days.                                                                                                                                                                                                                                                                                                                                                   |
| `governanceMetadata`       | String                                                                                     | The agentic classification of the agent. Possible values are: `PromptAgent`, `HostedAgent`, `WorkflowAgent`, `ManagedAgent`, `Unmanaged`, and `AIApp`. Inherited from copilotPackage.                                                                                                                                                                                                                                    |
| `id`                       | String                                                                                     | Unique identifier for the Copilot package within the tenant. Inherited from copilotPackage.                                                                                                                                                                                                                                                                                                                              |
| `isBlocked`                | Boolean                                                                                    | Boolean flag indicating whether the package has been administratively blocked. Inherited from copilotPackage.                                                                                                                                                                                                                                                                                                            |
| `lastModifiedDateTime`     | DateTimeOffset                                                                             | Timestamp of the last modification made to the package. Inherited from copilotPackage.                                                                                                                                                                                                                                                                                                                                   |
| `lastUsedDateTime`         | DateTimeOffset                                                                             | The date and time the agent was last used.                                                                                                                                                                                                                                                                                                                                                                               |
| `longDescription`          | String                                                                                     | Comprehensive description providing detailed information about the package functionality, features, and usage.                                                                                                                                                                                                                                                                                                           |
| `manifestId`               | String                                                                                     | Unique identifier declared in the package manifest. Not updatable after creation. Inherited from copilotPackage.                                                                                                                                                                                                                                                                                                         |
| `manifestVersion`          | String                                                                                     | Version of the manifest schema used to define this package. Not updatable. Inherited from copilotPackage.                                                                                                                                                                                                                                                                                                                |
| `owners`                   | [packageAccessEntity](packageaccessentity.md) collection                                   | Collection of accountable users and groups that own the package. Not updatable after creation. Inherited from copilotPackage.                                                                                                                                                                                                                                                                                            |
| `platform`                 | String                                                                                     | The host platform this package targets (e.g., teams, outlook, web). Inherited from copilotPackage.                                                                                                                                                                                                                                                                                                                       |
| `publisher`                | String                                                                                     | Name of the organization or entity that published this package. Inherited from copilotPackage.                                                                                                                                                                                                                                                                                                                           |
| `requestMetadata`          | [copilotPackageRequestMetadata](copilotpackagerequestmetadata.md)                          | Nullable request details when loaded. Null on a regular detail read doesn't prove that no pending requests exist. See the linked type for version-specific availability and loading requirements.                                                                                                                                                                                                                        |
| `requestState`             | [copilotPackageRequestState](copilotpackage.md#copilotpackagerequeststate-enumeration)     | Nullable. Read-only. The combined State of a pending requested package. Null on ordinary catalog and keyed package reads. Supports `$filter` with `eq` on [List packages](../copilotpackages-list.md#filter-by-requested-package-state). Not sortable. Inherited from copilotPackage.                                                                                                                                    |
| `requestStatus`            | [copilotPackageRequestStatus](copilotpackage.md#copilotpackagerequeststatus-enumeration)   | Nullable. Status of the request associated with this package. Supports `$filter` with `eq` on [List packages](../copilotpackages-list.md). Inherited from copilotPackage.                                                                                                                                                                                                                                                |
| `requestType`              | [copilotPackageRequestType](copilotpackage.md#copilotpackagerequesttype-enumeration)       | Nullable. Kind of request associated with this package. Supports `$filter` with `eq` on [List packages](../copilotpackages-list.md). Inherited from copilotPackage.                                                                                                                                                                                                                                                      |
| `sensitivity`              | String                                                                                     | Sensitivity classification level indicating data handling requirements or compliance restrictions for the package.                                                                                                                                                                                                                                                                                                       |
| `sharedWithUsersAndGroups` | [packageAccessEntity](packageaccessentity.md) collection                                   | Collection of users and groups the agent has been shared with.                                                                                                                                                                                                                                                                                                                                                           |
| `shortDescription`         | String                                                                                     | Brief description providing an overview of the package's functionality. Inherited from copilotPackage.                                                                                                                                                                                                                                                                                                                   |
| `supportedHosts`           | String collection                                                                          | Collection of host applications where this package can be used. Inherited from copilotPackage.                                                                                                                                                                                                                                                                                                                           |
| `totalRunTimeInHours`      | Double                                                                                     | The total run time in hours for the agent in the last 30 days.                                                                                                                                                                                                                                                                                                                                                           |
| `totalSessions`            | Int32                                                                                      | The number of sessions for the agent in the last 30 days.                                                                                                                                                                                                                                                                                                                                                                |
| `type`                     | [packageType](copilotpackage.md#packagetype-enumeration)                                   | The type classification of the package. Inherited from copilotPackage.                                                                                                                                                                                                                                                                                                                                                   |
| `version`                  | String                                                                                     | Version string of the package (e.g., 1.2.3). Not updatable after creation. Inherited from copilotPackage.                                                                                                                                                                                                                                                                                                                |
| `zipFile`                  | Stream                                                                                     | The Copilot package file. Inherited from copilotPackage.                                                                                                                                                                                                                                                                                                                                                                 |

:::zone-end

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

:::zone pivot="graph-v1"

```json
{
  "@odata.type": "#microsoft.graph.copilotPackageDetail",
  "activeUsers": "Int32",
  "acquireUsersAndGroups": [
    {
      "@odata.type": "microsoft.graph.packageAccessEntity"
    }
  ],
  "agentIdentityId": "String",
  "allowedUsersAndGroups": [
    {
      "@odata.type": "microsoft.graph.packageAccessEntity"
    }
  ],
  "appId": "String",
  "assetId": "String",
  "availableTo": "String",
  "catalogStatus": "String",
  "categories": ["String"],
  "createdDateTime": "DateTimeOffset",
  "deployedTo": "String",
  "displayName": "String",
  "elementDetails": [
    {
      "@odata.type": "microsoft.graph.packageElementDetail"
    }
  ],
  "elementTypes": ["String"],
  "exceptionRate": "Double",
  "governanceMetadata": "String",
  "id": "String",
  "isBlocked": "Boolean",
  "lastModifiedDateTime": "DateTimeOffset",
  "lastUsedDateTime": "DateTimeOffset",
  "longDescription": "String",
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
  "sensitivity": "String",
  "sharedWithUsersAndGroups": [
    {
      "@odata.type": "microsoft.graph.packageAccessEntity"
    }
  ],
  "shortDescription": "String",
  "supportedHosts": ["String"],
  "totalRunTimeInHours": "Double",
  "totalSessions": "Int32",
  "type": "String",
  "version": "String",
  "zipFile": "Stream"
}
```

:::zone-end

:::zone pivot="graph-preview"

```json
{
  "@odata.type": "#microsoft.graph.copilotPackageDetail",
  "activeUsers": "Int32",
  "acquireUsersAndGroups": [
    {
      "@odata.type": "microsoft.graph.packageAccessEntity"
    }
  ],
  "agentIdentityId": "String",
  "allowedUsersAndGroups": [
    {
      "@odata.type": "microsoft.graph.packageAccessEntity"
    }
  ],
  "appId": "String",
  "assetId": "String",
  "availableTo": "String",
  "catalogStatus": "String",
  "categories": ["String"],
  "createdDateTime": "DateTimeOffset",
  "deployedTo": "String",
  "displayName": "String",
  "elementDetails": [
    {
      "@odata.type": "microsoft.graph.packageElementDetail"
    }
  ],
  "elementTypes": ["String"],
  "exceptionRate": "Double",
  "governanceMetadata": "String",
  "id": "String",
  "isBlocked": "Boolean",
  "lastModifiedDateTime": "DateTimeOffset",
  "lastUsedDateTime": "DateTimeOffset",
  "longDescription": "String",
  "manifestId": "String",
  "manifestVersion": "String",
  "owners": [
    {
      "@odata.type": "microsoft.graph.packageAccessEntity"
    }
  ],
  "platform": "String",
  "publisher": "String",
  "requestMetadata": {
    "@odata.type": "microsoft.graph.copilotPackageRequestMetadata"
  },
  "requestState": "String",
  "requestStatus": "String",
  "requestType": "String",
  "sensitivity": "String",
  "sharedWithUsersAndGroups": [
    {
      "@odata.type": "microsoft.graph.packageAccessEntity"
    }
  ],
  "shortDescription": "String",
  "supportedHosts": ["String"],
  "totalRunTimeInHours": "Double",
  "totalSessions": "Int32",
  "type": "String",
  "version": "String",
  "zipFile": "Stream"
}
```

:::zone-end
