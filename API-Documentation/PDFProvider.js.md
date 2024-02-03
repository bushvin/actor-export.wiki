<a name="module_PDFProvider"></a>

## PDFProvider
PDFProvider module

**Author**: William Leemans  
**Copyright**: William Leemans 2024  

* [PDFProvider](#module_PDFProvider)
    * [.pdfProvider](#module_PDFProvider.pdfProvider) ⇐ <code>baseProvider</code>
        * [new exports.pdfProvider(actor)](#new_module_PDFProvider.pdfProvider_new)
        * [.download(sourceFileURI, destinationFileName, execPost)](#module_PDFProvider.pdfProvider+download)
        * [.embedImage(pdf, imageData)](#module_PDFProvider.pdfProvider+embedImage)
        * [.field(file, name, value, options)](#module_PDFProvider.pdfProvider+field)
        * [.fieldExists(file, name)](#module_PDFProvider.pdfProvider+fieldExists) ⇒ <code>boolean</code>
        * [.getField(file, name)](#module_PDFProvider.pdfProvider+getField) ⇒ <code>string</code> \| <code>boolean</code> \| <code>undefined</code>
        * [.getFieldValue(file, name, defaultValue)](#module_PDFProvider.pdfProvider+getFieldValue) ⇒ <code>string</code> \| <code>boolean</code>
        * [.getFieldOptions(file, name, optionName)](#module_PDFProvider.pdfProvider+getFieldOptions) ⇒ <code>Object</code> \| <code>string</code> \| <code>boolean</code> \| <code>number</code>
        * [.image(file, page, x, y, path, scale, options)](#module_PDFProvider.pdfProvider+image)
        * [.parseFile(data, sourceFileURI, destinationFileName)](#module_PDFProvider.pdfProvider+parseFile)

<a name="module_PDFProvider.pdfProvider"></a>

### PDFProvider.pdfProvider ⇐ <code>baseProvider</code>
A class to manipulate PDF files. Fills out forms and adds images.

**Kind**: static class of [<code>PDFProvider</code>](#module_PDFProvider)  
**Extends**: <code>baseProvider</code>  
**Requires**: <code>module:pdf-lib</code>  

* [.pdfProvider](#module_PDFProvider.pdfProvider) ⇐ <code>baseProvider</code>
    * [new exports.pdfProvider(actor)](#new_module_PDFProvider.pdfProvider_new)
    * [.download(sourceFileURI, destinationFileName, execPost)](#module_PDFProvider.pdfProvider+download)
    * [.embedImage(pdf, imageData)](#module_PDFProvider.pdfProvider+embedImage)
    * [.field(file, name, value, options)](#module_PDFProvider.pdfProvider+field)
    * [.fieldExists(file, name)](#module_PDFProvider.pdfProvider+fieldExists) ⇒ <code>boolean</code>
    * [.getField(file, name)](#module_PDFProvider.pdfProvider+getField) ⇒ <code>string</code> \| <code>boolean</code> \| <code>undefined</code>
    * [.getFieldValue(file, name, defaultValue)](#module_PDFProvider.pdfProvider+getFieldValue) ⇒ <code>string</code> \| <code>boolean</code>
    * [.getFieldOptions(file, name, optionName)](#module_PDFProvider.pdfProvider+getFieldOptions) ⇒ <code>Object</code> \| <code>string</code> \| <code>boolean</code> \| <code>number</code>
    * [.image(file, page, x, y, path, scale, options)](#module_PDFProvider.pdfProvider+image)
    * [.parseFile(data, sourceFileURI, destinationFileName)](#module_PDFProvider.pdfProvider+parseFile)

<a name="new_module_PDFProvider.pdfProvider_new"></a>

#### new exports.pdfProvider(actor)

| Param | Type | Description |
| --- | --- | --- |
| actor | <code>Object</code> | The Foundry VTT actor object. |

<a name="module_PDFProvider.pdfProvider+download"></a>

#### pdfProvider.download(sourceFileURI, destinationFileName, execPost)
Generate the PDF and download it

**Kind**: instance method of [<code>pdfProvider</code>](#module_PDFProvider.pdfProvider)  

| Param | Description |
| --- | --- |
| sourceFileURI | the URI of the file to use |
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

<a name="module_PDFProvider.pdfProvider+field"></a>

#### pdfProvider.field(file, name, value, options)
Store form field information,
text for text fields, booleans for checkboxes

**Kind**: instance method of [<code>pdfProvider</code>](#module_PDFProvider.pdfProvider)  

| Param | Type | Description |
| --- | --- | --- |
| file | <code>string</code> | the pdf filename to apply the image to ('all' means all PDFs) |
| name | <code>string</code> | The name of the field to reference |
| value | <code>string</code> \| <code>boolean</code> | The value to be applied to the field (can be a Promise object as well) |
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

#### pdfProvider.image(file, page, x, y, path, scale, options)
Store image information

**Kind**: instance method of [<code>pdfProvider</code>](#module_PDFProvider.pdfProvider)  

| Param | Type | Description |
| --- | --- | --- |
| file | <code>string</code> | the pdf filename to apply the image to ('all' means all PDFs) |
| page | <code>number</code> | The page to add the image to |
| x | <code>number</code> | The x coordinate for the image |
| y | <code>number</code> | The y coordinate for the image |
| path | <code>string</code> | The url to the image to add |
| scale | <code>number</code> | Image scaling. (1 = 100%) |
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

