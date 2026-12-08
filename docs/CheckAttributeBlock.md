# CheckAttributeBlock

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **string** | Unique identifier for this block. | [optional] [readonly] 
**Type** | Pointer to **string** | A block discriminator of type &#x60;checkAttribute&#x60;. | 
**Tags** | Pointer to **[]string** | Semantic labels attached to this block. | [optional] [readonly] 
**Operator** | Pointer to **string** | The comparison operator applied to the attribute. | 
**Attribute** | Pointer to [**map[string]interface{}**](.md) | The attribute path identifier (e.g. \&quot;$Session.Total\&quot;), or a &#x60;MaskedTime&#x60; object for a day-of-week check. | 
**Value** | Pointer to [**map[string]interface{}**](.md) | The comparison value for scalar operators. To compare only some parts of a time, use a &#x60;MaskedTime&#x60; object with &#x60;equals&#x60; or &#x60;not(equals)&#x60;, or a list of them with &#x60;oneOf&#x60; or &#x60;not(oneOf)&#x60;. With &#x60;equals&#x60; or &#x60;not(equals)&#x60;, an RFC3339 timestamp matches on the date only. | [optional] 
**Min** | Pointer to [**map[string]interface{}**](.md) | The minimum value allowed for the &#x60;between&#x60; operator. | [optional] 
**Max** | Pointer to [**map[string]interface{}**](.md) | The maximum value allowed for the &#x60;between&#x60; operator. | [optional] 
**Start** | Pointer to [**map[string]interface{}**](.md) | The start of the range for &#x60;within&#x60; and &#x60;not(within)&#x60;. A time (RFC3339 timestamp, attribute reference, or relative or rounded time object) or a &#x60;MaskedTime&#x60; object. The values for &#x60;start&#x60; and &#x60;end&#x60; must both be times, or both be &#x60;MaskedTime&#x60; objects with the same &#x60;components&#x60;, either &#x60;[\&quot;month\&quot;, \&quot;day\&quot;]&#x60; or &#x60;[\&quot;hour\&quot;, \&quot;minute\&quot;]&#x60;. With &#x60;[\&quot;hour\&quot;, \&quot;minute\&quot;]&#x60;, &#x60;time&#x60; must be an RFC3339 timestamp. | [optional] 
**End** | Pointer to [**map[string]interface{}**](.md) | The end of the range for &#x60;within&#x60; and &#x60;not(within)&#x60;. A time (RFC3339 timestamp, attribute reference, or relative or rounded time object) or a &#x60;MaskedTime&#x60; object. The values for &#x60;start&#x60; and &#x60;end&#x60; must both be times, or both be &#x60;MaskedTime&#x60; objects with the same &#x60;components&#x60;, either &#x60;[\&quot;month\&quot;, \&quot;day\&quot;]&#x60; or &#x60;[\&quot;hour\&quot;, \&quot;minute\&quot;]&#x60;. With &#x60;[\&quot;hour\&quot;, \&quot;minute\&quot;]&#x60;, &#x60;time&#x60; must be an RFC3339 timestamp. | [optional] 
**StartInclusive** | Pointer to **bool** | Whether the range for &#x60;within&#x60; and &#x60;not(within)&#x60; includes &#x60;start&#x60;. Must be &#x60;true&#x60; for &#x60;MaskedTime&#x60; bounds and &#x60;false&#x60; otherwise. Defaults to the required value. | [optional] 
**EndInclusive** | Pointer to **bool** | Whether the range for &#x60;within&#x60; and &#x60;not(within)&#x60; includes &#x60;end&#x60;. Must be &#x60;true&#x60; for &#x60;MaskedTime&#x60; bounds and &#x60;false&#x60; otherwise. Defaults to the required value. | [optional] 
**TimezoneInsensitive** | Pointer to **bool** | Whether to compare times without converting them to the time zone of the Application. Applies to &#x60;equals&#x60; and &#x60;not(equals)&#x60; with a &#x60;MaskedTime&#x60; object (default &#x60;false&#x60;) or an RFC3339 timestamp (default &#x60;true&#x60;). &#x60;oneOf&#x60; and &#x60;not(oneOf)&#x60; with a list of &#x60;MaskedTime&#x60; objects ignore this property and do not convert time zones. Must be &#x60;false&#x60; or omitted for &#x60;within&#x60; and &#x60;not(within)&#x60;. | [optional] 
**Values** | Pointer to [**map[string]interface{}**](.md) | The set of values to match against for list operators. For location operators (&#x60;in&#x60;, &#x60;not(in)&#x60;), an array of objects with a &#x60;geometry&#x60; (see &#x60;GeoJSONGeometry&#x60;) and an optional &#x60;name&#x60;, or a string reference to a list attribute. For &#x60;oneOf&#x60; and &#x60;not(oneOf)&#x60;, a list of &#x60;MaskedTime&#x60; objects with the same components. | [optional] 
**Count** | Pointer to [**map[string]interface{}**](.md) | The count threshold for &#x60;containsAtLeast&#x60; and &#x60;containsExactly&#x60; operators. | [optional] 
**OnFailure** | Pointer to **[]map[string]interface{}** | Promotion blocks evaluated when this block fails or returns false. | [optional] 

## Methods

### NewCheckAttributeBlock

`func NewCheckAttributeBlock(type_ string, operator string, attribute map[string]interface{}, ) *CheckAttributeBlock`

NewCheckAttributeBlock instantiates a new CheckAttributeBlock object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCheckAttributeBlockWithDefaults

`func NewCheckAttributeBlockWithDefaults() *CheckAttributeBlock`

NewCheckAttributeBlockWithDefaults instantiates a new CheckAttributeBlock object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *CheckAttributeBlock) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *CheckAttributeBlock) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *CheckAttributeBlock) SetId(v string)`

SetId sets Id field to given value.

### HasId

`func (o *CheckAttributeBlock) HasId() bool`

HasId returns a boolean if a field has been set.

### GetType

`func (o *CheckAttributeBlock) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *CheckAttributeBlock) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *CheckAttributeBlock) SetType(v string)`

SetType sets Type field to given value.


### GetTags

`func (o *CheckAttributeBlock) GetTags() []string`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *CheckAttributeBlock) GetTagsOk() (*[]string, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *CheckAttributeBlock) SetTags(v []string)`

