---
id: sources-model-account-delete-config-dto-approval-config
title: AccountDeleteConfigDtoApprovalConfig
pagination_label: AccountDeleteConfigDtoApprovalConfig
sidebar_label: AccountDeleteConfigDtoApprovalConfig
sidebar_class_name: angularsdk
keywords: ['angular', 'Angular', 'sdk', 'AccountDeleteConfigDtoApprovalConfig', 'sources']
slug: /tools/sdk/angular/sources/models/account-delete-config-dto-approval-config
tags: ['SDK', 'Software Development Kit', 'AccountDeleteConfigDtoApprovalConfig', 'sources']
---

# AccountDeleteConfigDtoApprovalConfig

Import this model from the entry point of its package:

```typescript
import { AccountDeleteConfigDtoApprovalConfig } from '@sailpoint/angular-sdk/sources';
```

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**approvers** | **(optional)** `string` | Comma-separated list of the approvers of an account deletion request, in order. Values can be `manager`, `sourceOwner`, `accountOwner` and `workgroup:{workgroupId}`. | [default to undefined]
**comments** | **(optional)** `string` | Specifies when a comment is required: for all decisions (ALL), only to approve (APPROVAL), only to reject (REJECTION), or never (OFF). | [default to undefined]

