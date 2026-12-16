---
id: machine_identities-model-machine-identity-v2-risk
title: MachineIdentityV2Risk
pagination_label: MachineIdentityV2Risk
sidebar_label: MachineIdentityV2Risk
sidebar_class_name: angularsdk
keywords: ['angular', 'Angular', 'sdk', 'MachineIdentityV2Risk', 'machine_identities']
slug: /tools/sdk/angular/machine_identities/models/machine-identity-v2-risk
tags: ['SDK', 'Software Development Kit', 'MachineIdentityV2Risk', 'machine_identities']
---

# MachineIdentityV2Risk

Import this model from the entry point of its package:

```typescript
import { MachineIdentityV2Risk } from '@sailpoint/angular-sdk/machine_identities';
```

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**score** | **(optional)** `number` | Normalised risk score 0.0-100.0. Null when the machine identity is not classified yet. | [default to undefined]
**severity** | **(optional)** `string` | Risk severity bucket. `UNKNOWN` when the machine identity is not classified yet. | [default to undefined]

