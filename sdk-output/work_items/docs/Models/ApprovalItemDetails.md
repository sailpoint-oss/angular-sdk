---
id: work_items-model-approval-item-details
title: ApprovalItemDetails
pagination_label: ApprovalItemDetails
sidebar_label: ApprovalItemDetails
sidebar_class_name: angularsdk
keywords: ['angular', 'Angular', 'sdk', 'ApprovalItemDetails', 'work_items']
slug: /tools/sdk/angular/work_items/models/approval-item-details
tags: ['SDK', 'Software Development Kit', 'ApprovalItemDetails', 'work_items']
---

# ApprovalItemDetails

Import this model from the entry point of its package:

```typescript
import { ApprovalItemDetails } from '@sailpoint/angular-sdk/work_items';
```

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **(optional)** `string` | The approval item\'s ID | [default to undefined]
**account** | **(optional)** `string` | The account referenced by the approval item | [default to undefined]
**application** | **(optional)** `string` | The name of the application/source | [default to undefined]
**name** | **(optional)** `string` | The attribute\'s name | [default to undefined]
**operation** | **(optional)** `string` | The attribute\'s operation | [default to undefined]
**value** | **(optional)** `string` | The attribute\'s value | [default to undefined]
**state** | **(optional)** `WorkItemState` |  | [default to undefined]
**reviewerComment** | **(optional)** `string` | Comment that the reviewer added when deciding this approval item. Null when there is no comment. | [default to undefined]
**reviewerCommentDate** | **(optional)** `string` | When the reviewer added the comment. Null when there is no comment. | [default to undefined]

