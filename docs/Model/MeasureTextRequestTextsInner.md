# # MeasureTextRequestTextsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**text** | **string** | The text, as it will be printed. |
**width** | **float** | The width of the text box, without padding or border, in &#x60;unit&#x60;. |
**font_size** | **int** | The font size in pixels, as a text component&#39;s &#x60;fontSize&#x60;. |
**font_family** | **string** | A font &#x60;id&#x60; from &#x60;GET /fonts&#x60;. | [optional] [default to 'opensans']
**font_type** | **string[]** | The font styles that change the text&#39;s width. | [optional]
**line_height** | **float** | The line height relative to the font size, as a text component&#39;s &#x60;lineHeight&#x60;. | [optional] [default to 1.15]
**letter_spacing** | **float** | The space added between characters, in pixels, as a text component&#39;s &#x60;letterSpacing&#x60;; a negative value tightens them. The width, lines and height include it. | [optional] [default to 0]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
