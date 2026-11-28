# \DefaultAPI

All URIs are relative to *https://api.vectali.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**ConvertImage**](DefaultAPI.md#ConvertImage) | **Post** /api/v1/vectorize | Convert a PNG, JPG, GIF, BMP or WebP into SVG
[**GetAllowance**](DefaultAPI.md#GetAllowance) | **Get** /api/v1/billing | Read current account allowance
[**GetVector**](DefaultAPI.md#GetVector) | **Get** /api/v1/files/{conversion_id}/{format} | Download an owned vector as SVG, PDF, EPS or DXF
[**Health**](DefaultAPI.md#Health) | **Get** /health | Check service availability



## ConvertImage

> Conversion ConvertImage(ctx).Image(image).IdempotencyKey(idempotencyKey).Execute()

Convert a PNG, JPG, GIF, BMP or WebP into SVG



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/vectali/vectali-go"
)

func main() {
	image := os.NewFile(1234, "some_file") // *os.File | PNG, JPG, GIF, BMP or WebP, up to 10485760 bytes and 4000000 pixels (4096 per side).
	idempotencyKey := "idempotencyKey_example" // string | Recommended: reuse the same key with identical image bytes when retrying. Different bytes with a completed key return 409 idempotency_conflict. Omission creates a fresh key per call. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DefaultAPI.ConvertImage(context.Background()).Image(image).IdempotencyKey(idempotencyKey).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DefaultAPI.ConvertImage``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ConvertImage`: Conversion
	fmt.Fprintf(os.Stdout, "Response from `DefaultAPI.ConvertImage`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiConvertImageRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **image** | ***os.File** | PNG, JPG, GIF, BMP or WebP, up to 10485760 bytes and 4000000 pixels (4096 per side). | 
 **idempotencyKey** | **string** | Recommended: reuse the same key with identical image bytes when retrying. Different bytes with a completed key return 409 idempotency_conflict. Omission creates a fresh key per call. | 

### Return type

[**Conversion**](Conversion.md)

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

- **Content-Type**: multipart/form-data
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetAllowance

> BillingSummary GetAllowance(ctx).Execute()

Read current account allowance



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/vectali/vectali-go"
)

func main() {

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DefaultAPI.GetAllowance(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DefaultAPI.GetAllowance``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetAllowance`: BillingSummary
	fmt.Fprintf(os.Stdout, "Response from `DefaultAPI.GetAllowance`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetAllowanceRequest struct via the builder pattern


### Return type

[**BillingSummary**](BillingSummary.md)

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetVector

> *os.File GetVector(ctx, conversionId, format).Execute()

Download an owned vector as SVG, PDF, EPS or DXF



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/vectali/vectali-go"
)

func main() {
	conversionId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | 
	format := "format_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DefaultAPI.GetVector(context.Background(), conversionId, format).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DefaultAPI.GetVector``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetVector`: *os.File
	fmt.Fprintf(os.Stdout, "Response from `DefaultAPI.GetVector`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**conversionId** | **string** |  | 
**format** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetVectorRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

[***os.File**](*os.File.md)

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: image/svg+xml, application/pdf, application/postscript, image/vnd.dxf, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## Health

> Health200Response Health(ctx).Execute()

Check service availability



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/vectali/vectali-go"
)

func main() {

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DefaultAPI.Health(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DefaultAPI.Health``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `Health`: Health200Response
	fmt.Fprintf(os.Stdout, "Response from `DefaultAPI.Health`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiHealthRequest struct via the builder pattern


### Return type

[**Health200Response**](Health200Response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

