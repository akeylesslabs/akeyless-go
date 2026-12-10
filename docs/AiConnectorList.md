# AiConnectorList

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AutoPagination** | Pointer to **string** | Retrieve all items using pagination, when disabled retrieving only first 1000 items | [optional] [default to "enabled"]
**Filter** | Pointer to **string** | Filter by item name or part of it | [optional] 
**Json** | Pointer to **bool** | Set output format to JSON | [optional] [default to false]
**PaginationToken** | Pointer to **string** | Next page reference | [optional] 
**Path** | Pointer to **string** | Path to folder | [optional] 
**Tag** | Pointer to **string** | Filter by item tag | [optional] 
**Token** | Pointer to **string** | Authentication token (see &#x60;/auth&#x60; and &#x60;/configure&#x60;) | [optional] 
**UidToken** | Pointer to **string** | The universal identity token, Required only for universal_identity authentication | [optional] 

## Methods

### NewAiConnectorList

`func NewAiConnectorList() *AiConnectorList`

NewAiConnectorList instantiates a new AiConnectorList object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAiConnectorListWithDefaults

`func NewAiConnectorListWithDefaults() *AiConnectorList`

NewAiConnectorListWithDefaults instantiates a new AiConnectorList object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAutoPagination

`func (o *AiConnectorList) GetAutoPagination() string`

GetAutoPagination returns the AutoPagination field if non-nil, zero value otherwise.

### GetAutoPaginationOk

`func (o *AiConnectorList) GetAutoPaginationOk() (*string, bool)`

GetAutoPaginationOk returns a tuple with the AutoPagination field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAutoPagination

`func (o *AiConnectorList) SetAutoPagination(v string)`

SetAutoPagination sets AutoPagination field to given value.

### HasAutoPagination

`func (o *AiConnectorList) HasAutoPagination() bool`

HasAutoPagination returns a boolean if a field has been set.

### GetFilter

`func (o *AiConnectorList) GetFilter() string`

GetFilter returns the Filter field if non-nil, zero value otherwise.

### GetFilterOk

`func (o *AiConnectorList) GetFilterOk() (*string, bool)`

GetFilterOk returns a tuple with the Filter field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFilter

`func (o *AiConnectorList) SetFilter(v string)`

SetFilter sets Filter field to given value.

### HasFilter

`func (o *AiConnectorList) HasFilter() bool`

HasFilter returns a boolean if a field has been set.

### GetJson

`func (o *AiConnectorList) GetJson() bool`

GetJson returns the Json field if non-nil, zero value otherwise.

### GetJsonOk

`func (o *AiConnectorList) GetJsonOk() (*bool, bool)`

GetJsonOk returns a tuple with the Json field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetJson

`func (o *AiConnectorList) SetJson(v bool)`

SetJson sets Json field to given value.

### HasJson

`func (o *AiConnectorList) HasJson() bool`

HasJson returns a boolean if a field has been set.

### GetPaginationToken

`func (o *AiConnectorList) GetPaginationToken() string`

GetPaginationToken returns the PaginationToken field if non-nil, zero value otherwise.

### GetPaginationTokenOk

`func (o *AiConnectorList) GetPaginationTokenOk() (*string, bool)`

GetPaginationTokenOk returns a tuple with the PaginationToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPaginationToken

`func (o *AiConnectorList) SetPaginationToken(v string)`

SetPaginationToken sets PaginationToken field to given value.

### HasPaginationToken

`func (o *AiConnectorList) HasPaginationToken() bool`

HasPaginationToken returns a boolean if a field has been set.

### GetPath

`func (o *AiConnectorList) GetPath() string`

GetPath returns the Path field if non-nil, zero value otherwise.

### GetPathOk

`func (o *AiConnectorList) GetPathOk() (*string, bool)`

GetPathOk returns a tuple with the Path field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPath

`func (o *AiConnectorList) SetPath(v string)`

SetPath sets Path field to given value.

### HasPath

`func (o *AiConnectorList) HasPath() bool`

HasPath returns a boolean if a field has been set.

### GetTag

`func (o *AiConnectorList) GetTag() string`

GetTag returns the Tag field if non-nil, zero value otherwise.

### GetTagOk

`func (o *AiConnectorList) GetTagOk() (*string, bool)`

GetTagOk returns a tuple with the Tag field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTag

`func (o *AiConnectorList) SetTag(v string)`

SetTag sets Tag field to given value.

### HasTag

`func (o *AiConnectorList) HasTag() bool`

HasTag returns a boolean if a field has been set.

### GetToken

`func (o *AiConnectorList) GetToken() string`

GetToken returns the Token field if non-nil, zero value otherwise.

### GetTokenOk

`func (o *AiConnectorList) GetTokenOk() (*string, bool)`

GetTokenOk returns a tuple with the Token field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetToken

`func (o *AiConnectorList) SetToken(v string)`

SetToken sets Token field to given value.

### HasToken

`func (o *AiConnectorList) HasToken() bool`

HasToken returns a boolean if a field has been set.

### GetUidToken

`func (o *AiConnectorList) GetUidToken() string`

GetUidToken returns the UidToken field if non-nil, zero value otherwise.

### GetUidTokenOk

`func (o *AiConnectorList) GetUidTokenOk() (*string, bool)`

GetUidTokenOk returns a tuple with the UidToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUidToken

`func (o *AiConnectorList) SetUidToken(v string)`

SetUidToken sets UidToken field to given value.

### HasUidToken

`func (o *AiConnectorList) HasUidToken() bool`

HasUidToken returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


