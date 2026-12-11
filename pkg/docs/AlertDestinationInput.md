# AlertDestinationInput

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**OrgId** | **int32** |  | 
**Kind** | **string** |  | 
**Name** | Pointer to **string** | A label for an email address. A member destination uses the member&#39;s name when it is empty. | [optional] 
**UserId** | Pointer to **int32** | The member, for kind MEMBER. | [optional] 
**Email** | Pointer to **string** | The address, for kind EMAIL. It receives a confirmation email. | [optional] 

## Methods

### NewAlertDestinationInput

`func NewAlertDestinationInput(orgId int32, kind string, ) *AlertDestinationInput`

NewAlertDestinationInput instantiates a new AlertDestinationInput object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAlertDestinationInputWithDefaults

`func NewAlertDestinationInputWithDefaults() *AlertDestinationInput`

NewAlertDestinationInputWithDefaults instantiates a new AlertDestinationInput object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetOrgId

`func (o *AlertDestinationInput) GetOrgId() int32`

GetOrgId returns the OrgId field if non-nil, zero value otherwise.

### GetOrgIdOk

`func (o *AlertDestinationInput) GetOrgIdOk() (*int32, bool)`

GetOrgIdOk returns a tuple with the OrgId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrgId

`func (o *AlertDestinationInput) SetOrgId(v int32)`

SetOrgId sets OrgId field to given value.


### GetKind

`func (o *AlertDestinationInput) GetKind() string`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *AlertDestinationInput) GetKindOk() (*string, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *AlertDestinationInput) SetKind(v string)`

SetKind sets Kind field to given value.


### GetName

`func (o *AlertDestinationInput) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *AlertDestinationInput) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *AlertDestinationInput) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *AlertDestinationInput) HasName() bool`

HasName returns a boolean if a field has been set.

### GetUserId

`func (o *AlertDestinationInput) GetUserId() int32`

GetUserId returns the UserId field if non-nil, zero value otherwise.

### GetUserIdOk

`func (o *AlertDestinationInput) GetUserIdOk() (*int32, bool)`

GetUserIdOk returns a tuple with the UserId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUserId

`func (o *AlertDestinationInput) SetUserId(v int32)`

SetUserId sets UserId field to given value.

### HasUserId

`func (o *AlertDestinationInput) HasUserId() bool`

HasUserId returns a boolean if a field has been set.

### GetEmail

`func (o *AlertDestinationInput) GetEmail() string`

GetEmail returns the Email field if non-nil, zero value otherwise.

### GetEmailOk

`func (o *AlertDestinationInput) GetEmailOk() (*string, bool)`

GetEmailOk returns a tuple with the Email field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEmail

`func (o *AlertDestinationInput) SetEmail(v string)`

SetEmail sets Email field to given value.

### HasEmail

`func (o *AlertDestinationInput) HasEmail() bool`

HasEmail returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


