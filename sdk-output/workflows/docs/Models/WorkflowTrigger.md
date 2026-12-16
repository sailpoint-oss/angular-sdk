---
id: workflows-model-workflow-trigger
title: WorkflowTrigger
pagination_label: WorkflowTrigger
sidebar_label: WorkflowTrigger
sidebar_class_name: angularsdk
keywords: ['angular', 'Angular', 'sdk', 'WorkflowTrigger', 'workflows']
slug: /tools/sdk/angular/workflows/models/workflow-trigger
tags: ['SDK', 'Software Development Kit', 'WorkflowTrigger', 'workflows']
---

# WorkflowTrigger

Import this model from the entry point of its package:

```typescript
import { WorkflowTrigger } from '@sailpoint/angular-sdk/workflows';
```

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | `string` | The trigger type. `AccessRequestTrigger` is used by workflows that are attached to access requests. | [default to undefined]
**displayName** | **(optional)** `string` | The trigger display name | [default to undefined]
**mode** | **(optional)** `string` | Mode used by the trigger. | [default to undefined]
**attributes** | `object` | Workflow Trigger Attributes. | [default to undefined]

