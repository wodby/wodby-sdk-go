# SecretStoreRef

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Kind** | **string** |  | 
**Key** | **string** |  | 
**Property** | Pointer to **NullableString** |  | [optional] 

## Methods

### NewSecretStoreRef

`func NewSecretStoreRef(kind string, key string, ) *SecretStoreRef`

NewSecretStoreRef instantiates a new SecretStoreRef object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSecretStoreRefWithDefaults

`func NewSecretStoreRefWithDefaults() *SecretStoreRef`

NewSecretStoreRefWithDefaults instantiates a new SecretStoreRef object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetKind

`func (o *SecretStoreRef) GetKind() string`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *SecretStoreRef) GetKindOk() (*string, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *SecretStoreRef) SetKind(v string)`

SetKind sets Kind field to given value.


### GetKey

`func (o *SecretStoreRef) GetKey() string`

GetKey returns the Key field if non-nil, zero value otherwise.

### GetKeyOk

`func (o *SecretStoreRef) GetKeyOk() (*string, bool)`

GetKeyOk returns a tuple with the Key field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKey

`func (o *SecretStoreRef) SetKey(v string)`

SetKey sets Key field to given value.


### GetProperty

`func (o *SecretStoreRef) GetProperty() string`

GetProperty returns the Property field if non-nil, zero value otherwise.

### GetPropertyOk

`func (o *SecretStoreRef) GetPropertyOk() (*string, bool)`

GetPropertyOk returns a tuple with the Property field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProperty

`func (o *SecretStoreRef) SetProperty(v string)`

SetProperty sets Property field to given value.

### HasProperty

`func (o *SecretStoreRef) HasProperty() bool`

HasProperty returns a boolean if a field has been set.

### SetPropertyNil

`func (o *SecretStoreRef) SetPropertyNil(b bool)`

 SetPropertyNil sets the value for Property to be an explicit nil

### UnsetProperty
`func (o *SecretStoreRef) UnsetProperty()`

UnsetProperty ensures that no value is present for Property, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


