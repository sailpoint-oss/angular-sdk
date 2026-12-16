---
id: connectors-model-connector-detail-privilege-criteria-inner
title: ConnectorDetailPrivilegeCriteriaInner
pagination_label: ConnectorDetailPrivilegeCriteriaInner
sidebar_label: ConnectorDetailPrivilegeCriteriaInner
sidebar_class_name: angularsdk
keywords: ['angular', 'Angular', 'sdk', 'ConnectorDetailPrivilegeCriteriaInner', 'connectors']
slug: /tools/sdk/angular/connectors/models/connector-detail-privilege-criteria-inner
tags: ['SDK', 'Software Development Kit', 'ConnectorDetailPrivilegeCriteriaInner', 'connectors']
---

# ConnectorDetailPrivilegeCriteriaInner

Import this model from the entry point of its package:

```typescript
import { ConnectorDetailPrivilegeCriteriaInner } from '@sailpoint/angular-sdk/connectors';
```

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **(optional)** `string` | The kind of privilege criteria. | [default to undefined]
**targetAction** | **(optional)** `string` | The privilege level to assign when the criteria match. | [default to undefined]
**version** | **(optional)** `string` | The version of the criteria definition. | [default to undefined]
**children** | **(optional)** `Array<{ [key: string]: any; }>` | The criteria conditions. Each condition names a target type, a property, an operator and values. | [default to undefined]

