# UptimeCheckOverview

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Included** | **NullableInt32** | How many domains the organization&#39;s checks can cover. Null means no limit. | 
**Used** | **int32** | How many of the organization&#39;s checks are on, in all of its projects. | 
**PricePerExtraDomain** | **NullableFloat32** | The monthly price in USD of each check beyond the included ones. Null when the organization can&#39;t have more checks than included. | 
**Checks** | [**[]UptimeCheck**](UptimeCheck.md) |  | 

## Methods

### NewUptimeCheckOverview

`func NewUptimeCheckOverview(included NullableInt32, used int32, pricePerExtraDomain NullableFloat32, checks []UptimeCheck, ) *UptimeCheckOverview`

NewUptimeCheckOverview instantiates a new UptimeCheckOverview object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUptimeCheckOverviewWithDefaults

`func NewUptimeCheckOverviewWithDefaults() *UptimeCheckOverview`

NewUptimeCheckOverviewWithDefaults instantiates a new UptimeCheckOverview object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetIncluded

`func (o *UptimeCheckOverview) GetIncluded() int32`

GetIncluded returns the Included field if non-nil, zero value otherwise.

### GetIncludedOk

`func (o *UptimeCheckOverview) GetIncludedOk() (*int32, bool)`

GetIncludedOk returns a tuple with the Included field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIncluded

`func (o *UptimeCheckOverview) SetIncluded(v int32)`

SetIncluded sets Included field to given value.


### SetIncludedNil

`func (o *UptimeCheckOverview) SetIncludedNil(b bool)`

 SetIncludedNil sets the value for Included to be an explicit nil

### UnsetIncluded
`func (o *UptimeCheckOverview) UnsetIncluded()`

UnsetIncluded ensures that no value is present for Included, not even an explicit nil
### GetUsed

`func (o *UptimeCheckOverview) GetUsed() int32`

GetUsed returns the Used field if non-nil, zero value otherwise.

### GetUsedOk

`func (o *UptimeCheckOverview) GetUsedOk() (*int32, bool)`

GetUsedOk returns a tuple with the Used field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUsed

`func (o *UptimeCheckOverview) SetUsed(v int32)`

SetUsed sets Used field to given value.


### GetPricePerExtraDomain

`func (o *UptimeCheckOverview) GetPricePerExtraDomain() float32`

GetPricePerExtraDomain returns the PricePerExtraDomain field if non-nil, zero value otherwise.

### GetPricePerExtraDomainOk

`func (o *UptimeCheckOverview) GetPricePerExtraDomainOk() (*float32, bool)`

GetPricePerExtraDomainOk returns a tuple with the PricePerExtraDomain field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPricePerExtraDomain

`func (o *UptimeCheckOverview) SetPricePerExtraDomain(v float32)`

SetPricePerExtraDomain sets PricePerExtraDomain field to given value.


### SetPricePerExtraDomainNil

`func (o *UptimeCheckOverview) SetPricePerExtraDomainNil(b bool)`

 SetPricePerExtraDomainNil sets the value for PricePerExtraDomain to be an explicit nil

### UnsetPricePerExtraDomain
`func (o *UptimeCheckOverview) UnsetPricePerExtraDomain()`

UnsetPricePerExtraDomain ensures that no value is present for PricePerExtraDomain, not even an explicit nil
### GetChecks

`func (o *UptimeCheckOverview) GetChecks() []UptimeCheck`

GetChecks returns the Checks field if non-nil, zero value otherwise.

### GetChecksOk

`func (o *UptimeCheckOverview) GetChecksOk() (*[]UptimeCheck, bool)`

GetChecksOk returns a tuple with the Checks field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChecks

`func (o *UptimeCheckOverview) SetChecks(v []UptimeCheck)`

SetChecks sets Checks field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


