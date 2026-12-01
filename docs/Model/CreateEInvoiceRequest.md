# # CreateEInvoiceRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | **object** | JSON payload that represents the Peppol BIS Billing 3.0 UBL Invoice (https://docs.peppol.eu/poacc/billing/3.0/) Use the Get schema endpoint to see the detailed payload structure. The object has a single key, &#x60;ubl:Invoice&#x60;; any other key is rejected with 422. |
**type** | [**\PDFGeneratorAPI\Model\EInvoiceType**](EInvoiceType.md) |  | [optional]
**output** | **string** | Response format. When the \&quot;file\&quot; option is used the API returns the file inline. | [optional] [default to 'base64']

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
