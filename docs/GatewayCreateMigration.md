# GatewayCreateMigration

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ServiceAccountKeyDecoded** | Pointer to **string** |  | [optional] 
**AdAutoRotate** | Pointer to **string** | Enable/Disable automatic/recurrent rotation for migrated secrets. Default is false: only manual rotation is allowed for migrated secrets. If set to true, this command should be combined with --ad-rotation-interval and --ad-rotation-hour parameters (Relevant only for Active Directory migration) | [optional] 
**AdCertExpirationEventIn** | Pointer to **[]string** | How many days before the expiration of discovered certificates would you like to be notified (Relevant only for Active Directory migration with certificate discovery enabled) | [optional] 
**AdCertificatesPathTemplate** | Pointer to **string** | Path location template for migrating certificates e.g.: /Certificates/{{COMMON_NAME}} (Relevant only for Active Directory migration with certificate discovery enabled) | [optional] 
**AdComputerBaseDn** | Pointer to **string** | Distinguished Name of Computer objects (servers) to search in Active Directory e.g.: CN&#x3D;Computers,DC&#x3D;example,DC&#x3D;com (Relevant only for Active Directory migration) | [optional] 
**AdDiscoverIisApp** | Pointer to **string** | Enable/Disable discovery of IIS application from each domain server as part of the SSH/Windows Rotated Secrets. Default is false. (Relevant only for Active Directory migration) | [optional] [default to "false"]
**AdDiscoverServices** | Pointer to **string** | Enable/Disable discovery of Windows services from each domain server as part of the SSH/Windows Rotated Secrets. Default is false. (Relevant only for Active Directory migration) | [optional] [default to "false"]
**AdDiscoveryTypes** | Pointer to **[]string** | Set migration discovery types (domain-users, computers, local-users). (Relevant only for Active Directory migration) | [optional] 
**AdDomainName** | Pointer to **string** | Active Directory Domain Name (Relevant only for Active Directory migration) | [optional] 
**AdDomainUsersPathTemplate** | Pointer to **string** | Path location template for migrating domain users as Rotated Secrets e.g.: .../DomainUsers/{{USERNAME}} (Relevant only for Active Directory migration) | [optional] 
**AdLocalUsersIgnore** | Pointer to **string** | Comma-separated list of Local Users which should not be migrated (Relevant only for Active Directory migration) | [optional] 
**AdLocalUsersPathTemplate** | Pointer to **string** | Path location template for migrating domain users as Rotated Secrets e.g.: .../LocalUsers/{{COMPUTER_NAME}}/{{USERNAME}} (Relevant only for Active Directory migration) | [optional] 
**AdOsFilter** | Pointer to **string** | Filter by Operating System to run the migration, can be used with wildcards, e.g. SRV20* (Relevant only for Active Directory migration) | [optional] 
**AdRotationHour** | Pointer to **int32** | The hour of the scheduled rotation in UTC (Relevant only for Active Directory migration) | [optional] 
**AdRotationInterval** | Pointer to **int32** | The number of days to wait between every automatic rotation [1-365] (Relevant only for Active Directory migration) | [optional] 
**AdSraEnableRdp** | Pointer to **string** | Enable/Disable RDP Secure Remote Access for the migrated local users rotated secrets. Default is false: rotated secrets will not be created with SRA (Relevant only for Active Directory migration) | [optional] 
**AdSshPort** | Pointer to **string** | Set the SSH Port for further connection to the domain servers. Default is port 22 (Relevant only for Active Directory migration) | [optional] [default to "22"]
**AdTargetFormat** | Pointer to **string** | Relevant only for ad-discovery-types&#x3D;computers. For linked, all computers will be migrated into a linked target(s). if set with regular, the migration will create a target for each computer. | [optional] [default to "linked"]
**AdTargetName** | Pointer to **string** | Active Directory LDAP Target Name. Server type should be Active Directory (Relevant only for Active Directory migration) | [optional] 
**AdTargetsPathTemplate** | Pointer to **string** | Path location template for migrating domain servers as SSH/Windows Targets e.g.: .../Servers/{{COMPUTER_NAME}} (Relevant only for Active Directory migration) | [optional] 
**AdTargetsType** | Pointer to **string** | Set the target type of the domain servers [ssh/windows](Relevant only for Active Directory migration) | [optional] [default to "windows"]
**AdUserBaseDn** | Pointer to **string** | Distinguished Name of User objects to search in Active Directory, e.g.: CN&#x3D;Users,DC&#x3D;example,DC&#x3D;com (Relevant only for Active Directory migration) | [optional] 
**AdUserGroups** | Pointer to **string** | Comma-separated list of domain groups from which privileged domain users will be migrated. If empty, migrate all users based on the --ad-user-base-dn (Relevant only for Active Directory migration) | [optional] 
**AdWinrmOverHttp** | Pointer to **string** | Use WinRM over HTTP, by default runs over HTTPS | [optional] [default to "false"]
**AdWinrmPort** | Pointer to **string** | Set the WinRM Port for further connection to the domain servers. Default is 5986 (Relevant only for Active Directory migration) | [optional] [default to "5986"]
**AdDiscoverLocalUsers** | Pointer to **string** | Enable/Disable discovery of local users from each domain server and migrate them as SSH/Windows Rotated Secrets. Default is false: only domain users will be migrated. Discovery of local users might require further installation of SSH on the servers, based on the supplied computer base DN. This will be implemented automatically as part of the migration process (Relevant only for Active Directory migration) Deprecated: use AdDiscoverTypes | [optional] 
**AiCertificateDiscovery** | Pointer to **string** | Enable AI-assisted certificate discovery (only when AI Insight is enabled on the Gateway) | [optional] 
**AwsKey** | Pointer to **string** | AWS Secret Access Key (relevant only for AWS migration) | [optional] 
**AwsKeyId** | Pointer to **string** | AWS Access Key ID with sufficient permissions to get all secrets, e.g. &#39;arn:aws:secretsmanager:[Region]:[AccountId]:secret:[/path/to/secrets/_*]&#39; (relevant only for AWS migration) | [optional] 
**AwsRegion** | Pointer to **string** | AWS region of the required Secrets Manager (relevant only for AWS migration) | [optional] [default to "us-east-2"]
**AzureClientId** | Pointer to **string** | Azure Key Vault Access client ID, should be Azure AD App with a service principal (relevant only for Azure Key Vault migration) | [optional] 
**AzureKvName** | Pointer to **string** | Azure Key Vault Name (relevant only for Azure Key Vault migration) | [optional] 
**AzureSecret** | Pointer to **string** | Azure Key Vault secret (relevant only for Azure Key Vault migration) | [optional] 
**AzureTenantId** | Pointer to **string** | Azure Key Vault Access tenant ID (relevant only for Azure Key Vault migration) | [optional] 
**ConjurAccount** | Pointer to **string** | Conjur account name set on your Conjur server (relevant only for Conjur migration). | [optional] 
**ConjurApiKey** | Pointer to **string** | Conjur API Key for the specified user (relevant only for Conjur migration). | [optional] 
**ConjurUrl** | Pointer to **string** | Conjur server base URL (relevant only for Conjur migration). If conjur-url is HTTPS and Conjur uses a private CA/self-signed certificate, make the CA bundle available on the Gateway and set CONJUR_SSL_CERT_PATH to its path. | [optional] 
**ConjurUsername** | Pointer to **string** | Conjur username used to authenticate (relevant only for Conjur migration). | [optional] 
**DeleteRemote** | Pointer to **bool** | Delete the secret from the remote target as well, relevant only when usc-name is not empty (relevant only for HasiCorp Vault migration) | [optional] 
**EnablePasswordPolicy** | Pointer to **string** | Enable password policy for rotated secrets created for Local and Domain users (Relevant only for Active Directory migration) | [optional] [default to "false"]
**ExcludeHosts** | Pointer to **string** | A comma separated list of IPs, CIDR ranges, or DNS names to exclude from the scan | [optional] 
**ExpirationEventIn** | Pointer to **[]string** | How many days before the expiration of the certificate would you like to be notified. | [optional] 
**GcpKey** | Pointer to **string** | Base64-encoded GCP Service Account private key text with sufficient permissions to Secrets Manager, Minimum required permission is Secret Manager Secret Accessor, e.g. &#39;roles/secretmanager.secretAccessor&#39; (relevant only for GCP migration) | [optional] 
**GcpProjectId** | Pointer to **string** | GCP Project ID (cross-project override) | [optional] 
**HashiJson** | Pointer to **string** | Import secret key as json value or independent secrets (relevant only for HasiCorp Vault migration) [true/false] | [optional] [default to "true"]
**HashiMetadataMode** | Pointer to **string** | Controls the amount of HashiCorp Vault secret metadata migrated with each secret value. Options: none|minimal|full | [optional] 
**HashiNs** | Pointer to **[]string** | HashiCorp Vault Namespaces is a comma-separated list of namespaces which need to be imported into Akeyless Vault. For every provided namespace, all its child namespaces are imported as well, e.g. nmsp/subnmsp1/subnmsp2,nmsp/anothernmsp. By default, import all namespaces (relevant only for HasiCorp Vault migration) | [optional] 
**HashiToken** | Pointer to **string** | HashiCorp Vault access token with sufficient permissions to preform list &amp; read operations on secrets objects (relevant only for HasiCorp Vault migration) | [optional] 
**HashiUrl** | Pointer to **string** | HashiCorp Vault API URL, e.g. https://vault-mgr01:8200 (relevant only for HasiCorp Vault migration) | [optional] 
**Hosts** | **string** | A comma separated list of IPs, CIDR ranges, or DNS names to scan | 
**Json** | Pointer to **bool** | Set output format to JSON | [optional] [default to false]
**K8sCaCertificate** | Pointer to **[]int32** | For Certificate Authentication method K8s Cluster CA certificate (relevant only for K8s migration with Certificate Authentication method) | [optional] 
**K8sClientCertificate** | Pointer to **[]int32** | K8s Client certificate with sufficient permission to list and get secrets in the namespace(s) you selected (relevant only for K8s migration with Certificate Authentication method) | [optional] 
**K8sClientKey** | Pointer to **[]int32** | K8s Client key (relevant only for K8s migration with Certificate Authentication method) | [optional] 
**K8sNamespace** | Pointer to **string** | K8s Namespace, Use this field to import secrets from a particular namespace only. By default, the secrets are imported from all namespaces (relevant only for K8s migration) | [optional] 
**K8sPassword** | Pointer to **string** | K8s Client password (relevant only for K8s migration with Password Authentication method) | [optional] 
**K8sSkipSystem** | Pointer to **bool** | K8s Skip Control Plane Secrets, This option allows to avoid importing secrets from system namespaces (relevant only for K8s migration) | [optional] 
**K8sToken** | Pointer to **string** | For Token Authentication method K8s Bearer Token with sufficient permission to list and get secrets in the namespace(s) you selected (relevant only for K8s migration with Token Authentication method) | [optional] 
**K8sUrl** | Pointer to **string** | K8s API Server URL, e.g. https://k8s-api.mycompany.com:6443 (relevant only for K8s migration) | [optional] 
**K8sUsername** | Pointer to **string** | For Password Authentication method K8s Client username with sufficient permission to list and get secrets in the namespace(s) you selected (relevant only for K8s migration with Password Authentication method) | [optional] 
**Name** | **string** | Migration name | 
**PasswordLength** | Pointer to **string** | The length of the password to be generated (between 8 and 50). Relevant only for Active Directory migration when enable-password-policy is true. | [optional] 
**PortRanges** | Pointer to **string** | A comma separated list of port ranges Examples: \&quot;80,443\&quot; or \&quot;80,443,8080-8090\&quot; or \&quot;443\&quot; | [optional] [default to "443"]
**ProtectionKey** | Pointer to **string** | The name of the key that protects the classic key value (if empty, the account default key will be used) | [optional] 
**ScheduleSync** | Pointer to **NullableString** | Runs the migration automatically on the specified schedule in UTC. Accepts standard cron syntax. Limited to at most once every 24 hours. | [optional] 
**SiAutoRotate** | Pointer to **string** | Enable/Disable automatic/recurrent rotation for migrated secrets. Default is false: only manual rotation is allowed for migrated secrets. If set to true, this command should be combined with --si-rotation-interval and --si-rotation-hour parameters (Relevant only for Server Inventory migration) | [optional] 
**SiRotationHour** | Pointer to **int32** | The hour of the scheduled rotation in UTC (Relevant only for Server Inventory migration) | [optional] 
**SiRotationInterval** | Pointer to **int32** | The number of days to wait between every automatic rotation [1-365] (Relevant only for Server Inventory migration) | [optional] 
**SiSraEnableRdp** | Pointer to **string** | Enable/Disable RDP Secure Remote Access for the migrated local users rotated secrets. Default is false: rotated secrets will not be created with SRA (Relevant only for Server Inventory migration) | [optional] [default to "false"]
**SiTargetName** | **string** | SSH, Windows or Linked Target Name. (Relevant only for Server Inventory migration) | 
**SiUserGroups** | Pointer to **string** | Comma-separated list of groups to migrate users from. If empty, all users from all groups will be migrated (Relevant only for Server Inventory migration) | [optional] 
**SiUsersIgnore** | Pointer to **string** | Comma-separated list of Local Users which should not be migrated (Relevant only for Server Inventory migration) | [optional] 
**SiUsersPathTemplate** | **string** | Path location template for migrating users as Rotated Secrets e.g.: .../Users/{{COMPUTER_NAME}}/{{USERNAME}} (Relevant only for Server Inventory migration) | 
**SkipDryRun** | Pointer to **string** | Skip dry-run validation for rotated secrets created for Local and Domain users (Relevant only for Active Directory migration) | [optional] [default to "false"]
**TargetLocation** | **string** | Target location in Akeyless for imported secrets | 
**TargetName** | Pointer to **string** | Name of an existing target whose credentials the migration uses instead of typed-in credentials (relevant only for AWS, Azure Key Vault, GCP, HashiCorp Vault and K8s migrations) | [optional] 
**Token** | Pointer to **string** | Authentication token (see &#x60;/auth&#x60; and &#x60;/configure&#x60;) | [optional] 
**Type** | Pointer to **string** | Migration type (hashi/aws/gcp/k8s/azure_kv/conjur/active_directory/server_inventory/certificate) | [optional] 
**UidToken** | Pointer to **string** | The universal identity token, Required only for universal_identity authentication | [optional] 
**UscName** | Pointer to **string** | Universal Secret Connector name | [optional] 
**UseGwCloudIdentity** | Pointer to **bool** | Use the GW&#39;s Cloud IAM | [optional] 

## Methods

### NewGatewayCreateMigration

`func NewGatewayCreateMigration(hosts string, name string, siTargetName string, siUsersPathTemplate string, targetLocation string, ) *GatewayCreateMigration`

NewGatewayCreateMigration instantiates a new GatewayCreateMigration object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGatewayCreateMigrationWithDefaults

`func NewGatewayCreateMigrationWithDefaults() *GatewayCreateMigration`

NewGatewayCreateMigrationWithDefaults instantiates a new GatewayCreateMigration object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetServiceAccountKeyDecoded

`func (o *GatewayCreateMigration) GetServiceAccountKeyDecoded() string`

GetServiceAccountKeyDecoded returns the ServiceAccountKeyDecoded field if non-nil, zero value otherwise.

### GetServiceAccountKeyDecodedOk

`func (o *GatewayCreateMigration) GetServiceAccountKeyDecodedOk() (*string, bool)`

GetServiceAccountKeyDecodedOk returns a tuple with the ServiceAccountKeyDecoded field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServiceAccountKeyDecoded

`func (o *GatewayCreateMigration) SetServiceAccountKeyDecoded(v string)`

SetServiceAccountKeyDecoded sets ServiceAccountKeyDecoded field to given value.

### HasServiceAccountKeyDecoded

`func (o *GatewayCreateMigration) HasServiceAccountKeyDecoded() bool`

HasServiceAccountKeyDecoded returns a boolean if a field has been set.

### GetAdAutoRotate

`func (o *GatewayCreateMigration) GetAdAutoRotate() string`

GetAdAutoRotate returns the AdAutoRotate field if non-nil, zero value otherwise.

### GetAdAutoRotateOk

`func (o *GatewayCreateMigration) GetAdAutoRotateOk() (*string, bool)`

GetAdAutoRotateOk returns a tuple with the AdAutoRotate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAdAutoRotate

`func (o *GatewayCreateMigration) SetAdAutoRotate(v string)`

SetAdAutoRotate sets AdAutoRotate field to given value.

### HasAdAutoRotate

`func (o *GatewayCreateMigration) HasAdAutoRotate() bool`

HasAdAutoRotate returns a boolean if a field has been set.

### GetAdCertExpirationEventIn

`func (o *GatewayCreateMigration) GetAdCertExpirationEventIn() []string`

GetAdCertExpirationEventIn returns the AdCertExpirationEventIn field if non-nil, zero value otherwise.

### GetAdCertExpirationEventInOk

`func (o *GatewayCreateMigration) GetAdCertExpirationEventInOk() (*[]string, bool)`

GetAdCertExpirationEventInOk returns a tuple with the AdCertExpirationEventIn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAdCertExpirationEventIn

`func (o *GatewayCreateMigration) SetAdCertExpirationEventIn(v []string)`

SetAdCertExpirationEventIn sets AdCertExpirationEventIn field to given value.

### HasAdCertExpirationEventIn

`func (o *GatewayCreateMigration) HasAdCertExpirationEventIn() bool`

HasAdCertExpirationEventIn returns a boolean if a field has been set.

### GetAdCertificatesPathTemplate

`func (o *GatewayCreateMigration) GetAdCertificatesPathTemplate() string`

GetAdCertificatesPathTemplate returns the AdCertificatesPathTemplate field if non-nil, zero value otherwise.

### GetAdCertificatesPathTemplateOk

`func (o *GatewayCreateMigration) GetAdCertificatesPathTemplateOk() (*string, bool)`

GetAdCertificatesPathTemplateOk returns a tuple with the AdCertificatesPathTemplate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAdCertificatesPathTemplate

`func (o *GatewayCreateMigration) SetAdCertificatesPathTemplate(v string)`

SetAdCertificatesPathTemplate sets AdCertificatesPathTemplate field to given value.

### HasAdCertificatesPathTemplate

`func (o *GatewayCreateMigration) HasAdCertificatesPathTemplate() bool`

HasAdCertificatesPathTemplate returns a boolean if a field has been set.

### GetAdComputerBaseDn

`func (o *GatewayCreateMigration) GetAdComputerBaseDn() string`

GetAdComputerBaseDn returns the AdComputerBaseDn field if non-nil, zero value otherwise.

### GetAdComputerBaseDnOk

`func (o *GatewayCreateMigration) GetAdComputerBaseDnOk() (*string, bool)`

GetAdComputerBaseDnOk returns a tuple with the AdComputerBaseDn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAdComputerBaseDn

`func (o *GatewayCreateMigration) SetAdComputerBaseDn(v string)`

SetAdComputerBaseDn sets AdComputerBaseDn field to given value.

### HasAdComputerBaseDn

`func (o *GatewayCreateMigration) HasAdComputerBaseDn() bool`

HasAdComputerBaseDn returns a boolean if a field has been set.

### GetAdDiscoverIisApp

`func (o *GatewayCreateMigration) GetAdDiscoverIisApp() string`

GetAdDiscoverIisApp returns the AdDiscoverIisApp field if non-nil, zero value otherwise.

### GetAdDiscoverIisAppOk

`func (o *GatewayCreateMigration) GetAdDiscoverIisAppOk() (*string, bool)`

GetAdDiscoverIisAppOk returns a tuple with the AdDiscoverIisApp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAdDiscoverIisApp

`func (o *GatewayCreateMigration) SetAdDiscoverIisApp(v string)`

SetAdDiscoverIisApp sets AdDiscoverIisApp field to given value.

### HasAdDiscoverIisApp

`func (o *GatewayCreateMigration) HasAdDiscoverIisApp() bool`

HasAdDiscoverIisApp returns a boolean if a field has been set.

### GetAdDiscoverServices

`func (o *GatewayCreateMigration) GetAdDiscoverServices() string`

GetAdDiscoverServices returns the AdDiscoverServices field if non-nil, zero value otherwise.

### GetAdDiscoverServicesOk

`func (o *GatewayCreateMigration) GetAdDiscoverServicesOk() (*string, bool)`

GetAdDiscoverServicesOk returns a tuple with the AdDiscoverServices field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAdDiscoverServices

`func (o *GatewayCreateMigration) SetAdDiscoverServices(v string)`

SetAdDiscoverServices sets AdDiscoverServices field to given value.

### HasAdDiscoverServices

`func (o *GatewayCreateMigration) HasAdDiscoverServices() bool`

HasAdDiscoverServices returns a boolean if a field has been set.

### GetAdDiscoveryTypes

`func (o *GatewayCreateMigration) GetAdDiscoveryTypes() []string`

GetAdDiscoveryTypes returns the AdDiscoveryTypes field if non-nil, zero value otherwise.

### GetAdDiscoveryTypesOk

`func (o *GatewayCreateMigration) GetAdDiscoveryTypesOk() (*[]string, bool)`

GetAdDiscoveryTypesOk returns a tuple with the AdDiscoveryTypes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAdDiscoveryTypes

`func (o *GatewayCreateMigration) SetAdDiscoveryTypes(v []string)`

SetAdDiscoveryTypes sets AdDiscoveryTypes field to given value.

### HasAdDiscoveryTypes

`func (o *GatewayCreateMigration) HasAdDiscoveryTypes() bool`

HasAdDiscoveryTypes returns a boolean if a field has been set.

### GetAdDomainName

`func (o *GatewayCreateMigration) GetAdDomainName() string`

GetAdDomainName returns the AdDomainName field if non-nil, zero value otherwise.

### GetAdDomainNameOk

`func (o *GatewayCreateMigration) GetAdDomainNameOk() (*string, bool)`

GetAdDomainNameOk returns a tuple with the AdDomainName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAdDomainName

`func (o *GatewayCreateMigration) SetAdDomainName(v string)`

SetAdDomainName sets AdDomainName field to given value.

### HasAdDomainName

`func (o *GatewayCreateMigration) HasAdDomainName() bool`

HasAdDomainName returns a boolean if a field has been set.

### GetAdDomainUsersPathTemplate

`func (o *GatewayCreateMigration) GetAdDomainUsersPathTemplate() string`

GetAdDomainUsersPathTemplate returns the AdDomainUsersPathTemplate field if non-nil, zero value otherwise.

### GetAdDomainUsersPathTemplateOk

`func (o *GatewayCreateMigration) GetAdDomainUsersPathTemplateOk() (*string, bool)`

GetAdDomainUsersPathTemplateOk returns a tuple with the AdDomainUsersPathTemplate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAdDomainUsersPathTemplate

`func (o *GatewayCreateMigration) SetAdDomainUsersPathTemplate(v string)`

SetAdDomainUsersPathTemplate sets AdDomainUsersPathTemplate field to given value.

### HasAdDomainUsersPathTemplate

`func (o *GatewayCreateMigration) HasAdDomainUsersPathTemplate() bool`

HasAdDomainUsersPathTemplate returns a boolean if a field has been set.

### GetAdLocalUsersIgnore

`func (o *GatewayCreateMigration) GetAdLocalUsersIgnore() string`

GetAdLocalUsersIgnore returns the AdLocalUsersIgnore field if non-nil, zero value otherwise.

### GetAdLocalUsersIgnoreOk

`func (o *GatewayCreateMigration) GetAdLocalUsersIgnoreOk() (*string, bool)`

GetAdLocalUsersIgnoreOk returns a tuple with the AdLocalUsersIgnore field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAdLocalUsersIgnore

`func (o *GatewayCreateMigration) SetAdLocalUsersIgnore(v string)`

SetAdLocalUsersIgnore sets AdLocalUsersIgnore field to given value.

### HasAdLocalUsersIgnore

`func (o *GatewayCreateMigration) HasAdLocalUsersIgnore() bool`

HasAdLocalUsersIgnore returns a boolean if a field has been set.

### GetAdLocalUsersPathTemplate

`func (o *GatewayCreateMigration) GetAdLocalUsersPathTemplate() string`

GetAdLocalUsersPathTemplate returns the AdLocalUsersPathTemplate field if non-nil, zero value otherwise.

### GetAdLocalUsersPathTemplateOk

`func (o *GatewayCreateMigration) GetAdLocalUsersPathTemplateOk() (*string, bool)`

GetAdLocalUsersPathTemplateOk returns a tuple with the AdLocalUsersPathTemplate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAdLocalUsersPathTemplate

`func (o *GatewayCreateMigration) SetAdLocalUsersPathTemplate(v string)`

SetAdLocalUsersPathTemplate sets AdLocalUsersPathTemplate field to given value.

### HasAdLocalUsersPathTemplate

`func (o *GatewayCreateMigration) HasAdLocalUsersPathTemplate() bool`

HasAdLocalUsersPathTemplate returns a boolean if a field has been set.

### GetAdOsFilter

`func (o *GatewayCreateMigration) GetAdOsFilter() string`

GetAdOsFilter returns the AdOsFilter field if non-nil, zero value otherwise.

### GetAdOsFilterOk

`func (o *GatewayCreateMigration) GetAdOsFilterOk() (*string, bool)`

GetAdOsFilterOk returns a tuple with the AdOsFilter field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAdOsFilter

`func (o *GatewayCreateMigration) SetAdOsFilter(v string)`

SetAdOsFilter sets AdOsFilter field to given value.

### HasAdOsFilter

`func (o *GatewayCreateMigration) HasAdOsFilter() bool`

HasAdOsFilter returns a boolean if a field has been set.

### GetAdRotationHour

`func (o *GatewayCreateMigration) GetAdRotationHour() int32`

GetAdRotationHour returns the AdRotationHour field if non-nil, zero value otherwise.

### GetAdRotationHourOk

`func (o *GatewayCreateMigration) GetAdRotationHourOk() (*int32, bool)`

GetAdRotationHourOk returns a tuple with the AdRotationHour field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAdRotationHour

`func (o *GatewayCreateMigration) SetAdRotationHour(v int32)`

SetAdRotationHour sets AdRotationHour field to given value.

### HasAdRotationHour

`func (o *GatewayCreateMigration) HasAdRotationHour() bool`

HasAdRotationHour returns a boolean if a field has been set.

### GetAdRotationInterval

`func (o *GatewayCreateMigration) GetAdRotationInterval() int32`

GetAdRotationInterval returns the AdRotationInterval field if non-nil, zero value otherwise.

### GetAdRotationIntervalOk

`func (o *GatewayCreateMigration) GetAdRotationIntervalOk() (*int32, bool)`

GetAdRotationIntervalOk returns a tuple with the AdRotationInterval field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAdRotationInterval

`func (o *GatewayCreateMigration) SetAdRotationInterval(v int32)`

SetAdRotationInterval sets AdRotationInterval field to given value.

### HasAdRotationInterval

`func (o *GatewayCreateMigration) HasAdRotationInterval() bool`

HasAdRotationInterval returns a boolean if a field has been set.

### GetAdSraEnableRdp

`func (o *GatewayCreateMigration) GetAdSraEnableRdp() string`

GetAdSraEnableRdp returns the AdSraEnableRdp field if non-nil, zero value otherwise.

### GetAdSraEnableRdpOk

`func (o *GatewayCreateMigration) GetAdSraEnableRdpOk() (*string, bool)`

GetAdSraEnableRdpOk returns a tuple with the AdSraEnableRdp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAdSraEnableRdp

`func (o *GatewayCreateMigration) SetAdSraEnableRdp(v string)`

SetAdSraEnableRdp sets AdSraEnableRdp field to given value.

### HasAdSraEnableRdp

`func (o *GatewayCreateMigration) HasAdSraEnableRdp() bool`

HasAdSraEnableRdp returns a boolean if a field has been set.

### GetAdSshPort

`func (o *GatewayCreateMigration) GetAdSshPort() string`

GetAdSshPort returns the AdSshPort field if non-nil, zero value otherwise.

### GetAdSshPortOk

`func (o *GatewayCreateMigration) GetAdSshPortOk() (*string, bool)`

GetAdSshPortOk returns a tuple with the AdSshPort field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAdSshPort

`func (o *GatewayCreateMigration) SetAdSshPort(v string)`

SetAdSshPort sets AdSshPort field to given value.

### HasAdSshPort

`func (o *GatewayCreateMigration) HasAdSshPort() bool`

HasAdSshPort returns a boolean if a field has been set.

### GetAdTargetFormat

`func (o *GatewayCreateMigration) GetAdTargetFormat() string`

GetAdTargetFormat returns the AdTargetFormat field if non-nil, zero value otherwise.

### GetAdTargetFormatOk

`func (o *GatewayCreateMigration) GetAdTargetFormatOk() (*string, bool)`

GetAdTargetFormatOk returns a tuple with the AdTargetFormat field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAdTargetFormat

`func (o *GatewayCreateMigration) SetAdTargetFormat(v string)`

SetAdTargetFormat sets AdTargetFormat field to given value.

### HasAdTargetFormat

`func (o *GatewayCreateMigration) HasAdTargetFormat() bool`

HasAdTargetFormat returns a boolean if a field has been set.

### GetAdTargetName

`func (o *GatewayCreateMigration) GetAdTargetName() string`

GetAdTargetName returns the AdTargetName field if non-nil, zero value otherwise.

### GetAdTargetNameOk

`func (o *GatewayCreateMigration) GetAdTargetNameOk() (*string, bool)`

GetAdTargetNameOk returns a tuple with the AdTargetName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAdTargetName

`func (o *GatewayCreateMigration) SetAdTargetName(v string)`

SetAdTargetName sets AdTargetName field to given value.

### HasAdTargetName

`func (o *GatewayCreateMigration) HasAdTargetName() bool`

HasAdTargetName returns a boolean if a field has been set.

### GetAdTargetsPathTemplate

`func (o *GatewayCreateMigration) GetAdTargetsPathTemplate() string`

GetAdTargetsPathTemplate returns the AdTargetsPathTemplate field if non-nil, zero value otherwise.

### GetAdTargetsPathTemplateOk

`func (o *GatewayCreateMigration) GetAdTargetsPathTemplateOk() (*string, bool)`

GetAdTargetsPathTemplateOk returns a tuple with the AdTargetsPathTemplate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAdTargetsPathTemplate

`func (o *GatewayCreateMigration) SetAdTargetsPathTemplate(v string)`

SetAdTargetsPathTemplate sets AdTargetsPathTemplate field to given value.

### HasAdTargetsPathTemplate

`func (o *GatewayCreateMigration) HasAdTargetsPathTemplate() bool`

HasAdTargetsPathTemplate returns a boolean if a field has been set.

### GetAdTargetsType

`func (o *GatewayCreateMigration) GetAdTargetsType() string`

GetAdTargetsType returns the AdTargetsType field if non-nil, zero value otherwise.

### GetAdTargetsTypeOk

`func (o *GatewayCreateMigration) GetAdTargetsTypeOk() (*string, bool)`

GetAdTargetsTypeOk returns a tuple with the AdTargetsType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAdTargetsType

`func (o *GatewayCreateMigration) SetAdTargetsType(v string)`

SetAdTargetsType sets AdTargetsType field to given value.

### HasAdTargetsType

`func (o *GatewayCreateMigration) HasAdTargetsType() bool`

HasAdTargetsType returns a boolean if a field has been set.

### GetAdUserBaseDn

`func (o *GatewayCreateMigration) GetAdUserBaseDn() string`

GetAdUserBaseDn returns the AdUserBaseDn field if non-nil, zero value otherwise.

### GetAdUserBaseDnOk

`func (o *GatewayCreateMigration) GetAdUserBaseDnOk() (*string, bool)`

GetAdUserBaseDnOk returns a tuple with the AdUserBaseDn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAdUserBaseDn

`func (o *GatewayCreateMigration) SetAdUserBaseDn(v string)`

SetAdUserBaseDn sets AdUserBaseDn field to given value.

### HasAdUserBaseDn

`func (o *GatewayCreateMigration) HasAdUserBaseDn() bool`

HasAdUserBaseDn returns a boolean if a field has been set.

### GetAdUserGroups

`func (o *GatewayCreateMigration) GetAdUserGroups() string`

GetAdUserGroups returns the AdUserGroups field if non-nil, zero value otherwise.

### GetAdUserGroupsOk

`func (o *GatewayCreateMigration) GetAdUserGroupsOk() (*string, bool)`

GetAdUserGroupsOk returns a tuple with the AdUserGroups field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAdUserGroups

`func (o *GatewayCreateMigration) SetAdUserGroups(v string)`

SetAdUserGroups sets AdUserGroups field to given value.

### HasAdUserGroups

`func (o *GatewayCreateMigration) HasAdUserGroups() bool`

HasAdUserGroups returns a boolean if a field has been set.

### GetAdWinrmOverHttp

`func (o *GatewayCreateMigration) GetAdWinrmOverHttp() string`

GetAdWinrmOverHttp returns the AdWinrmOverHttp field if non-nil, zero value otherwise.

### GetAdWinrmOverHttpOk

`func (o *GatewayCreateMigration) GetAdWinrmOverHttpOk() (*string, bool)`

GetAdWinrmOverHttpOk returns a tuple with the AdWinrmOverHttp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAdWinrmOverHttp

`func (o *GatewayCreateMigration) SetAdWinrmOverHttp(v string)`

SetAdWinrmOverHttp sets AdWinrmOverHttp field to given value.

### HasAdWinrmOverHttp

`func (o *GatewayCreateMigration) HasAdWinrmOverHttp() bool`

HasAdWinrmOverHttp returns a boolean if a field has been set.

### GetAdWinrmPort

`func (o *GatewayCreateMigration) GetAdWinrmPort() string`

GetAdWinrmPort returns the AdWinrmPort field if non-nil, zero value otherwise.

### GetAdWinrmPortOk

`func (o *GatewayCreateMigration) GetAdWinrmPortOk() (*string, bool)`

GetAdWinrmPortOk returns a tuple with the AdWinrmPort field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAdWinrmPort

`func (o *GatewayCreateMigration) SetAdWinrmPort(v string)`

SetAdWinrmPort sets AdWinrmPort field to given value.

### HasAdWinrmPort

`func (o *GatewayCreateMigration) HasAdWinrmPort() bool`

HasAdWinrmPort returns a boolean if a field has been set.

### GetAdDiscoverLocalUsers

`func (o *GatewayCreateMigration) GetAdDiscoverLocalUsers() string`

GetAdDiscoverLocalUsers returns the AdDiscoverLocalUsers field if non-nil, zero value otherwise.

### GetAdDiscoverLocalUsersOk

`func (o *GatewayCreateMigration) GetAdDiscoverLocalUsersOk() (*string, bool)`

GetAdDiscoverLocalUsersOk returns a tuple with the AdDiscoverLocalUsers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAdDiscoverLocalUsers

`func (o *GatewayCreateMigration) SetAdDiscoverLocalUsers(v string)`

SetAdDiscoverLocalUsers sets AdDiscoverLocalUsers field to given value.

### HasAdDiscoverLocalUsers

`func (o *GatewayCreateMigration) HasAdDiscoverLocalUsers() bool`

HasAdDiscoverLocalUsers returns a boolean if a field has been set.

### GetAiCertificateDiscovery

`func (o *GatewayCreateMigration) GetAiCertificateDiscovery() string`

GetAiCertificateDiscovery returns the AiCertificateDiscovery field if non-nil, zero value otherwise.

### GetAiCertificateDiscoveryOk

`func (o *GatewayCreateMigration) GetAiCertificateDiscoveryOk() (*string, bool)`

GetAiCertificateDiscoveryOk returns a tuple with the AiCertificateDiscovery field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAiCertificateDiscovery

`func (o *GatewayCreateMigration) SetAiCertificateDiscovery(v string)`

SetAiCertificateDiscovery sets AiCertificateDiscovery field to given value.

### HasAiCertificateDiscovery

`func (o *GatewayCreateMigration) HasAiCertificateDiscovery() bool`

HasAiCertificateDiscovery returns a boolean if a field has been set.

### GetAwsKey

`func (o *GatewayCreateMigration) GetAwsKey() string`

GetAwsKey returns the AwsKey field if non-nil, zero value otherwise.

### GetAwsKeyOk

`func (o *GatewayCreateMigration) GetAwsKeyOk() (*string, bool)`

GetAwsKeyOk returns a tuple with the AwsKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAwsKey

`func (o *GatewayCreateMigration) SetAwsKey(v string)`

SetAwsKey sets AwsKey field to given value.

### HasAwsKey

`func (o *GatewayCreateMigration) HasAwsKey() bool`

HasAwsKey returns a boolean if a field has been set.

### GetAwsKeyId

`func (o *GatewayCreateMigration) GetAwsKeyId() string`

GetAwsKeyId returns the AwsKeyId field if non-nil, zero value otherwise.

### GetAwsKeyIdOk

`func (o *GatewayCreateMigration) GetAwsKeyIdOk() (*string, bool)`

GetAwsKeyIdOk returns a tuple with the AwsKeyId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAwsKeyId

`func (o *GatewayCreateMigration) SetAwsKeyId(v string)`

SetAwsKeyId sets AwsKeyId field to given value.

### HasAwsKeyId

`func (o *GatewayCreateMigration) HasAwsKeyId() bool`

HasAwsKeyId returns a boolean if a field has been set.

### GetAwsRegion

`func (o *GatewayCreateMigration) GetAwsRegion() string`

GetAwsRegion returns the AwsRegion field if non-nil, zero value otherwise.

### GetAwsRegionOk

`func (o *GatewayCreateMigration) GetAwsRegionOk() (*string, bool)`

GetAwsRegionOk returns a tuple with the AwsRegion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAwsRegion

`func (o *GatewayCreateMigration) SetAwsRegion(v string)`

SetAwsRegion sets AwsRegion field to given value.

### HasAwsRegion

`func (o *GatewayCreateMigration) HasAwsRegion() bool`

HasAwsRegion returns a boolean if a field has been set.

### GetAzureClientId

`func (o *GatewayCreateMigration) GetAzureClientId() string`

GetAzureClientId returns the AzureClientId field if non-nil, zero value otherwise.

### GetAzureClientIdOk

`func (o *GatewayCreateMigration) GetAzureClientIdOk() (*string, bool)`

GetAzureClientIdOk returns a tuple with the AzureClientId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAzureClientId

`func (o *GatewayCreateMigration) SetAzureClientId(v string)`

SetAzureClientId sets AzureClientId field to given value.

### HasAzureClientId

`func (o *GatewayCreateMigration) HasAzureClientId() bool`

HasAzureClientId returns a boolean if a field has been set.

### GetAzureKvName

`func (o *GatewayCreateMigration) GetAzureKvName() string`

GetAzureKvName returns the AzureKvName field if non-nil, zero value otherwise.

### GetAzureKvNameOk

`func (o *GatewayCreateMigration) GetAzureKvNameOk() (*string, bool)`

GetAzureKvNameOk returns a tuple with the AzureKvName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAzureKvName

`func (o *GatewayCreateMigration) SetAzureKvName(v string)`

SetAzureKvName sets AzureKvName field to given value.

### HasAzureKvName

`func (o *GatewayCreateMigration) HasAzureKvName() bool`

HasAzureKvName returns a boolean if a field has been set.

### GetAzureSecret

`func (o *GatewayCreateMigration) GetAzureSecret() string`

GetAzureSecret returns the AzureSecret field if non-nil, zero value otherwise.

### GetAzureSecretOk

`func (o *GatewayCreateMigration) GetAzureSecretOk() (*string, bool)`

GetAzureSecretOk returns a tuple with the AzureSecret field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAzureSecret

`func (o *GatewayCreateMigration) SetAzureSecret(v string)`

SetAzureSecret sets AzureSecret field to given value.

### HasAzureSecret

`func (o *GatewayCreateMigration) HasAzureSecret() bool`

HasAzureSecret returns a boolean if a field has been set.

### GetAzureTenantId

`func (o *GatewayCreateMigration) GetAzureTenantId() string`

GetAzureTenantId returns the AzureTenantId field if non-nil, zero value otherwise.

### GetAzureTenantIdOk

`func (o *GatewayCreateMigration) GetAzureTenantIdOk() (*string, bool)`

GetAzureTenantIdOk returns a tuple with the AzureTenantId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAzureTenantId

`func (o *GatewayCreateMigration) SetAzureTenantId(v string)`

SetAzureTenantId sets AzureTenantId field to given value.

### HasAzureTenantId

`func (o *GatewayCreateMigration) HasAzureTenantId() bool`

HasAzureTenantId returns a boolean if a field has been set.

### GetConjurAccount

`func (o *GatewayCreateMigration) GetConjurAccount() string`

GetConjurAccount returns the ConjurAccount field if non-nil, zero value otherwise.

### GetConjurAccountOk

`func (o *GatewayCreateMigration) GetConjurAccountOk() (*string, bool)`

GetConjurAccountOk returns a tuple with the ConjurAccount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConjurAccount

`func (o *GatewayCreateMigration) SetConjurAccount(v string)`

SetConjurAccount sets ConjurAccount field to given value.

### HasConjurAccount

`func (o *GatewayCreateMigration) HasConjurAccount() bool`

HasConjurAccount returns a boolean if a field has been set.

### GetConjurApiKey

`func (o *GatewayCreateMigration) GetConjurApiKey() string`

GetConjurApiKey returns the ConjurApiKey field if non-nil, zero value otherwise.

### GetConjurApiKeyOk

`func (o *GatewayCreateMigration) GetConjurApiKeyOk() (*string, bool)`

GetConjurApiKeyOk returns a tuple with the ConjurApiKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConjurApiKey

`func (o *GatewayCreateMigration) SetConjurApiKey(v string)`

SetConjurApiKey sets ConjurApiKey field to given value.

### HasConjurApiKey

`func (o *GatewayCreateMigration) HasConjurApiKey() bool`

HasConjurApiKey returns a boolean if a field has been set.

### GetConjurUrl

`func (o *GatewayCreateMigration) GetConjurUrl() string`

GetConjurUrl returns the ConjurUrl field if non-nil, zero value otherwise.

### GetConjurUrlOk

`func (o *GatewayCreateMigration) GetConjurUrlOk() (*string, bool)`

GetConjurUrlOk returns a tuple with the ConjurUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConjurUrl

`func (o *GatewayCreateMigration) SetConjurUrl(v string)`

SetConjurUrl sets ConjurUrl field to given value.

### HasConjurUrl

`func (o *GatewayCreateMigration) HasConjurUrl() bool`

HasConjurUrl returns a boolean if a field has been set.

### GetConjurUsername

`func (o *GatewayCreateMigration) GetConjurUsername() string`

GetConjurUsername returns the ConjurUsername field if non-nil, zero value otherwise.

### GetConjurUsernameOk

`func (o *GatewayCreateMigration) GetConjurUsernameOk() (*string, bool)`

GetConjurUsernameOk returns a tuple with the ConjurUsername field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConjurUsername

`func (o *GatewayCreateMigration) SetConjurUsername(v string)`

SetConjurUsername sets ConjurUsername field to given value.

### HasConjurUsername

`func (o *GatewayCreateMigration) HasConjurUsername() bool`

HasConjurUsername returns a boolean if a field has been set.

### GetDeleteRemote

`func (o *GatewayCreateMigration) GetDeleteRemote() bool`

GetDeleteRemote returns the DeleteRemote field if non-nil, zero value otherwise.

### GetDeleteRemoteOk

`func (o *GatewayCreateMigration) GetDeleteRemoteOk() (*bool, bool)`

GetDeleteRemoteOk returns a tuple with the DeleteRemote field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeleteRemote

`func (o *GatewayCreateMigration) SetDeleteRemote(v bool)`

SetDeleteRemote sets DeleteRemote field to given value.

### HasDeleteRemote

`func (o *GatewayCreateMigration) HasDeleteRemote() bool`

HasDeleteRemote returns a boolean if a field has been set.

### GetEnablePasswordPolicy

`func (o *GatewayCreateMigration) GetEnablePasswordPolicy() string`

GetEnablePasswordPolicy returns the EnablePasswordPolicy field if non-nil, zero value otherwise.

### GetEnablePasswordPolicyOk

`func (o *GatewayCreateMigration) GetEnablePasswordPolicyOk() (*string, bool)`

GetEnablePasswordPolicyOk returns a tuple with the EnablePasswordPolicy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnablePasswordPolicy

`func (o *GatewayCreateMigration) SetEnablePasswordPolicy(v string)`

SetEnablePasswordPolicy sets EnablePasswordPolicy field to given value.

### HasEnablePasswordPolicy

`func (o *GatewayCreateMigration) HasEnablePasswordPolicy() bool`

HasEnablePasswordPolicy returns a boolean if a field has been set.

### GetExcludeHosts

`func (o *GatewayCreateMigration) GetExcludeHosts() string`

GetExcludeHosts returns the ExcludeHosts field if non-nil, zero value otherwise.

### GetExcludeHostsOk

`func (o *GatewayCreateMigration) GetExcludeHostsOk() (*string, bool)`

GetExcludeHostsOk returns a tuple with the ExcludeHosts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExcludeHosts

`func (o *GatewayCreateMigration) SetExcludeHosts(v string)`

SetExcludeHosts sets ExcludeHosts field to given value.

### HasExcludeHosts

`func (o *GatewayCreateMigration) HasExcludeHosts() bool`

HasExcludeHosts returns a boolean if a field has been set.

### GetExpirationEventIn

`func (o *GatewayCreateMigration) GetExpirationEventIn() []string`

GetExpirationEventIn returns the ExpirationEventIn field if non-nil, zero value otherwise.

### GetExpirationEventInOk

`func (o *GatewayCreateMigration) GetExpirationEventInOk() (*[]string, bool)`

GetExpirationEventInOk returns a tuple with the ExpirationEventIn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExpirationEventIn

`func (o *GatewayCreateMigration) SetExpirationEventIn(v []string)`

SetExpirationEventIn sets ExpirationEventIn field to given value.

### HasExpirationEventIn

`func (o *GatewayCreateMigration) HasExpirationEventIn() bool`

HasExpirationEventIn returns a boolean if a field has been set.

### GetGcpKey

`func (o *GatewayCreateMigration) GetGcpKey() string`

GetGcpKey returns the GcpKey field if non-nil, zero value otherwise.

### GetGcpKeyOk

`func (o *GatewayCreateMigration) GetGcpKeyOk() (*string, bool)`

GetGcpKeyOk returns a tuple with the GcpKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGcpKey

`func (o *GatewayCreateMigration) SetGcpKey(v string)`

SetGcpKey sets GcpKey field to given value.

### HasGcpKey

`func (o *GatewayCreateMigration) HasGcpKey() bool`

HasGcpKey returns a boolean if a field has been set.

### GetGcpProjectId

`func (o *GatewayCreateMigration) GetGcpProjectId() string`

GetGcpProjectId returns the GcpProjectId field if non-nil, zero value otherwise.

### GetGcpProjectIdOk

`func (o *GatewayCreateMigration) GetGcpProjectIdOk() (*string, bool)`

GetGcpProjectIdOk returns a tuple with the GcpProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGcpProjectId

`func (o *GatewayCreateMigration) SetGcpProjectId(v string)`

SetGcpProjectId sets GcpProjectId field to given value.

### HasGcpProjectId

`func (o *GatewayCreateMigration) HasGcpProjectId() bool`

HasGcpProjectId returns a boolean if a field has been set.

### GetHashiJson

`func (o *GatewayCreateMigration) GetHashiJson() string`

GetHashiJson returns the HashiJson field if non-nil, zero value otherwise.

### GetHashiJsonOk

`func (o *GatewayCreateMigration) GetHashiJsonOk() (*string, bool)`

GetHashiJsonOk returns a tuple with the HashiJson field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHashiJson

`func (o *GatewayCreateMigration) SetHashiJson(v string)`

SetHashiJson sets HashiJson field to given value.

### HasHashiJson

`func (o *GatewayCreateMigration) HasHashiJson() bool`

HasHashiJson returns a boolean if a field has been set.

### GetHashiMetadataMode

`func (o *GatewayCreateMigration) GetHashiMetadataMode() string`

GetHashiMetadataMode returns the HashiMetadataMode field if non-nil, zero value otherwise.

### GetHashiMetadataModeOk

`func (o *GatewayCreateMigration) GetHashiMetadataModeOk() (*string, bool)`

GetHashiMetadataModeOk returns a tuple with the HashiMetadataMode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHashiMetadataMode

`func (o *GatewayCreateMigration) SetHashiMetadataMode(v string)`

SetHashiMetadataMode sets HashiMetadataMode field to given value.

### HasHashiMetadataMode

`func (o *GatewayCreateMigration) HasHashiMetadataMode() bool`

HasHashiMetadataMode returns a boolean if a field has been set.

### GetHashiNs

`func (o *GatewayCreateMigration) GetHashiNs() []string`

GetHashiNs returns the HashiNs field if non-nil, zero value otherwise.

### GetHashiNsOk

`func (o *GatewayCreateMigration) GetHashiNsOk() (*[]string, bool)`

GetHashiNsOk returns a tuple with the HashiNs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHashiNs

`func (o *GatewayCreateMigration) SetHashiNs(v []string)`

SetHashiNs sets HashiNs field to given value.

### HasHashiNs

`func (o *GatewayCreateMigration) HasHashiNs() bool`

HasHashiNs returns a boolean if a field has been set.

### GetHashiToken

`func (o *GatewayCreateMigration) GetHashiToken() string`

GetHashiToken returns the HashiToken field if non-nil, zero value otherwise.

### GetHashiTokenOk

`func (o *GatewayCreateMigration) GetHashiTokenOk() (*string, bool)`

GetHashiTokenOk returns a tuple with the HashiToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHashiToken

`func (o *GatewayCreateMigration) SetHashiToken(v string)`

SetHashiToken sets HashiToken field to given value.

### HasHashiToken

`func (o *GatewayCreateMigration) HasHashiToken() bool`

HasHashiToken returns a boolean if a field has been set.

### GetHashiUrl

`func (o *GatewayCreateMigration) GetHashiUrl() string`

GetHashiUrl returns the HashiUrl field if non-nil, zero value otherwise.

### GetHashiUrlOk

`func (o *GatewayCreateMigration) GetHashiUrlOk() (*string, bool)`

GetHashiUrlOk returns a tuple with the HashiUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHashiUrl

`func (o *GatewayCreateMigration) SetHashiUrl(v string)`

SetHashiUrl sets HashiUrl field to given value.

### HasHashiUrl

`func (o *GatewayCreateMigration) HasHashiUrl() bool`

HasHashiUrl returns a boolean if a field has been set.

### GetHosts

`func (o *GatewayCreateMigration) GetHosts() string`

GetHosts returns the Hosts field if non-nil, zero value otherwise.

### GetHostsOk

`func (o *GatewayCreateMigration) GetHostsOk() (*string, bool)`

GetHostsOk returns a tuple with the Hosts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHosts

`func (o *GatewayCreateMigration) SetHosts(v string)`

SetHosts sets Hosts field to given value.


### GetJson

`func (o *GatewayCreateMigration) GetJson() bool`

GetJson returns the Json field if non-nil, zero value otherwise.

### GetJsonOk

`func (o *GatewayCreateMigration) GetJsonOk() (*bool, bool)`

GetJsonOk returns a tuple with the Json field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetJson

`func (o *GatewayCreateMigration) SetJson(v bool)`

SetJson sets Json field to given value.

### HasJson

`func (o *GatewayCreateMigration) HasJson() bool`

HasJson returns a boolean if a field has been set.

### GetK8sCaCertificate

`func (o *GatewayCreateMigration) GetK8sCaCertificate() []int32`

GetK8sCaCertificate returns the K8sCaCertificate field if non-nil, zero value otherwise.

### GetK8sCaCertificateOk

`func (o *GatewayCreateMigration) GetK8sCaCertificateOk() (*[]int32, bool)`

GetK8sCaCertificateOk returns a tuple with the K8sCaCertificate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetK8sCaCertificate

`func (o *GatewayCreateMigration) SetK8sCaCertificate(v []int32)`

SetK8sCaCertificate sets K8sCaCertificate field to given value.

### HasK8sCaCertificate

`func (o *GatewayCreateMigration) HasK8sCaCertificate() bool`

HasK8sCaCertificate returns a boolean if a field has been set.

### GetK8sClientCertificate

`func (o *GatewayCreateMigration) GetK8sClientCertificate() []int32`

GetK8sClientCertificate returns the K8sClientCertificate field if non-nil, zero value otherwise.

### GetK8sClientCertificateOk

`func (o *GatewayCreateMigration) GetK8sClientCertificateOk() (*[]int32, bool)`

GetK8sClientCertificateOk returns a tuple with the K8sClientCertificate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetK8sClientCertificate

`func (o *GatewayCreateMigration) SetK8sClientCertificate(v []int32)`

SetK8sClientCertificate sets K8sClientCertificate field to given value.

### HasK8sClientCertificate

`func (o *GatewayCreateMigration) HasK8sClientCertificate() bool`

HasK8sClientCertificate returns a boolean if a field has been set.

### GetK8sClientKey

`func (o *GatewayCreateMigration) GetK8sClientKey() []int32`

GetK8sClientKey returns the K8sClientKey field if non-nil, zero value otherwise.

### GetK8sClientKeyOk

`func (o *GatewayCreateMigration) GetK8sClientKeyOk() (*[]int32, bool)`

GetK8sClientKeyOk returns a tuple with the K8sClientKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetK8sClientKey

`func (o *GatewayCreateMigration) SetK8sClientKey(v []int32)`

SetK8sClientKey sets K8sClientKey field to given value.

### HasK8sClientKey

`func (o *GatewayCreateMigration) HasK8sClientKey() bool`

HasK8sClientKey returns a boolean if a field has been set.

### GetK8sNamespace

`func (o *GatewayCreateMigration) GetK8sNamespace() string`

GetK8sNamespace returns the K8sNamespace field if non-nil, zero value otherwise.

### GetK8sNamespaceOk

`func (o *GatewayCreateMigration) GetK8sNamespaceOk() (*string, bool)`

GetK8sNamespaceOk returns a tuple with the K8sNamespace field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetK8sNamespace

`func (o *GatewayCreateMigration) SetK8sNamespace(v string)`

SetK8sNamespace sets K8sNamespace field to given value.

### HasK8sNamespace

`func (o *GatewayCreateMigration) HasK8sNamespace() bool`

HasK8sNamespace returns a boolean if a field has been set.

### GetK8sPassword

`func (o *GatewayCreateMigration) GetK8sPassword() string`

GetK8sPassword returns the K8sPassword field if non-nil, zero value otherwise.

### GetK8sPasswordOk

`func (o *GatewayCreateMigration) GetK8sPasswordOk() (*string, bool)`

GetK8sPasswordOk returns a tuple with the K8sPassword field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetK8sPassword

`func (o *GatewayCreateMigration) SetK8sPassword(v string)`

SetK8sPassword sets K8sPassword field to given value.

### HasK8sPassword

`func (o *GatewayCreateMigration) HasK8sPassword() bool`

HasK8sPassword returns a boolean if a field has been set.

### GetK8sSkipSystem

`func (o *GatewayCreateMigration) GetK8sSkipSystem() bool`

GetK8sSkipSystem returns the K8sSkipSystem field if non-nil, zero value otherwise.

### GetK8sSkipSystemOk

`func (o *GatewayCreateMigration) GetK8sSkipSystemOk() (*bool, bool)`

GetK8sSkipSystemOk returns a tuple with the K8sSkipSystem field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetK8sSkipSystem

`func (o *GatewayCreateMigration) SetK8sSkipSystem(v bool)`

SetK8sSkipSystem sets K8sSkipSystem field to given value.

### HasK8sSkipSystem

`func (o *GatewayCreateMigration) HasK8sSkipSystem() bool`

HasK8sSkipSystem returns a boolean if a field has been set.

### GetK8sToken

`func (o *GatewayCreateMigration) GetK8sToken() string`

GetK8sToken returns the K8sToken field if non-nil, zero value otherwise.

### GetK8sTokenOk

`func (o *GatewayCreateMigration) GetK8sTokenOk() (*string, bool)`

GetK8sTokenOk returns a tuple with the K8sToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetK8sToken

`func (o *GatewayCreateMigration) SetK8sToken(v string)`

SetK8sToken sets K8sToken field to given value.

### HasK8sToken

`func (o *GatewayCreateMigration) HasK8sToken() bool`

HasK8sToken returns a boolean if a field has been set.

### GetK8sUrl

`func (o *GatewayCreateMigration) GetK8sUrl() string`

GetK8sUrl returns the K8sUrl field if non-nil, zero value otherwise.

### GetK8sUrlOk

`func (o *GatewayCreateMigration) GetK8sUrlOk() (*string, bool)`

GetK8sUrlOk returns a tuple with the K8sUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetK8sUrl

`func (o *GatewayCreateMigration) SetK8sUrl(v string)`

SetK8sUrl sets K8sUrl field to given value.

### HasK8sUrl

`func (o *GatewayCreateMigration) HasK8sUrl() bool`

HasK8sUrl returns a boolean if a field has been set.

### GetK8sUsername

`func (o *GatewayCreateMigration) GetK8sUsername() string`

GetK8sUsername returns the K8sUsername field if non-nil, zero value otherwise.

### GetK8sUsernameOk

`func (o *GatewayCreateMigration) GetK8sUsernameOk() (*string, bool)`

GetK8sUsernameOk returns a tuple with the K8sUsername field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetK8sUsername

`func (o *GatewayCreateMigration) SetK8sUsername(v string)`

SetK8sUsername sets K8sUsername field to given value.

### HasK8sUsername

`func (o *GatewayCreateMigration) HasK8sUsername() bool`

HasK8sUsername returns a boolean if a field has been set.

### GetName

`func (o *GatewayCreateMigration) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *GatewayCreateMigration) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *GatewayCreateMigration) SetName(v string)`

SetName sets Name field to given value.


### GetPasswordLength

`func (o *GatewayCreateMigration) GetPasswordLength() string`

GetPasswordLength returns the PasswordLength field if non-nil, zero value otherwise.

### GetPasswordLengthOk

`func (o *GatewayCreateMigration) GetPasswordLengthOk() (*string, bool)`

GetPasswordLengthOk returns a tuple with the PasswordLength field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPasswordLength

`func (o *GatewayCreateMigration) SetPasswordLength(v string)`

SetPasswordLength sets PasswordLength field to given value.

### HasPasswordLength

`func (o *GatewayCreateMigration) HasPasswordLength() bool`

HasPasswordLength returns a boolean if a field has been set.

### GetPortRanges

`func (o *GatewayCreateMigration) GetPortRanges() string`

GetPortRanges returns the PortRanges field if non-nil, zero value otherwise.

### GetPortRangesOk

`func (o *GatewayCreateMigration) GetPortRangesOk() (*string, bool)`

GetPortRangesOk returns a tuple with the PortRanges field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPortRanges

`func (o *GatewayCreateMigration) SetPortRanges(v string)`

SetPortRanges sets PortRanges field to given value.

### HasPortRanges

`func (o *GatewayCreateMigration) HasPortRanges() bool`

HasPortRanges returns a boolean if a field has been set.

### GetProtectionKey

`func (o *GatewayCreateMigration) GetProtectionKey() string`

GetProtectionKey returns the ProtectionKey field if non-nil, zero value otherwise.

### GetProtectionKeyOk

`func (o *GatewayCreateMigration) GetProtectionKeyOk() (*string, bool)`

GetProtectionKeyOk returns a tuple with the ProtectionKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProtectionKey

`func (o *GatewayCreateMigration) SetProtectionKey(v string)`

SetProtectionKey sets ProtectionKey field to given value.

### HasProtectionKey

`func (o *GatewayCreateMigration) HasProtectionKey() bool`

HasProtectionKey returns a boolean if a field has been set.

### GetScheduleSync

`func (o *GatewayCreateMigration) GetScheduleSync() string`

GetScheduleSync returns the ScheduleSync field if non-nil, zero value otherwise.

### GetScheduleSyncOk

`func (o *GatewayCreateMigration) GetScheduleSyncOk() (*string, bool)`

GetScheduleSyncOk returns a tuple with the ScheduleSync field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScheduleSync

`func (o *GatewayCreateMigration) SetScheduleSync(v string)`

SetScheduleSync sets ScheduleSync field to given value.

### HasScheduleSync

`func (o *GatewayCreateMigration) HasScheduleSync() bool`

HasScheduleSync returns a boolean if a field has been set.

### SetScheduleSyncNil

`func (o *GatewayCreateMigration) SetScheduleSyncNil(b bool)`

 SetScheduleSyncNil sets the value for ScheduleSync to be an explicit nil

### UnsetScheduleSync
`func (o *GatewayCreateMigration) UnsetScheduleSync()`

UnsetScheduleSync ensures that no value is present for ScheduleSync, not even an explicit nil
### GetSiAutoRotate

`func (o *GatewayCreateMigration) GetSiAutoRotate() string`

GetSiAutoRotate returns the SiAutoRotate field if non-nil, zero value otherwise.

### GetSiAutoRotateOk

`func (o *GatewayCreateMigration) GetSiAutoRotateOk() (*string, bool)`

GetSiAutoRotateOk returns a tuple with the SiAutoRotate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSiAutoRotate

`func (o *GatewayCreateMigration) SetSiAutoRotate(v string)`

SetSiAutoRotate sets SiAutoRotate field to given value.

### HasSiAutoRotate

`func (o *GatewayCreateMigration) HasSiAutoRotate() bool`

HasSiAutoRotate returns a boolean if a field has been set.

### GetSiRotationHour

`func (o *GatewayCreateMigration) GetSiRotationHour() int32`

GetSiRotationHour returns the SiRotationHour field if non-nil, zero value otherwise.

### GetSiRotationHourOk

`func (o *GatewayCreateMigration) GetSiRotationHourOk() (*int32, bool)`

GetSiRotationHourOk returns a tuple with the SiRotationHour field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSiRotationHour

`func (o *GatewayCreateMigration) SetSiRotationHour(v int32)`

SetSiRotationHour sets SiRotationHour field to given value.

### HasSiRotationHour

`func (o *GatewayCreateMigration) HasSiRotationHour() bool`

HasSiRotationHour returns a boolean if a field has been set.

### GetSiRotationInterval

`func (o *GatewayCreateMigration) GetSiRotationInterval() int32`

GetSiRotationInterval returns the SiRotationInterval field if non-nil, zero value otherwise.

### GetSiRotationIntervalOk

`func (o *GatewayCreateMigration) GetSiRotationIntervalOk() (*int32, bool)`

GetSiRotationIntervalOk returns a tuple with the SiRotationInterval field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSiRotationInterval

`func (o *GatewayCreateMigration) SetSiRotationInterval(v int32)`

SetSiRotationInterval sets SiRotationInterval field to given value.

### HasSiRotationInterval

`func (o *GatewayCreateMigration) HasSiRotationInterval() bool`

HasSiRotationInterval returns a boolean if a field has been set.

### GetSiSraEnableRdp

`func (o *GatewayCreateMigration) GetSiSraEnableRdp() string`

GetSiSraEnableRdp returns the SiSraEnableRdp field if non-nil, zero value otherwise.

### GetSiSraEnableRdpOk

`func (o *GatewayCreateMigration) GetSiSraEnableRdpOk() (*string, bool)`

GetSiSraEnableRdpOk returns a tuple with the SiSraEnableRdp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSiSraEnableRdp

`func (o *GatewayCreateMigration) SetSiSraEnableRdp(v string)`

SetSiSraEnableRdp sets SiSraEnableRdp field to given value.

### HasSiSraEnableRdp

`func (o *GatewayCreateMigration) HasSiSraEnableRdp() bool`

HasSiSraEnableRdp returns a boolean if a field has been set.

### GetSiTargetName

`func (o *GatewayCreateMigration) GetSiTargetName() string`

GetSiTargetName returns the SiTargetName field if non-nil, zero value otherwise.

### GetSiTargetNameOk

`func (o *GatewayCreateMigration) GetSiTargetNameOk() (*string, bool)`

GetSiTargetNameOk returns a tuple with the SiTargetName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSiTargetName

`func (o *GatewayCreateMigration) SetSiTargetName(v string)`

SetSiTargetName sets SiTargetName field to given value.


### GetSiUserGroups

`func (o *GatewayCreateMigration) GetSiUserGroups() string`

GetSiUserGroups returns the SiUserGroups field if non-nil, zero value otherwise.

### GetSiUserGroupsOk

`func (o *GatewayCreateMigration) GetSiUserGroupsOk() (*string, bool)`

GetSiUserGroupsOk returns a tuple with the SiUserGroups field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSiUserGroups

`func (o *GatewayCreateMigration) SetSiUserGroups(v string)`

SetSiUserGroups sets SiUserGroups field to given value.

### HasSiUserGroups

`func (o *GatewayCreateMigration) HasSiUserGroups() bool`

HasSiUserGroups returns a boolean if a field has been set.

### GetSiUsersIgnore

`func (o *GatewayCreateMigration) GetSiUsersIgnore() string`

GetSiUsersIgnore returns the SiUsersIgnore field if non-nil, zero value otherwise.

### GetSiUsersIgnoreOk

`func (o *GatewayCreateMigration) GetSiUsersIgnoreOk() (*string, bool)`

GetSiUsersIgnoreOk returns a tuple with the SiUsersIgnore field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSiUsersIgnore

`func (o *GatewayCreateMigration) SetSiUsersIgnore(v string)`

SetSiUsersIgnore sets SiUsersIgnore field to given value.

### HasSiUsersIgnore

`func (o *GatewayCreateMigration) HasSiUsersIgnore() bool`

HasSiUsersIgnore returns a boolean if a field has been set.

### GetSiUsersPathTemplate

`func (o *GatewayCreateMigration) GetSiUsersPathTemplate() string`

GetSiUsersPathTemplate returns the SiUsersPathTemplate field if non-nil, zero value otherwise.

### GetSiUsersPathTemplateOk

`func (o *GatewayCreateMigration) GetSiUsersPathTemplateOk() (*string, bool)`

GetSiUsersPathTemplateOk returns a tuple with the SiUsersPathTemplate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSiUsersPathTemplate

`func (o *GatewayCreateMigration) SetSiUsersPathTemplate(v string)`

SetSiUsersPathTemplate sets SiUsersPathTemplate field to given value.


### GetSkipDryRun

`func (o *GatewayCreateMigration) GetSkipDryRun() string`

GetSkipDryRun returns the SkipDryRun field if non-nil, zero value otherwise.

### GetSkipDryRunOk

`func (o *GatewayCreateMigration) GetSkipDryRunOk() (*string, bool)`

GetSkipDryRunOk returns a tuple with the SkipDryRun field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSkipDryRun

`func (o *GatewayCreateMigration) SetSkipDryRun(v string)`

SetSkipDryRun sets SkipDryRun field to given value.

### HasSkipDryRun

`func (o *GatewayCreateMigration) HasSkipDryRun() bool`

HasSkipDryRun returns a boolean if a field has been set.

### GetTargetLocation

`func (o *GatewayCreateMigration) GetTargetLocation() string`

GetTargetLocation returns the TargetLocation field if non-nil, zero value otherwise.

### GetTargetLocationOk

`func (o *GatewayCreateMigration) GetTargetLocationOk() (*string, bool)`

GetTargetLocationOk returns a tuple with the TargetLocation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTargetLocation

`func (o *GatewayCreateMigration) SetTargetLocation(v string)`

SetTargetLocation sets TargetLocation field to given value.


### GetTargetName

`func (o *GatewayCreateMigration) GetTargetName() string`

GetTargetName returns the TargetName field if non-nil, zero value otherwise.

### GetTargetNameOk

`func (o *GatewayCreateMigration) GetTargetNameOk() (*string, bool)`

GetTargetNameOk returns a tuple with the TargetName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTargetName

`func (o *GatewayCreateMigration) SetTargetName(v string)`

SetTargetName sets TargetName field to given value.

### HasTargetName

`func (o *GatewayCreateMigration) HasTargetName() bool`

HasTargetName returns a boolean if a field has been set.

### GetToken

`func (o *GatewayCreateMigration) GetToken() string`

GetToken returns the Token field if non-nil, zero value otherwise.

### GetTokenOk

`func (o *GatewayCreateMigration) GetTokenOk() (*string, bool)`

GetTokenOk returns a tuple with the Token field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetToken

`func (o *GatewayCreateMigration) SetToken(v string)`

SetToken sets Token field to given value.

### HasToken

`func (o *GatewayCreateMigration) HasToken() bool`

HasToken returns a boolean if a field has been set.

### GetType

`func (o *GatewayCreateMigration) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *GatewayCreateMigration) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *GatewayCreateMigration) SetType(v string)`

SetType sets Type field to given value.

### HasType

`func (o *GatewayCreateMigration) HasType() bool`

HasType returns a boolean if a field has been set.

### GetUidToken

`func (o *GatewayCreateMigration) GetUidToken() string`

GetUidToken returns the UidToken field if non-nil, zero value otherwise.

### GetUidTokenOk

`func (o *GatewayCreateMigration) GetUidTokenOk() (*string, bool)`

GetUidTokenOk returns a tuple with the UidToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUidToken

`func (o *GatewayCreateMigration) SetUidToken(v string)`

SetUidToken sets UidToken field to given value.

### HasUidToken

`func (o *GatewayCreateMigration) HasUidToken() bool`

HasUidToken returns a boolean if a field has been set.

### GetUscName

`func (o *GatewayCreateMigration) GetUscName() string`

GetUscName returns the UscName field if non-nil, zero value otherwise.

### GetUscNameOk

`func (o *GatewayCreateMigration) GetUscNameOk() (*string, bool)`

GetUscNameOk returns a tuple with the UscName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUscName

`func (o *GatewayCreateMigration) SetUscName(v string)`

SetUscName sets UscName field to given value.

### HasUscName

`func (o *GatewayCreateMigration) HasUscName() bool`

HasUscName returns a boolean if a field has been set.

### GetUseGwCloudIdentity

`func (o *GatewayCreateMigration) GetUseGwCloudIdentity() bool`

GetUseGwCloudIdentity returns the UseGwCloudIdentity field if non-nil, zero value otherwise.

### GetUseGwCloudIdentityOk

`func (o *GatewayCreateMigration) GetUseGwCloudIdentityOk() (*bool, bool)`

GetUseGwCloudIdentityOk returns a tuple with the UseGwCloudIdentity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUseGwCloudIdentity

`func (o *GatewayCreateMigration) SetUseGwCloudIdentity(v bool)`

SetUseGwCloudIdentity sets UseGwCloudIdentity field to given value.

### HasUseGwCloudIdentity

`func (o *GatewayCreateMigration) HasUseGwCloudIdentity() bool`

HasUseGwCloudIdentity returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


