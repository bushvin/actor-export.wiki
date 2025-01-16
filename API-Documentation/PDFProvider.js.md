<a name="module_PDFProvider"></a>

## PDFProvider
PDFProvider module

**Author**: William Leemans  
**Copyright**: William Leemans 2024  

* [PDFProvider](#module_PDFProvider)
    * [.pdfProvider](#module_PDFProvider.pdfProvider) ⇐ <code>baseProvider</code>
        * [new exports.pdfProvider(actor)](#new_module_PDFProvider.pdfProvider_new)
        * [.convertHexColorToRgb(hex, [defaultRGB])](#module_PDFProvider.pdfProvider+convertHexColorToRgb) ⇒ <code>Array.&lt;number&gt;</code>
        * [.createFile()](#module_PDFProvider.pdfProvider+createFile)
        * [.defaultFont(font, size, [lineHeight])](#module_PDFProvider.pdfProvider+defaultFont)
        * [.defaultFontColor(color)](#module_PDFProvider.pdfProvider+defaultFontColor)
        * [.embedImage(imageData)](#module_PDFProvider.pdfProvider+embedImage)
        * [.embedFont(fontName)](#module_PDFProvider.pdfProvider+embedFont) ⇒ <code>CustomFontEmbedder</code>
        * [.embedTextBox(textBoxData)](#module_PDFProvider.pdfProvider+embedTextBox)
        * [.field(file, name, value, options)](#module_PDFProvider.pdfProvider+field)
        * [.fieldExists(file, name)](#module_PDFProvider.pdfProvider+fieldExists) ⇒ <code>boolean</code>
        * [.getField(file, name)](#module_PDFProvider.pdfProvider+getField) ⇒ <code>Object</code> \| <code>undefined</code>
        * [.getFieldValue(file, name, defaultValue)](#module_PDFProvider.pdfProvider+getFieldValue) ⇒ <code>string</code> \| <code>boolean</code>
        * [.getFieldOptions(file, name, optionName)](#module_PDFProvider.pdfProvider+getFieldOptions) ⇒ <code>Object</code> \| <code>string</code> \| <code>boolean</code> \| <code>number</code>
        * [.image(file, page, x, y, path, [maxWidth], [maxHeight], [options])](#module_PDFProvider.pdfProvider+image)
        * [.updateFile()](#module_PDFProvider.pdfProvider+updateFile)
        * [.saveFile()](#module_PDFProvider.pdfProvider+saveFile)
        * [.textBox(reference, file, page, x, y, width, height, text, [options])](#module_PDFProvider.pdfProvider+textBox)

<a name="module_PDFProvider.pdfProvider"></a>

### PDFProvider.pdfProvider ⇐ <code>baseProvider</code>
A class to manipulate PDF files.

You should use:
  - pdfProvider.field to add form field text
  - pdfProvider.image to add images
  - pdfProvider.textBox to add text boxes

**Kind**: static class of [<code>PDFProvider</code>](#module_PDFProvider)  
**Extends**: <code>baseProvider</code>  
**Requires**: <code>module:pdf-lib</code>, <code>module:fontkit</code>, <code>module:pako</code>  

* [.pdfProvider](#module_PDFProvider.pdfProvider) ⇐ <code>baseProvider</code>
    * [new exports.pdfProvider(actor)](#new_module_PDFProvider.pdfProvider_new)
    * [.convertHexColorToRgb(hex, [defaultRGB])](#module_PDFProvider.pdfProvider+convertHexColorToRgb) ⇒ <code>Array.&lt;number&gt;</code>
    * [.createFile()](#module_PDFProvider.pdfProvider+createFile)
    * [.defaultFont(font, size, [lineHeight])](#module_PDFProvider.pdfProvider+defaultFont)
    * [.defaultFontColor(color)](#module_PDFProvider.pdfProvider+defaultFontColor)
    * [.embedImage(imageData)](#module_PDFProvider.pdfProvider+embedImage)
    * [.embedFont(fontName)](#module_PDFProvider.pdfProvider+embedFont) ⇒ <code>CustomFontEmbedder</code>
    * [.embedTextBox(textBoxData)](#module_PDFProvider.pdfProvider+embedTextBox)
    * [.field(file, name, value, options)](#module_PDFProvider.pdfProvider+field)
    * [.fieldExists(file, name)](#module_PDFProvider.pdfProvider+fieldExists) ⇒ <code>boolean</code>
    * [.getField(file, name)](#module_PDFProvider.pdfProvider+getField) ⇒ <code>Object</code> \| <code>undefined</code>
    * [.getFieldValue(file, name, defaultValue)](#module_PDFProvider.pdfProvider+getFieldValue) ⇒ <code>string</code> \| <code>boolean</code>
    * [.getFieldOptions(file, name, optionName)](#module_PDFProvider.pdfProvider+getFieldOptions) ⇒ <code>Object</code> \| <code>string</code> \| <code>boolean</code> \| <code>number</code>
    * [.image(file, page, x, y, path, [maxWidth], [maxHeight], [options])](#module_PDFProvider.pdfProvider+image)
    * [.updateFile()](#module_PDFProvider.pdfProvider+updateFile)
    * [.saveFile()](#module_PDFProvider.pdfProvider+saveFile)
    * [.textBox(reference, file, page, x, y, width, height, text, [options])](#module_PDFProvider.pdfProvider+textBox)

<a name="new_module_PDFProvider.pdfProvider_new"></a>

#### new exports.pdfProvider(actor)

| Param | Type | Description |
| --- | --- | --- |
| actor | <code>Object</code> | The Foundry VTT actor object. |

<a name="module_PDFProvider.pdfProvider+convertHexColorToRgb"></a>

#### pdfProvider.convertHexColorToRgb(hex, [defaultRGB]) ⇒ <code>Array.&lt;number&gt;</code>
Convert Hexadecimal color (HTML) to RGB

**Kind**: instance method of [<code>pdfProvider</code>](#module_PDFProvider.pdfProvider)  
**Returns**: <code>Array.&lt;number&gt;</code> - the RGB color code in % for each of the main colors, or the color code for black  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| hex | <code>string</code> |  | The hexadecimal value (html color) representing a color |
| [defaultRGB] | <code>Array.&lt;number&gt;</code> | <code>[0, 0, 0]</code> | The default color to return if @param hex is invalid |

<a name="module_PDFProvider.pdfProvider+createFile"></a>

#### pdfProvider.createFile()
Create a file when no file is associated with the provider sheet

**Kind**: instance method of [<code>pdfProvider</code>](#module_PDFProvider.pdfProvider)  
<a name="module_PDFProvider.pdfProvider+defaultFont"></a>

#### pdfProvider.defaultFont(font, size, [lineHeight])
Set the default font, size and lineheight for text boxes

**Kind**: instance method of [<code>pdfProvider</code>](#module_PDFProvider.pdfProvider)  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| font | <code>string</code> |  | The name of the font file |
| size | <code>number</code> |  | The size of the font |
| [lineHeight] | <code>number</code> | <code>size</code> | The lineheight of the font |

<a name="module_PDFProvider.pdfProvider+defaultFontColor"></a>

#### pdfProvider.defaultFontColor(color)
Set the default font color for text boxes

**Kind**: instance method of [<code>pdfProvider</code>](#module_PDFProvider.pdfProvider)  

| Param | Type | Description |
| --- | --- | --- |
| color | <code>string</code> \| <code>rgb</code> | an HTML or fontkit rgb color.<br /> `import rgb from './pdf-lib.esm.js'; const black = rgb(0,0,0);` |

<a name="module_PDFProvider.pdfProvider+embedImage"></a>

#### pdfProvider.embedImage(imageData)
Embed an image to the given PDF Object

**Kind**: instance method of [<code>pdfProvider</code>](#module_PDFProvider.pdfProvider)  

| Param | Type | Description |
| --- | --- | --- |
| imageData | <code>Object</code> | an Object containing path, (x,y) coordinates, scaling information, etc... |
| imageData.page | <code>number</code> | the page to embed the image in. Pages start at 0 |
| imageData.x | <code>number</code> | the x coordinate to embed the image at |
| imageData.y | <code>number</code> | the y coordinate to embed the image at |
| imageData.path | <code>string</code> | the url to the image to embed |
| imageData.maxWidth | <code>number</code> | the maximum width of the image |
| imageData.maxHeight | <code>number</code> | the maximum height of the image |

<a name="module_PDFProvider.pdfProvider+embedFont"></a>

#### pdfProvider.embedFont(fontName) ⇒ <code>CustomFontEmbedder</code>
Embed a font into the given PDF

**Kind**: instance method of [<code>pdfProvider</code>](#module_PDFProvider.pdfProvider)  
**Returns**: <code>CustomFontEmbedder</code> - The resulted embedded font  

| Param | Type | Description |
| --- | --- | --- |
| fontName | <code>string</code> | the case insensitive name of the standard font (pdf-lib.StandardFonts) or font filename. Current StandardFonts are: Courier, CourierBold, CourierOblique, CourierBoldOblique, Helvetica, HelveticaBold, HelveticaOblique, HelveticaBoldOblique, TimesRoman, TimesRomanBold, TimesRomanItalic, TimesRomanBoldItalic, Symbol, ZapfDingbats |

<a name="module_PDFProvider.pdfProvider+embedTextBox"></a>

#### pdfProvider.embedTextBox(textBoxData)
Embed a Text Box to the given PDF Object

**Kind**: instance method of [<code>pdfProvider</code>](#module_PDFProvider.pdfProvider)  

| Param | Type | Description |
| --- | --- | --- |
| textBoxData | <code>Object</code> | an Object containing path, (x,y) coordinates, scaling information, etc... |
| textBoxData.reference | <code>string</code> | a reference to the field (for debugging purposes) |
| textBoxData.file | <code>string</code> | the name pf the pdf file to embed the text in to |
| textBoxData.page | <code>number</code> | the page to embed the text on. Pages start at 0 |
| textBoxData.x | <code>number</code> | the x coordinate to start the textbox at. |
| textBoxData.y | <code>number</code> | the y coordinate to start the textbox at. |
| textBoxData.width | <code>number</code> | the width of the textbox |
| textBoxData.height | <code>number</code> | the height of the textbox |
| textBoxData.text | <code>string</code> | the text to be printer |
| textBoxData.options | <code>Object</code> | the options for the text to be printed |
| textBoxData.options.lineHeight | <code>Number</code> | textbox line height |
| textBoxData.options.overflow | <code>Boolean</code> | allow textbox to overflow the boundaries |
| textBoxData.options.overrideFont | <code>Boolean</code> | allow the font to be overridden by the override font |
| textBoxData.options.prefix | <code>String</code> | A prefix to be added before the text |
| textBoxData.options.size | <code>Number</code> | size of the font |
| textBoxData.options.sizeParser | <code>function</code> | provide a function to calculate fontsize based on the result of the Promised text value |
| textBoxData.options.suffix | <code>function</code> | A suffix to be added to the text |
| textBoxData.options.color | <code>function</code> | hexadecimal color for the text |
| textBoxData.options.width | <code>function</code> | maximum width of the textbox |
| textBoxData.options.height | <code>function</code> | maximum height of the textbox |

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
Check if a value for a form field is defined

**Kind**: instance method of [<code>pdfProvider</code>](#module_PDFProvider.pdfProvider)  
**Returns**: <code>boolean</code> - whether the field is defined  

| Param | Type | Description |
| --- | --- | --- |
| file | <code>string</code> | The name of the PDF file a field belongs to |
| name | <code>string</code> | The name of the field to return the value from |

<a name="module_PDFProvider.pdfProvider+getField"></a>

#### pdfProvider.getField(file, name) ⇒ <code>Object</code> \| <code>undefined</code>
Return a PDF field object definition

**Kind**: instance method of [<code>pdfProvider</code>](#module_PDFProvider.pdfProvider)  
**Returns**: <code>Object</code> \| <code>undefined</code> - the requested field data  

| Param | Type | Description |
| --- | --- | --- |
| file | <code>string</code> | The name of the PDF file a field belongs to |
| name | <code>string</code> | The name of the field to return the value from |

<a name="module_PDFProvider.pdfProvider+getFieldValue"></a>

#### pdfProvider.getFieldValue(file, name, defaultValue) ⇒ <code>string</code> \| <code>boolean</code>
Return a PDF form field value

**Kind**: instance method of [<code>pdfProvider</code>](#module_PDFProvider.pdfProvider)  
**Returns**: <code>string</code> \| <code>boolean</code> - - the requested field  

| Param | Type | Description |
| --- | --- | --- |
| file | <code>string</code> | The name of the PDF file a field belongs to |
| name | <code>string</code> | The name of the field to return the value from |
| defaultValue | <code>string</code> \| <code>boolean</code> | The value to return if the field cannot be found |

<a name="module_PDFProvider.pdfProvider+getFieldOptions"></a>

#### pdfProvider.getFieldOptions(file, name, optionName) ⇒ <code>Object</code> \| <code>string</code> \| <code>boolean</code> \| <code>number</code>
Get the options associated to a form field

**Kind**: instance method of [<code>pdfProvider</code>](#module_PDFProvider.pdfProvider)  
**Returns**: <code>Object</code> \| <code>string</code> \| <code>boolean</code> \| <code>number</code> - the requested field option(s)  

| Param | Type | Description |
| --- | --- | --- |
| file | <code>string</code> | The name of the PDF file a field belongs to |
| name | <code>string</code> | The name of the field to return the value from |
| optionName | <code>string</code> | Optional name of a field to return |

<a name="module_PDFProvider.pdfProvider+image"></a>

#### pdfProvider.image(file, page, x, y, path, [maxWidth], [maxHeight], [options])
Store image information

**Kind**: instance method of [<code>pdfProvider</code>](#module_PDFProvider.pdfProvider)  

| Param | Type | Description |
| --- | --- | --- |
| file | <code>string</code> \| <code>Array.&lt;string&gt;</code> | the pdf filename(s) to apply the image to ('all' means all PDFs) |
| page | <code>number</code> \| <code>Array.&lt;number&gt;</code> | The page(s) to add the image to |
| x | <code>number</code> | The x coordinate for the image |
| y | <code>number</code> | The y coordinate for the image |
| path | <code>string</code> | The url to the image to add |
| [maxWidth] | <code>number</code> | The maximum width of the Image |
| [maxHeight] | <code>number</code> | The maximum height of the Image |
| [options] | <code>object</code> | Additional options |

<a name="module_PDFProvider.pdfProvider+updateFile"></a>

#### pdfProvider.updateFile()
Parses the provided filedata, fills out pdf form fields, adds images and saves the blob

**Kind**: instance method of [<code>pdfProvider</code>](#module_PDFProvider.pdfProvider)  
<a name="module_PDFProvider.pdfProvider+saveFile"></a>

#### pdfProvider.saveFile()
Save the generated PDF to disk

**Kind**: instance method of [<code>pdfProvider</code>](#module_PDFProvider.pdfProvider)  
<a name="module_PDFProvider.pdfProvider+textBox"></a>

#### pdfProvider.textBox(reference, file, page, x, y, width, height, text, [options])
Store pdf text box information

**Kind**: instance method of [<code>pdfProvider</code>](#module_PDFProvider.pdfProvider)  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| reference | <code>string</code> |  | a reference for the textBox added (for debugging purposes) |
| file | <code>string</code> \| <code>Array.&lt;string&gt;</code> |  | the pdf filename(s) to apply the text box to ('all' means all PDFs) |
| page | <code>number</code> \| <code>Array.&lt;number&gt;</code> |  | The page(s) to add the text box to |
| x | <code>number</code> |  | The x coordinate for the text box |
| y | <code>number</code> |  | The y coordinate for the text box |
| width | <code>number</code> |  | The width of the text box to add |
| height | <code>number</code> |  | The height of the text box to add |
| text | <code>string</code> \| <code>Promise</code> |  | The text to display in the text box |
| [options] | <code>object</code> | <code>{}</code> | Additional options |
| [options.color] | <code>string</code> \| <code>Array.&lt;number&gt;</code> |  | either a hexadecimal (html) color, or array of rgb values (in %) |
| [options.font] | <code>string</code> |  | The name or filename of the font to be used |
| [options.halign] | <code>&#x27;left&#x27;</code> \| <code>&#x27;center&#x27;</code> \| <code>&#x27;right&#x27;</code> | <code>&#x27;left&#x27;</code> | how to align the text horizontally |
| [options.lineHeight] | <code>number</code> |  | The lineheight of the text |
| [options.multiline] | <code>boolean</code> | <code>true</code> | treat this text as multiline |
| [options.overflow] | <code>boolean</code> | <code>false</code> | allow the text to overflow the boundaries. The text will be suffixed with three dots if it is too long |
| [options.prefix] | <code>string</code> |  | a text to add at the beginning of @param text |
| [options.size] | <code>number</code> |  | The font size |
| [options.suffix] | <code>string</code> |  | a text to add at the end of @param text, after any overflow characters. |
| [options.valign] | <code>&#x27;top&#x27;</code> \| <code>&#x27;center&#x27;</code> \| <code>&#x27;bottom&#x27;</code> | <code>&#x27;bottom&#x27;</code> | how to align the text vertically |
| [options.valueParser] | <code>function</code> |  | function to parse the value after resolving the value Promise |

