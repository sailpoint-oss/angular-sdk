---
id: human_account_requests-model-human-account-create-request
title: HumanAccountCreateRequest
pagination_label: HumanAccountCreateRequest
sidebar_label: HumanAccountCreateRequest
sidebar_class_name: angularsdk
keywords: ['angular', 'Angular', 'sdk', 'HumanAccountCreateRequest', 'human_account_requests']
slug: /tools/sdk/angular/human_account_requests/models/human-account-create-request
tags: ['SDK', 'Software Development Kit', 'HumanAccountCreateRequest', 'human_account_requests']
---

# HumanAccountCreateRequest

Import this model from the entry point of its package:

```typescript
import { HumanAccountCreateRequest } from '@sailpoint/angular-sdk/human_account_requests';
```

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**identityId** | `string` | Id of the identity the account is requested for. | [default to undefined]
**subtypeId** | `string` | Id of the HUMAN account subtype of the account. Account creation must be enabled on this subtype. | [default to undefined]
**formId** | **(optional)** `string` | Id of the form the user filled in. Omit this when the request has no form. | [default to undefined]
**userInput** | **(optional)**  | Input collected from the user through the form. | [default to undefined]

