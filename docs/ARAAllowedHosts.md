# ARAAllowedHosts

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**HostProviderType** | Pointer to **string** |  | [optional] 
**Hosts** | Pointer to **[]string** |  | [optional] 
**TargetHosts** | Pointer to [**[]TargetNameWithHosts**](TargetNameWithHosts.md) |  | [optional] 
**TargetIds** | Pointer to **[]int64** |  | [optional] 
**Targets** | Pointer to **[]string** |  | [optional] 

## Methods

### NewARAAllowedHosts

`func NewARAAllowedHosts() *ARAAllowedHosts`

NewARAAllowedHosts instantiates a new ARAAllowedHosts object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewARAAllowedHostsWithDefaults

`func NewARAAllowedHostsWithDefaults() *ARAAllowedHosts`

NewARAAllowedHostsWithDefaults instantiates a new ARAAllowedHosts object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetHostProviderType

`func (o *ARAAllowedHosts) GetHostProviderType() string`

GetHostProviderType returns the HostProviderType field if non-nil, zero value otherwise.

### GetHostProviderTypeOk

`func (o *ARAAllowedHosts) GetHostProviderTypeOk() (*string, bool)`

GetHostProviderTypeOk returns a tuple with the HostProviderType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHostProviderType

`func (o *ARAAllowedHosts) SetHostProviderType(v string)`

SetHostProviderType sets HostProviderType field to given value.

### HasHostProviderType

`func (o *ARAAllowedHosts) HasHostProviderType() bool`

HasHostProviderType returns a boolean if a field has been set.

### GetHosts

`func (o *ARAAllowedHosts) GetHosts() []string`

GetHosts returns the Hosts field if non-nil, zero value otherwise.

### GetHostsOk

`func (o *ARAAllowedHosts) GetHostsOk() (*[]string, bool)`

GetHostsOk returns a tuple with the Hosts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHosts

`func (o *ARAAllowedHosts) SetHosts(v []string)`

SetHosts sets Hosts field to given value.

### HasHosts

`func (o *ARAAllowedHosts) HasHosts() bool`

HasHosts returns a boolean if a field has been set.

### GetTargetHosts

`func (o *ARAAllowedHosts) GetTargetHosts() []TargetNameWithHosts`

GetTargetHosts returns the TargetHosts field if non-nil, zero value otherwise.

### GetTargetHostsOk

`func (o *ARAAllowedHosts) GetTargetHostsOk() (*[]TargetNameWithHosts, bool)`

GetTargetHostsOk returns a tuple with the TargetHosts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTargetHosts

`func (o *ARAAllowedHosts) SetTargetHosts(v []TargetNameWithHosts)`

SetTargetHosts sets TargetHosts field to given value.

### HasTargetHosts

`func (o *ARAAllowedHosts) HasTargetHosts() bool`

HasTargetHosts returns a boolean if a field has been set.

### GetTargetIds

`func (o *ARAAllowedHosts) GetTargetIds() []int64`

GetTargetIds returns the TargetIds field if non-nil, zero value otherwise.

### GetTargetIdsOk

`func (o *ARAAllowedHosts) GetTargetIdsOk() (*[]int64, bool)`

GetTargetIdsOk returns a tuple with the TargetIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTargetIds

`func (o *ARAAllowedHosts) SetTargetIds(v []int64)`

SetTargetIds sets TargetIds field to given value.

### HasTargetIds

`func (o *ARAAllowedHosts) HasTargetIds() bool`

HasTargetIds returns a boolean if a field has been set.

### GetTargets

`func (o *ARAAllowedHosts) GetTargets() []string`

GetTargets returns the Targets field if non-nil, zero value otherwise.

### GetTargetsOk

`func (o *ARAAllowedHosts) GetTargetsOk() (*[]string, bool)`

GetTargetsOk returns a tuple with the Targets field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTargets

`func (o *ARAAllowedHosts) SetTargets(v []string)`

SetTargets sets Targets field to given value.

### HasTargets

`func (o *ARAAllowedHosts) HasTargets() bool`

HasTargets returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


