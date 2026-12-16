---
id: managed_clients-model-deployed-process
title: DeployedProcess
pagination_label: DeployedProcess
sidebar_label: DeployedProcess
sidebar_class_name: angularsdk
keywords: ['angular', 'Angular', 'sdk', 'DeployedProcess', 'managed_clients']
slug: /tools/sdk/angular/managed_clients/models/deployed-process
tags: ['SDK', 'Software Development Kit', 'DeployedProcess', 'managed_clients']
---

# DeployedProcess

Import this model from the entry point of its package:

```typescript
import { DeployedProcess } from '@sailpoint/angular-sdk/managed_clients';
```

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **(optional)** `string` | Name of the deployed process. | [default to undefined]
**version** | **(optional)** `string` | Version of the deployed process. | [default to undefined]
**status** | **(optional)** `string` | Status of the deployed process, as reported by the client. | [default to undefined]
**updateVersion** | **(optional)** `string` | Version that the process is being updated to, if an update is pending. | [default to undefined]

