<a name="module_SemVer"></a>

## SemVer
SemVer module

**Author**: William Leemans  
**Copyright**: William Leemans 2024  

* [SemVer](#module_SemVer)
    * [.semVer](#module_SemVer.semVer)
        * [.parseSemanticVersion(version)](#module_SemVer.semVer.parseSemanticVersion) ⇒ <code>Array</code>
        * [.eq(source, target)](#module_SemVer.semVer.eq) ⇒ <code>boolean</code>
        * [.ne(source, target)](#module_SemVer.semVer.ne) ⇒ <code>boolean</code>
        * [.gt(source, target)](#module_SemVer.semVer.gt) ⇒ <code>boolean</code>
        * [.gte(source, target)](#module_SemVer.semVer.gte) ⇒ <code>boolean</code>
        * [.lt(source, target)](#module_SemVer.semVer.lt) ⇒ <code>boolean</code>
        * [.lte(source, target)](#module_SemVer.semVer.lte) ⇒ <code>boolean</code>

<a name="module_SemVer.semVer"></a>

### SemVer.semVer
A simple class to compare semantic version strings

**Kind**: static class of [<code>SemVer</code>](#module_SemVer)  

* [.semVer](#module_SemVer.semVer)
    * [.parseSemanticVersion(version)](#module_SemVer.semVer.parseSemanticVersion) ⇒ <code>Array</code>
    * [.eq(source, target)](#module_SemVer.semVer.eq) ⇒ <code>boolean</code>
    * [.ne(source, target)](#module_SemVer.semVer.ne) ⇒ <code>boolean</code>
    * [.gt(source, target)](#module_SemVer.semVer.gt) ⇒ <code>boolean</code>
    * [.gte(source, target)](#module_SemVer.semVer.gte) ⇒ <code>boolean</code>
    * [.lt(source, target)](#module_SemVer.semVer.lt) ⇒ <code>boolean</code>
    * [.lte(source, target)](#module_SemVer.semVer.lte) ⇒ <code>boolean</code>

<a name="module_SemVer.semVer.parseSemanticVersion"></a>

#### semVer.parseSemanticVersion(version) ⇒ <code>Array</code>
Parse the given semantic version and return an Array with version information

**Kind**: static method of [<code>semVer</code>](#module_SemVer.semVer)  
**Returns**: <code>Array</code> - [major, minor, bugfix, all other]  

| Param | Type | Description |
| --- | --- | --- |
| version | <code>string</code> | A semantically correct version |

<a name="module_SemVer.semVer.eq"></a>

#### semVer.eq(source, target) ⇒ <code>boolean</code>
Check if both given versions are the same

**Kind**: static method of [<code>semVer</code>](#module_SemVer.semVer)  
**Returns**: <code>boolean</code> - Whether or not the versions are identical  

| Param | Type | Description |
| --- | --- | --- |
| source | <code>string</code> | version to be compared with |
| target | <code>string</code> | version to compare |

<a name="module_SemVer.semVer.ne"></a>

#### semVer.ne(source, target) ⇒ <code>boolean</code>
Check if versions are not equal (different)

**Kind**: static method of [<code>semVer</code>](#module_SemVer.semVer)  
**Returns**: <code>boolean</code> - Whether or not the versions are **NOT** identical  

| Param | Type | Description |
| --- | --- | --- |
| source | <code>string</code> | version to be compared with |
| target | <code>string</code> | version to compare |

<a name="module_SemVer.semVer.gt"></a>

#### semVer.gt(source, target) ⇒ <code>boolean</code>
Check if the target version is greater than the source

**Kind**: static method of [<code>semVer</code>](#module_SemVer.semVer)  
**Returns**: <code>boolean</code> - Whether or not the target version is greater than the source version  

| Param | Type | Description |
| --- | --- | --- |
| source | <code>string</code> | version to be compared with |
| target | <code>string</code> | version to compare |

<a name="module_SemVer.semVer.gte"></a>

#### semVer.gte(source, target) ⇒ <code>boolean</code>
Check if the target version is greater than or equal to the source

**Kind**: static method of [<code>semVer</code>](#module_SemVer.semVer)  
**Returns**: <code>boolean</code> - Whether or not the target version is greater than or equal to the source version  

| Param | Type | Description |
| --- | --- | --- |
| source | <code>string</code> | version to be compared with |
| target | <code>string</code> | version to compare |

<a name="module_SemVer.semVer.lt"></a>

#### semVer.lt(source, target) ⇒ <code>boolean</code>
Check if the target version is less than the source

**Kind**: static method of [<code>semVer</code>](#module_SemVer.semVer)  
**Returns**: <code>boolean</code> - Whether or not the target version is less than the source version  

| Param | Type | Description |
| --- | --- | --- |
| source | <code>string</code> | version to be compared with |
| target | <code>string</code> | version to compare |

<a name="module_SemVer.semVer.lte"></a>

#### semVer.lte(source, target) ⇒ <code>boolean</code>
Check if the target version is less than or equal to the source

**Kind**: static method of [<code>semVer</code>](#module_SemVer.semVer)  
**Returns**: <code>boolean</code> - Whether or not the target version is less than or equal to the source version  

| Param | Type | Description |
| --- | --- | --- |
| source | <code>string</code> | version to be compared with |
| target | <code>string</code> | version to compare |

