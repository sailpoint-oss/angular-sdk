---
id: account_request_config-method-account-request-config
title: AccountRequestConfig
pagination_label: AccountRequestConfig
sidebar_label: AccountRequestConfig
sidebar_class_name: angularsdk
keywords: ['angular', 'Angular', 'sdk', 'AccountRequestConfig', 'account_request_config']
slug: /tools/sdk/angular/account_request_config/methods/account-request-config
tags: ['SDK', 'Software Development Kit', 'AccountRequestConfig', 'account_request_config']
---

# AccountRequestConfigService
  Use these APIs to get and update who may submit a standalone human account request. These APIs are experimental
and require the &#x60;X-SailPoint-Experimental&#x60; header.
 
Every method returns an `Observable`. All request paths are relative to the `baseUrl` you pass to `provideSailPoint()`.

Method | HTTP request | Description
------------- | ------------- | -------------
[**get-account-request-config-v2**](#get-account-request-config-v2) | **GET** `/accounts/v2/account-request-config` | Get account request config
[**update-account-request-config-v2**](#update-account-request-config-v2) | **PATCH** `/accounts/v2/account-request-config` | Update account request config


## get-account-request-config-v2
:::warning experimental
This API is currently in an experimental state. The API is subject to change based on feedback and further testing. You must include the X-SailPoint-Experimental header and set it to `true` to use this endpoint.
:::
Get account request config
Get the tenant configuration that controls who may submit a standalone human account request. The first read for a tenant creates the configuration with every option false.

[API Spec](https://developer.sailpoint.com/docs/api/get-account-request-config-v-2)

### Parameters

The service takes one object that holds every parameter. Its type is `GetAccountRequestConfigV2RequestParams`.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**xSailPointExperimental** | `string` | Use this header to enable this experimental API. | [optional] [default to &#39;true&#39;]

### Return type

`Observable<AccountRequestConfig>`

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### Example

```typescript
import { Component, inject } from '@angular/core';
import { AccountRequestConfigService } from '@sailpoint/angular-sdk/account_request_config';

@Component({ selector: 'app-example', template: '' })
export class ExampleComponent {
  private readonly api = inject(AccountRequestConfigService);

  getAccountRequestConfigV2(): void {
    const xSailPointExperimental: string = ; // Use this header to enable this experimental API. (optional)
    this.api.getAccountRequestConfigV2({  }).subscribe({
      next: (result) => console.log(result),
      error: (error) => console.error(error),
    });
  }
}
```

[[Back to top]](#)

## update-account-request-config-v2
:::warning experimental
This API is currently in an experimental state. The API is subject to change based on feedback and further testing. You must include the X-SailPoint-Experimental header and set it to `true` to use this endpoint.
:::
Update account request config
Update who may submit a standalone human account request. The body is a JSON Patch document. Each operation must replace one of `/allowRequestForSelf`, `/requestOnBehalfOfConfig/allowRequestOnBehalfOfAnyoneByAnyone`, or `/requestOnBehalfOfConfig/allowRequestOnBehalfOfEmployeeByManager` with a boolean. A request with any other path or operation returns 400 and leaves the stored configuration unchanged.

[API Spec](https://developer.sailpoint.com/docs/api/update-account-request-config-v-2)

### Parameters

The service takes one object that holds every parameter. Its type is `UpdateAccountRequestConfigV2RequestParams`.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**jsonPatchOperation** | `Array<JsonPatchOperation>` | JSON Patch operations, as defined by [RFC 6902](https://tools.ietf.org/html/rfc6902). | 
**xSailPointExperimental** | `string` | Use this header to enable this experimental API. | [optional] [default to &#39;true&#39;]

### Return type

`Observable<AccountRequestConfig>`

### HTTP request headers

- **Content-Type**: application/json-patch+json
- **Accept**: application/json

### Example

```typescript
import { Component, inject } from '@angular/core';
import { AccountRequestConfigService } from '@sailpoint/angular-sdk/account_request_config';
import { JsonPatchOperation } from '@sailpoint/angular-sdk/account_request_config';

@Component({ selector: 'app-example', template: '' })
export class ExampleComponent {
  private readonly api = inject(AccountRequestConfigService);

  updateAccountRequestConfigV2(): void {
    const jsonPatchOperation: Array<JsonPatchOperation> = ; // JSON Patch operations, as defined by [RFC 6902](https://tools.ietf.org/html/rfc6902).
    const xSailPointExperimental: string = ; // Use this header to enable this experimental API. (optional)
    this.api.updateAccountRequestConfigV2({ jsonPatchOperation: jsonPatchOperation }).subscribe({
      next: (result) => console.log(result),
      error: (error) => console.error(error),
    });
  }
}
```

[[Back to top]](#)

