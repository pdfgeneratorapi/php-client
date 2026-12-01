# # DisplayModeParam

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**zoom** | **string** | Initial zoom. Left out, it is &#x60;fullwidth&#x60;, not the value named &#x60;default&#x60;. * &#x60;fullpage&#x60; - Fits the whole page in the window * &#x60;fullwidth&#x60; - Fits the page width to the window * &#x60;real&#x60; - Actual size (100%) * &#x60;default&#x60; - Leaves the zoom to the viewer: the PDF gets no open action, which some e-invoice validators require. Send it to get that; a Factur-X e-invoice always gets it. | [optional] [default to 'fullwidth']
**layout** | **string** | Page layout * &#x60;SinglePage&#x60; - One page at a time * &#x60;OneColumn&#x60; - Pages in one continuous column * &#x60;TwoColumnLeft&#x60; - Pages in two columns, odd-numbered pages on the left * &#x60;TwoColumnRight&#x60; - Pages in two columns, odd-numbered pages on the right | [optional] [default to 'SinglePage']
**mode** | **string** | Panel shown when the document opens * &#x60;UseNone&#x60; - No panel * &#x60;UseOutlines&#x60; - Document outline (bookmarks) * &#x60;UseThumbs&#x60; - Page thumbnails * &#x60;FullScreen&#x60; - Full-screen mode, without menu bar or window controls | [optional] [default to 'UseNone']

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
