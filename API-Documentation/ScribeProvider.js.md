<a name="module_ScribeProvider"></a>

## ScribeProvider
ScribeProvider module

**Author**: William Leemans  
**Copyright**: William Leemans 2024  

* [ScribeProvider](#module_ScribeProvider)
    * _static_
        * [.scribeProvider](#module_ScribeProvider.scribeProvider)
            * [new exports.scribeProvider(actor)](#new_module_ScribeProvider.scribeProvider_new)
            * [.class](#module_ScribeProvider.scribeProvider+class)
            * [.download(sourceFileURI, destinationFileName)](#module_ScribeProvider.scribeProvider+download)
            * [.getScribeData(scribeOption)](#module_ScribeProvider.scribeProvider+getScribeData) ⇒ <code>string</code>
            * [.scribe(scribeOption, scribeData)](#module_ScribeProvider.scribeProvider+scribe)
    * _inner_
        * [~scribeBase](#module_ScribeProvider..scribeBase)
            * [new scribeBase(item)](#new_module_ScribeProvider..scribeBase_new)
            * [._cleanup](#module_ScribeProvider..scribeBase+_cleanup) ⇒ <code>string</code>
            * [._parse_description](#module_ScribeProvider..scribeBase+_parse_description) ⇒ <code>string</code>
            * [._strip_html_element](#module_ScribeProvider..scribeBase+_strip_html_element) ⇒ <code>string</code>
            * [._strip_nested_html_element](#module_ScribeProvider..scribeBase+_strip_nested_html_element) ⇒ <code>string</code>
            * [._label(label, level)](#module_ScribeProvider..scribeBase+_label) ⇒ <code>string</code>
        * [~scribeItemEntry](#module_ScribeProvider..scribeItemEntry) ⇐ <code>scribeBase</code>
            * [new scribeItemEntry(item, label_level)](#new_module_ScribeProvider..scribeItemEntry_new)
            * [.scribify()](#module_ScribeProvider..scribeItemEntry+scribify) ⇒ <code>string</code>
        * [~scribeTableEntry](#module_ScribeProvider..scribeTableEntry) ⇐ <code>scribeBase</code>
            * [new scribeTableEntry(name, headerRow, contentRows, footer)](#new_module_ScribeProvider..scribeTableEntry_new)
            * [.addContentRow(row)](#module_ScribeProvider..scribeTableEntry+addContentRow)
            * [.scribify()](#module_ScribeProvider..scribeTableEntry+scribify) ⇒ <code>string</code>
            * [.setHeaderRow(row)](#module_ScribeProvider..scribeTableEntry+setHeaderRow)
        * [~scribeAction](#module_ScribeProvider..scribeAction) ⇐ <code>scribeBase</code>
            * [new scribeAction(action)](#new_module_ScribeProvider..scribeAction_new)
            * [.isAction](#module_ScribeProvider..scribeAction+isAction) ⇒ <code>boolean</code>
            * [.isReaction](#module_ScribeProvider..scribeAction+isReaction) ⇒ <code>boolean</code>
            * [.isFreeAction](#module_ScribeProvider..scribeAction+isFreeAction) ⇒ <code>boolean</code>
            * [.scribify()](#module_ScribeProvider..scribeAction+scribify) ⇒ <code>string</code>
        * [~scribeAncestry](#module_ScribeProvider..scribeAncestry) ⇐ <code>scribeBase</code>
            * [new scribeAncestry(item, label_level)](#new_module_ScribeProvider..scribeAncestry_new)
            * [.heritage](#module_ScribeProvider..scribeAncestry+heritage)
            * [.scribify()](#module_ScribeProvider..scribeAncestry+scribify) ⇒ <code>string</code>
        * [~scribeBackground](#module_ScribeProvider..scribeBackground) ⇐ <code>scribeItemEntry</code>
            * [new scribeBackground(item)](#new_module_ScribeProvider..scribeBackground_new)
        * [~scribeClass](#module_ScribeProvider..scribeClass) ⇐ <code>scribeItemEntry</code>
            * [new scribeClass(item, label_level)](#new_module_ScribeProvider..scribeClass_new)
            * [.scribify()](#module_ScribeProvider..scribeClass+scribify) ⇒ <code>string</code>
        * [~scribeCreature](#module_ScribeProvider..scribeCreature) ⇐ <code>scribeItemEntry</code>
            * [new scribeCreature(item)](#new_module_ScribeProvider..scribeCreature_new)
            * [.pushAbilities(push_to)](#module_ScribeProvider..scribeCreature+pushAbilities)
            * [.pushAcSaves(push_to)](#module_ScribeProvider..scribeCreature+pushAcSaves)
            * [.pushDefensiveAbilities(push_to)](#module_ScribeProvider..scribeCreature+pushDefensiveAbilities)
            * [.pushHpImmunityWeaknessResistance(push_to)](#module_ScribeProvider..scribeCreature+pushHpImmunityWeaknessResistance)
            * [.pushItems(push_to)](#module_ScribeProvider..scribeCreature+pushItems)
            * [.pushLanguages(push_to)](#module_ScribeProvider..scribeCreature+pushLanguages)
            * [.pushMeleeAttacks(push_to)](#module_ScribeProvider..scribeCreature+pushMeleeAttacks)
            * [.pushMovement(push_to)](#module_ScribeProvider..scribeCreature+pushMovement)
            * [.pushOffensiveAbilities(push_to)](#module_ScribeProvider..scribeCreature+pushOffensiveAbilities)
            * [.pushRangedAttacks(push_to)](#module_ScribeProvider..scribeCreature+pushRangedAttacks)
            * [.pushSenses(push_to)](#module_ScribeProvider..scribeCreature+pushSenses)
            * [.pushSkills(push_to)](#module_ScribeProvider..scribeCreature+pushSkills)
            * [.pushSpellcasting(push_to)](#module_ScribeProvider..scribeCreature+pushSpellcasting)
        * [~scribeFeat](#module_ScribeProvider..scribeFeat) ⇐ <code>scribeItemEntry</code>
            * [new scribeFeat(item, label_level)](#new_module_ScribeProvider..scribeFeat_new)
        * [~scribeFeature](#module_ScribeProvider..scribeFeature) ⇐ <code>scribeItemEntry</code>
            * [new scribeFeature(item, label_level)](#new_module_ScribeProvider..scribeFeature_new)
        * [~scribeFormula](#module_ScribeProvider..scribeFormula) ⇐ <code>scribeItemEntry</code>
            * [new scribeFormula(item, label_level)](#new_module_ScribeProvider..scribeFormula_new)
        * [~scribeSpell](#module_ScribeProvider..scribeSpell) ⇐ <code>scribeItemEntry</code>
            * [new scribeSpell(item, label_level)](#new_module_ScribeProvider..scribeSpell_new)
        * [~scribeStrike](#module_ScribeProvider..scribeStrike) ⇐ <code>scribeBase</code>
            * [new scribeStrike(strike)](#new_module_ScribeProvider..scribeStrike_new)
            * [.isMelee](#module_ScribeProvider..scribeStrike+isMelee) ⇒ <code>boolean</code>
            * [.isRanged](#module_ScribeProvider..scribeStrike+isRanged) ⇒ <code>boolean</code>
            * [.scribify()](#module_ScribeProvider..scribeStrike+scribify) ⇒ <code>string</code>

<a name="module_ScribeProvider.scribeProvider"></a>

### ScribeProvider.scribeProvider
A class to generate scribe formatted files.

**Kind**: static class of [<code>ScribeProvider</code>](#module_ScribeProvider)  

* [.scribeProvider](#module_ScribeProvider.scribeProvider)
    * [new exports.scribeProvider(actor)](#new_module_ScribeProvider.scribeProvider_new)
    * [.class](#module_ScribeProvider.scribeProvider+class)
    * [.download(sourceFileURI, destinationFileName)](#module_ScribeProvider.scribeProvider+download)
    * [.getScribeData(scribeOption)](#module_ScribeProvider.scribeProvider+getScribeData) ⇒ <code>string</code>
    * [.scribe(scribeOption, scribeData)](#module_ScribeProvider.scribeProvider+scribe)

<a name="new_module_ScribeProvider.scribeProvider_new"></a>

#### new exports.scribeProvider(actor)

| Param | Type | Description |
| --- | --- | --- |
| actor | <code>Object</code> | The Foundry VTT actor object. |

<a name="module_ScribeProvider.scribeProvider+class"></a>

#### scribeProvider.class
all scribe classes available to use to format resources

**Kind**: instance property of [<code>scribeProvider</code>](#module_ScribeProvider.scribeProvider)  
<a name="module_ScribeProvider.scribeProvider+download"></a>

#### scribeProvider.download(sourceFileURI, destinationFileName)
Download the formatted scribe files

**Kind**: instance method of [<code>scribeProvider</code>](#module_ScribeProvider.scribeProvider)  

| Param | Description |
| --- | --- |
| sourceFileURI | the URI of the file to use |
| destinationFileName | the name of the file to be saved |

<a name="module_ScribeProvider.scribeProvider+getScribeData"></a>

#### scribeProvider.getScribeData(scribeOption) ⇒ <code>string</code>
Get the specified scribe text

**Kind**: instance method of [<code>scribeProvider</code>](#module_ScribeProvider.scribeProvider)  
**Returns**: <code>string</code> - scribe formatted text  

| Param | Type | Description |
| --- | --- | --- |
| scribeOption | <code>string</code> | The scribe option to get the text of |

<a name="module_ScribeProvider.scribeProvider+scribe"></a>

#### scribeProvider.scribe(scribeOption, scribeData)
Store Scribe information as regular text

**Kind**: instance method of [<code>scribeProvider</code>](#module_ScribeProvider.scribeProvider)  

| Param | Type | Description |
| --- | --- | --- |
| scribeOption | <code>string</code> | The option the text is related to |
| scribeData | <code>string</code> | Scribe formatted text |

<a name="module_ScribeProvider..scribeBase"></a>

### ScribeProvider~scribeBase
The base class to format scribe markdown

**Kind**: inner class of [<code>ScribeProvider</code>](#module_ScribeProvider)  

* [~scribeBase](#module_ScribeProvider..scribeBase)
    * [new scribeBase(item)](#new_module_ScribeProvider..scribeBase_new)
    * [._cleanup](#module_ScribeProvider..scribeBase+_cleanup) ⇒ <code>string</code>
    * [._parse_description](#module_ScribeProvider..scribeBase+_parse_description) ⇒ <code>string</code>
    * [._strip_html_element](#module_ScribeProvider..scribeBase+_strip_html_element) ⇒ <code>string</code>
    * [._strip_nested_html_element](#module_ScribeProvider..scribeBase+_strip_nested_html_element) ⇒ <code>string</code>
    * [._label(label, level)](#module_ScribeProvider..scribeBase+_label) ⇒ <code>string</code>

<a name="new_module_ScribeProvider..scribeBase_new"></a>

#### new scribeBase(item)

| Param | Type | Description |
| --- | --- | --- |
| item | <code>Object</code> | the raw resource to be scribed |

<a name="module_ScribeProvider..scribeBase+_cleanup"></a>

#### scribeBase.\_cleanup ⇒ <code>string</code>
Remove empty lines from a given string

**Kind**: instance property of [<code>scribeBase</code>](#module_ScribeProvider..scribeBase)  
**Returns**: <code>string</code> - the cleaned up string  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>string</code> | the string value to clean up |

<a name="module_ScribeProvider..scribeBase+_parse_description"></a>

#### scribeBase.\_parse\_description ⇒ <code>string</code>
Format given text to replace Foundry commands and HTML with markdown counterparts

**Kind**: instance property of [<code>scribeBase</code>](#module_ScribeProvider..scribeBase)  
**Returns**: <code>string</code> - the formatted text  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>string</code> | the text to be parsed |
| buff_heading | <code>number</code> | buff headings with this many |

<a name="module_ScribeProvider..scribeBase+_strip_html_element"></a>

#### scribeBase.\_strip\_html\_element ⇒ <code>string</code>
Strip the given HTML element from a text

**Kind**: instance property of [<code>scribeBase</code>](#module_ScribeProvider..scribeBase)  
**Returns**: <code>string</code> - the parsed string  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>string</code> | The element to replace/remove |
| value | <code>string</code> | The text to be parsed |
| pre_replace | <code>string</code> | what to add before the replaced element |
| post_replace | <code>string</code> | what to add after the replaced element |

<a name="module_ScribeProvider..scribeBase+_strip_nested_html_element"></a>

#### scribeBase.\_strip\_nested\_html\_element ⇒ <code>string</code>
Strip the given HTML element from a parent HTML tag

**Kind**: instance property of [<code>scribeBase</code>](#module_ScribeProvider..scribeBase)  
**Returns**: <code>string</code> - the parsed string  

| Param | Type | Description |
| --- | --- | --- |
| parent | <code>string</code> | The parent element to look for |
| element | <code>string</code> | The element to replace/remove |
| value | <code>string</code> | The text to be parsed |
| pre_replace | <code>string</code> | what to add before the replaced element |
| post_replace | <code>string</code> | what to add after the replaced element |

<a name="module_ScribeProvider..scribeBase+_label"></a>

#### scribeBase.\_label(label, level) ⇒ <code>string</code>
Generate a label/shortcut

**Kind**: instance method of [<code>scribeBase</code>](#module_ScribeProvider..scribeBase)  
**Returns**: <code>string</code> - a label/shortcut  

| Param | Type | Description |
| --- | --- | --- |
| label | <code>string</code> | the name of the label |
| level | <code>number</code> | the level of indentation for the label |

<a name="module_ScribeProvider..scribeItemEntry"></a>

### ScribeProvider~scribeItemEntry ⇐ <code>scribeBase</code>
A class to format the given object as a scribe item

**Kind**: inner class of [<code>ScribeProvider</code>](#module_ScribeProvider)  
**Extends**: <code>scribeBase</code>  

* [~scribeItemEntry](#module_ScribeProvider..scribeItemEntry) ⇐ <code>scribeBase</code>
    * [new scribeItemEntry(item, label_level)](#new_module_ScribeProvider..scribeItemEntry_new)
    * [.scribify()](#module_ScribeProvider..scribeItemEntry+scribify) ⇒ <code>string</code>

<a name="new_module_ScribeProvider..scribeItemEntry_new"></a>

#### new scribeItemEntry(item, label_level)

| Param | Type | Description |
| --- | --- | --- |
| item | <code>Object</code> | the raw resource to be scribed |
| label_level | <code>number</code> | the level of indentation for the label of the item |

<a name="module_ScribeProvider..scribeItemEntry+scribify"></a>

#### scribeItemEntry.scribify() ⇒ <code>string</code>
Generate the scribe markdown for an item entry

**Kind**: instance method of [<code>scribeItemEntry</code>](#module_ScribeProvider..scribeItemEntry)  
**Returns**: <code>string</code> - a formatted scribe item entry  
<a name="module_ScribeProvider..scribeTableEntry"></a>

### ScribeProvider~scribeTableEntry ⇐ <code>scribeBase</code>
A class to generate a scribe formatted table

**Kind**: inner class of [<code>ScribeProvider</code>](#module_ScribeProvider)  
**Extends**: <code>scribeBase</code>  

* [~scribeTableEntry](#module_ScribeProvider..scribeTableEntry) ⇐ <code>scribeBase</code>
    * [new scribeTableEntry(name, headerRow, contentRows, footer)](#new_module_ScribeProvider..scribeTableEntry_new)
    * [.addContentRow(row)](#module_ScribeProvider..scribeTableEntry+addContentRow)
    * [.scribify()](#module_ScribeProvider..scribeTableEntry+scribify) ⇒ <code>string</code>
    * [.setHeaderRow(row)](#module_ScribeProvider..scribeTableEntry+setHeaderRow)

<a name="new_module_ScribeProvider..scribeTableEntry_new"></a>

#### new scribeTableEntry(name, headerRow, contentRows, footer)

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | the name of the table |
| headerRow | <code>array</code> | (optional) an array of strings to be used as the header |
| contentRows | <code>array</code> | (optional) an array of arrays of strings to be used as cell data |
| footer | <code>string</code> | (optional) The footer to add to the table |

<a name="module_ScribeProvider..scribeTableEntry+addContentRow"></a>

#### scribeTableEntry.addContentRow(row)
Add a table row

**Kind**: instance method of [<code>scribeTableEntry</code>](#module_ScribeProvider..scribeTableEntry)  

| Param | Type | Description |
| --- | --- | --- |
| row | <code>array</code> | an array of strings to be used as a row's cell data |

<a name="module_ScribeProvider..scribeTableEntry+scribify"></a>

#### scribeTableEntry.scribify() ⇒ <code>string</code>
Generate the scribe markdown for a table entry

**Kind**: instance method of [<code>scribeTableEntry</code>](#module_ScribeProvider..scribeTableEntry)  
**Returns**: <code>string</code> - a formatted scribe table entry  
<a name="module_ScribeProvider..scribeTableEntry+setHeaderRow"></a>

#### scribeTableEntry.setHeaderRow(row)
Set the header row

**Kind**: instance method of [<code>scribeTableEntry</code>](#module_ScribeProvider..scribeTableEntry)  

| Param | Type | Description |
| --- | --- | --- |
| row | <code>array</code> | an array of strings to be used as the header |

<a name="module_ScribeProvider..scribeAction"></a>

### ScribeProvider~scribeAction ⇐ <code>scribeBase</code>
A class to generate a scribe formatted action

**Kind**: inner class of [<code>ScribeProvider</code>](#module_ScribeProvider)  
**Extends**: <code>scribeBase</code>  

* [~scribeAction](#module_ScribeProvider..scribeAction) ⇐ <code>scribeBase</code>
    * [new scribeAction(action)](#new_module_ScribeProvider..scribeAction_new)
    * [.isAction](#module_ScribeProvider..scribeAction+isAction) ⇒ <code>boolean</code>
    * [.isReaction](#module_ScribeProvider..scribeAction+isReaction) ⇒ <code>boolean</code>
    * [.isFreeAction](#module_ScribeProvider..scribeAction+isFreeAction) ⇒ <code>boolean</code>
    * [.scribify()](#module_ScribeProvider..scribeAction+scribify) ⇒ <code>string</code>

<a name="new_module_ScribeProvider..scribeAction_new"></a>

#### new scribeAction(action)

| Param | Type | Description |
| --- | --- | --- |
| action | <code>Object</code> | the raw resource to be scribed |

<a name="module_ScribeProvider..scribeAction+isAction"></a>

#### scribeAction.isAction ⇒ <code>boolean</code>
is the activity an action?

**Kind**: instance property of [<code>scribeAction</code>](#module_ScribeProvider..scribeAction)  
**Returns**: <code>boolean</code> - whether the activity is an action  
<a name="module_ScribeProvider..scribeAction+isReaction"></a>

#### scribeAction.isReaction ⇒ <code>boolean</code>
is the activity a reaction?

**Kind**: instance property of [<code>scribeAction</code>](#module_ScribeProvider..scribeAction)  
**Returns**: <code>boolean</code> - whether the activity is a reaction  
<a name="module_ScribeProvider..scribeAction+isFreeAction"></a>

#### scribeAction.isFreeAction ⇒ <code>boolean</code>
is the activity a free action?

**Kind**: instance property of [<code>scribeAction</code>](#module_ScribeProvider..scribeAction)  
**Returns**: <code>boolean</code> - whether the activity is a free action  
<a name="module_ScribeProvider..scribeAction+scribify"></a>

#### scribeAction.scribify() ⇒ <code>string</code>
Generate the scribe markdown for a class

**Kind**: instance method of [<code>scribeAction</code>](#module_ScribeProvider..scribeAction)  
**Returns**: <code>string</code> - a formatted scribe class  
<a name="module_ScribeProvider..scribeAncestry"></a>

### ScribeProvider~scribeAncestry ⇐ <code>scribeBase</code>
A class to generate a scribe formatted ancestry

**Kind**: inner class of [<code>ScribeProvider</code>](#module_ScribeProvider)  
**Extends**: <code>scribeBase</code>  

* [~scribeAncestry](#module_ScribeProvider..scribeAncestry) ⇐ <code>scribeBase</code>
    * [new scribeAncestry(item, label_level)](#new_module_ScribeProvider..scribeAncestry_new)
    * [.heritage](#module_ScribeProvider..scribeAncestry+heritage)
    * [.scribify()](#module_ScribeProvider..scribeAncestry+scribify) ⇒ <code>string</code>

<a name="new_module_ScribeProvider..scribeAncestry_new"></a>

#### new scribeAncestry(item, label_level)

| Param | Type | Description |
| --- | --- | --- |
| item | <code>Object</code> | the raw resource to be scribed |
| label_level | <code>number</code> | the level of indentation for the label of the item |

<a name="module_ScribeProvider..scribeAncestry+heritage"></a>

#### scribeAncestry.heritage
Add a heritage object

**Kind**: instance property of [<code>scribeAncestry</code>](#module_ScribeProvider..scribeAncestry)  

| Param | Type | Description |
| --- | --- | --- |
| heritage | <code>Object</code> | the heritage object to be added to the ancestry |

<a name="module_ScribeProvider..scribeAncestry+scribify"></a>

#### scribeAncestry.scribify() ⇒ <code>string</code>
Generate the scribe markdown for an ancestry

**Kind**: instance method of [<code>scribeAncestry</code>](#module_ScribeProvider..scribeAncestry)  
**Returns**: <code>string</code> - a formatted scribe ancestry  
<a name="module_ScribeProvider..scribeBackground"></a>

### ScribeProvider~scribeBackground ⇐ <code>scribeItemEntry</code>
A class to generate a scribe formatted background

**Kind**: inner class of [<code>ScribeProvider</code>](#module_ScribeProvider)  
**Extends**: <code>scribeItemEntry</code>  
<a name="new_module_ScribeProvider..scribeBackground_new"></a>

#### new scribeBackground(item)

| Param | Type | Description |
| --- | --- | --- |
| item | <code>Object</code> | the raw resource to be scribed |

<a name="module_ScribeProvider..scribeClass"></a>

### ScribeProvider~scribeClass ⇐ <code>scribeItemEntry</code>
A class to generate a scribe formatted class

**Kind**: inner class of [<code>ScribeProvider</code>](#module_ScribeProvider)  
**Extends**: <code>scribeItemEntry</code>  

* [~scribeClass](#module_ScribeProvider..scribeClass) ⇐ <code>scribeItemEntry</code>
    * [new scribeClass(item, label_level)](#new_module_ScribeProvider..scribeClass_new)
    * [.scribify()](#module_ScribeProvider..scribeClass+scribify) ⇒ <code>string</code>

<a name="new_module_ScribeProvider..scribeClass_new"></a>

#### new scribeClass(item, label_level)

| Param | Type | Description |
| --- | --- | --- |
| item | <code>Object</code> | the raw resource to be scribed |
| label_level | <code>number</code> | the level of indentation for the label of the item |

<a name="module_ScribeProvider..scribeClass+scribify"></a>

#### scribeClass.scribify() ⇒ <code>string</code>
Generate the scribe markdown for a class

**Kind**: instance method of [<code>scribeClass</code>](#module_ScribeProvider..scribeClass)  
**Returns**: <code>string</code> - a formatted scribe class  
<a name="module_ScribeProvider..scribeCreature"></a>

### ScribeProvider~scribeCreature ⇐ <code>scribeItemEntry</code>
A class to generate a scribe formatted creature

**Kind**: inner class of [<code>ScribeProvider</code>](#module_ScribeProvider)  
**Extends**: <code>scribeItemEntry</code>  

* [~scribeCreature](#module_ScribeProvider..scribeCreature) ⇐ <code>scribeItemEntry</code>
    * [new scribeCreature(item)](#new_module_ScribeProvider..scribeCreature_new)
    * [.pushAbilities(push_to)](#module_ScribeProvider..scribeCreature+pushAbilities)
    * [.pushAcSaves(push_to)](#module_ScribeProvider..scribeCreature+pushAcSaves)
    * [.pushDefensiveAbilities(push_to)](#module_ScribeProvider..scribeCreature+pushDefensiveAbilities)
    * [.pushHpImmunityWeaknessResistance(push_to)](#module_ScribeProvider..scribeCreature+pushHpImmunityWeaknessResistance)
    * [.pushItems(push_to)](#module_ScribeProvider..scribeCreature+pushItems)
    * [.pushLanguages(push_to)](#module_ScribeProvider..scribeCreature+pushLanguages)
    * [.pushMeleeAttacks(push_to)](#module_ScribeProvider..scribeCreature+pushMeleeAttacks)
    * [.pushMovement(push_to)](#module_ScribeProvider..scribeCreature+pushMovement)
    * [.pushOffensiveAbilities(push_to)](#module_ScribeProvider..scribeCreature+pushOffensiveAbilities)
    * [.pushRangedAttacks(push_to)](#module_ScribeProvider..scribeCreature+pushRangedAttacks)
    * [.pushSenses(push_to)](#module_ScribeProvider..scribeCreature+pushSenses)
    * [.pushSkills(push_to)](#module_ScribeProvider..scribeCreature+pushSkills)
    * [.pushSpellcasting(push_to)](#module_ScribeProvider..scribeCreature+pushSpellcasting)

<a name="new_module_ScribeProvider..scribeCreature_new"></a>

#### new scribeCreature(item)

| Param | Type | Description |
| --- | --- | --- |
| item | <code>Object</code> | the raw resource to be scribed |

<a name="module_ScribeProvider..scribeCreature+pushAbilities"></a>

#### scribeCreature.pushAbilities(push_to)
Generate Ability information

**Kind**: instance method of [<code>scribeCreature</code>](#module_ScribeProvider..scribeCreature)  

| Param | Type | Description |
| --- | --- | --- |
| push_to | <code>array</code> | the array to push to |

<a name="module_ScribeProvider..scribeCreature+pushAcSaves"></a>

#### scribeCreature.pushAcSaves(push_to)
Generate AC and Save information

**Kind**: instance method of [<code>scribeCreature</code>](#module_ScribeProvider..scribeCreature)  

| Param | Type | Description |
| --- | --- | --- |
| push_to | <code>array</code> | the array to push to |

<a name="module_ScribeProvider..scribeCreature+pushDefensiveAbilities"></a>

#### scribeCreature.pushDefensiveAbilities(push_to)
Generate Defensive Ability information

**Kind**: instance method of [<code>scribeCreature</code>](#module_ScribeProvider..scribeCreature)  

| Param | Type | Description |
| --- | --- | --- |
| push_to | <code>array</code> | the array to push to |

<a name="module_ScribeProvider..scribeCreature+pushHpImmunityWeaknessResistance"></a>

#### scribeCreature.pushHpImmunityWeaknessResistance(push_to)
Generate HP, Immunity and Resistance information

**Kind**: instance method of [<code>scribeCreature</code>](#module_ScribeProvider..scribeCreature)  

| Param | Type | Description |
| --- | --- | --- |
| push_to | <code>array</code> | the array to push to |

<a name="module_ScribeProvider..scribeCreature+pushItems"></a>

#### scribeCreature.pushItems(push_to)
Generate Item information

**Kind**: instance method of [<code>scribeCreature</code>](#module_ScribeProvider..scribeCreature)  

| Param | Type | Description |
| --- | --- | --- |
| push_to | <code>array</code> | the array to push to |

<a name="module_ScribeProvider..scribeCreature+pushLanguages"></a>

#### scribeCreature.pushLanguages(push_to)
Generate Language information

**Kind**: instance method of [<code>scribeCreature</code>](#module_ScribeProvider..scribeCreature)  

| Param | Type | Description |
| --- | --- | --- |
| push_to | <code>array</code> | the array to push to |

<a name="module_ScribeProvider..scribeCreature+pushMeleeAttacks"></a>

#### scribeCreature.pushMeleeAttacks(push_to)
Generate Melee Attack information

**Kind**: instance method of [<code>scribeCreature</code>](#module_ScribeProvider..scribeCreature)  

| Param | Type | Description |
| --- | --- | --- |
| push_to | <code>array</code> | the array to push to |

<a name="module_ScribeProvider..scribeCreature+pushMovement"></a>

#### scribeCreature.pushMovement(push_to)
Generate Movement information

**Kind**: instance method of [<code>scribeCreature</code>](#module_ScribeProvider..scribeCreature)  

| Param | Type | Description |
| --- | --- | --- |
| push_to | <code>array</code> | the array to push to |

<a name="module_ScribeProvider..scribeCreature+pushOffensiveAbilities"></a>

#### scribeCreature.pushOffensiveAbilities(push_to)
Generate Offensive Ability information

**Kind**: instance method of [<code>scribeCreature</code>](#module_ScribeProvider..scribeCreature)  

| Param | Type | Description |
| --- | --- | --- |
| push_to | <code>array</code> | the array to push to |

<a name="module_ScribeProvider..scribeCreature+pushRangedAttacks"></a>

#### scribeCreature.pushRangedAttacks(push_to)
Generate Ranged Attack information

**Kind**: instance method of [<code>scribeCreature</code>](#module_ScribeProvider..scribeCreature)  

| Param | Type | Description |
| --- | --- | --- |
| push_to | <code>array</code> | the array to push to |

<a name="module_ScribeProvider..scribeCreature+pushSenses"></a>

#### scribeCreature.pushSenses(push_to)
Generate Senses information

**Kind**: instance method of [<code>scribeCreature</code>](#module_ScribeProvider..scribeCreature)  

| Param | Type | Description |
| --- | --- | --- |
| push_to | <code>array</code> | the array to push to |

<a name="module_ScribeProvider..scribeCreature+pushSkills"></a>

#### scribeCreature.pushSkills(push_to)
Generate Skill information

**Kind**: instance method of [<code>scribeCreature</code>](#module_ScribeProvider..scribeCreature)  

| Param | Type | Description |
| --- | --- | --- |
| push_to | <code>array</code> | the array to push to |

<a name="module_ScribeProvider..scribeCreature+pushSpellcasting"></a>

#### scribeCreature.pushSpellcasting(push_to)
Generate Spellcasting information

**Kind**: instance method of [<code>scribeCreature</code>](#module_ScribeProvider..scribeCreature)  

| Param | Type | Description |
| --- | --- | --- |
| push_to | <code>array</code> | the array to push to |

<a name="module_ScribeProvider..scribeFeat"></a>

### ScribeProvider~scribeFeat ⇐ <code>scribeItemEntry</code>
A class to generate a scribe formatted feat

**Kind**: inner class of [<code>ScribeProvider</code>](#module_ScribeProvider)  
**Extends**: <code>scribeItemEntry</code>  
<a name="new_module_ScribeProvider..scribeFeat_new"></a>

#### new scribeFeat(item, label_level)

| Param | Type | Description |
| --- | --- | --- |
| item | <code>Object</code> | the raw resource to be scribed |
| label_level | <code>number</code> | the level of indentation for the label of the item |

<a name="module_ScribeProvider..scribeFeature"></a>

### ScribeProvider~scribeFeature ⇐ <code>scribeItemEntry</code>
A class to generate a scribe formatted feature

**Kind**: inner class of [<code>ScribeProvider</code>](#module_ScribeProvider)  
**Extends**: <code>scribeItemEntry</code>  
<a name="new_module_ScribeProvider..scribeFeature_new"></a>

#### new scribeFeature(item, label_level)

| Param | Type | Description |
| --- | --- | --- |
| item | <code>Object</code> | the raw resource to be scribed |
| label_level | <code>number</code> | the level of indentation for the label of the item |

<a name="module_ScribeProvider..scribeFormula"></a>

### ScribeProvider~scribeFormula ⇐ <code>scribeItemEntry</code>
A class to generate a scribe formatted formula

**Kind**: inner class of [<code>ScribeProvider</code>](#module_ScribeProvider)  
**Extends**: <code>scribeItemEntry</code>  
<a name="new_module_ScribeProvider..scribeFormula_new"></a>

#### new scribeFormula(item, label_level)

| Param | Type | Description |
| --- | --- | --- |
| item | <code>Object</code> | the raw resource to be scribed |
| label_level | <code>number</code> | the level of indentation for the label of the item |

<a name="module_ScribeProvider..scribeSpell"></a>

### ScribeProvider~scribeSpell ⇐ <code>scribeItemEntry</code>
A class to generate a scribe formatted Spell

**Kind**: inner class of [<code>ScribeProvider</code>](#module_ScribeProvider)  
**Extends**: <code>scribeItemEntry</code>  
<a name="new_module_ScribeProvider..scribeSpell_new"></a>

#### new scribeSpell(item, label_level)

| Param | Type | Description |
| --- | --- | --- |
| item | <code>Object</code> | the raw resource to be scribed |
| label_level | <code>number</code> | the level of indentation for the label of the item |

<a name="module_ScribeProvider..scribeStrike"></a>

### ScribeProvider~scribeStrike ⇐ <code>scribeBase</code>
A class to generate a scribe formatted Strike

**Kind**: inner class of [<code>ScribeProvider</code>](#module_ScribeProvider)  
**Extends**: <code>scribeBase</code>  

* [~scribeStrike](#module_ScribeProvider..scribeStrike) ⇐ <code>scribeBase</code>
    * [new scribeStrike(strike)](#new_module_ScribeProvider..scribeStrike_new)
    * [.isMelee](#module_ScribeProvider..scribeStrike+isMelee) ⇒ <code>boolean</code>
    * [.isRanged](#module_ScribeProvider..scribeStrike+isRanged) ⇒ <code>boolean</code>
    * [.scribify()](#module_ScribeProvider..scribeStrike+scribify) ⇒ <code>string</code>

<a name="new_module_ScribeProvider..scribeStrike_new"></a>

#### new scribeStrike(strike)

| Param | Type | Description |
| --- | --- | --- |
| strike | <code>Object</code> | the raw resource to be scribed |

<a name="module_ScribeProvider..scribeStrike+isMelee"></a>

#### scribeStrike.isMelee ⇒ <code>boolean</code>
is the strike a melee strike?

**Kind**: instance property of [<code>scribeStrike</code>](#module_ScribeProvider..scribeStrike)  
**Returns**: <code>boolean</code> - whether the strike is a melee strike  
<a name="module_ScribeProvider..scribeStrike+isRanged"></a>

#### scribeStrike.isRanged ⇒ <code>boolean</code>
is the strike a ranged strike?

**Kind**: instance property of [<code>scribeStrike</code>](#module_ScribeProvider..scribeStrike)  
**Returns**: <code>boolean</code> - whether the strike is a ranged strike  
<a name="module_ScribeProvider..scribeStrike+scribify"></a>

#### scribeStrike.scribify() ⇒ <code>string</code>
Generate the scribe markdown for a class

**Kind**: instance method of [<code>scribeStrike</code>](#module_ScribeProvider..scribeStrike)  
**Returns**: <code>string</code> - a formatted scribe class  
