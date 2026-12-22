---
id: connector_rule_management-model-connector-rule-draft-metadata-approval
title: ConnectorRuleDraftMetadataApproval
pagination_label: ConnectorRuleDraftMetadataApproval
sidebar_label: ConnectorRuleDraftMetadataApproval
sidebar_class_name: angularsdk
keywords: ['angular', 'Angular', 'sdk', 'ConnectorRuleDraftMetadataApproval', 'connector_rule_management']
slug: /tools/sdk/angular/connector_rule_management/models/connector-rule-draft-metadata-approval
tags: ['SDK', 'Software Development Kit', 'ConnectorRuleDraftMetadataApproval', 'connector_rule_management']
---

# ConnectorRuleDraftMetadataApproval

Import this model from the entry point of its package:

```typescript
import { ConnectorRuleDraftMetadataApproval } from '@sailpoint/angular-sdk/connector_rule_management';
```

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**completed** | **(optional)** `string` | An ISO 8601 UTC timestamp when the approval ended. | [default to undefined]
**decidedBy** | **(optional)** `string` | Name of the approver who rejected the change. Only set when the status is `APPROVAL_REJECTED`. | [default to undefined]
**comments** | **(optional)** `Array<ConnectorRuleDraftComment>` | Comments made on the approval, oldest first. | [default to undefined]

