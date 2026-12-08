# MaskedTime

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Time** | Pointer to [**map[string]interface{}**](.md) | The time to compare. | 
**Components** | Pointer to **[]string** | The parts of &#x60;time&#x60; to compare: &#x60;year&#x60;, &#x60;month&#x60;, &#x60;day&#x60;, &#x60;hour&#x60; or &#x60;minute&#x60;. &#x60;equals&#x60; and &#x60;not(equals)&#x60; also accept &#x60;second&#x60; unless &#x60;timezoneInsensitive&#x60; is &#x60;true&#x60;. A day-of-week &#x60;attribute&#x60; uses &#x60;dayOfWeek&#x60;. | 

## Methods

### NewMaskedTime

`func NewMaskedTime(time map[string]interface{}, components []string, ) *MaskedTime`

NewMaskedTime instantiates a new MaskedTime object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMaskedTimeWithDefaults

`func NewMaskedTimeWithDefaults() *MaskedTime`

NewMaskedTimeWithDefaults instantiates a new MaskedTime object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetTime

`func (o *MaskedTime) GetTime() map[string]interface{}`

GetTime returns the Time field if non-nil, zero value otherwise.

### GetTimeOk

`func (o *MaskedTime) GetTimeOk() (*map[string]interface{}, bool)`

GetTimeOk returns a tuple with the Time field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTime

`func (o *MaskedTime) SetTime(v map[string]interface{})`

SetTime sets Time field to given value.


### GetComponents

`func (o *MaskedTime) GetComponents() []string`

GetComponents returns the Components field if non-nil, zero value otherwise.

### GetComponentsOk

`func (o *MaskedTime) GetComponentsOk() (*[]string, bool)`

GetComponentsOk returns a tuple with the Components field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComponents

`func (o *MaskedTime) SetComponents(v []string)`

SetComponents sets Components field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


