# # GenerateDocumentAsynchronousRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**template** | [**\PDFGeneratorAPI\Model\TemplateParam**](TemplateParam.md) |  | [optional]
**callback** | [**\PDFGeneratorAPI\Model\CallbackParam**](CallbackParam.md) |  |
**format** | [**\PDFGeneratorAPI\Model\FormatParam**](FormatParam.md) |  | [optional]
**output** | [**\PDFGeneratorAPI\Model\AsyncOutputParam**](AsyncOutputParam.md) |  | [optional]
**name** | **string** | Generated document name (optional) | [optional] [default to '']
**testing** | **bool** | When set to true the generation is not counted as merge (monthly usage), but a large PREVIEW stamp is added. | [optional] [default to false]
**make_accessible** | **bool** | Enables semantic document tagging. When enabled, a separate Make Accessible action is executed, which consumes additional credits. PDF output only; not applied when &#x60;testing&#x60; is true. | [optional] [default to false]
**eseal** | **bool** | Seals the generated PDF with a digital signature (PAdES B-T) that carries a trusted RFC 3161 timestamp and your organization&#39;s name, so anyone can verify that the document has not changed since it was generated. The seal is applied last, after Make Accessible. Available for PDF documents only, and skipped in preview mode (&#x60;testing&#x60;). When enabled, a separate Sign document action is executed, which consumes additional credits. Requires the Simple Electronic Signature feature in your pricing plan, turned on in Document settings. | [optional] [default to false]
**print** | **bool** | When set to true, the PDF opens the print dialog when it is opened in a viewer. | [optional] [default to false]
**empty_labels** | **int** | Number of label positions to leave empty at the start of the first sheet. Only applies to label templates. | [optional] [default to 0]
**attachments** | [**\PDFGeneratorAPI\Model\AttachmentsParamInner[]**](AttachmentsParamInner.md) | Files embedded into the generated PDF as attachments. Only PDF and XML files are accepted. | [optional]
**metadata** | [**\PDFGeneratorAPI\Model\MetadataParam**](MetadataParam.md) |  | [optional]
**display_mode** | [**\PDFGeneratorAPI\Model\DisplayModeParam**](DisplayModeParam.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
