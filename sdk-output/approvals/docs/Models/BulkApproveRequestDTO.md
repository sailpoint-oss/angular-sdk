---
id: approvals-model-bulk-approve-request-dto
title: BulkApproveRequestDTO
pagination_label: BulkApproveRequestDTO
sidebar_label: BulkApproveRequestDTO
sidebar_class_name: angularsdk
keywords: ['angular', 'Angular', 'sdk', 'BulkApproveRequestDTO', 'approvals']
slug: /tools/sdk/angular/approvals/models/bulk-approve-request-dto
tags: ['SDK', 'Software Development Kit', 'BulkApproveRequestDTO', 'approvals']
---

# BulkApproveRequestDTO

Import this model from the entry point of its package:

```typescript
import { BulkApproveRequestDTO } from '@sailpoint/angular-sdk/approvals';
```

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**approvalIds** | `Array<string>` | Array of Approval IDs (UUIDs) to be bulk approved. At least one ID is required (400 otherwise). | [default to undefined]
**comment** | `string` | Comment to include with the bulk approval request. Required; an empty or blank comment is rejected with 400. | [default to undefined]
**additionalAttributes** | **(optional)**  | Additional attributes to include with the bulk approval request | [default to undefined]

