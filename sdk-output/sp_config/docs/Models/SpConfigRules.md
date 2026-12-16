---
id: sp_config-model-sp-config-rules
title: SpConfigRules
pagination_label: SpConfigRules
sidebar_label: SpConfigRules
sidebar_class_name: angularsdk
keywords: ['angular', 'Angular', 'sdk', 'SpConfigRules', 'sp_config']
slug: /tools/sdk/angular/sp_config/models/sp-config-rules
tags: ['SDK', 'Software Development Kit', 'SpConfigRules', 'sp_config']
---

# SpConfigRules

Import this model from the entry point of its package:

```typescript
import { SpConfigRules } from '@sailpoint/angular-sdk/sp_config';
```

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**takeFromTargetRules** | **(optional)** `Array<SpConfigRule>` | Rules that take the value of a path from the target object instead of the source object. Null when the object type has no such rules. | [default to undefined]
**defaultRules** | **(optional)** `Array<SpConfigRule>` | Rules that set a default value for a path in the object. Null when the object type has no default rules. | [default to undefined]
**editable** | **(optional)** `boolean` | Indicates whether the object can be edited. | [default to false]

