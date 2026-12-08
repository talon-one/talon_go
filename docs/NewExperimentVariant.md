# NewExperimentVariant

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | Pointer to **string** | The name of this variant. | 
**Weight** | Pointer to **int64** | The percentage split of this variant. For &#x60;random&#x60; assignment, the split must be between 1 and 99 and the sum across all variants must equal 100. Ignored for &#x60;audience&#x60; and &#x60;external&#x60; assignment.  | 
**Ruleset** | Pointer to [**NewRuleset**](NewRuleset.md) |  | 
**IsPrimary** | Pointer to **bool** | **Deprecated.** Use &#x60;order&#x60; instead. Indicates whether this is the primary variant. This is computed as &#x60;order &#x3D;&#x3D; 0&#x60;.  | [optional] 
**Order** | Pointer to **int64** | The position of this variant in the experiment. The variant with &#x60;order: 0&#x60; is the primary variant. When omitted, the backend assigns order based on the array position.  | [optional] 
**AudienceId** | Pointer to **int64** | The ID of the audience this variant targets. Only used when the experiment &#x60;assignmentType&#x60; is &#x60;audience&#x60;.  | [optional] 

## Methods

### NewNewExperimentVariant

`func NewNewExperimentVariant(name string, weight int64, ruleset NewRuleset, ) *NewExperimentVariant`

NewNewExperimentVariant instantiates a new NewExperimentVariant object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewNewExperimentVariantWithDefaults

`func NewNewExperimentVariantWithDefaults() *NewExperimentVariant`

NewNewExperimentVariantWithDefaults instantiates a new NewExperimentVariant object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *NewExperimentVariant) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *NewExperimentVariant) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *NewExperimentVariant) SetName(v string)`

SetName sets Name field to given value.


### GetWeight

`func (o *NewExperimentVariant) GetWeight() int64`

GetWeight returns the Weight field if non-nil, zero value otherwise.

### GetWeightOk

`func (o *NewExperimentVariant) GetWeightOk() (*int64, bool)`

GetWeightOk returns a tuple with the Weight field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWeight

`func (o *NewExperimentVariant) SetWeight(v int64)`

SetWeight sets Weight field to given value.


### GetRuleset

`func (o *NewExperimentVariant) GetRuleset() NewRuleset`

GetRuleset returns the Ruleset field if non-nil, zero value otherwise.

### GetRulesetOk

`func (o *NewExperimentVariant) GetRulesetOk() (*NewRuleset, bool)`

GetRulesetOk returns a tuple with the Ruleset field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRuleset

`func (o *NewExperimentVariant) SetRuleset(v NewRuleset)`

SetRuleset sets Ruleset field to given value.


### GetIsPrimary

`func (o *NewExperimentVariant) GetIsPrimary() bool`

GetIsPrimary returns the IsPrimary field if non-nil, zero value otherwise.

### GetIsPrimaryOk

`func (o *NewExperimentVariant) GetIsPrimaryOk() (*bool, bool)`

GetIsPrimaryOk returns a tuple with the IsPrimary field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsPrimary

`func (o *NewExperimentVariant) SetIsPrimary(v bool)`

SetIsPrimary sets IsPrimary field to given value.

### HasIsPrimary

`func (o *NewExperimentVariant) HasIsPrimary() bool`

HasIsPrimary returns a boolean if a field has been set.

### GetOrder

`func (o *NewExperimentVariant) GetOrder() int64`

GetOrder returns the Order field if non-nil, zero value otherwise.

### GetOrderOk

`func (o *NewExperimentVariant) GetOrderOk() (*int64, bool)`

GetOrderOk returns a tuple with the Order field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrder

`func (o *NewExperimentVariant) SetOrder(v int64)`

SetOrder sets Order field to given value.

### HasOrder

`func (o *NewExperimentVariant) HasOrder() bool`

HasOrder returns a boolean if a field has been set.

### GetAudienceId

`func (o *NewExperimentVariant) GetAudienceId() int64`

GetAudienceId returns the AudienceId field if non-nil, zero value otherwise.

### GetAudienceIdOk

`func (o *NewExperimentVariant) GetAudienceIdOk() (*int64, bool)`

GetAudienceIdOk returns a tuple with the AudienceId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAudienceId

`func (o *NewExperimentVariant) SetAudienceId(v int64)`

SetAudienceId sets AudienceId field to given value.

### HasAudienceId

`func (o *NewExperimentVariant) HasAudienceId() bool`

HasAudienceId returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


