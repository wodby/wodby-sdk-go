# SecretStoreRefInput

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Kind** | Pointer to **NullableString** | Which secret store of the environment&#39;s integration to read, such as secrets-manager or parameter-store. Required when the integration has more than one. | [optional] 
**Key** | **string** | The secret, parameter or 1Password item to read. | 
**Property** | Pointer to **NullableString** | One property of a structured value, such as a JSON field or a 1Password item field. | [optional] 

## Methods

### NewSecretStoreRefInput

`func NewSecretStoreRefInput(key string, ) *SecretStoreRefInput`

NewSecretStoreRefInput instantiates a new SecretStoreRefInput object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSecretStoreRefInputWithDefaults

`func NewSecretStoreRefInputWithDefaults() *SecretStoreRefInput`

NewSecretStoreRefInputWithDefaults instantiates a new SecretStoreRefInput object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetKind

`func (o *SecretStoreRefInput) GetKind() string`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *SecretStoreRefInput) GetKindOk() (*string, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *SecretStoreRefInput) SetKind(v string)`

SetKind sets Kind field to given value.

### HasKind

`func (o *SecretStoreRefInput) HasKind() bool`

HasKind returns a boolean if a field has been set.

### SetKindNil

`func (o *SecretStoreRefInput) SetKindNil(b bool)`

 SetKindNil sets the value for Kind to be an explicit nil

### UnsetKind
`func (o *SecretStoreRefInput) UnsetKind()`

UnsetKind ensures that no value is present for Kind, not even an explicit nil
### GetKey

`func (o *SecretStoreRefInput) GetKey() string`

GetKey returns the Key field if non-nil, zero value otherwise.

### GetKeyOk

`func (o *SecretStoreRefInput) GetKeyOk() (*string, bool)`

GetKeyOk returns a tuple with the Key field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKey

`func (o *SecretStoreRefInput) SetKey(v string)`

SetKey sets Key field to given value.


### GetProperty

`func (o *SecretStoreRefInput) GetProperty() string`

GetProperty returns the Property field if non-nil, zero value otherwise.

### GetPropertyOk

`func (o *SecretStoreRefInput) GetPropertyOk() (*string, bool)`

GetPropertyOk returns a tuple with the Property field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProperty

`func (o *SecretStoreRefInput) SetProperty(v string)`

SetProperty sets Property field to given value.

### HasProperty

`func (o *SecretStoreRefInput) HasProperty() bool`

HasProperty returns a boolean if a field has been set.

### SetPropertyNil

`func (o *SecretStoreRefInput) SetPropertyNil(b bool)`

 SetPropertyNil sets the value for Property to be an explicit nil

### UnsetProperty
`func (o *SecretStoreRefInput) UnsetProperty()`

UnsetProperty ensures that no value is present for Property, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


