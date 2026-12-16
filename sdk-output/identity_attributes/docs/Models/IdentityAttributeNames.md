---
id: identity_attributes-model-identity-attribute-names
title: IdentityAttributeNames
pagination_label: IdentityAttributeNames
sidebar_label: IdentityAttributeNames
sidebar_class_name: angularsdk
keywords: ['angular', 'Angular', 'sdk', 'IdentityAttributeNames', 'identity_attributes']
slug: /tools/sdk/angular/identity_attributes/models/identity-attribute-names
tags: ['SDK', 'Software Development Kit', 'IdentityAttributeNames', 'identity_attributes']
---

# IdentityAttributeNames

Import this model from the entry point of its package:

```typescript
import { IdentityAttributeNames } from '@sailpoint/angular-sdk/identity_attributes';
```

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ids** | **(optional)** `Array<string>` | List of identity attributes\' technical names. | [default to undefined]
**ensureNotUsedInCorrelation** | **(optional)** `boolean` | If true, the service checks that no identity attribute in the list is used in a correlation configuration before it deletes them. | [default to false]

