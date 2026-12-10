# \AppEnvironmentsAPI

All URIs are relative to */v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CleanupAppEnvironmentMigration**](AppEnvironmentsAPI.md#CleanupAppEnvironmentMigration) | **Post** /app-environment-migrations/{id}/actions/cleanup | Clean up app environment migration
[**CreateAppAccess**](AppEnvironmentsAPI.md#CreateAppAccess) | **Post** /app-environment-accesses/{id} | Create Private App Access
[**CreateAppAnnotation**](AppEnvironmentsAPI.md#CreateAppAnnotation) | **Post** /app-annotations | Create app annotation
[**CreateAppEnvironment**](AppEnvironmentsAPI.md#CreateAppEnvironment) | **Post** /app-environments | Create app environment
[**DeleteAppAccess**](AppEnvironmentsAPI.md#DeleteAppAccess) | **Delete** /app-accesses/{id} | Delete Private App Access
[**DeleteAppAnnotation**](AppEnvironmentsAPI.md#DeleteAppAnnotation) | **Delete** /app-annotations/{id} | Delete app annotation
[**DeleteAppEnvironment**](AppEnvironmentsAPI.md#DeleteAppEnvironment) | **Delete** /app-environments/{id} | Delete app environment
[**GetAppAccess**](AppEnvironmentsAPI.md#GetAppAccess) | **Get** /app-accesses/{id} | Get Private App Access
[**GetAppAnnotation**](AppEnvironmentsAPI.md#GetAppAnnotation) | **Get** /app-annotations/{id} | Get app annotation
[**GetAppEnvironment**](AppEnvironmentsAPI.md#GetAppEnvironment) | **Get** /app-environments/{id} | Get app environment
[**GetAppEnvironmentAccess**](AppEnvironmentsAPI.md#GetAppEnvironmentAccess) | **Get** /app-environment-accesses/{id} | Get app environment Private App Access
[**GetAppEnvironmentByName**](AppEnvironmentsAPI.md#GetAppEnvironmentByName) | **Get** /app-environments/by-name/{appName}/{environmentName} | Get app environment by name
[**GetAppEnvironmentCICDSettings**](AppEnvironmentsAPI.md#GetAppEnvironmentCICDSettings) | **Get** /app-environments/cicd-settings/{id} | Get app environment CI/CD settings
[**GetAppEnvironmentMigration**](AppEnvironmentsAPI.md#GetAppEnvironmentMigration) | **Get** /app-environment-migrations/{id} | Get app environment migration
[**GetAppEnvironmentSecretStore**](AppEnvironmentsAPI.md#GetAppEnvironmentSecretStore) | **Get** /app-environments/secret-store/{id} | Get app environment secret store
[**GetAppEnvironmentStackUpgradeChangelog**](AppEnvironmentsAPI.md#GetAppEnvironmentStackUpgradeChangelog) | **Get** /app-environment-stack-upgrade-changelogs/{id} | Preview app environment stack upgrade
[**GetWorkspaceConnection**](AppEnvironmentsAPI.md#GetWorkspaceConnection) | **Get** /workspaces/{id}/connection | Get workspace SSH connection
[**GetWorkspaceGitDiff**](AppEnvironmentsAPI.md#GetWorkspaceGitDiff) | **Get** /workspaces/{id}/git-diff | Get workspace file diff
[**GetWorkspaceGitStatus**](AppEnvironmentsAPI.md#GetWorkspaceGitStatus) | **Get** /workspaces/{id}/git-status | Get workspace Git status
[**ListAppAccessCleanups**](AppEnvironmentsAPI.md#ListAppAccessCleanups) | **Get** /app-access-cleanups | List Private App Access cleanups
[**ListAppAnnotations**](AppEnvironmentsAPI.md#ListAppAnnotations) | **Get** /app-annotations | List app annotations
[**ListAppEnvironmentEvents**](AppEnvironmentsAPI.md#ListAppEnvironmentEvents) | **Get** /app-environments/events/{id} | List app environment events
[**ListAppEnvironmentMigrations**](AppEnvironmentsAPI.md#ListAppEnvironmentMigrations) | **Get** /app-environment-migrations | List app environment migrations
[**ListAppEnvironmentVulnerabilityScans**](AppEnvironmentsAPI.md#ListAppEnvironmentVulnerabilityScans) | **Get** /app-environment-vulnerability-scans/{id} | List app environment vulnerability scans
[**ListAppEnvironments**](AppEnvironmentsAPI.md#ListAppEnvironments) | **Get** /app-environments | List app environments
[**MigrateAppEnvironment**](AppEnvironmentsAPI.md#MigrateAppEnvironment) | **Post** /app-environments/{id}/actions/migrate | Migrate app environment to another cluster
[**PauseWorkspace**](AppEnvironmentsAPI.md#PauseWorkspace) | **Post** /workspaces/{id}/actions/pause | Pause workspace
[**PreflightAppAccess**](AppEnvironmentsAPI.md#PreflightAppAccess) | **Post** /app-accesses/actions/preflight | Preflight Private App Access
[**PrepareWorkspace**](AppEnvironmentsAPI.md#PrepareWorkspace) | **Post** /workspaces/{id}/actions/prepare | Prepare workspace
[**PullWorkspace**](AppEnvironmentsAPI.md#PullWorkspace) | **Post** /workspaces/{id}/actions/pull | Pull workspace
[**ReconcileAppEnvironmentStack**](AppEnvironmentsAPI.md#ReconcileAppEnvironmentStack) | **Post** /app-environments/{id}/actions/reconcile-stack | Reconcile app environment stack
[**RestartWorkspace**](AppEnvironmentsAPI.md#RestartWorkspace) | **Post** /workspaces/{id}/actions/restart | Restart workspace
[**ResumeWorkspace**](AppEnvironmentsAPI.md#ResumeWorkspace) | **Post** /workspaces/{id}/actions/resume | Resume workspace
[**RetryAppAccessCleanup**](AppEnvironmentsAPI.md#RetryAppAccessCleanup) | **Post** /app-access-cleanups/{id}/actions/retry | Retry Private App Access cleanup
[**RollbackAppEnvironmentMigration**](AppEnvironmentsAPI.md#RollbackAppEnvironmentMigration) | **Post** /app-environment-migrations/{id}/actions/rollback | Roll back app environment migration
[**UpdateAppAccess**](AppEnvironmentsAPI.md#UpdateAppAccess) | **Put** /app-accesses/{id} | Update Private App Access
[**UpdateAppAnnotation**](AppEnvironmentsAPI.md#UpdateAppAnnotation) | **Put** /app-annotations/{id} | Update app annotation
[**UpdateAppEnvironment**](AppEnvironmentsAPI.md#UpdateAppEnvironment) | **Put** /app-environments/{id} | Update app environment
[**UpdateAppEnvironmentCICDSettings**](AppEnvironmentsAPI.md#UpdateAppEnvironmentCICDSettings) | **Put** /app-environments/cicd-settings/{id} | Update app environment CI/CD settings
[**UpdateAppEnvironmentMaintenanceMode**](AppEnvironmentsAPI.md#UpdateAppEnvironmentMaintenanceMode) | **Put** /app-environments/{id}/actions/maintenance-mode | Update app environment maintenance mode
[**UpdateAppEnvironmentSecretStore**](AppEnvironmentsAPI.md#UpdateAppEnvironmentSecretStore) | **Put** /app-environments/secret-store/{id} | Update app environment secret store
[**UpdateAppEnvironmentSettings**](AppEnvironmentsAPI.md#UpdateAppEnvironmentSettings) | **Put** /app-environments/settings/{id} | Update app environment settings
[**UpgradeAppEnvironmentStack**](AppEnvironmentsAPI.md#UpgradeAppEnvironmentStack) | **Post** /app-environments/{id}/actions/upgrade-stack | Upgrade app environment stack
[**WorkspaceEligibility**](AppEnvironmentsAPI.md#WorkspaceEligibility) | **Post** /workspace-eligibility | Check workspace service eligibility



## CleanupAppEnvironmentMigration

> AppEnvironmentMigrationOperationResult CleanupAppEnvironmentMigration(ctx, id).Execute()

Clean up app environment migration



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
	resp, r, err := apiClient.AppEnvironmentsAPI.CleanupAppEnvironmentMigration(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AppEnvironmentsAPI.CleanupAppEnvironmentMigration``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CleanupAppEnvironmentMigration`: AppEnvironmentMigrationOperationResult
	fmt.Fprintf(os.Stdout, "Response from `AppEnvironmentsAPI.CleanupAppEnvironmentMigration`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCleanupAppEnvironmentMigrationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**AppEnvironmentMigrationOperationResult**](AppEnvironmentMigrationOperationResult.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## CreateAppAccess

> AppAccessOperationResult CreateAppAccess(ctx, id).NewAppAccessInput(newAppAccessInput).Execute()

Create Private App Access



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
	newAppAccessInput := *openapiclient.NewNewAppAccessInput(int32(123), "Mode_example", "Scope_example", []openapiclient.AppAccessEndpointInput{*openapiclient.NewAppAccessEndpointInput(int32(123), false)}) // NewAppAccessInput | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AppEnvironmentsAPI.CreateAppAccess(context.Background(), id).NewAppAccessInput(newAppAccessInput).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AppEnvironmentsAPI.CreateAppAccess``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateAppAccess`: AppAccessOperationResult
	fmt.Fprintf(os.Stdout, "Response from `AppEnvironmentsAPI.CreateAppAccess`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateAppAccessRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **newAppAccessInput** | [**NewAppAccessInput**](NewAppAccessInput.md) |  | 

### Return type

[**AppAccessOperationResult**](AppAccessOperationResult.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## CreateAppAnnotation

> AppAnnotation CreateAppAnnotation(ctx).NewAppAnnotationInput(newAppAnnotationInput).Execute()

Create app annotation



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
	newAppAnnotationInput := *openapiclient.NewNewAppAnnotationInput(int32(123), "Name_example", "Value_example", "Type_example") // NewAppAnnotationInput | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AppEnvironmentsAPI.CreateAppAnnotation(context.Background()).NewAppAnnotationInput(newAppAnnotationInput).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AppEnvironmentsAPI.CreateAppAnnotation``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateAppAnnotation`: AppAnnotation
	fmt.Fprintf(os.Stdout, "Response from `AppEnvironmentsAPI.CreateAppAnnotation`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateAppAnnotationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **newAppAnnotationInput** | [**NewAppAnnotationInput**](NewAppAnnotationInput.md) |  | 

### Return type

[**AppAnnotation**](AppAnnotation.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## CreateAppEnvironment

> AppEnvironment CreateAppEnvironment(ctx).NewAppEnvironmentInput(newAppEnvironmentInput).Execute()

Create app environment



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
	newAppEnvironmentInput := *openapiclient.NewNewAppEnvironmentInput(int32(123), "EnvironmentName_example", "EnvironmentType_example", int32(123)) // NewAppEnvironmentInput | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AppEnvironmentsAPI.CreateAppEnvironment(context.Background()).NewAppEnvironmentInput(newAppEnvironmentInput).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AppEnvironmentsAPI.CreateAppEnvironment``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateAppEnvironment`: AppEnvironment
	fmt.Fprintf(os.Stdout, "Response from `AppEnvironmentsAPI.CreateAppEnvironment`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateAppEnvironmentRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **newAppEnvironmentInput** | [**NewAppEnvironmentInput**](NewAppEnvironmentInput.md) |  | 

### Return type

[**AppEnvironment**](AppEnvironment.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DeleteAppAccess

> OperationResult DeleteAppAccess(ctx, id).Execute()

Delete Private App Access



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
	resp, r, err := apiClient.AppEnvironmentsAPI.DeleteAppAccess(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AppEnvironmentsAPI.DeleteAppAccess``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `DeleteAppAccess`: OperationResult
	fmt.Fprintf(os.Stdout, "Response from `AppEnvironmentsAPI.DeleteAppAccess`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteAppAccessRequest struct via the builder pattern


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


## DeleteAppAnnotation

> OperationResult DeleteAppAnnotation(ctx, id).Execute()

Delete app annotation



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
	resp, r, err := apiClient.AppEnvironmentsAPI.DeleteAppAnnotation(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AppEnvironmentsAPI.DeleteAppAnnotation``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `DeleteAppAnnotation`: OperationResult
	fmt.Fprintf(os.Stdout, "Response from `AppEnvironmentsAPI.DeleteAppAnnotation`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteAppAnnotationRequest struct via the builder pattern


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


## DeleteAppEnvironment

> OperationResult DeleteAppEnvironment(ctx, id).Force(force).Execute()

Delete app environment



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
	force := true // bool |  (optional) (default to false)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AppEnvironmentsAPI.DeleteAppEnvironment(context.Background(), id).Force(force).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AppEnvironmentsAPI.DeleteAppEnvironment``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `DeleteAppEnvironment`: OperationResult
	fmt.Fprintf(os.Stdout, "Response from `AppEnvironmentsAPI.DeleteAppEnvironment`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteAppEnvironmentRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **force** | **bool** |  | [default to false]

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


## GetAppAccess

> AppAccess GetAppAccess(ctx, id).Execute()

Get Private App Access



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
	resp, r, err := apiClient.AppEnvironmentsAPI.GetAppAccess(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AppEnvironmentsAPI.GetAppAccess``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetAppAccess`: AppAccess
	fmt.Fprintf(os.Stdout, "Response from `AppEnvironmentsAPI.GetAppAccess`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetAppAccessRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**AppAccess**](AppAccess.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetAppAnnotation

> AppAnnotation GetAppAnnotation(ctx, id).Execute()

Get app annotation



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
	resp, r, err := apiClient.AppEnvironmentsAPI.GetAppAnnotation(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AppEnvironmentsAPI.GetAppAnnotation``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetAppAnnotation`: AppAnnotation
	fmt.Fprintf(os.Stdout, "Response from `AppEnvironmentsAPI.GetAppAnnotation`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetAppAnnotationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**AppAnnotation**](AppAnnotation.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetAppEnvironment

> AppEnvironment GetAppEnvironment(ctx, id).Execute()

Get app environment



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
	resp, r, err := apiClient.AppEnvironmentsAPI.GetAppEnvironment(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AppEnvironmentsAPI.GetAppEnvironment``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetAppEnvironment`: AppEnvironment
	fmt.Fprintf(os.Stdout, "Response from `AppEnvironmentsAPI.GetAppEnvironment`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetAppEnvironmentRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**AppEnvironment**](AppEnvironment.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetAppEnvironmentAccess

> AppAccess GetAppEnvironmentAccess(ctx, id).Execute()

Get app environment Private App Access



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
	resp, r, err := apiClient.AppEnvironmentsAPI.GetAppEnvironmentAccess(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AppEnvironmentsAPI.GetAppEnvironmentAccess``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetAppEnvironmentAccess`: AppAccess
	fmt.Fprintf(os.Stdout, "Response from `AppEnvironmentsAPI.GetAppEnvironmentAccess`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetAppEnvironmentAccessRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**AppAccess**](AppAccess.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetAppEnvironmentByName

> AppEnvironment GetAppEnvironmentByName(ctx, appName, environmentName).OrgId(orgId).Execute()

Get app environment by name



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
	appName := "appName_example" // string | 
	environmentName := "environmentName_example" // string | 
	orgId := int32(56) // int32 | Optional for API-key requests; defaults to the API key's organization. If provided, it must match the key's organization. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AppEnvironmentsAPI.GetAppEnvironmentByName(context.Background(), appName, environmentName).OrgId(orgId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AppEnvironmentsAPI.GetAppEnvironmentByName``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetAppEnvironmentByName`: AppEnvironment
	fmt.Fprintf(os.Stdout, "Response from `AppEnvironmentsAPI.GetAppEnvironmentByName`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**appName** | **string** |  | 
**environmentName** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetAppEnvironmentByNameRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **orgId** | **int32** | Optional for API-key requests; defaults to the API key&#39;s organization. If provided, it must match the key&#39;s organization. | 

### Return type

[**AppEnvironment**](AppEnvironment.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetAppEnvironmentCICDSettings

> AppEnvironmentCICDSettings GetAppEnvironmentCICDSettings(ctx, id).Execute()

Get app environment CI/CD settings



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
	resp, r, err := apiClient.AppEnvironmentsAPI.GetAppEnvironmentCICDSettings(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AppEnvironmentsAPI.GetAppEnvironmentCICDSettings``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetAppEnvironmentCICDSettings`: AppEnvironmentCICDSettings
	fmt.Fprintf(os.Stdout, "Response from `AppEnvironmentsAPI.GetAppEnvironmentCICDSettings`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetAppEnvironmentCICDSettingsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**AppEnvironmentCICDSettings**](AppEnvironmentCICDSettings.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetAppEnvironmentMigration

> AppEnvironmentMigration GetAppEnvironmentMigration(ctx, id).Execute()

Get app environment migration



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
	resp, r, err := apiClient.AppEnvironmentsAPI.GetAppEnvironmentMigration(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AppEnvironmentsAPI.GetAppEnvironmentMigration``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetAppEnvironmentMigration`: AppEnvironmentMigration
	fmt.Fprintf(os.Stdout, "Response from `AppEnvironmentsAPI.GetAppEnvironmentMigration`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetAppEnvironmentMigrationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**AppEnvironmentMigration**](AppEnvironmentMigration.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetAppEnvironmentSecretStore

> AppEnvironmentSecretStore GetAppEnvironmentSecretStore(ctx, id).Execute()

Get app environment secret store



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
	resp, r, err := apiClient.AppEnvironmentsAPI.GetAppEnvironmentSecretStore(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AppEnvironmentsAPI.GetAppEnvironmentSecretStore``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetAppEnvironmentSecretStore`: AppEnvironmentSecretStore
	fmt.Fprintf(os.Stdout, "Response from `AppEnvironmentsAPI.GetAppEnvironmentSecretStore`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetAppEnvironmentSecretStoreRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**AppEnvironmentSecretStore**](AppEnvironmentSecretStore.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetAppEnvironmentStackUpgradeChangelog

> AppEnvironmentStackUpgradeChangelog GetAppEnvironmentStackUpgradeChangelog(ctx, id).Execute()

Preview app environment stack upgrade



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
	resp, r, err := apiClient.AppEnvironmentsAPI.GetAppEnvironmentStackUpgradeChangelog(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AppEnvironmentsAPI.GetAppEnvironmentStackUpgradeChangelog``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetAppEnvironmentStackUpgradeChangelog`: AppEnvironmentStackUpgradeChangelog
	fmt.Fprintf(os.Stdout, "Response from `AppEnvironmentsAPI.GetAppEnvironmentStackUpgradeChangelog`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetAppEnvironmentStackUpgradeChangelogRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**AppEnvironmentStackUpgradeChangelog**](AppEnvironmentStackUpgradeChangelog.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetWorkspaceConnection

> WorkspaceConnection GetWorkspaceConnection(ctx, id).Execute()

Get workspace SSH connection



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
	resp, r, err := apiClient.AppEnvironmentsAPI.GetWorkspaceConnection(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AppEnvironmentsAPI.GetWorkspaceConnection``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetWorkspaceConnection`: WorkspaceConnection
	fmt.Fprintf(os.Stdout, "Response from `AppEnvironmentsAPI.GetWorkspaceConnection`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetWorkspaceConnectionRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**WorkspaceConnection**](WorkspaceConnection.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetWorkspaceGitDiff

> WorkspaceGitDiff GetWorkspaceGitDiff(ctx, id).Path(path).OriginalPath(originalPath).Execute()

Get workspace file diff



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
	path := "path_example" // string | File path relative to the checkout, as listed by the workspace Git status.
	originalPath := "originalPath_example" // string | Previous path of a renamed or copied file. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AppEnvironmentsAPI.GetWorkspaceGitDiff(context.Background(), id).Path(path).OriginalPath(originalPath).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AppEnvironmentsAPI.GetWorkspaceGitDiff``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetWorkspaceGitDiff`: WorkspaceGitDiff
	fmt.Fprintf(os.Stdout, "Response from `AppEnvironmentsAPI.GetWorkspaceGitDiff`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetWorkspaceGitDiffRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **path** | **string** | File path relative to the checkout, as listed by the workspace Git status. | 
 **originalPath** | **string** | Previous path of a renamed or copied file. | 

### Return type

[**WorkspaceGitDiff**](WorkspaceGitDiff.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetWorkspaceGitStatus

> WorkspaceGitStatus GetWorkspaceGitStatus(ctx, id).Execute()

Get workspace Git status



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
	resp, r, err := apiClient.AppEnvironmentsAPI.GetWorkspaceGitStatus(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AppEnvironmentsAPI.GetWorkspaceGitStatus``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetWorkspaceGitStatus`: WorkspaceGitStatus
	fmt.Fprintf(os.Stdout, "Response from `AppEnvironmentsAPI.GetWorkspaceGitStatus`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetWorkspaceGitStatusRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**WorkspaceGitStatus**](WorkspaceGitStatus.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListAppAccessCleanups

> []AppAccessCleanup ListAppAccessCleanups(ctx).AppInstanceId(appInstanceId).IntegrationId(integrationId).Execute()

List Private App Access cleanups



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
	appInstanceId := int32(56) // int32 |  (optional)
	integrationId := int32(56) // int32 |  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AppEnvironmentsAPI.ListAppAccessCleanups(context.Background()).AppInstanceId(appInstanceId).IntegrationId(integrationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AppEnvironmentsAPI.ListAppAccessCleanups``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListAppAccessCleanups`: []AppAccessCleanup
	fmt.Fprintf(os.Stdout, "Response from `AppEnvironmentsAPI.ListAppAccessCleanups`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListAppAccessCleanupsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **appInstanceId** | **int32** |  | 
 **integrationId** | **int32** |  | 

### Return type

[**[]AppAccessCleanup**](AppAccessCleanup.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListAppAnnotations

> []AppAnnotation ListAppAnnotations(ctx).AppEnvironmentId(appEnvironmentId).Types(types).Execute()

List app annotations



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
	appEnvironmentId := int32(56) // int32 | 
	types := "types_example" // string | Comma-separated annotation types, such as ingress. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AppEnvironmentsAPI.ListAppAnnotations(context.Background()).AppEnvironmentId(appEnvironmentId).Types(types).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AppEnvironmentsAPI.ListAppAnnotations``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListAppAnnotations`: []AppAnnotation
	fmt.Fprintf(os.Stdout, "Response from `AppEnvironmentsAPI.ListAppAnnotations`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListAppAnnotationsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **appEnvironmentId** | **int32** |  | 
 **types** | **string** | Comma-separated annotation types, such as ingress. | 

### Return type

[**[]AppAnnotation**](AppAnnotation.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListAppEnvironmentEvents

> []KubernetesEvent ListAppEnvironmentEvents(ctx, id).AppServiceId(appServiceId).WarningsOnly(warningsOnly).Limit(limit).Execute()

List app environment events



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
	appServiceId := int32(56) // int32 | Only events about this app service's workloads, pods and volume claims. (optional)
	warningsOnly := true // bool | Only warnings (default true). Set to false to include normal events. (optional) (default to true)
	limit := int32(56) // int32 | At most this many events, 50 by default and 200 at most. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AppEnvironmentsAPI.ListAppEnvironmentEvents(context.Background(), id).AppServiceId(appServiceId).WarningsOnly(warningsOnly).Limit(limit).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AppEnvironmentsAPI.ListAppEnvironmentEvents``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListAppEnvironmentEvents`: []KubernetesEvent
	fmt.Fprintf(os.Stdout, "Response from `AppEnvironmentsAPI.ListAppEnvironmentEvents`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListAppEnvironmentEventsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **appServiceId** | **int32** | Only events about this app service&#39;s workloads, pods and volume claims. | 
 **warningsOnly** | **bool** | Only warnings (default true). Set to false to include normal events. | [default to true]
 **limit** | **int32** | At most this many events, 50 by default and 200 at most. | 

### Return type

[**[]KubernetesEvent**](KubernetesEvent.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListAppEnvironmentMigrations

> []AppEnvironmentMigration ListAppEnvironmentMigrations(ctx).AppEnvironmentId(appEnvironmentId).Execute()

List app environment migrations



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
	appEnvironmentId := int32(56) // int32 | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AppEnvironmentsAPI.ListAppEnvironmentMigrations(context.Background()).AppEnvironmentId(appEnvironmentId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AppEnvironmentsAPI.ListAppEnvironmentMigrations``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListAppEnvironmentMigrations`: []AppEnvironmentMigration
	fmt.Fprintf(os.Stdout, "Response from `AppEnvironmentsAPI.ListAppEnvironmentMigrations`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListAppEnvironmentMigrationsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **appEnvironmentId** | **int32** |  | 

### Return type

[**[]AppEnvironmentMigration**](AppEnvironmentMigration.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListAppEnvironmentVulnerabilityScans

> []AppServiceBuild ListAppEnvironmentVulnerabilityScans(ctx, id).Execute()

List app environment vulnerability scans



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
	resp, r, err := apiClient.AppEnvironmentsAPI.ListAppEnvironmentVulnerabilityScans(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AppEnvironmentsAPI.ListAppEnvironmentVulnerabilityScans``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListAppEnvironmentVulnerabilityScans`: []AppServiceBuild
	fmt.Fprintf(os.Stdout, "Response from `AppEnvironmentsAPI.ListAppEnvironmentVulnerabilityScans`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListAppEnvironmentVulnerabilityScansRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**[]AppServiceBuild**](AppServiceBuild.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListAppEnvironments

> []AppEnvironment ListAppEnvironments(ctx).OrgId(orgId).ProjectIds(projectIds).AppId(appId).ClusterId(clusterId).ClusterApp(clusterApp).Execute()

List app environments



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
	appId := int32(56) // int32 |  (optional)
	clusterId := int32(56) // int32 |  (optional)
	clusterApp := true // bool |  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AppEnvironmentsAPI.ListAppEnvironments(context.Background()).OrgId(orgId).ProjectIds(projectIds).AppId(appId).ClusterId(clusterId).ClusterApp(clusterApp).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AppEnvironmentsAPI.ListAppEnvironments``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListAppEnvironments`: []AppEnvironment
	fmt.Fprintf(os.Stdout, "Response from `AppEnvironmentsAPI.ListAppEnvironments`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListAppEnvironmentsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **orgId** | **int32** | Optional for API-key requests; defaults to the API key&#39;s organization. If provided, it must match the key&#39;s organization. | 
 **projectIds** | **string** | Comma-separated project ids | 
 **appId** | **int32** |  | 
 **clusterId** | **int32** |  | 
 **clusterApp** | **bool** |  | 

### Return type

[**[]AppEnvironment**](AppEnvironment.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## MigrateAppEnvironment

> AppEnvironmentMigrationOperationResult MigrateAppEnvironment(ctx, id).AppEnvironmentMigrationInput(appEnvironmentMigrationInput).Execute()

Migrate app environment to another cluster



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
	appEnvironmentMigrationInput := *openapiclient.NewAppEnvironmentMigrationInput(int32(123)) // AppEnvironmentMigrationInput | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AppEnvironmentsAPI.MigrateAppEnvironment(context.Background(), id).AppEnvironmentMigrationInput(appEnvironmentMigrationInput).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AppEnvironmentsAPI.MigrateAppEnvironment``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `MigrateAppEnvironment`: AppEnvironmentMigrationOperationResult
	fmt.Fprintf(os.Stdout, "Response from `AppEnvironmentsAPI.MigrateAppEnvironment`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiMigrateAppEnvironmentRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **appEnvironmentMigrationInput** | [**AppEnvironmentMigrationInput**](AppEnvironmentMigrationInput.md) |  | 

### Return type

[**AppEnvironmentMigrationOperationResult**](AppEnvironmentMigrationOperationResult.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## PauseWorkspace

> Task PauseWorkspace(ctx, id).Execute()

Pause workspace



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
	resp, r, err := apiClient.AppEnvironmentsAPI.PauseWorkspace(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AppEnvironmentsAPI.PauseWorkspace``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `PauseWorkspace`: Task
	fmt.Fprintf(os.Stdout, "Response from `AppEnvironmentsAPI.PauseWorkspace`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiPauseWorkspaceRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**Task**](Task.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## PreflightAppAccess

> ValidationResult PreflightAppAccess(ctx).NewAppEnvironmentAccessInput(newAppEnvironmentAccessInput).Execute()

Preflight Private App Access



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
	newAppEnvironmentAccessInput := *openapiclient.NewNewAppEnvironmentAccessInput(int32(123), "Mode_example", "Scope_example") // NewAppEnvironmentAccessInput | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AppEnvironmentsAPI.PreflightAppAccess(context.Background()).NewAppEnvironmentAccessInput(newAppEnvironmentAccessInput).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AppEnvironmentsAPI.PreflightAppAccess``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `PreflightAppAccess`: ValidationResult
	fmt.Fprintf(os.Stdout, "Response from `AppEnvironmentsAPI.PreflightAppAccess`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiPreflightAppAccessRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **newAppEnvironmentAccessInput** | [**NewAppEnvironmentAccessInput**](NewAppEnvironmentAccessInput.md) |  | 

### Return type

[**ValidationResult**](ValidationResult.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## PrepareWorkspace

> Task PrepareWorkspace(ctx, id).Execute()

Prepare workspace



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
	resp, r, err := apiClient.AppEnvironmentsAPI.PrepareWorkspace(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AppEnvironmentsAPI.PrepareWorkspace``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `PrepareWorkspace`: Task
	fmt.Fprintf(os.Stdout, "Response from `AppEnvironmentsAPI.PrepareWorkspace`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiPrepareWorkspaceRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**Task**](Task.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## PullWorkspace

> Task PullWorkspace(ctx, id).WorkspacePullInput(workspacePullInput).Execute()

Pull workspace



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
	workspacePullInput := *openapiclient.NewWorkspacePullInput() // WorkspacePullInput |  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AppEnvironmentsAPI.PullWorkspace(context.Background(), id).WorkspacePullInput(workspacePullInput).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AppEnvironmentsAPI.PullWorkspace``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `PullWorkspace`: Task
	fmt.Fprintf(os.Stdout, "Response from `AppEnvironmentsAPI.PullWorkspace`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiPullWorkspaceRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **workspacePullInput** | [**WorkspacePullInput**](WorkspacePullInput.md) |  | 

### Return type

[**Task**](Task.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ReconcileAppEnvironmentStack

> OperationResult ReconcileAppEnvironmentStack(ctx, id).AppEnvironmentStackReconciliationInput(appEnvironmentStackReconciliationInput).Execute()

Reconcile app environment stack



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
	appEnvironmentStackReconciliationInput := *openapiclient.NewAppEnvironmentStackReconciliationInput(false, false, false, false, false, false, false, false, false, false, false, false) // AppEnvironmentStackReconciliationInput | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AppEnvironmentsAPI.ReconcileAppEnvironmentStack(context.Background(), id).AppEnvironmentStackReconciliationInput(appEnvironmentStackReconciliationInput).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AppEnvironmentsAPI.ReconcileAppEnvironmentStack``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ReconcileAppEnvironmentStack`: OperationResult
	fmt.Fprintf(os.Stdout, "Response from `AppEnvironmentsAPI.ReconcileAppEnvironmentStack`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiReconcileAppEnvironmentStackRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **appEnvironmentStackReconciliationInput** | [**AppEnvironmentStackReconciliationInput**](AppEnvironmentStackReconciliationInput.md) |  | 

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


## RestartWorkspace

> Task RestartWorkspace(ctx, id).Execute()

Restart workspace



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
	resp, r, err := apiClient.AppEnvironmentsAPI.RestartWorkspace(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AppEnvironmentsAPI.RestartWorkspace``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `RestartWorkspace`: Task
	fmt.Fprintf(os.Stdout, "Response from `AppEnvironmentsAPI.RestartWorkspace`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiRestartWorkspaceRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**Task**](Task.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ResumeWorkspace

> Task ResumeWorkspace(ctx, id).Execute()

Resume workspace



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
	resp, r, err := apiClient.AppEnvironmentsAPI.ResumeWorkspace(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AppEnvironmentsAPI.ResumeWorkspace``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ResumeWorkspace`: Task
	fmt.Fprintf(os.Stdout, "Response from `AppEnvironmentsAPI.ResumeWorkspace`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiResumeWorkspaceRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**Task**](Task.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## RetryAppAccessCleanup

> OperationResult RetryAppAccessCleanup(ctx, id).Execute()

Retry Private App Access cleanup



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
	resp, r, err := apiClient.AppEnvironmentsAPI.RetryAppAccessCleanup(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AppEnvironmentsAPI.RetryAppAccessCleanup``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `RetryAppAccessCleanup`: OperationResult
	fmt.Fprintf(os.Stdout, "Response from `AppEnvironmentsAPI.RetryAppAccessCleanup`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiRetryAppAccessCleanupRequest struct via the builder pattern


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


## RollbackAppEnvironmentMigration

> AppEnvironmentMigrationOperationResult RollbackAppEnvironmentMigration(ctx, id).Execute()

Roll back app environment migration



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
	resp, r, err := apiClient.AppEnvironmentsAPI.RollbackAppEnvironmentMigration(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AppEnvironmentsAPI.RollbackAppEnvironmentMigration``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `RollbackAppEnvironmentMigration`: AppEnvironmentMigrationOperationResult
	fmt.Fprintf(os.Stdout, "Response from `AppEnvironmentsAPI.RollbackAppEnvironmentMigration`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiRollbackAppEnvironmentMigrationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**AppEnvironmentMigrationOperationResult**](AppEnvironmentMigrationOperationResult.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateAppAccess

> AppAccessOperationResult UpdateAppAccess(ctx, id).UpdateAppAccessInput(updateAppAccessInput).Execute()

Update Private App Access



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
	updateAppAccessInput := *openapiclient.NewUpdateAppAccessInput("Scope_example", []openapiclient.AppAccessEndpointInput{*openapiclient.NewAppAccessEndpointInput(int32(123), false)}) // UpdateAppAccessInput | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AppEnvironmentsAPI.UpdateAppAccess(context.Background(), id).UpdateAppAccessInput(updateAppAccessInput).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AppEnvironmentsAPI.UpdateAppAccess``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateAppAccess`: AppAccessOperationResult
	fmt.Fprintf(os.Stdout, "Response from `AppEnvironmentsAPI.UpdateAppAccess`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateAppAccessRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updateAppAccessInput** | [**UpdateAppAccessInput**](UpdateAppAccessInput.md) |  | 

### Return type

[**AppAccessOperationResult**](AppAccessOperationResult.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateAppAnnotation

> AppAnnotation UpdateAppAnnotation(ctx, id).UpdateAppAnnotationInput(updateAppAnnotationInput).Execute()

Update app annotation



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
	updateAppAnnotationInput := *openapiclient.NewUpdateAppAnnotationInput("Name_example", "Value_example") // UpdateAppAnnotationInput | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AppEnvironmentsAPI.UpdateAppAnnotation(context.Background(), id).UpdateAppAnnotationInput(updateAppAnnotationInput).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AppEnvironmentsAPI.UpdateAppAnnotation``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateAppAnnotation`: AppAnnotation
	fmt.Fprintf(os.Stdout, "Response from `AppEnvironmentsAPI.UpdateAppAnnotation`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateAppAnnotationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updateAppAnnotationInput** | [**UpdateAppAnnotationInput**](UpdateAppAnnotationInput.md) |  | 

### Return type

[**AppAnnotation**](AppAnnotation.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateAppEnvironment

> AppEnvironment UpdateAppEnvironment(ctx, id).UpdateTitleRequest(updateTitleRequest).Execute()

Update app environment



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
	updateTitleRequest := *openapiclient.NewUpdateTitleRequest("Title_example") // UpdateTitleRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AppEnvironmentsAPI.UpdateAppEnvironment(context.Background(), id).UpdateTitleRequest(updateTitleRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AppEnvironmentsAPI.UpdateAppEnvironment``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateAppEnvironment`: AppEnvironment
	fmt.Fprintf(os.Stdout, "Response from `AppEnvironmentsAPI.UpdateAppEnvironment`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateAppEnvironmentRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updateTitleRequest** | [**UpdateTitleRequest**](UpdateTitleRequest.md) |  | 

### Return type

[**AppEnvironment**](AppEnvironment.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateAppEnvironmentCICDSettings

> AppEnvironmentCICDSettings UpdateAppEnvironmentCICDSettings(ctx, id).AppEnvironmentCICDSettingsInput(appEnvironmentCICDSettingsInput).Execute()

Update app environment CI/CD settings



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
	appEnvironmentCICDSettingsInput := *openapiclient.NewAppEnvironmentCICDSettingsInput(int32(123), int32(123)) // AppEnvironmentCICDSettingsInput | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AppEnvironmentsAPI.UpdateAppEnvironmentCICDSettings(context.Background(), id).AppEnvironmentCICDSettingsInput(appEnvironmentCICDSettingsInput).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AppEnvironmentsAPI.UpdateAppEnvironmentCICDSettings``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateAppEnvironmentCICDSettings`: AppEnvironmentCICDSettings
	fmt.Fprintf(os.Stdout, "Response from `AppEnvironmentsAPI.UpdateAppEnvironmentCICDSettings`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateAppEnvironmentCICDSettingsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **appEnvironmentCICDSettingsInput** | [**AppEnvironmentCICDSettingsInput**](AppEnvironmentCICDSettingsInput.md) |  | 

### Return type

[**AppEnvironmentCICDSettings**](AppEnvironmentCICDSettings.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateAppEnvironmentMaintenanceMode

> OperationResult UpdateAppEnvironmentMaintenanceMode(ctx, id).AppEnvironmentMaintenanceModeInput(appEnvironmentMaintenanceModeInput).Execute()

Update app environment maintenance mode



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
	appEnvironmentMaintenanceModeInput := *openapiclient.NewAppEnvironmentMaintenanceModeInput(false) // AppEnvironmentMaintenanceModeInput | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AppEnvironmentsAPI.UpdateAppEnvironmentMaintenanceMode(context.Background(), id).AppEnvironmentMaintenanceModeInput(appEnvironmentMaintenanceModeInput).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AppEnvironmentsAPI.UpdateAppEnvironmentMaintenanceMode``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateAppEnvironmentMaintenanceMode`: OperationResult
	fmt.Fprintf(os.Stdout, "Response from `AppEnvironmentsAPI.UpdateAppEnvironmentMaintenanceMode`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateAppEnvironmentMaintenanceModeRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **appEnvironmentMaintenanceModeInput** | [**AppEnvironmentMaintenanceModeInput**](AppEnvironmentMaintenanceModeInput.md) |  | 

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


## UpdateAppEnvironmentSecretStore

> AppEnvironmentSecretStore UpdateAppEnvironmentSecretStore(ctx, id).AppEnvironmentSecretStoreInput(appEnvironmentSecretStoreInput).Execute()

Update app environment secret store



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
	appEnvironmentSecretStoreInput := *openapiclient.NewAppEnvironmentSecretStoreInput(int32(123)) // AppEnvironmentSecretStoreInput | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AppEnvironmentsAPI.UpdateAppEnvironmentSecretStore(context.Background(), id).AppEnvironmentSecretStoreInput(appEnvironmentSecretStoreInput).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AppEnvironmentsAPI.UpdateAppEnvironmentSecretStore``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateAppEnvironmentSecretStore`: AppEnvironmentSecretStore
	fmt.Fprintf(os.Stdout, "Response from `AppEnvironmentsAPI.UpdateAppEnvironmentSecretStore`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateAppEnvironmentSecretStoreRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **appEnvironmentSecretStoreInput** | [**AppEnvironmentSecretStoreInput**](AppEnvironmentSecretStoreInput.md) |  | 

### Return type

[**AppEnvironmentSecretStore**](AppEnvironmentSecretStore.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateAppEnvironmentSettings

> AppEnvironment UpdateAppEnvironmentSettings(ctx, id).AppEnvironmentSettingsInput(appEnvironmentSettingsInput).Execute()

Update app environment settings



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
	appEnvironmentSettingsInput := *openapiclient.NewAppEnvironmentSettingsInput() // AppEnvironmentSettingsInput | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AppEnvironmentsAPI.UpdateAppEnvironmentSettings(context.Background(), id).AppEnvironmentSettingsInput(appEnvironmentSettingsInput).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AppEnvironmentsAPI.UpdateAppEnvironmentSettings``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateAppEnvironmentSettings`: AppEnvironment
	fmt.Fprintf(os.Stdout, "Response from `AppEnvironmentsAPI.UpdateAppEnvironmentSettings`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateAppEnvironmentSettingsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **appEnvironmentSettingsInput** | [**AppEnvironmentSettingsInput**](AppEnvironmentSettingsInput.md) |  | 

### Return type

[**AppEnvironment**](AppEnvironment.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpgradeAppEnvironmentStack

> OperationResult UpgradeAppEnvironmentStack(ctx, id).AppEnvironmentStackUpgradeInput(appEnvironmentStackUpgradeInput).Execute()

Upgrade app environment stack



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
	appEnvironmentStackUpgradeInput := *openapiclient.NewAppEnvironmentStackUpgradeInput(false, false, false, false, false, false, false, false, false, false, false, false) // AppEnvironmentStackUpgradeInput | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AppEnvironmentsAPI.UpgradeAppEnvironmentStack(context.Background(), id).AppEnvironmentStackUpgradeInput(appEnvironmentStackUpgradeInput).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AppEnvironmentsAPI.UpgradeAppEnvironmentStack``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpgradeAppEnvironmentStack`: OperationResult
	fmt.Fprintf(os.Stdout, "Response from `AppEnvironmentsAPI.UpgradeAppEnvironmentStack`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpgradeAppEnvironmentStackRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **appEnvironmentStackUpgradeInput** | [**AppEnvironmentStackUpgradeInput**](AppEnvironmentStackUpgradeInput.md) |  | 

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


## WorkspaceEligibility

> WorkspaceEligibility200Response WorkspaceEligibility(ctx).WorkspaceEligibilityRequest(workspaceEligibilityRequest).Execute()

Check workspace service eligibility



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
	workspaceEligibilityRequest := *openapiclient.NewWorkspaceEligibilityRequest(int32(123), []int32{int32(123)}) // WorkspaceEligibilityRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AppEnvironmentsAPI.WorkspaceEligibility(context.Background()).WorkspaceEligibilityRequest(workspaceEligibilityRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AppEnvironmentsAPI.WorkspaceEligibility``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `WorkspaceEligibility`: WorkspaceEligibility200Response
	fmt.Fprintf(os.Stdout, "Response from `AppEnvironmentsAPI.WorkspaceEligibility`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiWorkspaceEligibilityRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspaceEligibilityRequest** | [**WorkspaceEligibilityRequest**](WorkspaceEligibilityRequest.md) |  | 

### Return type

[**WorkspaceEligibility200Response**](WorkspaceEligibility200Response.md)

### Authorization

[apiKeyHeader](../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

