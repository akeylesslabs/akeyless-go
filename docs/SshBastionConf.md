# SshBastionConf

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AllowAgentForwarding** | Pointer to **bool** | Allow SSH agent forwarding through the bastion, so a session can hop on to further hosts (default false) | [optional] 
**AllowPortForwarding** | Pointer to **bool** | Allow SSH port forwarding through the bastion (default false) | [optional] 
**CaptureKeystrokes** | Pointer to **bool** | Record every keystroke exactly as entered in SSH session logs, including input typed at hidden prompts such as password prompts (default false) | [optional] 
**CaptureOutput** | Pointer to **bool** | Include the target&#39;s terminal output in SSH session logs. When set to false, only executed commands are recorded (default true) | [optional] 
**HideSessionRecording** | Pointer to **bool** |  | [optional] 
**Kexalgs** | Pointer to **string** |  | [optional] 
**LogForwarding** | Pointer to [**LogForwardingConfigPart**](LogForwardingConfigPart.md) |  | [optional] 
**MaskPatterns** | Pointer to **[]string** | Additional RE2 regular expressions for redacting values from SSH session logs | [optional] 
**MaskSecrets** | Pointer to **bool** | Redact values that match known secret formats in SSH session logs, replacing them with [masked] (default true) | [optional] 
**RecordingLocked** | Pointer to **[]string** | Recording settings fixed by a bastion&#39;s deployment configuration, shown read only. Ignored on update | [optional] 
**SessionTermination** | Pointer to [**SshBastionSessionTermination**](SshBastionSessionTermination.md) |  | [optional] 

## Methods

### NewSshBastionConf

`func NewSshBastionConf() *SshBastionConf`

NewSshBastionConf instantiates a new SshBastionConf object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSshBastionConfWithDefaults

`func NewSshBastionConfWithDefaults() *SshBastionConf`

NewSshBastionConfWithDefaults instantiates a new SshBastionConf object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAllowAgentForwarding

`func (o *SshBastionConf) GetAllowAgentForwarding() bool`

GetAllowAgentForwarding returns the AllowAgentForwarding field if non-nil, zero value otherwise.

### GetAllowAgentForwardingOk

`func (o *SshBastionConf) GetAllowAgentForwardingOk() (*bool, bool)`

GetAllowAgentForwardingOk returns a tuple with the AllowAgentForwarding field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAllowAgentForwarding

`func (o *SshBastionConf) SetAllowAgentForwarding(v bool)`

SetAllowAgentForwarding sets AllowAgentForwarding field to given value.

### HasAllowAgentForwarding

`func (o *SshBastionConf) HasAllowAgentForwarding() bool`

HasAllowAgentForwarding returns a boolean if a field has been set.

### GetAllowPortForwarding

`func (o *SshBastionConf) GetAllowPortForwarding() bool`

GetAllowPortForwarding returns the AllowPortForwarding field if non-nil, zero value otherwise.

### GetAllowPortForwardingOk

`func (o *SshBastionConf) GetAllowPortForwardingOk() (*bool, bool)`

GetAllowPortForwardingOk returns a tuple with the AllowPortForwarding field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAllowPortForwarding

`func (o *SshBastionConf) SetAllowPortForwarding(v bool)`

SetAllowPortForwarding sets AllowPortForwarding field to given value.

### HasAllowPortForwarding

`func (o *SshBastionConf) HasAllowPortForwarding() bool`

HasAllowPortForwarding returns a boolean if a field has been set.

### GetCaptureKeystrokes

`func (o *SshBastionConf) GetCaptureKeystrokes() bool`

GetCaptureKeystrokes returns the CaptureKeystrokes field if non-nil, zero value otherwise.

### GetCaptureKeystrokesOk

`func (o *SshBastionConf) GetCaptureKeystrokesOk() (*bool, bool)`

GetCaptureKeystrokesOk returns a tuple with the CaptureKeystrokes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCaptureKeystrokes

`func (o *SshBastionConf) SetCaptureKeystrokes(v bool)`

SetCaptureKeystrokes sets CaptureKeystrokes field to given value.

### HasCaptureKeystrokes

`func (o *SshBastionConf) HasCaptureKeystrokes() bool`

HasCaptureKeystrokes returns a boolean if a field has been set.

### GetCaptureOutput

`func (o *SshBastionConf) GetCaptureOutput() bool`

GetCaptureOutput returns the CaptureOutput field if non-nil, zero value otherwise.

### GetCaptureOutputOk

`func (o *SshBastionConf) GetCaptureOutputOk() (*bool, bool)`

GetCaptureOutputOk returns a tuple with the CaptureOutput field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCaptureOutput

`func (o *SshBastionConf) SetCaptureOutput(v bool)`

SetCaptureOutput sets CaptureOutput field to given value.

### HasCaptureOutput

`func (o *SshBastionConf) HasCaptureOutput() bool`

