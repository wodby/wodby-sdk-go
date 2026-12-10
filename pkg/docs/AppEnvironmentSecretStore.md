# AppEnvironmentSecretStore

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AppEnvironmentId** | **int32** |  | 
**SecretStoreIntegrationId** | **int32** | Secret store integration ID, or zero when the environment has none. | 

## Methods

### NewAppEnvironmentSecretStore

`func NewAppEnvironmentSecretStore(appEnvironmentId int32, secretStoreIntegrationId int32, ) *AppEnvironmentSecretStore`

NewAppEnvironmentSecretStore instantiates a new AppEnvironmentSecretStore object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAppEnvironmentSecretStoreWithDefaults

`func NewAppEnvironmentSecretStoreWithDefaults() *AppEnvironmentSecretStore`

NewAppEnvironmentSecretStoreWithDefaults instantiates a new AppEnvironmentSecretStore object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAppEnvironmentId

`func (o *AppEnvironmentSecretStore) GetAppEnvironmentId() int32`

GetAppEnvironmentId returns the AppEnvironmentId field if non-nil, zero value otherwise.

### GetAppEnvironmentIdOk

`func (o *AppEnvironmentSecretStore) GetAppEnvironmentIdOk() (*int32, bool)`

GetAppEnvironmentIdOk returns a tuple with the AppEnvironmentId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAppEnvironmentId

`func (o *AppEnvironmentSecretStore) SetAppEnvironmentId(v int32)`

SetAppEnvironmentId sets AppEnvironmentId field to given value.


### GetSecretStoreIntegrationId

`func (o *AppEnvironmentSecretStore) GetSecretStoreIntegrationId() int32`

GetSecretStoreIntegrationId returns the SecretStoreIntegrationId field if non-nil, zero value otherwise.

### GetSecretStoreIntegrationIdOk

`func (o *AppEnvironmentSecretStore) GetSecretStoreIntegrationIdOk() (*int32, bool)`

GetSecretStoreIntegrationIdOk returns a tuple with the SecretStoreIntegrationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSecretStoreIntegrationId

`func (o *AppEnvironmentSecretStore) SetSecretStoreIntegrationId(v int32)`

SetSecretStoreIntegrationId sets SecretStoreIntegrationId field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


