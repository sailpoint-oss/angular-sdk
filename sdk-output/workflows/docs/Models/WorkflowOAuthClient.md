---
id: workflows-model-workflow-o-auth-client
title: WorkflowOAuthClient
pagination_label: WorkflowOAuthClient
sidebar_label: WorkflowOAuthClient
sidebar_class_name: angularsdk
keywords: ['angular', 'Angular', 'sdk', 'WorkflowOAuthClient', 'workflows']
slug: /tools/sdk/angular/workflows/models/workflow-o-auth-client
tags: ['SDK', 'Software Development Kit', 'WorkflowOAuthClient', 'workflows']
---

# WorkflowOAuthClient

Import this model from the entry point of its package:

```typescript
import { WorkflowOAuthClient } from '@sailpoint/angular-sdk/workflows';
```

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **(optional)** `string` | OAuth client ID for the trigger. This is a UUID generated upon creation. | [default to undefined]
**secret** | **(optional)** `string` | OAuthClient secret. | [default to undefined]
**integrationId** | **(optional)** `string` | Vendor integration ID of the OAuth client, or null for a personal client. | [default to undefined]
**url** | **(optional)** `string` | URL for the external trigger to invoke | [default to undefined]

