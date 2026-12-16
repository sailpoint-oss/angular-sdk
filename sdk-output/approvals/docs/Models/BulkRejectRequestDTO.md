---
id: approvals-model-bulk-reject-request-dto
title: BulkRejectRequestDTO
pagination_label: BulkRejectRequestDTO
sidebar_label: BulkRejectRequestDTO
sidebar_class_name: angularsdk
keywords: ['angular', 'Angular', 'sdk', 'BulkRejectRequestDTO', 'approvals']
slug: /tools/sdk/angular/approvals/models/bulk-reject-request-dto
tags: ['SDK', 'Software Development Kit', 'BulkRejectRequestDTO', 'approvals']
---

# BulkRejectRequestDTO

Import this model from the entry point of its package:

```typescript
import { BulkRejectRequestDTO } from '@sailpoint/angular-sdk/approvals';
```

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**approvalIds** | `Array<string>` | Array of Approval IDs (UUIDs) to be bulk rejected. At least one ID is required (400 otherwise). | [default to undefined]
**comment** | `string` | Comment to include with the bulk reject request. Required; an empty or blank comment is rejected with 400. | [default to undefined]

