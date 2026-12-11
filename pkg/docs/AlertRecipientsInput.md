# AlertRecipientsInput

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**OrgId** | **int32** |  | 
**Notification** | **string** |  | 
**Scope** | **string** |  | 
**ScopeId** | Pointer to **int32** | The uptime check&#39;s ID for scope UPTIME_CHECK. | [optional] 
**DestinationIds** | **[]int32** | The destinations that receive the notification. An empty list removes the scope&#39;s own list. | 

## Methods

### NewAlertRecipientsInput

`func NewAlertRecipientsInput(orgId int32, notification string, scope string, destinationIds []int32, ) *AlertRecipientsInput`

NewAlertRecipientsInput instantiates a new AlertRecipientsInput object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAlertRecipientsInputWithDefaults

`func NewAlertRecipientsInputWithDefaults() *AlertRecipientsInput`

NewAlertRecipientsInputWithDefaults instantiates a new AlertRecipientsInput object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetOrgId

`func (o *AlertRecipientsInput) GetOrgId() int32`

GetOrgId returns the OrgId field if non-nil, zero value otherwise.

### GetOrgIdOk

`func (o *AlertRecipientsInput) GetOrgIdOk() (*int32, bool)`

GetOrgIdOk returns a tuple with the OrgId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrgId

`func (o *AlertRecipientsInput) SetOrgId(v int32)`

SetOrgId sets OrgId field to given value.


### GetNotification

`func (o *AlertRecipientsInput) GetNotification() string`

GetNotification returns the Notification field if non-nil, zero value otherwise.

### GetNotificationOk

`func (o *AlertRecipientsInput) GetNotificationOk() (*string, bool)`

GetNotificationOk returns a tuple with the Notification field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNotification

`func (o *AlertRecipientsInput) SetNotification(v string)`

SetNotification sets Notification field to given value.


### GetScope

`func (o *AlertRecipientsInput) GetScope() string`

GetScope returns the Scope field if non-nil, zero value otherwise.

### GetScopeOk

`func (o *AlertRecipientsInput) GetScopeOk() (*string, bool)`

GetScopeOk returns a tuple with the Scope field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScope

`func (o *AlertRecipientsInput) SetScope(v string)`

SetScope sets Scope field to given value.


### GetScopeId

`func (o *AlertRecipientsInput) GetScopeId() int32`

GetScopeId returns the ScopeId field if non-nil, zero value otherwise.

### GetScopeIdOk

`func (o *AlertRecipientsInput) GetScopeIdOk() (*int32, bool)`

GetScopeIdOk returns a tuple with the ScopeId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScopeId

`func (o *AlertRecipientsInput) SetScopeId(v int32)`

SetScopeId sets ScopeId field to given value.

### HasScopeId

`func (o *AlertRecipientsInput) HasScopeId() bool`

HasScopeId returns a boolean if a field has been set.

### GetDestinationIds

`func (o *AlertRecipientsInput) GetDestinationIds() []int32`

GetDestinationIds returns the DestinationIds field if non-nil, zero value otherwise.

### GetDestinationIdsOk

`func (o *AlertRecipientsInput) GetDestinationIdsOk() (*[]int32, bool)`

GetDestinationIdsOk returns a tuple with the DestinationIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDestinationIds

`func (o *AlertRecipientsInput) SetDestinationIds(v []int32)`

SetDestinationIds sets DestinationIds field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


