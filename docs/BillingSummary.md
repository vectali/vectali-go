# BillingSummary

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Mode** | **string** |  | 
**AvailablePlans** | Pointer to **[]string** |  | [optional] 
**FreeExports** | [**BillingSummaryFreeExports**](BillingSummaryFreeExports.md) |  | 
**FreeApiConversions** | [**BillingSummaryFreeExports**](BillingSummaryFreeExports.md) |  | 
**WebCredits** | [**BillingSummaryWebCredits**](BillingSummaryWebCredits.md) |  | 
**ApiCredits** | [**BillingSummaryApiCredits**](BillingSummaryApiCredits.md) |  | 
**WebPro** | [**BillingSummaryWebPro**](BillingSummaryWebPro.md) |  | 
**ApiStarter** | [**BillingSummaryApiStarter**](BillingSummaryApiStarter.md) |  | 
**CustomerPortalAvailable** | **bool** |  | 

## Methods

### NewBillingSummary

`func NewBillingSummary(mode string, freeExports BillingSummaryFreeExports, freeApiConversions BillingSummaryFreeExports, webCredits BillingSummaryWebCredits, apiCredits BillingSummaryApiCredits, webPro BillingSummaryWebPro, apiStarter BillingSummaryApiStarter, customerPortalAvailable bool, ) *BillingSummary`

NewBillingSummary instantiates a new BillingSummary object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBillingSummaryWithDefaults

`func NewBillingSummaryWithDefaults() *BillingSummary`

NewBillingSummaryWithDefaults instantiates a new BillingSummary object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMode

`func (o *BillingSummary) GetMode() string`

GetMode returns the Mode field if non-nil, zero value otherwise.

### GetModeOk

`func (o *BillingSummary) GetModeOk() (*string, bool)`

GetModeOk returns a tuple with the Mode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMode

`func (o *BillingSummary) SetMode(v string)`

SetMode sets Mode field to given value.


### GetAvailablePlans

`func (o *BillingSummary) GetAvailablePlans() []string`

GetAvailablePlans returns the AvailablePlans field if non-nil, zero value otherwise.

### GetAvailablePlansOk

`func (o *BillingSummary) GetAvailablePlansOk() (*[]string, bool)`

GetAvailablePlansOk returns a tuple with the AvailablePlans field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAvailablePlans

`func (o *BillingSummary) SetAvailablePlans(v []string)`

SetAvailablePlans sets AvailablePlans field to given value.

### HasAvailablePlans

`func (o *BillingSummary) HasAvailablePlans() bool`

HasAvailablePlans returns a boolean if a field has been set.

### GetFreeExports

`func (o *BillingSummary) GetFreeExports() BillingSummaryFreeExports`

GetFreeExports returns the FreeExports field if non-nil, zero value otherwise.

### GetFreeExportsOk

`func (o *BillingSummary) GetFreeExportsOk() (*BillingSummaryFreeExports, bool)`

GetFreeExportsOk returns a tuple with the FreeExports field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFreeExports

`func (o *BillingSummary) SetFreeExports(v BillingSummaryFreeExports)`

SetFreeExports sets FreeExports field to given value.


### GetFreeApiConversions

`func (o *BillingSummary) GetFreeApiConversions() BillingSummaryFreeExports`

GetFreeApiConversions returns the FreeApiConversions field if non-nil, zero value otherwise.

### GetFreeApiConversionsOk

`func (o *BillingSummary) GetFreeApiConversionsOk() (*BillingSummaryFreeExports, bool)`

GetFreeApiConversionsOk returns a tuple with the FreeApiConversions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFreeApiConversions

`func (o *BillingSummary) SetFreeApiConversions(v BillingSummaryFreeExports)`

SetFreeApiConversions sets FreeApiConversions field to given value.


### GetWebCredits

`func (o *BillingSummary) GetWebCredits() BillingSummaryWebCredits`

GetWebCredits returns the WebCredits field if non-nil, zero value otherwise.

### GetWebCreditsOk

`func (o *BillingSummary) GetWebCreditsOk() (*BillingSummaryWebCredits, bool)`

GetWebCreditsOk returns a tuple with the WebCredits field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebCredits

`func (o *BillingSummary) SetWebCredits(v BillingSummaryWebCredits)`

SetWebCredits sets WebCredits field to given value.


### GetApiCredits

`func (o *BillingSummary) GetApiCredits() BillingSummaryApiCredits`

GetApiCredits returns the ApiCredits field if non-nil, zero value otherwise.

### GetApiCreditsOk

`func (o *BillingSummary) GetApiCreditsOk() (*BillingSummaryApiCredits, bool)`

GetApiCreditsOk returns a tuple with the ApiCredits field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApiCredits

`func (o *BillingSummary) SetApiCredits(v BillingSummaryApiCredits)`

SetApiCredits sets ApiCredits field to given value.


### GetWebPro

`func (o *BillingSummary) GetWebPro() BillingSummaryWebPro`

GetWebPro returns the WebPro field if non-nil, zero value otherwise.

### GetWebProOk

`func (o *BillingSummary) GetWebProOk() (*BillingSummaryWebPro, bool)`

GetWebProOk returns a tuple with the WebPro field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebPro

`func (o *BillingSummary) SetWebPro(v BillingSummaryWebPro)`

SetWebPro sets WebPro field to given value.


### GetApiStarter

`func (o *BillingSummary) GetApiStarter() BillingSummaryApiStarter`

GetApiStarter returns the ApiStarter field if non-nil, zero value otherwise.

### GetApiStarterOk

`func (o *BillingSummary) GetApiStarterOk() (*BillingSummaryApiStarter, bool)`

GetApiStarterOk returns a tuple with the ApiStarter field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApiStarter

`func (o *BillingSummary) SetApiStarter(v BillingSummaryApiStarter)`

SetApiStarter sets ApiStarter field to given value.


### GetCustomerPortalAvailable

`func (o *BillingSummary) GetCustomerPortalAvailable() bool`

GetCustomerPortalAvailable returns the CustomerPortalAvailable field if non-nil, zero value otherwise.

### GetCustomerPortalAvailableOk

`func (o *BillingSummary) GetCustomerPortalAvailableOk() (*bool, bool)`

GetCustomerPortalAvailableOk returns a tuple with the CustomerPortalAvailable field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomerPortalAvailable

`func (o *BillingSummary) SetCustomerPortalAvailable(v bool)`

SetCustomerPortalAvailable sets CustomerPortalAvailable field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


