---
id: intelligence-model-intelnhichangehistory
title: Intelnhichangehistory
pagination_label: Intelnhichangehistory
sidebar_label: Intelnhichangehistory
sidebar_class_name: angularsdk
keywords: ['angular', 'Angular', 'sdk', 'Intelnhichangehistory', 'intelligence']
slug: /tools/sdk/angular/intelligence/models/intelnhichangehistory
tags: ['SDK', 'Software Development Kit', 'Intelnhichangehistory', 'intelligence']
---

# Intelnhichangehistory

Import this model from the entry point of its package:

```typescript
import { Intelnhichangehistory } from '@sailpoint/angular-sdk/intelligence';
```

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | **(optional)** `Array<Intelnhichangehistoryeventwire>` | First page of audit events, up to 10. | [default to undefined]
**totalCount** | **(optional)** `number` | Total number of audit events. Omitted when `items` is empty. | [default to undefined]
**next** | **(optional)** `string` | URL for the next page of audit events. Omitted when everything fits on this page. | [default to undefined]
**message** | **(optional)** `string` | Set when audit events could not be loaded. `items`, `totalCount`, and `next` are omitted. | [default to undefined]
**reason** | **(optional)** `Intelenrichmentfailurereason` |  | [default to undefined]

