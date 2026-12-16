---
id: saved_search-model-savedsearchfilter
title: Savedsearchfilter
pagination_label: Savedsearchfilter
sidebar_label: Savedsearchfilter
sidebar_class_name: angularsdk
keywords: ['angular', 'Angular', 'sdk', 'Savedsearchfilter', 'saved_search']
slug: /tools/sdk/angular/saved_search/models/savedsearchfilter
tags: ['SDK', 'Software Development Kit', 'Savedsearchfilter', 'saved_search']
---

# Savedsearchfilter

Import this model from the entry point of its package:

```typescript
import { Savedsearchfilter } from '@sailpoint/angular-sdk/saved_search';
```

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **(optional)** `string` | Type of the filter. Additional values may be added in the future without notice. | [default to undefined]
**filters** | **(optional)** `Array<Savedsearchfilter>` | Filters that are combined by an `OR` filter. This is null for other filter types. | [default to undefined]
**range** | **(optional)** `SavedsearchfilterRange` |  | [default to undefined]
**terms** | **(optional)** `Array<string>` | The terms to be filtered. This is null when the filter type is not `TERMS`. | [default to undefined]
**matchAny** | **(optional)** `boolean` | Indicates whether a document matches when it matches any of the terms. | [default to false]
**exclude** | **(optional)** `boolean` | Indicates if the filter excludes results. | [default to false]

