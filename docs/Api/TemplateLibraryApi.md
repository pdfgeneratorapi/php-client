# PDFGeneratorAPI\TemplateLibraryApi

All URIs are relative to https://us1.pdfgeneratorapi.com/api/v4, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getTemplateLibrary()**](TemplateLibraryApi.md#getTemplateLibrary) | **GET** /templates/library | Get template library |
| [**getTemplateLibraryItem()**](TemplateLibraryApi.md#getTemplateLibraryItem) | **GET** /templates/library/{publicId} | Open template from the library |
| [**getTemplateLibraryItems()**](TemplateLibraryApi.md#getTemplateLibraryItems) | **GET** /templates/library/items | Open several templates from the library |


## `getTemplateLibrary()`

```php
getTemplateLibrary($tags): \PDFGeneratorAPI\Model\GetTemplateLibrary200Response
```

Get template library

Returns a list of publicly available templates from the template library.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new PDFGeneratorAPI\Api\TemplateLibraryApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$tags = 'tags_example'; // string | Filter template by tags

try {
    $result = $apiInstance->getTemplateLibrary($tags);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling TemplateLibraryApi->getTemplateLibrary: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **tags** | **string**| Filter template by tags | [optional] |

### Return type

[**\PDFGeneratorAPI\Model\GetTemplateLibrary200Response**](../Model/GetTemplateLibrary200Response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getTemplateLibraryItem()`

```php
getTemplateLibraryItem($public_id, $images): \PDFGeneratorAPI\Model\InlineObject18
```

Open template from the library

Returns the template definition for a public template identified by its `public_id`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new PDFGeneratorAPI\Api\TemplateLibraryApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$public_id = bac8381bce1982e5f6957a0f52371336; // string | Resource public id
$images = 'include'; // string | `omit` replaces every file embedded in the definition with a short marker naming its type and size, such as `[omitted: image/png, 48 KB]`: an image given as a data URI (a component's `value`, a page's `backgroundImage`, an entry of `resources`) and the `backgroundPdf`. The rest of the definition is unchanged. A definition that still carries a marker cannot be saved: read the template with its images to change it, or change it with the template builder. `include`, the default, returns the definition whole.

try {
    $result = $apiInstance->getTemplateLibraryItem($public_id, $images);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling TemplateLibraryApi->getTemplateLibraryItem: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **public_id** | **string**| Resource public id | |
| **images** | **string**| &#x60;omit&#x60; replaces every file embedded in the definition with a short marker naming its type and size, such as &#x60;[omitted: image/png, 48 KB]&#x60;: an image given as a data URI (a component&#39;s &#x60;value&#x60;, a page&#39;s &#x60;backgroundImage&#x60;, an entry of &#x60;resources&#x60;) and the &#x60;backgroundPdf&#x60;. The rest of the definition is unchanged. A definition that still carries a marker cannot be saved: read the template with its images to change it, or change it with the template builder. &#x60;include&#x60;, the default, returns the definition whole. | [optional] [default to &#39;include&#39;] |

### Return type

[**\PDFGeneratorAPI\Model\InlineObject18**](../Model/InlineObject18.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getTemplateLibraryItems()`

```php
getTemplateLibraryItems($ids, $images): \PDFGeneratorAPI\Model\GetTemplateLibraryItems200Response
```

Open several templates from the library

Returns the template definitions of up to 5 public templates in one call, in the order of `ids`. An unknown `public_id` answers 404.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new PDFGeneratorAPI\Api\TemplateLibraryApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$ids = ["invoice","quote"]; // string[] | The `public_id`s of the library templates to open, comma separated, at most 5 and each once.
$images = 'include'; // string | `omit` replaces every file embedded in the definition with a short marker naming its type and size, such as `[omitted: image/png, 48 KB]`: an image given as a data URI (a component's `value`, a page's `backgroundImage`, an entry of `resources`) and the `backgroundPdf`. The rest of the definition is unchanged. A definition that still carries a marker cannot be saved: read the template with its images to change it, or change it with the template builder. `include`, the default, returns the definition whole.

try {
    $result = $apiInstance->getTemplateLibraryItems($ids, $images);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling TemplateLibraryApi->getTemplateLibraryItems: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **ids** | [**string[]**](../Model/string.md)| The &#x60;public_id&#x60;s of the library templates to open, comma separated, at most 5 and each once. | |
| **images** | **string**| &#x60;omit&#x60; replaces every file embedded in the definition with a short marker naming its type and size, such as &#x60;[omitted: image/png, 48 KB]&#x60;: an image given as a data URI (a component&#39;s &#x60;value&#x60;, a page&#39;s &#x60;backgroundImage&#x60;, an entry of &#x60;resources&#x60;) and the &#x60;backgroundPdf&#x60;. The rest of the definition is unchanged. A definition that still carries a marker cannot be saved: read the template with its images to change it, or change it with the template builder. &#x60;include&#x60;, the default, returns the definition whole. | [optional] [default to &#39;include&#39;] |

### Return type

[**\PDFGeneratorAPI\Model\GetTemplateLibraryItems200Response**](../Model/GetTemplateLibraryItems200Response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