SetTags sets Tags field to given value.

### HasTags

`func (o *CheckAttributeBlock) HasTags() bool`

HasTags returns a boolean if a field has been set.

### GetOperator

`func (o *CheckAttributeBlock) GetOperator() string`

GetOperator returns the Operator field if non-nil, zero value otherwise.

### GetOperatorOk

`func (o *CheckAttributeBlock) GetOperatorOk() (*string, bool)`

GetOperatorOk returns a tuple with the Operator field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOperator

`func (o *CheckAttributeBlock) SetOperator(v string)`

SetOperator sets Operator field to given value.


### GetAttribute

`func (o *CheckAttributeBlock) GetAttribute() map[string]interface{}`

GetAttribute returns the Attribute field if non-nil, zero value otherwise.

### GetAttributeOk

`func (o *CheckAttributeBlock) GetAttributeOk() (*map[string]interface{}, bool)`

GetAttributeOk returns a tuple with the Attribute field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAttribute

`func (o *CheckAttributeBlock) SetAttribute(v map[string]interface{})`

SetAttribute sets Attribute field to given value.


### GetValue

`func (o *CheckAttributeBlock) GetValue() map[string]interface{}`

GetValue returns the Value field if non-nil, zero value otherwise.

### GetValueOk

`func (o *CheckAttributeBlock) GetValueOk() (*map[string]interface{}, bool)`

GetValueOk returns a tuple with the Value field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValue

`func (o *CheckAttributeBlock) SetValue(v map[string]interface{})`

SetValue sets Value field to given value.

### HasValue

`func (o *CheckAttributeBlock) HasValue() bool`

HasValue returns a boolean if a field has been set.

### GetMin

`func (o *CheckAttributeBlock) GetMin() map[string]interface{}`

GetMin returns the Min field if non-nil, zero value otherwise.

### GetMinOk

`func (o *CheckAttributeBlock) GetMinOk() (*map[string]interface{}, bool)`

GetMinOk returns a tuple with the Min field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMin

`func (o *CheckAttributeBlock) SetMin(v map[string]interface{})`

SetMin sets Min field to given value.

### HasMin

`func (o *CheckAttributeBlock) HasMin() bool`

HasMin returns a boolean if a field has been set.

### GetMax

`func (o *CheckAttributeBlock) GetMax() map[string]interface{}`

GetMax returns the Max field if non-nil, zero value otherwise.

### GetMaxOk

`func (o *CheckAttributeBlock) GetMaxOk() (*map[string]interface{}, bool)`

GetMaxOk returns a tuple with the Max field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMax

`func (o *CheckAttributeBlock) SetMax(v map[string]interface{})`

SetMax sets Max field to given value.

### HasMax

`func (o *CheckAttributeBlock) HasMax() bool`

HasMax returns a boolean if a field has been set.

### GetStart

`func (o *CheckAttributeBlock) GetStart() map[string]interface{}`

GetStart returns the Start field if non-nil, zero value otherwise.

### GetStartOk

`func (o *CheckAttributeBlock) GetStartOk() (*map[string]interface{}, bool)`

GetStartOk returns a tuple with the Start field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStart

`func (o *CheckAttributeBlock) SetStart(v map[string]interface{})`

