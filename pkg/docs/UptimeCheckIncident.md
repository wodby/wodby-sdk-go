# UptimeCheckIncident

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **int32** |  | 
**StartedAt** | **time.Time** |  | 
**ResolvedAt** | **NullableTime** | When the domain answered again. Null while the outage goes on. | 
**PausedAt** | **NullableTime** | Since when the domain is checked once an hour, because the outage has lasted 7 days. | 
**ErrorKind** | **string** | Why the check failed when the outage started, such as dns, connect, tls, timeout, server_error or unexpected_status. | 
**StatusCode** | **NullableInt32** | The HTTP status the domain answered with when the outage started, if it answered. | 
**DownTaskId** | **NullableInt32** | The automatic task recorded when the outage started. Its log shows why the check failed. | 
**RecoveredTaskId** | **NullableInt32** | The automatic task recorded when the domain came back. Null while the outage goes on. | 

## Methods

### NewUptimeCheckIncident

`func NewUptimeCheckIncident(id int32, startedAt time.Time, resolvedAt NullableTime, pausedAt NullableTime, errorKind string, statusCode NullableInt32, downTaskId NullableInt32, recoveredTaskId NullableInt32, ) *UptimeCheckIncident`

NewUptimeCheckIncident instantiates a new UptimeCheckIncident object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUptimeCheckIncidentWithDefaults

`func NewUptimeCheckIncidentWithDefaults() *UptimeCheckIncident`

NewUptimeCheckIncidentWithDefaults instantiates a new UptimeCheckIncident object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *UptimeCheckIncident) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *UptimeCheckIncident) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *UptimeCheckIncident) SetId(v int32)`

SetId sets Id field to given value.


### GetStartedAt

`func (o *UptimeCheckIncident) GetStartedAt() time.Time`

GetStartedAt returns the StartedAt field if non-nil, zero value otherwise.

### GetStartedAtOk

`func (o *UptimeCheckIncident) GetStartedAtOk() (*time.Time, bool)`

GetStartedAtOk returns a tuple with the StartedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStartedAt

`func (o *UptimeCheckIncident) SetStartedAt(v time.Time)`

SetStartedAt sets StartedAt field to given value.


### GetResolvedAt

`func (o *UptimeCheckIncident) GetResolvedAt() time.Time`

GetResolvedAt returns the ResolvedAt field if non-nil, zero value otherwise.

### GetResolvedAtOk

`func (o *UptimeCheckIncident) GetResolvedAtOk() (*time.Time, bool)`

GetResolvedAtOk returns a tuple with the ResolvedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResolvedAt

`func (o *UptimeCheckIncident) SetResolvedAt(v time.Time)`

SetResolvedAt sets ResolvedAt field to given value.


### SetResolvedAtNil

`func (o *UptimeCheckIncident) SetResolvedAtNil(b bool)`

 SetResolvedAtNil sets the value for ResolvedAt to be an explicit nil

### UnsetResolvedAt
`func (o *UptimeCheckIncident) UnsetResolvedAt()`

UnsetResolvedAt ensures that no value is present for ResolvedAt, not even an explicit nil
### GetPausedAt

`func (o *UptimeCheckIncident) GetPausedAt() time.Time`

GetPausedAt returns the PausedAt field if non-nil, zero value otherwise.

### GetPausedAtOk

`func (o *UptimeCheckIncident) GetPausedAtOk() (*time.Time, bool)`

GetPausedAtOk returns a tuple with the PausedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPausedAt

`func (o *UptimeCheckIncident) SetPausedAt(v time.Time)`

SetPausedAt sets PausedAt field to given value.


### SetPausedAtNil

`func (o *UptimeCheckIncident) SetPausedAtNil(b bool)`

 SetPausedAtNil sets the value for PausedAt to be an explicit nil

### UnsetPausedAt
`func (o *UptimeCheckIncident) UnsetPausedAt()`

UnsetPausedAt ensures that no value is present for PausedAt, not even an explicit nil
### GetErrorKind

`func (o *UptimeCheckIncident) GetErrorKind() string`

GetErrorKind returns the ErrorKind field if non-nil, zero value otherwise.

### GetErrorKindOk

`func (o *UptimeCheckIncident) GetErrorKindOk() (*string, bool)`

GetErrorKindOk returns a tuple with the ErrorKind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetErrorKind

`func (o *UptimeCheckIncident) SetErrorKind(v string)`

SetErrorKind sets ErrorKind field to given value.


### GetStatusCode

`func (o *UptimeCheckIncident) GetStatusCode() int32`

GetStatusCode returns the StatusCode field if non-nil, zero value otherwise.

### GetStatusCodeOk

`func (o *UptimeCheckIncident) GetStatusCodeOk() (*int32, bool)`

GetStatusCodeOk returns a tuple with the StatusCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatusCode

`func (o *UptimeCheckIncident) SetStatusCode(v int32)`

SetStatusCode sets StatusCode field to given value.


### SetStatusCodeNil

`func (o *UptimeCheckIncident) SetStatusCodeNil(b bool)`

 SetStatusCodeNil sets the value for StatusCode to be an explicit nil

### UnsetStatusCode
`func (o *UptimeCheckIncident) UnsetStatusCode()`

UnsetStatusCode ensures that no value is present for StatusCode, not even an explicit nil
### GetDownTaskId

`func (o *UptimeCheckIncident) GetDownTaskId() int32`

GetDownTaskId returns the DownTaskId field if non-nil, zero value otherwise.

### GetDownTaskIdOk

`func (o *UptimeCheckIncident) GetDownTaskIdOk() (*int32, bool)`

GetDownTaskIdOk returns a tuple with the DownTaskId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDownTaskId

`func (o *UptimeCheckIncident) SetDownTaskId(v int32)`

SetDownTaskId sets DownTaskId field to given value.


### SetDownTaskIdNil

`func (o *UptimeCheckIncident) SetDownTaskIdNil(b bool)`

 SetDownTaskIdNil sets the value for DownTaskId to be an explicit nil

### UnsetDownTaskId
`func (o *UptimeCheckIncident) UnsetDownTaskId()`

UnsetDownTaskId ensures that no value is present for DownTaskId, not even an explicit nil
### GetRecoveredTaskId

`func (o *UptimeCheckIncident) GetRecoveredTaskId() int32`

GetRecoveredTaskId returns the RecoveredTaskId field if non-nil, zero value otherwise.

### GetRecoveredTaskIdOk

`func (o *UptimeCheckIncident) GetRecoveredTaskIdOk() (*int32, bool)`

GetRecoveredTaskIdOk returns a tuple with the RecoveredTaskId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRecoveredTaskId

`func (o *UptimeCheckIncident) SetRecoveredTaskId(v int32)`

SetRecoveredTaskId sets RecoveredTaskId field to given value.


### SetRecoveredTaskIdNil

`func (o *UptimeCheckIncident) SetRecoveredTaskIdNil(b bool)`

 SetRecoveredTaskIdNil sets the value for RecoveredTaskId to be an explicit nil

### UnsetRecoveredTaskId
`func (o *UptimeCheckIncident) UnsetRecoveredTaskId()`

UnsetRecoveredTaskId ensures that no value is present for RecoveredTaskId, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


