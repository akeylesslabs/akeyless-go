# AiConnectorAdd

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AraAllowedHost** | Pointer to **[]string** |  | [optional] 
**AraAllowedTarget** | Pointer to **[]string** |  | [optional] 
**AraEnabled** | Pointer to **NullableBool** | Enable or disable Agentic Runtime Authority rule enforcement for this item. When false, user-defined input/output rules are stored but not enforced; the base security validation still runs.  AraEnabled is tri-state (nil/true/false), not a plain bool: it self-encodes its wire value (see akl.OptionalBool) so an explicit false survives the curl-proxy relay instead of being dropped like a default-false bool flag. | [optional] 
**AraHostProvider** | Pointer to **string** |  | [optional] 
**EnableAgenticRuntimeAuthority** | Pointer to **NullableBool** | EnableAra is the documented spelling of AraEnabled. Both set the same field; --ara-enabled shipped first and stays as an undocumented alias so existing scripts and the Terraform provider keep working. | [optional] 
**EnableAiQuorum** | Pointer to **NullableBool** | Turns on AI Quorum checks for this item. | [optional] 
**InputRule** | Pointer to **[]string** | Agentic input rule in name&#x3D;...,rule&#x3D;... format (e.g. name&#x3D;rule1,rule&#x3D;Sanitize input) | [optional] 
**Json** | Pointer to **bool** | Set output format to JSON | [optional] [default to false]
**Name** | **string** | Name of the item to add as an AI connector | 
**OutputRule** | Pointer to **[]string** | Agentic output rule in name&#x3D;...,rule&#x3D;... format (e.g. name&#x3D;rule1,rule&#x3D;Mask secrets) | [optional] 
**Token** | Pointer to **string** | Authentication token (see &#x60;/auth&#x60; and &#x60;/configure&#x60;) | [optional] 
**UidToken** | Pointer to **string** | The universal identity token, Required only for universal_identity authentication | [optional] 

## Methods

### NewAiConnectorAdd

`func NewAiConnectorAdd(name string, ) *AiConnectorAdd`

NewAiConnectorAdd instantiates a new AiConnectorAdd object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAiConnectorAddWithDefaults

`func NewAiConnectorAddWithDefaults() *AiConnectorAdd`

NewAiConnectorAddWithDefaults instantiates a new AiConnectorAdd object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAraAllowedHost

`func (o *AiConnectorAdd) GetAraAllowedHost() []string`

GetAraAllowedHost returns the AraAllowedHost field if non-nil, zero value otherwise.

### GetAraAllowedHostOk

`func (o *AiConnectorAdd) GetAraAllowedHostOk() (*[]string, bool)`

GetAraAllowedHostOk returns a tuple with the AraAllowedHost field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAraAllowedHost

`func (o *AiConnectorAdd) SetAraAllowedHost(v []string)`

SetAraAllowedHost sets AraAllowedHost field to given value.

### HasAraAllowedHost

`func (o *AiConnectorAdd) HasAraAllowedHost() bool`

HasAraAllowedHost returns a boolean if a field has been set.

### GetAraAllowedTarget

`func (o *AiConnectorAdd) GetAraAllowedTarget() []string`

GetAraAllowedTarget returns the AraAllowedTarget field if non-nil, zero value otherwise.

### GetAraAllowedTargetOk

`func (o *AiConnectorAdd) GetAraAllowedTargetOk() (*[]string, bool)`

GetAraAllowedTargetOk returns a tuple with the AraAllowedTarget field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAraAllowedTarget

`func (o *AiConnectorAdd) SetAraAllowedTarget(v []string)`

SetAraAllowedTarget sets AraAllowedTarget field to given value.

### HasAraAllowedTarget

`func (o *AiConnectorAdd) HasAraAllowedTarget() bool`

HasAraAllowedTarget returns a boolean if a field has been set.

### GetAraEnabled

`func (o *AiConnectorAdd) GetAraEnabled() bool`

GetAraEnabled returns the AraEnabled field if non-nil, zero value otherwise.

### GetAraEnabledOk

`func (o *AiConnectorAdd) GetAraEnabledOk() (*bool, bool)`

GetAraEnabledOk returns a tuple with the AraEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAraEnabled

`func (o *AiConnectorAdd) SetAraEnabled(v bool)`

SetAraEnabled sets AraEnabled field to given value.

### HasAraEnabled

`func (o *AiConnectorAdd) HasAraEnabled() bool`

HasAraEnabled returns a boolean if a field has been set.

### SetAraEnabledNil

`func (o *AiConnectorAdd) SetAraEnabledNil(b bool)`

 SetAraEnabledNil sets the value for AraEnabled to be an explicit nil

### UnsetAraEnabled
`func (o *AiConnectorAdd) UnsetAraEnabled()`

UnsetAraEnabled ensures that no value is present for AraEnabled, not even an explicit nil
### GetAraHostProvider

`func (o *AiConnectorAdd) GetAraHostProvider() string`

GetAraHostProvider returns the AraHostProvider field if non-nil, zero value otherwise.

### GetAraHostProviderOk

`func (o *AiConnectorAdd) GetAraHostProviderOk() (*string, bool)`

GetAraHostProviderOk returns a tuple with the AraHostProvider field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAraHostProvider

`func (o *AiConnectorAdd) SetAraHostProvider(v string)`

SetAraHostProvider sets AraHostProvider field to given value.

### HasAraHostProvider

`func (o *AiConnectorAdd) HasAraHostProvider() bool`

HasAraHostProvider returns a boolean if a field has been set.

### GetEnableAgenticRuntimeAuthority

`func (o *AiConnectorAdd) GetEnableAgenticRuntimeAuthority() bool`

GetEnableAgenticRuntimeAuthority returns the EnableAgenticRuntimeAuthority field if non-nil, zero value otherwise.

### GetEnableAgenticRuntimeAuthorityOk

`func (o *AiConnectorAdd) GetEnableAgenticRuntimeAuthorityOk() (*bool, bool)`

GetEnableAgenticRuntimeAuthorityOk returns a tuple with the EnableAgenticRuntimeAuthority field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnableAgenticRuntimeAuthority

`func (o *AiConnectorAdd) SetEnableAgenticRuntimeAuthority(v bool)`

SetEnableAgenticRuntimeAuthority sets EnableAgenticRuntimeAuthority field to given value.

### HasEnableAgenticRuntimeAuthority

`func (o *AiConnectorAdd) HasEnableAgenticRuntimeAuthority() bool`

HasEnableAgenticRuntimeAuthority returns a boolean if a field has been set.

### SetEnableAgenticRuntimeAuthorityNil

`func (o *AiConnectorAdd) SetEnableAgenticRuntimeAuthorityNil(b bool)`

 SetEnableAgenticRuntimeAuthorityNil sets the value for EnableAgenticRuntimeAuthority to be an explicit nil

### UnsetEnableAgenticRuntimeAuthority
`func (o *AiConnectorAdd) UnsetEnableAgenticRuntimeAuthority()`

UnsetEnableAgenticRuntimeAuthority ensures that no value is present for EnableAgenticRuntimeAuthority, not even an explicit nil
### GetEnableAiQuorum

`func (o *AiConnectorAdd) GetEnableAiQuorum() bool`

GetEnableAiQuorum returns the EnableAiQuorum field if non-nil, zero value otherwise.

### GetEnableAiQuorumOk

`func (o *AiConnectorAdd) GetEnableAiQuorumOk() (*bool, bool)`

GetEnableAiQuorumOk returns a tuple with the EnableAiQuorum field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnableAiQuorum

`func (o *AiConnectorAdd) SetEnableAiQuorum(v bool)`

SetEnableAiQuorum sets EnableAiQuorum field to given value.

### HasEnableAiQuorum

`func (o *AiConnectorAdd) HasEnableAiQuorum() bool`

HasEnableAiQuorum returns a boolean if a field has been set.

### SetEnableAiQuorumNil

`func (o *AiConnectorAdd) SetEnableAiQuorumNil(b bool)`

 SetEnableAiQuorumNil sets the value for EnableAiQuorum to be an explicit nil

### UnsetEnableAiQuorum
`func (o *AiConnectorAdd) UnsetEnableAiQuorum()`

UnsetEnableAiQuorum ensures that no value is present for EnableAiQuorum, not even an explicit nil
### GetInputRule

`func (o *AiConnectorAdd) GetInputRule() []string`

GetInputRule returns the InputRule field if non-nil, zero value otherwise.

### GetInputRuleOk

`func (o *AiConnectorAdd) GetInputRuleOk() (*[]string, bool)`

GetInputRuleOk returns a tuple with the InputRule field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInputRule

`func (o *AiConnectorAdd) SetInputRule(v []string)`

SetInputRule sets InputRule field to given value.

### HasInputRule

`func (o *AiConnectorAdd) HasInputRule() bool`

HasInputRule returns a boolean if a field has been set.

### GetJson

`func (o *AiConnectorAdd) GetJson() bool`

GetJson returns the Json field if non-nil, zero value otherwise.

### GetJsonOk

`func (o *AiConnectorAdd) GetJsonOk() (*bool, bool)`

GetJsonOk returns a tuple with the Json field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetJson

`func (o *AiConnectorAdd) SetJson(v bool)`

SetJson sets Json field to given value.

### HasJson

`func (o *AiConnectorAdd) HasJson() bool`

HasJson returns a boolean if a field has been set.

### GetName

`func (o *AiConnectorAdd) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *AiConnectorAdd) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *AiConnectorAdd) SetName(v string)`

SetName sets Name field to given value.


### GetOutputRule

`func (o *AiConnectorAdd) GetOutputRule() []string`

GetOutputRule returns the OutputRule field if non-nil, zero value otherwise.

### GetOutputRuleOk

`func (o *AiConnectorAdd) GetOutputRuleOk() (*[]string, bool)`

GetOutputRuleOk returns a tuple with the OutputRule field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOutputRule

`func (o *AiConnectorAdd) SetOutputRule(v []string)`

SetOutputRule sets OutputRule field to given value.

### HasOutputRule

`func (o *AiConnectorAdd) HasOutputRule() bool`

HasOutputRule returns a boolean if a field has been set.

### GetToken

`func (o *AiConnectorAdd) GetToken() string`

GetToken returns the Token field if non-nil, zero value otherwise.

### GetTokenOk

`func (o *AiConnectorAdd) GetTokenOk() (*string, bool)`

GetTokenOk returns a tuple with the Token field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetToken

`func (o *AiConnectorAdd) SetToken(v string)`

SetToken sets Token field to given value.

### HasToken

`func (o *AiConnectorAdd) HasToken() bool`

HasToken returns a boolean if a field has been set.

### GetUidToken

`func (o *AiConnectorAdd) GetUidToken() string`

GetUidToken returns the UidToken field if non-nil, zero value otherwise.

### GetUidTokenOk

`func (o *AiConnectorAdd) GetUidTokenOk() (*string, bool)`

GetUidTokenOk returns a tuple with the UidToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUidToken

`func (o *AiConnectorAdd) SetUidToken(v string)`

SetUidToken sets UidToken field to given value.

### HasUidToken

`func (o *AiConnectorAdd) HasUidToken() bool`

HasUidToken returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


