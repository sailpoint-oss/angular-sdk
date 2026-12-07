---
id: jit_access-model-jit-ticket-connection-test-response
title: JITTicketConnectionTestResponse
pagination_label: JITTicketConnectionTestResponse
sidebar_label: JITTicketConnectionTestResponse
sidebar_class_name: angularsdk
keywords: ['angular', 'Angular', 'sdk', 'JITTicketConnectionTestResponse', 'jit_access']
slug: /tools/sdk/angular/jit_access/models/jit-ticket-connection-test-response
tags: ['SDK', 'Software Development Kit', 'JITTicketConnectionTestResponse', 'jit_access']
---

# JITTicketConnectionTestResponse

Import this model from the entry point of its package:

```typescript
import { JITTicketConnectionTestResponse } from '@sailpoint/angular-sdk/jit_access';
```

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**success** | `boolean` | True when the connection to the configured ServiceNow instance succeeded. | [default to undefined]
**statusCode** | **(optional)** `number` | HTTP status returned by ServiceNow or by the OAuth token endpoint. Null when no HTTP response was received, such as a timeout or a missing credential reference.  | [default to undefined]
**errorMessage** | **(optional)** `string` | Failure detail. Null when success is true. | [default to undefined]

