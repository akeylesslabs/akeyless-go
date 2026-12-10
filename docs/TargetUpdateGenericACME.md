# TargetUpdateGenericACME

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AcmeCaCertificate** | Pointer to **string** | Base64-encoded PEM CA certificate(s) used to verify a private or self-hosted ACME server. When set, it replaces the system trust store | [optional] 
**AcmeChallenge** | Pointer to **string** | ACME challenge type. Options: [dns/http/none] | [optional] 
**AcmeUrl** | Pointer to **string** | ACME directory URL (https). Cannot be updated: when given it must equal the stored value | [optional] 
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
**Email** | Pointer to **string** | Email address for ACME account registration | [optional] 
**GcpProject** | Pointer to **string** | GCP Cloud DNS project ID. Optional and can be derived from service account | [optional] 
**HostedZone** | Pointer to **string** | AWS Route53 hosted zone ID. Required when DNS credentials target is AWS | [optional] 
**Json** | Pointer to **bool** | Set output format to JSON | [optional] [default to false]
**KeepPrevVersion** | Pointer to **string** | Whether to keep previous version [true/false]. If not set, use default according to account settings | [optional] 
**Key** | Pointer to **string** | The name of a key that used to encrypt the target secret value (if empty, the account default protectionKey key will be used) | [optional] 
**LockOnRead** | Pointer to **string** | Lock this secret after each successful value read | [optional] 
**LockTtl** | Pointer to **string** | Lock TTL in minutes | [optional] 
**MaxVersions** | Pointer to **string** | Set the maximum number of versions, limited by the account settings defaults. | [optional] 
**Name** | **string** | Target name | 
**NewName** | Pointer to **string** | New target name | [optional] 
**ResourceGroup** | Pointer to **string** | Azure resource group name. Required when DNS credentials target is Azure | [optional] 
**RotateOnUnlock** | Pointer to **string** | Rotate this secret after it is unlocked | [optional] 
**Token** | Pointer to **string** | Authentication token (see &#x60;/auth&#x60; and &#x60;/configure&#x60;) | [optional] 
**UidToken** | Pointer to **string** | The universal identity token, Required only for universal_identity authentication | [optional] 

## Methods

### NewTargetUpdateGenericACME

`func NewTargetUpdateGenericACME(name string, ) *TargetUpdateGenericACME`

NewTargetUpdateGenericACME instantiates a new TargetUpdateGenericACME object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewTargetUpdateGenericACMEWithDefaults

`func NewTargetUpdateGenericACMEWithDefaults() *TargetUpdateGenericACME`

NewTargetUpdateGenericACMEWithDefaults instantiates a new TargetUpdateGenericACME object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAcmeCaCertificate

`func (o *TargetUpdateGenericACME) GetAcmeCaCertificate() string`

GetAcmeCaCertificate returns the AcmeCaCertificate field if non-nil, zero value otherwise.

### GetAcmeCaCertificateOk

`func (o *TargetUpdateGenericACME) GetAcmeCaCertificateOk() (*string, bool)`

GetAcmeCaCertificateOk returns a tuple with the AcmeCaCertificate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAcmeCaCertificate

`func (o *TargetUpdateGenericACME) SetAcmeCaCertificate(v string)`

SetAcmeCaCertificate sets AcmeCaCertificate field to given value.

### HasAcmeCaCertificate

`func (o *TargetUpdateGenericACME) HasAcmeCaCertificate() bool`

HasAcmeCaCertificate returns a boolean if a field has been set.

### GetAcmeChallenge

`func (o *TargetUpdateGenericACME) GetAcmeChallenge() string`

GetAcmeChallenge returns the AcmeChallenge field if non-nil, zero value otherwise.

### GetAcmeChallengeOk

`func (o *TargetUpdateGenericACME) GetAcmeChallengeOk() (*string, bool)`

GetAcmeChallengeOk returns a tuple with the AcmeChallenge field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAcmeChallenge

`func (o *TargetUpdateGenericACME) SetAcmeChallenge(v string)`

SetAcmeChallenge sets AcmeChallenge field to given value.

### HasAcmeChallenge

`func (o *TargetUpdateGenericACME) HasAcmeChallenge() bool`

HasAcmeChallenge returns a boolean if a field has been set.

### GetAcmeUrl

`func (o *TargetUpdateGenericACME) GetAcmeUrl() string`

GetAcmeUrl returns the AcmeUrl field if non-nil, zero value otherwise.

### GetAcmeUrlOk

`func (o *TargetUpdateGenericACME) GetAcmeUrlOk() (*string, bool)`

GetAcmeUrlOk returns a tuple with the AcmeUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAcmeUrl

`func (o *TargetUpdateGenericACME) SetAcmeUrl(v string)`

SetAcmeUrl sets AcmeUrl field to given value.

### HasAcmeUrl

`func (o *TargetUpdateGenericACME) HasAcmeUrl() bool`

HasAcmeUrl returns a boolean if a field has been set.

### GetDeleteProtection

`func (o *TargetUpdateGenericACME) GetDeleteProtection() string`

GetDeleteProtection returns the DeleteProtection field if non-nil, zero value otherwise.

### GetDeleteProtectionOk

`func (o *TargetUpdateGenericACME) GetDeleteProtectionOk() (*string, bool)`

GetDeleteProtectionOk returns a tuple with the DeleteProtection field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeleteProtection

`func (o *TargetUpdateGenericACME) SetDeleteProtection(v string)`

SetDeleteProtection sets DeleteProtection field to given value.

### HasDeleteProtection

`func (o *TargetUpdateGenericACME) HasDeleteProtection() bool`

HasDeleteProtection returns a boolean if a field has been set.

### GetDescription

`func (o *TargetUpdateGenericACME) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *TargetUpdateGenericACME) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *TargetUpdateGenericACME) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *TargetUpdateGenericACME) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetDnsPropagationWait

`func (o *TargetUpdateGenericACME) GetDnsPropagationWait() string`

GetDnsPropagationWait returns the DnsPropagationWait field if non-nil, zero value otherwise.

### GetDnsPropagationWaitOk

`func (o *TargetUpdateGenericACME) GetDnsPropagationWaitOk() (*string, bool)`

GetDnsPropagationWaitOk returns a tuple with the DnsPropagationWait field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDnsPropagationWait

`func (o *TargetUpdateGenericACME) SetDnsPropagationWait(v string)`

SetDnsPropagationWait sets DnsPropagationWait field to given value.

### HasDnsPropagationWait

`func (o *TargetUpdateGenericACME) HasDnsPropagationWait() bool`

HasDnsPropagationWait returns a boolean if a field has been set.

### GetDnsResolvers

`func (o *TargetUpdateGenericACME) GetDnsResolvers() []string`

GetDnsResolvers returns the DnsResolvers field if non-nil, zero value otherwise.

### GetDnsResolversOk

`func (o *TargetUpdateGenericACME) GetDnsResolversOk() (*[]string, bool)`

GetDnsResolversOk returns a tuple with the DnsResolvers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDnsResolvers

`func (o *TargetUpdateGenericACME) SetDnsResolvers(v []string)`

SetDnsResolvers sets DnsResolvers field to given value.

### HasDnsResolvers

`func (o *TargetUpdateGenericACME) HasDnsResolvers() bool`

HasDnsResolvers returns a boolean if a field has been set.

### GetDnsSkipPrecheck

`func (o *TargetUpdateGenericACME) GetDnsSkipPrecheck() bool`

GetDnsSkipPrecheck returns the DnsSkipPrecheck field if non-nil, zero value otherwise.

### GetDnsSkipPrecheckOk

`func (o *TargetUpdateGenericACME) GetDnsSkipPrecheckOk() (*bool, bool)`

GetDnsSkipPrecheckOk returns a tuple with the DnsSkipPrecheck field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDnsSkipPrecheck

`func (o *TargetUpdateGenericACME) SetDnsSkipPrecheck(v bool)`

SetDnsSkipPrecheck sets DnsSkipPrecheck field to given value.

### HasDnsSkipPrecheck

`func (o *TargetUpdateGenericACME) HasDnsSkipPrecheck() bool`

HasDnsSkipPrecheck returns a boolean if a field has been set.

### GetDnsTargetCreds

`func (o *TargetUpdateGenericACME) GetDnsTargetCreds() string`

GetDnsTargetCreds returns the DnsTargetCreds field if non-nil, zero value otherwise.

### GetDnsTargetCredsOk

`func (o *TargetUpdateGenericACME) GetDnsTargetCredsOk() (*string, bool)`

GetDnsTargetCredsOk returns a tuple with the DnsTargetCreds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDnsTargetCreds

`func (o *TargetUpdateGenericACME) SetDnsTargetCreds(v string)`

SetDnsTargetCreds sets DnsTargetCreds field to given value.

### HasDnsTargetCreds

`func (o *TargetUpdateGenericACME) HasDnsTargetCreds() bool`

HasDnsTargetCreds returns a boolean if a field has been set.

### GetDnsTimeout

`func (o *TargetUpdateGenericACME) GetDnsTimeout() string`

GetDnsTimeout returns the DnsTimeout field if non-nil, zero value otherwise.

### GetDnsTimeoutOk

`func (o *TargetUpdateGenericACME) GetDnsTimeoutOk() (*string, bool)`

GetDnsTimeoutOk returns a tuple with the DnsTimeout field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDnsTimeout

`func (o *TargetUpdateGenericACME) SetDnsTimeout(v string)`

SetDnsTimeout sets DnsTimeout field to given value.

### HasDnsTimeout

`func (o *TargetUpdateGenericACME) HasDnsTimeout() bool`

HasDnsTimeout returns a boolean if a field has been set.

### GetDnsZone

`func (o *TargetUpdateGenericACME) GetDnsZone() string`

GetDnsZone returns the DnsZone field if non-nil, zero value otherwise.

### GetDnsZoneOk

`func (o *TargetUpdateGenericACME) GetDnsZoneOk() (*string, bool)`

GetDnsZoneOk returns a tuple with the DnsZone field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDnsZone

`func (o *TargetUpdateGenericACME) SetDnsZone(v string)`

SetDnsZone sets DnsZone field to given value.

### HasDnsZone

`func (o *TargetUpdateGenericACME) HasDnsZone() bool`

HasDnsZone returns a boolean if a field has been set.

### GetEabHmacKey

`func (o *TargetUpdateGenericACME) GetEabHmacKey() string`

GetEabHmacKey returns the EabHmacKey field if non-nil, zero value otherwise.

### GetEabHmacKeyOk

`func (o *TargetUpdateGenericACME) GetEabHmacKeyOk() (*string, bool)`

GetEabHmacKeyOk returns a tuple with the EabHmacKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEabHmacKey

`func (o *TargetUpdateGenericACME) SetEabHmacKey(v string)`

SetEabHmacKey sets EabHmacKey field to given value.

### HasEabHmacKey

`func (o *TargetUpdateGenericACME) HasEabHmacKey() bool`

HasEabHmacKey returns a boolean if a field has been set.

### GetEabKeyId

`func (o *TargetUpdateGenericACME) GetEabKeyId() string`

GetEabKeyId returns the EabKeyId field if non-nil, zero value otherwise.

### GetEabKeyIdOk

`func (o *TargetUpdateGenericACME) GetEabKeyIdOk() (*string, bool)`

GetEabKeyIdOk returns a tuple with the EabKeyId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEabKeyId

`func (o *TargetUpdateGenericACME) SetEabKeyId(v string)`

SetEabKeyId sets EabKeyId field to given value.

### HasEabKeyId

`func (o *TargetUpdateGenericACME) HasEabKeyId() bool`

HasEabKeyId returns a boolean if a field has been set.

### GetEmail

`func (o *TargetUpdateGenericACME) GetEmail() string`

GetEmail returns the Email field if non-nil, zero value otherwise.

### GetEmailOk

`func (o *TargetUpdateGenericACME) GetEmailOk() (*string, bool)`

GetEmailOk returns a tuple with the Email field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEmail

`func (o *TargetUpdateGenericACME) SetEmail(v string)`

SetEmail sets Email field to given value.

### HasEmail

`func (o *TargetUpdateGenericACME) HasEmail() bool`

HasEmail returns a boolean if a field has been set.

### GetGcpProject

`func (o *TargetUpdateGenericACME) GetGcpProject() string`

GetGcpProject returns the GcpProject field if non-nil, zero value otherwise.

### GetGcpProjectOk

`func (o *TargetUpdateGenericACME) GetGcpProjectOk() (*string, bool)`

GetGcpProjectOk returns a tuple with the GcpProject field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGcpProject

`func (o *TargetUpdateGenericACME) SetGcpProject(v string)`

SetGcpProject sets GcpProject field to given value.

### HasGcpProject

`func (o *TargetUpdateGenericACME) HasGcpProject() bool`

HasGcpProject returns a boolean if a field has been set.

### GetHostedZone

`func (o *TargetUpdateGenericACME) GetHostedZone() string`

GetHostedZone returns the HostedZone field if non-nil, zero value otherwise.

### GetHostedZoneOk

`func (o *TargetUpdateGenericACME) GetHostedZoneOk() (*string, bool)`

GetHostedZoneOk returns a tuple with the HostedZone field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHostedZone

`func (o *TargetUpdateGenericACME) SetHostedZone(v string)`

SetHostedZone sets HostedZone field to given value.

### HasHostedZone

`func (o *TargetUpdateGenericACME) HasHostedZone() bool`

HasHostedZone returns a boolean if a field has been set.

### GetJson

`func (o *TargetUpdateGenericACME) GetJson() bool`

GetJson returns the Json field if non-nil, zero value otherwise.

### GetJsonOk

`func (o *TargetUpdateGenericACME) GetJsonOk() (*bool, bool)`

GetJsonOk returns a tuple with the Json field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetJson

`func (o *TargetUpdateGenericACME) SetJson(v bool)`

SetJson sets Json field to given value.

### HasJson

`func (o *TargetUpdateGenericACME) HasJson() bool`

HasJson returns a boolean if a field has been set.

### GetKeepPrevVersion

`func (o *TargetUpdateGenericACME) GetKeepPrevVersion() string`

GetKeepPrevVersion returns the KeepPrevVersion field if non-nil, zero value otherwise.

### GetKeepPrevVersionOk

`func (o *TargetUpdateGenericACME) GetKeepPrevVersionOk() (*string, bool)`

GetKeepPrevVersionOk returns a tuple with the KeepPrevVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKeepPrevVersion

`func (o *TargetUpdateGenericACME) SetKeepPrevVersion(v string)`

SetKeepPrevVersion sets KeepPrevVersion field to given value.

### HasKeepPrevVersion

`func (o *TargetUpdateGenericACME) HasKeepPrevVersion() bool`

HasKeepPrevVersion returns a boolean if a field has been set.

### GetKey

`func (o *TargetUpdateGenericACME) GetKey() string`

GetKey returns the Key field if non-nil, zero value otherwise.

### GetKeyOk

`func (o *TargetUpdateGenericACME) GetKeyOk() (*string, bool)`

GetKeyOk returns a tuple with the Key field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKey

`func (o *TargetUpdateGenericACME) SetKey(v string)`

SetKey sets Key field to given value.

### HasKey

`func (o *TargetUpdateGenericACME) HasKey() bool`

HasKey returns a boolean if a field has been set.

### GetLockOnRead

`func (o *TargetUpdateGenericACME) GetLockOnRead() string`

GetLockOnRead returns the LockOnRead field if non-nil, zero value otherwise.

### GetLockOnReadOk

`func (o *TargetUpdateGenericACME) GetLockOnReadOk() (*string, bool)`

GetLockOnReadOk returns a tuple with the LockOnRead field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLockOnRead

`func (o *TargetUpdateGenericACME) SetLockOnRead(v string)`

SetLockOnRead sets LockOnRead field to given value.

### HasLockOnRead

`func (o *TargetUpdateGenericACME) HasLockOnRead() bool`

HasLockOnRead returns a boolean if a field has been set.

### GetLockTtl

`func (o *TargetUpdateGenericACME) GetLockTtl() string`

GetLockTtl returns the LockTtl field if non-nil, zero value otherwise.

### GetLockTtlOk

`func (o *TargetUpdateGenericACME) GetLockTtlOk() (*string, bool)`

GetLockTtlOk returns a tuple with the LockTtl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLockTtl

`func (o *TargetUpdateGenericACME) SetLockTtl(v string)`

SetLockTtl sets LockTtl field to given value.

### HasLockTtl

`func (o *TargetUpdateGenericACME) HasLockTtl() bool`

HasLockTtl returns a boolean if a field has been set.

### GetMaxVersions

`func (o *TargetUpdateGenericACME) GetMaxVersions() string`

GetMaxVersions returns the MaxVersions field if non-nil, zero value otherwise.

### GetMaxVersionsOk

`func (o *TargetUpdateGenericACME) GetMaxVersionsOk() (*string, bool)`

GetMaxVersionsOk returns a tuple with the MaxVersions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaxVersions

`func (o *TargetUpdateGenericACME) SetMaxVersions(v string)`

SetMaxVersions sets MaxVersions field to given value.

### HasMaxVersions

`func (o *TargetUpdateGenericACME) HasMaxVersions() bool`

HasMaxVersions returns a boolean if a field has been set.

### GetName

`func (o *TargetUpdateGenericACME) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *TargetUpdateGenericACME) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *TargetUpdateGenericACME) SetName(v string)`

SetName sets Name field to given value.


### GetNewName

`func (o *TargetUpdateGenericACME) GetNewName() string`

GetNewName returns the NewName field if non-nil, zero value otherwise.

### GetNewNameOk

`func (o *TargetUpdateGenericACME) GetNewNameOk() (*string, bool)`

GetNewNameOk returns a tuple with the NewName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNewName

`func (o *TargetUpdateGenericACME) SetNewName(v string)`

SetNewName sets NewName field to given value.

### HasNewName

`func (o *TargetUpdateGenericACME) HasNewName() bool`

HasNewName returns a boolean if a field has been set.

### GetResourceGroup

`func (o *TargetUpdateGenericACME) GetResourceGroup() string`

GetResourceGroup returns the ResourceGroup field if non-nil, zero value otherwise.

### GetResourceGroupOk

`func (o *TargetUpdateGenericACME) GetResourceGroupOk() (*string, bool)`

GetResourceGroupOk returns a tuple with the ResourceGroup field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResourceGroup

`func (o *TargetUpdateGenericACME) SetResourceGroup(v string)`

SetResourceGroup sets ResourceGroup field to given value.

### HasResourceGroup

`func (o *TargetUpdateGenericACME) HasResourceGroup() bool`

HasResourceGroup returns a boolean if a field has been set.

### GetRotateOnUnlock

`func (o *TargetUpdateGenericACME) GetRotateOnUnlock() string`

GetRotateOnUnlock returns the RotateOnUnlock field if non-nil, zero value otherwise.

### GetRotateOnUnlockOk

`func (o *TargetUpdateGenericACME) GetRotateOnUnlockOk() (*string, bool)`

GetRotateOnUnlockOk returns a tuple with the RotateOnUnlock field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRotateOnUnlock

`func (o *TargetUpdateGenericACME) SetRotateOnUnlock(v string)`

SetRotateOnUnlock sets RotateOnUnlock field to given value.

### HasRotateOnUnlock

`func (o *TargetUpdateGenericACME) HasRotateOnUnlock() bool`

HasRotateOnUnlock returns a boolean if a field has been set.

### GetToken

`func (o *TargetUpdateGenericACME) GetToken() string`

GetToken returns the Token field if non-nil, zero value otherwise.

### GetTokenOk

`func (o *TargetUpdateGenericACME) GetTokenOk() (*string, bool)`

GetTokenOk returns a tuple with the Token field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetToken

`func (o *TargetUpdateGenericACME) SetToken(v string)`

SetToken sets Token field to given value.

### HasToken

`func (o *TargetUpdateGenericACME) HasToken() bool`

HasToken returns a boolean if a field has been set.

### GetUidToken

`func (o *TargetUpdateGenericACME) GetUidToken() string`

GetUidToken returns the UidToken field if non-nil, zero value otherwise.

### GetUidTokenOk

`func (o *TargetUpdateGenericACME) GetUidTokenOk() (*string, bool)`

GetUidTokenOk returns a tuple with the UidToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUidToken

`func (o *TargetUpdateGenericACME) SetUidToken(v string)`

SetUidToken sets UidToken field to given value.

### HasUidToken

`func (o *TargetUpdateGenericACME) HasUidToken() bool`

HasUidToken returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


