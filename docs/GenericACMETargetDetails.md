# GenericACMETargetDetails

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AccountKeyPem** | Pointer to **string** | ACME Account Private Key (PEM-encoded) Generated and stored by the gateway on first certificate issuance Stored encrypted, required for certificate operations and revocation | [optional] 
**AccountUrl** | Pointer to **string** | ACME Account URL (returned after registration with the ACME server) Used to retrieve existing account instead of re-registering | [optional] 
**AcmeUrl** | Pointer to **string** | ACME directory URL (https only) Required, cannot be updated | [optional] 
**CaCertificate** | Pointer to **string** | PEM CA certificate(s) used to verify the ACME server. When set, it replaces the system trust store Optional | [optional] 
**ChallengeType** | Pointer to **string** | ACMEChallengeType defines ACME challenge type for Let&#39;s Encrypt | [optional] 
**DnsPropagationWait** | Pointer to **int64** | A Duration represents the elapsed time between two instants as an int64 nanosecond count. The representation limits the largest representable duration to approximately 290 years. | [optional] 
**DnsResolvers** | Pointer to **[]string** | Custom recursive DNS resolvers (ip:port) for propagation checks. | [optional] 
**DnsSkipPrecheck** | Pointer to **bool** | Skip authoritative nameserver propagation pre-check. | [optional] 
**DnsTargetName** | Pointer to **string** | Name of DNS target (transient field - not stored in DB) Used by CLI to pass DNS target name to SDK for creating target_object_assoc Retrieved from target_object_assoc when reading target Required when ChallengeType is \&quot;dns\&quot; | [optional] 
**DnsTargetType** | Pointer to **string** |  | [optional] 
**DnsTimeout** | Pointer to **int64** | A Duration represents the elapsed time between two instants as an int64 nanosecond count. The representation limits the largest representable duration to approximately 290 years. | [optional] 
**DnsZone** | Pointer to **string** | Cloudflare zone identifier Required when DNSTargetType is Cloudflare | [optional] 
**EabHmacKey** | Pointer to **string** | External Account Binding HMAC key (base64url) Required with challenge none until the ACME account is registered on first issuance Cleared once the gateway stores the ACME account | [optional] 
**EabKeyId** | Pointer to **string** | External Account Binding key identifier Required with challenge none until the ACME account is registered on first issuance Cleared once the gateway stores the ACME account | [optional] 
**Email** | Pointer to **string** | Email address for ACME account registration Required | [optional] 
**ExpectedAccount** | Pointer to **string** | Request-only, never stored: the account fingerprint that these details were read with, set by a client that saves them whole from an earlier copy (the Console, through the Gateway). The SDK sends it to UAM as the ACMETargetExpectedAccountAttr attribute and removes it before the details are encrypted. Nil when the client did not read the details first; empty means no account was stored. | [optional] 
**GcpProject** | Pointer to **string** | GCP Cloud DNS: Project ID Optional - can be derived from service account | [optional] 
**HostedZone** | Pointer to **string** | AWS Route53: Hosted zone ID Required when DNSTargetType is AWS | [optional] 
**ResourceGroup** | Pointer to **string** | Azure DNS: Resource group name Required when DNSTargetType is Azure | [optional] 

## Methods

### NewGenericACMETargetDetails

`func NewGenericACMETargetDetails() *GenericACMETargetDetails`

NewGenericACMETargetDetails instantiates a new GenericACMETargetDetails object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGenericACMETargetDetailsWithDefaults

`func NewGenericACMETargetDetailsWithDefaults() *GenericACMETargetDetails`

NewGenericACMETargetDetailsWithDefaults instantiates a new GenericACMETargetDetails object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAccountKeyPem

`func (o *GenericACMETargetDetails) GetAccountKeyPem() string`

GetAccountKeyPem returns the AccountKeyPem field if non-nil, zero value otherwise.

### GetAccountKeyPemOk

`func (o *GenericACMETargetDetails) GetAccountKeyPemOk() (*string, bool)`

GetAccountKeyPemOk returns a tuple with the AccountKeyPem field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountKeyPem

`func (o *GenericACMETargetDetails) SetAccountKeyPem(v string)`

SetAccountKeyPem sets AccountKeyPem field to given value.

