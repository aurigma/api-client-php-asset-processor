# Aurigma\AssetProcessor\DataAttributeProcessorApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**dataAttributeProcessorImportDataAttribute()**](DataAttributeProcessorApi.md#dataAttributeProcessorImportDataAttribute) | **POST** /api/processor/v1/data-attributes/import | Imports data attribute from source file and saves it to storage. |
| [**dataAttributeProcessorImportDataAttributeFromUrl()**](DataAttributeProcessorApi.md#dataAttributeProcessorImportDataAttributeFromUrl) | **POST** /api/processor/v1/data-attributes/import/from-url | Imports data attribute from remote source file and saves it to storage. |
| [**dataAttributeProcessorUpdate()**](DataAttributeProcessorApi.md#dataAttributeProcessorUpdate) | **POST** /api/processor/v1/data-attributes/{id}/update | Updates data attribute file and metadata in storage. |


## `dataAttributeProcessorImportDataAttribute()`

```php
dataAttributeProcessorImportDataAttribute($source_file, $tenant_id, $name, $path, $custom_fields): \Aurigma\AssetProcessor\Model\DataAttributeDto
```

Imports data attribute from source file and saves it to storage.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: ApiKey
$config = Aurigma\AssetProcessor\Configuration::getDefaultConfiguration()->setApiKey('X-API-Key', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = Aurigma\AssetProcessor\Configuration::getDefaultConfiguration()->setApiKeyPrefix('X-API-Key', 'Bearer');

// Configure OAuth2 access token for authorization: OAuth2ClientCredentials
$config = Aurigma\AssetProcessor\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');

// Configure OAuth2 access token for authorization: OAuth2Code
$config = Aurigma\AssetProcessor\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');

// Configure OAuth2 access token for authorization: OAuth2Implicit
$config = Aurigma\AssetProcessor\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');

// Configure API key authorization: Bearer
$config = Aurigma\AssetProcessor\Configuration::getDefaultConfiguration()->setApiKey('Authorization', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = Aurigma\AssetProcessor\Configuration::getDefaultConfiguration()->setApiKeyPrefix('Authorization', 'Bearer');


$apiInstance = new Aurigma\AssetProcessor\Api\DataAttributeProcessorApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$source_file = "/path/to/file.txt"; // \SplFileObject | Data attribute source file.
$tenant_id = 56; // int | Tenant ID.
$name = 'name_example'; // string | Data attribute name.
$path = 'path_example'; // string | Data attribute location (folder path).
$custom_fields = NULL; // array<string,mixed> | Data attribute custom attributes.

try {
    $result = $apiInstance->dataAttributeProcessorImportDataAttribute($source_file, $tenant_id, $name, $path, $custom_fields);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DataAttributeProcessorApi->dataAttributeProcessorImportDataAttribute: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **source_file** | **\SplFileObject****\SplFileObject**| Data attribute source file. | |
| **tenant_id** | **int**| Tenant ID. | [optional] |
| **name** | **string**| Data attribute name. | [optional] |
| **path** | **string**| Data attribute location (folder path). | [optional] |
| **custom_fields** | [**array<string,mixed>**](../Model/array.md)| Data attribute custom attributes. | [optional] |

### Return type

[**\Aurigma\AssetProcessor\Model\DataAttributeDto**](../Model/DataAttributeDto.md)

### Authorization

[ApiKey](../../README.md#ApiKey), [OAuth2ClientCredentials](../../README.md#OAuth2ClientCredentials), [OAuth2Code](../../README.md#OAuth2Code), [OAuth2Implicit](../../README.md#OAuth2Implicit), [Bearer](../../README.md#Bearer)

### HTTP request headers

- **Content-Type**: `multipart/form-data`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `dataAttributeProcessorImportDataAttributeFromUrl()`

```php
dataAttributeProcessorImportDataAttributeFromUrl($tenant_id, $import_data_attribute_from_url_model): \Aurigma\AssetProcessor\Model\DataAttributeDto
```

Imports data attribute from remote source file and saves it to storage.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: ApiKey
$config = Aurigma\AssetProcessor\Configuration::getDefaultConfiguration()->setApiKey('X-API-Key', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = Aurigma\AssetProcessor\Configuration::getDefaultConfiguration()->setApiKeyPrefix('X-API-Key', 'Bearer');

// Configure OAuth2 access token for authorization: OAuth2ClientCredentials
$config = Aurigma\AssetProcessor\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');

// Configure OAuth2 access token for authorization: OAuth2Code
$config = Aurigma\AssetProcessor\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');

// Configure OAuth2 access token for authorization: OAuth2Implicit
$config = Aurigma\AssetProcessor\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');

// Configure API key authorization: Bearer
$config = Aurigma\AssetProcessor\Configuration::getDefaultConfiguration()->setApiKey('Authorization', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = Aurigma\AssetProcessor\Configuration::getDefaultConfiguration()->setApiKeyPrefix('Authorization', 'Bearer');


$apiInstance = new Aurigma\AssetProcessor\Api\DataAttributeProcessorApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$tenant_id = 56; // int | Tenant ID.
$import_data_attribute_from_url_model = new \Aurigma\AssetProcessor\Model\ImportDataAttributeFromUrlModel(); // \Aurigma\AssetProcessor\Model\ImportDataAttributeFromUrlModel | Import operation parameters.

try {
    $result = $apiInstance->dataAttributeProcessorImportDataAttributeFromUrl($tenant_id, $import_data_attribute_from_url_model);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DataAttributeProcessorApi->dataAttributeProcessorImportDataAttributeFromUrl: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **tenant_id** | **int**| Tenant ID. | [optional] |
| **import_data_attribute_from_url_model** | [**\Aurigma\AssetProcessor\Model\ImportDataAttributeFromUrlModel**](../Model/ImportDataAttributeFromUrlModel.md)| Import operation parameters. | [optional] |

### Return type

[**\Aurigma\AssetProcessor\Model\DataAttributeDto**](../Model/DataAttributeDto.md)

### Authorization

[ApiKey](../../README.md#ApiKey), [OAuth2ClientCredentials](../../README.md#OAuth2ClientCredentials), [OAuth2Code](../../README.md#OAuth2Code), [OAuth2Implicit](../../README.md#OAuth2Implicit), [Bearer](../../README.md#Bearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `dataAttributeProcessorUpdate()`

```php
dataAttributeProcessorUpdate($id, $tenant_id, $name, $path, $custom_fields, $file): \Aurigma\AssetProcessor\Model\DataAttributeDto
```

Updates data attribute file and metadata in storage.

If file is not provided metadata will be updated using file taken from storage.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: ApiKey
$config = Aurigma\AssetProcessor\Configuration::getDefaultConfiguration()->setApiKey('X-API-Key', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = Aurigma\AssetProcessor\Configuration::getDefaultConfiguration()->setApiKeyPrefix('X-API-Key', 'Bearer');

// Configure OAuth2 access token for authorization: OAuth2ClientCredentials
$config = Aurigma\AssetProcessor\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');

// Configure OAuth2 access token for authorization: OAuth2Code
$config = Aurigma\AssetProcessor\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');

// Configure OAuth2 access token for authorization: OAuth2Implicit
$config = Aurigma\AssetProcessor\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');

// Configure API key authorization: Bearer
$config = Aurigma\AssetProcessor\Configuration::getDefaultConfiguration()->setApiKey('Authorization', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = Aurigma\AssetProcessor\Configuration::getDefaultConfiguration()->setApiKeyPrefix('Authorization', 'Bearer');


$apiInstance = new Aurigma\AssetProcessor\Api\DataAttributeProcessorApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | Data attribute entity unique identifier.
$tenant_id = 56; // int | Tenant ID.
$name = 'name_example'; // string | Data attribute name.
$path = 'path_example'; // string | Data attribute location (folder path).
$custom_fields = NULL; // array<string,mixed> | Data attribute custom attributes.
$file = "/path/to/file.txt"; // \SplFileObject | Data attribute source file.

try {
    $result = $apiInstance->dataAttributeProcessorUpdate($id, $tenant_id, $name, $path, $custom_fields, $file);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DataAttributeProcessorApi->dataAttributeProcessorUpdate: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| Data attribute entity unique identifier. | |
| **tenant_id** | **int**| Tenant ID. | [optional] |
| **name** | **string**| Data attribute name. | [optional] |
| **path** | **string**| Data attribute location (folder path). | [optional] |
| **custom_fields** | [**array<string,mixed>**](../Model/array.md)| Data attribute custom attributes. | [optional] |
| **file** | **\SplFileObject****\SplFileObject**| Data attribute source file. | [optional] |

### Return type

[**\Aurigma\AssetProcessor\Model\DataAttributeDto**](../Model/DataAttributeDto.md)

### Authorization

[ApiKey](../../README.md#ApiKey), [OAuth2ClientCredentials](../../README.md#OAuth2ClientCredentials), [OAuth2Code](../../README.md#OAuth2Code), [OAuth2Implicit](../../README.md#OAuth2Implicit), [Bearer](../../README.md#Bearer)

### HTTP request headers

- **Content-Type**: `multipart/form-data`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
