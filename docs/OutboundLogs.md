# OutboundLogs

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**NextCursor** | Pointer to **string** | Cursor for the next page of results. Omitted when there are no more results. | [optional] 
**Data** | Pointer to **[]map[string]interface{}** | List of outbound log entries. The &#x60;type&#x60; field determines the kind of entry. When an error ends the response, an &#x60;OutboundLogStreamErrorEntry&#x60; is the last item and the response is incomplete. | 

## Methods

### NewOutboundLogs

`func NewOutboundLogs(data []map[string]interface{}, ) *OutboundLogs`

NewOutboundLogs instantiates a new OutboundLogs object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewOutboundLogsWithDefaults

`func NewOutboundLogsWithDefaults() *OutboundLogs`

NewOutboundLogsWithDefaults instantiates a new OutboundLogs object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetNextCursor

`func (o *OutboundLogs) GetNextCursor() string`

GetNextCursor returns the NextCursor field if non-nil, zero value otherwise.

### GetNextCursorOk

`func (o *OutboundLogs) GetNextCursorOk() (*string, bool)`

GetNextCursorOk returns a tuple with the NextCursor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNextCursor

`func (o *OutboundLogs) SetNextCursor(v string)`

SetNextCursor sets NextCursor field to given value.

### HasNextCursor

`func (o *OutboundLogs) HasNextCursor() bool`

HasNextCursor returns a boolean if a field has been set.

### GetData

`func (o *OutboundLogs) GetData() []map[string]interface{}`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *OutboundLogs) GetDataOk() (*[]map[string]interface{}, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *OutboundLogs) SetData(v []map[string]interface{})`

SetData sets Data field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


