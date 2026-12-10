# AiConnectorRemove

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Json** | Pointer to **bool** | Set output format to JSON | [optional] [default to false]
**Name** | **string** | Name of the item to remove from the AI connectors | 
**Token** | Pointer to **string** | Authentication token (see &#x60;/auth&#x60; and &#x60;/configure&#x60;) | [optional] 
**UidToken** | Pointer to **string** | The universal identity token, Required only for universal_identity authentication | [optional] 

## Methods

### NewAiConnectorRemove

`func NewAiConnectorRemove(name string, ) *AiConnectorRemove`

NewAiConnectorRemove instantiates a new AiConnectorRemove object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAiConnectorRemoveWithDefaults

`func NewAiConnectorRemoveWithDefaults() *AiConnectorRemove`

NewAiConnectorRemoveWithDefaults instantiates a new AiConnectorRemove object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetJson

`func (o *AiConnectorRemove) GetJson() bool`

GetJson returns the Json field if non-nil, zero value otherwise.

### GetJsonOk

`func (o *AiConnectorRemove) GetJsonOk() (*bool, bool)`

GetJsonOk returns a tuple with the Json field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetJson

`func (o *AiConnectorRemove) SetJson(v bool)`

SetJson sets Json field to given value.

### HasJson

`func (o *AiConnectorRemove) HasJson() bool`

HasJson returns a boolean if a field has been set.

### GetName

`func (o *AiConnectorRemove) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *AiConnectorRemove) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *AiConnectorRemove) SetName(v string)`

SetName sets Name field to given value.


### GetToken

`func (o *AiConnectorRemove) GetToken() string`

GetToken returns the Token field if non-nil, zero value otherwise.

### GetTokenOk

`func (o *AiConnectorRemove) GetTokenOk() (*string, bool)`

GetTokenOk returns a tuple with the Token field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetToken

`func (o *AiConnectorRemove) SetToken(v string)`

SetToken sets Token field to given value.

### HasToken

`func (o *AiConnectorRemove) HasToken() bool`

HasToken returns a boolean if a field has been set.

### GetUidToken

`func (o *AiConnectorRemove) GetUidToken() string`

GetUidToken returns the UidToken field if non-nil, zero value otherwise.

### GetUidTokenOk

`func (o *AiConnectorRemove) GetUidTokenOk() (*string, bool)`

GetUidTokenOk returns a tuple with the UidToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUidToken

`func (o *AiConnectorRemove) SetUidToken(v string)`

SetUidToken sets UidToken field to given value.

### HasUidToken

`func (o *AiConnectorRemove) HasUidToken() bool`

HasUidToken returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


