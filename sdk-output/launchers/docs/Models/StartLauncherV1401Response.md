---
id: launchers-model-start-launcher-v1401-response
title: StartLauncherV1401Response
pagination_label: StartLauncherV1401Response
sidebar_label: StartLauncherV1401Response
sidebar_class_name: angularsdk
keywords: ['angular', 'Angular', 'sdk', 'StartLauncherV1401Response', 'launchers']
slug: /tools/sdk/angular/launchers/models/start-launcher-v1401-response
tags: ['SDK', 'Software Development Kit', 'StartLauncherV1401Response', 'launchers']
---

# StartLauncherV1401Response

Import this model from the entry point of its package:

```typescript
import { StartLauncherV1401Response } from '@sailpoint/angular-sdk/launchers';
```

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**error** | **(optional)** `string` | A message describing the error. Returned when the token is missing or not valid. | [default to undefined]
**detailCode** | **(optional)** `string` | Fine-grained error code that gives more detail about the error. | [default to undefined]
**trackingId** | **(optional)** `string` | Unique tracking id for the error. | [default to undefined]
**statusCode** | **(optional)** `number` | The HTTP status code of the response. | [default to undefined]
**messages** | **(optional)** `Array<ErrorMessageDto>` | Generic localized reason for the error. | [default to undefined]

