---
id: tenant-model-license
title: License
pagination_label: License
sidebar_label: License
sidebar_class_name: angularsdk
keywords: ['angular', 'Angular', 'sdk', 'License', 'tenant']
slug: /tools/sdk/angular/tenant/models/license
tags: ['SDK', 'Software Development Kit', 'License', 'tenant']
---

# License

Import this model from the entry point of its package:

```typescript
import { License } from '@sailpoint/angular-sdk/tenant';
```

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**licenseId** | **(optional)** `string` | Name of the license | [default to undefined]
**legacyFeatureName** | **(optional)** `string` | Legacy name of the license | [default to undefined]
**tierId** | **(optional)** `string` | Identifier of the license tier. Present only for licenses that have a tier. | [default to undefined]

