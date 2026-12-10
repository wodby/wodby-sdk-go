# AppRouteUptimeCheck

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Enabled** | **bool** |  | 
**Path** | Pointer to **NullableString** | The path, optionally with a query, requested instead of the route&#39;s own path. Null requests the route&#39;s path. | [optional] 
**RequireSuccess** | **bool** | Whether only 2xx and 3xx answers count as up. Otherwise any answer below 500 does. | 
**State** | **string** | UNKNOWN until the domain has passed a check. PAUSED means the domain has been down for 7 days and is checked once an hour. | 
**InactiveReason** | Pointer to **NullableString** | Why the domain isn&#39;t checked right now, null while it is. When several apply, the one most directly in the customer&#39;s hands is given. | [optional] 
**ResolvedAt** | Pointer to **NullableTime** | When the domain was first seen pointing somewhere. Checks start after this. | [optional] 
**LastCheckedAt** | Pointer to **NullableTime** |  | [optional] 
**LastStatusCode** | Pointer to **NullableInt32** |  | [optional] 
**LastErrorKind** | Pointer to **NullableString** |  | [optional] 
**LastResponseMs** | Pointer to **NullableInt32** |  | [optional] 
**DownSince** | Pointer to **NullableTime** |  | [optional] 

## Methods

### NewAppRouteUptimeCheck

`func NewAppRouteUptimeCheck(enabled bool, requireSuccess bool, state string, ) *AppRouteUptimeCheck`

NewAppRouteUptimeCheck instantiates a new AppRouteUptimeCheck object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAppRouteUptimeCheckWithDefaults

`func NewAppRouteUptimeCheckWithDefaults() *AppRouteUptimeCheck`

NewAppRouteUptimeCheckWithDefaults instantiates a new AppRouteUptimeCheck object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetEnabled

