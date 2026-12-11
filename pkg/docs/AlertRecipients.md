# AlertRecipients

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Inherited** | **bool** | Whether the scope has no list of its own. Then the organization&#39;s list applies, and without one the organization&#39;s owners and admins. | 
**Destinations** | [**[]AlertDestination**](AlertDestination.md) | The destinations that receive the notification. Empty when the owners and admins receive it. | 

## Methods

### NewAlertRecipients

`func NewAlertRecipients(inherited bool, destinations []AlertDestination, ) *AlertRecipients`

NewAlertRecipients instantiates a new AlertRecipients object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAlertRecipientsWithDefaults

`func NewAlertRecipientsWithDefaults() *AlertRecipients`

NewAlertRecipientsWithDefaults instantiates a new AlertRecipients object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetInherited

`func (o *AlertRecipients) GetInherited() bool`

GetInherited returns the Inherited field if non-nil, zero value otherwise.

### GetInheritedOk

`func (o *AlertRecipients) GetInheritedOk() (*bool, bool)`

GetInheritedOk returns a tuple with the Inherited field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInherited

`func (o *AlertRecipients) SetInherited(v bool)`

SetInherited sets Inherited field to given value.


### GetDestinations

`func (o *AlertRecipients) GetDestinations() []AlertDestination`

GetDestinations returns the Destinations field if non-nil, zero value otherwise.

### GetDestinationsOk

`func (o *AlertRecipients) GetDestinationsOk() (*[]AlertDestination, bool)`

GetDestinationsOk returns a tuple with the Destinations field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDestinations

`func (o *AlertRecipients) SetDestinations(v []AlertDestination)`

SetDestinations sets Destinations field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


