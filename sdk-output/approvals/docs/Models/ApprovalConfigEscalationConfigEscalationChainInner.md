---
id: approvals-model-approval-config-escalation-config-escalation-chain-inner
title: ApprovalConfigEscalationConfigEscalationChainInner
pagination_label: ApprovalConfigEscalationConfigEscalationChainInner
sidebar_label: ApprovalConfigEscalationConfigEscalationChainInner
sidebar_class_name: angularsdk
keywords: ['angular', 'Angular', 'sdk', 'ApprovalConfigEscalationConfigEscalationChainInner', 'approvals']
slug: /tools/sdk/angular/approvals/models/approval-config-escalation-config-escalation-chain-inner
tags: ['SDK', 'Software Development Kit', 'ApprovalConfigEscalationConfigEscalationChainInner', 'approvals']
---

# ApprovalConfigEscalationConfigEscalationChainInner

Import this model from the entry point of its package:

```typescript
import { ApprovalConfigEscalationConfigEscalationChainInner } from '@sailpoint/angular-sdk/approvals';
```

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tier** | **(optional)** `number` | Position of this entry in the chain, starting at 1. Entries are assigned in this order. | [default to undefined]
**identityId** | **(optional)** `string` | Optional Identity ID of the type of identity defined in the \'identityType\' field. | [default to undefined]
**identityType** | **(optional)** `string` | Type of identityId in the escalation chain. | [default to undefined]

