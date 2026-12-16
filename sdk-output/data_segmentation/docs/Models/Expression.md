---
id: data_segmentation-model-expression
title: Expression
pagination_label: Expression
sidebar_label: Expression
sidebar_class_name: angularsdk
keywords: ['angular', 'Angular', 'sdk', 'Expression', 'data_segmentation']
slug: /tools/sdk/angular/data_segmentation/models/expression
tags: ['SDK', 'Software Development Kit', 'Expression', 'data_segmentation']
---

# Expression

Import this model from the entry point of its package:

```typescript
import { Expression } from '@sailpoint/angular-sdk/data_segmentation';
```

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**operator** | **(optional)** `string` | Operator for the expression | [default to undefined]
**attribute** | **(optional)** `string` | Name for the attribute | [default to undefined]
**value** | **(optional)** `Value` |  | [default to undefined]
**metadata** | **(optional)** `ExpressionMetadata` |  | [default to undefined]
**children** | **(optional)** `Array<ExpressionChildrenInner>` | List of expressions | [default to undefined]

