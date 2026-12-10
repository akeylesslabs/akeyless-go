# UpdateDBTarget

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AzureClientId** | Pointer to **string** | (Optional) Client id (relevant for \&quot;cloud-service-provider\&quot; only) | [optional] 
**AzureClientSecret** | Pointer to **string** | (Optional) Client secret (relevant for \&quot;cloud-service-provider\&quot; only) | [optional] 
**AzureTenantId** | Pointer to **string** | (Optional) Tenant id (relevant for \&quot;cloud-service-provider\&quot; only) | [optional] 
**ClientCertificate** | Pointer to **string** | Client certificate for mutual TLS | [optional] 
**ClientKeyPassphrase** | Pointer to **string** | Client private key passphrase for mutual TLS | [optional] 
**ClientPrivateKey** | Pointer to **string** | Client private key for mutual TLS | [optional] 
**CloudServiceProvider** | Pointer to **string** | (Optional) Cloud service provider (currently only supports Azure) | [optional] 
**ClusterMode** | Pointer to **bool** | Cluster Mode | [optional] 
**Comment** | Pointer to **string** | Deprecated - use description | [optional] 
**ConnectionType** | **string** | Type of connection to mssql database [credentials/cloud-identity/wallet/parent-target] | [default to "credentials"]
**DbName** | Pointer to **string** |  | [optional] 
**DbServerCertificates** | Pointer to **string** | (Optional) DB server certificates | [optional] 
**DbServerName** | Pointer to **string** | (Optional) Server name for certificate verification | [optional] 
**DbType** | **string** |  | 
**Description** | Pointer to **string** | Description of the object | [optional] 
**EnableMtls** | Pointer to **bool** | Enable mutual TLS | [optional] 
**Host** | Pointer to **string** |  | [optional] 
**Json** | Pointer to **bool** | Set output format to JSON | [optional] [default to false]
**KeepPrevVersion** | Pointer to **string** | Whether to keep previous version [true/false]. If not set, use default according to account settings | [optional] 
**Key** | Pointer to **string** | The name of a key that used to encrypt the target secret value (if empty, the account default protectionKey key will be used) | [optional] 
**LockOnRead** | Pointer to **string** | Lock this secret after each successful value read | [optional] 
**LockTtl** | Pointer to **string** | Lock TTL in minutes | [optional] 
**MaxVersions** | Pointer to **string** | Set the maximum number of versions, limited by the account settings defaults. | [optional] 
**MongodbAtlas** | Pointer to **bool** |  | [optional] 
**MongodbAtlasApiPrivateKey** | Pointer to **string** | MongoDB Atlas private key | [optional] 
**MongodbAtlasApiPublicKey** | Pointer to **string** | MongoDB Atlas public key | [optional] 
**MongodbAtlasProjectId** | Pointer to **string** | MongoDB Atlas project ID | [optional] 
**MongodbDefaultAuthDb** | Pointer to **string** | MongoDB server default authentication database | [optional] 
**MongodbUriOptions** | Pointer to **string** | MongoDB server URI options | [optional] 
**Name** | **string** | Target name | 
**NewName** | Pointer to **string** | New target name | [optional] 
**OracleFailoverTimeout** | Pointer to **int64** | Connection timeout per host in seconds, 1-60 (default 3). Requires --oracle-standby-host. | [optional] 
**OracleServiceName** | Pointer to **string** | Oracle db service name | [optional] 
**OracleStandbyHost** | Pointer to **string** | Standby DB host. Setting it turns on Primary + Standby mode. On update, the standby flags replace the stored standby. | [optional] 
**OracleStandbyPort** | Pointer to **string** |  | [optional] [default to "the primary port). Requires --oracle-standby-host."]
**OracleStandbyRemove** | Pointer to **bool** | Remove the standby and return the target to Single Host mode (update only). | [optional] 
**OracleStandbyService** | Pointer to **string** |  | [optional] [default to "--oracle-service-name). Requires --oracle-standby-host."]
**OracleWalletLoginType** | Pointer to **string** | Oracle Wallet login type (password/mtls) | [optional] 
**OracleWalletP12FileData** | Pointer to **string** | Oracle wallet p12 file data in base64 | [optional] 
**OracleWalletSsoFileData** | Pointer to **string** | Oracle wallet sso file data in base64 | [optional] 
**ParentTargetName** | Pointer to **string** | Name of the parent target, relevant only when connection-type is parent-target | [optional] 
**Port** | Pointer to **string** |  | [optional] 
**Pwd** | Pointer to **string** |  | [optional] 
**RotateOnUnlock** | Pointer to **string** | Rotate this secret after it is unlocked | [optional] 
**SkipServerNameValidation** | Pointer to **string** | (Optional) Skip server name verification | [optional] 
**SnowflakeAccount** | Pointer to **string** |  | [optional] 
**SnowflakeApiPrivateKey** | Pointer to **string** | RSA Private key (base64 encoded) | [optional] 
**SnowflakeApiPrivateKeyPassword** | Pointer to **string** | The Private key passphrase | [optional] 
**Ssl** | Pointer to **bool** | Enable/Disable SSL [true/false] | [optional] [default to false]
**SslCertificate** | Pointer to **string** | SSL connection certificate | [optional] 
**Token** | Pointer to **string** | Authentication token (see &#x60;/auth&#x60; and &#x60;/configure&#x60;) | [optional] 
**UidToken** | Pointer to **string** | The universal identity token, Required only for universal_identity authentication | [optional] 
**UpdateVersion** | Pointer to **bool** | Deprecated | [optional] 
**UserName** | Pointer to **string** |  | [optional] 

## Methods

### NewUpdateDBTarget

`func NewUpdateDBTarget(connectionType string, dbType string, name string, ) *UpdateDBTarget`

NewUpdateDBTarget instantiates a new UpdateDBTarget object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUpdateDBTargetWithDefaults

`func NewUpdateDBTargetWithDefaults() *UpdateDBTarget`

NewUpdateDBTargetWithDefaults instantiates a new UpdateDBTarget object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAzureClientId

`func (o *UpdateDBTarget) GetAzureClientId() string`

GetAzureClientId returns the AzureClientId field if non-nil, zero value otherwise.

### GetAzureClientIdOk

`func (o *UpdateDBTarget) GetAzureClientIdOk() (*string, bool)`

GetAzureClientIdOk returns a tuple with the AzureClientId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAzureClientId

`func (o *UpdateDBTarget) SetAzureClientId(v string)`

SetAzureClientId sets AzureClientId field to given value.

### HasAzureClientId

`func (o *UpdateDBTarget) HasAzureClientId() bool`

HasAzureClientId returns a boolean if a field has been set.

### GetAzureClientSecret

`func (o *UpdateDBTarget) GetAzureClientSecret() string`

GetAzureClientSecret returns the AzureClientSecret field if non-nil, zero value otherwise.

### GetAzureClientSecretOk

`func (o *UpdateDBTarget) GetAzureClientSecretOk() (*string, bool)`

GetAzureClientSecretOk returns a tuple with the AzureClientSecret field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAzureClientSecret

`func (o *UpdateDBTarget) SetAzureClientSecret(v string)`

SetAzureClientSecret sets AzureClientSecret field to given value.

### HasAzureClientSecret

`func (o *UpdateDBTarget) HasAzureClientSecret() bool`

HasAzureClientSecret returns a boolean if a field has been set.

### GetAzureTenantId

`func (o *UpdateDBTarget) GetAzureTenantId() string`

GetAzureTenantId returns the AzureTenantId field if non-nil, zero value otherwise.

### GetAzureTenantIdOk

`func (o *UpdateDBTarget) GetAzureTenantIdOk() (*string, bool)`

GetAzureTenantIdOk returns a tuple with the AzureTenantId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAzureTenantId

`func (o *UpdateDBTarget) SetAzureTenantId(v string)`

SetAzureTenantId sets AzureTenantId field to given value.

### HasAzureTenantId

`func (o *UpdateDBTarget) HasAzureTenantId() bool`

HasAzureTenantId returns a boolean if a field has been set.

### GetClientCertificate

`func (o *UpdateDBTarget) GetClientCertificate() string`

GetClientCertificate returns the ClientCertificate field if non-nil, zero value otherwise.

### GetClientCertificateOk

`func (o *UpdateDBTarget) GetClientCertificateOk() (*string, bool)`

GetClientCertificateOk returns a tuple with the ClientCertificate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientCertificate

`func (o *UpdateDBTarget) SetClientCertificate(v string)`

SetClientCertificate sets ClientCertificate field to given value.

### HasClientCertificate

`func (o *UpdateDBTarget) HasClientCertificate() bool`

HasClientCertificate returns a boolean if a field has been set.

### GetClientKeyPassphrase

`func (o *UpdateDBTarget) GetClientKeyPassphrase() string`

GetClientKeyPassphrase returns the ClientKeyPassphrase field if non-nil, zero value otherwise.

### GetClientKeyPassphraseOk

`func (o *UpdateDBTarget) GetClientKeyPassphraseOk() (*string, bool)`

GetClientKeyPassphraseOk returns a tuple with the ClientKeyPassphrase field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientKeyPassphrase

`func (o *UpdateDBTarget) SetClientKeyPassphrase(v string)`

SetClientKeyPassphrase sets ClientKeyPassphrase field to given value.

### HasClientKeyPassphrase

`func (o *UpdateDBTarget) HasClientKeyPassphrase() bool`

HasClientKeyPassphrase returns a boolean if a field has been set.

### GetClientPrivateKey

`func (o *UpdateDBTarget) GetClientPrivateKey() string`

GetClientPrivateKey returns the ClientPrivateKey field if non-nil, zero value otherwise.

### GetClientPrivateKeyOk

`func (o *UpdateDBTarget) GetClientPrivateKeyOk() (*string, bool)`

GetClientPrivateKeyOk returns a tuple with the ClientPrivateKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientPrivateKey

`func (o *UpdateDBTarget) SetClientPrivateKey(v string)`

SetClientPrivateKey sets ClientPrivateKey field to given value.

### HasClientPrivateKey

`func (o *UpdateDBTarget) HasClientPrivateKey() bool`

HasClientPrivateKey returns a boolean if a field has been set.

### GetCloudServiceProvider

`func (o *UpdateDBTarget) GetCloudServiceProvider() string`

GetCloudServiceProvider returns the CloudServiceProvider field if non-nil, zero value otherwise.

### GetCloudServiceProviderOk

`func (o *UpdateDBTarget) GetCloudServiceProviderOk() (*string, bool)`

GetCloudServiceProviderOk returns a tuple with the CloudServiceProvider field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCloudServiceProvider

`func (o *UpdateDBTarget) SetCloudServiceProvider(v string)`

SetCloudServiceProvider sets CloudServiceProvider field to given value.

### HasCloudServiceProvider

`func (o *UpdateDBTarget) HasCloudServiceProvider() bool`

HasCloudServiceProvider returns a boolean if a field has been set.

### GetClusterMode

`func (o *UpdateDBTarget) GetClusterMode() bool`

GetClusterMode returns the ClusterMode field if non-nil, zero value otherwise.

### GetClusterModeOk

`func (o *UpdateDBTarget) GetClusterModeOk() (*bool, bool)`

GetClusterModeOk returns a tuple with the ClusterMode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClusterMode

`func (o *UpdateDBTarget) SetClusterMode(v bool)`

SetClusterMode sets ClusterMode field to given value.

### HasClusterMode

`func (o *UpdateDBTarget) HasClusterMode() bool`

HasClusterMode returns a boolean if a field has been set.

### GetComment

`func (o *UpdateDBTarget) GetComment() string`

GetComment returns the Comment field if non-nil, zero value otherwise.

### GetCommentOk

`func (o *UpdateDBTarget) GetCommentOk() (*string, bool)`

GetCommentOk returns a tuple with the Comment field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComment

`func (o *UpdateDBTarget) SetComment(v string)`

SetComment sets Comment field to given value.

### HasComment

`func (o *UpdateDBTarget) HasComment() bool`

HasComment returns a boolean if a field has been set.

### GetConnectionType

`func (o *UpdateDBTarget) GetConnectionType() string`

GetConnectionType returns the ConnectionType field if non-nil, zero value otherwise.

### GetConnectionTypeOk

`func (o *UpdateDBTarget) GetConnectionTypeOk() (*string, bool)`

GetConnectionTypeOk returns a tuple with the ConnectionType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConnectionType

`func (o *UpdateDBTarget) SetConnectionType(v string)`

SetConnectionType sets ConnectionType field to given value.


### GetDbName

`func (o *UpdateDBTarget) GetDbName() string`

GetDbName returns the DbName field if non-nil, zero value otherwise.

### GetDbNameOk

`func (o *UpdateDBTarget) GetDbNameOk() (*string, bool)`

GetDbNameOk returns a tuple with the DbName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDbName

`func (o *UpdateDBTarget) SetDbName(v string)`

SetDbName sets DbName field to given value.

### HasDbName

`func (o *UpdateDBTarget) HasDbName() bool`

HasDbName returns a boolean if a field has been set.

### GetDbServerCertificates

`func (o *UpdateDBTarget) GetDbServerCertificates() string`

GetDbServerCertificates returns the DbServerCertificates field if non-nil, zero value otherwise.

### GetDbServerCertificatesOk

`func (o *UpdateDBTarget) GetDbServerCertificatesOk() (*string, bool)`

GetDbServerCertificatesOk returns a tuple with the DbServerCertificates field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDbServerCertificates

`func (o *UpdateDBTarget) SetDbServerCertificates(v string)`

SetDbServerCertificates sets DbServerCertificates field to given value.

### HasDbServerCertificates

`func (o *UpdateDBTarget) HasDbServerCertificates() bool`

HasDbServerCertificates returns a boolean if a field has been set.

### GetDbServerName

`func (o *UpdateDBTarget) GetDbServerName() string`

GetDbServerName returns the DbServerName field if non-nil, zero value otherwise.

### GetDbServerNameOk

`func (o *UpdateDBTarget) GetDbServerNameOk() (*string, bool)`

GetDbServerNameOk returns a tuple with the DbServerName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDbServerName

`func (o *UpdateDBTarget) SetDbServerName(v string)`

SetDbServerName sets DbServerName field to given value.

### HasDbServerName

`func (o *UpdateDBTarget) HasDbServerName() bool`

HasDbServerName returns a boolean if a field has been set.

### GetDbType

`func (o *UpdateDBTarget) GetDbType() string`

GetDbType returns the DbType field if non-nil, zero value otherwise.

### GetDbTypeOk

`func (o *UpdateDBTarget) GetDbTypeOk() (*string, bool)`

GetDbTypeOk returns a tuple with the DbType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDbType

`func (o *UpdateDBTarget) SetDbType(v string)`

SetDbType sets DbType field to given value.


### GetDescription

`func (o *UpdateDBTarget) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *UpdateDBTarget) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *UpdateDBTarget) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *UpdateDBTarget) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetEnableMtls

`func (o *UpdateDBTarget) GetEnableMtls() bool`

GetEnableMtls returns the EnableMtls field if non-nil, zero value otherwise.

### GetEnableMtlsOk

`func (o *UpdateDBTarget) GetEnableMtlsOk() (*bool, bool)`

GetEnableMtlsOk returns a tuple with the EnableMtls field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnableMtls

`func (o *UpdateDBTarget) SetEnableMtls(v bool)`

SetEnableMtls sets EnableMtls field to given value.

### HasEnableMtls

`func (o *UpdateDBTarget) HasEnableMtls() bool`

HasEnableMtls returns a boolean if a field has been set.

### GetHost

`func (o *UpdateDBTarget) GetHost() string`

GetHost returns the Host field if non-nil, zero value otherwise.

### GetHostOk

`func (o *UpdateDBTarget) GetHostOk() (*string, bool)`

GetHostOk returns a tuple with the Host field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHost

`func (o *UpdateDBTarget) SetHost(v string)`

SetHost sets Host field to given value.

### HasHost

`func (o *UpdateDBTarget) HasHost() bool`

HasHost returns a boolean if a field has been set.

### GetJson

`func (o *UpdateDBTarget) GetJson() bool`

GetJson returns the Json field if non-nil, zero value otherwise.

### GetJsonOk

`func (o *UpdateDBTarget) GetJsonOk() (*bool, bool)`

GetJsonOk returns a tuple with the Json field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetJson

`func (o *UpdateDBTarget) SetJson(v bool)`

SetJson sets Json field to given value.

### HasJson

`func (o *UpdateDBTarget) HasJson() bool`

HasJson returns a boolean if a field has been set.

### GetKeepPrevVersion

`func (o *UpdateDBTarget) GetKeepPrevVersion() string`

GetKeepPrevVersion returns the KeepPrevVersion field if non-nil, zero value otherwise.

### GetKeepPrevVersionOk

`func (o *UpdateDBTarget) GetKeepPrevVersionOk() (*string, bool)`

GetKeepPrevVersionOk returns a tuple with the KeepPrevVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKeepPrevVersion

`func (o *UpdateDBTarget) SetKeepPrevVersion(v string)`

SetKeepPrevVersion sets KeepPrevVersion field to given value.

### HasKeepPrevVersion

`func (o *UpdateDBTarget) HasKeepPrevVersion() bool`

HasKeepPrevVersion returns a boolean if a field has been set.

### GetKey

`func (o *UpdateDBTarget) GetKey() string`

GetKey returns the Key field if non-nil, zero value otherwise.

### GetKeyOk

`func (o *UpdateDBTarget) GetKeyOk() (*string, bool)`

GetKeyOk returns a tuple with the Key field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKey

`func (o *UpdateDBTarget) SetKey(v string)`

SetKey sets Key field to given value.

### HasKey

`func (o *UpdateDBTarget) HasKey() bool`

HasKey returns a boolean if a field has been set.

### GetLockOnRead

`func (o *UpdateDBTarget) GetLockOnRead() string`

GetLockOnRead returns the LockOnRead field if non-nil, zero value otherwise.

### GetLockOnReadOk

`func (o *UpdateDBTarget) GetLockOnReadOk() (*string, bool)`

GetLockOnReadOk returns a tuple with the LockOnRead field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLockOnRead

`func (o *UpdateDBTarget) SetLockOnRead(v string)`

SetLockOnRead sets LockOnRead field to given value.

### HasLockOnRead

`func (o *UpdateDBTarget) HasLockOnRead() bool`

HasLockOnRead returns a boolean if a field has been set.

### GetLockTtl

`func (o *UpdateDBTarget) GetLockTtl() string`

GetLockTtl returns the LockTtl field if non-nil, zero value otherwise.

### GetLockTtlOk

`func (o *UpdateDBTarget) GetLockTtlOk() (*string, bool)`

GetLockTtlOk returns a tuple with the LockTtl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLockTtl

`func (o *UpdateDBTarget) SetLockTtl(v string)`

SetLockTtl sets LockTtl field to given value.

### HasLockTtl

`func (o *UpdateDBTarget) HasLockTtl() bool`

HasLockTtl returns a boolean if a field has been set.

### GetMaxVersions

`func (o *UpdateDBTarget) GetMaxVersions() string`

GetMaxVersions returns the MaxVersions field if non-nil, zero value otherwise.

### GetMaxVersionsOk

`func (o *UpdateDBTarget) GetMaxVersionsOk() (*string, bool)`

GetMaxVersionsOk returns a tuple with the MaxVersions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaxVersions

`func (o *UpdateDBTarget) SetMaxVersions(v string)`

SetMaxVersions sets MaxVersions field to given value.

### HasMaxVersions

`func (o *UpdateDBTarget) HasMaxVersions() bool`

HasMaxVersions returns a boolean if a field has been set.

### GetMongodbAtlas

`func (o *UpdateDBTarget) GetMongodbAtlas() bool`

GetMongodbAtlas returns the MongodbAtlas field if non-nil, zero value otherwise.

### GetMongodbAtlasOk

`func (o *UpdateDBTarget) GetMongodbAtlasOk() (*bool, bool)`

GetMongodbAtlasOk returns a tuple with the MongodbAtlas field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMongodbAtlas

`func (o *UpdateDBTarget) SetMongodbAtlas(v bool)`

SetMongodbAtlas sets MongodbAtlas field to given value.

### HasMongodbAtlas

`func (o *UpdateDBTarget) HasMongodbAtlas() bool`

HasMongodbAtlas returns a boolean if a field has been set.

### GetMongodbAtlasApiPrivateKey

`func (o *UpdateDBTarget) GetMongodbAtlasApiPrivateKey() string`

GetMongodbAtlasApiPrivateKey returns the MongodbAtlasApiPrivateKey field if non-nil, zero value otherwise.

### GetMongodbAtlasApiPrivateKeyOk

`func (o *UpdateDBTarget) GetMongodbAtlasApiPrivateKeyOk() (*string, bool)`

GetMongodbAtlasApiPrivateKeyOk returns a tuple with the MongodbAtlasApiPrivateKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMongodbAtlasApiPrivateKey

`func (o *UpdateDBTarget) SetMongodbAtlasApiPrivateKey(v string)`

SetMongodbAtlasApiPrivateKey sets MongodbAtlasApiPrivateKey field to given value.

### HasMongodbAtlasApiPrivateKey

`func (o *UpdateDBTarget) HasMongodbAtlasApiPrivateKey() bool`

HasMongodbAtlasApiPrivateKey returns a boolean if a field has been set.

### GetMongodbAtlasApiPublicKey

`func (o *UpdateDBTarget) GetMongodbAtlasApiPublicKey() string`

GetMongodbAtlasApiPublicKey returns the MongodbAtlasApiPublicKey field if non-nil, zero value otherwise.

### GetMongodbAtlasApiPublicKeyOk

`func (o *UpdateDBTarget) GetMongodbAtlasApiPublicKeyOk() (*string, bool)`

GetMongodbAtlasApiPublicKeyOk returns a tuple with the MongodbAtlasApiPublicKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMongodbAtlasApiPublicKey

`func (o *UpdateDBTarget) SetMongodbAtlasApiPublicKey(v string)`

SetMongodbAtlasApiPublicKey sets MongodbAtlasApiPublicKey field to given value.

### HasMongodbAtlasApiPublicKey

`func (o *UpdateDBTarget) HasMongodbAtlasApiPublicKey() bool`

HasMongodbAtlasApiPublicKey returns a boolean if a field has been set.

### GetMongodbAtlasProjectId

`func (o *UpdateDBTarget) GetMongodbAtlasProjectId() string`

GetMongodbAtlasProjectId returns the MongodbAtlasProjectId field if non-nil, zero value otherwise.

### GetMongodbAtlasProjectIdOk

`func (o *UpdateDBTarget) GetMongodbAtlasProjectIdOk() (*string, bool)`

GetMongodbAtlasProjectIdOk returns a tuple with the MongodbAtlasProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMongodbAtlasProjectId

`func (o *UpdateDBTarget) SetMongodbAtlasProjectId(v string)`

SetMongodbAtlasProjectId sets MongodbAtlasProjectId field to given value.

### HasMongodbAtlasProjectId

`func (o *UpdateDBTarget) HasMongodbAtlasProjectId() bool`

HasMongodbAtlasProjectId returns a boolean if a field has been set.

### GetMongodbDefaultAuthDb

`func (o *UpdateDBTarget) GetMongodbDefaultAuthDb() string`

GetMongodbDefaultAuthDb returns the MongodbDefaultAuthDb field if non-nil, zero value otherwise.

### GetMongodbDefaultAuthDbOk

`func (o *UpdateDBTarget) GetMongodbDefaultAuthDbOk() (*string, bool)`

GetMongodbDefaultAuthDbOk returns a tuple with the MongodbDefaultAuthDb field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMongodbDefaultAuthDb

`func (o *UpdateDBTarget) SetMongodbDefaultAuthDb(v string)`

SetMongodbDefaultAuthDb sets MongodbDefaultAuthDb field to given value.

### HasMongodbDefaultAuthDb

`func (o *UpdateDBTarget) HasMongodbDefaultAuthDb() bool`

HasMongodbDefaultAuthDb returns a boolean if a field has been set.

### GetMongodbUriOptions

`func (o *UpdateDBTarget) GetMongodbUriOptions() string`

GetMongodbUriOptions returns the MongodbUriOptions field if non-nil, zero value otherwise.

### GetMongodbUriOptionsOk

`func (o *UpdateDBTarget) GetMongodbUriOptionsOk() (*string, bool)`

GetMongodbUriOptionsOk returns a tuple with the MongodbUriOptions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMongodbUriOptions

`func (o *UpdateDBTarget) SetMongodbUriOptions(v string)`

SetMongodbUriOptions sets MongodbUriOptions field to given value.

### HasMongodbUriOptions

`func (o *UpdateDBTarget) HasMongodbUriOptions() bool`

HasMongodbUriOptions returns a boolean if a field has been set.

### GetName

`func (o *UpdateDBTarget) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *UpdateDBTarget) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *UpdateDBTarget) SetName(v string)`

SetName sets Name field to given value.


### GetNewName

`func (o *UpdateDBTarget) GetNewName() string`

GetNewName returns the NewName field if non-nil, zero value otherwise.

### GetNewNameOk

`func (o *UpdateDBTarget) GetNewNameOk() (*string, bool)`

GetNewNameOk returns a tuple with the NewName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNewName

`func (o *UpdateDBTarget) SetNewName(v string)`

SetNewName sets NewName field to given value.

### HasNewName

`func (o *UpdateDBTarget) HasNewName() bool`

HasNewName returns a boolean if a field has been set.

### GetOracleFailoverTimeout

`func (o *UpdateDBTarget) GetOracleFailoverTimeout() int64`

GetOracleFailoverTimeout returns the OracleFailoverTimeout field if non-nil, zero value otherwise.

### GetOracleFailoverTimeoutOk

`func (o *UpdateDBTarget) GetOracleFailoverTimeoutOk() (*int64, bool)`

GetOracleFailoverTimeoutOk returns a tuple with the OracleFailoverTimeout field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOracleFailoverTimeout

`func (o *UpdateDBTarget) SetOracleFailoverTimeout(v int64)`

SetOracleFailoverTimeout sets OracleFailoverTimeout field to given value.

### HasOracleFailoverTimeout

`func (o *UpdateDBTarget) HasOracleFailoverTimeout() bool`

HasOracleFailoverTimeout returns a boolean if a field has been set.

### GetOracleServiceName

`func (o *UpdateDBTarget) GetOracleServiceName() string`

GetOracleServiceName returns the OracleServiceName field if non-nil, zero value otherwise.

### GetOracleServiceNameOk

`func (o *UpdateDBTarget) GetOracleServiceNameOk() (*string, bool)`

GetOracleServiceNameOk returns a tuple with the OracleServiceName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOracleServiceName

`func (o *UpdateDBTarget) SetOracleServiceName(v string)`

SetOracleServiceName sets OracleServiceName field to given value.

### HasOracleServiceName

`func (o *UpdateDBTarget) HasOracleServiceName() bool`

HasOracleServiceName returns a boolean if a field has been set.

### GetOracleStandbyHost

`func (o *UpdateDBTarget) GetOracleStandbyHost() string`

GetOracleStandbyHost returns the OracleStandbyHost field if non-nil, zero value otherwise.

### GetOracleStandbyHostOk

`func (o *UpdateDBTarget) GetOracleStandbyHostOk() (*string, bool)`

GetOracleStandbyHostOk returns a tuple with the OracleStandbyHost field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOracleStandbyHost

`func (o *UpdateDBTarget) SetOracleStandbyHost(v string)`

SetOracleStandbyHost sets OracleStandbyHost field to given value.

### HasOracleStandbyHost

`func (o *UpdateDBTarget) HasOracleStandbyHost() bool`

HasOracleStandbyHost returns a boolean if a field has been set.

### GetOracleStandbyPort

`func (o *UpdateDBTarget) GetOracleStandbyPort() string`

GetOracleStandbyPort returns the OracleStandbyPort field if non-nil, zero value otherwise.

### GetOracleStandbyPortOk

`func (o *UpdateDBTarget) GetOracleStandbyPortOk() (*string, bool)`

GetOracleStandbyPortOk returns a tuple with the OracleStandbyPort field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOracleStandbyPort

`func (o *UpdateDBTarget) SetOracleStandbyPort(v string)`

SetOracleStandbyPort sets OracleStandbyPort field to given value.

### HasOracleStandbyPort

`func (o *UpdateDBTarget) HasOracleStandbyPort() bool`

HasOracleStandbyPort returns a boolean if a field has been set.

### GetOracleStandbyRemove

`func (o *UpdateDBTarget) GetOracleStandbyRemove() bool`

GetOracleStandbyRemove returns the OracleStandbyRemove field if non-nil, zero value otherwise.

### GetOracleStandbyRemoveOk

`func (o *UpdateDBTarget) GetOracleStandbyRemoveOk() (*bool, bool)`

GetOracleStandbyRemoveOk returns a tuple with the OracleStandbyRemove field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOracleStandbyRemove

`func (o *UpdateDBTarget) SetOracleStandbyRemove(v bool)`

SetOracleStandbyRemove sets OracleStandbyRemove field to given value.

### HasOracleStandbyRemove

`func (o *UpdateDBTarget) HasOracleStandbyRemove() bool`

HasOracleStandbyRemove returns a boolean if a field has been set.

### GetOracleStandbyService

`func (o *UpdateDBTarget) GetOracleStandbyService() string`

GetOracleStandbyService returns the OracleStandbyService field if non-nil, zero value otherwise.

### GetOracleStandbyServiceOk

`func (o *UpdateDBTarget) GetOracleStandbyServiceOk() (*string, bool)`

GetOracleStandbyServiceOk returns a tuple with the OracleStandbyService field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOracleStandbyService

`func (o *UpdateDBTarget) SetOracleStandbyService(v string)`

SetOracleStandbyService sets OracleStandbyService field to given value.

### HasOracleStandbyService

`func (o *UpdateDBTarget) HasOracleStandbyService() bool`

HasOracleStandbyService returns a boolean if a field has been set.

### GetOracleWalletLoginType

`func (o *UpdateDBTarget) GetOracleWalletLoginType() string`

GetOracleWalletLoginType returns the OracleWalletLoginType field if non-nil, zero value otherwise.

### GetOracleWalletLoginTypeOk

`func (o *UpdateDBTarget) GetOracleWalletLoginTypeOk() (*string, bool)`

GetOracleWalletLoginTypeOk returns a tuple with the OracleWalletLoginType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOracleWalletLoginType

`func (o *UpdateDBTarget) SetOracleWalletLoginType(v string)`

SetOracleWalletLoginType sets OracleWalletLoginType field to given value.

### HasOracleWalletLoginType

`func (o *UpdateDBTarget) HasOracleWalletLoginType() bool`

HasOracleWalletLoginType returns a boolean if a field has been set.

### GetOracleWalletP12FileData

`func (o *UpdateDBTarget) GetOracleWalletP12FileData() string`

GetOracleWalletP12FileData returns the OracleWalletP12FileData field if non-nil, zero value otherwise.

### GetOracleWalletP12FileDataOk

`func (o *UpdateDBTarget) GetOracleWalletP12FileDataOk() (*string, bool)`

GetOracleWalletP12FileDataOk returns a tuple with the OracleWalletP12FileData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOracleWalletP12FileData

`func (o *UpdateDBTarget) SetOracleWalletP12FileData(v string)`

SetOracleWalletP12FileData sets OracleWalletP12FileData field to given value.

### HasOracleWalletP12FileData

`func (o *UpdateDBTarget) HasOracleWalletP12FileData() bool`

HasOracleWalletP12FileData returns a boolean if a field has been set.

### GetOracleWalletSsoFileData

`func (o *UpdateDBTarget) GetOracleWalletSsoFileData() string`

GetOracleWalletSsoFileData returns the OracleWalletSsoFileData field if non-nil, zero value otherwise.

### GetOracleWalletSsoFileDataOk

`func (o *UpdateDBTarget) GetOracleWalletSsoFileDataOk() (*string, bool)`

GetOracleWalletSsoFileDataOk returns a tuple with the OracleWalletSsoFileData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOracleWalletSsoFileData

`func (o *UpdateDBTarget) SetOracleWalletSsoFileData(v string)`

SetOracleWalletSsoFileData sets OracleWalletSsoFileData field to given value.

### HasOracleWalletSsoFileData

`func (o *UpdateDBTarget) HasOracleWalletSsoFileData() bool`

HasOracleWalletSsoFileData returns a boolean if a field has been set.

### GetParentTargetName

`func (o *UpdateDBTarget) GetParentTargetName() string`

GetParentTargetName returns the ParentTargetName field if non-nil, zero value otherwise.

### GetParentTargetNameOk

`func (o *UpdateDBTarget) GetParentTargetNameOk() (*string, bool)`

GetParentTargetNameOk returns a tuple with the ParentTargetName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetParentTargetName

`func (o *UpdateDBTarget) SetParentTargetName(v string)`

SetParentTargetName sets ParentTargetName field to given value.

### HasParentTargetName

`func (o *UpdateDBTarget) HasParentTargetName() bool`

HasParentTargetName returns a boolean if a field has been set.

### GetPort

`func (o *UpdateDBTarget) GetPort() string`

GetPort returns the Port field if non-nil, zero value otherwise.

### GetPortOk

`func (o *UpdateDBTarget) GetPortOk() (*string, bool)`

GetPortOk returns a tuple with the Port field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPort

`func (o *UpdateDBTarget) SetPort(v string)`

SetPort sets Port field to given value.

### HasPort

`func (o *UpdateDBTarget) HasPort() bool`

HasPort returns a boolean if a field has been set.

### GetPwd

`func (o *UpdateDBTarget) GetPwd() string`

GetPwd returns the Pwd field if non-nil, zero value otherwise.

### GetPwdOk

`func (o *UpdateDBTarget) GetPwdOk() (*string, bool)`

GetPwdOk returns a tuple with the Pwd field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPwd

`func (o *UpdateDBTarget) SetPwd(v string)`

SetPwd sets Pwd field to given value.

### HasPwd

`func (o *UpdateDBTarget) HasPwd() bool`

HasPwd returns a boolean if a field has been set.

### GetRotateOnUnlock

`func (o *UpdateDBTarget) GetRotateOnUnlock() string`

GetRotateOnUnlock returns the RotateOnUnlock field if non-nil, zero value otherwise.

### GetRotateOnUnlockOk

`func (o *UpdateDBTarget) GetRotateOnUnlockOk() (*string, bool)`

GetRotateOnUnlockOk returns a tuple with the RotateOnUnlock field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRotateOnUnlock

`func (o *UpdateDBTarget) SetRotateOnUnlock(v string)`

SetRotateOnUnlock sets RotateOnUnlock field to given value.

### HasRotateOnUnlock

`func (o *UpdateDBTarget) HasRotateOnUnlock() bool`

HasRotateOnUnlock returns a boolean if a field has been set.

### GetSkipServerNameValidation

`func (o *UpdateDBTarget) GetSkipServerNameValidation() string`

GetSkipServerNameValidation returns the SkipServerNameValidation field if non-nil, zero value otherwise.

### GetSkipServerNameValidationOk

`func (o *UpdateDBTarget) GetSkipServerNameValidationOk() (*string, bool)`

GetSkipServerNameValidationOk returns a tuple with the SkipServerNameValidation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSkipServerNameValidation

`func (o *UpdateDBTarget) SetSkipServerNameValidation(v string)`

SetSkipServerNameValidation sets SkipServerNameValidation field to given value.

### HasSkipServerNameValidation

`func (o *UpdateDBTarget) HasSkipServerNameValidation() bool`

HasSkipServerNameValidation returns a boolean if a field has been set.

### GetSnowflakeAccount

`func (o *UpdateDBTarget) GetSnowflakeAccount() string`

GetSnowflakeAccount returns the SnowflakeAccount field if non-nil, zero value otherwise.

### GetSnowflakeAccountOk

`func (o *UpdateDBTarget) GetSnowflakeAccountOk() (*string, bool)`

GetSnowflakeAccountOk returns a tuple with the SnowflakeAccount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSnowflakeAccount

`func (o *UpdateDBTarget) SetSnowflakeAccount(v string)`

SetSnowflakeAccount sets SnowflakeAccount field to given value.

### HasSnowflakeAccount

`func (o *UpdateDBTarget) HasSnowflakeAccount() bool`

HasSnowflakeAccount returns a boolean if a field has been set.

### GetSnowflakeApiPrivateKey

`func (o *UpdateDBTarget) GetSnowflakeApiPrivateKey() string`

GetSnowflakeApiPrivateKey returns the SnowflakeApiPrivateKey field if non-nil, zero value otherwise.

### GetSnowflakeApiPrivateKeyOk

`func (o *UpdateDBTarget) GetSnowflakeApiPrivateKeyOk() (*string, bool)`

GetSnowflakeApiPrivateKeyOk returns a tuple with the SnowflakeApiPrivateKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSnowflakeApiPrivateKey

`func (o *UpdateDBTarget) SetSnowflakeApiPrivateKey(v string)`

SetSnowflakeApiPrivateKey sets SnowflakeApiPrivateKey field to given value.

### HasSnowflakeApiPrivateKey

`func (o *UpdateDBTarget) HasSnowflakeApiPrivateKey() bool`

HasSnowflakeApiPrivateKey returns a boolean if a field has been set.

### GetSnowflakeApiPrivateKeyPassword

`func (o *UpdateDBTarget) GetSnowflakeApiPrivateKeyPassword() string`

GetSnowflakeApiPrivateKeyPassword returns the SnowflakeApiPrivateKeyPassword field if non-nil, zero value otherwise.

### GetSnowflakeApiPrivateKeyPasswordOk

`func (o *UpdateDBTarget) GetSnowflakeApiPrivateKeyPasswordOk() (*string, bool)`

GetSnowflakeApiPrivateKeyPasswordOk returns a tuple with the SnowflakeApiPrivateKeyPassword field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSnowflakeApiPrivateKeyPassword

`func (o *UpdateDBTarget) SetSnowflakeApiPrivateKeyPassword(v string)`

SetSnowflakeApiPrivateKeyPassword sets SnowflakeApiPrivateKeyPassword field to given value.

### HasSnowflakeApiPrivateKeyPassword

`func (o *UpdateDBTarget) HasSnowflakeApiPrivateKeyPassword() bool`

HasSnowflakeApiPrivateKeyPassword returns a boolean if a field has been set.

### GetSsl

`func (o *UpdateDBTarget) GetSsl() bool`

GetSsl returns the Ssl field if non-nil, zero value otherwise.

### GetSslOk

`func (o *UpdateDBTarget) GetSslOk() (*bool, bool)`

GetSslOk returns a tuple with the Ssl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSsl

`func (o *UpdateDBTarget) SetSsl(v bool)`

SetSsl sets Ssl field to given value.

### HasSsl

`func (o *UpdateDBTarget) HasSsl() bool`

HasSsl returns a boolean if a field has been set.

### GetSslCertificate

`func (o *UpdateDBTarget) GetSslCertificate() string`

GetSslCertificate returns the SslCertificate field if non-nil, zero value otherwise.

### GetSslCertificateOk

`func (o *UpdateDBTarget) GetSslCertificateOk() (*string, bool)`

GetSslCertificateOk returns a tuple with the SslCertificate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSslCertificate

`func (o *UpdateDBTarget) SetSslCertificate(v string)`

SetSslCertificate sets SslCertificate field to given value.

### HasSslCertificate

`func (o *UpdateDBTarget) HasSslCertificate() bool`

HasSslCertificate returns a boolean if a field has been set.

### GetToken

`func (o *UpdateDBTarget) GetToken() string`

GetToken returns the Token field if non-nil, zero value otherwise.

### GetTokenOk

`func (o *UpdateDBTarget) GetTokenOk() (*string, bool)`

GetTokenOk returns a tuple with the Token field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetToken

`func (o *UpdateDBTarget) SetToken(v string)`

SetToken sets Token field to given value.

### HasToken

`func (o *UpdateDBTarget) HasToken() bool`

HasToken returns a boolean if a field has been set.

### GetUidToken

`func (o *UpdateDBTarget) GetUidToken() string`

GetUidToken returns the UidToken field if non-nil, zero value otherwise.

### GetUidTokenOk

`func (o *UpdateDBTarget) GetUidTokenOk() (*string, bool)`

GetUidTokenOk returns a tuple with the UidToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUidToken

`func (o *UpdateDBTarget) SetUidToken(v string)`

SetUidToken sets UidToken field to given value.

### HasUidToken

`func (o *UpdateDBTarget) HasUidToken() bool`

HasUidToken returns a boolean if a field has been set.

### GetUpdateVersion

`func (o *UpdateDBTarget) GetUpdateVersion() bool`

GetUpdateVersion returns the UpdateVersion field if non-nil, zero value otherwise.

### GetUpdateVersionOk

`func (o *UpdateDBTarget) GetUpdateVersionOk() (*bool, bool)`

GetUpdateVersionOk returns a tuple with the UpdateVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdateVersion

`func (o *UpdateDBTarget) SetUpdateVersion(v bool)`

SetUpdateVersion sets UpdateVersion field to given value.

### HasUpdateVersion

`func (o *UpdateDBTarget) HasUpdateVersion() bool`

HasUpdateVersion returns a boolean if a field has been set.

### GetUserName

`func (o *UpdateDBTarget) GetUserName() string`

GetUserName returns the UserName field if non-nil, zero value otherwise.

### GetUserNameOk

`func (o *UpdateDBTarget) GetUserNameOk() (*string, bool)`

GetUserNameOk returns a tuple with the UserName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUserName

`func (o *UpdateDBTarget) SetUserName(v string)`

SetUserName sets UserName field to given value.

### HasUserName

`func (o *UpdateDBTarget) HasUserName() bool`

HasUserName returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


