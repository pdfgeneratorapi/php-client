# # CreateFacturXEInvoiceRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**template** | [**\PDFGeneratorAPI\Model\CreateFacturXEInvoiceRequestTemplate**](CreateFacturXEInvoiceRequestTemplate.md) |  |
**profile** | **string** | Factur-X conformance level. | [optional] [default to 'basic']
**output** | [**\PDFGeneratorAPI\Model\OutputParam**](OutputParam.md) |  | [optional]
**name** | **string** | Generated document name (optional) | [optional] [default to '']
**metadata** | [**\PDFGeneratorAPI\Model\MetadataParam**](MetadataParam.md) |  | [optional]
**eseal** | **bool** | Seals the generated PDF with a digital signature (PAdES B-T) that carries a trusted RFC 3161 timestamp and your organization&#39;s name, so anyone can verify that the document has not changed since it was generated. The seal is applied last, after Make Accessible. Available for PDF documents only, and skipped in preview mode (&#x60;testing&#x60;). When enabled, a separate Sign document action is executed, which consumes additional credits. Requires the Simple Electronic Signature feature in your pricing plan, turned on in Document settings. | [optional] [default to false]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
