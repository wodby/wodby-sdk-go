# UptimeCheckDetail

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
**Id** | **int32** |  | 
**Host** | **string** |  | 
**AppInstanceId** | **int32** |  | 
**RouteId** | **int32** | The domain&#39;s route to link to, the main or primary one, otherwise the one with the shortest path. | 
**Uptime30d** | Pointer to **NullableFloat32** | The percentage of the last 30 days the domain answered, counted from when it first resolved. Null until it has been checked. | [optional] 
**Incidents30d** | **int32** | How many outages started or continued in the last 30 days. | 
**Incidents** | [**[]UptimeCheckIncident**](UptimeCheckIncident.md) | The outages that started or continued in the last 30 days, newest first. | 

## Methods

### NewUptimeCheckDetail

`func NewUptimeCheckDetail(enabled bool, requireSuccess bool, state string, id int32, host string, appInstanceId int32, routeId int32, incidents30d int32, incidents []UptimeCheckIncident, ) *UptimeCheckDetail`

NewUptimeCheckDetail instantiates a new UptimeCheckDetail object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUptimeCheckDetailWithDefaults

`func NewUptimeCheckDetailWithDefaults() *UptimeCheckDetail`

NewUptimeCheckDetailWithDefaults instantiates a new UptimeCheckDetail object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetEnabled

