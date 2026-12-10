# LdapTargetDetails

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CustomFields** | Pointer to **map[string]string** |  | [optional] 
**ImplementationType** | Pointer to **string** |  | [optional] 
**LdapAudience** | Pointer to **string** |  | [optional] 
**LdapBindDn** | Pointer to **string** |  | [optional] 
**LdapBindPassword** | Pointer to **string** |  | [optional] 
**LdapCertificate** | Pointer to **string** |  | [optional] 
**LdapTokenExpiration** | Pointer to **string** |  | [optional] 
**LdapUrl** | Pointer to **string** |  | [optional] 
**LdapUsername** | Pointer to **string** |  | [optional] 

## Methods

### NewLdapTargetDetails

`func NewLdapTargetDetails() *LdapTargetDetails`

NewLdapTargetDetails instantiates a new LdapTargetDetails object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewLdapTargetDetailsWithDefaults

`func NewLdapTargetDetailsWithDefaults() *LdapTargetDetails`

NewLdapTargetDetailsWithDefaults instantiates a new LdapTargetDetails object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCustomFields

`func (o *LdapTargetDetails) GetCustomFields() map[string]string`

GetCustomFields returns the CustomFields field if non-nil, zero value otherwise.

### GetCustomFieldsOk

`func (o *LdapTargetDetails) GetCustomFieldsOk() (*map[string]string, bool)`

GetCustomFieldsOk returns a tuple with the CustomFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomFields

`func (o *LdapTargetDetails) SetCustomFields(v map[string]string)`

SetCustomFields sets CustomFields field to given value.

### HasCustomFields

`func (o *LdapTargetDetails) HasCustomFields() bool`

HasCustomFields returns a boolean if a field has been set.

### GetImplementationType

`func (o *LdapTargetDetails) GetImplementationType() string`

GetImplementationType returns the ImplementationType field if non-nil, zero value otherwise.

### GetImplementationTypeOk

`func (o *LdapTargetDetails) GetImplementationTypeOk() (*string, bool)`

GetImplementationTypeOk returns a tuple with the ImplementationType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetImplementationType

`func (o *LdapTargetDetails) SetImplementationType(v string)`

SetImplementationType sets ImplementationType field to given value.

### HasImplementationType

`func (o *LdapTargetDetails) HasImplementationType() bool`

HasImplementationType returns a boolean if a field has been set.

### GetLdapAudience

`func (o *LdapTargetDetails) GetLdapAudience() string`

GetLdapAudience returns the LdapAudience field if non-nil, zero value otherwise.

### GetLdapAudienceOk

`func (o *LdapTargetDetails) GetLdapAudienceOk() (*string, bool)`

GetLdapAudienceOk returns a tuple with the LdapAudience field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLdapAudience

`func (o *LdapTargetDetails) SetLdapAudience(v string)`

SetLdapAudience sets LdapAudience field to given value.

### HasLdapAudience

`func (o *LdapTargetDetails) HasLdapAudience() bool`

HasLdapAudience returns a boolean if a field has been set.

### GetLdapBindDn

`func (o *LdapTargetDetails) GetLdapBindDn() string`

GetLdapBindDn returns the LdapBindDn field if non-nil, zero value otherwise.

### GetLdapBindDnOk

`func (o *LdapTargetDetails) GetLdapBindDnOk() (*string, bool)`

GetLdapBindDnOk returns a tuple with the LdapBindDn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLdapBindDn

`func (o *LdapTargetDetails) SetLdapBindDn(v string)`

SetLdapBindDn sets LdapBindDn field to given value.

### HasLdapBindDn

`func (o *LdapTargetDetails) HasLdapBindDn() bool`

HasLdapBindDn returns a boolean if a field has been set.

### GetLdapBindPassword

`func (o *LdapTargetDetails) GetLdapBindPassword() string`

GetLdapBindPassword returns the LdapBindPassword field if non-nil, zero value otherwise.

### GetLdapBindPasswordOk

`func (o *LdapTargetDetails) GetLdapBindPasswordOk() (*string, bool)`

GetLdapBindPasswordOk returns a tuple with the LdapBindPassword field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLdapBindPassword

`func (o *LdapTargetDetails) SetLdapBindPassword(v string)`

SetLdapBindPassword sets LdapBindPassword field to given value.

### HasLdapBindPassword

`func (o *LdapTargetDetails) HasLdapBindPassword() bool`

HasLdapBindPassword returns a boolean if a field has been set.

### GetLdapCertificate

`func (o *LdapTargetDetails) GetLdapCertificate() string`

GetLdapCertificate returns the LdapCertificate field if non-nil, zero value otherwise.

### GetLdapCertificateOk

`func (o *LdapTargetDetails) GetLdapCertificateOk() (*string, bool)`

GetLdapCertificateOk returns a tuple with the LdapCertificate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLdapCertificate

`func (o *LdapTargetDetails) SetLdapCertificate(v string)`

SetLdapCertificate sets LdapCertificate field to given value.

### HasLdapCertificate

`func (o *LdapTargetDetails) HasLdapCertificate() bool`

HasLdapCertificate returns a boolean if a field has been set.

### GetLdapTokenExpiration

`func (o *LdapTargetDetails) GetLdapTokenExpiration() string`

GetLdapTokenExpiration returns the LdapTokenExpiration field if non-nil, zero value otherwise.

### GetLdapTokenExpirationOk

`func (o *LdapTargetDetails) GetLdapTokenExpirationOk() (*string, bool)`

GetLdapTokenExpirationOk returns a tuple with the LdapTokenExpiration field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLdapTokenExpiration

`func (o *LdapTargetDetails) SetLdapTokenExpiration(v string)`

SetLdapTokenExpiration sets LdapTokenExpiration field to given value.

### HasLdapTokenExpiration

`func (o *LdapTargetDetails) HasLdapTokenExpiration() bool`

HasLdapTokenExpiration returns a boolean if a field has been set.

### GetLdapUrl

`func (o *LdapTargetDetails) GetLdapUrl() string`

GetLdapUrl returns the LdapUrl field if non-nil, zero value otherwise.

### GetLdapUrlOk

`func (o *LdapTargetDetails) GetLdapUrlOk() (*string, bool)`

GetLdapUrlOk returns a tuple with the LdapUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLdapUrl

`func (o *LdapTargetDetails) SetLdapUrl(v string)`

SetLdapUrl sets LdapUrl field to given value.

### HasLdapUrl

`func (o *LdapTargetDetails) HasLdapUrl() bool`

HasLdapUrl returns a boolean if a field has been set.

### GetLdapUsername

`func (o *LdapTargetDetails) GetLdapUsername() string`

GetLdapUsername returns the LdapUsername field if non-nil, zero value otherwise.

### GetLdapUsernameOk

`func (o *LdapTargetDetails) GetLdapUsernameOk() (*string, bool)`

GetLdapUsernameOk returns a tuple with the LdapUsername field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLdapUsername

`func (o *LdapTargetDetails) SetLdapUsername(v string)`

SetLdapUsername sets LdapUsername field to given value.

### HasLdapUsername

`func (o *LdapTargetDetails) HasLdapUsername() bool`

HasLdapUsername returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


