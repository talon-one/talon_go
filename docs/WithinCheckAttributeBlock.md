# WithinCheckAttributeBlock

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Operator** | Pointer to **string** | The range comparison operator. Must be &#x60;within&#x60; or &#x60;not(within)&#x60;. | [optional] 
**Start** | Pointer to [**map[string]interface{}**](.md) | The start of the range for &#x60;within&#x60; and &#x60;not(within)&#x60;. A time (RFC3339 timestamp, attribute reference, or relative or rounded time object) or a &#x60;MaskedTime&#x60; object. The values for &#x60;start&#x60; and &#x60;end&#x60; must both be times, or both be &#x60;MaskedTime&#x60; objects with the same &#x60;components&#x60;, either &#x60;[\&quot;month\&quot;, \&quot;day\&quot;]&#x60; or &#x60;[\&quot;hour\&quot;, \&quot;minute\&quot;]&#x60;. With &#x60;[\&quot;hour\&quot;, \&quot;minute\&quot;]&#x60;, &#x60;time&#x60; must be an RFC3339 timestamp. | 
**End** | Pointer to [**map[string]interface{}**](.md) | The end of the range for &#x60;within&#x60; and &#x60;not(within)&#x60;. A time (RFC3339 timestamp, attribute reference, or relative or rounded time object) or a &#x60;MaskedTime&#x60; object. The values for &#x60;start&#x60; and &#x60;end&#x60; must both be times, or both be &#x60;MaskedTime&#x60; objects with the same &#x60;components&#x60;, either &#x60;[\&quot;month\&quot;, \&quot;day\&quot;]&#x60; or &#x60;[\&quot;hour\&quot;, \&quot;minute\&quot;]&#x60;. With &#x60;[\&quot;hour\&quot;, \&quot;minute\&quot;]&#x60;, &#x60;time&#x60; must be an RFC3339 timestamp. | 
**StartInclusive** | Pointer to **bool** | Whether the range for &#x60;within&#x60; and &#x60;not(within)&#x60; includes &#x60;start&#x60;. Must be &#x60;true&#x60; for &#x60;MaskedTime&#x60; bounds and &#x60;false&#x60; otherwise. Defaults to the required value. | [optional] 
**EndInclusive** | Pointer to **bool** | Whether the range for &#x60;within&#x60; and &#x60;not(within)&#x60; includes &#x60;end&#x60;. Must be &#x60;true&#x60; for &#x60;MaskedTime&#x60; bounds and &#x60;false&#x60; otherwise. Defaults to the required value. | [optional] 
**TimezoneInsensitive** | Pointer to **bool** | Only &#x60;false&#x60; is valid for &#x60;within&#x60; and &#x60;not(within)&#x60;. Omitting it has the same effect. | [optional] 

## Methods

### NewWithinCheckAttributeBlock

`func NewWithinCheckAttributeBlock(start map[string]interface{}, end map[string]interface{}, ) *WithinCheckAttributeBlock`

NewWithinCheckAttributeBlock instantiates a new WithinCheckAttributeBlock object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewWithinCheckAttributeBlockWithDefaults

`func NewWithinCheckAttributeBlockWithDefaults() *WithinCheckAttributeBlock`

NewWithinCheckAttributeBlockWithDefaults instantiates a new WithinCheckAttributeBlock object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetOperator

`func (o *WithinCheckAttributeBlock) GetOperator() string`

GetOperator returns the Operator field if non-nil, zero value otherwise.

### GetOperatorOk

`func (o *WithinCheckAttributeBlock) GetOperatorOk() (*string, bool)`

GetOperatorOk returns a tuple with the Operator field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOperator

`func (o *WithinCheckAttributeBlock) SetOperator(v string)`

SetOperator sets Operator field to given value.

### HasOperator

`func (o *WithinCheckAttributeBlock) HasOperator() bool`

HasOperator returns a boolean if a field has been set.

### GetStart

`func (o *WithinCheckAttributeBlock) GetStart() map[string]interface{}`

GetStart returns the Start field if non-nil, zero value otherwise.

### GetStartOk

`func (o *WithinCheckAttributeBlock) GetStartOk() (*map[string]interface{}, bool)`

GetStartOk returns a tuple with the Start field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStart

`func (o *WithinCheckAttributeBlock) SetStart(v map[string]interface{})`

SetStart sets Start field to given value.


### GetEnd

`func (o *WithinCheckAttributeBlock) GetEnd() map[string]interface{}`

GetEnd returns the End field if non-nil, zero value otherwise.

### GetEndOk

`func (o *WithinCheckAttributeBlock) GetEndOk() (*map[string]interface{}, bool)`

GetEndOk returns a tuple with the End field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnd

`func (o *WithinCheckAttributeBlock) SetEnd(v map[string]interface{})`

SetEnd sets End field to given value.


### GetStartInclusive

`func (o *WithinCheckAttributeBlock) GetStartInclusive() bool`

GetStartInclusive returns the StartInclusive field if non-nil, zero value otherwise.

### GetStartInclusiveOk

`func (o *WithinCheckAttributeBlock) GetStartInclusiveOk() (*bool, bool)`

GetStartInclusiveOk returns a tuple with the StartInclusive field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStartInclusive

`func (o *WithinCheckAttributeBlock) SetStartInclusive(v bool)`

SetStartInclusive sets StartInclusive field to given value.

### HasStartInclusive

`func (o *WithinCheckAttributeBlock) HasStartInclusive() bool`

HasStartInclusive returns a boolean if a field has been set.

### GetEndInclusive

`func (o *WithinCheckAttributeBlock) GetEndInclusive() bool`

GetEndInclusive returns the EndInclusive field if non-nil, zero value otherwise.

### GetEndInclusiveOk

`func (o *WithinCheckAttributeBlock) GetEndInclusiveOk() (*bool, bool)`

GetEndInclusiveOk returns a tuple with the EndInclusive field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndInclusive

`func (o *WithinCheckAttributeBlock) SetEndInclusive(v bool)`

SetEndInclusive sets EndInclusive field to given value.

### HasEndInclusive

`func (o *WithinCheckAttributeBlock) HasEndInclusive() bool`

HasEndInclusive returns a boolean if a field has been set.

### GetTimezoneInsensitive

`func (o *WithinCheckAttributeBlock) GetTimezoneInsensitive() bool`

GetTimezoneInsensitive returns the TimezoneInsensitive field if non-nil, zero value otherwise.

### GetTimezoneInsensitiveOk

`func (o *WithinCheckAttributeBlock) GetTimezoneInsensitiveOk() (*bool, bool)`

GetTimezoneInsensitiveOk returns a tuple with the TimezoneInsensitive field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimezoneInsensitive

`func (o *WithinCheckAttributeBlock) SetTimezoneInsensitive(v bool)`

SetTimezoneInsensitive sets TimezoneInsensitive field to given value.

### HasTimezoneInsensitive

`func (o *WithinCheckAttributeBlock) HasTimezoneInsensitive() bool`

HasTimezoneInsensitive returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


