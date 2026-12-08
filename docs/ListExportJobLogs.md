# ListExportJobLogs

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**TotalResultSize** | Pointer to **int64** | The total number of items. | [optional] 
**HasMore** | Pointer to **bool** |  | [optional] 
**Data** | Pointer to [**[]ExportJobLog**](ExportJobLog.md) |  | 

## Methods

### NewListExportJobLogs

`func NewListExportJobLogs(data []ExportJobLog, ) *ListExportJobLogs`

NewListExportJobLogs instantiates a new ListExportJobLogs object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListExportJobLogsWithDefaults

`func NewListExportJobLogsWithDefaults() *ListExportJobLogs`

NewListExportJobLogsWithDefaults instantiates a new ListExportJobLogs object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetTotalResultSize

`func (o *ListExportJobLogs) GetTotalResultSize() int64`

GetTotalResultSize returns the TotalResultSize field if non-nil, zero value otherwise.

### GetTotalResultSizeOk

`func (o *ListExportJobLogs) GetTotalResultSizeOk() (*int64, bool)`

GetTotalResultSizeOk returns a tuple with the TotalResultSize field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalResultSize

`func (o *ListExportJobLogs) SetTotalResultSize(v int64)`

SetTotalResultSize sets TotalResultSize field to given value.

### HasTotalResultSize

`func (o *ListExportJobLogs) HasTotalResultSize() bool`

HasTotalResultSize returns a boolean if a field has been set.

### GetHasMore

`func (o *ListExportJobLogs) GetHasMore() bool`

GetHasMore returns the HasMore field if non-nil, zero value otherwise.

### GetHasMoreOk

`func (o *ListExportJobLogs) GetHasMoreOk() (*bool, bool)`

GetHasMoreOk returns a tuple with the HasMore field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHasMore

`func (o *ListExportJobLogs) SetHasMore(v bool)`

SetHasMore sets HasMore field to given value.

### HasHasMore

`func (o *ListExportJobLogs) HasHasMore() bool`

HasHasMore returns a boolean if a field has been set.

### GetData

`func (o *ListExportJobLogs) GetData() []ExportJobLog`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *ListExportJobLogs) GetDataOk() (*[]ExportJobLog, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *ListExportJobLogs) SetData(v []ExportJobLog)`

SetData sets Data field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


