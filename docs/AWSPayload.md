# AWSPayload

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AwsTargetId** | Pointer to **int64** |  | [optional] 
**Key** | Pointer to **string** |  | [optional] 
**Region** | Pointer to **string** |  | [optional] 
**Secret** | Pointer to **string** |  | [optional] 
**SessionToken** | Pointer to **string** | SessionToken is filled only at run time, from the target; a request that sets it is refused | [optional] 

## Methods

### NewAWSPayload

`func NewAWSPayload() *AWSPayload`

NewAWSPayload instantiates a new AWSPayload object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAWSPayloadWithDefaults

`func NewAWSPayloadWithDefaults() *AWSPayload`

NewAWSPayloadWithDefaults instantiates a new AWSPayload object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAwsTargetId

`func (o *AWSPayload) GetAwsTargetId() int64`

GetAwsTargetId returns the AwsTargetId field if non-nil, zero value otherwise.

### GetAwsTargetIdOk

`func (o *AWSPayload) GetAwsTargetIdOk() (*int64, bool)`

GetAwsTargetIdOk returns a tuple with the AwsTargetId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAwsTargetId

`func (o *AWSPayload) SetAwsTargetId(v int64)`

SetAwsTargetId sets AwsTargetId field to given value.

### HasAwsTargetId

`func (o *AWSPayload) HasAwsTargetId() bool`

HasAwsTargetId returns a boolean if a field has been set.

### GetKey

`func (o *AWSPayload) GetKey() string`

GetKey returns the Key field if non-nil, zero value otherwise.

### GetKeyOk

`func (o *AWSPayload) GetKeyOk() (*string, bool)`

GetKeyOk returns a tuple with the Key field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKey

`func (o *AWSPayload) SetKey(v string)`

SetKey sets Key field to given value.

### HasKey

`func (o *AWSPayload) HasKey() bool`

HasKey returns a boolean if a field has been set.

### GetRegion

`func (o *AWSPayload) GetRegion() string`

GetRegion returns the Region field if non-nil, zero value otherwise.

### GetRegionOk

`func (o *AWSPayload) GetRegionOk() (*string, bool)`

GetRegionOk returns a tuple with the Region field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegion

`func (o *AWSPayload) SetRegion(v string)`

SetRegion sets Region field to given value.

### HasRegion

`func (o *AWSPayload) HasRegion() bool`

HasRegion returns a boolean if a field has been set.

### GetSecret

`func (o *AWSPayload) GetSecret() string`

GetSecret returns the Secret field if non-nil, zero value otherwise.

### GetSecretOk

`func (o *AWSPayload) GetSecretOk() (*string, bool)`

GetSecretOk returns a tuple with the Secret field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSecret

`func (o *AWSPayload) SetSecret(v string)`

SetSecret sets Secret field to given value.

### HasSecret

`func (o *AWSPayload) HasSecret() bool`

HasSecret returns a boolean if a field has been set.

### GetSessionToken

`func (o *AWSPayload) GetSessionToken() string`

GetSessionToken returns the SessionToken field if non-nil, zero value otherwise.

### GetSessionTokenOk

`func (o *AWSPayload) GetSessionTokenOk() (*string, bool)`

GetSessionTokenOk returns a tuple with the SessionToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSessionToken

`func (o *AWSPayload) SetSessionToken(v string)`

SetSessionToken sets SessionToken field to given value.

### HasSessionToken

`func (o *AWSPayload) HasSessionToken() bool`

HasSessionToken returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


