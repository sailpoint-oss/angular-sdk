---
id: jit_activations-model-jit-activation-effective-duration-response
title: JITActivationEffectiveDurationResponse
pagination_label: JITActivationEffectiveDurationResponse
sidebar_label: JITActivationEffectiveDurationResponse
sidebar_class_name: angularsdk
keywords: ['angular', 'Angular', 'sdk', 'JITActivationEffectiveDurationResponse', 'jit_activations']
slug: /tools/sdk/angular/jit_activations/models/jit-activation-effective-duration-response
tags: ['SDK', 'Software Development Kit', 'JITActivationEffectiveDurationResponse', 'jit_activations']
---

# JITActivationEffectiveDurationResponse

Import this model from the entry point of its package:

```typescript
import { JITActivationEffectiveDurationResponse } from '@sailpoint/angular-sdk/jit_activations';
```

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**maxActivationPeriodMins** | `number` | Maximum activation duration in minutes allowed for the connection. | [default to undefined]
**maxActivationPeriodExtensionMins** | `number` | Maximum extension duration in minutes allowed for the connection. | [default to undefined]
**defaultMaxActivationPeriodMins** | `number` | Default activation duration in minutes for the connection. This value does not exceed `maxActivationPeriodMins`.  | [default to undefined]
**defaultMaxActivationPeriodExtensionMins** | `number` | Default extension duration in minutes for the connection. This value does not exceed `maxActivationPeriodExtensionMins`.  | [default to undefined]

