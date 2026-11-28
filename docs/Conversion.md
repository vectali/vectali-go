# Conversion

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Svg** | **string** |  | 
**Format** | **string** |  | 
**ConversionId** | **string** |  | 
**ProcessingMs** | **int32** |  | 
**Paths** | **int32** | Artwork path count, excluding clipping paths, masks, definitions and seam helpers. Not a quality score. | 
**OptimizedBytes** | **int32** |  | 
**AllowanceUsedThisCall** | Pointer to **int32** |  | [optional] 
**ReusedResult** | Pointer to **bool** |  | [optional] 

## Methods

### NewConversion

`func NewConversion(svg string, format string, conversionId string, processingMs int32, paths int32, optimizedBytes int32, ) *Conversion`

NewConversion instantiates a new Conversion object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewConversionWithDefaults

`func NewConversionWithDefaults() *Conversion`

NewConversionWithDefaults instantiates a new Conversion object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSvg

`func (o *Conversion) GetSvg() string`

GetSvg returns the Svg field if non-nil, zero value otherwise.

### GetSvgOk

`func (o *Conversion) GetSvgOk() (*string, bool)`

GetSvgOk returns a tuple with the Svg field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSvg

`func (o *Conversion) SetSvg(v string)`

SetSvg sets Svg field to given value.


### GetFormat

`func (o *Conversion) GetFormat() string`

GetFormat returns the Format field if non-nil, zero value otherwise.

### GetFormatOk

`func (o *Conversion) GetFormatOk() (*string, bool)`

GetFormatOk returns a tuple with the Format field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFormat

`func (o *Conversion) SetFormat(v string)`

SetFormat sets Format field to given value.


### GetConversionId

`func (o *Conversion) GetConversionId() string`

GetConversionId returns the ConversionId field if non-nil, zero value otherwise.

### GetConversionIdOk

`func (o *Conversion) GetConversionIdOk() (*string, bool)`

GetConversionIdOk returns a tuple with the ConversionId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConversionId

`func (o *Conversion) SetConversionId(v string)`

SetConversionId sets ConversionId field to given value.


### GetProcessingMs

`func (o *Conversion) GetProcessingMs() int32`

GetProcessingMs returns the ProcessingMs field if non-nil, zero value otherwise.

### GetProcessingMsOk

`func (o *Conversion) GetProcessingMsOk() (*int32, bool)`

GetProcessingMsOk returns a tuple with the ProcessingMs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProcessingMs

`func (o *Conversion) SetProcessingMs(v int32)`

SetProcessingMs sets ProcessingMs field to given value.


### GetPaths

`func (o *Conversion) GetPaths() int32`

GetPaths returns the Paths field if non-nil, zero value otherwise.

### GetPathsOk

`func (o *Conversion) GetPathsOk() (*int32, bool)`

GetPathsOk returns a tuple with the Paths field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPaths

`func (o *Conversion) SetPaths(v int32)`

SetPaths sets Paths field to given value.


### GetOptimizedBytes

`func (o *Conversion) GetOptimizedBytes() int32`

GetOptimizedBytes returns the OptimizedBytes field if non-nil, zero value otherwise.

### GetOptimizedBytesOk

`func (o *Conversion) GetOptimizedBytesOk() (*int32, bool)`

GetOptimizedBytesOk returns a tuple with the OptimizedBytes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOptimizedBytes

`func (o *Conversion) SetOptimizedBytes(v int32)`

SetOptimizedBytes sets OptimizedBytes field to given value.


### GetAllowanceUsedThisCall

`func (o *Conversion) GetAllowanceUsedThisCall() int32`

GetAllowanceUsedThisCall returns the AllowanceUsedThisCall field if non-nil, zero value otherwise.

### GetAllowanceUsedThisCallOk

`func (o *Conversion) GetAllowanceUsedThisCallOk() (*int32, bool)`

GetAllowanceUsedThisCallOk returns a tuple with the AllowanceUsedThisCall field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAllowanceUsedThisCall

`func (o *Conversion) SetAllowanceUsedThisCall(v int32)`

SetAllowanceUsedThisCall sets AllowanceUsedThisCall field to given value.

### HasAllowanceUsedThisCall

`func (o *Conversion) HasAllowanceUsedThisCall() bool`

HasAllowanceUsedThisCall returns a boolean if a field has been set.

### GetReusedResult

`func (o *Conversion) GetReusedResult() bool`

GetReusedResult returns the ReusedResult field if non-nil, zero value otherwise.

### GetReusedResultOk

`func (o *Conversion) GetReusedResultOk() (*bool, bool)`

GetReusedResultOk returns a tuple with the ReusedResult field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReusedResult

`func (o *Conversion) SetReusedResult(v bool)`

SetReusedResult sets ReusedResult field to given value.

### HasReusedResult

`func (o *Conversion) HasReusedResult() bool`

HasReusedResult returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


