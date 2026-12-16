---
id: multi_host_integration-model-multi-host-integrations-meta
title: MultiHostIntegrationsMeta
pagination_label: MultiHostIntegrationsMeta
sidebar_label: MultiHostIntegrationsMeta
sidebar_class_name: angularsdk
keywords: ['angular', 'Angular', 'sdk', 'MultiHostIntegrationsMeta', 'multi_host_integration']
slug: /tools/sdk/angular/multi_host_integration/models/multi-host-integrations-meta
tags: ['SDK', 'Software Development Kit', 'MultiHostIntegrationsMeta', 'multi_host_integration']
---

# MultiHostIntegrationsMeta

Import this model from the entry point of its package:

```typescript
import { MultiHostIntegrationsMeta } from '@sailpoint/angular-sdk/multi_host_integration';
```

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**warnings** | **(optional)** `Array<SourceMetaWarningsInner>` | Warnings that tell that optional data was not available, for example that the workgroup name could not be read. | [default to undefined]
**skippedFields** | **(optional)** `Array<string>` | Names of the fields that were skipped because of errors or warnings. | [default to undefined]
**additionalFields** | **(optional)** `Array<string>` | Names of the fields that are available with the full detail level but are left out of this (slim) response. | [default to undefined]

