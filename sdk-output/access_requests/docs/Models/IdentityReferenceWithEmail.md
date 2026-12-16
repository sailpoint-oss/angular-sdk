---
id: access_requests-model-identity-reference-with-email
title: IdentityReferenceWithEmail
pagination_label: IdentityReferenceWithEmail
sidebar_label: IdentityReferenceWithEmail
sidebar_class_name: angularsdk
keywords: ['angular', 'Angular', 'sdk', 'IdentityReferenceWithEmail', 'access_requests']
slug: /tools/sdk/angular/access_requests/models/identity-reference-with-email
tags: ['SDK', 'Software Development Kit', 'IdentityReferenceWithEmail', 'access_requests']
---

# IdentityReferenceWithEmail

Import this model from the entry point of its package:

```typescript
import { IdentityReferenceWithEmail } from '@sailpoint/angular-sdk/access_requests';
```

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **(optional)** `string` | DTO type of the referenced object. | [default to undefined]
**id** | **(optional)** `string` | ID of the referenced object. | [default to undefined]
**name** | **(optional)** `string` | Display name of the referenced object. | [default to undefined]
**email** | **(optional)** `string` | Email address of the referenced identity. Null for governance groups or when the identity has no email address. | [default to undefined]

