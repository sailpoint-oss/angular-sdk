---
id: work_reassignment-model-lookup-step
title: LookupStep
pagination_label: LookupStep
sidebar_label: LookupStep
sidebar_class_name: angularsdk
keywords: ['angular', 'Angular', 'sdk', 'LookupStep', 'work_reassignment']
slug: /tools/sdk/angular/work_reassignment/models/lookup-step
tags: ['SDK', 'Software Development Kit', 'LookupStep', 'work_reassignment']
---

# LookupStep

Import this model from the entry point of its package:

```typescript
import { LookupStep } from '@sailpoint/angular-sdk/work_reassignment';
```

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**reassignedToId** | **(optional)** `string` | The ID of the Identity who work is reassigned to | [default to undefined]
**reassignedToName** | **(optional)** `string` | The name of the Identity who work is reassigned to. Empty when the name is not known. | [default to undefined]
**reassignedFromId** | **(optional)** `string` | The ID of the Identity who work is reassigned from | [default to undefined]
**reassignedFromName** | **(optional)** `string` | The name of the Identity who work is reassigned from. Empty when the name is not known. | [default to undefined]
**reassignmentType** | **(optional)** `ReassignmentTypeEnum` |  | [default to undefined]

