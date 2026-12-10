# ListItemsOutput

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**HasNext** | Pointer to **bool** |  | [optional] 
**Items** | Pointer to [**[]Item**](Item.md) |  | [optional] 
**KeyDetailsIncluded** | Pointer to **bool** | KeyDetailsIncluded is set when WithKeyDetails was asked for and served; a server without the option leaves it false. | [optional] 
**KeyDetailsPartial** | Pointer to **bool** | KeyDetailsPartial is set when the key details of some keys of this page could not be read: those keys are listed without them. | [optional] 
**NextPage** | Pointer to **string** |  | [optional] 
**ProtectionKeyNamesPartial** | Pointer to **bool** | ProtectionKeyNamesPartial is set when WithProtectionKeyName was asked for and the protection keys of some secrets of this page could not be read: those secrets are listed without the name. | [optional] 

## Methods

### NewListItemsOutput

`func NewListItemsOutput() *ListItemsOutput`

NewListItemsOutput instantiates a new ListItemsOutput object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListItemsOutputWithDefaults

`func NewListItemsOutputWithDefaults() *ListItemsOutput`

NewListItemsOutputWithDefaults instantiates a new ListItemsOutput object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetHasNext

`func (o *ListItemsOutput) GetHasNext() bool`

GetHasNext returns the HasNext field if non-nil, zero value otherwise.

### GetHasNextOk

`func (o *ListItemsOutput) GetHasNextOk() (*bool, bool)`

GetHasNextOk returns a tuple with the HasNext field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHasNext

`func (o *ListItemsOutput) SetHasNext(v bool)`

SetHasNext sets HasNext field to given value.

### HasHasNext

`func (o *ListItemsOutput) HasHasNext() bool`

HasHasNext returns a boolean if a field has been set.

### GetItems

`func (o *ListItemsOutput) GetItems() []Item`

GetItems returns the Items field if non-nil, zero value otherwise.

### GetItemsOk

`func (o *ListItemsOutput) GetItemsOk() (*[]Item, bool)`

GetItemsOk returns a tuple with the Items field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetItems

`func (o *ListItemsOutput) SetItems(v []Item)`

SetItems sets Items field to given value.

### HasItems

`func (o *ListItemsOutput) HasItems() bool`

HasItems returns a boolean if a field has been set.

### GetKeyDetailsIncluded

`func (o *ListItemsOutput) GetKeyDetailsIncluded() bool`

GetKeyDetailsIncluded returns the KeyDetailsIncluded field if non-nil, zero value otherwise.

### GetKeyDetailsIncludedOk

`func (o *ListItemsOutput) GetKeyDetailsIncludedOk() (*bool, bool)`

GetKeyDetailsIncludedOk returns a tuple with the KeyDetailsIncluded field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKeyDetailsIncluded

`func (o *ListItemsOutput) SetKeyDetailsIncluded(v bool)`

SetKeyDetailsIncluded sets KeyDetailsIncluded field to given value.

### HasKeyDetailsIncluded

`func (o *ListItemsOutput) HasKeyDetailsIncluded() bool`

HasKeyDetailsIncluded returns a boolean if a field has been set.

### GetKeyDetailsPartial

`func (o *ListItemsOutput) GetKeyDetailsPartial() bool`

GetKeyDetailsPartial returns the KeyDetailsPartial field if non-nil, zero value otherwise.

### GetKeyDetailsPartialOk

`func (o *ListItemsOutput) GetKeyDetailsPartialOk() (*bool, bool)`

GetKeyDetailsPartialOk returns a tuple with the KeyDetailsPartial field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKeyDetailsPartial

`func (o *ListItemsOutput) SetKeyDetailsPartial(v bool)`

SetKeyDetailsPartial sets KeyDetailsPartial field to given value.

### HasKeyDetailsPartial

`func (o *ListItemsOutput) HasKeyDetailsPartial() bool`

HasKeyDetailsPartial returns a boolean if a field has been set.

### GetNextPage

`func (o *ListItemsOutput) GetNextPage() string`

GetNextPage returns the NextPage field if non-nil, zero value otherwise.

### GetNextPageOk

`func (o *ListItemsOutput) GetNextPageOk() (*string, bool)`

GetNextPageOk returns a tuple with the NextPage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNextPage

`func (o *ListItemsOutput) SetNextPage(v string)`

SetNextPage sets NextPage field to given value.

### HasNextPage

`func (o *ListItemsOutput) HasNextPage() bool`

HasNextPage returns a boolean if a field has been set.

### GetProtectionKeyNamesPartial

`func (o *ListItemsOutput) GetProtectionKeyNamesPartial() bool`

GetProtectionKeyNamesPartial returns the ProtectionKeyNamesPartial field if non-nil, zero value otherwise.

### GetProtectionKeyNamesPartialOk

`func (o *ListItemsOutput) GetProtectionKeyNamesPartialOk() (*bool, bool)`

GetProtectionKeyNamesPartialOk returns a tuple with the ProtectionKeyNamesPartial field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProtectionKeyNamesPartial

`func (o *ListItemsOutput) SetProtectionKeyNamesPartial(v bool)`

SetProtectionKeyNamesPartial sets ProtectionKeyNamesPartial field to given value.

### HasProtectionKeyNamesPartial

`func (o *ListItemsOutput) HasProtectionKeyNamesPartial() bool`

HasProtectionKeyNamesPartial returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


