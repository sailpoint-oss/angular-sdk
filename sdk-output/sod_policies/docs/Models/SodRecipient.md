---
id: sod_policies-model-sod-recipient
title: SodRecipient
pagination_label: SodRecipient
sidebar_label: SodRecipient
sidebar_class_name: angularsdk
keywords: ['angular', 'Angular', 'sdk', 'SodRecipient', 'sod_policies']
slug: /tools/sdk/angular/sod_policies/models/sod-recipient
tags: ['SDK', 'Software Development Kit', 'SodRecipient', 'sod_policies']
---

# SodRecipient

Import this model from the entry point of its package:

```typescript
import { SodRecipient } from '@sailpoint/angular-sdk/sod_policies';
```

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **(optional)** `string` | SOD policy recipient DTO type. | [default to undefined]
**id** | **(optional)** `string` | SOD policy recipient\'s identity ID. | [default to undefined]
**name** | **(optional)** `string` | SOD policy recipient\'s display name. Can be `null` in schedule responses, because the schedule endpoints do not always resolve the display name. | [default to undefined]

