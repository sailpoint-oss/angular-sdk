---
id: identities-model-processing-details
title: ProcessingDetails
pagination_label: ProcessingDetails
sidebar_label: ProcessingDetails
sidebar_class_name: angularsdk
keywords: ['angular', 'Angular', 'sdk', 'ProcessingDetails', 'identities']
slug: /tools/sdk/angular/identities/models/processing-details
tags: ['SDK', 'Software Development Kit', 'ProcessingDetails', 'identities']
---

# ProcessingDetails

Import this model from the entry point of its package:

```typescript
import { ProcessingDetails } from '@sailpoint/angular-sdk/identities';
```

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date** | **(optional)** `string` | When the processing failed. | [default to undefined]
**stage** | **(optional)** `string` | The processing stage in which the failure happened. | [default to undefined]
**retryCount** | **(optional)** `number` | How many times processing was retried. | [default to undefined]
**stackTrace** | **(optional)** `string` | Stack trace of the processing error. | [default to undefined]
**message** | **(optional)** `string` | Message of the processing error. | [default to undefined]

