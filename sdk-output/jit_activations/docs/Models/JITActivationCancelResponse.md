---
id: jit_activations-model-jit-activation-cancel-response
title: JITActivationCancelResponse
pagination_label: JITActivationCancelResponse
sidebar_label: JITActivationCancelResponse
sidebar_class_name: angularsdk
keywords: ['angular', 'Angular', 'sdk', 'JITActivationCancelResponse', 'jit_activations']
slug: /tools/sdk/angular/jit_activations/models/jit-activation-cancel-response
tags: ['SDK', 'Software Development Kit', 'JITActivationCancelResponse', 'jit_activations']
---

# JITActivationCancelResponse

Import this model from the entry point of its package:

```typescript
import { JITActivationCancelResponse } from '@sailpoint/angular-sdk/jit_activations';
```

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | `string` | Temporal workflow id. The service builds it as JitActivation-{dashlessTenantId}#{connectionId}.  | [default to undefined]
**activationId** | **(optional)** `string` | JIT-P 1.5 activation id. Omitted when the workflow has none. | [default to undefined]
**connectionId** | `string` | Connection id from the request. | [default to undefined]
**status** | `string` | Status after the cancel signal is accepted. | [default to undefined]
**startTime** | **(optional)** `string` | Workflow creation time (ISO-8601). Null when it cannot be read. | [default to undefined]

