# AlertDestination

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **int32** |  | 
**Kind** | **string** |  | 
**Name** | **string** | The member&#39;s name, or an optional label for an email address. | 
**UserId** | **NullableInt32** | The member, for a MEMBER destination. | 
**Email** | **NullableString** | Where alerts go, the member&#39;s primary email address or the email destination&#39;s address. | 
**Active** | **bool** | Whether alerts are sent to it, always for a member, and for an email address once confirmed and until it unsubscribes. | 
**ConfirmedAt** | **NullableTime** |  | 
**UnsubscribedAt** | **NullableTime** |  | 
**ConfirmationSentAt** | **NullableTime** | When the last confirmation email was sent. Another can be sent 5 minutes later. | 
**CreatedAt** | **time.Time** |  | 

## Methods

### NewAlertDestination

`func NewAlertDestination(id int32, kind string, name string, userId NullableInt32, email NullableString, active bool, confirmedAt NullableTime, unsubscribedAt NullableTime, confirmationSentAt NullableTime, createdAt time.Time, ) *AlertDestination`

NewAlertDestination instantiates a new AlertDestination object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAlertDestinationWithDefaults

`func NewAlertDestinationWithDefaults() *AlertDestination`

NewAlertDestinationWithDefaults instantiates a new AlertDestination object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *AlertDestination) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *AlertDestination) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *AlertDestination) SetId(v int32)`

SetId sets Id field to given value.


### GetKind

`func (o *AlertDestination) GetKind() string`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *AlertDestination) GetKindOk() (*string, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *AlertDestination) SetKind(v string)`

SetKind sets Kind field to given value.


### GetName

`func (o *AlertDestination) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *AlertDestination) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *AlertDestination) SetName(v string)`

SetName sets Name field to given value.


### GetUserId

`func (o *AlertDestination) GetUserId() int32`

GetUserId returns the UserId field if non-nil, zero value otherwise.

### GetUserIdOk

`func (o *AlertDestination) GetUserIdOk() (*int32, bool)`

GetUserIdOk returns a tuple with the UserId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUserId

`func (o *AlertDestination) SetUserId(v int32)`

SetUserId sets UserId field to given value.


### SetUserIdNil

`func (o *AlertDestination) SetUserIdNil(b bool)`

 SetUserIdNil sets the value for UserId to be an explicit nil

### UnsetUserId
`func (o *AlertDestination) UnsetUserId()`

UnsetUserId ensures that no value is present for UserId, not even an explicit nil
### GetEmail

`func (o *AlertDestination) GetEmail() string`

GetEmail returns the Email field if non-nil, zero value otherwise.

### GetEmailOk

`func (o *AlertDestination) GetEmailOk() (*string, bool)`

GetEmailOk returns a tuple with the Email field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEmail

`func (o *AlertDestination) SetEmail(v string)`

SetEmail sets Email field to given value.


### SetEmailNil

`func (o *AlertDestination) SetEmailNil(b bool)`

 SetEmailNil sets the value for Email to be an explicit nil

### UnsetEmail
`func (o *AlertDestination) UnsetEmail()`

UnsetEmail ensures that no value is present for Email, not even an explicit nil
### GetActive

`func (o *AlertDestination) GetActive() bool`

GetActive returns the Active field if non-nil, zero value otherwise.

### GetActiveOk

`func (o *AlertDestination) GetActiveOk() (*bool, bool)`

GetActiveOk returns a tuple with the Active field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActive

`func (o *AlertDestination) SetActive(v bool)`

SetActive sets Active field to given value.


### GetConfirmedAt

`func (o *AlertDestination) GetConfirmedAt() time.Time`

GetConfirmedAt returns the ConfirmedAt field if non-nil, zero value otherwise.

### GetConfirmedAtOk

`func (o *AlertDestination) GetConfirmedAtOk() (*time.Time, bool)`

GetConfirmedAtOk returns a tuple with the ConfirmedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConfirmedAt

`func (o *AlertDestination) SetConfirmedAt(v time.Time)`

SetConfirmedAt sets ConfirmedAt field to given value.


### SetConfirmedAtNil

`func (o *AlertDestination) SetConfirmedAtNil(b bool)`

 SetConfirmedAtNil sets the value for ConfirmedAt to be an explicit nil

### UnsetConfirmedAt
`func (o *AlertDestination) UnsetConfirmedAt()`

UnsetConfirmedAt ensures that no value is present for ConfirmedAt, not even an explicit nil
### GetUnsubscribedAt

`func (o *AlertDestination) GetUnsubscribedAt() time.Time`

GetUnsubscribedAt returns the UnsubscribedAt field if non-nil, zero value otherwise.

### GetUnsubscribedAtOk

`func (o *AlertDestination) GetUnsubscribedAtOk() (*time.Time, bool)`

GetUnsubscribedAtOk returns a tuple with the UnsubscribedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUnsubscribedAt

`func (o *AlertDestination) SetUnsubscribedAt(v time.Time)`

SetUnsubscribedAt sets UnsubscribedAt field to given value.


### SetUnsubscribedAtNil

`func (o *AlertDestination) SetUnsubscribedAtNil(b bool)`

 SetUnsubscribedAtNil sets the value for UnsubscribedAt to be an explicit nil

### UnsetUnsubscribedAt
`func (o *AlertDestination) UnsetUnsubscribedAt()`

UnsetUnsubscribedAt ensures that no value is present for UnsubscribedAt, not even an explicit nil
### GetConfirmationSentAt

`func (o *AlertDestination) GetConfirmationSentAt() time.Time`

GetConfirmationSentAt returns the ConfirmationSentAt field if non-nil, zero value otherwise.

### GetConfirmationSentAtOk

`func (o *AlertDestination) GetConfirmationSentAtOk() (*time.Time, bool)`

GetConfirmationSentAtOk returns a tuple with the ConfirmationSentAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConfirmationSentAt

`func (o *AlertDestination) SetConfirmationSentAt(v time.Time)`

SetConfirmationSentAt sets ConfirmationSentAt field to given value.


### SetConfirmationSentAtNil

`func (o *AlertDestination) SetConfirmationSentAtNil(b bool)`

 SetConfirmationSentAtNil sets the value for ConfirmationSentAt to be an explicit nil

### UnsetConfirmationSentAt
`func (o *AlertDestination) UnsetConfirmationSentAt()`

UnsetConfirmationSentAt ensures that no value is present for ConfirmationSentAt, not even an explicit nil
### GetCreatedAt

`func (o *AlertDestination) GetCreatedAt() time.Time`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *AlertDestination) GetCreatedAtOk() (*time.Time, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *AlertDestination) SetCreatedAt(v time.Time)`

SetCreatedAt sets CreatedAt field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


