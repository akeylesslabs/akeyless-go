# AzureTargetDetails

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AzureClientId** | Pointer to **string** |  | [optional] 
**AzureClientSecret** | Pointer to **string** |  | [optional] 
**AzureCloud** | Pointer to **string** |  | [optional] 
**AzureResourceGroupName** | Pointer to **string** |  | [optional] 
**AzureResourceName** | Pointer to **string** |  | [optional] 
**AzureSubscriptionId** | Pointer to **string** |  | [optional] 
**AzureTenantId** | Pointer to **string** |  | [optional] 
**AzureUsername** | Pointer to **string** |  | [optional] 
**ConnectionType** | Pointer to **string** |  | [optional] 
**CustomFields** | Pointer to **map[string]string** |  | [optional] 
**ExpirationDate** | Pointer to **time.Time** |  | [optional] 
**GraceRotatedSecretKey** | Pointer to **string** |  | [optional] 
**UseGwCloudIdentity** | Pointer to **bool** |  | [optional] 

## Methods

### NewAzureTargetDetails

`func NewAzureTargetDetails() *AzureTargetDetails`

NewAzureTargetDetails instantiates a new AzureTargetDetails object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAzureTargetDetailsWithDefaults

`func NewAzureTargetDetailsWithDefaults() *AzureTargetDetails`

NewAzureTargetDetailsWithDefaults instantiates a new AzureTargetDetails object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAzureClientId

`func (o *AzureTargetDetails) GetAzureClientId() string`

GetAzureClientId returns the AzureClientId field if non-nil, zero value otherwise.

### GetAzureClientIdOk

`func (o *AzureTargetDetails) GetAzureClientIdOk() (*string, bool)`

GetAzureClientIdOk returns a tuple with the AzureClientId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAzureClientId

`func (o *AzureTargetDetails) SetAzureClientId(v string)`

SetAzureClientId sets AzureClientId field to given value.

### HasAzureClientId

`func (o *AzureTargetDetails) HasAzureClientId() bool`

HasAzureClientId returns a boolean if a field has been set.

### GetAzureClientSecret

`func (o *AzureTargetDetails) GetAzureClientSecret() string`

GetAzureClientSecret returns the AzureClientSecret field if non-nil, zero value otherwise.

### GetAzureClientSecretOk

`func (o *AzureTargetDetails) GetAzureClientSecretOk() (*string, bool)`

GetAzureClientSecretOk returns a tuple with the AzureClientSecret field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAzureClientSecret

`func (o *AzureTargetDetails) SetAzureClientSecret(v string)`

SetAzureClientSecret sets AzureClientSecret field to given value.

### HasAzureClientSecret

`func (o *AzureTargetDetails) HasAzureClientSecret() bool`

HasAzureClientSecret returns a boolean if a field has been set.

### GetAzureCloud

`func (o *AzureTargetDetails) GetAzureCloud() string`

GetAzureCloud returns the AzureCloud field if non-nil, zero value otherwise.

### GetAzureCloudOk

`func (o *AzureTargetDetails) GetAzureCloudOk() (*string, bool)`

GetAzureCloudOk returns a tuple with the AzureCloud field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAzureCloud

`func (o *AzureTargetDetails) SetAzureCloud(v string)`

SetAzureCloud sets AzureCloud field to given value.

### HasAzureCloud

`func (o *AzureTargetDetails) HasAzureCloud() bool`

HasAzureCloud returns a boolean if a field has been set.

### GetAzureResourceGroupName

`func (o *AzureTargetDetails) GetAzureResourceGroupName() string`

GetAzureResourceGroupName returns the AzureResourceGroupName field if non-nil, zero value otherwise.

### GetAzureResourceGroupNameOk

`func (o *AzureTargetDetails) GetAzureResourceGroupNameOk() (*string, bool)`

GetAzureResourceGroupNameOk returns a tuple with the AzureResourceGroupName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAzureResourceGroupName

`func (o *AzureTargetDetails) SetAzureResourceGroupName(v string)`

SetAzureResourceGroupName sets AzureResourceGroupName field to given value.

### HasAzureResourceGroupName

`func (o *AzureTargetDetails) HasAzureResourceGroupName() bool`

HasAzureResourceGroupName returns a boolean if a field has been set.

### GetAzureResourceName

`func (o *AzureTargetDetails) GetAzureResourceName() string`

GetAzureResourceName returns the AzureResourceName field if non-nil, zero value otherwise.

### GetAzureResourceNameOk

`func (o *AzureTargetDetails) GetAzureResourceNameOk() (*string, bool)`

GetAzureResourceNameOk returns a tuple with the AzureResourceName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAzureResourceName

`func (o *AzureTargetDetails) SetAzureResourceName(v string)`

SetAzureResourceName sets AzureResourceName field to given value.

### HasAzureResourceName

`func (o *AzureTargetDetails) HasAzureResourceName() bool`

HasAzureResourceName returns a boolean if a field has been set.

### GetAzureSubscriptionId

`func (o *AzureTargetDetails) GetAzureSubscriptionId() string`

GetAzureSubscriptionId returns the AzureSubscriptionId field if non-nil, zero value otherwise.

### GetAzureSubscriptionIdOk

`func (o *AzureTargetDetails) GetAzureSubscriptionIdOk() (*string, bool)`

GetAzureSubscriptionIdOk returns a tuple with the AzureSubscriptionId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAzureSubscriptionId

