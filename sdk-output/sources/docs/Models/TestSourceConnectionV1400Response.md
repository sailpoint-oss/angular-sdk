---
id: sources-model-test-source-connection-v1400-response
title: TestSourceConnectionV1400Response
pagination_label: TestSourceConnectionV1400Response
sidebar_label: TestSourceConnectionV1400Response
sidebar_class_name: angularsdk
keywords: ['angular', 'Angular', 'sdk', 'TestSourceConnectionV1400Response', 'sources']
slug: /tools/sdk/angular/sources/models/test-source-connection-v1400-response
tags: ['SDK', 'Software Development Kit', 'TestSourceConnectionV1400Response', 'sources']
---

# TestSourceConnectionV1400Response

Import this model from the entry point of its package:

```typescript
import { TestSourceConnectionV1400Response } from '@sailpoint/angular-sdk/sources';
```

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**detailCode** | **(optional)** `string` | Fine-grained error code providing more detail of the error. | [default to undefined]
**trackingId** | **(optional)** `string` | Unique tracking ID of the error. | [default to undefined]
**messages** | **(optional)** `Array<ErrorMessageDto>` | Generic localized reason for error | [default to undefined]
**causes** | **(optional)** `Array<ErrorMessageDto>` | Plain-text descriptive reasons to provide additional detail to the text provided in the messages field | [default to undefined]
**errorName** | **(optional)** `string` | Name of the error. | [default to undefined]
**errorMessage** | **(optional)** `string` | Description of the error. | [default to undefined]