SetStart sets Start field to given value.

### HasStart

`func (o *CheckAttributeBlock) HasStart() bool`

HasStart returns a boolean if a field has been set.

### GetEnd

`func (o *CheckAttributeBlock) GetEnd() map[string]interface{}`

GetEnd returns the End field if non-nil, zero value otherwise.

### GetEndOk

`func (o *CheckAttributeBlock) GetEndOk() (*map[string]interface{}, bool)`

GetEndOk returns a tuple with the End field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnd

`func (o *CheckAttributeBlock) SetEnd(v map[string]interface{})`

SetEnd sets End field to given value.

### HasEnd

`func (o *CheckAttributeBlock) HasEnd() bool`

HasEnd returns a boolean if a field has been set.

### GetStartInclusive

`func (o *CheckAttributeBlock) GetStartInclusive() bool`

GetStartInclusive returns the StartInclusive field if non-nil, zero value otherwise.

### GetStartInclusiveOk

`func (o *CheckAttributeBlock) GetStartInclusiveOk() (*bool, bool)`

GetStartInclusiveOk returns a tuple with the StartInclusive field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStartInclusive

`func (o *CheckAttributeBlock) SetStartInclusive(v bool)`

SetStartInclusive sets StartInclusive field to given value.

### HasStartInclusive

`func (o *CheckAttributeBlock) HasStartInclusive() bool`

HasStartInclusive returns a boolean if a field has been set.

### GetEndInclusive

`func (o *CheckAttributeBlock) GetEndInclusive() bool`

GetEndInclusive returns the EndInclusive field if non-nil, zero value otherwise.

### GetEndInclusiveOk

`func (o *CheckAttributeBlock) GetEndInclusiveOk() (*bool, bool)`

GetEndInclusiveOk returns a tuple with the EndInclusive field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndInclusive

`func (o *CheckAttributeBlock) SetEndInclusive(v bool)`

SetEndInclusive sets EndInclusive field to given value.

### HasEndInclusive

`func (o *CheckAttributeBlock) HasEndInclusive() bool`

HasEndInclusive returns a boolean if a field has been set.

### GetTimezoneInsensitive

`func (o *CheckAttributeBlock) GetTimezoneInsensitive() bool`

GetTimezoneInsensitive returns the TimezoneInsensitive field if non-nil, zero value otherwise.

### GetTimezoneInsensitiveOk

`func (o *CheckAttributeBlock) GetTimezoneInsensitiveOk() (*bool, bool)`

GetTimezoneInsensitiveOk returns a tuple with the TimezoneInsensitive field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimezoneInsensitive

`func (o *CheckAttributeBlock) SetTimezoneInsensitive(v bool)`

SetTimezoneInsensitive sets TimezoneInsensitive field to given value.

### HasTimezoneInsensitive

`func (o *CheckAttributeBlock) HasTimezoneInsensitive() bool`

HasTimezoneInsensitive returns a boolean if a field has been set.

### GetValues

`func (o *CheckAttributeBlock) GetValues() map[string]interface{}`

GetValues returns the Values field if non-nil, zero value otherwise.

### GetValuesOk

`func (o *CheckAttributeBlock) GetValuesOk() (*map[string]interface{}, bool)`

GetValuesOk returns a tuple with the Values field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValues

`func (o *CheckAttributeBlock) SetValues(v map[string]interface{})`

SetValues sets Values field to given value.

### HasValues

`func (o *CheckAttributeBlock) HasValues() bool`

HasValues returns a boolean if a field has been set.

### GetCount

`func (o *CheckAttributeBlock) GetCount() map[string]interface{}`

GetCount returns the Count field if non-nil, zero value otherwise.

### GetCountOk

`func (o *CheckAttributeBlock) GetCountOk() (*map[string]interface{}, bool)`

GetCountOk returns a tuple with the Count field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCount

`func (o *CheckAttributeBlock) SetCount(v map[string]interface{})`

SetCount sets Count field to given value.

### HasCount

`func (o *CheckAttributeBlock) HasCount() bool`

HasCount returns a boolean if a field has been set.

### GetOnFailure

`func (o *CheckAttributeBlock) GetOnFailure() []map[string]interface{}`

GetOnFailure returns the OnFailure field if non-nil, zero value otherwise.

### GetOnFailureOk

`func (o *CheckAttributeBlock) GetOnFailureOk() (*[]map[string]interface{}, bool)`

GetOnFailureOk returns a tuple with the OnFailure field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOnFailure

`func (o *CheckAttributeBlock) SetOnFailure(v []map[string]interface{})`

SetOnFailure sets OnFailure field to given value.

### HasOnFailure

`func (o *CheckAttributeBlock) HasOnFailure() bool`

HasOnFailure returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


