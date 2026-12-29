# Idealogic\RegistrationAPI\AffiliationOrderResourceApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**reportAffiliationOrder()**](AffiliationOrderResourceApi.md#reportAffiliationOrder) | **POST** /api/affiliations/order | Report an affiliation order&#39;s state |


## `reportAffiliationOrder()`

```php
reportAffiliationOrder($affiliation_order_report_dto): \Idealogic\RegistrationAPI\Model\AffiliationStandingDTO[]
```

Report an affiliation order's state

The store reports an order's state. The affiliating body is taken from the credential; the request names no body. Applying the same report twice leaves the same result. Each line must name the affiliation that the system's own order line bills, so that a report cannot activate an affiliation its order does not pay for. Paid makes each affiliation awaiting payment active; cancelled returns one awaiting payment to draft; a refund changes no affiliation. Serves UC-004-AC1 to UC-004-AC13.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: apiKey
$config = Idealogic\RegistrationAPI\Configuration::getDefaultConfiguration()->setApiKey('X-API-KEY', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = Idealogic\RegistrationAPI\Configuration::getDefaultConfiguration()->setApiKeyPrefix('X-API-KEY', 'Bearer');

// Configure Bearer (JWT) authorization: jwt
$config = Idealogic\RegistrationAPI\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Idealogic\RegistrationAPI\Api\AffiliationOrderResourceApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$affiliation_order_report_dto = new \Idealogic\RegistrationAPI\Model\AffiliationOrderReportDTO(); // \Idealogic\RegistrationAPI\Model\AffiliationOrderReportDTO

try {
    $result = $apiInstance->reportAffiliationOrder($affiliation_order_report_dto);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AffiliationOrderResourceApi->reportAffiliationOrder: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **affiliation_order_report_dto** | [**\Idealogic\RegistrationAPI\Model\AffiliationOrderReportDTO**](../Model/AffiliationOrderReportDTO.md)|  | |

### Return type

[**\Idealogic\RegistrationAPI\Model\AffiliationStandingDTO[]**](../Model/AffiliationStandingDTO.md)

### Authorization

[apiKey](../../README.md#apiKey), [jwt](../../README.md#jwt)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `*/*`, `application/problem+json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
