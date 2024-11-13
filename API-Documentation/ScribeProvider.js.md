<a name="module_ScribeProvider"></a>

## ScribeProvider
ScribeProvider module

**Author**: William Leemans  
**Copyright**: William Leemans 2024  

* [ScribeProvider](#module_ScribeProvider)
    * _static_
        * [.scribeProvider](#module_ScribeProvider.scribeProvider) ⇐ <code>baseProvider</code>
            * [new exports.scribeProvider(actor)](#new_module_ScribeProvider.scribeProvider_new)
            * [.class](#module_ScribeProvider.scribeProvider+class)
            * [.createFile()](#module_ScribeProvider.scribeProvider+createFile) ⇒ <code>Promise</code>
            * [.updateFile()](#module_ScribeProvider.scribeProvider+updateFile) ⇒ <code>undefined</code>
            * [.saveFile()](#module_ScribeProvider.scribeProvider+saveFile) ⇒ <code>undefined</code>
            * [.getScribeData(scribeOption)](#module_ScribeProvider.scribeProvider+getScribeData) ⇒ <code>string</code>
            * [.scribe(scribeOption, scribeData)](#module_ScribeProvider.scribeProvider+scribe)
    * _inner_
        * [~scribeBase](#module_ScribeProvider..scribeBase)
            * [new scribeBase()](#new_module_ScribeProvider..scribeBase_new)
            * [.label](#module_ScribeProvider..scribeBase+label) : <code>string</code>
            * [.stripFoundryElements(value)](#module_ScribeProvider..scribeBase+stripFoundryElements) ⇒ <code>string</code>
            * [.stripHTMLtag(value)](#module_ScribeProvider..scribeBase+stripHTMLtag) ⇒ <code>string</code>
        * [~scribeItem](#module_ScribeProvider..scribeItem) ⇐ <code>scribeBase</code>
            * [new scribeItem(name, type, rank, traits, usage, description, [labelLevel])](#new_module_ScribeProvider..scribeItem_new)
            * [.usage](#module_ScribeProvider..scribeItem+usage) : <code>string</code>
            * [.description](#module_ScribeProvider..scribeItem+description) : <code>string</code>
            * [.scribify()](#module_ScribeProvider..scribeItem+scribify) ⇒ <code>string</code>
        * [~scribeHeader](#module_ScribeProvider..scribeHeader) ⇐ <code>scribeBase</code>
            * [new scribeHeader(level, title)](#new_module_ScribeProvider..scribeHeader_new)
            * [.scribify()](#module_ScribeProvider..scribeHeader+scribify) ⇒ <code>string</code>
        * [~scribeCharacterStrike](#module_ScribeProvider..scribeCharacterStrike) ⇐ <code>scribeBase</code>
            * [new scribeCharacterStrike(strike)](#new_module_ScribeProvider..scribeCharacterStrike_new)
            * [.scribify()](#module_ScribeProvider..scribeCharacterStrike+scribify) ⇒ <code>string</code>
        * [~scribeCharacterActivity](#module_ScribeProvider..scribeCharacterActivity) ⇐ <code>scribeBase</code>
            * [new scribeCharacterActivity(activity)](#new_module_ScribeProvider..scribeCharacterActivity_new)
            * [.description](#module_ScribeProvider..scribeCharacterActivity+description)
            * [.scribify()](#module_ScribeProvider..scribeCharacterActivity+scribify) ⇒ <code>string</code>
        * [~scribeCharacterFeat](#module_ScribeProvider..scribeCharacterFeat) ⇐ <code>scribeItem</code>
            * [new scribeCharacterFeat(feat, labelLevel)](#new_module_ScribeProvider..scribeCharacterFeat_new)
            * [.scribify()](#module_ScribeProvider..scribeCharacterFeat+scribify) ⇒ <code>string</code>
        * [~scribeCharacterSpell](#module_ScribeProvider..scribeCharacterSpell) ⇐ <code>scribeItem</code>
            * [new scribeCharacterSpell(spell, labelLevel)](#new_module_ScribeProvider..scribeCharacterSpell_new)
            * [.scribify()](#module_ScribeProvider..scribeCharacterSpell+scribify) ⇒ <code>string</code>
        * [~scribeCharacterFormula](#module_ScribeProvider..scribeCharacterFormula) ⇐ <code>scribeItem</code>
            * [new scribeCharacterFormula(formula, labelLevel)](#new_module_ScribeProvider..scribeCharacterFormula_new)
            * [.scribify()](#module_ScribeProvider..scribeCharacterFormula+scribify) ⇒ <code>string</code>
        * [~scribeCharacterRitual](#module_ScribeProvider..scribeCharacterRitual) ⇐ <code>scribeItem</code>
            * [new scribeCharacterRitual(formula, labelLevel)](#new_module_ScribeProvider..scribeCharacterRitual_new)
            * [.scribify()](#module_ScribeProvider..scribeCharacterRitual+scribify) ⇒ <code>string</code>
        * [~scribeCreature](#module_ScribeProvider..scribeCreature) ⇐ <code>scribeItem</code>
            * [new scribeCreature(creature, labelLevel)](#new_module_ScribeProvider..scribeCreature_new)
            * [.senses()](#module_ScribeProvider..scribeCreature+senses) ⇒ <code>array</code>
            * [.languages()](#module_ScribeProvider..scribeCreature+languages) ⇒ <code>array</code>
            * [.skills()](#module_ScribeProvider..scribeCreature+skills) ⇒ <code>array</code>
            * [.attributes()](#module_ScribeProvider..scribeCreature+attributes) ⇒ <code>array</code>
            * [.items()](#module_ScribeProvider..scribeCreature+items) ⇒ <code>array</code>
            * [.acSaves()](#module_ScribeProvider..scribeCreature+acSaves) ⇒ <code>array</code>
            * [.hpImmunityWeaknessResistance()](#module_ScribeProvider..scribeCreature+hpImmunityWeaknessResistance) ⇒ <code>array</code>
            * [.defensiveActivities()](#module_ScribeProvider..scribeCreature+defensiveActivities) ⇒ <code>array</code>
            * [.offensiveActivities()](#module_ScribeProvider..scribeCreature+offensiveActivities) ⇒ <code>array</code>
            * [.otherActivities()](#module_ScribeProvider..scribeCreature+otherActivities) ⇒ <code>array</code>
            * [.movement()](#module_ScribeProvider..scribeCreature+movement) ⇒ <code>array</code>
            * [.melee()](#module_ScribeProvider..scribeCreature+melee) ⇒ <code>array</code>
            * [.ranged()](#module_ScribeProvider..scribeCreature+ranged) ⇒ <code>array</code>
            * [.spells()](#module_ScribeProvider..scribeCreature+spells) ⇒ <code>array</code>
            * [.scribify()](#module_ScribeProvider..scribeCreature+scribify) ⇒ <code>string</code>
        * [~scribeHead](#module_ScribeProvider..scribeHead) ⇐ <code>scribeBase</code>
            * [new scribeHead(title, text, labelLevel)](#new_module_ScribeProvider..scribeHead_new)
            * [.title](#module_ScribeProvider..scribeHead+title) : <code>string</code>
            * [.text](#module_ScribeProvider..scribeHead+text) : <code>string</code>
            * [.scribify()](#module_ScribeProvider..scribeHead+scribify) ⇒ <code>string</code>
        * [~scribeText](#module_ScribeProvider..scribeText) ⇐ <code>scribeBase</code>
            * [new scribeText(text)](#new_module_ScribeProvider..scribeText_new)
            * [.text](#module_ScribeProvider..scribeText+text) : <code>string</code>
            * [.scribify()](#module_ScribeProvider..scribeText+scribify) ⇒ <code>string</code>
        * [~scribeTable](#module_ScribeProvider..scribeTable) ⇐ <code>scribeBase</code>
            * [new scribeTable(name, headerRow, contentRows, footer)](#new_module_ScribeProvider..scribeTable_new)
            * [.addContentRow(row)](#module_ScribeProvider..scribeTable+addContentRow)
            * [.scribify()](#module_ScribeProvider..scribeTable+scribify) ⇒ <code>string</code>
            * [.setHeaderRow(row)](#module_ScribeProvider..scribeTable+setHeaderRow)
        * [~scribeTitle](#module_ScribeProvider..scribeTitle) ⇐ <code>scribeBase</code>
            * [new scribeTitle(text)](#new_module_ScribeProvider..scribeTitle_new)
            * [.text](#module_ScribeProvider..scribeTitle+text) : <code>string</code>
            * [.scribify()](#module_ScribeProvider..scribeTitle+scribify) ⇒ <code>string</code>
        * [~scribeWatermark](#module_ScribeProvider..scribeWatermark) ⇐ <code>scribeBase</code>
            * [new scribeWatermark(text)](#new_module_ScribeProvider..scribeWatermark_new)
            * [.text](#module_ScribeProvider..scribeWatermark+text) : <code>string</code>
            * [.scribify()](#module_ScribeProvider..scribeWatermark+scribify) ⇒ <code>string</code>

<a name="module_ScribeProvider.scribeProvider"></a>

### ScribeProvider.scribeProvider ⇐ <code>baseProvider</code>
A class to generate scribe formatted files.

**Kind**: static class of [<code>ScribeProvider</code>](#module_ScribeProvider)  
**Extends**: <code>baseProvider</code>  

* [.scribeProvider](#module_ScribeProvider.scribeProvider) ⇐ <code>baseProvider</code>
    * [new exports.scribeProvider(actor)](#new_module_ScribeProvider.scribeProvider_new)
    * [.class](#module_ScribeProvider.scribeProvider+class)
    * [.createFile()](#module_ScribeProvider.scribeProvider+createFile) ⇒ <code>Promise</code>
    * [.updateFile()](#module_ScribeProvider.scribeProvider+updateFile) ⇒ <code>undefined</code>
    * [.saveFile()](#module_ScribeProvider.scribeProvider+saveFile) ⇒ <code>undefined</code>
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
<a name="module_ScribeProvider.scribeProvider+createFile"></a>

#### scribeProvider.createFile() ⇒ <code>Promise</code>
Create an empty file for scribe

**Kind**: instance method of [<code>scribeProvider</code>](#module_ScribeProvider.scribeProvider)  
**Returns**: <code>Promise</code> - a dummy promise  
<a name="module_ScribeProvider.scribeProvider+updateFile"></a>

#### scribeProvider.updateFile() ⇒ <code>undefined</code>
Update the file

**Kind**: instance method of [<code>scribeProvider</code>](#module_ScribeProvider.scribeProvider)  
<a name="module_ScribeProvider.scribeProvider+saveFile"></a>

#### scribeProvider.saveFile() ⇒ <code>undefined</code>
Save the file

**Kind**: instance method of [<code>scribeProvider</code>](#module_ScribeProvider.scribeProvider)  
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
The base class for all scribe related classes

**Kind**: inner class of [<code>ScribeProvider</code>](#module_ScribeProvider)  

* [~scribeBase](#module_ScribeProvider..scribeBase)
    * [new scribeBase()](#new_module_ScribeProvider..scribeBase_new)
    * [.label](#module_ScribeProvider..scribeBase+label) : <code>string</code>
    * [.stripFoundryElements(value)](#module_ScribeProvider..scribeBase+stripFoundryElements) ⇒ <code>string</code>
    * [.stripHTMLtag(value)](#module_ScribeProvider..scribeBase+stripHTMLtag) ⇒ <code>string</code>

<a name="new_module_ScribeProvider..scribeBase_new"></a>

#### new scribeBase()
This is the base class for all scribe related renderer classes, it provides a couple of shared methods

<a name="module_ScribeProvider..scribeBase+label"></a>

#### scribeBase.label : <code>string</code>
formatted label for a link

**Kind**: instance property of [<code>scribeBase</code>](#module_ScribeProvider..scribeBase)  
<a name="module_ScribeProvider..scribeBase+stripFoundryElements"></a>

#### scribeBase.stripFoundryElements(value) ⇒ <code>string</code>
Strip all Foundry VTT markdown elements

**Kind**: instance method of [<code>scribeBase</code>](#module_ScribeProvider..scribeBase)  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>string</code> | the text to be parsed |

<a name="module_ScribeProvider..scribeBase+stripHTMLtag"></a>

#### scribeBase.stripHTMLtag(value) ⇒ <code>string</code>
Strip HTML elements

**Kind**: instance method of [<code>scribeBase</code>](#module_ScribeProvider..scribeBase)  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>string</code> | the text to be parsed |

<a name="module_ScribeProvider..scribeItem"></a>

### ScribeProvider~scribeItem ⇐ <code>scribeBase</code>
Scribe Item wrapper

**Kind**: inner class of [<code>ScribeProvider</code>](#module_ScribeProvider)  
**Extends**: <code>scribeBase</code>  

* [~scribeItem](#module_ScribeProvider..scribeItem) ⇐ <code>scribeBase</code>
    * [new scribeItem(name, type, rank, traits, usage, description, [labelLevel])](#new_module_ScribeProvider..scribeItem_new)
    * [.usage](#module_ScribeProvider..scribeItem+usage) : <code>string</code>
    * [.description](#module_ScribeProvider..scribeItem+description) : <code>string</code>
    * [.scribify()](#module_ScribeProvider..scribeItem+scribify) ⇒ <code>string</code>

<a name="new_module_ScribeProvider..scribeItem_new"></a>

#### new scribeItem(name, type, rank, traits, usage, description, [labelLevel])
This class provides a renderer for the item scribe resource.


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| name | <code>string</code> |  | the name of the item |
| type | <code>string</code> |  | the type of the item |
| rank | <code>number</code> |  | the rank of the item |
| traits | <code>Array.&lt;string&gt;</code> |  | the traits of the item |
| usage | <code>string</code> |  | the usage text of the item |
| description | <code>string</code> |  | the description text of the item |
| [labelLevel] | <code>number</code> | <code>0</code> | the level of the label of the item |

<a name="module_ScribeProvider..scribeItem+usage"></a>

#### scribeItem.usage : <code>string</code>
sanitized usage value

**Kind**: instance property of [<code>scribeItem</code>](#module_ScribeProvider..scribeItem)  
<a name="module_ScribeProvider..scribeItem+description"></a>

#### scribeItem.description : <code>string</code>
sanitized description text

**Kind**: instance property of [<code>scribeItem</code>](#module_ScribeProvider..scribeItem)  
<a name="module_ScribeProvider..scribeItem+scribify"></a>

#### scribeItem.scribify() ⇒ <code>string</code>
Render the scribe object

**Kind**: instance method of [<code>scribeItem</code>](#module_ScribeProvider..scribeItem)  
<a name="module_ScribeProvider..scribeHeader"></a>

### ScribeProvider~scribeHeader ⇐ <code>scribeBase</code>
scribe Header wrapper

**Kind**: inner class of [<code>ScribeProvider</code>](#module_ScribeProvider)  
**Extends**: <code>scribeBase</code>  

* [~scribeHeader](#module_ScribeProvider..scribeHeader) ⇐ <code>scribeBase</code>
    * [new scribeHeader(level, title)](#new_module_ScribeProvider..scribeHeader_new)
    * [.scribify()](#module_ScribeProvider..scribeHeader+scribify) ⇒ <code>string</code>

<a name="new_module_ScribeProvider..scribeHeader_new"></a>

#### new scribeHeader(level, title)

| Param | Type | Description |
| --- | --- | --- |
| level | <code>number</code> | the level of the header (1-6) |
| title | <code>string</code> | the title of the header |

<a name="module_ScribeProvider..scribeHeader+scribify"></a>

#### scribeHeader.scribify() ⇒ <code>string</code>
Render the scribe object

**Kind**: instance method of [<code>scribeHeader</code>](#module_ScribeProvider..scribeHeader)  
<a name="module_ScribeProvider..scribeCharacterStrike"></a>

### ScribeProvider~scribeCharacterStrike ⇐ <code>scribeBase</code>
scribe Character strike wrapper

**Kind**: inner class of [<code>ScribeProvider</code>](#module_ScribeProvider)  
**Extends**: <code>scribeBase</code>  

* [~scribeCharacterStrike](#module_ScribeProvider..scribeCharacterStrike) ⇐ <code>scribeBase</code>
    * [new scribeCharacterStrike(strike)](#new_module_ScribeProvider..scribeCharacterStrike_new)
    * [.scribify()](#module_ScribeProvider..scribeCharacterStrike+scribify) ⇒ <code>string</code>

<a name="new_module_ScribeProvider..scribeCharacterStrike_new"></a>

#### new scribeCharacterStrike(strike)

| Param | Type | Description |
| --- | --- | --- |
| strike | <code>object</code> | The strike to render |

<a name="module_ScribeProvider..scribeCharacterStrike+scribify"></a>

#### scribeCharacterStrike.scribify() ⇒ <code>string</code>
Render the scribe object

**Kind**: instance method of [<code>scribeCharacterStrike</code>](#module_ScribeProvider..scribeCharacterStrike)  
<a name="module_ScribeProvider..scribeCharacterActivity"></a>

### ScribeProvider~scribeCharacterActivity ⇐ <code>scribeBase</code>
scribe Character activity wrapper

**Kind**: inner class of [<code>ScribeProvider</code>](#module_ScribeProvider)  
**Extends**: <code>scribeBase</code>  

* [~scribeCharacterActivity](#module_ScribeProvider..scribeCharacterActivity) ⇐ <code>scribeBase</code>
    * [new scribeCharacterActivity(activity)](#new_module_ScribeProvider..scribeCharacterActivity_new)
    * [.description](#module_ScribeProvider..scribeCharacterActivity+description)
    * [.scribify()](#module_ScribeProvider..scribeCharacterActivity+scribify) ⇒ <code>string</code>

<a name="new_module_ScribeProvider..scribeCharacterActivity_new"></a>

#### new scribeCharacterActivity(activity)

| Param | Type | Description |
| --- | --- | --- |
| activity | <code>object</code> | The activity to render |

<a name="module_ScribeProvider..scribeCharacterActivity+description"></a>

#### scribeCharacterActivity.description
sanitized description text

**Kind**: instance property of [<code>scribeCharacterActivity</code>](#module_ScribeProvider..scribeCharacterActivity)  
<a name="module_ScribeProvider..scribeCharacterActivity+scribify"></a>

#### scribeCharacterActivity.scribify() ⇒ <code>string</code>
Render the scribe object

**Kind**: instance method of [<code>scribeCharacterActivity</code>](#module_ScribeProvider..scribeCharacterActivity)  
<a name="module_ScribeProvider..scribeCharacterFeat"></a>

### ScribeProvider~scribeCharacterFeat ⇐ <code>scribeItem</code>
scribe Character feat wrapper

**Kind**: inner class of [<code>ScribeProvider</code>](#module_ScribeProvider)  
**Extends**: <code>scribeItem</code>  

* [~scribeCharacterFeat](#module_ScribeProvider..scribeCharacterFeat) ⇐ <code>scribeItem</code>
    * [new scribeCharacterFeat(feat, labelLevel)](#new_module_ScribeProvider..scribeCharacterFeat_new)
    * [.scribify()](#module_ScribeProvider..scribeCharacterFeat+scribify) ⇒ <code>string</code>

<a name="new_module_ScribeProvider..scribeCharacterFeat_new"></a>

#### new scribeCharacterFeat(feat, labelLevel)

| Param | Type | Description |
| --- | --- | --- |
| feat | <code>object</code> | The feat to render |
| labelLevel | <code>number</code> | The label level to associate with the feat |

<a name="module_ScribeProvider..scribeCharacterFeat+scribify"></a>

#### scribeCharacterFeat.scribify() ⇒ <code>string</code>
Render the scribe object

**Kind**: instance method of [<code>scribeCharacterFeat</code>](#module_ScribeProvider..scribeCharacterFeat)  
<a name="module_ScribeProvider..scribeCharacterSpell"></a>

### ScribeProvider~scribeCharacterSpell ⇐ <code>scribeItem</code>
scribe Character spell wrapper

**Kind**: inner class of [<code>ScribeProvider</code>](#module_ScribeProvider)  
**Extends**: <code>scribeItem</code>  

* [~scribeCharacterSpell](#module_ScribeProvider..scribeCharacterSpell) ⇐ <code>scribeItem</code>
    * [new scribeCharacterSpell(spell, labelLevel)](#new_module_ScribeProvider..scribeCharacterSpell_new)
    * [.scribify()](#module_ScribeProvider..scribeCharacterSpell+scribify) ⇒ <code>string</code>

<a name="new_module_ScribeProvider..scribeCharacterSpell_new"></a>

#### new scribeCharacterSpell(spell, labelLevel)

| Param | Type | Description |
| --- | --- | --- |
| spell | <code>object</code> | The spell to render |
| labelLevel | <code>number</code> | The label level to associate with the spell |

<a name="module_ScribeProvider..scribeCharacterSpell+scribify"></a>

#### scribeCharacterSpell.scribify() ⇒ <code>string</code>
Render the scribe object

**Kind**: instance method of [<code>scribeCharacterSpell</code>](#module_ScribeProvider..scribeCharacterSpell)  
<a name="module_ScribeProvider..scribeCharacterFormula"></a>

### ScribeProvider~scribeCharacterFormula ⇐ <code>scribeItem</code>
scribe Character formula wrapper

**Kind**: inner class of [<code>ScribeProvider</code>](#module_ScribeProvider)  
**Extends**: <code>scribeItem</code>  

* [~scribeCharacterFormula](#module_ScribeProvider..scribeCharacterFormula) ⇐ <code>scribeItem</code>
    * [new scribeCharacterFormula(formula, labelLevel)](#new_module_ScribeProvider..scribeCharacterFormula_new)
    * [.scribify()](#module_ScribeProvider..scribeCharacterFormula+scribify) ⇒ <code>string</code>

<a name="new_module_ScribeProvider..scribeCharacterFormula_new"></a>

#### new scribeCharacterFormula(formula, labelLevel)

| Param | Type | Description |
| --- | --- | --- |
| formula | <code>object</code> | The formula to render |
| labelLevel | <code>number</code> | The label level to associate with the formula |

<a name="module_ScribeProvider..scribeCharacterFormula+scribify"></a>

#### scribeCharacterFormula.scribify() ⇒ <code>string</code>
Render the scribe object

**Kind**: instance method of [<code>scribeCharacterFormula</code>](#module_ScribeProvider..scribeCharacterFormula)  
<a name="module_ScribeProvider..scribeCharacterRitual"></a>

### ScribeProvider~scribeCharacterRitual ⇐ <code>scribeItem</code>
scribe Character ritual wrapper

**Kind**: inner class of [<code>ScribeProvider</code>](#module_ScribeProvider)  
**Extends**: <code>scribeItem</code>  

* [~scribeCharacterRitual](#module_ScribeProvider..scribeCharacterRitual) ⇐ <code>scribeItem</code>
    * [new scribeCharacterRitual(formula, labelLevel)](#new_module_ScribeProvider..scribeCharacterRitual_new)
    * [.scribify()](#module_ScribeProvider..scribeCharacterRitual+scribify) ⇒ <code>string</code>

<a name="new_module_ScribeProvider..scribeCharacterRitual_new"></a>

#### new scribeCharacterRitual(formula, labelLevel)

| Param | Type | Description |
| --- | --- | --- |
| formula | <code>object</code> | The ritual to render |
| labelLevel | <code>number</code> | The label level to associate with the ritual |

<a name="module_ScribeProvider..scribeCharacterRitual+scribify"></a>

#### scribeCharacterRitual.scribify() ⇒ <code>string</code>
Render the scribe object

**Kind**: instance method of [<code>scribeCharacterRitual</code>](#module_ScribeProvider..scribeCharacterRitual)  
<a name="module_ScribeProvider..scribeCreature"></a>

### ScribeProvider~scribeCreature ⇐ <code>scribeItem</code>
scribe Creature wrapper

**Kind**: inner class of [<code>ScribeProvider</code>](#module_ScribeProvider)  
**Extends**: <code>scribeItem</code>  

* [~scribeCreature](#module_ScribeProvider..scribeCreature) ⇐ <code>scribeItem</code>
    * [new scribeCreature(creature, labelLevel)](#new_module_ScribeProvider..scribeCreature_new)
    * [.senses()](#module_ScribeProvider..scribeCreature+senses) ⇒ <code>array</code>
    * [.languages()](#module_ScribeProvider..scribeCreature+languages) ⇒ <code>array</code>
    * [.skills()](#module_ScribeProvider..scribeCreature+skills) ⇒ <code>array</code>
    * [.attributes()](#module_ScribeProvider..scribeCreature+attributes) ⇒ <code>array</code>
    * [.items()](#module_ScribeProvider..scribeCreature+items) ⇒ <code>array</code>
    * [.acSaves()](#module_ScribeProvider..scribeCreature+acSaves) ⇒ <code>array</code>
    * [.hpImmunityWeaknessResistance()](#module_ScribeProvider..scribeCreature+hpImmunityWeaknessResistance) ⇒ <code>array</code>
    * [.defensiveActivities()](#module_ScribeProvider..scribeCreature+defensiveActivities) ⇒ <code>array</code>
    * [.offensiveActivities()](#module_ScribeProvider..scribeCreature+offensiveActivities) ⇒ <code>array</code>
    * [.otherActivities()](#module_ScribeProvider..scribeCreature+otherActivities) ⇒ <code>array</code>
    * [.movement()](#module_ScribeProvider..scribeCreature+movement) ⇒ <code>array</code>
    * [.melee()](#module_ScribeProvider..scribeCreature+melee) ⇒ <code>array</code>
    * [.ranged()](#module_ScribeProvider..scribeCreature+ranged) ⇒ <code>array</code>
    * [.spells()](#module_ScribeProvider..scribeCreature+spells) ⇒ <code>array</code>
    * [.scribify()](#module_ScribeProvider..scribeCreature+scribify) ⇒ <code>string</code>

<a name="new_module_ScribeProvider..scribeCreature_new"></a>

#### new scribeCreature(creature, labelLevel)

| Param | Type | Description |
| --- | --- | --- |
| creature | <code>object</code> | The creature to render |
| labelLevel | <code>number</code> | The label level to associate with the creature |

<a name="module_ScribeProvider..scribeCreature+senses"></a>

#### scribeCreature.senses() ⇒ <code>array</code>
Generate senses for the creature

**Kind**: instance method of [<code>scribeCreature</code>](#module_ScribeProvider..scribeCreature)  
<a name="module_ScribeProvider..scribeCreature+languages"></a>

#### scribeCreature.languages() ⇒ <code>array</code>
Generate languages for the creature

**Kind**: instance method of [<code>scribeCreature</code>](#module_ScribeProvider..scribeCreature)  
<a name="module_ScribeProvider..scribeCreature+skills"></a>

#### scribeCreature.skills() ⇒ <code>array</code>
Generate skills for the creature

**Kind**: instance method of [<code>scribeCreature</code>](#module_ScribeProvider..scribeCreature)  
<a name="module_ScribeProvider..scribeCreature+attributes"></a>

#### scribeCreature.attributes() ⇒ <code>array</code>
Generate attributes for the creature

**Kind**: instance method of [<code>scribeCreature</code>](#module_ScribeProvider..scribeCreature)  
<a name="module_ScribeProvider..scribeCreature+items"></a>

#### scribeCreature.items() ⇒ <code>array</code>
Generate items for the creature

**Kind**: instance method of [<code>scribeCreature</code>](#module_ScribeProvider..scribeCreature)  
<a name="module_ScribeProvider..scribeCreature+acSaves"></a>

#### scribeCreature.acSaves() ⇒ <code>array</code>
Generate AC and Saving throws for the creature

**Kind**: instance method of [<code>scribeCreature</code>](#module_ScribeProvider..scribeCreature)  
<a name="module_ScribeProvider..scribeCreature+hpImmunityWeaknessResistance"></a>

#### scribeCreature.hpImmunityWeaknessResistance() ⇒ <code>array</code>
Generate HP, Immunities, Weaknesses and Resistance for the creature

**Kind**: instance method of [<code>scribeCreature</code>](#module_ScribeProvider..scribeCreature)  
<a name="module_ScribeProvider..scribeCreature+defensiveActivities"></a>

#### scribeCreature.defensiveActivities() ⇒ <code>array</code>
Generate defensive activities for the creature

**Kind**: instance method of [<code>scribeCreature</code>](#module_ScribeProvider..scribeCreature)  
<a name="module_ScribeProvider..scribeCreature+offensiveActivities"></a>

#### scribeCreature.offensiveActivities() ⇒ <code>array</code>
Generate offensive activities for the creature

**Kind**: instance method of [<code>scribeCreature</code>](#module_ScribeProvider..scribeCreature)  
<a name="module_ScribeProvider..scribeCreature+otherActivities"></a>

#### scribeCreature.otherActivities() ⇒ <code>array</code>
Generate other activities for the creature

**Kind**: instance method of [<code>scribeCreature</code>](#module_ScribeProvider..scribeCreature)  
<a name="module_ScribeProvider..scribeCreature+movement"></a>

#### scribeCreature.movement() ⇒ <code>array</code>
Generate movement for the creature

**Kind**: instance method of [<code>scribeCreature</code>](#module_ScribeProvider..scribeCreature)  
<a name="module_ScribeProvider..scribeCreature+melee"></a>

#### scribeCreature.melee() ⇒ <code>array</code>
Generate melee strikes for the creature

**Kind**: instance method of [<code>scribeCreature</code>](#module_ScribeProvider..scribeCreature)  
<a name="module_ScribeProvider..scribeCreature+ranged"></a>

#### scribeCreature.ranged() ⇒ <code>array</code>
Generate ranged strikes for the creature

**Kind**: instance method of [<code>scribeCreature</code>](#module_ScribeProvider..scribeCreature)  
<a name="module_ScribeProvider..scribeCreature+spells"></a>

#### scribeCreature.spells() ⇒ <code>array</code>
Generate spells for the creature

**Kind**: instance method of [<code>scribeCreature</code>](#module_ScribeProvider..scribeCreature)  
<a name="module_ScribeProvider..scribeCreature+scribify"></a>

#### scribeCreature.scribify() ⇒ <code>string</code>
Render the scribe object

**Kind**: instance method of [<code>scribeCreature</code>](#module_ScribeProvider..scribeCreature)  
<a name="module_ScribeProvider..scribeHead"></a>

### ScribeProvider~scribeHead ⇐ <code>scribeBase</code>
scribe Head wrapper

**Kind**: inner class of [<code>ScribeProvider</code>](#module_ScribeProvider)  
**Extends**: <code>scribeBase</code>  

* [~scribeHead](#module_ScribeProvider..scribeHead) ⇐ <code>scribeBase</code>
    * [new scribeHead(title, text, labelLevel)](#new_module_ScribeProvider..scribeHead_new)
    * [.title](#module_ScribeProvider..scribeHead+title) : <code>string</code>
    * [.text](#module_ScribeProvider..scribeHead+text) : <code>string</code>
    * [.scribify()](#module_ScribeProvider..scribeHead+scribify) ⇒ <code>string</code>

<a name="new_module_ScribeProvider..scribeHead_new"></a>

#### new scribeHead(title, text, labelLevel)

| Param | Type | Description |
| --- | --- | --- |
| title | <code>string</code> | The title of the Heading |
| text | <code>string</code> | The text to render with the title |
| labelLevel | <code>number</code> | The label level to associate with the creature, default: 0 |

<a name="module_ScribeProvider..scribeHead+title"></a>

#### scribeHead.title : <code>string</code>
sanitized title

**Kind**: instance property of [<code>scribeHead</code>](#module_ScribeProvider..scribeHead)  
<a name="module_ScribeProvider..scribeHead+text"></a>

#### scribeHead.text : <code>string</code>
sanitized text

**Kind**: instance property of [<code>scribeHead</code>](#module_ScribeProvider..scribeHead)  
<a name="module_ScribeProvider..scribeHead+scribify"></a>

#### scribeHead.scribify() ⇒ <code>string</code>
Render the scribe object

**Kind**: instance method of [<code>scribeHead</code>](#module_ScribeProvider..scribeHead)  
<a name="module_ScribeProvider..scribeText"></a>

### ScribeProvider~scribeText ⇐ <code>scribeBase</code>
scribe Text wrapper

**Kind**: inner class of [<code>ScribeProvider</code>](#module_ScribeProvider)  
**Extends**: <code>scribeBase</code>  

* [~scribeText](#module_ScribeProvider..scribeText) ⇐ <code>scribeBase</code>
    * [new scribeText(text)](#new_module_ScribeProvider..scribeText_new)
    * [.text](#module_ScribeProvider..scribeText+text) : <code>string</code>
    * [.scribify()](#module_ScribeProvider..scribeText+scribify) ⇒ <code>string</code>

<a name="new_module_ScribeProvider..scribeText_new"></a>

#### new scribeText(text)

| Param | Type | Description |
| --- | --- | --- |
| text | <code>string</code> | The text to render |

<a name="module_ScribeProvider..scribeText+text"></a>

#### scribeText.text : <code>string</code>
sanitized text

**Kind**: instance property of [<code>scribeText</code>](#module_ScribeProvider..scribeText)  
<a name="module_ScribeProvider..scribeText+scribify"></a>

#### scribeText.scribify() ⇒ <code>string</code>
Render the scribe object

**Kind**: instance method of [<code>scribeText</code>](#module_ScribeProvider..scribeText)  
<a name="module_ScribeProvider..scribeTable"></a>

### ScribeProvider~scribeTable ⇐ <code>scribeBase</code>
A class to generate a scribe formatted table

**Kind**: inner class of [<code>ScribeProvider</code>](#module_ScribeProvider)  
**Extends**: <code>scribeBase</code>  

* [~scribeTable](#module_ScribeProvider..scribeTable) ⇐ <code>scribeBase</code>
    * [new scribeTable(name, headerRow, contentRows, footer)](#new_module_ScribeProvider..scribeTable_new)
    * [.addContentRow(row)](#module_ScribeProvider..scribeTable+addContentRow)
    * [.scribify()](#module_ScribeProvider..scribeTable+scribify) ⇒ <code>string</code>
    * [.setHeaderRow(row)](#module_ScribeProvider..scribeTable+setHeaderRow)

<a name="new_module_ScribeProvider..scribeTable_new"></a>

#### new scribeTable(name, headerRow, contentRows, footer)

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | the name of the table |
| headerRow | <code>array</code> | (optional) an array of strings to be used as the header |
| contentRows | <code>array</code> | (optional) an array of arrays of strings to be used as cell data |
| footer | <code>string</code> | (optional) The footer to add to the table |

<a name="module_ScribeProvider..scribeTable+addContentRow"></a>

#### scribeTable.addContentRow(row)
Add a table row

**Kind**: instance method of [<code>scribeTable</code>](#module_ScribeProvider..scribeTable)  

| Param | Type | Description |
| --- | --- | --- |
| row | <code>array</code> | an array of strings to be used as a row's cell data |

<a name="module_ScribeProvider..scribeTable+scribify"></a>

#### scribeTable.scribify() ⇒ <code>string</code>
Generate the scribe markdown for a table entry

**Kind**: instance method of [<code>scribeTable</code>](#module_ScribeProvider..scribeTable)  
**Returns**: <code>string</code> - a formatted scribe table entry  
<a name="module_ScribeProvider..scribeTable+setHeaderRow"></a>

#### scribeTable.setHeaderRow(row)
Set the header row

**Kind**: instance method of [<code>scribeTable</code>](#module_ScribeProvider..scribeTable)  

| Param | Type | Description |
| --- | --- | --- |
| row | <code>array</code> | an array of strings to be used as the header |

<a name="module_ScribeProvider..scribeTitle"></a>

### ScribeProvider~scribeTitle ⇐ <code>scribeBase</code>
A class to generate a title on each page

**Kind**: inner class of [<code>ScribeProvider</code>](#module_ScribeProvider)  
**Extends**: <code>scribeBase</code>  

* [~scribeTitle](#module_ScribeProvider..scribeTitle) ⇐ <code>scribeBase</code>
    * [new scribeTitle(text)](#new_module_ScribeProvider..scribeTitle_new)
    * [.text](#module_ScribeProvider..scribeTitle+text) : <code>string</code>
    * [.scribify()](#module_ScribeProvider..scribeTitle+scribify) ⇒ <code>string</code>

<a name="new_module_ScribeProvider..scribeTitle_new"></a>

#### new scribeTitle(text)

| Param | Type | Description |
| --- | --- | --- |
| text | <code>string</code> | The text to render |

<a name="module_ScribeProvider..scribeTitle+text"></a>

#### scribeTitle.text : <code>string</code>
sanitized text

**Kind**: instance property of [<code>scribeTitle</code>](#module_ScribeProvider..scribeTitle)  
<a name="module_ScribeProvider..scribeTitle+scribify"></a>

#### scribeTitle.scribify() ⇒ <code>string</code>
Render the scribe object

**Kind**: instance method of [<code>scribeTitle</code>](#module_ScribeProvider..scribeTitle)  
<a name="module_ScribeProvider..scribeWatermark"></a>

### ScribeProvider~scribeWatermark ⇐ <code>scribeBase</code>
A class to generate a watermark on each page

**Kind**: inner class of [<code>ScribeProvider</code>](#module_ScribeProvider)  
**Extends**: <code>scribeBase</code>  

* [~scribeWatermark](#module_ScribeProvider..scribeWatermark) ⇐ <code>scribeBase</code>
    * [new scribeWatermark(text)](#new_module_ScribeProvider..scribeWatermark_new)
    * [.text](#module_ScribeProvider..scribeWatermark+text) : <code>string</code>
    * [.scribify()](#module_ScribeProvider..scribeWatermark+scribify) ⇒ <code>string</code>

<a name="new_module_ScribeProvider..scribeWatermark_new"></a>

#### new scribeWatermark(text)

| Param | Type | Description |
| --- | --- | --- |
| text | <code>string</code> | The text to render |

<a name="module_ScribeProvider..scribeWatermark+text"></a>

#### scribeWatermark.text : <code>string</code>
sanitized text

**Kind**: instance property of [<code>scribeWatermark</code>](#module_ScribeProvider..scribeWatermark)  
<a name="module_ScribeProvider..scribeWatermark+scribify"></a>

#### scribeWatermark.scribify() ⇒ <code>string</code>
Render the scribe object

**Kind**: instance method of [<code>scribeWatermark</code>](#module_ScribeProvider..scribeWatermark)  