`func (o *AzureTargetDetails) SetAzureSubscriptionId(v string)`

SetAzureSubscriptionId sets AzureSubscriptionId field to given value.

### HasAzureSubscriptionId

`func (o *AzureTargetDetails) HasAzureSubscriptionId() bool`

HasAzureSubscriptionId returns a boolean if a field has been set.

### GetAzureTenantId

`func (o *AzureTargetDetails) GetAzureTenantId() string`

GetAzureTenantId returns the AzureTenantId field if non-nil, zero value otherwise.

### GetAzureTenantIdOk

`func (o *AzureTargetDetails) GetAzureTenantIdOk() (*string, bool)`

GetAzureTenantIdOk returns a tuple with the AzureTenantId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAzureTenantId

`func (o *AzureTargetDetails) SetAzureTenantId(v string)`

SetAzureTenantId sets AzureTenantId field to given value.

### HasAzureTenantId

`func (o *AzureTargetDetails) HasAzureTenantId() bool`

HasAzureTenantId returns a boolean if a field has been set.

### GetAzureUsername

`func (o *AzureTargetDetails) GetAzureUsername() string`

GetAzureUsername returns the AzureUsername field if non-nil, zero value otherwise.

### GetAzureUsernameOk

`func (o *AzureTargetDetails) GetAzureUsernameOk() (*string, bool)`

GetAzureUsernameOk returns a tuple with the AzureUsername field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAzureUsername

`func (o *AzureTargetDetails) SetAzureUsername(v string)`

SetAzureUsername sets AzureUsername field to given value.

### HasAzureUsername

`func (o *AzureTargetDetails) HasAzureUsername() bool`

HasAzureUsername returns a boolean if a field has been set.

### GetConnectionType

`func (o *AzureTargetDetails) GetConnectionType() string`

GetConnectionType returns the ConnectionType field if non-nil, zero value otherwise.

### GetConnectionTypeOk

`func (o *AzureTargetDetails) GetConnectionTypeOk() (*string, bool)`

GetConnectionTypeOk returns a tuple with the ConnectionType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConnectionType

`func (o *AzureTargetDetails) SetConnectionType(v string)`

SetConnectionType sets ConnectionType field to given value.

### HasConnectionType

`func (o *AzureTargetDetails) HasConnectionType() bool`

HasConnectionType returns a boolean if a field has been set.

### GetCustomFields

`func (o *AzureTargetDetails) GetCustomFields() map[string]string`

GetCustomFields returns the CustomFields field if non-nil, zero value otherwise.

### GetCustomFieldsOk

`func (o *AzureTargetDetails) GetCustomFieldsOk() (*map[string]string, bool)`

GetCustomFieldsOk returns a tuple with the CustomFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomFields

`func (o *AzureTargetDetails) SetCustomFields(v map[string]string)`

SetCustomFields sets CustomFields field to given value.

### HasCustomFields

`func (o *AzureTargetDetails) HasCustomFields() bool`

HasCustomFields returns a boolean if a field has been set.

### GetExpirationDate

`func (o *AzureTargetDetails) GetExpirationDate() time.Time`

GetExpirationDate returns the ExpirationDate field if non-nil, zero value otherwise.

### GetExpirationDateOk

`func (o *AzureTargetDetails) GetExpirationDateOk() (*time.Time, bool)`

GetExpirationDateOk returns a tuple with the ExpirationDate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExpirationDate

`func (o *AzureTargetDetails) SetExpirationDate(v time.Time)`

SetExpirationDate sets ExpirationDate field to given value.

### HasExpirationDate

`func (o *AzureTargetDetails) HasExpirationDate() bool`

HasExpirationDate returns a boolean if a field has been set.

### GetGraceRotatedSecretKey

`func (o *AzureTargetDetails) GetGraceRotatedSecretKey() string`

GetGraceRotatedSecretKey returns the GraceRotatedSecretKey field if non-nil, zero value otherwise.

### GetGraceRotatedSecretKeyOk

`func (o *AzureTargetDetails) GetGraceRotatedSecretKeyOk() (*string, bool)`

GetGraceRotatedSecretKeyOk returns a tuple with the GraceRotatedSecretKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGraceRotatedSecretKey

`func (o *AzureTargetDetails) SetGraceRotatedSecretKey(v string)`

SetGraceRotatedSecretKey sets GraceRotatedSecretKey field to given value.

### HasGraceRotatedSecretKey

`func (o *AzureTargetDetails) HasGraceRotatedSecretKey() bool`

HasGraceRotatedSecretKey returns a boolean if a field has been set.

### GetUseGwCloudIdentity

`func (o *AzureTargetDetails) GetUseGwCloudIdentity() bool`

GetUseGwCloudIdentity returns the UseGwCloudIdentity field if non-nil, zero value otherwise.

### GetUseGwCloudIdentityOk

`func (o *AzureTargetDetails) GetUseGwCloudIdentityOk() (*bool, bool)`

GetUseGwCloudIdentityOk returns a tuple with the UseGwCloudIdentity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseGwCloudIdentity

`func (o *AzureTargetDetails) SetUseGwCloudIdentity(v bool)`

SetUseGwCloudIdentity sets UseGwCloudIdentity field to given value.

### HasUseGwCloudIdentity

`func (o *AzureTargetDetails) HasUseGwCloudIdentity() bool`

HasUseGwCloudIdentity returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


