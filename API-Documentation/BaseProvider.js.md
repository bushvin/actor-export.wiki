<a name="module_BaseProvider"></a>

## BaseProvider
BaseProvider module
This module should be used as the basis for new providers

**Author**: William Leemans  
**Copyright**: William Leemans 2024  

* [BaseProvider](#module_BaseProvider)
    * [.providerError](#module_BaseProvider.providerError)
        * [new exports.providerError(className, methodName, message, [errorClassName])](#new_module_BaseProvider.providerError_new)
    * [.baseProvider](#module_BaseProvider.baseProvider)
        * [new exports.baseProvider(actor)](#new_module_BaseProvider.baseProvider_new)
        * [.providerFullFilePath](#module_BaseProvider.baseProvider+providerFullFilePath) ⇒ <code>string</code>
        * [.cleanFoundryMarkup(value, helper)](#module_BaseProvider.baseProvider+cleanFoundryMarkup) ⇒ <code>string</code>
        * [.clone()](#module_BaseProvider.baseProvider+clone) ⇒ <code>Object</code>
        * [.createFile()](#module_BaseProvider.baseProvider+createFile) ⇒ <code>Promise</code>
        * [.download(providerRootPath, providerFilePath, providerDestinationFileName, [postDownloadFunction])](#module_BaseProvider.baseProvider+download)
        * [.loadImage(src)](#module_BaseProvider.baseProvider+loadImage) ⇒ <code>Promise.&lt;HTMLImageElement&gt;</code>
        * [.notify(severity, message, [options])](#module_BaseProvider.baseProvider+notify)
        * [.parseValue(value, parser)](#module_BaseProvider.baseProvider+parseValue) ⇒
        * [.saveFile()](#module_BaseProvider.baseProvider+saveFile)
        * [.updateFile()](#module_BaseProvider.baseProvider+updateFile)
        * [.uploadCustomProviderFile()](#module_BaseProvider.baseProvider+uploadCustomProviderFile) ⇒ <code>Promise</code>
        * [.urlExists(url)](#module_BaseProvider.baseProvider+urlExists) ⇒ <code>boolean</code>

<a name="module_BaseProvider.providerError"></a>

### BaseProvider.providerError
An error class to use for raising Provider-related errors

**Kind**: static class of [<code>BaseProvider</code>](#module_BaseProvider)  
<a name="new_module_BaseProvider.providerError_new"></a>

#### new exports.providerError(className, methodName, message, [errorClassName])

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| className | <code>string</code> |  | The name of the class the error is related to |
| methodName | <code>string</code> |  | The name of the method the error is related to |
| message | <code>string</code> |  | An error message |
| [errorClassName] | <code>string</code> | <code>&quot;&#x27;providerError&#x27;&quot;</code> | the name of the error class raising the error |

<a name="module_BaseProvider.baseProvider"></a>

### BaseProvider.baseProvider
The base Provider class with required basic functionality for all providers

**Kind**: static class of [<code>BaseProvider</code>](#module_BaseProvider)  

* [.baseProvider](#module_BaseProvider.baseProvider)
    * [new exports.baseProvider(actor)](#new_module_BaseProvider.baseProvider_new)
    * [.providerFullFilePath](#module_BaseProvider.baseProvider+providerFullFilePath) ⇒ <code>string</code>
    * [.cleanFoundryMarkup(value, helper)](#module_BaseProvider.baseProvider+cleanFoundryMarkup) ⇒ <code>string</code>
    * [.clone()](#module_BaseProvider.baseProvider+clone) ⇒ <code>Object</code>
    * [.createFile()](#module_BaseProvider.baseProvider+createFile) ⇒ <code>Promise</code>
    * [.download(providerRootPath, providerFilePath, providerDestinationFileName, [postDownloadFunction])](#module_BaseProvider.baseProvider+download)
    * [.loadImage(src)](#module_BaseProvider.baseProvider+loadImage) ⇒ <code>Promise.&lt;HTMLImageElement&gt;</code>
    * [.notify(severity, message, [options])](#module_BaseProvider.baseProvider+notify)
    * [.parseValue(value, parser)](#module_BaseProvider.baseProvider+parseValue) ⇒
    * [.saveFile()](#module_BaseProvider.baseProvider+saveFile)
    * [.updateFile()](#module_BaseProvider.baseProvider+updateFile)
    * [.uploadCustomProviderFile()](#module_BaseProvider.baseProvider+uploadCustomProviderFile) ⇒ <code>Promise</code>
    * [.urlExists(url)](#module_BaseProvider.baseProvider+urlExists) ⇒ <code>boolean</code>

<a name="new_module_BaseProvider.baseProvider_new"></a>

#### new exports.baseProvider(actor)

| Param | Type | Description |
| --- | --- | --- |
| actor | <code>Object</code> | The Foundry VTT actor object. |

<a name="module_BaseProvider.baseProvider+providerFullFilePath"></a>

#### baseProvider.providerFullFilePath ⇒ <code>string</code>
Get the full path to the provider being used

**Kind**: instance property of [<code>baseProvider</code>](#module_BaseProvider.baseProvider)  
**Returns**: <code>string</code> - the correct URL to the provider  
<a name="module_BaseProvider.baseProvider+cleanFoundryMarkup"></a>

#### baseProvider.cleanFoundryMarkup(value, helper) ⇒ <code>string</code>
Cleanup Foundry Markup entries

**Kind**: instance method of [<code>baseProvider</code>](#module_BaseProvider.baseProvider)  
**Returns**: <code>string</code> - Returns the cleaned string  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>string</code> | the string to be cleaned |
| helper | <code>object</code> | the helper object to use to clean up the value |

<a name="module_BaseProvider.baseProvider+clone"></a>

#### baseProvider.clone() ⇒ <code>Object</code>
Deep clone the Provider

**Kind**: instance method of [<code>baseProvider</code>](#module_BaseProvider.baseProvider)  
<a name="module_BaseProvider.baseProvider+createFile"></a>

#### baseProvider.createFile() ⇒ <code>Promise</code>
Create a new file

**Kind**: instance method of [<code>baseProvider</code>](#module_BaseProvider.baseProvider)  
**Returns**: <code>Promise</code> - must return a promise with the attribute `ok` set to `true` if it is ok.  
<a name="module_BaseProvider.baseProvider+download"></a>

#### baseProvider.download(providerRootPath, providerFilePath, providerDestinationFileName, [postDownloadFunction])
The default function to download whatever provider is used and save it
This is here to not fail when the provider definition doesn't have it.

**Kind**: instance method of [<code>baseProvider</code>](#module_BaseProvider.baseProvider)  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| providerRootPath | <code>string</code> |  | the URI of the provider |
| providerFilePath | <code>string</code> |  | the URI of the file to use, relative to the providerPath |
| providerDestinationFileName | <code>string</code> |  | the name of the file to be saved |
| [postDownloadFunction] | <code>function</code> | <code>Function</code> | the function to be executed after execution |

<a name="module_BaseProvider.baseProvider+loadImage"></a>

#### baseProvider.loadImage(src) ⇒ <code>Promise.&lt;HTMLImageElement&gt;</code>
A function to fetch an image and return an image object promise

**Kind**: instance method of [<code>baseProvider</code>](#module_BaseProvider.baseProvider)  
**Returns**: <code>Promise.&lt;HTMLImageElement&gt;</code> - - A promise that resolves with the loaded image.  
**Throws**:

- <code>Error</code> - Throws an error if the image fails to load.


| Param | Type | Description |
| --- | --- | --- |
| src | <code>string</code> | The URL to the image to be used. |

<a name="module_BaseProvider.baseProvider+notify"></a>

#### baseProvider.notify(severity, message, [options])
Notifier to display messages while parsing data.
Will use the Foundry VTT notifier by default but falls back on `console` if ui.notifications is not available.

**Kind**: instance method of [<code>baseProvider</code>](#module_BaseProvider.baseProvider)  

| Param | Type | Description |
| --- | --- | --- |
| severity | <code>string</code> | The severity of the message (debug, error, warning, info). |
| message | <code>string</code> | The message to display. |
| [options] | <code>Object</code> | Additional options for ui.notifications. |

<a name="module_BaseProvider.baseProvider+parseValue"></a>

#### baseProvider.parseValue(value, parser) ⇒
asynchronously parse a value through a function

**Kind**: instance method of [<code>baseProvider</code>](#module_BaseProvider.baseProvider)  
**Returns**: the parsed value  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>any</code> \| <code>Promise</code> | the value to be parsed |
| parser | <code>function</code> | the parser function, arguments passed are the (awaited) value and `this` |

<a name="module_BaseProvider.baseProvider+saveFile"></a>

#### baseProvider.saveFile()
Save the file

**Kind**: instance method of [<code>baseProvider</code>](#module_BaseProvider.baseProvider)  
<a name="module_BaseProvider.baseProvider+updateFile"></a>

#### baseProvider.updateFile()
Update the file

**Kind**: instance method of [<code>baseProvider</code>](#module_BaseProvider.baseProvider)  
<a name="module_BaseProvider.baseProvider+uploadCustomProviderFile"></a>

#### baseProvider.uploadCustomProviderFile() ⇒ <code>Promise</code>
Upload the file and return it as an ArrayBuffer

**Kind**: instance method of [<code>baseProvider</code>](#module_BaseProvider.baseProvider)  
<a name="module_BaseProvider.baseProvider+urlExists"></a>

#### baseProvider.urlExists(url) ⇒ <code>boolean</code>
Check if a given URL exists

**Kind**: instance method of [<code>baseProvider</code>](#module_BaseProvider.baseProvider)  
**Returns**: <code>boolean</code> - whether or not the URL exists  

| Param | Type | Description |
| --- | --- | --- |
| url | <code>string</code> | a correct url |

