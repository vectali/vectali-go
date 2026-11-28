# BillingSummaryApiStarter

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Plan** | Pointer to **NullableString** |  | [optional] 
**Active** | **bool** |  | 
**Status** | **NullableString** |  | 
**Limit** | **int32** |  | 
**Used** | **int32** |  | 
**Remaining** | **int32** |  | 
**CurrentPeriodStart** | **NullableString** |  | 
**CurrentPeriodEnd** | **NullableString** |  | 
**CancelAtPeriodEnd** | **bool** |  | 

## Methods

### NewBillingSummaryApiStarter

`func NewBillingSummaryApiStarter(active bool, status NullableString, limit int32, used int32, remaining int32, currentPeriodStart NullableString, currentPeriodEnd NullableString, cancelAtPeriodEnd bool, ) *BillingSummaryApiStarter`

NewBillingSummaryApiStarter instantiates a new BillingSummaryApiStarter object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBillingSummaryApiStarterWithDefaults

`func NewBillingSummaryApiStarterWithDefaults() *BillingSummaryApiStarter`

NewBillingSummaryApiStarterWithDefaults instantiates a new BillingSummaryApiStarter object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetPlan

`func (o *BillingSummaryApiStarter) GetPlan() string`

GetPlan returns the Plan field if non-nil, zero value otherwise.

### GetPlanOk

`func (o *BillingSummaryApiStarter) GetPlanOk() (*string, bool)`

GetPlanOk returns a tuple with the Plan field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlan

`func (o *BillingSummaryApiStarter) SetPlan(v string)`

SetPlan sets Plan field to given value.

### HasPlan

`func (o *BillingSummaryApiStarter) HasPlan() bool`

HasPlan returns a boolean if a field has been set.

### SetPlanNil

`func (o *BillingSummaryApiStarter) SetPlanNil(b bool)`

 SetPlanNil sets the value for Plan to be an explicit nil

### UnsetPlan
`func (o *BillingSummaryApiStarter) UnsetPlan()`

UnsetPlan ensures that no value is present for Plan, not even an explicit nil
### GetActive

`func (o *BillingSummaryApiStarter) GetActive() bool`

GetActive returns the Active field if non-nil, zero value otherwise.

### GetActiveOk

`func (o *BillingSummaryApiStarter) GetActiveOk() (*bool, bool)`

GetActiveOk returns a tuple with the Active field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActive

`func (o *BillingSummaryApiStarter) SetActive(v bool)`

SetActive sets Active field to given value.


### GetStatus

`func (o *BillingSummaryApiStarter) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *BillingSummaryApiStarter) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *BillingSummaryApiStarter) SetStatus(v string)`

SetStatus sets Status field to given value.


### SetStatusNil

`func (o *BillingSummaryApiStarter) SetStatusNil(b bool)`

 SetStatusNil sets the value for Status to be an explicit nil

### UnsetStatus
`func (o *BillingSummaryApiStarter) UnsetStatus()`

UnsetStatus ensures that no value is present for Status, not even an explicit nil
### GetLimit

`func (o *BillingSummaryApiStarter) GetLimit() int32`

GetLimit returns the Limit field if non-nil, zero value otherwise.

### GetLimitOk

`func (o *BillingSummaryApiStarter) GetLimitOk() (*int32, bool)`

GetLimitOk returns a tuple with the Limit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLimit

`func (o *BillingSummaryApiStarter) SetLimit(v int32)`

SetLimit sets Limit field to given value.


### GetUsed

`func (o *BillingSummaryApiStarter) GetUsed() int32`

GetUsed returns the Used field if non-nil, zero value otherwise.

### GetUsedOk

`func (o *BillingSummaryApiStarter) GetUsedOk() (*int32, bool)`

GetUsedOk returns a tuple with the Used field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUsed

`func (o *BillingSummaryApiStarter) SetUsed(v int32)`

SetUsed sets Used field to given value.


### GetRemaining

`func (o *BillingSummaryApiStarter) GetRemaining() int32`

GetRemaining returns the Remaining field if non-nil, zero value otherwise.

### GetRemainingOk

`func (o *BillingSummaryApiStarter) GetRemainingOk() (*int32, bool)`

GetRemainingOk returns a tuple with the Remaining field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRemaining

`func (o *BillingSummaryApiStarter) SetRemaining(v int32)`

SetRemaining sets Remaining field to given value.


### GetCurrentPeriodStart

`func (o *BillingSummaryApiStarter) GetCurrentPeriodStart() string`

GetCurrentPeriodStart returns the CurrentPeriodStart field if non-nil, zero value otherwise.

### GetCurrentPeriodStartOk

`func (o *BillingSummaryApiStarter) GetCurrentPeriodStartOk() (*string, bool)`

GetCurrentPeriodStartOk returns a tuple with the CurrentPeriodStart field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCurrentPeriodStart

`func (o *BillingSummaryApiStarter) SetCurrentPeriodStart(v string)`

SetCurrentPeriodStart sets CurrentPeriodStart field to given value.


### SetCurrentPeriodStartNil

`func (o *BillingSummaryApiStarter) SetCurrentPeriodStartNil(b bool)`

 SetCurrentPeriodStartNil sets the value for CurrentPeriodStart to be an explicit nil

### UnsetCurrentPeriodStart
`func (o *BillingSummaryApiStarter) UnsetCurrentPeriodStart()`

UnsetCurrentPeriodStart ensures that no value is present for CurrentPeriodStart, not even an explicit nil
### GetCurrentPeriodEnd

`func (o *BillingSummaryApiStarter) GetCurrentPeriodEnd() string`

GetCurrentPeriodEnd returns the CurrentPeriodEnd field if non-nil, zero value otherwise.

### GetCurrentPeriodEndOk

`func (o *BillingSummaryApiStarter) GetCurrentPeriodEndOk() (*string, bool)`

GetCurrentPeriodEndOk returns a tuple with the CurrentPeriodEnd field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCurrentPeriodEnd

`func (o *BillingSummaryApiStarter) SetCurrentPeriodEnd(v string)`

SetCurrentPeriodEnd sets CurrentPeriodEnd field to given value.


### SetCurrentPeriodEndNil

`func (o *BillingSummaryApiStarter) SetCurrentPeriodEndNil(b bool)`

 SetCurrentPeriodEndNil sets the value for CurrentPeriodEnd to be an explicit nil

### UnsetCurrentPeriodEnd
`func (o *BillingSummaryApiStarter) UnsetCurrentPeriodEnd()`

UnsetCurrentPeriodEnd ensures that no value is present for CurrentPeriodEnd, not even an explicit nil
### GetCancelAtPeriodEnd

`func (o *BillingSummaryApiStarter) GetCancelAtPeriodEnd() bool`

GetCancelAtPeriodEnd returns the CancelAtPeriodEnd field if non-nil, zero value otherwise.

### GetCancelAtPeriodEndOk

`func (o *BillingSummaryApiStarter) GetCancelAtPeriodEndOk() (*bool, bool)`

GetCancelAtPeriodEndOk returns a tuple with the CancelAtPeriodEnd field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCancelAtPeriodEnd

`func (o *BillingSummaryApiStarter) SetCancelAtPeriodEnd(v bool)`

SetCancelAtPeriodEnd sets CancelAtPeriodEnd field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


