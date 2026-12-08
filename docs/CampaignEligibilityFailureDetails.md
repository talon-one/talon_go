# CampaignEligibilityFailureDetails

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**FailureCode** | Pointer to **string** | A code identifying why the customer was not eligible for the campaign.  - &#x60;ALL_RULES_FAILED&#x60;: Every rule in the campaign failed for the customer,  so they are not eligible for the campaign.  - &#x60;SKIPPED&#x60;: The campaign was not applied in the current session because  it was not selected for evaluation. For example, another campaign in the  same evaluation group took precedence.  - &#x60;AUDIENCE_NOT_MATCHED&#x60;: The campaign was not evaluated because the  customer profile is not a member of any audience that the campaign targets.  - &#x60;STORE_NOT_MATCHED&#x60;: The campaign was not evaluated because it is linked to specific stores, and the session contains no &#x60;storeIntegrationId&#x60; or the store is not linked to the campaign.  | 

## Methods

### NewCampaignEligibilityFailureDetails

`func NewCampaignEligibilityFailureDetails(failureCode string, ) *CampaignEligibilityFailureDetails`

NewCampaignEligibilityFailureDetails instantiates a new CampaignEligibilityFailureDetails object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCampaignEligibilityFailureDetailsWithDefaults

`func NewCampaignEligibilityFailureDetailsWithDefaults() *CampaignEligibilityFailureDetails`

NewCampaignEligibilityFailureDetailsWithDefaults instantiates a new CampaignEligibilityFailureDetails object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetFailureCode

`func (o *CampaignEligibilityFailureDetails) GetFailureCode() string`

GetFailureCode returns the FailureCode field if non-nil, zero value otherwise.

### GetFailureCodeOk

`func (o *CampaignEligibilityFailureDetails) GetFailureCodeOk() (*string, bool)`

GetFailureCodeOk returns a tuple with the FailureCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFailureCode

`func (o *CampaignEligibilityFailureDetails) SetFailureCode(v string)`

SetFailureCode sets FailureCode field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