### HasAccountKeyPem

`func (o *GenericACMETargetDetails) HasAccountKeyPem() bool`

HasAccountKeyPem returns a boolean if a field has been set.

### GetAccountUrl

`func (o *GenericACMETargetDetails) GetAccountUrl() string`

GetAccountUrl returns the AccountUrl field if non-nil, zero value otherwise.

### GetAccountUrlOk

`func (o *GenericACMETargetDetails) GetAccountUrlOk() (*string, bool)`

GetAccountUrlOk returns a tuple with the AccountUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountUrl

`func (o *GenericACMETargetDetails) SetAccountUrl(v string)`

SetAccountUrl sets AccountUrl field to given value.

### HasAccountUrl

`func (o *GenericACMETargetDetails) HasAccountUrl() bool`

HasAccountUrl returns a boolean if a field has been set.

### GetAcmeUrl

`func (o *GenericACMETargetDetails) GetAcmeUrl() string`

GetAcmeUrl returns the AcmeUrl field if non-nil, zero value otherwise.

### GetAcmeUrlOk

`func (o *GenericACMETargetDetails) GetAcmeUrlOk() (*string, bool)`

GetAcmeUrlOk returns a tuple with the AcmeUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAcmeUrl

`func (o *GenericACMETargetDetails) SetAcmeUrl(v string)`

SetAcmeUrl sets AcmeUrl field to given value.

### HasAcmeUrl

`func (o *GenericACMETargetDetails) HasAcmeUrl() bool`

HasAcmeUrl returns a boolean if a field has been set.

### GetCaCertificate

`func (o *GenericACMETargetDetails) GetCaCertificate() string`

GetCaCertificate returns the CaCertificate field if non-nil, zero value otherwise.

### GetCaCertificateOk

`func (o *GenericACMETargetDetails) GetCaCertificateOk() (*string, bool)`

GetCaCertificateOk returns a tuple with the CaCertificate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCaCertificate

`func (o *GenericACMETargetDetails) SetCaCertificate(v string)`

SetCaCertificate sets CaCertificate field to given value.

### HasCaCertificate

`func (o *GenericACMETargetDetails) HasCaCertificate() bool`

HasCaCertificate returns a boolean if a field has been set.

### GetChallengeType

`func (o *GenericACMETargetDetails) GetChallengeType() string`

GetChallengeType returns the ChallengeType field if non-nil, zero value otherwise.

### GetChallengeTypeOk

`func (o *GenericACMETargetDetails) GetChallengeTypeOk() (*string, bool)`

GetChallengeTypeOk returns a tuple with the ChallengeType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChallengeType

`func (o *GenericACMETargetDetails) SetChallengeType(v string)`

SetChallengeType sets ChallengeType field to given value.

### HasChallengeType

`func (o *GenericACMETargetDetails) HasChallengeType() bool`

HasChallengeType returns a boolean if a field has been set.

### GetDnsPropagationWait

`func (o *GenericACMETargetDetails) GetDnsPropagationWait() int64`

GetDnsPropagationWait returns the DnsPropagationWait field if non-nil, zero value otherwise.

### GetDnsPropagationWaitOk

`func (o *GenericACMETargetDetails) GetDnsPropagationWaitOk() (*int64, bool)`

GetDnsPropagationWaitOk returns a tuple with the DnsPropagationWait field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDnsPropagationWait

`func (o *GenericACMETargetDetails) SetDnsPropagationWait(v int64)`

SetDnsPropagationWait sets DnsPropagationWait field to given value.

### HasDnsPropagationWait

`func (o *GenericACMETargetDetails) HasDnsPropagationWait() bool`

HasDnsPropagationWait returns a boolean if a field has been set.

### GetDnsResolvers

`func (o *GenericACMETargetDetails) GetDnsResolvers() []string`

GetDnsResolvers returns the DnsResolvers field if non-nil, zero value otherwise.

### GetDnsResolversOk

`func (o *GenericACMETargetDetails) GetDnsResolversOk() (*[]string, bool)`

GetDnsResolversOk returns a tuple with the DnsResolvers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDnsResolvers

`func (o *GenericACMETargetDetails) SetDnsResolvers(v []string)`

SetDnsResolvers sets DnsResolvers field to given value.

