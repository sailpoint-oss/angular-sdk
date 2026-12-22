---
id: connector_rule_management-model-connector-rule-draft-submission
title: ConnectorRuleDraftSubmission
pagination_label: ConnectorRuleDraftSubmission
sidebar_label: ConnectorRuleDraftSubmission
sidebar_class_name: angularsdk
keywords: ['angular', 'Angular', 'sdk', 'ConnectorRuleDraftSubmission', 'connector_rule_management']
slug: /tools/sdk/angular/connector_rule_management/models/connector-rule-draft-submission
tags: ['SDK', 'Software Development Kit', 'ConnectorRuleDraftSubmission', 'connector_rule_management']
---

# ConnectorRuleDraftSubmission

Import this model from the entry point of its package:

```typescript
import { ConnectorRuleDraftSubmission } from '@sailpoint/angular-sdk/connector_rule_management';
```

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | `string` | The ID of the connector rule. For a new rule, this is the ID the rule has once the change is approved. Use it to get the pending change. | [default to undefined]
**status** | `string` | Status of the submitted change. `PENDING_REVIEW` means the rule is being reviewed automatically and has not been sent to approvers yet. `PENDING_APPROVAL` means it is waiting for approvers. | [default to undefined]

