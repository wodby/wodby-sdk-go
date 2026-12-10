# OrgCapabilities

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CustomDomains** | **bool** |  | 
**AutoBackups** | **bool** |  | 
**Users** | **bool** |  | 
**Projects** | **bool** |  | 
**CronSchedules** | **bool** |  | 
**Autoscale** | **bool** |  | 
**AppInstancePause** | **bool** |  | 
**WebShell** | **bool** |  | 
**AppAccess** | **bool** |  | 
**OrgSSO** | **bool** |  | 
**WodbyCloud** | **bool** |  | 
**VulnerabilityScanning** | **bool** | Whether the organization&#39;s plan includes vulnerability scanning of deployed builds. | 
**PreviewEnvironments** | **bool** | Whether the organization&#39;s plan includes pull request preview environments. | 
**UptimeChecks** | **bool** | Whether the organization&#39;s plan includes uptime checks of custom domains. | 

## Methods

### NewOrgCapabilities

`func NewOrgCapabilities(customDomains bool, autoBackups bool, users bool, projects bool, cronSchedules bool, autoscale bool, appInstancePause bool, webShell bool, appAccess bool, orgSSO bool, wodbyCloud bool, vulnerabilityScanning bool, previewEnvironments bool, uptimeChecks bool, ) *OrgCapabilities`

NewOrgCapabilities instantiates a new OrgCapabilities object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewOrgCapabilitiesWithDefaults

`func NewOrgCapabilitiesWithDefaults() *OrgCapabilities`

NewOrgCapabilitiesWithDefaults instantiates a new OrgCapabilities object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCustomDomains

`func (o *OrgCapabilities) GetCustomDomains() bool`

GetCustomDomains returns the CustomDomains field if non-nil, zero value otherwise.

### GetCustomDomainsOk

`func (o *OrgCapabilities) GetCustomDomainsOk() (*bool, bool)`

GetCustomDomainsOk returns a tuple with the CustomDomains field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomDomains

`func (o *OrgCapabilities) SetCustomDomains(v bool)`

SetCustomDomains sets CustomDomains field to given value.


### GetAutoBackups

`func (o *OrgCapabilities) GetAutoBackups() bool`

GetAutoBackups returns the AutoBackups field if non-nil, zero value otherwise.

### GetAutoBackupsOk

`func (o *OrgCapabilities) GetAutoBackupsOk() (*bool, bool)`

GetAutoBackupsOk returns a tuple with the AutoBackups field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAutoBackups

`func (o *OrgCapabilities) SetAutoBackups(v bool)`

SetAutoBackups sets AutoBackups field to given value.


### GetUsers

`func (o *OrgCapabilities) GetUsers() bool`

GetUsers returns the Users field if non-nil, zero value otherwise.

### GetUsersOk

`func (o *OrgCapabilities) GetUsersOk() (*bool, bool)`

GetUsersOk returns a tuple with the Users field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUsers

`func (o *OrgCapabilities) SetUsers(v bool)`

SetUsers sets Users field to given value.


### GetProjects

`func (o *OrgCapabilities) GetProjects() bool`

GetProjects returns the Projects field if non-nil, zero value otherwise.

### GetProjectsOk

`func (o *OrgCapabilities) GetProjectsOk() (*bool, bool)`

GetProjectsOk returns a tuple with the Projects field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjects

`func (o *OrgCapabilities) SetProjects(v bool)`

SetProjects sets Projects field to given value.


### GetCronSchedules

`func (o *OrgCapabilities) GetCronSchedules() bool`

GetCronSchedules returns the CronSchedules field if non-nil, zero value otherwise.

### GetCronSchedulesOk

`func (o *OrgCapabilities) GetCronSchedulesOk() (*bool, bool)`

GetCronSchedulesOk returns a tuple with the CronSchedules field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCronSchedules

`func (o *OrgCapabilities) SetCronSchedules(v bool)`

SetCronSchedules sets CronSchedules field to given value.


### GetAutoscale

`func (o *OrgCapabilities) GetAutoscale() bool`

GetAutoscale returns the Autoscale field if non-nil, zero value otherwise.

### GetAutoscaleOk

`func (o *OrgCapabilities) GetAutoscaleOk() (*bool, bool)`

GetAutoscaleOk returns a tuple with the Autoscale field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAutoscale

`func (o *OrgCapabilities) SetAutoscale(v bool)`

