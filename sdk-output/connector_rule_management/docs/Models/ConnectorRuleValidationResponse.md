---
id: connector_rule_management-model-connector-rule-validation-response
title: ConnectorRuleValidationResponse
pagination_label: ConnectorRuleValidationResponse
sidebar_label: ConnectorRuleValidationResponse
sidebar_class_name: angularsdk
keywords: ['angular', 'Angular', 'sdk', 'ConnectorRuleValidationResponse', 'connector_rule_management']
slug: /tools/sdk/angular/connector_rule_management/models/connector-rule-validation-response
tags: ['SDK', 'Software Development Kit', 'ConnectorRuleValidationResponse', 'connector_rule_management']
---

# ConnectorRuleValidationResponse

Import this model from the entry point of its package:

```typescript
import { ConnectorRuleValidationResponse } from '@sailpoint/angular-sdk/connector_rule_management';
```

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**state** | `string` | `OK` when the code has no issues, `ERROR` when `details` lists issues to fix. | [default to undefined]
**details** | `Array<ConnectorRuleValidationResponseDetailsInner>` |  | [default to undefined]

