---
title: What's New for Microsoft 365 Copilot Developers
description: Find out what's new in Microsoft 365 Copilot extensibility, including declarative agents, custom engine agents, connectors, Copilot APIs, and more.
author: lauragra
ms.author: jasonjoh
ms.localizationpriority: medium
ms.date: 12/16/2026
ms.topic: overview
---

<!-- markdownlint-disable MD024 -->
<!-- cSpell:ignore GCCH -->

# What's new in Microsoft 365 Copilot extensibility

As a developer, you can extend, enrich, and customize [Microsoft 365 Copilot](/microsoft-365-copilot/microsoft-365-copilot-overview) for the unique way your customers work. This article provides the latest information about what's new in Microsoft 365 Copilot extensibility.

For the latest information, announcements, and news about preview and generally available (GA) features, follow the [Microsoft 365 Copilot developer blog](https://devblogs.microsoft.com/microsoft365dev/category/microsoft-365-copilot/).

## December 2026

### Copilot package agent usage reports (preview)

Administrators can use the [agentUsage functions](api/admin-settings/package/copilotpackagedetail-agentusage.md) to get user activity for one Copilot package or agent activity for one reporting user. The reports include activity counts and reporting windows, distinguish unavailable counts from measured zero, and support optional user names in package reports.

These functions are available in beta only.

### Copilot package restore

The [restore reference](api/admin-settings/package/copilotpackage-restore.md) now documents the v1.0 request alongside the beta request. The action restores an eligible soft-deleted package by its retained title ID. It takes no request body and returns `204 No Content` on success.

## November 2026

### Agent registration request contract clarifications

The Agent Registration API reference clarifies that [`sourceAgentId` is required on create](api/admin-settings/agent-registration/agentregistration-create.md#request-body) and must be non-null, non-empty, and contain at least one non-whitespace character. For [updates](api/admin-settings/agent-registration/agentregistration-update.md#request-body), omitting `sourceAgentId` or supplying `null` preserves the stored value, while supplying an empty string updates it to an empty string. Reads of legacy [agent registrations](api/admin-settings/agent-registration/resources/agentregistration.md#properties) can return `null` for this property.

### Skills in Copilot Chat

Skills in Microsoft 365 Copilot Chat are generally available. Author reusable task instructions with optional resources and scripts for use directly in Chat, without creating a declarative agent. Users can select a skill explicitly or allow Copilot to select it automatically. Developers can distribute skills through supported plugin packages. See [Build skills for Copilot Chat](/plugins/build-copilot-chat-skills).

### Review Copilot credit requests with the Cost Management API

Administrators can list, review, approve, and reject users' requests for Copilot credits, individually or in bulk, with the new [credit request APIs](api/admin-settings/cost-management/resources/creditrequest.md) in the [Cost Management API](api/admin-settings/cost-management/overview.md).

## October 2026

### List tools in the Package Management API

Administrators can now use the `elementTypes` filter on [List packages](api/admin-settings/package/copilotpackages-list.md#filter-by-element-type) to return plugins, MCP servers, and skills in addition to agents, and can combine the `elementTypes` filter with request filters to review requests for plugins and MCP servers.

### Declarative agent manifest version 1.9

A new version of the declarative agent manifest schema is available. [Declarative agent manifest schema version 1.9](declarative-agent-manifest-1.9.md) adds the following features:

- Added the new top-level `agent_skills` property, which references skill directories that follow the Agent Skills standard.
- Added the new `Fabric` capability, which enables the agent to query and visualize Microsoft Fabric data within conversations.
- Made the `instructions` property on the root manifest object optional.

### Govern Copilot credit consumption with the Cost Management API

Administrators can create and manage spending policies, scope them to groups, configure per-service settings and threshold alerts, and diagnose per-user consumption with the new [Cost Management API](api/admin-settings/cost-management/overview.md).

### Usage reports in the Cost Management API

Administrators can now report Copilot credit consumption by user, security group, service, and funding class, and inspect a user's raw usage by service and session, with the new [usage reports](api/admin-settings/cost-management/overview.md#usage-report-time-selectors-and-paging) in the Cost Management API.

### Daily user detail for Copilot usage reports

A new [getMicrosoft365CopilotUsageUserDetailByDate](api/admin-settings/reports/copilotreportroot-getmicrosoft365copilotusageuserdetailbydate.md) function returns user-level Microsoft 365 Copilot usage detail for a single selected date, providing the user-date grain that complements the existing period-based usage report.

## August 2026

### Review requested packages in the Package Management API

Administrators can review the agents that users in the organization requested by filtering [List packages](api/admin-settings/package/copilotpackages-list.md) on the `requestStatus` or `requestType` property.

### Copilot package agent identity

The Package Management API now returns the Microsoft Entra agent identity identifier associated with a Copilot package in the `agentIdentityId` property. The property is available when you [list Copilot packages](api/admin-settings/package/copilotpackages-list.md) or [get Copilot package details](api/admin-settings/package/copilotpackagedetail-get.md).

## July 2026

### Declarative agent manifest version 1.8

A new version of the declarative agent manifest schema is available. [Declarative agent manifest schema version 1.8](declarative-agent-manifest-1.8.md) adds the following features:

- Added the new `EmailActions` capability to enable write operations on email such as triage, supervised send, delete, inbox rules, auto-reply, and folder management.
- Added the new `MeetingActions` capability to enable meeting and calendar actions such as scheduling events, creating time-finding polls, and surfacing time insights.
- Added the `file` property to the worker agent object as an alternative to `id` for referencing worker agents by file path.
- Added the `embedded_resource_snapshot_id` property to the embedded knowledge object.

### New version parameter for Copilot usage reports API

A `version` parameter is added to the [getMicrosoft365CopilotUserCountSummary](api/admin-settings/reports/copilotreportroot-getmicrosoft365copilotusercountsummary.md), [getMicrosoft365CopilotUserCountTrend](api/admin-settings/reports/copilotreportroot-getmicrosoft365copilotusercounttrend.md), and [getMicrosoft365CopilotUsageUserDetail](api/admin-settings/reports/copilotreportroot-getmicrosoft365copilotusageuserdetail.md) APIs that developers can use to request extra information in the generated reports.

## May 2026

### OneDrive knowledge in Agent Builder

Add folders and up to 50 OneDrive files as knowledge when you use Agent Builder in Microsoft 365 Copilot to build your agent. For more information, see [Add knowledge sources](/plugins/agent-builder-add-knowledge).

### Set default response mode in Agent Builder

When you build an agent in Agent Builder in Microsoft 365 Copilot, you can now set the default response mode for your agent. For more information, see [Set the default response mode](/plugins/agent-builder-build-agents#set-the-default-response-mode).

### Declarative agent manifest version 1.7

A new version of the declarative agent manifest schema is available. [Declarative agent manifest schema version 1.7](declarative-agent-manifest-1.7.md) adds the following features:

- Added the optional `editorial_answers` property so agents can match semantically similar user queries to predefined question and answer pairs.
- Added the optional `default_response_mode` property to the [Behavior overrides object](declarative-agent-manifest-1.7.md#behavior-overrides-object) so you can set the agent's default mode to `Auto`, `Think deeper`, or `Quick response`.
- Added the optional `depends_on` property to the [Conversation starters object](declarative-agent-manifest-1.7.md#conversation-starters-object) to specify capability dependencies for conversation starters.

### New agent templates added to Agent Builder

Agent Builder now includes eight new agent templates to help you quickly build declarative agents for common workplace scenarios:

- [AI Learning Advisor](/plugins/agent-template-ai-learning-advisor)
- [Executive Briefing Agent](/plugins/agent-template-executive-briefing)
- [My Company Policy](/plugins/agent-template-my-company-policy)
- [Personal News Digest](/plugins/agent-template-personal-news-digest)
- [Plan My Day](/plugins/agent-template-plan-my-day)
- [Project Delta Digest](/plugins/agent-template-project-delta-digest)
- [SME Finder](/plugins/agent-template-sme-finder)
- [Status Update Agent](/plugins/agent-template-status-update-agent)

For more information, see [Agent templates overview](/plugins/agent-templates-overview).

### Evaluate agents

Evaluate agents by using a comprehensive evaluation framework and tooling to refine agent performance. The Microsoft 365 Copilot Evaluations CLI tool enables developers to create, run, and analyze tests for their agents. For more information, see [Agent evaluation overview](/plugins/evaluation-overview) and [Microsoft 365 Copilot Evaluations CLI overview](/plugins/evaluations-cli-overview).

### Package Management API updates (preview)

The Package Management API has new capabilities for IT administrators to manage apps and agents in their Microsoft 365 organization. Administrators can now block and unblock packages to control their availability, update package metadata, and reassign package ownership. For more information, see [Package Management API overview](api/admin-settings/package/overview.md).

## April 2026

### Agent Registration API (preview)

The Agent Registration API enables developers and administrators to programmatically register and manage agents within their Microsoft 365 environment. The API supports creating, retrieving, updating, and deleting agent registrations with associated metadata and agent cards. For more information, see [Agent Registration API overview](api/admin-settings/agent-registration/overview.md).

### Copilot policy settings API (preview)

The Copilot policy settings API is now in preview. This API provides a unified endpoint to read and update Copilot settings across multiple policy services, including Cloud Policy Service (CPS) and Microsoft Intune. For more information, see [copilotPolicySetting resource type](api/admin-settings/resources/copilotpolicysetting.md).

## March 2026

### Share agents to teams in Microsoft Teams

You can now share agents that you built with Agent Builder in Microsoft 365 Copilot to teams as well as users and groups. For more information, see [Share and manage agents](/plugins/agent-builder-share-manage-agents).

### Use natural language to create an agent in Microsoft 365 Copilot

You can now create agents more quickly with Agent Builder in Microsoft 365 Copilot by using natural language. The agent is automatically configured for you. For more information, see [Use natural language to describe your agent](/plugins/agent-builder-build-agents#use-natural-language-to-describe-your-agent-recommended).

### Interactive UI widgets for declarative agents

You can now add interactive UI widgets to your declarative agents by extending MCP server-based actions by using the [OpenAI Apps SDK](https://developers.openai.com/apps-sdk). Widgets can render inline or in full-screen mode within Microsoft 365 Copilot. For more information, see [Add MCP apps to declarative agents in Microsoft 365 Copilot](/plugins/plugin-mcp-apps).

## February 2026

### Agent Builder availability in GCCH

Agent Builder is now available in Government Community Cloud High (GCCH) environments.

## January 2026

### Retrieval API pay-as-you-go consumption (preview)

The Microsoft 365 Copilot Retrieval API is now available to users without a Microsoft 365 Copilot add-on license through pay-as-you-go consumption (preview). This model provides access to the Retrieval API for tenant-level data sources such as SharePoint and Microsoft 365 Copilot connectors. For more information, see [Microsoft 365 Copilot Retrieval API pay-as-you-go consumption (preview)](api/ai-services/retrieval/paygo-retrieval.md).

## Related content

- [Microsoft 365 Copilot extensibility overview](overview.md)
- [What's new history](whats-new-history.md)
