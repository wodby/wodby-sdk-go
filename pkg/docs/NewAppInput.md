# NewAppInput

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ExecutionMode** | Pointer to **string** |  | [optional] [default to "standard"]
**Workspace** | Pointer to [**NewWorkspaceInput**](NewWorkspaceInput.md) |  | [optional] 
**OrgId** | Pointer to **int32** | Optional for API-key requests; defaults to the API key&#39;s organization. | [optional] 
**Name** | **string** |  | 
**Title** | Pointer to **string** | Defaults to name when omitted. | [optional] 
**EnvironmentName** | **string** | Required for the canonical app environment contract. | 
**EnvironmentTitle** | Pointer to **string** | Defaults to environmentName when omitted. | [optional] 
**EnvironmentType** | **string** | Required for the canonical app environment contract. | 
**Domain** | Pointer to **string** | Defaults to environmentName.name.orgDomain. | [optional] 
**ProjectId** | Pointer to **NullableInt32** |  | [optional] 
**StackRevId** | **int32** |  | 
**Services** | Pointer to [**[]CreateAppServiceInput**](CreateAppServiceInput.md) | Defaults to the stack revision&#39;s service defaults when omitted. | [optional] 
**ServiceOverrides** | Pointer to [**[]NewAppServiceOverrideInput**](NewAppServiceOverrideInput.md) | Changes to the stack revision&#39;s service defaults. Use it instead of services to set only what differs, such as the repository of a workspace. Not allowed with services. | [optional] 
**ClusterId** | Pointer to **NullableInt32** |  | [optional] 
**CiIntegrationId** | Pointer to **NullableInt32** | Omit or use null to inherit the organization default, use 0 for the built-in CI service, or use an accessible CI integration ID. A project-owned integration must be shared with the app&#39;s project. | [optional] 
**RegistryIntegrationId** | Pointer to **NullableInt32** | Omit or use null to inherit the organization default, use 0 for the built-in registry, or use an accessible registry integration ID. A project-owned integration must be shared with the app&#39;s project. | [optional] 
**SecretStoreIntegrationId** | Pointer to **NullableInt32** | Omit, use null or 0 to keep all secrets in Wodby, or use an accessible secret store integration ID. A project-owned integration must be shared with the app&#39;s project. | [optional] 
**DeferInitialDeployment** | Pointer to **bool** | Defers the automatic initial build and deployment while preserving app environment initialization. Intended for automation that configures the environment before explicitly starting its first build. | [optional] [default to false]
**Settings** | Pointer to [**AppEnvironmentSettingsInput**](AppEnvironmentSettingsInput.md) |  | [optional] 
**Access** | Pointer to [**NewAppEnvironmentAccessInput**](NewAppEnvironmentAccessInput.md) |  | [optional] 
**BasicAuth** | Pointer to **bool** | Protect the whole new environment with basic auth, by default with the username wodby and a generated password revealed in Wodby. Cannot be combined with access (Private App Access). | [optional] 
**BasicAuthUsername** | Pointer to **string** | Username of the environment&#39;s basic auth. Requires basicAuth. Defaults to wodby. | [optional] 
**BasicAuthPassword** | Pointer to **string** | Password of the environment&#39;s basic auth. Requires basicAuth. Omit to let Wodby generate one. | [optional] 

## Methods

### NewNewAppInput

`func NewNewAppInput(name string, environmentName string, environmentType string, stackRevId int32, ) *NewAppInput`

NewNewAppInput instantiates a new NewAppInput object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewNewAppInputWithDefaults

`func NewNewAppInputWithDefaults() *NewAppInput`

NewNewAppInputWithDefaults instantiates a new NewAppInput object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetExecutionMode

`func (o *NewAppInput) GetExecutionMode() string`

GetExecutionMode returns the ExecutionMode field if non-nil, zero value otherwise.

### GetExecutionModeOk

`func (o *NewAppInput) GetExecutionModeOk() (*string, bool)`

