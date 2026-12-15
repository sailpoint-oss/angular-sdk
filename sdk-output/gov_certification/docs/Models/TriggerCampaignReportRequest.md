---
id: gov_certification-model-trigger-campaign-report-request
title: TriggerCampaignReportRequest
pagination_label: TriggerCampaignReportRequest
sidebar_label: TriggerCampaignReportRequest
sidebar_class_name: angularsdk
keywords: ['angular', 'Angular', 'sdk', 'TriggerCampaignReportRequest', 'gov_certification']
slug: /tools/sdk/angular/gov_certification/models/trigger-campaign-report-request
tags: ['SDK', 'Software Development Kit', 'TriggerCampaignReportRequest', 'gov_certification']
---

# TriggerCampaignReportRequest

Import this model from the entry point of its package:

```typescript
import { TriggerCampaignReportRequest } from '@sailpoint/angular-sdk/gov_certification';
```

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | `CampaignReportType` |  | [default to undefined]
**format** | `CampaignReportFormat` |  | [default to undefined]
**name** | `string` | The name of the report, at most 400 characters. The name is converted into a single file name component: any character other than an ASCII letter, a digit, a space or one of `.`, `_`, `-`, `(` and `)` becomes `_`. Leading characters that are not letters or digits are removed, and a name with no letter or digit left is rejected. The final name will include a timestamp and the appropriate extension based on the format value. | [default to undefined]

