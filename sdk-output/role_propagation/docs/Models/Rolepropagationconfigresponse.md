---
id: role_propagation-model-rolepropagationconfigresponse
title: Rolepropagationconfigresponse
pagination_label: Rolepropagationconfigresponse
sidebar_label: Rolepropagationconfigresponse
sidebar_class_name: angularsdk
keywords: ['angular', 'Angular', 'sdk', 'Rolepropagationconfigresponse', 'role_propagation']
slug: /tools/sdk/angular/role_propagation/models/rolepropagationconfigresponse
tags: ['SDK', 'Software Development Kit', 'Rolepropagationconfigresponse', 'role_propagation']
---

# Rolepropagationconfigresponse

Import this model from the entry point of its package:

```typescript
import { Rolepropagationconfigresponse } from '@sailpoint/angular-sdk/role_propagation';
```

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**enabled** | **(optional)** `boolean` | Indicates if the Role Change Propagation process is enabled for the tenant | [default to false]
**enabledDate** | **(optional)** `string` | The time when Role Change Propagation Process was last enabled on the tenant. It is null when the process has never been enabled. | [default to undefined]
**createdDate** | **(optional)** `string` | The time when Role Change Propagation Configuration was first created for the tenant | [default to undefined]
**modifiedDate** | **(optional)** `string` | The time when Role Change Propagation Config was updated on the tenant | [default to undefined]