`func (o *UptimeCheckDetail) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *UptimeCheckDetail) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *UptimeCheckDetail) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.


### GetPath

`func (o *UptimeCheckDetail) GetPath() string`

GetPath returns the Path field if non-nil, zero value otherwise.

### GetPathOk

`func (o *UptimeCheckDetail) GetPathOk() (*string, bool)`

GetPathOk returns a tuple with the Path field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPath

`func (o *UptimeCheckDetail) SetPath(v string)`

SetPath sets Path field to given value.

### HasPath

`func (o *UptimeCheckDetail) HasPath() bool`

HasPath returns a boolean if a field has been set.

### SetPathNil

`func (o *UptimeCheckDetail) SetPathNil(b bool)`

 SetPathNil sets the value for Path to be an explicit nil

### UnsetPath
`func (o *UptimeCheckDetail) UnsetPath()`

UnsetPath ensures that no value is present for Path, not even an explicit nil
### GetRequireSuccess

`func (o *UptimeCheckDetail) GetRequireSuccess() bool`

GetRequireSuccess returns the RequireSuccess field if non-nil, zero value otherwise.

### GetRequireSuccessOk

`func (o *UptimeCheckDetail) GetRequireSuccessOk() (*bool, bool)`

GetRequireSuccessOk returns a tuple with the RequireSuccess field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequireSuccess

`func (o *UptimeCheckDetail) SetRequireSuccess(v bool)`

SetRequireSuccess sets RequireSuccess field to given value.


### GetState

`func (o *UptimeCheckDetail) GetState() string`

GetState returns the State field if non-nil, zero value otherwise.

### GetStateOk

`func (o *UptimeCheckDetail) GetStateOk() (*string, bool)`

GetStateOk returns a tuple with the State field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetState

`func (o *UptimeCheckDetail) SetState(v string)`

SetState sets State field to given value.


### GetInactiveReason

`func (o *UptimeCheckDetail) GetInactiveReason() string`

GetInactiveReason returns the InactiveReason field if non-nil, zero value otherwise.

### GetInactiveReasonOk

`func (o *UptimeCheckDetail) GetInactiveReasonOk() (*string, bool)`

GetInactiveReasonOk returns a tuple with the InactiveReason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInactiveReason

`func (o *UptimeCheckDetail) SetInactiveReason(v string)`

SetInactiveReason sets InactiveReason field to given value.

### HasInactiveReason

`func (o *UptimeCheckDetail) HasInactiveReason() bool`

HasInactiveReason returns a boolean if a field has been set.

### SetInactiveReasonNil

`func (o *UptimeCheckDetail) SetInactiveReasonNil(b bool)`

 SetInactiveReasonNil sets the value for InactiveReason to be an explicit nil

### UnsetInactiveReason
`func (o *UptimeCheckDetail) UnsetInactiveReason()`

UnsetInactiveReason ensures that no value is present for InactiveReason, not even an explicit nil
### GetResolvedAt

`func (o *UptimeCheckDetail) GetResolvedAt() time.Time`

GetResolvedAt returns the ResolvedAt field if non-nil, zero value otherwise.

### GetResolvedAtOk

`func (o *UptimeCheckDetail) GetResolvedAtOk() (*time.Time, bool)`

GetResolvedAtOk returns a tuple with the ResolvedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResolvedAt

`func (o *UptimeCheckDetail) SetResolvedAt(v time.Time)`

SetResolvedAt sets ResolvedAt field to given value.

### HasResolvedAt

`func (o *UptimeCheckDetail) HasResolvedAt() bool`

HasResolvedAt returns a boolean if a field has been set.

### SetResolvedAtNil

`func (o *UptimeCheckDetail) SetResolvedAtNil(b bool)`

 SetResolvedAtNil sets the value for ResolvedAt to be an explicit nil

### UnsetResolvedAt
`func (o *UptimeCheckDetail) UnsetResolvedAt()`

UnsetResolvedAt ensures that no value is present for ResolvedAt, not even an explicit nil
### GetLastCheckedAt

`func (o *UptimeCheckDetail) GetLastCheckedAt() time.Time`

GetLastCheckedAt returns the LastCheckedAt field if non-nil, zero value otherwise.

### GetLastCheckedAtOk

`func (o *UptimeCheckDetail) GetLastCheckedAtOk() (*time.Time, bool)`

GetLastCheckedAtOk returns a tuple with the LastCheckedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastCheckedAt

`func (o *UptimeCheckDetail) SetLastCheckedAt(v time.Time)`

SetLastCheckedAt sets LastCheckedAt field to given value.

### HasLastCheckedAt

`func (o *UptimeCheckDetail) HasLastCheckedAt() bool`

HasLastCheckedAt returns a boolean if a field has been set.

### SetLastCheckedAtNil

`func (o *UptimeCheckDetail) SetLastCheckedAtNil(b bool)`

 SetLastCheckedAtNil sets the value for LastCheckedAt to be an explicit nil

### UnsetLastCheckedAt
`func (o *UptimeCheckDetail) UnsetLastCheckedAt()`

UnsetLastCheckedAt ensures that no value is present for LastCheckedAt, not even an explicit nil
### GetLastStatusCode

`func (o *UptimeCheckDetail) GetLastStatusCode() int32`

GetLastStatusCode returns the LastStatusCode field if non-nil, zero value otherwise.

### GetLastStatusCodeOk

`func (o *UptimeCheckDetail) GetLastStatusCodeOk() (*int32, bool)`

GetLastStatusCodeOk returns a tuple with the LastStatusCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastStatusCode

`func (o *UptimeCheckDetail) SetLastStatusCode(v int32)`

SetLastStatusCode sets LastStatusCode field to given value.

### HasLastStatusCode

`func (o *UptimeCheckDetail) HasLastStatusCode() bool`

HasLastStatusCode returns a boolean if a field has been set.

### SetLastStatusCodeNil

`func (o *UptimeCheckDetail) SetLastStatusCodeNil(b bool)`

 SetLastStatusCodeNil sets the value for LastStatusCode to be an explicit nil

### UnsetLastStatusCode
`func (o *UptimeCheckDetail) UnsetLastStatusCode()`

UnsetLastStatusCode ensures that no value is present for LastStatusCode, not even an explicit nil
### GetLastErrorKind

`func (o *UptimeCheckDetail) GetLastErrorKind() string`

GetLastErrorKind returns the LastErrorKind field if non-nil, zero value otherwise.

### GetLastErrorKindOk

`func (o *UptimeCheckDetail) GetLastErrorKindOk() (*string, bool)`

GetLastErrorKindOk returns a tuple with the LastErrorKind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastErrorKind

`func (o *UptimeCheckDetail) SetLastErrorKind(v string)`

SetLastErrorKind sets LastErrorKind field to given value.

### HasLastErrorKind

`func (o *UptimeCheckDetail) HasLastErrorKind() bool`

HasLastErrorKind returns a boolean if a field has been set.

### SetLastErrorKindNil

`func (o *UptimeCheckDetail) SetLastErrorKindNil(b bool)`

 SetLastErrorKindNil sets the value for LastErrorKind to be an explicit nil

### UnsetLastErrorKind
`func (o *UptimeCheckDetail) UnsetLastErrorKind()`

UnsetLastErrorKind ensures that no value is present for LastErrorKind, not even an explicit nil
### GetLastResponseMs

`func (o *UptimeCheckDetail) GetLastResponseMs() int32`

GetLastResponseMs returns the LastResponseMs field if non-nil, zero value otherwise.

### GetLastResponseMsOk

`func (o *UptimeCheckDetail) GetLastResponseMsOk() (*int32, bool)`

GetLastResponseMsOk returns a tuple with the LastResponseMs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastResponseMs

`func (o *UptimeCheckDetail) SetLastResponseMs(v int32)`

SetLastResponseMs sets LastResponseMs field to given value.

### HasLastResponseMs

`func (o *UptimeCheckDetail) HasLastResponseMs() bool`

HasLastResponseMs returns a boolean if a field has been set.

### SetLastResponseMsNil

`func (o *UptimeCheckDetail) SetLastResponseMsNil(b bool)`

 SetLastResponseMsNil sets the value for LastResponseMs to be an explicit nil

### UnsetLastResponseMs
`func (o *UptimeCheckDetail) UnsetLastResponseMs()`

UnsetLastResponseMs ensures that no value is present for LastResponseMs, not even an explicit nil
### GetDownSince

`func (o *UptimeCheckDetail) GetDownSince() time.Time`

GetDownSince returns the DownSince field if non-nil, zero value otherwise.

### GetDownSinceOk

`func (o *UptimeCheckDetail) GetDownSinceOk() (*time.Time, bool)`

GetDownSinceOk returns a tuple with the DownSince field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDownSince

`func (o *UptimeCheckDetail) SetDownSince(v time.Time)`

SetDownSince sets DownSince field to given value.

### HasDownSince

`func (o *UptimeCheckDetail) HasDownSince() bool`

HasDownSince returns a boolean if a field has been set.

### SetDownSinceNil

`func (o *UptimeCheckDetail) SetDownSinceNil(b bool)`

 SetDownSinceNil sets the value for DownSince to be an explicit nil

### UnsetDownSince
`func (o *UptimeCheckDetail) UnsetDownSince()`

UnsetDownSince ensures that no value is present for DownSince, not even an explicit nil
### GetId

`func (o *UptimeCheckDetail) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *UptimeCheckDetail) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *UptimeCheckDetail) SetId(v int32)`

SetId sets Id field to given value.


### GetHost

`func (o *UptimeCheckDetail) GetHost() string`

GetHost returns the Host field if non-nil, zero value otherwise.

### GetHostOk

`func (o *UptimeCheckDetail) GetHostOk() (*string, bool)`

GetHostOk returns a tuple with the Host field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHost

`func (o *UptimeCheckDetail) SetHost(v string)`

SetHost sets Host field to given value.


### GetAppInstanceId

`func (o *UptimeCheckDetail) GetAppInstanceId() int32`

GetAppInstanceId returns the AppInstanceId field if non-nil, zero value otherwise.

### GetAppInstanceIdOk

`func (o *UptimeCheckDetail) GetAppInstanceIdOk() (*int32, bool)`

GetAppInstanceIdOk returns a tuple with the AppInstanceId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAppInstanceId

`func (o *UptimeCheckDetail) SetAppInstanceId(v int32)`

SetAppInstanceId sets AppInstanceId field to given value.


### GetRouteId

`func (o *UptimeCheckDetail) GetRouteId() int32`

GetRouteId returns the RouteId field if non-nil, zero value otherwise.

### GetRouteIdOk

`func (o *UptimeCheckDetail) GetRouteIdOk() (*int32, bool)`

GetRouteIdOk returns a tuple with the RouteId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRouteId

`func (o *UptimeCheckDetail) SetRouteId(v int32)`

SetRouteId sets RouteId field to given value.


### GetUptime30d

`func (o *UptimeCheckDetail) GetUptime30d() float32`

GetUptime30d returns the Uptime30d field if non-nil, zero value otherwise.

### GetUptime30dOk

`func (o *UptimeCheckDetail) GetUptime30dOk() (*float32, bool)`

GetUptime30dOk returns a tuple with the Uptime30d field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUptime30d

`func (o *UptimeCheckDetail) SetUptime30d(v float32)`

SetUptime30d sets Uptime30d field to given value.

### HasUptime30d

`func (o *UptimeCheckDetail) HasUptime30d() bool`

HasUptime30d returns a boolean if a field has been set.

### SetUptime30dNil

`func (o *UptimeCheckDetail) SetUptime30dNil(b bool)`

 SetUptime30dNil sets the value for Uptime30d to be an explicit nil

### UnsetUptime30d
`func (o *UptimeCheckDetail) UnsetUptime30d()`

UnsetUptime30d ensures that no value is present for Uptime30d, not even an explicit nil
### GetIncidents30d

`func (o *UptimeCheckDetail) GetIncidents30d() int32`

GetIncidents30d returns the Incidents30d field if non-nil, zero value otherwise.

### GetIncidents30dOk

`func (o *UptimeCheckDetail) GetIncidents30dOk() (*int32, bool)`

GetIncidents30dOk returns a tuple with the Incidents30d field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIncidents30d

`func (o *UptimeCheckDetail) SetIncidents30d(v int32)`

SetIncidents30d sets Incidents30d field to given value.


### GetIncidents

`func (o *UptimeCheckDetail) GetIncidents() []UptimeCheckIncident`

GetIncidents returns the Incidents field if non-nil, zero value otherwise.

### GetIncidentsOk

`func (o *UptimeCheckDetail) GetIncidentsOk() (*[]UptimeCheckIncident, bool)`

GetIncidentsOk returns a tuple with the Incidents field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIncidents

`func (o *UptimeCheckDetail) SetIncidents(v []UptimeCheckIncident)`

SetIncidents sets Incidents field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


