<a name="module_GenericHelper"></a>

## GenericHelper
GenericHelper module

**Author**: William Leemans  
**Copyright**: William Leemans 2024  

* [GenericHelper](#module_GenericHelper)
    * [.genericHelper](#module_GenericHelper.genericHelper)
        * [.capitalize(value)](#module_GenericHelper.genericHelper.capitalize) ⇒ <code>string</code>
        * [.isRequiredArg(argName, functionName)](#module_GenericHelper.genericHelper.isRequiredArg)
        * [.quantifyNumber(value)](#module_GenericHelper.genericHelper.quantifyNumber) ⇒ <code>string</code>
        * [.shortOrdinal(number)](#module_GenericHelper.genericHelper.shortOrdinal) ⇒ <code>string</code>

<a name="module_GenericHelper.genericHelper"></a>

### GenericHelper.genericHelper
This Generic Helper class provides universal static methods

**Kind**: static class of [<code>GenericHelper</code>](#module_GenericHelper)  

* [.genericHelper](#module_GenericHelper.genericHelper)
    * [.capitalize(value)](#module_GenericHelper.genericHelper.capitalize) ⇒ <code>string</code>
    * [.isRequiredArg(argName, functionName)](#module_GenericHelper.genericHelper.isRequiredArg)
    * [.quantifyNumber(value)](#module_GenericHelper.genericHelper.quantifyNumber) ⇒ <code>string</code>
    * [.shortOrdinal(number)](#module_GenericHelper.genericHelper.shortOrdinal) ⇒ <code>string</code>

<a name="module_GenericHelper.genericHelper.capitalize"></a>

#### genericHelper.capitalize(value) ⇒ <code>string</code>
a helper function to capitalize a given string

**Kind**: static method of [<code>genericHelper</code>](#module_GenericHelper.genericHelper)  
**Returns**: <code>string</code> - Returns a capitalized string.  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>string</code> | String to capitalize |

<a name="module_GenericHelper.genericHelper.isRequiredArg"></a>

#### genericHelper.isRequiredArg(argName, functionName)
a fallback method for missing method arguments

**Kind**: static method of [<code>genericHelper</code>](#module_GenericHelper.genericHelper)  
**Throws**:

- <code>Error</code> 


| Param | Type | Description |
| --- | --- | --- |
| argName | <code>string</code> | the name of the argument |
| functionName | <code>string</code> | the name of the function |

<a name="module_GenericHelper.genericHelper.quantifyNumber"></a>

#### genericHelper.quantifyNumber(value) ⇒ <code>string</code>
convert the given number to a string and add a + sign if it is positive or 0.

**Kind**: static method of [<code>genericHelper</code>](#module_GenericHelper.genericHelper)  
**Returns**: <code>string</code> - Returns a string where the number is correctly prefixed with + or -  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>number</code> | The number to quantify |

<a name="module_GenericHelper.genericHelper.shortOrdinal"></a>

#### genericHelper.shortOrdinal(number) ⇒ <code>string</code>
Return the short ordinal of the provided number

**Kind**: static method of [<code>genericHelper</code>](#module_GenericHelper.genericHelper)  
**Returns**: <code>string</code> - Returns a short ordinal of the given number  

| Param | Type | Description |
| --- | --- | --- |
| number | <code>number</code> | a number |

