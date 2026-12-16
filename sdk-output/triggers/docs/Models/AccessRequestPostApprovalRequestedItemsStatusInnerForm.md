---
id: triggers-model-access-request-post-approval-requested-items-status-inner-form
title: AccessRequestPostApprovalRequestedItemsStatusInnerForm
pagination_label: AccessRequestPostApprovalRequestedItemsStatusInnerForm
sidebar_label: AccessRequestPostApprovalRequestedItemsStatusInnerForm
sidebar_class_name: angularsdk
keywords: ['angular', 'Angular', 'sdk', 'AccessRequestPostApprovalRequestedItemsStatusInnerForm', 'triggers']
slug: /tools/sdk/angular/triggers/models/access-request-post-approval-requested-items-status-inner-form
tags: ['SDK', 'Software Development Kit', 'AccessRequestPostApprovalRequestedItemsStatusInnerForm', 'triggers']
---

# AccessRequestPostApprovalRequestedItemsStatusInnerForm

Import this model from the entry point of its package:

```typescript
import { AccessRequestPostApprovalRequestedItemsStatusInnerForm } from '@sailpoint/angular-sdk/triggers';
```

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**formDefinitionId** | **(optional)** `string` | ID of the form definition that was completed for this item. | [default to undefined]
**formInstanceId** | **(optional)** `string` | ID of the completed form instance. | [default to undefined]
**formData** | **(optional)**  | Key-value pairs (form field technical name to value) from the completed form instance. | [default to undefined]
**formElements** | **(optional)** `Array<{ [key: string]: any; }>` | Optional form element definitions when present. Shape follows the form instance payload. | [default to undefined]
**formConditions** | **(optional)** `Array<{ [key: string]: any; }>` | Optional conditional display rules when present. Shape follows the form instance payload; do not depend on a fixed condition schema in this API. | [default to undefined]
**formInstanceInputs** | **(optional)**  | Optional inputs passed into the form instance when present. Copied from the form instance payload as-is. | [default to undefined]