### HasDnsResolvers

`func (o *GenericACMETargetDetails) HasDnsResolvers() bool`

HasDnsResolvers returns a boolean if a field has been set.

### GetDnsSkipPrecheck

`func (o *GenericACMETargetDetails) GetDnsSkipPrecheck() bool`

GetDnsSkipPrecheck returns the DnsSkipPrecheck field if non-nil, zero value otherwise.

### GetDnsSkipPrecheckOk

`func (o *GenericACMETargetDetails) GetDnsSkipPrecheckOk() (*bool, bool)`

GetDnsSkipPrecheckOk returns a tuple with the DnsSkipPrecheck field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDnsSkipPrecheck

`func (o *GenericACMETargetDetails) SetDnsSkipPrecheck(v bool)`

SetDnsSkipPrecheck sets DnsSkipPrecheck field to given value.

### HasDnsSkipPrecheck

`func (o *GenericACMETargetDetails) HasDnsSkipPrecheck() bool`

HasDnsSkipPrecheck returns a boolean if a field has been set.

### GetDnsTargetName

`func (o *GenericACMETargetDetails) GetDnsTargetName() string`

GetDnsTargetName returns the DnsTargetName field if non-nil, zero value otherwise.

### GetDnsTargetNameOk

`func (o *GenericACMETargetDetails) GetDnsTargetNameOk() (*string, bool)`

GetDnsTargetNameOk returns a tuple with the DnsTargetName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDnsTargetName

`func (o *GenericACMETargetDetails) SetDnsTargetName(v string)`

SetDnsTargetName sets DnsTargetName field to given value.

### HasDnsTargetName

`func (o *GenericACMETargetDetails) HasDnsTargetName() bool`

HasDnsTargetName returns a boolean if a field has been set.

### GetDnsTargetType

`func (o *GenericACMETargetDetails) GetDnsTargetType() string`

GetDnsTargetType returns the DnsTargetType field if non-nil, zero value otherwise.

### GetDnsTargetTypeOk

`func (o *GenericACMETargetDetails) GetDnsTargetTypeOk() (*string, bool)`

GetDnsTargetTypeOk returns a tuple with the DnsTargetType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDnsTargetType

`func (o *GenericACMETargetDetails) SetDnsTargetType(v string)`

SetDnsTargetType sets DnsTargetType field to given value.

### HasDnsTargetType

`func (o *GenericACMETargetDetails) HasDnsTargetType() bool`

HasDnsTargetType returns a boolean if a field has been set.

### GetDnsTimeout

`func (o *GenericACMETargetDetails) GetDnsTimeout() int64`

GetDnsTimeout returns the DnsTimeout field if non-nil, zero value otherwise.

### GetDnsTimeoutOk

`func (o *GenericACMETargetDetails) GetDnsTimeoutOk() (*int64, bool)`

GetDnsTimeoutOk returns a tuple with the DnsTimeout field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDnsTimeout

`func (o *GenericACMETargetDetails) SetDnsTimeout(v int64)`

SetDnsTimeout sets DnsTimeout field to given value.

### HasDnsTimeout

`func (o *GenericACMETargetDetails) HasDnsTimeout() bool`

HasDnsTimeout returns a boolean if a field has been set.

### GetDnsZone

`func (o *GenericACMETargetDetails) GetDnsZone() string`

GetDnsZone returns the DnsZone field if non-nil, zero value otherwise.

### GetDnsZoneOk

`func (o *GenericACMETargetDetails) GetDnsZoneOk() (*string, bool)`

GetDnsZoneOk returns a tuple with the DnsZone field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDnsZone

`func (o *GenericACMETargetDetails) SetDnsZone(v string)`

SetDnsZone sets DnsZone field to given value.

### HasDnsZone

`func (o *GenericACMETargetDetails) HasDnsZone() bool`

HasDnsZone returns a boolean if a field has been set.

### GetEabHmacKey

`func (o *GenericACMETargetDetails) GetEabHmacKey() string`

GetEabHmacKey returns the EabHmacKey field if non-nil, zero value otherwise.

### GetEabHmacKeyOk

`func (o *GenericACMETargetDetails) GetEabHmacKeyOk() (*string, bool)`

GetEabHmacKeyOk returns a tuple with the EabHmacKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEabHmacKey

