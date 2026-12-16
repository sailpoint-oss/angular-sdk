---
id: access_requests-model-approval-status-dto-timeout-config
title: ApprovalStatusDtoTimeoutConfig
pagination_label: ApprovalStatusDtoTimeoutConfig
sidebar_label: ApprovalStatusDtoTimeoutConfig
sidebar_class_name: angularsdk
keywords: ['angular', 'Angular', 'sdk', 'ApprovalStatusDtoTimeoutConfig', 'access_requests']
slug: /tools/sdk/angular/access_requests/models/approval-status-dto-timeout-config
tags: ['SDK', 'Software Development Kit', 'ApprovalStatusDtoTimeoutConfig', 'access_requests']
---

# ApprovalStatusDtoTimeoutConfig

Import this model from the entry point of its package:

```typescript
import { ApprovalStatusDtoTimeoutConfig } from '@sailpoint/angular-sdk/access_requests';
```

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**enabled** | **(optional)** `boolean` | Indicates if timeout is enabled. | [default to false]
**daysUntilTimeout** | **(optional)** `number` | Number of days until the approval request times out. | [default to undefined]
**timeoutResult** | **(optional)** `string` | Result of the approval when it times out. | [default to undefined]

