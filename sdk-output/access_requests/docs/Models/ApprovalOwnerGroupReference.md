---
id: access_requests-model-approval-owner-group-reference
title: ApprovalOwnerGroupReference
pagination_label: ApprovalOwnerGroupReference
sidebar_label: ApprovalOwnerGroupReference
sidebar_class_name: angularsdk
keywords: ['angular', 'Angular', 'sdk', 'ApprovalOwnerGroupReference', 'access_requests']
slug: /tools/sdk/angular/access_requests/models/approval-owner-group-reference
tags: ['SDK', 'Software Development Kit', 'ApprovalOwnerGroupReference', 'access_requests']
---

# ApprovalOwnerGroupReference

Import this model from the entry point of its package:

```typescript
import { ApprovalOwnerGroupReference } from '@sailpoint/angular-sdk/access_requests';
```

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **(optional)** `string` | Type of the owner. | [default to undefined]
**id** | **(optional)** `string` | ID of the owner. | [default to undefined]
**name** | **(optional)** `string` | Display name of the owner. | [default to undefined]
**serialOrder** | **(optional)** `number` | Position of this owner in a serial approval chain. | [default to undefined]
**members** | **(optional)** `Array<IdentityReferenceWithEmail>` | Members of the owner group. | [default to undefined]