`func (o *GenericACMETargetDetails) SetEabHmacKey(v string)`

SetEabHmacKey sets EabHmacKey field to given value.

### HasEabHmacKey

`func (o *GenericACMETargetDetails) HasEabHmacKey() bool`

HasEabHmacKey returns a boolean if a field has been set.

### GetEabKeyId

`func (o *GenericACMETargetDetails) GetEabKeyId() string`

GetEabKeyId returns the EabKeyId field if non-nil, zero value otherwise.

### GetEabKeyIdOk

`func (o *GenericACMETargetDetails) GetEabKeyIdOk() (*string, bool)`

GetEabKeyIdOk returns a tuple with the EabKeyId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEabKeyId

`func (o *GenericACMETargetDetails) SetEabKeyId(v string)`

SetEabKeyId sets EabKeyId field to given value.

### HasEabKeyId

`func (o *GenericACMETargetDetails) HasEabKeyId() bool`

HasEabKeyId returns a boolean if a field has been set.

### GetEmail

`func (o *GenericACMETargetDetails) GetEmail() string`

GetEmail returns the Email field if non-nil, zero value otherwise.

### GetEmailOk

`func (o *GenericACMETargetDetails) GetEmailOk() (*string, bool)`

GetEmailOk returns a tuple with the Email field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEmail

`func (o *GenericACMETargetDetails) SetEmail(v string)`

SetEmail sets Email field to given value.

### HasEmail

`func (o *GenericACMETargetDetails) HasEmail() bool`

HasEmail returns a boolean if a field has been set.

### GetExpectedAccount

`func (o *GenericACMETargetDetails) GetExpectedAccount() string`

GetExpectedAccount returns the ExpectedAccount field if non-nil, zero value otherwise.

### GetExpectedAccountOk

`func (o *GenericACMETargetDetails) GetExpectedAccountOk() (*string, bool)`

GetExpectedAccountOk returns a tuple with the ExpectedAccount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExpectedAccount

`func (o *GenericACMETargetDetails) SetExpectedAccount(v string)`

SetExpectedAccount sets ExpectedAccount field to given value.

### HasExpectedAccount

`func (o *GenericACMETargetDetails) HasExpectedAccount() bool`

HasExpectedAccount returns a boolean if a field has been set.

### GetGcpProject

`func (o *GenericACMETargetDetails) GetGcpProject() string`

GetGcpProject returns the GcpProject field if non-nil, zero value otherwise.

### GetGcpProjectOk

`func (o *GenericACMETargetDetails) GetGcpProjectOk() (*string, bool)`

GetGcpProjectOk returns a tuple with the GcpProject field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGcpProject

`func (o *GenericACMETargetDetails) SetGcpProject(v string)`

SetGcpProject sets GcpProject field to given value.

### HasGcpProject

`func (o *GenericACMETargetDetails) HasGcpProject() bool`

HasGcpProject returns a boolean if a field has been set.

### GetHostedZone

`func (o *GenericACMETargetDetails) GetHostedZone() string`

GetHostedZone returns the HostedZone field if non-nil, zero value otherwise.

### GetHostedZoneOk

`func (o *GenericACMETargetDetails) GetHostedZoneOk() (*string, bool)`

GetHostedZoneOk returns a tuple with the HostedZone field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHostedZone

`func (o *GenericACMETargetDetails) SetHostedZone(v string)`

SetHostedZone sets HostedZone field to given value.

### HasHostedZone

`func (o *GenericACMETargetDetails) HasHostedZone() bool`

HasHostedZone returns a boolean if a field has been set.

### GetResourceGroup

`func (o *GenericACMETargetDetails) GetResourceGroup() string`

GetResourceGroup returns the ResourceGroup field if non-nil, zero value otherwise.

### GetResourceGroupOk

`func (o *GenericACMETargetDetails) GetResourceGroupOk() (*string, bool)`

GetResourceGroupOk returns a tuple with the ResourceGroup field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResourceGroup

`func (o *GenericACMETargetDetails) SetResourceGroup(v string)`

SetResourceGroup sets ResourceGroup field to given value.

### HasResourceGroup

`func (o *GenericACMETargetDetails) HasResourceGroup() bool`

HasResourceGroup returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


