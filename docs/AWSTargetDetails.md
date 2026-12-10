# AWSTargetDetails

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AwsAccessKeyId** | Pointer to **string** |  | [optional] 
**AwsRegion** | Pointer to **string** |  | [optional] 
**AwsSecretAccessKey** | Pointer to **string** |  | [optional] 
**AwsSessionToken** | Pointer to **string** |  | [optional] 
**AwsUserName** | Pointer to **string** |  | [optional] 
**CustomFields** | Pointer to **map[string]string** |  | [optional] 
**GwCloudIdentityExternalIdOpt** | Pointer to [**AWSGatewayCloudIdentityExternalIdOpt**](AWSGatewayCloudIdentityExternalIdOpt.md) |  | [optional] 
**UseGwCloudIdentity** | Pointer to **bool** |  | [optional] 

## Methods

### NewAWSTargetDetails

`func NewAWSTargetDetails() *AWSTargetDetails`

NewAWSTargetDetails instantiates a new AWSTargetDetails object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAWSTargetDetailsWithDefaults

`func NewAWSTargetDetailsWithDefaults() *AWSTargetDetails`

NewAWSTargetDetailsWithDefaults instantiates a new AWSTargetDetails object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAwsAccessKeyId

`func (o *AWSTargetDetails) GetAwsAccessKeyId() string`

GetAwsAccessKeyId returns the AwsAccessKeyId field if non-nil, zero value otherwise.

### GetAwsAccessKeyIdOk

`func (o *AWSTargetDetails) GetAwsAccessKeyIdOk() (*string, bool)`

GetAwsAccessKeyIdOk returns a tuple with the AwsAccessKeyId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAwsAccessKeyId

`func (o *AWSTargetDetails) SetAwsAccessKeyId(v string)`

SetAwsAccessKeyId sets AwsAccessKeyId field to given value.

### HasAwsAccessKeyId

`func (o *AWSTargetDetails) HasAwsAccessKeyId() bool`

HasAwsAccessKeyId returns a boolean if a field has been set.

### GetAwsRegion

`func (o *AWSTargetDetails) GetAwsRegion() string`

GetAwsRegion returns the AwsRegion field if non-nil, zero value otherwise.

### GetAwsRegionOk

`func (o *AWSTargetDetails) GetAwsRegionOk() (*string, bool)`

GetAwsRegionOk returns a tuple with the AwsRegion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAwsRegion

`func (o *AWSTargetDetails) SetAwsRegion(v string)`

SetAwsRegion sets AwsRegion field to given value.

### HasAwsRegion

`func (o *AWSTargetDetails) HasAwsRegion() bool`

HasAwsRegion returns a boolean if a field has been set.

### GetAwsSecretAccessKey

`func (o *AWSTargetDetails) GetAwsSecretAccessKey() string`

GetAwsSecretAccessKey returns the AwsSecretAccessKey field if non-nil, zero value otherwise.

### GetAwsSecretAccessKeyOk

`func (o *AWSTargetDetails) GetAwsSecretAccessKeyOk() (*string, bool)`

GetAwsSecretAccessKeyOk returns a tuple with the AwsSecretAccessKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAwsSecretAccessKey

`func (o *AWSTargetDetails) SetAwsSecretAccessKey(v string)`

SetAwsSecretAccessKey sets AwsSecretAccessKey field to given value.

### HasAwsSecretAccessKey

`func (o *AWSTargetDetails) HasAwsSecretAccessKey() bool`

HasAwsSecretAccessKey returns a boolean if a field has been set.

### GetAwsSessionToken

`func (o *AWSTargetDetails) GetAwsSessionToken() string`

GetAwsSessionToken returns the AwsSessionToken field if non-nil, zero value otherwise.

### GetAwsSessionTokenOk

`func (o *AWSTargetDetails) GetAwsSessionTokenOk() (*string, bool)`

GetAwsSessionTokenOk returns a tuple with the AwsSessionToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAwsSessionToken

`func (o *AWSTargetDetails) SetAwsSessionToken(v string)`

SetAwsSessionToken sets AwsSessionToken field to given value.

### HasAwsSessionToken

`func (o *AWSTargetDetails) HasAwsSessionToken() bool`

HasAwsSessionToken returns a boolean if a field has been set.

### GetAwsUserName

`func (o *AWSTargetDetails) GetAwsUserName() string`

GetAwsUserName returns the AwsUserName field if non-nil, zero value otherwise.

### GetAwsUserNameOk

`func (o *AWSTargetDetails) GetAwsUserNameOk() (*string, bool)`

GetAwsUserNameOk returns a tuple with the AwsUserName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAwsUserName

`func (o *AWSTargetDetails) SetAwsUserName(v string)`

SetAwsUserName sets AwsUserName field to given value.

### HasAwsUserName

`func (o *AWSTargetDetails) HasAwsUserName() bool`

HasAwsUserName returns a boolean if a field has been set.

### GetCustomFields

`func (o *AWSTargetDetails) GetCustomFields() map[string]string`

GetCustomFields returns the CustomFields field if non-nil, zero value otherwise.

### GetCustomFieldsOk

`func (o *AWSTargetDetails) GetCustomFieldsOk() (*map[string]string, bool)`

GetCustomFieldsOk returns a tuple with the CustomFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomFields

`func (o *AWSTargetDetails) SetCustomFields(v map[string]string)`

SetCustomFields sets CustomFields field to given value.

### HasCustomFields

`func (o *AWSTargetDetails) HasCustomFields() bool`

HasCustomFields returns a boolean if a field has been set.

### GetGwCloudIdentityExternalIdOpt

`func (o *AWSTargetDetails) GetGwCloudIdentityExternalIdOpt() AWSGatewayCloudIdentityExternalIdOpt`

GetGwCloudIdentityExternalIdOpt returns the GwCloudIdentityExternalIdOpt field if non-nil, zero value otherwise.

### GetGwCloudIdentityExternalIdOptOk

`func (o *AWSTargetDetails) GetGwCloudIdentityExternalIdOptOk() (*AWSGatewayCloudIdentityExternalIdOpt, bool)`

GetGwCloudIdentityExternalIdOptOk returns a tuple with the GwCloudIdentityExternalIdOpt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGwCloudIdentityExternalIdOpt

`func (o *AWSTargetDetails) SetGwCloudIdentityExternalIdOpt(v AWSGatewayCloudIdentityExternalIdOpt)`

SetGwCloudIdentityExternalIdOpt sets GwCloudIdentityExternalIdOpt field to given value.

### HasGwCloudIdentityExternalIdOpt

`func (o *AWSTargetDetails) HasGwCloudIdentityExternalIdOpt() bool`

HasGwCloudIdentityExternalIdOpt returns a boolean if a field has been set.

### GetUseGwCloudIdentity

`func (o *AWSTargetDetails) GetUseGwCloudIdentity() bool`

GetUseGwCloudIdentity returns the UseGwCloudIdentity field if non-nil, zero value otherwise.

### GetUseGwCloudIdentityOk

`func (o *AWSTargetDetails) GetUseGwCloudIdentityOk() (*bool, bool)`

GetUseGwCloudIdentityOk returns a tuple with the UseGwCloudIdentity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseGwCloudIdentity

`func (o *AWSTargetDetails) SetUseGwCloudIdentity(v bool)`

SetUseGwCloudIdentity sets UseGwCloudIdentity field to given value.

### HasUseGwCloudIdentity

`func (o *AWSTargetDetails) HasUseGwCloudIdentity() bool`

HasUseGwCloudIdentity returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


