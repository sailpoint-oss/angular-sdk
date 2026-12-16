---
id: sod_violations-model-violation-prediction
title: ViolationPrediction
pagination_label: ViolationPrediction
sidebar_label: ViolationPrediction
sidebar_class_name: angularsdk
keywords: ['angular', 'Angular', 'sdk', 'ViolationPrediction', 'sod_violations']
slug: /tools/sdk/angular/sod_violations/models/violation-prediction
tags: ['SDK', 'Software Development Kit', 'ViolationPrediction', 'sod_violations']
---

# ViolationPrediction

Import this model from the entry point of its package:

```typescript
import { ViolationPrediction } from '@sailpoint/angular-sdk/sod_violations';
```

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**violationContexts** | **(optional)** `Array<ViolationContext>` | List of Violation Contexts | [default to undefined]
**preventSetting** | **(optional)** `string` | The preventive setting that applies to the predicted violations. It tells the caller how to handle the access request, for example `ALLOW` or `ALLOW_WITH_JUSTIFICATION`. The value is `NONE` when no preventive setting applies, for example when no violation is predicted. | [default to undefined]

