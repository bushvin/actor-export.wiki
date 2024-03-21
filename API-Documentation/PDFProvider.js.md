<a name="module_PDFProvider"></a>

## PDFProvider
PDFProvider module

**Author**: William Leemans  
**Copyright**: William Leemans 2024  

* [PDFProvider](#module_PDFProvider)
    * [.pdfProvider](#module_PDFProvider.pdfProvider) ⇐ <code>baseProvider</code>
        * [new exports.pdfProvider(actor)](#new_module_PDFProvider.pdfProvider_new)
        * [.convertHexColorToRgb(hex)](#module_PDFProvider.pdfProvider+convertHexColorToRgb) ⇒ <code>array</code>
        * [.defaultFont(font, size, lineHeight)](#module_PDFProvider.pdfProvider+defaultFont)
        * [.defaultFontColor(color)](#module_PDFProvider.pdfProvider+defaultFontColor)
        * [.download(providerPath, sourceFileURI, destinationFileName, execPost)](#module_PDFProvider.pdfProvider+download)
        * [.embedImage(pdf, imageData)](#module_PDFProvider.pdfProvider+embedImage)
        * [.embedFont(pdf, fileName)](#module_PDFProvider.pdfProvider+embedFont) ⇒ <code>CustomFontEmbedder</code>
        * [.embedTextBox(pdf, textBoxData)](#module_PDFProvider.pdfProvider+embedTextBox)
        * [.field(file, name, value, options)](#module_PDFProvider.pdfProvider+field)
        * [.fieldExists(file, name)](#module_PDFProvider.pdfProvider+fieldExists) ⇒ <code>boolean</code>
        * [.getField(file, name)](#module_PDFProvider.pdfProvider+getField) ⇒ <code>string</code> \| <code>boolean</code> \| <code>undefined</code>
        * [.getFieldValue(file, name, defaultValue)](#module_PDFProvider.pdfProvider+getFieldValue) ⇒ <code>string</code> \| <code>boolean</code>
        * [.getFieldOptions(file, name, optionName)](#module_PDFProvider.pdfProvider+getFieldOptions) ⇒ <code>Object</code> \| <code>string</code> \| <code>boolean</code> \| <code>number</code>
        * [.image(file, page, x, y, path, maxWidth, maxHeight, options)](#module_PDFProvider.pdfProvider+image)
        * [.parseFile(data, sourceFileURI, destinationFileName)](#module_PDFProvider.pdfProvider+parseFile)
        * [.parseValue(value, parser)](#module_PDFProvider.pdfProvider+parseValue) ⇒
        * [.textBox(file, page, x, y, width, height, text, options)](#module_PDFProvider.pdfProvider+textBox)

<a name="module_PDFProvider.pdfProvider"></a>

### PDFProvider.pdfProvider ⇐ <code>baseProvider</code>
A class to manipulate PDF files. Fills out forms and adds images.

**Kind**: static class of [<code>PDFProvider</code>](#module_PDFProvider)  
**Extends**: <code>baseProvider</code>  
**Requires**: <code>module:pdf-lib</code>  

* [.pdfProvider](#module_PDFProvider.pdfProvider) ⇐ <code>baseProvider</code>
    * [new exports.pdfProvider(actor)](#new_module_PDFProvider.pdfProvider_new)
    * [.convertHexColorToRgb(hex)](#module_PDFProvider.pdfProvider+convertHexColorToRgb) ⇒ <code>array</code>
    * [.defaultFont(font, size, lineHeight)](#module_PDFProvider.pdfProvider+defaultFont)
    * [.defaultFontColor(color)](#module_PDFProvider.pdfProvider+defaultFontColor)
    * [.download(providerPath, sourceFileURI, destinationFileName, execPost)](#module_PDFProvider.pdfProvider+download)
    * [.embedImage(pdf, imageData)](#module_PDFProvider.pdfProvider+embedImage)
    * [.embedFont(pdf, fileName)](#module_PDFProvider.pdfProvider+embedFont) ⇒ <code>CustomFontEmbedder</code>
    * [.embedTextBox(pdf, textBoxData)](#module_PDFProvider.pdfProvider+embedTextBox)
    * [.field(file, name, value, options)](#module_PDFProvider.pdfProvider+field)
    * [.fieldExists(file, name)](#module_PDFProvider.pdfProvider+fieldExists) ⇒ <code>boolean</code>
    * [.getField(file, name)](#module_PDFProvider.pdfProvider+getField) ⇒ <code>string</code> \| <code>boolean</code> \| <code>undefined</code>
    * [.getFieldValue(file, name, defaultValue)](#module_PDFProvider.pdfProvider+getFieldValue) ⇒ <code>string</code> \| <code>boolean</code>
    * [.getFieldOptions(file, name, optionName)](#module_PDFProvider.pdfProvider+getFieldOptions) ⇒ <code>Object</code> \| <code>string</code> \| <code>boolean</code> \| <code>number</code>
    * [.image(file, page, x, y, path, maxWidth, maxHeight, options)](#module_PDFProvider.pdfProvider+image)
    * [.parseFile(data, sourceFileURI, destinationFileName)](#module_PDFProvider.pdfProvider+parseFile)
    * [.parseValue(value, parser)](#module_PDFProvider.pdfProvider+parseValue) ⇒
    * [.textBox(file, page, x, y, width, height, text, options)](#module_PDFProvider.pdfProvider+textBox)

<a name="new_module_PDFProvider.pdfProvider_new"></a>

#### new exports.pdfProvider(actor)

| Param | Type | Description |
| --- | --- | --- |
| actor | <code>Object</code> | The Foundry VTT actor object. |

<a name="module_PDFProvider.pdfProvider+convertHexColorToRgb"></a>

#### pdfProvider.convertHexColorToRgb(hex) ⇒ <code>array</code>
Convert Hexadecimal color (HTML) to RGB

**Kind**: instance method of [<code>pdfProvider</code>](#module_PDFProvider.pdfProvider)  
**Returns**: <code>array</code> - the RGB color code in % for each of the main colors, or the color code for black  

| Param | Type | Description |
| --- | --- | --- |
| hex | <code>string</code> | The hexadecimal value (html color) representing a color |

<a name="module_PDFProvider.pdfProvider+defaultFont"></a>

#### pdfProvider.defaultFont(font, size, lineHeight)
Set the default font, size and lineheight for text boxes

**Kind**: instance method of [<code>pdfProvider</code>](#module_PDFProvider.pdfProvider)  

| Param | Type | Description |
| --- | --- | --- |
| font | <code>string</code> | The name of the font file |
| size | <code>number</code> | The size of the font, expressed in % of the page height. |
| lineHeight | <code>number</code> | The lineheight of the font, expressed in % of the page height. |

<a name="module_PDFProvider.pdfProvider+defaultFontColor"></a>

#### pdfProvider.defaultFontColor(color)
Set the default font color for text boxes

**Kind**: instance method of [<code>pdfProvider</code>](#module_PDFProvider.pdfProvider)  

| Param | Type | Description |
| --- | --- | --- |
| color | <code>string</code> \| <code>rgb</code> | an HTML or fontkit rgb color. |

<a name="module_PDFProvider.pdfProvider+download"></a>

#### pdfProvider.download(providerPath, sourceFileURI, destinationFileName, execPost)
Generate the PDF and download it

**Kind**: instance method of [<code>pdfProvider</code>](#module_PDFProvider.pdfProvider)  

| Param | Description |
| --- | --- |
| providerPath | the URI of the provider |
| sourceFileURI | the URI of the file to use, relative to the providerPath |
| destinationFileName | the name of the file to be saved |
| execPost | the function to be executed after execution |

<a name="module_PDFProvider.pdfProvider+embedImage"></a>

#### pdfProvider.embedImage(pdf, imageData)
Embed an image to the given PDF Object

**Kind**: instance method of [<code>pdfProvider</code>](#module_PDFProvider.pdfProvider)  

| Param | Type | Description |
| --- | --- | --- |
| pdf | <code>PDFDocument</code> | The PDFDocument to add the image to |
| imageData | <code>Object</code> | an Object containing path, (x,y) coordinates, scaling information, etc... |

<a name="module_PDFProvider.pdfProvider+embedFont"></a>

#### pdfProvider.embedFont(pdf, fileName) ⇒ <code>CustomFontEmbedder</code>
Embed a fontfile into the given PDF

**Kind**: instance method of [<code>pdfProvider</code>](#module_PDFProvider.pdfProvider)  
**Returns**: <code>CustomFontEmbedder</code> - The resulted embedded font  

| Param | Type | Description |
| --- | --- | --- |
| pdf | <code>PDFDocument</code> | The pdf to embed the font into |
| fileName | <code>string</code> | the name of the file |

<a name="module_PDFProvider.pdfProvider+embedTextBox"></a>

#### pdfProvider.embedTextBox(pdf, textBoxData)
Embed a Text Box to the given PDF Object

**Kind**: instance method of [<code>pdfProvider</code>](#module_PDFProvider.pdfProvider)  

| Param | Type | Description |
| --- | --- | --- |
| pdf | <code>PDFDocument</code> | The PDFDocument to add the Text Box to |
| textBoxData | <code>Object</code> | an Object containing path, (x,y) coordinates, scaling information, etc... |

<a name="module_PDFProvider.pdfProvider+field"></a>

#### pdfProvider.field(file, name, value, options)
Store form field information,
text for text fields, booleans for checkboxes

**Kind**: instance method of [<code>pdfProvider</code>](#module_PDFProvider.pdfProvider)  

| Param | Type | Description |
| --- | --- | --- |
| file | <code>string</code> | the pdf filename to apply the image to ('all' means all PDFs) |
| name | <code>string</code> | The name of the field to reference |
| value | <code>string</code> \| <code>boolean</code> \| <code>Promise</code> | The value to be applied to the field |
| options | <code>Object</code> | Optional data, functions for the field |
| options.parseValue | <code>function</code> | function to parse the value after resolving the value Promise |

<a name="module_PDFProvider.pdfProvider+fieldExists"></a>

#### pdfProvider.fieldExists(file, name) ⇒ <code>boolean</code>
Check if a field is defined

**Kind**: instance method of [<code>pdfProvider</code>](#module_PDFProvider.pdfProvider)  
**Returns**: <code>boolean</code> - whether the field is defined  

| Param | Type | Description |
| --- | --- | --- |
| file | <code>string</code> | The name of the PDF file a field belongs to |
| name | <code>string</code> | The name of the field to return the value from |

<a name="module_PDFProvider.pdfProvider+getField"></a>

#### pdfProvider.getField(file, name) ⇒ <code>string</code> \| <code>boolean</code> \| <code>undefined</code>
Return a PDF field object definition

**Kind**: instance method of [<code>pdfProvider</code>](#module_PDFProvider.pdfProvider)  
**Returns**: <code>string</code> \| <code>boolean</code> \| <code>undefined</code> - the requested field data  

| Param | Type | Description |
| --- | --- | --- |
| file | <code>string</code> | The name of the PDF file a field belongs to |
| name | <code>string</code> | The name of the field to return the value from |

<a name="module_PDFProvider.pdfProvider+getFieldValue"></a>

#### pdfProvider.getFieldValue(file, name, defaultValue) ⇒ <code>string</code> \| <code>boolean</code>
Return a PDF field value

**Kind**: instance method of [<code>pdfProvider</code>](#module_PDFProvider.pdfProvider)  
**Returns**: <code>string</code> \| <code>boolean</code> - - the requested field  

| Param | Type | Description |
| --- | --- | --- |
| file | <code>string</code> | The name of the PDF file a field belongs to |
| name | <code>string</code> | The name of the field to return the value from |
| defaultValue | <code>string</code> \| <code>boolean</code> | The value to return if the field cannot be found |

<a name="module_PDFProvider.pdfProvider+getFieldOptions"></a>

#### pdfProvider.getFieldOptions(file, name, optionName) ⇒ <code>Object</code> \| <code>string</code> \| <code>boolean</code> \| <code>number</code>
**Kind**: instance method of [<code>pdfProvider</code>](#module_PDFProvider.pdfProvider)  
**Returns**: <code>Object</code> \| <code>string</code> \| <code>boolean</code> \| <code>number</code> - the requested field option(s)  

| Param | Type | Description |
| --- | --- | --- |
| file | <code>string</code> | The name of the PDF file a field belongs to |
| name | <code>string</code> | The name of the field to return the value from |
| optionName | <code>string</code> | Optional name of a field to return |

<a name="module_PDFProvider.pdfProvider+image"></a>

#### pdfProvider.image(file, page, x, y, path, maxWidth, maxHeight, options)
Store image information

**Kind**: instance method of [<code>pdfProvider</code>](#module_PDFProvider.pdfProvider)  

| Param | Type | Description |
| --- | --- | --- |
| file | <code>string</code> | the pdf filename to apply the image to ('all' means all PDFs) |
| page | <code>number</code> | The page to add the image to |
| x | <code>number</code> | The x coordinate for the image |
| y | <code>number</code> | The y coordinate for the image |
| path | <code>string</code> | The url to the image to add |
| maxWidth | <code>number</code> | The maximum width of the Image |
| maxHeight | <code>number</code> | The maximum height of the Image |
| options | <code>object</code> | Additional options |

<a name="module_PDFProvider.pdfProvider+parseFile"></a>

#### pdfProvider.parseFile(data, sourceFileURI, destinationFileName)
Parses the provided filedata, fills out pdf form fields, adds images and saves the blob

**Kind**: instance method of [<code>pdfProvider</code>](#module_PDFProvider.pdfProvider)  

| Param | Type | Description |
| --- | --- | --- |
| data | <code>fetch</code> | the fetched data |
| sourceFileURI |  | the URI of the file to use |
| destinationFileName |  | the name of the file to be saved |

<a name="module_PDFProvider.pdfProvider+parseValue"></a>

#### pdfProvider.parseValue(value, parser) ⇒
asynchronously parse a value through a function

**Kind**: instance method of [<code>pdfProvider</code>](#module_PDFProvider.pdfProvider)  
**Returns**: the parsed value  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>any</code> \| <code>Promise</code> | the value to be parsed |
| parser | <code>function</code> | the parser function, arguments passed are the (awaited) value and `this` |

<a name="module_PDFProvider.pdfProvider+textBox"></a>

#### pdfProvider.textBox(file, page, x, y, width, height, text, options)
Store pdf text box information

**Kind**: instance method of [<code>pdfProvider</code>](#module_PDFProvider.pdfProvider)  

| Param | Type | Description |
| --- | --- | --- |
| file | <code>string</code> | the pdf filename to apply the text box to ('all' means all PDFs) |
| page | <code>number</code> | The page to add the text box to |
| x | <code>number</code> | The x coordinate for the text box (in % of the page width) |
| y | <code>number</code> | The y coordinate for the text box (in % of the page height) |
| width | <code>number</code> | The width of the text box to add (in % of the page width) |
| height | <code>number</code> | The height of the text box to add (in % of the page height) |
| text | <code>string</code> \| <code>Promise</code> | The text to display in the text box |
| options | <code>object</code> | Additional options |
| options.color | <code>string</code> \| <code>array</code> | either a hexadecimal (html) color, or array of rgb values (in %) |
| options.font | <code>string</code> | The filename of the font used, will be looked for in the provider's font directory or the module's font directory |
| options.halign | <code>string</code> | how to align the text horizontally (left[default], center, right) |
| options.lineHeight | <code>number</code> | The lineheight of the text (in % of the page height) |
| options.multiline | <code>boolean</code> | treat this text as multiline (default: true) |
| options.overflow | <code>boolean</code> | allow the text to overflow the boundaries (default: false) The text will be suffixed with three dots if it is too long |
| options.prefix | <code>string</code> | a text to add at the beginning of @param text |
| options.size | <code>number</code> | The font size |
| options.suffix | <code>string</code> | a text to add at the end of @param text, after any overflow characters. |
| options.valign | <code>string</code> | how to align the text vertically (top, center, bottom[default]) |
| options.valueParser | <code>function</code> | function to parse the value after resolving the value Promise |

