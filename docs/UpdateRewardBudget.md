# UpdateRewardBudget

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Limit** | Pointer to **int64** | The new limit for the maximum number of times the reward can be unlocked in the given period. | 

## Methods

### NewUpdateRewardBudget

`func NewUpdateRewardBudget(limit int64, ) *UpdateRewardBudget`

NewUpdateRewardBudget instantiates a new UpdateRewardBudget object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUpdateRewardBudgetWithDefaults

`func NewUpdateRewardBudgetWithDefaults() *UpdateRewardBudget`

NewUpdateRewardBudgetWithDefaults instantiates a new UpdateRewardBudget object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetLimit

`func (o *UpdateRewardBudget) GetLimit() int64`

GetLimit returns the Limit field if non-nil, zero value otherwise.

### GetLimitOk

`func (o *UpdateRewardBudget) GetLimitOk() (*int64, bool)`

GetLimitOk returns a tuple with the Limit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLimit

`func (o *UpdateRewardBudget) SetLimit(v int64)`

SetLimit sets Limit field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


