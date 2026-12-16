---
id: iai_role_mining-model-iai-error-response-dto
title: IAIErrorResponseDto
pagination_label: IAIErrorResponseDto
sidebar_label: IAIErrorResponseDto
sidebar_class_name: angularsdk
keywords: ['angular', 'Angular', 'sdk', 'IAIErrorResponseDto', 'iai_role_mining']
slug: /tools/sdk/angular/iai_role_mining/models/iai-error-response-dto
tags: ['SDK', 'Software Development Kit', 'IAIErrorResponseDto', 'iai_role_mining']
---

# IAIErrorResponseDto

Import this model from the entry point of its package:

```typescript
import { IAIErrorResponseDto } from '@sailpoint/angular-sdk/iai_role_mining';
```

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**detailCode** | **(optional)** `string` | Fine-grained error code providing more detail of the error. | [default to undefined]
**trackingId** | **(optional)** `string` | Unique tracking id for the error. | [default to undefined]
**messages** | **(optional)** `Array<ErrorMessageDto>` | Generic localized reason for error | [default to undefined]
**causes** | **(optional)** `Array<ErrorMessageDto>` | Plain-text descriptive reasons to provide additional detail to the text provided in the messages field | [default to undefined]
**message** | **(optional)** `ErrorMessageDto` | The localized message that describes the error. | [default to undefined]