HasCaptureOutput returns a boolean if a field has been set.

### GetHideSessionRecording

`func (o *SshBastionConf) GetHideSessionRecording() bool`

GetHideSessionRecording returns the HideSessionRecording field if non-nil, zero value otherwise.

### GetHideSessionRecordingOk

`func (o *SshBastionConf) GetHideSessionRecordingOk() (*bool, bool)`

GetHideSessionRecordingOk returns a tuple with the HideSessionRecording field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHideSessionRecording

`func (o *SshBastionConf) SetHideSessionRecording(v bool)`

SetHideSessionRecording sets HideSessionRecording field to given value.

### HasHideSessionRecording

`func (o *SshBastionConf) HasHideSessionRecording() bool`

HasHideSessionRecording returns a boolean if a field has been set.

### GetKexalgs

`func (o *SshBastionConf) GetKexalgs() string`

GetKexalgs returns the Kexalgs field if non-nil, zero value otherwise.

### GetKexalgsOk

`func (o *SshBastionConf) GetKexalgsOk() (*string, bool)`

GetKexalgsOk returns a tuple with the Kexalgs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKexalgs

`func (o *SshBastionConf) SetKexalgs(v string)`

SetKexalgs sets Kexalgs field to given value.

### HasKexalgs

`func (o *SshBastionConf) HasKexalgs() bool`

HasKexalgs returns a boolean if a field has been set.

### GetLogForwarding

`func (o *SshBastionConf) GetLogForwarding() LogForwardingConfigPart`

GetLogForwarding returns the LogForwarding field if non-nil, zero value otherwise.

### GetLogForwardingOk

`func (o *SshBastionConf) GetLogForwardingOk() (*LogForwardingConfigPart, bool)`

GetLogForwardingOk returns a tuple with the LogForwarding field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLogForwarding

`func (o *SshBastionConf) SetLogForwarding(v LogForwardingConfigPart)`

SetLogForwarding sets LogForwarding field to given value.

### HasLogForwarding

`func (o *SshBastionConf) HasLogForwarding() bool`

HasLogForwarding returns a boolean if a field has been set.

### GetMaskPatterns

`func (o *SshBastionConf) GetMaskPatterns() []string`

GetMaskPatterns returns the MaskPatterns field if non-nil, zero value otherwise.

### GetMaskPatternsOk

`func (o *SshBastionConf) GetMaskPatternsOk() (*[]string, bool)`

GetMaskPatternsOk returns a tuple with the MaskPatterns field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaskPatterns

`func (o *SshBastionConf) SetMaskPatterns(v []string)`

SetMaskPatterns sets MaskPatterns field to given value.

### HasMaskPatterns

`func (o *SshBastionConf) HasMaskPatterns() bool`

HasMaskPatterns returns a boolean if a field has been set.

### GetMaskSecrets

`func (o *SshBastionConf) GetMaskSecrets() bool`

GetMaskSecrets returns the MaskSecrets field if non-nil, zero value otherwise.

### GetMaskSecretsOk

`func (o *SshBastionConf) GetMaskSecretsOk() (*bool, bool)`

GetMaskSecretsOk returns a tuple with the MaskSecrets field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaskSecrets

`func (o *SshBastionConf) SetMaskSecrets(v bool)`

SetMaskSecrets sets MaskSecrets field to given value.

### HasMaskSecrets

`func (o *SshBastionConf) HasMaskSecrets() bool`

HasMaskSecrets returns a boolean if a field has been set.

### GetRecordingLocked

`func (o *SshBastionConf) GetRecordingLocked() []string`

GetRecordingLocked returns the RecordingLocked field if non-nil, zero value otherwise.

### GetRecordingLockedOk

`func (o *SshBastionConf) GetRecordingLockedOk() (*[]string, bool)`

GetRecordingLockedOk returns a tuple with the RecordingLocked field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRecordingLocked

`func (o *SshBastionConf) SetRecordingLocked(v []string)`

SetRecordingLocked sets RecordingLocked field to given value.

### HasRecordingLocked

`func (o *SshBastionConf) HasRecordingLocked() bool`

HasRecordingLocked returns a boolean if a field has been set.

### GetSessionTermination

`func (o *SshBastionConf) GetSessionTermination() SshBastionSessionTermination`

GetSessionTermination returns the SessionTermination field if non-nil, zero value otherwise.

### GetSessionTerminationOk

`func (o *SshBastionConf) GetSessionTerminationOk() (*SshBastionSessionTermination, bool)`

GetSessionTerminationOk returns a tuple with the SessionTermination field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSessionTermination

`func (o *SshBastionConf) SetSessionTermination(v SshBastionSessionTermination)`

SetSessionTermination sets SessionTermination field to given value.

### HasSessionTermination

`func (o *SshBastionConf) HasSessionTermination() bool`

HasSessionTermination returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


