<a name="module_PF2eHelper"></a>

## PF2eHelper
PF2eHelper module

**Author**: William Leemans  
**Copyright**: William Leemans 2024  

* [PF2eHelper](#module_PF2eHelper)
    * [.pf2eHelper](#module_PF2eHelper.pf2eHelper) ⇐ <code>genericHelper</code>
        * _instance_
            * [.pdfActionIconsGlyphs](#module_PF2eHelper.pf2eHelper+pdfActionIconsGlyphs)
            * [.scribeActivityGlyphs](#module_PF2eHelper.pf2eHelper+scribeActivityGlyphs)
        * _static_
            * [.abbreviateSource(value)](#module_PF2eHelper.pf2eHelper.abbreviateSource) ⇒ <code>string</code>
            * [.strikeDamage(strike, actor)](#module_PF2eHelper.pf2eHelper.strikeDamage) ⇒ <code>string</code>
            * [.damageFormula(strike, actor)](#module_PF2eHelper.pf2eHelper.damageFormula) ⇒ <code>string</code>
            * [.formatActivity(actionType, activity, symbols)](#module_PF2eHelper.pf2eHelper.formatActivity) ⇒ <code>string</code>
            * [.formatAttributeBoosts(attributes)](#module_PF2eHelper.pf2eHelper.formatAttributeBoosts) ⇒ <code>string</code>
            * [.formatRunes(runes)](#module_PF2eHelper.pf2eHelper.formatRunes) ⇒ <code>string</code>
            * [.formatTrait(trait)](#module_PF2eHelper.pf2eHelper.formatTrait) ⇒ <code>string</code>
            * [.formatSpellCastingTime(activity, symbols)](#module_PF2eHelper.pf2eHelper.formatSpellCastingTime) ⇒ <code>string</code>
            * [.formatTraits(traitList)](#module_PF2eHelper.pf2eHelper.formatTraits) ⇒ <code>string</code>
            * [.frequencyToHuman(frequency)](#module_PF2eHelper.pf2eHelper.frequencyToHuman) ⇒ <code>string</code>
            * [.isPartialBoost(actor, attribute)](#module_PF2eHelper.pf2eHelper.isPartialBoost) ⇒ <code>boolean</code>
            * [.resolveSize(size)](#module_PF2eHelper.pf2eHelper.resolveSize) ⇒ <code>string</code>

<a name="module_PF2eHelper.pf2eHelper"></a>

### PF2eHelper.pf2eHelper ⇐ <code>genericHelper</code>
**Kind**: static class of [<code>PF2eHelper</code>](#module_PF2eHelper)  
**Extends**: <code>genericHelper</code>  

* [.pf2eHelper](#module_PF2eHelper.pf2eHelper) ⇐ <code>genericHelper</code>
    * _instance_
        * [.pdfActionIconsGlyphs](#module_PF2eHelper.pf2eHelper+pdfActionIconsGlyphs)
        * [.scribeActivityGlyphs](#module_PF2eHelper.pf2eHelper+scribeActivityGlyphs)
    * _static_
        * [.abbreviateSource(value)](#module_PF2eHelper.pf2eHelper.abbreviateSource) ⇒ <code>string</code>
        * [.strikeDamage(strike, actor)](#module_PF2eHelper.pf2eHelper.strikeDamage) ⇒ <code>string</code>
        * [.damageFormula(strike, actor)](#module_PF2eHelper.pf2eHelper.damageFormula) ⇒ <code>string</code>
        * [.formatActivity(actionType, activity, symbols)](#module_PF2eHelper.pf2eHelper.formatActivity) ⇒ <code>string</code>
        * [.formatAttributeBoosts(attributes)](#module_PF2eHelper.pf2eHelper.formatAttributeBoosts) ⇒ <code>string</code>
        * [.formatRunes(runes)](#module_PF2eHelper.pf2eHelper.formatRunes) ⇒ <code>string</code>
        * [.formatTrait(trait)](#module_PF2eHelper.pf2eHelper.formatTrait) ⇒ <code>string</code>
        * [.formatSpellCastingTime(activity, symbols)](#module_PF2eHelper.pf2eHelper.formatSpellCastingTime) ⇒ <code>string</code>
        * [.formatTraits(traitList)](#module_PF2eHelper.pf2eHelper.formatTraits) ⇒ <code>string</code>
        * [.frequencyToHuman(frequency)](#module_PF2eHelper.pf2eHelper.frequencyToHuman) ⇒ <code>string</code>
        * [.isPartialBoost(actor, attribute)](#module_PF2eHelper.pf2eHelper.isPartialBoost) ⇒ <code>boolean</code>
        * [.resolveSize(size)](#module_PF2eHelper.pf2eHelper.resolveSize) ⇒ <code>string</code>

<a name="module_PF2eHelper.pf2eHelper+pdfActionIconsGlyphs"></a>

#### pf2eHelper.pdfActionIconsGlyphs
Activity Glyph set for the action icons font.
To be used with pf2eHelper.formatActivity

**Kind**: instance property of [<code>pf2eHelper</code>](#module_PF2eHelper.pf2eHelper)  
<a name="module_PF2eHelper.pf2eHelper+scribeActivityGlyphs"></a>

#### pf2eHelper.scribeActivityGlyphs
Activity Glyph set for scribe.pf2.tools.
To be used with pf2eHelper.formatActivity

**Kind**: instance property of [<code>pf2eHelper</code>](#module_PF2eHelper.pf2eHelper)  
<a name="module_PF2eHelper.pf2eHelper.abbreviateSource"></a>

#### pf2eHelper.abbreviateSource(value) ⇒ <code>string</code>
Abbreviate the names of the sourcebooks a resource is from.

**Kind**: static method of [<code>pf2eHelper</code>](#module_PF2eHelper.pf2eHelper)  
**Returns**: <code>string</code> - PF2e Source abbreviation  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>string</code> | Source name |

<a name="module_PF2eHelper.pf2eHelper.strikeDamage"></a>

#### pf2eHelper.strikeDamage(strike, actor) ⇒ <code>string</code>
simple function to generate the damage of a strike

**Kind**: static method of [<code>pf2eHelper</code>](#module_PF2eHelper.pf2eHelper)  

| Param | Type | Description |
| --- | --- | --- |
| strike | <code>Object</code> | the strike object as found in actor.system.actions |
| actor | <code>Object</code> | the actor object to check for additional feats like weapon specialization |

<a name="module_PF2eHelper.pf2eHelper.damageFormula"></a>

#### pf2eHelper.damageFormula(strike, actor) ⇒ <code>string</code>
simple function to generate the damage formula of a strike

**Kind**: static method of [<code>pf2eHelper</code>](#module_PF2eHelper.pf2eHelper)  

| Param | Type | Description |
| --- | --- | --- |
| strike | <code>Object</code> | the strike object as found in actor.system.actions |
| actor | <code>Object</code> | the actor object to check for additional feats like weapon specialization |

<a name="module_PF2eHelper.pf2eHelper.formatActivity"></a>

#### pf2eHelper.formatActivity(actionType, activity, symbols) ⇒ <code>string</code>
Format the activity according to actionType and activity

**Kind**: static method of [<code>pf2eHelper</code>](#module_PF2eHelper.pf2eHelper)  
**Returns**: <code>string</code> - Activity Glyph  

| Param | Type | Description |
| --- | --- | --- |
| actionType | <code>string</code> | action type: action, free, or reaction |
| activity | <code>string</code> | the activity |
| symbols | <code>Object</code> | the symbol set to use |

<a name="module_PF2eHelper.pf2eHelper.formatAttributeBoosts"></a>

#### pf2eHelper.formatAttributeBoosts(attributes) ⇒ <code>string</code>
Format and sort attribute boosts according to their order

**Kind**: static method of [<code>pf2eHelper</code>](#module_PF2eHelper.pf2eHelper)  
**Returns**: <code>string</code> - Sorted list of attribute boosts  

| Param | Type | Description |
| --- | --- | --- |
| attributes | <code>array</code> | list of attributes |

<a name="module_PF2eHelper.pf2eHelper.formatRunes"></a>

#### pf2eHelper.formatRunes(runes) ⇒ <code>string</code>
Format runes into a string

**Kind**: static method of [<code>pf2eHelper</code>](#module_PF2eHelper.pf2eHelper)  
**Returns**: <code>string</code> - list of runes  

| Param | Type | Description |
| --- | --- | --- |
| runes | <code>Object</code> | a rune entry from the PF2e actor |

<a name="module_PF2eHelper.pf2eHelper.formatTrait"></a>

#### pf2eHelper.formatTrait(trait) ⇒ <code>string</code>
Format an individual trait according to certain rules

**Kind**: static method of [<code>pf2eHelper</code>](#module_PF2eHelper.pf2eHelper)  
**Returns**: <code>string</code> - formatted trait  

| Param | Type | Description |
| --- | --- | --- |
| trait | <code>string</code> | trait to be formatted |

<a name="module_PF2eHelper.pf2eHelper.formatSpellCastingTime"></a>

#### pf2eHelper.formatSpellCastingTime(activity, symbols) ⇒ <code>string</code>
Format Spell Casting Times

**Kind**: static method of [<code>pf2eHelper</code>](#module_PF2eHelper.pf2eHelper)  
**Returns**: <code>string</code> - Activiy Glyph  

| Param | Type | Description |
| --- | --- | --- |
| activity | <code>string</code> | the activity |
| symbols | <code>Object</code> | the symbol set to use |

<a name="module_PF2eHelper.pf2eHelper.formatTraits"></a>

#### pf2eHelper.formatTraits(traitList) ⇒ <code>string</code>
Order and format traits

**Kind**: static method of [<code>pf2eHelper</code>](#module_PF2eHelper.pf2eHelper)  
**Returns**: <code>string</code> - sorted list of traits  

| Param | Type | Description |
| --- | --- | --- |
| traitList | <code>array</code> | an array of traits to be formatted |

<a name="module_PF2eHelper.pf2eHelper.frequencyToHuman"></a>

#### pf2eHelper.frequencyToHuman(frequency) ⇒ <code>string</code>
Resolve pf2e system frequency to human

**Kind**: static method of [<code>pf2eHelper</code>](#module_PF2eHelper.pf2eHelper)  
**Returns**: <code>string</code> - human readable frequency  

| Param | Type | Description |
| --- | --- | --- |
| frequency | <code>string</code> | PF2e system frequency |

<a name="module_PF2eHelper.pf2eHelper.isPartialBoost"></a>

#### pf2eHelper.isPartialBoost(actor, attribute) ⇒ <code>boolean</code>
Return whether or not an attribute boost is partial

**Kind**: static method of [<code>pf2eHelper</code>](#module_PF2eHelper.pf2eHelper)  
**Returns**: <code>boolean</code> - whether the given attribute has a partial boost  

| Param | Type | Description |
| --- | --- | --- |
| actor | <code>\*</code> | the actor object |
| attribute | <code>\*</code> | the attribute for which to discover if there is a partial boost |

<a name="module_PF2eHelper.pf2eHelper.resolveSize"></a>

#### pf2eHelper.resolveSize(size) ⇒ <code>string</code>
Return full size name

**Kind**: static method of [<code>pf2eHelper</code>](#module_PF2eHelper.pf2eHelper)  
**Returns**: <code>string</code> - Full size name  

| Param | Type | Description |
| --- | --- | --- |
| size | <code>string</code> | the abbreviated size entry |