SetAutoscale sets Autoscale field to given value.


### GetAppInstancePause

`func (o *OrgCapabilities) GetAppInstancePause() bool`

GetAppInstancePause returns the AppInstancePause field if non-nil, zero value otherwise.

### GetAppInstancePauseOk

`func (o *OrgCapabilities) GetAppInstancePauseOk() (*bool, bool)`

GetAppInstancePauseOk returns a tuple with the AppInstancePause field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAppInstancePause

`func (o *OrgCapabilities) SetAppInstancePause(v bool)`

SetAppInstancePause sets AppInstancePause field to given value.


### GetWebShell

`func (o *OrgCapabilities) GetWebShell() bool`

GetWebShell returns the WebShell field if non-nil, zero value otherwise.

### GetWebShellOk

`func (o *OrgCapabilities) GetWebShellOk() (*bool, bool)`

GetWebShellOk returns a tuple with the WebShell field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebShell

`func (o *OrgCapabilities) SetWebShell(v bool)`

SetWebShell sets WebShell field to given value.


### GetAppAccess

`func (o *OrgCapabilities) GetAppAccess() bool`

GetAppAccess returns the AppAccess field if non-nil, zero value otherwise.

### GetAppAccessOk

`func (o *OrgCapabilities) GetAppAccessOk() (*bool, bool)`

GetAppAccessOk returns a tuple with the AppAccess field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAppAccess

`func (o *OrgCapabilities) SetAppAccess(v bool)`

SetAppAccess sets AppAccess field to given value.


### GetOrgSSO

`func (o *OrgCapabilities) GetOrgSSO() bool`

GetOrgSSO returns the OrgSSO field if non-nil, zero value otherwise.

### GetOrgSSOOk

`func (o *OrgCapabilities) GetOrgSSOOk() (*bool, bool)`

GetOrgSSOOk returns a tuple with the OrgSSO field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrgSSO

`func (o *OrgCapabilities) SetOrgSSO(v bool)`

SetOrgSSO sets OrgSSO field to given value.


### GetWodbyCloud

`func (o *OrgCapabilities) GetWodbyCloud() bool`

GetWodbyCloud returns the WodbyCloud field if non-nil, zero value otherwise.

### GetWodbyCloudOk

`func (o *OrgCapabilities) GetWodbyCloudOk() (*bool, bool)`

GetWodbyCloudOk returns a tuple with the WodbyCloud field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWodbyCloud

`func (o *OrgCapabilities) SetWodbyCloud(v bool)`

SetWodbyCloud sets WodbyCloud field to given value.


### GetVulnerabilityScanning

`func (o *OrgCapabilities) GetVulnerabilityScanning() bool`

GetVulnerabilityScanning returns the VulnerabilityScanning field if non-nil, zero value otherwise.

### GetVulnerabilityScanningOk

`func (o *OrgCapabilities) GetVulnerabilityScanningOk() (*bool, bool)`

GetVulnerabilityScanningOk returns a tuple with the VulnerabilityScanning field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVulnerabilityScanning

`func (o *OrgCapabilities) SetVulnerabilityScanning(v bool)`

SetVulnerabilityScanning sets VulnerabilityScanning field to given value.


### GetPreviewEnvironments

`func (o *OrgCapabilities) GetPreviewEnvironments() bool`

GetPreviewEnvironments returns the PreviewEnvironments field if non-nil, zero value otherwise.

### GetPreviewEnvironmentsOk

`func (o *OrgCapabilities) GetPreviewEnvironmentsOk() (*bool, bool)`

GetPreviewEnvironmentsOk returns a tuple with the PreviewEnvironments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPreviewEnvironments

`func (o *OrgCapabilities) SetPreviewEnvironments(v bool)`

SetPreviewEnvironments sets PreviewEnvironments field to given value.


### GetUptimeChecks

`func (o *OrgCapabilities) GetUptimeChecks() bool`

GetUptimeChecks returns the UptimeChecks field if non-nil, zero value otherwise.

### GetUptimeChecksOk

`func (o *OrgCapabilities) GetUptimeChecksOk() (*bool, bool)`

GetUptimeChecksOk returns a tuple with the UptimeChecks field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUptimeChecks

`func (o *OrgCapabilities) SetUptimeChecks(v bool)`

SetUptimeChecks sets UptimeChecks field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