`func (o *AppRouteUptimeCheck) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *AppRouteUptimeCheck) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *AppRouteUptimeCheck) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.


### GetPath

`func (o *AppRouteUptimeCheck) GetPath() string`

GetPath returns the Path field if non-nil, zero value otherwise.

### GetPathOk

`func (o *AppRouteUptimeCheck) GetPathOk() (*string, bool)`

GetPathOk returns a tuple with the Path field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPath

`func (o *AppRouteUptimeCheck) SetPath(v string)`

SetPath sets Path field to given value.

### HasPath

`func (o *AppRouteUptimeCheck) HasPath() bool`

HasPath returns a boolean if a field has been set.

### SetPathNil

`func (o *AppRouteUptimeCheck) SetPathNil(b bool)`

 SetPathNil sets the value for Path to be an explicit nil

### UnsetPath
`func (o *AppRouteUptimeCheck) UnsetPath()`

UnsetPath ensures that no value is present for Path, not even an explicit nil
### GetRequireSuccess

`func (o *AppRouteUptimeCheck) GetRequireSuccess() bool`

GetRequireSuccess returns the RequireSuccess field if non-nil, zero value otherwise.

### GetRequireSuccessOk

`func (o *AppRouteUptimeCheck) GetRequireSuccessOk() (*bool, bool)`

GetRequireSuccessOk returns a tuple with the RequireSuccess field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequireSuccess

`func (o *AppRouteUptimeCheck) SetRequireSuccess(v bool)`

SetRequireSuccess sets RequireSuccess field to given value.


### GetState

`func (o *AppRouteUptimeCheck) GetState() string`

GetState returns the State field if non-nil, zero value otherwise.

### GetStateOk

`func (o *AppRouteUptimeCheck) GetStateOk() (*string, bool)`

GetStateOk returns a tuple with the State field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetState

`func (o *AppRouteUptimeCheck) SetState(v string)`

SetState sets State field to given value.


### GetInactiveReason

`func (o *AppRouteUptimeCheck) GetInactiveReason() string`

GetInactiveReason returns the InactiveReason field if non-nil, zero value otherwise.

### GetInactiveReasonOk

`func (o *AppRouteUptimeCheck) GetInactiveReasonOk() (*string, bool)`

GetInactiveReasonOk returns a tuple with the InactiveReason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInactiveReason

`func (o *AppRouteUptimeCheck) SetInactiveReason(v string)`

SetInactiveReason sets InactiveReason field to given value.

### HasInactiveReason

`func (o *AppRouteUptimeCheck) HasInactiveReason() bool`

HasInactiveReason returns a boolean if a field has been set.

### SetInactiveReasonNil

`func (o *AppRouteUptimeCheck) SetInactiveReasonNil(b bool)`

 SetInactiveReasonNil sets the value for InactiveReason to be an explicit nil

### UnsetInactiveReason
`func (o *AppRouteUptimeCheck) UnsetInactiveReason()`

UnsetInactiveReason ensures that no value is present for InactiveReason, not even an explicit nil
### GetResolvedAt

`func (o *AppRouteUptimeCheck) GetResolvedAt() time.Time`

GetResolvedAt returns the ResolvedAt field if non-nil, zero value otherwise.

### GetResolvedAtOk

`func (o *AppRouteUptimeCheck) GetResolvedAtOk() (*time.Time, bool)`

GetResolvedAtOk returns a tuple with the ResolvedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResolvedAt

`func (o *AppRouteUptimeCheck) SetResolvedAt(v time.Time)`

SetResolvedAt sets ResolvedAt field to given value.

### HasResolvedAt

`func (o *AppRouteUptimeCheck) HasResolvedAt() bool`

HasResolvedAt returns a boolean if a field has been set.

### SetResolvedAtNil

`func (o *AppRouteUptimeCheck) SetResolvedAtNil(b bool)`

 SetResolvedAtNil sets the value for ResolvedAt to be an explicit nil

### UnsetResolvedAt
`func (o *AppRouteUptimeCheck) UnsetResolvedAt()`

UnsetResolvedAt ensures that no value is present for ResolvedAt, not even an explicit nil
### GetLastCheckedAt

`func (o *AppRouteUptimeCheck) GetLastCheckedAt() time.Time`

GetLastCheckedAt returns the LastCheckedAt field if non-nil, zero value otherwise.

### GetLastCheckedAtOk

`func (o *AppRouteUptimeCheck) GetLastCheckedAtOk() (*time.Time, bool)`

GetLastCheckedAtOk returns a tuple with the LastCheckedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastCheckedAt

`func (o *AppRouteUptimeCheck) SetLastCheckedAt(v time.Time)`

SetLastCheckedAt sets LastCheckedAt field to given value.

### HasLastCheckedAt

`func (o *AppRouteUptimeCheck) HasLastCheckedAt() bool`

HasLastCheckedAt returns a boolean if a field has been set.

### SetLastCheckedAtNil

`func (o *AppRouteUptimeCheck) SetLastCheckedAtNil(b bool)`

 SetLastCheckedAtNil sets the value for LastCheckedAt to be an explicit nil

### UnsetLastCheckedAt
`func (o *AppRouteUptimeCheck) UnsetLastCheckedAt()`

UnsetLastCheckedAt ensures that no value is present for LastCheckedAt, not even an explicit nil
### GetLastStatusCode

`func (o *AppRouteUptimeCheck) GetLastStatusCode() int32`

GetLastStatusCode returns the LastStatusCode field if non-nil, zero value otherwise.

### GetLastStatusCodeOk

`func (o *AppRouteUptimeCheck) GetLastStatusCodeOk() (*int32, bool)`

GetLastStatusCodeOk returns a tuple with the LastStatusCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastStatusCode

`func (o *AppRouteUptimeCheck) SetLastStatusCode(v int32)`

SetLastStatusCode sets LastStatusCode field to given value.

### HasLastStatusCode

`func (o *AppRouteUptimeCheck) HasLastStatusCode() bool`

HasLastStatusCode returns a boolean if a field has been set.

### SetLastStatusCodeNil

`func (o *AppRouteUptimeCheck) SetLastStatusCodeNil(b bool)`

 SetLastStatusCodeNil sets the value for LastStatusCode to be an explicit nil

### UnsetLastStatusCode
`func (o *AppRouteUptimeCheck) UnsetLastStatusCode()`

UnsetLastStatusCode ensures that no value is present for LastStatusCode, not even an explicit nil
### GetLastErrorKind

`func (o *AppRouteUptimeCheck) GetLastErrorKind() string`

GetLastErrorKind returns the LastErrorKind field if non-nil, zero value otherwise.

### GetLastErrorKindOk

`func (o *AppRouteUptimeCheck) GetLastErrorKindOk() (*string, bool)`

GetLastErrorKindOk returns a tuple with the LastErrorKind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastErrorKind

`func (o *AppRouteUptimeCheck) SetLastErrorKind(v string)`

SetLastErrorKind sets LastErrorKind field to given value.

### HasLastErrorKind

`func (o *AppRouteUptimeCheck) HasLastErrorKind() bool`

HasLastErrorKind returns a boolean if a field has been set.

### SetLastErrorKindNil

`func (o *AppRouteUptimeCheck) SetLastErrorKindNil(b bool)`

 SetLastErrorKindNil sets the value for LastErrorKind to be an explicit nil

### UnsetLastErrorKind
`func (o *AppRouteUptimeCheck) UnsetLastErrorKind()`

UnsetLastErrorKind ensures that no value is present for LastErrorKind, not even an explicit nil
### GetLastResponseMs

`func (o *AppRouteUptimeCheck) GetLastResponseMs() int32`

GetLastResponseMs returns the LastResponseMs field if non-nil, zero value otherwise.

### GetLastResponseMsOk

`func (o *AppRouteUptimeCheck) GetLastResponseMsOk() (*int32, bool)`

GetLastResponseMsOk returns a tuple with the LastResponseMs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastResponseMs

`func (o *AppRouteUptimeCheck) SetLastResponseMs(v int32)`

SetLastResponseMs sets LastResponseMs field to given value.

### HasLastResponseMs

`func (o *AppRouteUptimeCheck) HasLastResponseMs() bool`

HasLastResponseMs returns a boolean if a field has been set.

### SetLastResponseMsNil

`func (o *AppRouteUptimeCheck) SetLastResponseMsNil(b bool)`

 SetLastResponseMsNil sets the value for LastResponseMs to be an explicit nil

### UnsetLastResponseMs
`func (o *AppRouteUptimeCheck) UnsetLastResponseMs()`

UnsetLastResponseMs ensures that no value is present for LastResponseMs, not even an explicit nil
### GetDownSince

`func (o *AppRouteUptimeCheck) GetDownSince() time.Time`

GetDownSince returns the DownSince field if non-nil, zero value otherwise.

### GetDownSinceOk

`func (o *AppRouteUptimeCheck) GetDownSinceOk() (*time.Time, bool)`

GetDownSinceOk returns a tuple with the DownSince field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDownSince

`func (o *AppRouteUptimeCheck) SetDownSince(v time.Time)`

SetDownSince sets DownSince field to given value.

### HasDownSince

`func (o *AppRouteUptimeCheck) HasDownSince() bool`

HasDownSince returns a boolean if a field has been set.

### SetDownSinceNil

`func (o *AppRouteUptimeCheck) SetDownSinceNil(b bool)`

 SetDownSinceNil sets the value for DownSince to be an explicit nil

### UnsetDownSince
`func (o *AppRouteUptimeCheck) UnsetDownSince()`

UnsetDownSince ensures that no value is present for DownSince, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


