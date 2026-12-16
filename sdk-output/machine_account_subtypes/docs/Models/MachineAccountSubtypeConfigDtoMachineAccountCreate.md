---
id: machine_account_subtypes-model-machine-account-subtype-config-dto-machine-account-create
title: MachineAccountSubtypeConfigDtoMachineAccountCreate
pagination_label: MachineAccountSubtypeConfigDtoMachineAccountCreate
sidebar_label: MachineAccountSubtypeConfigDtoMachineAccountCreate
sidebar_class_name: angularsdk
keywords: ['angular', 'Angular', 'sdk', 'MachineAccountSubtypeConfigDtoMachineAccountCreate', 'machine_account_subtypes']
slug: /tools/sdk/angular/machine_account_subtypes/models/machine-account-subtype-config-dto-machine-account-create
tags: ['SDK', 'Software Development Kit', 'MachineAccountSubtypeConfigDtoMachineAccountCreate', 'machine_account_subtypes']
---

# MachineAccountSubtypeConfigDtoMachineAccountCreate

Import this model from the entry point of its package:

```typescript
import { MachineAccountSubtypeConfigDtoMachineAccountCreate } from '@sailpoint/angular-sdk/machine_account_subtypes';
```

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**accountCreateEnabled** | **(optional)** `boolean` | Specifies if the creation of machine accounts is allowed for this subtype. | [default to false]
**approvalRequired** | **(optional)** `boolean` | Specifies if approval is required for machine account creation requests for this subtype. | [default to false]
**formId** | **(optional)** `string` | Id of the form linked to subtype. Null when no form is linked. | [default to undefined]
**entitlementId** | **(optional)** `string` | Id of the system created entitlement upon enabling account creation for this subtype. Null until account creation is enabled. | [default to undefined]
**passwordSetting** | **(optional)** `string` | This is required before enabling the account creation to true. Default value will be null. | [default to undefined]
**passwordAttribute** | **(optional)** `string` | Name of the account attribute from the source\'s schema or new custom attribute to use when password settings is enabled. Null when no password attribute is set. | [default to undefined]
**approvalConfig** | **(optional)** `MachineSubtypeApprovalConfig` |  | [default to undefined]
**policy** | **(optional)** `object` | Not used by this API and always null. Read and change the machine account create provisioning policy of the subtype with the subtype provisioning policy API (`/source-subtypes/v2/{id}/provisioning-policy`). | [readonly] [default to undefined]