GetExecutionModeOk returns a tuple with the ExecutionMode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExecutionMode

`func (o *NewAppInput) SetExecutionMode(v string)`

SetExecutionMode sets ExecutionMode field to given value.

### HasExecutionMode

`func (o *NewAppInput) HasExecutionMode() bool`

HasExecutionMode returns a boolean if a field has been set.

### GetWorkspace

`func (o *NewAppInput) GetWorkspace() NewWorkspaceInput`

GetWorkspace returns the Workspace field if non-nil, zero value otherwise.

### GetWorkspaceOk

`func (o *NewAppInput) GetWorkspaceOk() (*NewWorkspaceInput, bool)`

GetWorkspaceOk returns a tuple with the Workspace field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWorkspace

`func (o *NewAppInput) SetWorkspace(v NewWorkspaceInput)`

SetWorkspace sets Workspace field to given value.

### HasWorkspace

`func (o *NewAppInput) HasWorkspace() bool`

HasWorkspace returns a boolean if a field has been set.

### GetOrgId

`func (o *NewAppInput) GetOrgId() int32`

GetOrgId returns the OrgId field if non-nil, zero value otherwise.

### GetOrgIdOk

`func (o *NewAppInput) GetOrgIdOk() (*int32, bool)`

GetOrgIdOk returns a tuple with the OrgId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrgId

`func (o *NewAppInput) SetOrgId(v int32)`

SetOrgId sets OrgId field to given value.

### HasOrgId

`func (o *NewAppInput) HasOrgId() bool`

HasOrgId returns a boolean if a field has been set.

### GetName

`func (o *NewAppInput) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *NewAppInput) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *NewAppInput) SetName(v string)`

SetName sets Name field to given value.


### GetTitle

`func (o *NewAppInput) GetTitle() string`

GetTitle returns the Title field if non-nil, zero value otherwise.

### GetTitleOk

`func (o *NewAppInput) GetTitleOk() (*string, bool)`

GetTitleOk returns a tuple with the Title field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitle

`func (o *NewAppInput) SetTitle(v string)`

SetTitle sets Title field to given value.

### HasTitle

`func (o *NewAppInput) HasTitle() bool`

HasTitle returns a boolean if a field has been set.

### GetEnvironmentName

`func (o *NewAppInput) GetEnvironmentName() string`

GetEnvironmentName returns the EnvironmentName field if non-nil, zero value otherwise.

### GetEnvironmentNameOk

`func (o *NewAppInput) GetEnvironmentNameOk() (*string, bool)`

GetEnvironmentNameOk returns a tuple with the EnvironmentName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnvironmentName

`func (o *NewAppInput) SetEnvironmentName(v string)`

SetEnvironmentName sets EnvironmentName field to given value.


### GetEnvironmentTitle

`func (o *NewAppInput) GetEnvironmentTitle() string`

GetEnvironmentTitle returns the EnvironmentTitle field if non-nil, zero value otherwise.

### GetEnvironmentTitleOk

`func (o *NewAppInput) GetEnvironmentTitleOk() (*string, bool)`

GetEnvironmentTitleOk returns a tuple with the EnvironmentTitle field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnvironmentTitle

`func (o *NewAppInput) SetEnvironmentTitle(v string)`

SetEnvironmentTitle sets EnvironmentTitle field to given value.

### HasEnvironmentTitle

`func (o *NewAppInput) HasEnvironmentTitle() bool`

HasEnvironmentTitle returns a boolean if a field has been set.

### GetEnvironmentType

`func (o *NewAppInput) GetEnvironmentType() string`

GetEnvironmentType returns the EnvironmentType field if non-nil, zero value otherwise.

### GetEnvironmentTypeOk

`func (o *NewAppInput) GetEnvironmentTypeOk() (*string, bool)`

GetEnvironmentTypeOk returns a tuple with the EnvironmentType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnvironmentType

`func (o *NewAppInput) SetEnvironmentType(v string)`

