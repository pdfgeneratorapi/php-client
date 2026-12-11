# # SignDocumentRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**file_url** | **string** | Public HTTPS URL to a PDF document, up to 20 MB |
**name** | **string** | Name for the PDF file | [optional]
**output** | **string** | Returned document output format | [optional] [default to 'base64']
**signer** | [**\PDFGeneratorAPI\Model\SignerParam**](SignerParam.md) |  | [optional]
**signature** | [**\PDFGeneratorAPI\Model\SignatureParam**](SignatureParam.md) |  | [optional]
**file_base64** | **string** | PDF document in base64 encoded string format, up to 20 MB |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
