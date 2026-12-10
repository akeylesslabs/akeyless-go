# OracleStandbyDetails

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**FailoverTimeout** | Pointer to **int64** | Connection timeout in seconds (1-60) applied to each host attempt, defaults to 3 when empty | [optional] 
**Host** | Pointer to **string** | Standby DB hostname, required in Primary + Standby mode | [optional] 
**Port** | Pointer to **string** | Standby DB port, defaults to the primary port when empty | [optional] 
**ServiceName** | Pointer to **string** | Standby service name, defaults to the primary service name when empty | [optional] 

## Methods

### NewOracleStandbyDetails

`func NewOracleStandbyDetails() *OracleStandbyDetails`

NewOracleStandbyDetails instantiates a new OracleStandbyDetails object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewOracleStandbyDetailsWithDefaults

`func NewOracleStandbyDetailsWithDefaults() *OracleStandbyDetails`

NewOracleStandbyDetailsWithDefaults instantiates a new OracleStandbyDetails object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetFailoverTimeout

`func (o *OracleStandbyDetails) GetFailoverTimeout() int64`

GetFailoverTimeout returns the FailoverTimeout field if non-nil, zero value otherwise.

### GetFailoverTimeoutOk

`func (o *OracleStandbyDetails) GetFailoverTimeoutOk() (*int64, bool)`

GetFailoverTimeoutOk returns a tuple with the FailoverTimeout field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFailoverTimeout

`func (o *OracleStandbyDetails) SetFailoverTimeout(v int64)`

SetFailoverTimeout sets FailoverTimeout field to given value.

### HasFailoverTimeout

`func (o *OracleStandbyDetails) HasFailoverTimeout() bool`

HasFailoverTimeout returns a boolean if a field has been set.

### GetHost

`func (o *OracleStandbyDetails) GetHost() string`

GetHost returns the Host field if non-nil, zero value otherwise.

### GetHostOk

`func (o *OracleStandbyDetails) GetHostOk() (*string, bool)`

GetHostOk returns a tuple with the Host field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHost

`func (o *OracleStandbyDetails) SetHost(v string)`

SetHost sets Host field to given value.

### HasHost

`func (o *OracleStandbyDetails) HasHost() bool`

HasHost returns a boolean if a field has been set.

### GetPort

`func (o *OracleStandbyDetails) GetPort() string`

GetPort returns the Port field if non-nil, zero value otherwise.

### GetPortOk

`func (o *OracleStandbyDetails) GetPortOk() (*string, bool)`

GetPortOk returns a tuple with the Port field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPort

`func (o *OracleStandbyDetails) SetPort(v string)`

SetPort sets Port field to given value.

### HasPort

`func (o *OracleStandbyDetails) HasPort() bool`

HasPort returns a boolean if a field has been set.

### GetServiceName

`func (o *OracleStandbyDetails) GetServiceName() string`

GetServiceName returns the ServiceName field if non-nil, zero value otherwise.

### GetServiceNameOk

`func (o *OracleStandbyDetails) GetServiceNameOk() (*string, bool)`

GetServiceNameOk returns a tuple with the ServiceName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServiceName

`func (o *OracleStandbyDetails) SetServiceName(v string)`

SetServiceName sets ServiceName field to given value.

### HasServiceName

`func (o *OracleStandbyDetails) HasServiceName() bool`

HasServiceName returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


