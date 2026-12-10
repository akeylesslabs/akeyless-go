# AliCloudTargetDetails

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AccessKey** | Pointer to **string** |  | [optional] 
**AccessKeyId** | Pointer to **string** |  | [optional] 
**CustomFields** | Pointer to **map[string]string** |  | [optional] 
**GwCloudIdentityExternalIdOpt** | Pointer to [**AWSGatewayCloudIdentityExternalIdOpt**](AWSGatewayCloudIdentityExternalIdOpt.md) |  | [optional] 
**Region** | Pointer to **string** |  | [optional] 
**SessionToken** | Pointer to **string** |  | [optional] 
**UseGwCloudIdentity** | Pointer to **bool** |  | [optional] 

## Methods

### NewAliCloudTargetDetails

`func NewAliCloudTargetDetails() *AliCloudTargetDetails`

NewAliCloudTargetDetails instantiates a new AliCloudTargetDetails object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAliCloudTargetDetailsWithDefaults

`func NewAliCloudTargetDetailsWithDefaults() *AliCloudTargetDetails`

NewAliCloudTargetDetailsWithDefaults instantiates a new AliCloudTargetDetails object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAccessKey

`func (o *AliCloudTargetDetails) GetAccessKey() string`

GetAccessKey returns the AccessKey field if non-nil, zero value otherwise.

### GetAccessKeyOk

`func (o *AliCloudTargetDetails) GetAccessKeyOk() (*string, bool)`

GetAccessKeyOk returns a tuple with the AccessKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccessKey

`func (o *AliCloudTargetDetails) SetAccessKey(v string)`

SetAccessKey sets AccessKey field to given value.

### HasAccessKey

`func (o *AliCloudTargetDetails) HasAccessKey() bool`

HasAccessKey returns a boolean if a field has been set.

### GetAccessKeyId

`func (o *AliCloudTargetDetails) GetAccessKeyId() string`

GetAccessKeyId returns the AccessKeyId field if non-nil, zero value otherwise.

### GetAccessKeyIdOk

`func (o *AliCloudTargetDetails) GetAccessKeyIdOk() (*string, bool)`

GetAccessKeyIdOk returns a tuple with the AccessKeyId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccessKeyId

`func (o *AliCloudTargetDetails) SetAccessKeyId(v string)`

SetAccessKeyId sets AccessKeyId field to given value.

### HasAccessKeyId

`func (o *AliCloudTargetDetails) HasAccessKeyId() bool`

HasAccessKeyId returns a boolean if a field has been set.

### GetCustomFields

`func (o *AliCloudTargetDetails) GetCustomFields() map[string]string`

GetCustomFields returns the CustomFields field if non-nil, zero value otherwise.

### GetCustomFieldsOk

`func (o *AliCloudTargetDetails) GetCustomFieldsOk() (*map[string]string, bool)`

GetCustomFieldsOk returns a tuple with the CustomFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomFields

`func (o *AliCloudTargetDetails) SetCustomFields(v map[string]string)`

SetCustomFields sets CustomFields field to given value.

### HasCustomFields

`func (o *AliCloudTargetDetails) HasCustomFields() bool`

HasCustomFields returns a boolean if a field has been set.

### GetGwCloudIdentityExternalIdOpt

`func (o *AliCloudTargetDetails) GetGwCloudIdentityExternalIdOpt() AWSGatewayCloudIdentityExternalIdOpt`

GetGwCloudIdentityExternalIdOpt returns the GwCloudIdentityExternalIdOpt field if non-nil, zero value otherwise.

### GetGwCloudIdentityExternalIdOptOk

`func (o *AliCloudTargetDetails) GetGwCloudIdentityExternalIdOptOk() (*AWSGatewayCloudIdentityExternalIdOpt, bool)`

GetGwCloudIdentityExternalIdOptOk returns a tuple with the GwCloudIdentityExternalIdOpt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGwCloudIdentityExternalIdOpt

`func (o *AliCloudTargetDetails) SetGwCloudIdentityExternalIdOpt(v AWSGatewayCloudIdentityExternalIdOpt)`

SetGwCloudIdentityExternalIdOpt sets GwCloudIdentityExternalIdOpt field to given value.

### HasGwCloudIdentityExternalIdOpt

`func (o *AliCloudTargetDetails) HasGwCloudIdentityExternalIdOpt() bool`

HasGwCloudIdentityExternalIdOpt returns a boolean if a field has been set.

### GetRegion

`func (o *AliCloudTargetDetails) GetRegion() string`

GetRegion returns the Region field if non-nil, zero value otherwise.

### GetRegionOk

`func (o *AliCloudTargetDetails) GetRegionOk() (*string, bool)`

GetRegionOk returns a tuple with the Region field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegion

`func (o *AliCloudTargetDetails) SetRegion(v string)`

SetRegion sets Region field to given value.

### HasRegion

`func (o *AliCloudTargetDetails) HasRegion() bool`

HasRegion returns a boolean if a field has been set.

### GetSessionToken

`func (o *AliCloudTargetDetails) GetSessionToken() string`

GetSessionToken returns the SessionToken field if non-nil, zero value otherwise.

### GetSessionTokenOk

`func (o *AliCloudTargetDetails) GetSessionTokenOk() (*string, bool)`

GetSessionTokenOk returns a tuple with the SessionToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSessionToken

`func (o *AliCloudTargetDetails) SetSessionToken(v string)`

SetSessionToken sets SessionToken field to given value.

### HasSessionToken

`func (o *AliCloudTargetDetails) HasSessionToken() bool`

HasSessionToken returns a boolean if a field has been set.

### GetUseGwCloudIdentity

`func (o *AliCloudTargetDetails) GetUseGwCloudIdentity() bool`

GetUseGwCloudIdentity returns the UseGwCloudIdentity field if non-nil, zero value otherwise.

### GetUseGwCloudIdentityOk

`func (o *AliCloudTargetDetails) GetUseGwCloudIdentityOk() (*bool, bool)`

GetUseGwCloudIdentityOk returns a tuple with the UseGwCloudIdentity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseGwCloudIdentity

`func (o *AliCloudTargetDetails) SetUseGwCloudIdentity(v bool)`

SetUseGwCloudIdentity sets UseGwCloudIdentity field to given value.

### HasUseGwCloudIdentity

`func (o *AliCloudTargetDetails) HasUseGwCloudIdentity() bool`

HasUseGwCloudIdentity returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