SetEnvironmentType sets EnvironmentType field to given value.


### GetDomain

`func (o *NewAppInput) GetDomain() string`

GetDomain returns the Domain field if non-nil, zero value otherwise.

### GetDomainOk

`func (o *NewAppInput) GetDomainOk() (*string, bool)`

GetDomainOk returns a tuple with the Domain field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDomain

`func (o *NewAppInput) SetDomain(v string)`

SetDomain sets Domain field to given value.

### HasDomain

`func (o *NewAppInput) HasDomain() bool`

HasDomain returns a boolean if a field has been set.

### GetProjectId

`func (o *NewAppInput) GetProjectId() int32`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *NewAppInput) GetProjectIdOk() (*int32, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *NewAppInput) SetProjectId(v int32)`

SetProjectId sets ProjectId field to given value.

### HasProjectId

`func (o *NewAppInput) HasProjectId() bool`

HasProjectId returns a boolean if a field has been set.

### SetProjectIdNil

`func (o *NewAppInput) SetProjectIdNil(b bool)`

 SetProjectIdNil sets the value for ProjectId to be an explicit nil

### UnsetProjectId
`func (o *NewAppInput) UnsetProjectId()`

UnsetProjectId ensures that no value is present for ProjectId, not even an explicit nil
### GetStackRevId

`func (o *NewAppInput) GetStackRevId() int32`

GetStackRevId returns the StackRevId field if non-nil, zero value otherwise.

### GetStackRevIdOk

`func (o *NewAppInput) GetStackRevIdOk() (*int32, bool)`

GetStackRevIdOk returns a tuple with the StackRevId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStackRevId

`func (o *NewAppInput) SetStackRevId(v int32)`

SetStackRevId sets StackRevId field to given value.


### GetServices

`func (o *NewAppInput) GetServices() []CreateAppServiceInput`

GetServices returns the Services field if non-nil, zero value otherwise.

### GetServicesOk

`func (o *NewAppInput) GetServicesOk() (*[]CreateAppServiceInput, bool)`

GetServicesOk returns a tuple with the Services field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServices

`func (o *NewAppInput) SetServices(v []CreateAppServiceInput)`

SetServices sets Services field to given value.

### HasServices

`func (o *NewAppInput) HasServices() bool`

HasServices returns a boolean if a field has been set.

### GetServiceOverrides

`func (o *NewAppInput) GetServiceOverrides() []NewAppServiceOverrideInput`

GetServiceOverrides returns the ServiceOverrides field if non-nil, zero value otherwise.

### GetServiceOverridesOk

`func (o *NewAppInput) GetServiceOverridesOk() (*[]NewAppServiceOverrideInput, bool)`

GetServiceOverridesOk returns a tuple with the ServiceOverrides field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServiceOverrides

`func (o *NewAppInput) SetServiceOverrides(v []NewAppServiceOverrideInput)`

SetServiceOverrides sets ServiceOverrides field to given value.

### HasServiceOverrides

`func (o *NewAppInput) HasServiceOverrides() bool`

HasServiceOverrides returns a boolean if a field has been set.

### GetClusterId

`func (o *NewAppInput) GetClusterId() int32`

GetClusterId returns the ClusterId field if non-nil, zero value otherwise.

### GetClusterIdOk

`func (o *NewAppInput) GetClusterIdOk() (*int32, bool)`

GetClusterIdOk returns a tuple with the ClusterId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClusterId

`func (o *NewAppInput) SetClusterId(v int32)`

SetClusterId sets ClusterId field to given value.

### HasClusterId

`func (o *NewAppInput) HasClusterId() bool`

HasClusterId returns a boolean if a field has been set.

### SetClusterIdNil

`func (o *NewAppInput) SetClusterIdNil(b bool)`

 SetClusterIdNil sets the value for ClusterId to be an explicit nil

### UnsetClusterId
`func (o *NewAppInput) UnsetClusterId()`

UnsetClusterId ensures that no value is present for ClusterId, not even an explicit nil
### GetCiIntegrationId

`func (o *NewAppInput) GetCiIntegrationId() int32`

GetCiIntegrationId returns the CiIntegrationId field if non-nil, zero value otherwise.

### GetCiIntegrationIdOk

`func (o *NewAppInput) GetCiIntegrationIdOk() (*int32, bool)`

GetCiIntegrationIdOk returns a tuple with the CiIntegrationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCiIntegrationId

`func (o *NewAppInput) SetCiIntegrationId(v int32)`

SetCiIntegrationId sets CiIntegrationId field to given value.

### HasCiIntegrationId

`func (o *NewAppInput) HasCiIntegrationId() bool`

HasCiIntegrationId returns a boolean if a field has been set.

### SetCiIntegrationIdNil

`func (o *NewAppInput) SetCiIntegrationIdNil(b bool)`

 SetCiIntegrationIdNil sets the value for CiIntegrationId to be an explicit nil

### UnsetCiIntegrationId
`func (o *NewAppInput) UnsetCiIntegrationId()`

UnsetCiIntegrationId ensures that no value is present for CiIntegrationId, not even an explicit nil
### GetRegistryIntegrationId

`func (o *NewAppInput) GetRegistryIntegrationId() int32`

GetRegistryIntegrationId returns the RegistryIntegrationId field if non-nil, zero value otherwise.

### GetRegistryIntegrationIdOk

`func (o *NewAppInput) GetRegistryIntegrationIdOk() (*int32, bool)`

GetRegistryIntegrationIdOk returns a tuple with the RegistryIntegrationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegistryIntegrationId

`func (o *NewAppInput) SetRegistryIntegrationId(v int32)`

SetRegistryIntegrationId sets RegistryIntegrationId field to given value.

### HasRegistryIntegrationId

`func (o *NewAppInput) HasRegistryIntegrationId() bool`

HasRegistryIntegrationId returns a boolean if a field has been set.

### SetRegistryIntegrationIdNil

`func (o *NewAppInput) SetRegistryIntegrationIdNil(b bool)`

 SetRegistryIntegrationIdNil sets the value for RegistryIntegrationId to be an explicit nil

### UnsetRegistryIntegrationId
`func (o *NewAppInput) UnsetRegistryIntegrationId()`

UnsetRegistryIntegrationId ensures that no value is present for RegistryIntegrationId, not even an explicit nil
### GetSecretStoreIntegrationId

`func (o *NewAppInput) GetSecretStoreIntegrationId() int32`

GetSecretStoreIntegrationId returns the SecretStoreIntegrationId field if non-nil, zero value otherwise.

### GetSecretStoreIntegrationIdOk

`func (o *NewAppInput) GetSecretStoreIntegrationIdOk() (*int32, bool)`

GetSecretStoreIntegrationIdOk returns a tuple with the SecretStoreIntegrationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSecretStoreIntegrationId

`func (o *NewAppInput) SetSecretStoreIntegrationId(v int32)`

SetSecretStoreIntegrationId sets SecretStoreIntegrationId field to given value.

### HasSecretStoreIntegrationId

`func (o *NewAppInput) HasSecretStoreIntegrationId() bool`

HasSecretStoreIntegrationId returns a boolean if a field has been set.

### SetSecretStoreIntegrationIdNil

`func (o *NewAppInput) SetSecretStoreIntegrationIdNil(b bool)`

 SetSecretStoreIntegrationIdNil sets the value for SecretStoreIntegrationId to be an explicit nil

### UnsetSecretStoreIntegrationId
`func (o *NewAppInput) UnsetSecretStoreIntegrationId()`

UnsetSecretStoreIntegrationId ensures that no value is present for SecretStoreIntegrationId, not even an explicit nil
### GetDeferInitialDeployment

`func (o *NewAppInput) GetDeferInitialDeployment() bool`

GetDeferInitialDeployment returns the DeferInitialDeployment field if non-nil, zero value otherwise.

### GetDeferInitialDeploymentOk

`func (o *NewAppInput) GetDeferInitialDeploymentOk() (*bool, bool)`

GetDeferInitialDeploymentOk returns a tuple with the DeferInitialDeployment field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeferInitialDeployment

`func (o *NewAppInput) SetDeferInitialDeployment(v bool)`

SetDeferInitialDeployment sets DeferInitialDeployment field to given value.

### HasDeferInitialDeployment

`func (o *NewAppInput) HasDeferInitialDeployment() bool`

HasDeferInitialDeployment returns a boolean if a field has been set.

### GetSettings

`func (o *NewAppInput) GetSettings() AppEnvironmentSettingsInput`

GetSettings returns the Settings field if non-nil, zero value otherwise.

### GetSettingsOk

`func (o *NewAppInput) GetSettingsOk() (*AppEnvironmentSettingsInput, bool)`

GetSettingsOk returns a tuple with the Settings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSettings

`func (o *NewAppInput) SetSettings(v AppEnvironmentSettingsInput)`

SetSettings sets Settings field to given value.

### HasSettings

`func (o *NewAppInput) HasSettings() bool`

HasSettings returns a boolean if a field has been set.

### GetAccess

`func (o *NewAppInput) GetAccess() NewAppEnvironmentAccessInput`

GetAccess returns the Access field if non-nil, zero value otherwise.

### GetAccessOk

`func (o *NewAppInput) GetAccessOk() (*NewAppEnvironmentAccessInput, bool)`

GetAccessOk returns a tuple with the Access field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccess

`func (o *NewAppInput) SetAccess(v NewAppEnvironmentAccessInput)`

SetAccess sets Access field to given value.

### HasAccess

`func (o *NewAppInput) HasAccess() bool`

HasAccess returns a boolean if a field has been set.

### GetBasicAuth

`func (o *NewAppInput) GetBasicAuth() bool`

GetBasicAuth returns the BasicAuth field if non-nil, zero value otherwise.

### GetBasicAuthOk

`func (o *NewAppInput) GetBasicAuthOk() (*bool, bool)`

GetBasicAuthOk returns a tuple with the BasicAuth field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBasicAuth

`func (o *NewAppInput) SetBasicAuth(v bool)`

SetBasicAuth sets BasicAuth field to given value.

### HasBasicAuth

`func (o *NewAppInput) HasBasicAuth() bool`

HasBasicAuth returns a boolean if a field has been set.

### GetBasicAuthUsername

`func (o *NewAppInput) GetBasicAuthUsername() string`

GetBasicAuthUsername returns the BasicAuthUsername field if non-nil, zero value otherwise.

### GetBasicAuthUsernameOk

`func (o *NewAppInput) GetBasicAuthUsernameOk() (*string, bool)`

GetBasicAuthUsernameOk returns a tuple with the BasicAuthUsername field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBasicAuthUsername

`func (o *NewAppInput) SetBasicAuthUsername(v string)`

SetBasicAuthUsername sets BasicAuthUsername field to given value.

### HasBasicAuthUsername

`func (o *NewAppInput) HasBasicAuthUsername() bool`

HasBasicAuthUsername returns a boolean if a field has been set.

### GetBasicAuthPassword

`func (o *NewAppInput) GetBasicAuthPassword() string`

GetBasicAuthPassword returns the BasicAuthPassword field if non-nil, zero value otherwise.

### GetBasicAuthPasswordOk

`func (o *NewAppInput) GetBasicAuthPasswordOk() (*string, bool)`

GetBasicAuthPasswordOk returns a tuple with the BasicAuthPassword field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBasicAuthPassword

`func (o *NewAppInput) SetBasicAuthPassword(v string)`

SetBasicAuthPassword sets BasicAuthPassword field to given value.

### HasBasicAuthPassword

`func (o *NewAppInput) HasBasicAuthPassword() bool`

HasBasicAuthPassword returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


