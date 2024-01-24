<a name="module_BaseProvider"></a>

## BaseProvider
BaseProvider module

**Author**: William Leemans  
**Copyright**: William Leemans 2024  

* [BaseProvider](#module_BaseProvider)
    * [.baseProvider](#module_BaseProvider.baseProvider)
        * [new exports.baseProvider(actor)](#new_module_BaseProvider.baseProvider_new)
        * [.download(sourceFileURI, destinationFileName, execPost)](#module_BaseProvider.baseProvider+download)
        * [.loadImage(src)](#module_BaseProvider.baseProvider+loadImage) ⇒ <code>Promise</code>
        * [.notify(severity, message, options)](#module_BaseProvider.baseProvider+notify)

<a name="module_BaseProvider.baseProvider"></a>

### BaseProvider.baseProvider
The base Provider class with required basic functionality for all providers

**Kind**: static class of [<code>BaseProvider</code>](#module_BaseProvider)  

* [.baseProvider](#module_BaseProvider.baseProvider)
    * [new exports.baseProvider(actor)](#new_module_BaseProvider.baseProvider_new)
    * [.download(sourceFileURI, destinationFileName, execPost)](#module_BaseProvider.baseProvider+download)
    * [.loadImage(src)](#module_BaseProvider.baseProvider+loadImage) ⇒ <code>Promise</code>
    * [.notify(severity, message, options)](#module_BaseProvider.baseProvider+notify)

<a name="new_module_BaseProvider.baseProvider_new"></a>

#### new exports.baseProvider(actor)

| Param | Type | Description |
| --- | --- | --- |
| actor | <code>Object</code> | The Foundry VTT actor object. |

<a name="module_BaseProvider.baseProvider+download"></a>

#### baseProvider.download(sourceFileURI, destinationFileName, execPost)
The default function to download whatever provider is used
This is here to not fail when the provider definition doesn't have it.

**Kind**: instance method of [<code>baseProvider</code>](#module_BaseProvider.baseProvider)  

| Param | Description |
| --- | --- |
| sourceFileURI | the URI of the file to use |
| destinationFileName | the name of the file to be saved |
| execPost | the function to be executed after execution |

<a name="module_BaseProvider.baseProvider+loadImage"></a>

#### baseProvider.loadImage(src) ⇒ <code>Promise</code>
A function to fetch an image and return an image object promise

**Kind**: instance method of [<code>baseProvider</code>](#module_BaseProvider.baseProvider)  
**Returns**: <code>Promise</code> - the image promise  

| Param | Type | Description |
| --- | --- | --- |
| src | <code>string</code> | The URL to the image to be used |

<a name="module_BaseProvider.baseProvider+notify"></a>

#### baseProvider.notify(severity, message, options)
Notifier to display messages while parsing data. Will use the Foundry VTT notifier by default
But falls back on `console` if ui.notifications is not (yet) available

**Kind**: instance method of [<code>baseProvider</code>](#module_BaseProvider.baseProvider)  

| Param | Type | Description |
| --- | --- | --- |
| severity | <code>string</code> | the severity of the message debug, error, warning or info |
| message | <code>string</code> | what to show |
| options | <code>Object</code> | additional options for ui.notifications. |

