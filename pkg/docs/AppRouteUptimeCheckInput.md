# AppRouteUptimeCheckInput

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Enabled** | Pointer to **bool** | Switching a check on needs a paid plan and one of the organization&#39;s included checks. | [optional] 
**Path** | Pointer to **string** | A path, optionally with a query, to request instead of the route&#39;s own path. An empty string goes back to the route&#39;s path. | [optional] 
**RequireSuccess** | Pointer to **bool** | Whether only 2xx and 3xx answers count as up. Otherwise any answer below 500 does. | [optional] 

## Methods

### NewAppRouteUptimeCheckInput

`func NewAppRouteUptimeCheckInput() *AppRouteUptimeCheckInput`

NewAppRouteUptimeCheckInput instantiates a new AppRouteUptimeCheckInput object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAppRouteUptimeCheckInputWithDefaults

`func NewAppRouteUptimeCheckInputWithDefaults() *AppRouteUptimeCheckInput`

NewAppRouteUptimeCheckInputWithDefaults instantiates a new AppRouteUptimeCheckInput object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetEnabled

`func (o *AppRouteUptimeCheckInput) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *AppRouteUptimeCheckInput) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *AppRouteUptimeCheckInput) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.

### HasEnabled

`func (o *AppRouteUptimeCheckInput) HasEnabled() bool`

HasEnabled returns a boolean if a field has been set.

### GetPath

`func (o *AppRouteUptimeCheckInput) GetPath() string`

GetPath returns the Path field if non-nil, zero value otherwise.

### GetPathOk

`func (o *AppRouteUptimeCheckInput) GetPathOk() (*string, bool)`

GetPathOk returns a tuple with the Path field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPath

`func (o *AppRouteUptimeCheckInput) SetPath(v string)`

SetPath sets Path field to given value.

### HasPath

`func (o *AppRouteUptimeCheckInput) HasPath() bool`

HasPath returns a boolean if a field has been set.

### GetRequireSuccess

`func (o *AppRouteUptimeCheckInput) GetRequireSuccess() bool`

GetRequireSuccess returns the RequireSuccess field if non-nil, zero value otherwise.

### GetRequireSuccessOk

`func (o *AppRouteUptimeCheckInput) GetRequireSuccessOk() (*bool, bool)`

GetRequireSuccessOk returns a tuple with the RequireSuccess field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequireSuccess

`func (o *AppRouteUptimeCheckInput) SetRequireSuccess(v bool)`

SetRequireSuccess sets RequireSuccess field to given value.

### HasRequireSuccess

`func (o *AppRouteUptimeCheckInput) HasRequireSuccess() bool`

HasRequireSuccess returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


