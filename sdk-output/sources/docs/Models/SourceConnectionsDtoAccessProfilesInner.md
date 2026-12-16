---
id: sources-model-source-connections-dto-access-profiles-inner
title: SourceConnectionsDtoAccessProfilesInner
pagination_label: SourceConnectionsDtoAccessProfilesInner
sidebar_label: SourceConnectionsDtoAccessProfilesInner
sidebar_class_name: angularsdk
keywords: ['angular', 'Angular', 'sdk', 'SourceConnectionsDtoAccessProfilesInner', 'sources']
slug: /tools/sdk/angular/sources/models/source-connections-dto-access-profiles-inner
tags: ['SDK', 'Software Development Kit', 'SourceConnectionsDtoAccessProfilesInner', 'sources']
---

# SourceConnectionsDtoAccessProfilesInner

Import this model from the entry point of its package:

```typescript
import { SourceConnectionsDtoAccessProfilesInner } from '@sailpoint/angular-sdk/sources';
```

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **(optional)** `string` | Access profile ID. | [default to undefined]
**name** | **(optional)** `string` | Access profile name. | [default to undefined]
**description** | **(optional)** `string` | Access profile description. | [default to undefined]
**enabled** | **(optional)** `boolean` | True if the access profile is enabled. | [default to false]
**requestable** | **(optional)** `boolean` | True if the access profile can be requested. | [default to false]
**owner** | **(optional)**  | Reference to the owner identity of the access profile. | [default to undefined]
**source** | **(optional)**  | Reference to the source of the access profile. | [default to undefined]
**created** | **(optional)** `string` | Date-time when the access profile was created. | [default to undefined]
**modified** | **(optional)** `string` | Date-time when the access profile was last modified. | [default to undefined]

