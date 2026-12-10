# TargetCreateGenericACME

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AcmeCaCertificate** | Pointer to **string** | Base64-encoded PEM CA certificate(s) used to verify a private or self-hosted ACME server. When set, it replaces the system trust store | [optional] 
**AcmeChallenge** | Pointer to **string** | ACME challenge type. Options: [dns/http/none] | [optional] [default to "dns"]
**AcmeUrl** | **string** | ACME directory URL (https) | 
**DeleteProtection** | Pointer to **string** | Protection from accidental deletion of this object [true/false] | [optional] 
**Description** | Pointer to **string** | Description of the object | [optional] 
**DnsPropagationWait** | Pointer to **string** | Fixed wait after TXT publish (e.g. 30s, 2m). If omitted with pre-check on, no extra sleep (polling only). If omitted with --dns-skip-precheck, gateway uses 30s. DNS challenge only | [optional] 
**DnsResolvers** | Pointer to **[]string** | Custom DNS resolvers (ip:port) for DNS-01. Repeat for multiple. If omitted, Lego uses /etc/resolv.conf or Google Public DNS. DNS challenge only | [optional] 
**DnsSkipPrecheck** | Pointer to **bool** | Skip DNS TXT pre-check before CA validation. If --dns-propagation-wait is omitted and this flag is set, gateway waits 30s before CA validation. DNS challenge only | [optional] 
**DnsTargetCreds** | Pointer to **string** | Name of existing cloud target for DNS credentials. Required when challenge type is dns. Supported providers: AWS, Azure, GCP, Cloudflare, custom-dns | [optional] 
**DnsTimeout** | Pointer to **string** | Per-query DNS lookup timeout during pre-check (e.g. 10s), not total poll time. If omitted with pre-check on, Lego library default applies (10s per query on Linux). Ignored when --dns-skip-precheck is set. DNS challenge only | [optional] 
**DnsZone** | Pointer to **string** | Cloudflare DNS zone identifier. Required when DNS credentials target is Cloudflare | [optional] 
**EabHmacKey** | Pointer to **string** | External Account Binding HMAC key (base64url) | [optional] 
**EabKeyId** | Pointer to **string** | External Account Binding key identifier | [optional] 
**Email** | **string** | Email address for ACME account registration | 
**GcpProject** | Pointer to **string** | GCP Cloud DNS project ID. Optional and can be derived from service account | [optional] 
**HostedZone** | Pointer to **string** | AWS Route53 hosted zone ID. Required when DNS credentials target is AWS | [optional] 
**Json** | Pointer to **bool** | Set output format to JSON | [optional] [default to false]
**Key** | Pointer to **string** | The name of a key that used to encrypt the target secret value (if empty, the account default protectionKey key will be used) | [optional] 
**LockOnRead** | Pointer to **string** | Lock this secret after each successful value read | [optional] 
**LockTtl** | Pointer to **string** | Lock TTL in minutes | [optional] 
**MaxVersions** | Pointer to **string** | Set the maximum number of versions, limited by the account settings defaults. | [optional] 
**Name** | **string** | Target name | 
**ResourceGroup** | Pointer to **string** | Azure resource group name. Required when DNS credentials target is Azure | [optional] 
**RotateOnUnlock** | Pointer to **string** | Rotate this secret after it is unlocked | [optional] 
**Token** | Pointer to **string** | Authentication token (see &#x60;/auth&#x60; and &#x60;/configure&#x60;) | [optional] 
**UidToken** | Pointer to **string** | The universal identity token, Required only for universal_identity authentication | [optional] 

## Methods

### NewTargetCreateGenericACME

`func NewTargetCreateGenericACME(acmeUrl string, email string, name string, ) *TargetCreateGenericACME`

NewTargetCreateGenericACME instantiates a new TargetCreateGenericACME object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewTargetCreateGenericACMEWithDefaults

`func NewTargetCreateGenericACMEWithDefaults() *TargetCreateGenericACME`

NewTargetCreateGenericACMEWithDefaults instantiates a new TargetCreateGenericACME object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAcmeCaCertificate

`func (o *TargetCreateGenericACME) GetAcmeCaCertificate() string`

GetAcmeCaCertificate returns the AcmeCaCertificate field if non-nil, zero value otherwise.

### GetAcmeCaCertificateOk

`func (o *TargetCreateGenericACME) GetAcmeCaCertificateOk() (*string, bool)`

GetAcmeCaCertificateOk returns a tuple with the AcmeCaCertificate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAcmeCaCertificate

`func (o *TargetCreateGenericACME) SetAcmeCaCertificate(v string)`

SetAcmeCaCertificate sets AcmeCaCertificate field to given value.

### HasAcmeCaCertificate

`func (o *TargetCreateGenericACME) HasAcmeCaCertificate() bool`

HasAcmeCaCertificate returns a boolean if a field has been set.

### GetAcmeChallenge

`func (o *TargetCreateGenericACME) GetAcmeChallenge() string`

GetAcmeChallenge returns the AcmeChallenge field if non-nil, zero value otherwise.

### GetAcmeChallengeOk

`func (o *TargetCreateGenericACME) GetAcmeChallengeOk() (*string, bool)`

GetAcmeChallengeOk returns a tuple with the AcmeChallenge field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAcmeChallenge

`func (o *TargetCreateGenericACME) SetAcmeChallenge(v string)`

SetAcmeChallenge sets AcmeChallenge field to given value.

### HasAcmeChallenge

`func (o *TargetCreateGenericACME) HasAcmeChallenge() bool`

HasAcmeChallenge returns a boolean if a field has been set.

### GetAcmeUrl

`func (o *TargetCreateGenericACME) GetAcmeUrl() string`

GetAcmeUrl returns the AcmeUrl field if non-nil, zero value otherwise.

### GetAcmeUrlOk

`func (o *TargetCreateGenericACME) GetAcmeUrlOk() (*string, bool)`

GetAcmeUrlOk returns a tuple with the AcmeUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAcmeUrl

`func (o *TargetCreateGenericACME) SetAcmeUrl(v string)`

SetAcmeUrl sets AcmeUrl field to given value.


### GetDeleteProtection

`func (o *TargetCreateGenericACME) GetDeleteProtection() string`

GetDeleteProtection returns the DeleteProtection field if non-nil, zero value otherwise.

### GetDeleteProtectionOk

`func (o *TargetCreateGenericACME) GetDeleteProtectionOk() (*string, bool)`

GetDeleteProtectionOk returns a tuple with the DeleteProtection field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeleteProtection

`func (o *TargetCreateGenericACME) SetDeleteProtection(v string)`

SetDeleteProtection sets DeleteProtection field to given value.

### HasDeleteProtection

`func (o *TargetCreateGenericACME) HasDeleteProtection() bool`

HasDeleteProtection returns a boolean if a field has been set.

### GetDescription

`func (o *TargetCreateGenericACME) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *TargetCreateGenericACME) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *TargetCreateGenericACME) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *TargetCreateGenericACME) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetDnsPropagationWait

`func (o *TargetCreateGenericACME) GetDnsPropagationWait() string`

GetDnsPropagationWait returns the DnsPropagationWait field if non-nil, zero value otherwise.

### GetDnsPropagationWaitOk

`func (o *TargetCreateGenericACME) GetDnsPropagationWaitOk() (*string, bool)`

GetDnsPropagationWaitOk returns a tuple with the DnsPropagationWait field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDnsPropagationWait

`func (o *TargetCreateGenericACME) SetDnsPropagationWait(v string)`

SetDnsPropagationWait sets DnsPropagationWait field to given value.

### HasDnsPropagationWait

`func (o *TargetCreateGenericACME) HasDnsPropagationWait() bool`

HasDnsPropagationWait returns a boolean if a field has been set.

### GetDnsResolvers

`func (o *TargetCreateGenericACME) GetDnsResolvers() []string`

GetDnsResolvers returns the DnsResolvers field if non-nil, zero value otherwise.

### GetDnsResolversOk

`func (o *TargetCreateGenericACME) GetDnsResolversOk() (*[]string, bool)`

GetDnsResolversOk returns a tuple with the DnsResolvers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDnsResolvers

`func (o *TargetCreateGenericACME) SetDnsResolvers(v []string)`

SetDnsResolvers sets DnsResolvers field to given value.

### HasDnsResolvers

`func (o *TargetCreateGenericACME) HasDnsResolvers() bool`

HasDnsResolvers returns a boolean if a field has been set.

### GetDnsSkipPrecheck

`func (o *TargetCreateGenericACME) GetDnsSkipPrecheck() bool`

GetDnsSkipPrecheck returns the DnsSkipPrecheck field if non-nil, zero value otherwise.

### GetDnsSkipPrecheckOk

`func (o *TargetCreateGenericACME) GetDnsSkipPrecheckOk() (*bool, bool)`

GetDnsSkipPrecheckOk returns a tuple with the DnsSkipPrecheck field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDnsSkipPrecheck

`func (o *TargetCreateGenericACME) SetDnsSkipPrecheck(v bool)`

SetDnsSkipPrecheck sets DnsSkipPrecheck field to given value.

### HasDnsSkipPrecheck

`func (o *TargetCreateGenericACME) HasDnsSkipPrecheck() bool`

HasDnsSkipPrecheck returns a boolean if a field has been set.

### GetDnsTargetCreds

`func (o *TargetCreateGenericACME) GetDnsTargetCreds() string`

GetDnsTargetCreds returns the DnsTargetCreds field if non-nil, zero value otherwise.

### GetDnsTargetCredsOk

`func (o *TargetCreateGenericACME) GetDnsTargetCredsOk() (*string, bool)`

GetDnsTargetCredsOk returns a tuple with the DnsTargetCreds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDnsTargetCreds

`func (o *TargetCreateGenericACME) SetDnsTargetCreds(v string)`

SetDnsTargetCreds sets DnsTargetCreds field to given value.

### HasDnsTargetCreds

`func (o *TargetCreateGenericACME) HasDnsTargetCreds() bool`

HasDnsTargetCreds returns a boolean if a field has been set.

### GetDnsTimeout

`func (o *TargetCreateGenericACME) GetDnsTimeout() string`

GetDnsTimeout returns the DnsTimeout field if non-nil, zero value otherwise.

### GetDnsTimeoutOk

`func (o *TargetCreateGenericACME) GetDnsTimeoutOk() (*string, bool)`

GetDnsTimeoutOk returns a tuple with the DnsTimeout field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDnsTimeout

`func (o *TargetCreateGenericACME) SetDnsTimeout(v string)`

SetDnsTimeout sets DnsTimeout field to given value.

### HasDnsTimeout

`func (o *TargetCreateGenericACME) HasDnsTimeout() bool`

HasDnsTimeout returns a boolean if a field has been set.

### GetDnsZone

`func (o *TargetCreateGenericACME) GetDnsZone() string`

GetDnsZone returns the DnsZone field if non-nil, zero value otherwise.

### GetDnsZoneOk

`func (o *TargetCreateGenericACME) GetDnsZoneOk() (*string, bool)`

GetDnsZoneOk returns a tuple with the DnsZone field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDnsZone

`func (o *TargetCreateGenericACME) SetDnsZone(v string)`

SetDnsZone sets DnsZone field to given value.

### HasDnsZone

`func (o *TargetCreateGenericACME) HasDnsZone() bool`

HasDnsZone returns a boolean if a field has been set.

### GetEabHmacKey

`func (o *TargetCreateGenericACME) GetEabHmacKey() string`

GetEabHmacKey returns the EabHmacKey field if non-nil, zero value otherwise.

### GetEabHmacKeyOk

`func (o *TargetCreateGenericACME) GetEabHmacKeyOk() (*string, bool)`

GetEabHmacKeyOk returns a tuple with the EabHmacKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEabHmacKey

`func (o *TargetCreateGenericACME) SetEabHmacKey(v string)`

SetEabHmacKey sets EabHmacKey field to given value.

### HasEabHmacKey

`func (o *TargetCreateGenericACME) HasEabHmacKey() bool`

HasEabHmacKey returns a boolean if a field has been set.

### GetEabKeyId

`func (o *TargetCreateGenericACME) GetEabKeyId() string`

GetEabKeyId returns the EabKeyId field if non-nil, zero value otherwise.

### GetEabKeyIdOk

`func (o *TargetCreateGenericACME) GetEabKeyIdOk() (*string, bool)`

GetEabKeyIdOk returns a tuple with the EabKeyId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEabKeyId

`func (o *TargetCreateGenericACME) SetEabKeyId(v string)`

SetEabKeyId sets EabKeyId field to given value.

### HasEabKeyId

`func (o *TargetCreateGenericACME) HasEabKeyId() bool`

HasEabKeyId returns a boolean if a field has been set.

### GetEmail

`func (o *TargetCreateGenericACME) GetEmail() string`

GetEmail returns the Email field if non-nil, zero value otherwise.

### GetEmailOk

`func (o *TargetCreateGenericACME) GetEmailOk() (*string, bool)`

GetEmailOk returns a tuple with the Email field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEmail

`func (o *TargetCreateGenericACME) SetEmail(v string)`

SetEmail sets Email field to given value.


### GetGcpProject

`func (o *TargetCreateGenericACME) GetGcpProject() string`

GetGcpProject returns the GcpProject field if non-nil, zero value otherwise.

### GetGcpProjectOk

`func (o *TargetCreateGenericACME) GetGcpProjectOk() (*string, bool)`

GetGcpProjectOk returns a tuple with the GcpProject field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGcpProject

`func (o *TargetCreateGenericACME) SetGcpProject(v string)`

SetGcpProject sets GcpProject field to given value.

### HasGcpProject

`func (o *TargetCreateGenericACME) HasGcpProject() bool`

HasGcpProject returns a boolean if a field has been set.

### GetHostedZone

`func (o *TargetCreateGenericACME) GetHostedZone() string`

GetHostedZone returns the HostedZone field if non-nil, zero value otherwise.

### GetHostedZoneOk

`func (o *TargetCreateGenericACME) GetHostedZoneOk() (*string, bool)`

GetHostedZoneOk returns a tuple with the HostedZone field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHostedZone

`func (o *TargetCreateGenericACME) SetHostedZone(v string)`

SetHostedZone sets HostedZone field to given value.

### HasHostedZone

`func (o *TargetCreateGenericACME) HasHostedZone() bool`

HasHostedZone returns a boolean if a field has been set.

### GetJson

`func (o *TargetCreateGenericACME) GetJson() bool`

GetJson returns the Json field if non-nil, zero value otherwise.

### GetJsonOk

`func (o *TargetCreateGenericACME) GetJsonOk() (*bool, bool)`

GetJsonOk returns a tuple with the Json field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetJson

`func (o *TargetCreateGenericACME) SetJson(v bool)`

SetJson sets Json field to given value.

### HasJson

`func (o *TargetCreateGenericACME) HasJson() bool`

HasJson returns a boolean if a field has been set.

### GetKey

`func (o *TargetCreateGenericACME) GetKey() string`

GetKey returns the Key field if non-nil, zero value otherwise.

### GetKeyOk

`func (o *TargetCreateGenericACME) GetKeyOk() (*string, bool)`

GetKeyOk returns a tuple with the Key field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKey

`func (o *TargetCreateGenericACME) SetKey(v string)`

SetKey sets Key field to given value.

### HasKey

`func (o *TargetCreateGenericACME) HasKey() bool`

HasKey returns a boolean if a field has been set.

### GetLockOnRead

`func (o *TargetCreateGenericACME) GetLockOnRead() string`

GetLockOnRead returns the LockOnRead field if non-nil, zero value otherwise.

### GetLockOnReadOk

`func (o *TargetCreateGenericACME) GetLockOnReadOk() (*string, bool)`

GetLockOnReadOk returns a tuple with the LockOnRead field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLockOnRead

`func (o *TargetCreateGenericACME) SetLockOnRead(v string)`

SetLockOnRead sets LockOnRead field to given value.

### HasLockOnRead

`func (o *TargetCreateGenericACME) HasLockOnRead() bool`

HasLockOnRead returns a boolean if a field has been set.

### GetLockTtl

`func (o *TargetCreateGenericACME) GetLockTtl() string`

GetLockTtl returns the LockTtl field if non-nil, zero value otherwise.

### GetLockTtlOk

`func (o *TargetCreateGenericACME) GetLockTtlOk() (*string, bool)`

GetLockTtlOk returns a tuple with the LockTtl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLockTtl

`func (o *TargetCreateGenericACME) SetLockTtl(v string)`

SetLockTtl sets LockTtl field to given value.

### HasLockTtl

`func (o *TargetCreateGenericACME) HasLockTtl() bool`

HasLockTtl returns a boolean if a field has been set.

### GetMaxVersions

`func (o *TargetCreateGenericACME) GetMaxVersions() string`

GetMaxVersions returns the MaxVersions field if non-nil, zero value otherwise.

### GetMaxVersionsOk

`func (o *TargetCreateGenericACME) GetMaxVersionsOk() (*string, bool)`

GetMaxVersionsOk returns a tuple with the MaxVersions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaxVersions

`func (o *TargetCreateGenericACME) SetMaxVersions(v string)`

SetMaxVersions sets MaxVersions field to given value.

### HasMaxVersions

`func (o *TargetCreateGenericACME) HasMaxVersions() bool`

HasMaxVersions returns a boolean if a field has been set.

### GetName

`func (o *TargetCreateGenericACME) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *TargetCreateGenericACME) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *TargetCreateGenericACME) SetName(v string)`

SetName sets Name field to given value.


### GetResourceGroup

`func (o *TargetCreateGenericACME) GetResourceGroup() string`

GetResourceGroup returns the ResourceGroup field if non-nil, zero value otherwise.

### GetResourceGroupOk

`func (o *TargetCreateGenericACME) GetResourceGroupOk() (*string, bool)`

GetResourceGroupOk returns a tuple with the ResourceGroup field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResourceGroup

`func (o *TargetCreateGenericACME) SetResourceGroup(v string)`

SetResourceGroup sets ResourceGroup field to given value.

### HasResourceGroup

`func (o *TargetCreateGenericACME) HasResourceGroup() bool`

HasResourceGroup returns a boolean if a field has been set.

### GetRotateOnUnlock

`func (o *TargetCreateGenericACME) GetRotateOnUnlock() string`

GetRotateOnUnlock returns the RotateOnUnlock field if non-nil, zero value otherwise.

### GetRotateOnUnlockOk

`func (o *TargetCreateGenericACME) GetRotateOnUnlockOk() (*string, bool)`

GetRotateOnUnlockOk returns a tuple with the RotateOnUnlock field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRotateOnUnlock

`func (o *TargetCreateGenericACME) SetRotateOnUnlock(v string)`

SetRotateOnUnlock sets RotateOnUnlock field to given value.

### HasRotateOnUnlock

`func (o *TargetCreateGenericACME) HasRotateOnUnlock() bool`

HasRotateOnUnlock returns a boolean if a field has been set.

### GetToken

`func (o *TargetCreateGenericACME) GetToken() string`

GetToken returns the Token field if non-nil, zero value otherwise.

### GetTokenOk

`func (o *TargetCreateGenericACME) GetTokenOk() (*string, bool)`

GetTokenOk returns a tuple with the Token field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetToken

`func (o *TargetCreateGenericACME) SetToken(v string)`

SetToken sets Token field to given value.

### HasToken

`func (o *TargetCreateGenericACME) HasToken() bool`

HasToken returns a boolean if a field has been set.

### GetUidToken

`func (o *TargetCreateGenericACME) GetUidToken() string`

GetUidToken returns the UidToken field if non-nil, zero value otherwise.

### GetUidTokenOk

`func (o *TargetCreateGenericACME) GetUidTokenOk() (*string, bool)`

GetUidTokenOk returns a tuple with the UidToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUidToken

`func (o *TargetCreateGenericACME) SetUidToken(v string)`

SetUidToken sets UidToken field to given value.

### HasUidToken

`func (o *TargetCreateGenericACME) HasUidToken() bool`

HasUidToken returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


