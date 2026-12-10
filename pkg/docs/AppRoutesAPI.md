# \AppRoutesAPI

All URIs are relative to */v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**BulkOperateAppRoutes**](AppRoutesAPI.md#BulkOperateAppRoutes) | **Post** /app-routes/actions/bulk | Enable, disable or delete app routes
[**CreateAppRoute**](AppRoutesAPI.md#CreateAppRoute) | **Post** /app-routes | Create app route
[**DeleteAppRoute**](AppRoutesAPI.md#DeleteAppRoute) | **Delete** /app-routes/{id} | Delete app route
[**DeleteAppRouteSetting**](AppRoutesAPI.md#DeleteAppRouteSetting) | **Delete** /app-routes/{id}/settings/{name} | Delete app route setting
[**GetAppRoute**](AppRoutesAPI.md#GetAppRoute) | **Get** /app-routes/{id} | Get app route
[**GetUptimeCheck**](AppRoutesAPI.md#GetUptimeCheck) | **Get** /uptime-checks/{id} | Get an uptime check
[**ListAppEnvironmentRouteSettings**](AppRoutesAPI.md#ListAppEnvironmentRouteSettings) | **Get** /app-environments/route-settings/{id} | List app environment default route settings
[**ListAppRouteSettings**](AppRoutesAPI.md#ListAppRouteSettings) | **Get** /app-routes/{id}/settings | List app route settings
[**ListAppRoutes**](AppRoutesAPI.md#ListAppRoutes) | **Get** /app-routes | List app routes
[**ListEffectiveAppRouteSettings**](AppRoutesAPI.md#ListEffectiveAppRouteSettings) | **Get** /app-routes/{id}/effective-settings | List effective app route settings
[**ListUptimeChecks**](AppRoutesAPI.md#ListUptimeChecks) | **Get** /uptime-checks | List uptime checks
[**ReplaceAppEnvironmentRouteSettings**](AppRoutesAPI.md#ReplaceAppEnvironmentRouteSettings) | **Put** /app-environments/route-settings/{id} | Replace app environment default route settings
[**ReplaceAppRouteSettings**](AppRoutesAPI.md#ReplaceAppRouteSettings) | **Put** /app-routes/{id}/settings | Replace app route settings
[**RetryAppRouteCertificate**](AppRoutesAPI.md#RetryAppRouteCertificate) | **Post** /app-routes/{id}/actions/retry-certificate | Retry app route certificate
[**SetAppRouteSetting**](AppRoutesAPI.md#SetAppRouteSetting) | **Put** /app-routes/{id}/settings/{name} | Set app route setting
[**UpdateAppRoute**](AppRoutesAPI.md#UpdateAppRoute) | **Put** /app-routes/{id} | Update app route
[**UpdateAppRouteUptimeCheck**](AppRoutesAPI.md#UpdateAppRouteUptimeCheck) | **Put** /app-routes/{id}/uptime-check | Update the uptime check of a domain



## BulkOperateAppRoutes

> OperationResult BulkOperateAppRoutes(ctx).BulkAppRouteOperationInput(bulkAppRouteOperationInput).Execute()

Enable, disable or delete app routes



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/wodby/wodby-sdk-go/v4/pkg"
)

func main() {
	bulkAppRouteOperationInput := *openapiclient.NewBulkAppRouteOperationInput(int32(123), []int32{int32(123)}, "Operation_example") // BulkAppRouteOperationInput | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AppRoutesAPI.BulkOperateAppRoutes(context.Background()).BulkAppRouteOperationInput(bulkAppRouteOperationInput).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AppRoutesAPI.BulkOperateAppRoutes``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `BulkOperateAppRoutes`: OperationResult
	fmt.Fprintf(os.Stdout, "Response from `AppRoutesAPI.BulkOperateAppRoutes`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiBulkOperateAppRoutesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **bulkAppRouteOperationInput** | [**BulkAppRouteOperationInput**](BulkAppRouteOperationInput.md) |  | 

### Return type

[**OperationResult**](OperationResult.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## CreateAppRoute

> AppRoute CreateAppRoute(ctx).NewAppRouteInput(newAppRouteInput).Execute()

Create app route



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/wodby/wodby-sdk-go/v4/pkg"
)

func main() {
	newAppRouteInput := *openapiclient.NewNewAppRouteInput(int32(123), false, false, int32(123), "Host_example") // NewAppRouteInput | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AppRoutesAPI.CreateAppRoute(context.Background()).NewAppRouteInput(newAppRouteInput).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AppRoutesAPI.CreateAppRoute``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateAppRoute`: AppRoute
	fmt.Fprintf(os.Stdout, "Response from `AppRoutesAPI.CreateAppRoute`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateAppRouteRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **newAppRouteInput** | [**NewAppRouteInput**](NewAppRouteInput.md) |  | 

### Return type

[**AppRoute**](AppRoute.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DeleteAppRoute

> OperationResult DeleteAppRoute(ctx, id).Execute()

Delete app route



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/wodby/wodby-sdk-go/v4/pkg"
)

func main() {
	id := int32(56) // int32 | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AppRoutesAPI.DeleteAppRoute(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AppRoutesAPI.DeleteAppRoute``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `DeleteAppRoute`: OperationResult
	fmt.Fprintf(os.Stdout, "Response from `AppRoutesAPI.DeleteAppRoute`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteAppRouteRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**OperationResult**](OperationResult.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DeleteAppRouteSetting

> OperationResult DeleteAppRouteSetting(ctx, id, name).Execute()

Delete app route setting



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/wodby/wodby-sdk-go/v4/pkg"
)

func main() {
	id := int32(56) // int32 | 
	name := openapiclient.AppRouteSettingName("HTTPS_REDIRECT") // AppRouteSettingName | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AppRoutesAPI.DeleteAppRouteSetting(context.Background(), id, name).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AppRoutesAPI.DeleteAppRouteSetting``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `DeleteAppRouteSetting`: OperationResult
	fmt.Fprintf(os.Stdout, "Response from `AppRoutesAPI.DeleteAppRouteSetting`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** |  | 
**name** | [**AppRouteSettingName**](.md) |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteAppRouteSettingRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

[**OperationResult**](OperationResult.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetAppRoute

> AppRoute GetAppRoute(ctx, id).Execute()

Get app route



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/wodby/wodby-sdk-go/v4/pkg"
)

func main() {
	id := int32(56) // int32 | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AppRoutesAPI.GetAppRoute(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AppRoutesAPI.GetAppRoute``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetAppRoute`: AppRoute
	fmt.Fprintf(os.Stdout, "Response from `AppRoutesAPI.GetAppRoute`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetAppRouteRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**AppRoute**](AppRoute.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetUptimeCheck

> UptimeCheckDetail GetUptimeCheck(ctx, id).Execute()

Get an uptime check



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/wodby/wodby-sdk-go/v4/pkg"
)

func main() {
	id := int32(56) // int32 | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AppRoutesAPI.GetUptimeCheck(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AppRoutesAPI.GetUptimeCheck``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetUptimeCheck`: UptimeCheckDetail
	fmt.Fprintf(os.Stdout, "Response from `AppRoutesAPI.GetUptimeCheck`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetUptimeCheckRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**UptimeCheckDetail**](UptimeCheckDetail.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListAppEnvironmentRouteSettings

> []AppRouteSetting ListAppEnvironmentRouteSettings(ctx, id).Execute()

List app environment default route settings



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/wodby/wodby-sdk-go/v4/pkg"
)

func main() {
	id := int32(56) // int32 | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AppRoutesAPI.ListAppEnvironmentRouteSettings(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AppRoutesAPI.ListAppEnvironmentRouteSettings``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListAppEnvironmentRouteSettings`: []AppRouteSetting
	fmt.Fprintf(os.Stdout, "Response from `AppRoutesAPI.ListAppEnvironmentRouteSettings`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListAppEnvironmentRouteSettingsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**[]AppRouteSetting**](AppRouteSetting.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListAppRouteSettings

> []AppRouteSetting ListAppRouteSettings(ctx, id).Execute()

List app route settings



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/wodby/wodby-sdk-go/v4/pkg"
)

func main() {
	id := int32(56) // int32 | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AppRoutesAPI.ListAppRouteSettings(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AppRoutesAPI.ListAppRouteSettings``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListAppRouteSettings`: []AppRouteSetting
	fmt.Fprintf(os.Stdout, "Response from `AppRoutesAPI.ListAppRouteSettings`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListAppRouteSettingsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**[]AppRouteSetting**](AppRouteSetting.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListAppRoutes

> []AppRoute ListAppRoutes(ctx).AppInstanceId(appInstanceId).Execute()

List app routes



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/wodby/wodby-sdk-go/v4/pkg"
)

func main() {
	appInstanceId := int32(56) // int32 | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AppRoutesAPI.ListAppRoutes(context.Background()).AppInstanceId(appInstanceId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AppRoutesAPI.ListAppRoutes``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListAppRoutes`: []AppRoute
	fmt.Fprintf(os.Stdout, "Response from `AppRoutesAPI.ListAppRoutes`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListAppRoutesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **appInstanceId** | **int32** |  | 

### Return type

[**[]AppRoute**](AppRoute.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListEffectiveAppRouteSettings

> []EffectiveAppRouteSetting ListEffectiveAppRouteSettings(ctx, id).Execute()

List effective app route settings



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/wodby/wodby-sdk-go/v4/pkg"
)

func main() {
	id := int32(56) // int32 | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AppRoutesAPI.ListEffectiveAppRouteSettings(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AppRoutesAPI.ListEffectiveAppRouteSettings``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListEffectiveAppRouteSettings`: []EffectiveAppRouteSetting
	fmt.Fprintf(os.Stdout, "Response from `AppRoutesAPI.ListEffectiveAppRouteSettings`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListEffectiveAppRouteSettingsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**[]EffectiveAppRouteSetting**](EffectiveAppRouteSetting.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListUptimeChecks

> UptimeCheckOverview ListUptimeChecks(ctx).OrgId(orgId).ProjectIds(projectIds).Execute()

List uptime checks



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/wodby/wodby-sdk-go/v4/pkg"
)

func main() {
	orgId := int32(56) // int32 | Optional for API-key requests; defaults to the API key's organization. If provided, it must match the key's organization. (optional)
	projectIds := "projectIds_example" // string | Comma-separated project ids (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AppRoutesAPI.ListUptimeChecks(context.Background()).OrgId(orgId).ProjectIds(projectIds).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AppRoutesAPI.ListUptimeChecks``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListUptimeChecks`: UptimeCheckOverview
	fmt.Fprintf(os.Stdout, "Response from `AppRoutesAPI.ListUptimeChecks`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListUptimeChecksRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **orgId** | **int32** | Optional for API-key requests; defaults to the API key&#39;s organization. If provided, it must match the key&#39;s organization. | 
 **projectIds** | **string** | Comma-separated project ids | 

### Return type

[**UptimeCheckOverview**](UptimeCheckOverview.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ReplaceAppEnvironmentRouteSettings

> []AppRouteSetting ReplaceAppEnvironmentRouteSettings(ctx, id).AppRouteSettingsInput(appRouteSettingsInput).Execute()

Replace app environment default route settings



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/wodby/wodby-sdk-go/v4/pkg"
)

func main() {
	id := int32(56) // int32 | 
	appRouteSettingsInput := *openapiclient.NewAppRouteSettingsInput([]openapiclient.AppRouteSettingInput{*openapiclient.NewAppRouteSettingInput(openapiclient.AppRouteSettingName("HTTPS_REDIRECT"), "Value_example")}) // AppRouteSettingsInput | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AppRoutesAPI.ReplaceAppEnvironmentRouteSettings(context.Background(), id).AppRouteSettingsInput(appRouteSettingsInput).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AppRoutesAPI.ReplaceAppEnvironmentRouteSettings``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ReplaceAppEnvironmentRouteSettings`: []AppRouteSetting
	fmt.Fprintf(os.Stdout, "Response from `AppRoutesAPI.ReplaceAppEnvironmentRouteSettings`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiReplaceAppEnvironmentRouteSettingsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **appRouteSettingsInput** | [**AppRouteSettingsInput**](AppRouteSettingsInput.md) |  | 

### Return type

[**[]AppRouteSetting**](AppRouteSetting.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ReplaceAppRouteSettings

> []AppRouteSetting ReplaceAppRouteSettings(ctx, id).AppRouteSettingsInput(appRouteSettingsInput).Execute()

Replace app route settings



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/wodby/wodby-sdk-go/v4/pkg"
)

func main() {
	id := int32(56) // int32 | 
	appRouteSettingsInput := *openapiclient.NewAppRouteSettingsInput([]openapiclient.AppRouteSettingInput{*openapiclient.NewAppRouteSettingInput(openapiclient.AppRouteSettingName("HTTPS_REDIRECT"), "Value_example")}) // AppRouteSettingsInput | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AppRoutesAPI.ReplaceAppRouteSettings(context.Background(), id).AppRouteSettingsInput(appRouteSettingsInput).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AppRoutesAPI.ReplaceAppRouteSettings``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ReplaceAppRouteSettings`: []AppRouteSetting
	fmt.Fprintf(os.Stdout, "Response from `AppRoutesAPI.ReplaceAppRouteSettings`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiReplaceAppRouteSettingsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **appRouteSettingsInput** | [**AppRouteSettingsInput**](AppRouteSettingsInput.md) |  | 

### Return type

[**[]AppRouteSetting**](AppRouteSetting.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## RetryAppRouteCertificate

> OperationResult RetryAppRouteCertificate(ctx, id).Execute()

Retry app route certificate



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/wodby/wodby-sdk-go/v4/pkg"
)

func main() {
	id := int32(56) // int32 | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AppRoutesAPI.RetryAppRouteCertificate(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AppRoutesAPI.RetryAppRouteCertificate``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `RetryAppRouteCertificate`: OperationResult
	fmt.Fprintf(os.Stdout, "Response from `AppRoutesAPI.RetryAppRouteCertificate`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiRetryAppRouteCertificateRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**OperationResult**](OperationResult.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## SetAppRouteSetting

> AppRouteSetting SetAppRouteSetting(ctx, id, name).SetStringValueInput(setStringValueInput).Execute()

Set app route setting



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/wodby/wodby-sdk-go/v4/pkg"
)

func main() {
	id := int32(56) // int32 | 
	name := openapiclient.AppRouteSettingName("HTTPS_REDIRECT") // AppRouteSettingName | 
	setStringValueInput := *openapiclient.NewSetStringValueInput("Value_example") // SetStringValueInput | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AppRoutesAPI.SetAppRouteSetting(context.Background(), id, name).SetStringValueInput(setStringValueInput).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AppRoutesAPI.SetAppRouteSetting``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `SetAppRouteSetting`: AppRouteSetting
	fmt.Fprintf(os.Stdout, "Response from `AppRoutesAPI.SetAppRouteSetting`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** |  | 
**name** | [**AppRouteSettingName**](.md) |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiSetAppRouteSettingRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **setStringValueInput** | [**SetStringValueInput**](SetStringValueInput.md) |  | 

### Return type

[**AppRouteSetting**](AppRouteSetting.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateAppRoute

> AppRoute UpdateAppRoute(ctx, id).UpdateAppRouteInput(updateAppRouteInput).Execute()

Update app route



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/wodby/wodby-sdk-go/v4/pkg"
)

func main() {
	id := int32(56) // int32 | 
	updateAppRouteInput := *openapiclient.NewUpdateAppRouteInput() // UpdateAppRouteInput | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AppRoutesAPI.UpdateAppRoute(context.Background(), id).UpdateAppRouteInput(updateAppRouteInput).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AppRoutesAPI.UpdateAppRoute``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateAppRoute`: AppRoute
	fmt.Fprintf(os.Stdout, "Response from `AppRoutesAPI.UpdateAppRoute`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateAppRouteRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updateAppRouteInput** | [**UpdateAppRouteInput**](UpdateAppRouteInput.md) |  | 

### Return type

[**AppRoute**](AppRoute.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateAppRouteUptimeCheck

> AppRoute UpdateAppRouteUptimeCheck(ctx, id).AppRouteUptimeCheckInput(appRouteUptimeCheckInput).Execute()

Update the uptime check of a domain



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/wodby/wodby-sdk-go/v4/pkg"
)

func main() {
	id := int32(56) // int32 | 
	appRouteUptimeCheckInput := *openapiclient.NewAppRouteUptimeCheckInput() // AppRouteUptimeCheckInput | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AppRoutesAPI.UpdateAppRouteUptimeCheck(context.Background(), id).AppRouteUptimeCheckInput(appRouteUptimeCheckInput).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AppRoutesAPI.UpdateAppRouteUptimeCheck``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateAppRouteUptimeCheck`: AppRoute
	fmt.Fprintf(os.Stdout, "Response from `AppRoutesAPI.UpdateAppRouteUptimeCheck`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateAppRouteUptimeCheckRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **appRouteUptimeCheckInput** | [**AppRouteUptimeCheckInput**](AppRouteUptimeCheckInput.md) |  | 

### Return type

[**AppRoute**](AppRoute.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

