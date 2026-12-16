---
id: machine_accounts-model-machine-account-all-of-owners
title: MachineAccountAllOfOwners
pagination_label: MachineAccountAllOfOwners
sidebar_label: MachineAccountAllOfOwners
sidebar_class_name: angularsdk
keywords: ['angular', 'Angular', 'sdk', 'MachineAccountAllOfOwners', 'machine_accounts']
slug: /tools/sdk/angular/machine_accounts/models/machine-account-all-of-owners
tags: ['SDK', 'Software Development Kit', 'MachineAccountAllOfOwners', 'machine_accounts']
---

# MachineAccountAllOfOwners

Import this model from the entry point of its package:

```typescript
import { MachineAccountAllOfOwners } from '@sailpoint/angular-sdk/machine_accounts';
```

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**primary** | **(optional)** `BaseReferenceDto` | The identity selected as the primary owner. | [default to undefined]
**secondary** | **(optional)** `Array<BaseReferenceDto>` | The secondary owners. Entries are either up to ten identities (type `IDENTITY`) or one governance group (type `GOVERNANCE_GROUP`), not both. | [default to undefined]

