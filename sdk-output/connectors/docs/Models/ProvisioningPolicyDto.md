---
id: connectors-model-provisioning-policy-dto
title: ProvisioningPolicyDto
pagination_label: ProvisioningPolicyDto
sidebar_label: ProvisioningPolicyDto
sidebar_class_name: angularsdk
keywords: ['angular', 'Angular', 'sdk', 'ProvisioningPolicyDto', 'connectors']
slug: /tools/sdk/angular/connectors/models/provisioning-policy-dto
tags: ['SDK', 'Software Development Kit', 'ProvisioningPolicyDto', 'connectors']
---

# ProvisioningPolicyDto

Import this model from the entry point of its package:

```typescript
import { ProvisioningPolicyDto } from '@sailpoint/angular-sdk/connectors';
```

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | `string` | the provisioning policy name | [default to undefined]
**description** | **(optional)** `string` | the description of the provisioning policy. This is null when the policy has no description. | [default to undefined]
**usageType** | **(optional)** `UsageType` |  | [default to undefined]
**fields** | **(optional)** `Array<FieldDetailsDto>` |  | [default to undefined]

