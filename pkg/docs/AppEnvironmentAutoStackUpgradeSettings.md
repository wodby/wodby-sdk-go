# AppEnvironmentAutoStackUpgradeSettings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Enabled** | **bool** |  | 
**UpgradeSettings** | Pointer to [**AppEnvironmentStackUpgradeSettings**](AppEnvironmentStackUpgradeSettings.md) |  | [optional] 
**TimeWindow** | Pointer to [**AutomationTimeWindow**](AutomationTimeWindow.md) |  | [optional] 
**Rollout** | [**AppStackAutoUpgradeRollout**](AppStackAutoUpgradeRollout.md) |  | 
**MaxDeferralDays** | **int32** | With the next_deployment rollout, how many days changes may wait for a deployment before the upgrade window deploys them. | 
**Rebuild** | **bool** | Whether services whose build inputs changed are built before they are deployed. When false, they keep their last deployed image until their next build, unless the upgrade moved them to another runtime version. | 

## Methods

### NewAppEnvironmentAutoStackUpgradeSettings

`func NewAppEnvironmentAutoStackUpgradeSettings(enabled bool, rollout AppStackAutoUpgradeRollout, maxDeferralDays int32, rebuild bool, ) *AppEnvironmentAutoStackUpgradeSettings`

NewAppEnvironmentAutoStackUpgradeSettings instantiates a new AppEnvironmentAutoStackUpgradeSettings object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAppEnvironmentAutoStackUpgradeSettingsWithDefaults

`func NewAppEnvironmentAutoStackUpgradeSettingsWithDefaults() *AppEnvironmentAutoStackUpgradeSettings`

NewAppEnvironmentAutoStackUpgradeSettingsWithDefaults instantiates a new AppEnvironmentAutoStackUpgradeSettings object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetEnabled

`func (o *AppEnvironmentAutoStackUpgradeSettings) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *AppEnvironmentAutoStackUpgradeSettings) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *AppEnvironmentAutoStackUpgradeSettings) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.


### GetUpgradeSettings

`func (o *AppEnvironmentAutoStackUpgradeSettings) GetUpgradeSettings() AppEnvironmentStackUpgradeSettings`

GetUpgradeSettings returns the UpgradeSettings field if non-nil, zero value otherwise.

### GetUpgradeSettingsOk

`func (o *AppEnvironmentAutoStackUpgradeSettings) GetUpgradeSettingsOk() (*AppEnvironmentStackUpgradeSettings, bool)`

GetUpgradeSettingsOk returns a tuple with the UpgradeSettings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpgradeSettings

`func (o *AppEnvironmentAutoStackUpgradeSettings) SetUpgradeSettings(v AppEnvironmentStackUpgradeSettings)`

SetUpgradeSettings sets UpgradeSettings field to given value.

### HasUpgradeSettings

`func (o *AppEnvironmentAutoStackUpgradeSettings) HasUpgradeSettings() bool`

HasUpgradeSettings returns a boolean if a field has been set.

### GetTimeWindow

`func (o *AppEnvironmentAutoStackUpgradeSettings) GetTimeWindow() AutomationTimeWindow`

GetTimeWindow returns the TimeWindow field if non-nil, zero value otherwise.

### GetTimeWindowOk

`func (o *AppEnvironmentAutoStackUpgradeSettings) GetTimeWindowOk() (*AutomationTimeWindow, bool)`

GetTimeWindowOk returns a tuple with the TimeWindow field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimeWindow

`func (o *AppEnvironmentAutoStackUpgradeSettings) SetTimeWindow(v AutomationTimeWindow)`

SetTimeWindow sets TimeWindow field to given value.

### HasTimeWindow

`func (o *AppEnvironmentAutoStackUpgradeSettings) HasTimeWindow() bool`

HasTimeWindow returns a boolean if a field has been set.

### GetRollout

`func (o *AppEnvironmentAutoStackUpgradeSettings) GetRollout() AppStackAutoUpgradeRollout`

GetRollout returns the Rollout field if non-nil, zero value otherwise.

### GetRolloutOk

`func (o *AppEnvironmentAutoStackUpgradeSettings) GetRolloutOk() (*AppStackAutoUpgradeRollout, bool)`

GetRolloutOk returns a tuple with the Rollout field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRollout

`func (o *AppEnvironmentAutoStackUpgradeSettings) SetRollout(v AppStackAutoUpgradeRollout)`

SetRollout sets Rollout field to given value.


### GetMaxDeferralDays

`func (o *AppEnvironmentAutoStackUpgradeSettings) GetMaxDeferralDays() int32`

GetMaxDeferralDays returns the MaxDeferralDays field if non-nil, zero value otherwise.

### GetMaxDeferralDaysOk

`func (o *AppEnvironmentAutoStackUpgradeSettings) GetMaxDeferralDaysOk() (*int32, bool)`

GetMaxDeferralDaysOk returns a tuple with the MaxDeferralDays field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaxDeferralDays

`func (o *AppEnvironmentAutoStackUpgradeSettings) SetMaxDeferralDays(v int32)`

SetMaxDeferralDays sets MaxDeferralDays field to given value.


### GetRebuild

`func (o *AppEnvironmentAutoStackUpgradeSettings) GetRebuild() bool`

GetRebuild returns the Rebuild field if non-nil, zero value otherwise.

### GetRebuildOk

`func (o *AppEnvironmentAutoStackUpgradeSettings) GetRebuildOk() (*bool, bool)`

GetRebuildOk returns a tuple with the Rebuild field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRebuild

`func (o *AppEnvironmentAutoStackUpgradeSettings) SetRebuild(v bool)`

SetRebuild sets Rebuild field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


