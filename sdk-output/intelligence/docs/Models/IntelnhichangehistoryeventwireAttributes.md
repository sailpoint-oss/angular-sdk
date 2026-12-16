---
id: intelligence-model-intelnhichangehistoryeventwire-attributes
title: IntelnhichangehistoryeventwireAttributes
pagination_label: IntelnhichangehistoryeventwireAttributes
sidebar_label: IntelnhichangehistoryeventwireAttributes
sidebar_class_name: angularsdk
keywords: ['angular', 'Angular', 'sdk', 'IntelnhichangehistoryeventwireAttributes', 'intelligence']
slug: /tools/sdk/angular/intelligence/models/intelnhichangehistoryeventwire-attributes
tags: ['SDK', 'Software Development Kit', 'IntelnhichangehistoryeventwireAttributes', 'intelligence']
---

# IntelnhichangehistoryeventwireAttributes

Import this model from the entry point of its package:

```typescript
import { IntelnhichangehistoryeventwireAttributes } from '@sailpoint/angular-sdk/intelligence';
```

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ownerUpdateReason** | `string` | Why the owners changed. Set on owner changes only. | [default to undefined]
**sourceName** | `string` | On a response action, the security product that raised the alert, for example `CROWDSTRIKE`. On an AI agent\'s creation, aggregation, or deletion, the name of the agent\'s source.  | [default to undefined]
**actionType** | `string` | Response action that was requested. Set on response actions only. | [default to undefined]
**reason** | `string` | Reason given for the response action. Set on response actions only. | [default to undefined]
**externalAlertId** | `string` | Alert identifier in the security product that raised the alert. Set on response actions only. | [default to undefined]
**requestId** | `string` | Identifier of the response action request. Use it with the response action status endpoint. Set on response actions only. | [default to undefined]

