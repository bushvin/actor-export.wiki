<a name="module_PF2eHelper"></a>

## PF2eHelper
PF2eHelper module

**Author**: William Leemans  
**Copyright**: William Leemans 2024  

* [PF2eHelper](#module_PF2eHelper)
    * _static_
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
                * [.runesToTraits(runes)](#module_PF2eHelper.pf2eHelper.runesToTraits) ⇒ <code>array</code>
                * [.formatRunes(runes)](#module_PF2eHelper.pf2eHelper.formatRunes) ⇒ <code>string</code>
                * [.formatTrait(trait)](#module_PF2eHelper.pf2eHelper.formatTrait) ⇒ <code>string</code>
                * [.formatSpellCastingTime(activity, symbols)](#module_PF2eHelper.pf2eHelper.formatSpellCastingTime) ⇒ <code>string</code>
                * [.formatTraits(traitList)](#module_PF2eHelper.pf2eHelper.formatTraits) ⇒ <code>string</code>
                * [.frequencyToHuman(frequency)](#module_PF2eHelper.pf2eHelper.frequencyToHuman) ⇒ <code>string</code>
                * [.getActorObject(game, actor)](#module_PF2eHelper.pf2eHelper.getActorObject) ⇒ <code>object</code>
                * [.isPartialBoost(actor, attribute)](#module_PF2eHelper.pf2eHelper.isPartialBoost) ⇒ <code>boolean</code>
                * [.resolveSize(size)](#module_PF2eHelper.pf2eHelper.resolveSize) ⇒ <code>string</code>
    * _inner_
        * [~pf2eActor](#module_PF2eHelper..pf2eActor)
            * [new pf2eActor(game, actor)](#new_module_PF2eHelper..pf2eActor_new)
            * [.name](#module_PF2eHelper..pf2eActor+name) : <code>string</code>
            * [.ownerName](#module_PF2eHelper..pf2eActor+ownerName) : <code>string</code>
            * [.traits](#module_PF2eHelper..pf2eActor+traits) : <code>array</code>
            * [.ancestry](#module_PF2eHelper..pf2eActor+ancestry) : <code>string</code>
            * [.heritage](#module_PF2eHelper..pf2eActor+heritage) : <code>string</code>
            * [.size](#module_PF2eHelper..pf2eActor+size) : <code>string</code>
            * [.background](#module_PF2eHelper..pf2eActor+background) : <code>Object</code>
            * [.class](#module_PF2eHelper..pf2eActor+class) : <code>string</code>
            * [.level](#module_PF2eHelper..pf2eActor+level) : <code>number</code> \| <code>string</code>
            * [.xp](#module_PF2eHelper..pf2eActor+xp) : <code>number</code> \| <code>string</code>
            * [.heroPoints](#module_PF2eHelper..pf2eActor+heroPoints) : <code>number</code>
            * [.attributes](#module_PF2eHelper..pf2eActor+attributes) : <code>object</code>
            * [.ac](#module_PF2eHelper..pf2eActor+ac) : <code>object</code>
            * [.hasShieldEquipped](#module_PF2eHelper..pf2eActor+hasShieldEquipped) : <code>boolean</code>
            * [.equippedShield](#module_PF2eHelper..pf2eActor+equippedShield) : <code>object</code>
            * [.defenseProficiencies](#module_PF2eHelper..pf2eActor+defenseProficiencies) : <code>object</code>
            * [.savingThrows](#module_PF2eHelper..pf2eActor+savingThrows) : <code>object</code>
            * [.hp](#module_PF2eHelper..pf2eActor+hp) : <code>object</code>
            * [.dying](#module_PF2eHelper..pf2eActor+dying) : <code>object</code>
            * [.wounded](#module_PF2eHelper..pf2eActor+wounded) : <code>object</code>
            * [.immunities](#module_PF2eHelper..pf2eActor+immunities) : <code>string</code>
            * [.resistance](#module_PF2eHelper..pf2eActor+resistance) : <code>string</code>
            * [.weaknesses](#module_PF2eHelper..pf2eActor+weaknesses) : <code>string</code>
            * [.conditions](#module_PF2eHelper..pf2eActor+conditions) : <code>string</code>
            * [.skills](#module_PF2eHelper..pf2eActor+skills) : <code>object</code>
            * [.languages](#module_PF2eHelper..pf2eActor+languages) : <code>string</code>
            * [.perception](#module_PF2eHelper..pf2eActor+perception) : <code>Object</code>
            * [.senses](#module_PF2eHelper..pf2eActor+senses) : <code>string</code>
            * [.hasArmorEquipped](#module_PF2eHelper..pf2eActor+hasArmorEquipped) : <code>boolean</code>
            * [.equippedArmor](#module_PF2eHelper..pf2eActor+equippedArmor) : <code>Object</code>
            * [.baseSpeed](#module_PF2eHelper..pf2eActor+baseSpeed) : <code>string</code>
            * [.baseMovement](#module_PF2eHelper..pf2eActor+baseMovement) : <code>object</code>
            * [.movement](#module_PF2eHelper..pf2eActor+movement) : <code>array</code>
            * [.strikes](#module_PF2eHelper..pf2eActor+strikes) : <code>array</code>
            * [.weaponProficiencies](#module_PF2eHelper..pf2eActor+weaponProficiencies) : <code>Object</code>
            * [.classDC](#module_PF2eHelper..pf2eActor+classDC) : <code>Object</code>
            * [.ancestryAndHeritageAbilities](#module_PF2eHelper..pf2eActor+ancestryAndHeritageAbilities) : <code>array</code>
            * [.ancestryFeats](#module_PF2eHelper..pf2eActor+ancestryFeats) : <code>array</code>
            * [.backgroundSkillFeats](#module_PF2eHelper..pf2eActor+backgroundSkillFeats) : <code>array</code>
            * [.skillFeats](#module_PF2eHelper..pf2eActor+skillFeats) : <code>array</code>
            * [.generalFeats](#module_PF2eHelper..pf2eActor+generalFeats) : <code>array</code>
            * [.attributeBoosts](#module_PF2eHelper..pf2eActor+attributeBoosts) : <code>array</code>
            * [.classFeats](#module_PF2eHelper..pf2eActor+classFeats) : <code>array</code>
            * [.classFeatures](#module_PF2eHelper..pf2eActor+classFeatures) : <code>array</code>
            * [.items](#module_PF2eHelper..pf2eActor+items) : <code>array</code>
            * [.heldItems](#module_PF2eHelper..pf2eActor+heldItems) : <code>array</code>
            * [.consumables](#module_PF2eHelper..pf2eActor+consumables) : <code>array</code>
            * [.wornItems](#module_PF2eHelper..pf2eActor+wornItems) : <code>array</code>
            * [.coins](#module_PF2eHelper..pf2eActor+coins) : <code>Object</code>
            * [.totalBulk](#module_PF2eHelper..pf2eActor+totalBulk) : <code>number</code>
            * [.gemsAndArtwork](#module_PF2eHelper..pf2eActor+gemsAndArtwork) : <code>array</code>
            * [.details](#module_PF2eHelper..pf2eActor+details) : <code>Object</code>
            * [.activities](#module_PF2eHelper..pf2eActor+activities) : <code>array</code>
            * [.hasArcaneTradition](#module_PF2eHelper..pf2eActor+hasArcaneTradition) : <code>boolean</code>
            * [.hasOccultTradition](#module_PF2eHelper..pf2eActor+hasOccultTradition) : <code>boolean</code>
            * [.hasPrimalTradition](#module_PF2eHelper..pf2eActor+hasPrimalTradition) : <code>boolean</code>
            * [.hasDivineTradition](#module_PF2eHelper..pf2eActor+hasDivineTradition) : <code>boolean</code>
            * [.isPreparedCaster](#module_PF2eHelper..pf2eActor+isPreparedCaster) : <code>boolean</code>
            * [.isSpontaneousCaster](#module_PF2eHelper..pf2eActor+isSpontaneousCaster) : <code>boolean</code>
            * [.spellCastingEntries](#module_PF2eHelper..pf2eActor+spellCastingEntries) : <code>array</code>
            * [.spellProficiency](#module_PF2eHelper..pf2eActor+spellProficiency) : <code>object</code>
            * [.highestSpellProficiency](#module_PF2eHelper..pf2eActor+highestSpellProficiency) : <code>Object</code>
            * [.spellSlots](#module_PF2eHelper..pf2eActor+spellSlots) : <code>array</code>
            * [.cantripRank](#module_PF2eHelper..pf2eActor+cantripRank) : <code>number</code>
            * [.focusPoints](#module_PF2eHelper..pf2eActor+focusPoints) : <code>object</code>
            * [.focusSpellRank](#module_PF2eHelper..pf2eActor+focusSpellRank) : <code>number</code>
            * [.maximumSpellRank](#module_PF2eHelper..pf2eActor+maximumSpellRank) : <code>number</code>
            * [.knownSpells](#module_PF2eHelper..pf2eActor+knownSpells) : <code>array</code>
            * [.knownFormulas](#module_PF2eHelper..pf2eActor+knownFormulas) : <code>array</code>
            * [.knownRituals](#module_PF2eHelper..pf2eActor+knownRituals) : <code>array</code>
            * [._items(containerId, level)](#module_PF2eHelper..pf2eActor+_items) ⇒ <code>array</code>
            * [._rawItem(item)](#module_PF2eHelper..pf2eActor+_rawItem) ⇒ <code>object</code>
            * [.flatItems(itemList)](#module_PF2eHelper..pf2eActor+flatItems) ⇒ <code>array</code>
            * [._calculatePrice(price)](#module_PF2eHelper..pf2eActor+_calculatePrice) ⇒ <code>array</code>
        * [~pf2eActorPropertyError](#module_PF2eHelper..pf2eActorPropertyError) ⇐ <code>Error</code>
            * [new pf2eActorPropertyError(moduleName, className, methodName, message)](#new_module_PF2eHelper..pf2eActorPropertyError_new)
        * [~pf2ePlayer](#module_PF2eHelper..pf2ePlayer) ⇐ <code>pf2eActor</code>
            * [new pf2ePlayer(game, actor)](#new_module_PF2eHelper..pf2ePlayer_new)
            * [.background](#module_PF2eHelper..pf2ePlayer+background) : <code>Object</code>
            * [.knownFormulas](#module_PF2eHelper..pf2ePlayer+knownFormulas) : <code>array</code>
        * [~pf2eNPC](#module_PF2eHelper..pf2eNPC) ⇐ <code>pf2eActor</code>
            * [new pf2eNPC(game, actor)](#new_module_PF2eHelper..pf2eNPC_new)
            * [.ac](#module_PF2eHelper..pf2eNPC+ac) : <code>object</code>
            * [.strikes](#module_PF2eHelper..pf2eNPC+strikes) : <code>array</code>
            * [.skills](#module_PF2eHelper..pf2eNPC+skills) : <code>object</code>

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
        * [.runesToTraits(runes)](#module_PF2eHelper.pf2eHelper.runesToTraits) ⇒ <code>array</code>
        * [.formatRunes(runes)](#module_PF2eHelper.pf2eHelper.formatRunes) ⇒ <code>string</code>
        * [.formatTrait(trait)](#module_PF2eHelper.pf2eHelper.formatTrait) ⇒ <code>string</code>
        * [.formatSpellCastingTime(activity, symbols)](#module_PF2eHelper.pf2eHelper.formatSpellCastingTime) ⇒ <code>string</code>
        * [.formatTraits(traitList)](#module_PF2eHelper.pf2eHelper.formatTraits) ⇒ <code>string</code>
        * [.frequencyToHuman(frequency)](#module_PF2eHelper.pf2eHelper.frequencyToHuman) ⇒ <code>string</code>
        * [.getActorObject(game, actor)](#module_PF2eHelper.pf2eHelper.getActorObject) ⇒ <code>object</code>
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

<a name="module_PF2eHelper.pf2eHelper.runesToTraits"></a>

#### pf2eHelper.runesToTraits(runes) ⇒ <code>array</code>
Format runes as traits

**Kind**: static method of [<code>pf2eHelper</code>](#module_PF2eHelper.pf2eHelper)  

| Param | Type | Description |
| --- | --- | --- |
| runes | <code>object</code> | the runes object associated with a weapon |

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

<a name="module_PF2eHelper.pf2eHelper.getActorObject"></a>

#### pf2eHelper.getActorObject(game, actor) ⇒ <code>object</code>
Determine what type of actor we're dealing with and return an object which can parse all data

**Kind**: static method of [<code>pf2eHelper</code>](#module_PF2eHelper.pf2eHelper)  

| Param | Type | Description |
| --- | --- | --- |
| game | <code>object</code> | the Foundry VTT game object |
| actor | <code>object</code> | the Foundry VTT actor object |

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

<a name="module_PF2eHelper..pf2eActor"></a>

### PF2eHelper~pf2eActor
pf2e actor abstraction base class

**Kind**: inner class of [<code>PF2eHelper</code>](#module_PF2eHelper)  

* [~pf2eActor](#module_PF2eHelper..pf2eActor)
    * [new pf2eActor(game, actor)](#new_module_PF2eHelper..pf2eActor_new)
    * [.name](#module_PF2eHelper..pf2eActor+name) : <code>string</code>
    * [.ownerName](#module_PF2eHelper..pf2eActor+ownerName) : <code>string</code>
    * [.traits](#module_PF2eHelper..pf2eActor+traits) : <code>array</code>
    * [.ancestry](#module_PF2eHelper..pf2eActor+ancestry) : <code>string</code>
    * [.heritage](#module_PF2eHelper..pf2eActor+heritage) : <code>string</code>
    * [.size](#module_PF2eHelper..pf2eActor+size) : <code>string</code>
    * [.background](#module_PF2eHelper..pf2eActor+background) : <code>Object</code>
    * [.class](#module_PF2eHelper..pf2eActor+class) : <code>string</code>
    * [.level](#module_PF2eHelper..pf2eActor+level) : <code>number</code> \| <code>string</code>
    * [.xp](#module_PF2eHelper..pf2eActor+xp) : <code>number</code> \| <code>string</code>
    * [.heroPoints](#module_PF2eHelper..pf2eActor+heroPoints) : <code>number</code>
    * [.attributes](#module_PF2eHelper..pf2eActor+attributes) : <code>object</code>
    * [.ac](#module_PF2eHelper..pf2eActor+ac) : <code>object</code>
    * [.hasShieldEquipped](#module_PF2eHelper..pf2eActor+hasShieldEquipped) : <code>boolean</code>
    * [.equippedShield](#module_PF2eHelper..pf2eActor+equippedShield) : <code>object</code>
    * [.defenseProficiencies](#module_PF2eHelper..pf2eActor+defenseProficiencies) : <code>object</code>
    * [.savingThrows](#module_PF2eHelper..pf2eActor+savingThrows) : <code>object</code>
    * [.hp](#module_PF2eHelper..pf2eActor+hp) : <code>object</code>
    * [.dying](#module_PF2eHelper..pf2eActor+dying) : <code>object</code>
    * [.wounded](#module_PF2eHelper..pf2eActor+wounded) : <code>object</code>
    * [.immunities](#module_PF2eHelper..pf2eActor+immunities) : <code>string</code>
    * [.resistance](#module_PF2eHelper..pf2eActor+resistance) : <code>string</code>
    * [.weaknesses](#module_PF2eHelper..pf2eActor+weaknesses) : <code>string</code>
    * [.conditions](#module_PF2eHelper..pf2eActor+conditions) : <code>string</code>
    * [.skills](#module_PF2eHelper..pf2eActor+skills) : <code>object</code>
    * [.languages](#module_PF2eHelper..pf2eActor+languages) : <code>string</code>
    * [.perception](#module_PF2eHelper..pf2eActor+perception) : <code>Object</code>
    * [.senses](#module_PF2eHelper..pf2eActor+senses) : <code>string</code>
    * [.hasArmorEquipped](#module_PF2eHelper..pf2eActor+hasArmorEquipped) : <code>boolean</code>
    * [.equippedArmor](#module_PF2eHelper..pf2eActor+equippedArmor) : <code>Object</code>
    * [.baseSpeed](#module_PF2eHelper..pf2eActor+baseSpeed) : <code>string</code>
    * [.baseMovement](#module_PF2eHelper..pf2eActor+baseMovement) : <code>object</code>
    * [.movement](#module_PF2eHelper..pf2eActor+movement) : <code>array</code>
    * [.strikes](#module_PF2eHelper..pf2eActor+strikes) : <code>array</code>
    * [.weaponProficiencies](#module_PF2eHelper..pf2eActor+weaponProficiencies) : <code>Object</code>
    * [.classDC](#module_PF2eHelper..pf2eActor+classDC) : <code>Object</code>
    * [.ancestryAndHeritageAbilities](#module_PF2eHelper..pf2eActor+ancestryAndHeritageAbilities) : <code>array</code>
    * [.ancestryFeats](#module_PF2eHelper..pf2eActor+ancestryFeats) : <code>array</code>
    * [.backgroundSkillFeats](#module_PF2eHelper..pf2eActor+backgroundSkillFeats) : <code>array</code>
    * [.skillFeats](#module_PF2eHelper..pf2eActor+skillFeats) : <code>array</code>
    * [.generalFeats](#module_PF2eHelper..pf2eActor+generalFeats) : <code>array</code>
    * [.attributeBoosts](#module_PF2eHelper..pf2eActor+attributeBoosts) : <code>array</code>
    * [.classFeats](#module_PF2eHelper..pf2eActor+classFeats) : <code>array</code>
    * [.classFeatures](#module_PF2eHelper..pf2eActor+classFeatures) : <code>array</code>
    * [.items](#module_PF2eHelper..pf2eActor+items) : <code>array</code>
    * [.heldItems](#module_PF2eHelper..pf2eActor+heldItems) : <code>array</code>
    * [.consumables](#module_PF2eHelper..pf2eActor+consumables) : <code>array</code>
    * [.wornItems](#module_PF2eHelper..pf2eActor+wornItems) : <code>array</code>
    * [.coins](#module_PF2eHelper..pf2eActor+coins) : <code>Object</code>
    * [.totalBulk](#module_PF2eHelper..pf2eActor+totalBulk) : <code>number</code>
    * [.gemsAndArtwork](#module_PF2eHelper..pf2eActor+gemsAndArtwork) : <code>array</code>
    * [.details](#module_PF2eHelper..pf2eActor+details) : <code>Object</code>
    * [.activities](#module_PF2eHelper..pf2eActor+activities) : <code>array</code>
    * [.hasArcaneTradition](#module_PF2eHelper..pf2eActor+hasArcaneTradition) : <code>boolean</code>
    * [.hasOccultTradition](#module_PF2eHelper..pf2eActor+hasOccultTradition) : <code>boolean</code>
    * [.hasPrimalTradition](#module_PF2eHelper..pf2eActor+hasPrimalTradition) : <code>boolean</code>
    * [.hasDivineTradition](#module_PF2eHelper..pf2eActor+hasDivineTradition) : <code>boolean</code>
    * [.isPreparedCaster](#module_PF2eHelper..pf2eActor+isPreparedCaster) : <code>boolean</code>
    * [.isSpontaneousCaster](#module_PF2eHelper..pf2eActor+isSpontaneousCaster) : <code>boolean</code>
    * [.spellCastingEntries](#module_PF2eHelper..pf2eActor+spellCastingEntries) : <code>array</code>
    * [.spellProficiency](#module_PF2eHelper..pf2eActor+spellProficiency) : <code>object</code>
    * [.highestSpellProficiency](#module_PF2eHelper..pf2eActor+highestSpellProficiency) : <code>Object</code>
    * [.spellSlots](#module_PF2eHelper..pf2eActor+spellSlots) : <code>array</code>
    * [.cantripRank](#module_PF2eHelper..pf2eActor+cantripRank) : <code>number</code>
    * [.focusPoints](#module_PF2eHelper..pf2eActor+focusPoints) : <code>object</code>
    * [.focusSpellRank](#module_PF2eHelper..pf2eActor+focusSpellRank) : <code>number</code>
    * [.maximumSpellRank](#module_PF2eHelper..pf2eActor+maximumSpellRank) : <code>number</code>
    * [.knownSpells](#module_PF2eHelper..pf2eActor+knownSpells) : <code>array</code>
    * [.knownFormulas](#module_PF2eHelper..pf2eActor+knownFormulas) : <code>array</code>
    * [.knownRituals](#module_PF2eHelper..pf2eActor+knownRituals) : <code>array</code>
    * [._items(containerId, level)](#module_PF2eHelper..pf2eActor+_items) ⇒ <code>array</code>
    * [._rawItem(item)](#module_PF2eHelper..pf2eActor+_rawItem) ⇒ <code>object</code>
    * [.flatItems(itemList)](#module_PF2eHelper..pf2eActor+flatItems) ⇒ <code>array</code>
    * [._calculatePrice(price)](#module_PF2eHelper..pf2eActor+_calculatePrice) ⇒ <code>array</code>

<a name="new_module_PF2eHelper..pf2eActor_new"></a>

#### new pf2eActor(game, actor)

| Param | Type | Description |
| --- | --- | --- |
| game | <code>Object</code> | The foundry VTT game object |
| actor | <code>Object</code> | Foundry VTT actor object |

<a name="module_PF2eHelper..pf2eActor+name"></a>

#### pf2eActor.name : <code>string</code>
actor name

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+ownerName"></a>

#### pf2eActor.ownerName : <code>string</code>
actor owner name

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+traits"></a>

#### pf2eActor.traits : <code>array</code>
actor traits

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+ancestry"></a>

#### pf2eActor.ancestry : <code>string</code>
actor ancestry

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+heritage"></a>

#### pf2eActor.heritage : <code>string</code>
actor heritage

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+size"></a>

#### pf2eActor.size : <code>string</code>
actor (small) size

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+background"></a>

#### pf2eActor.background : <code>Object</code>
actor background

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+class"></a>

#### pf2eActor.class : <code>string</code>
actor class

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+level"></a>

#### pf2eActor.level : <code>number</code> \| <code>string</code>
actor level

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+xp"></a>

#### pf2eActor.xp : <code>number</code> \| <code>string</code>
actor XPs

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+heroPoints"></a>

#### pf2eActor.heroPoints : <code>number</code>
actor hero points

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+attributes"></a>

#### pf2eActor.attributes : <code>object</code>
actor attributes

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+ac"></a>

#### pf2eActor.ac : <code>object</code>
actor ac

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+hasShieldEquipped"></a>

#### pf2eActor.hasShieldEquipped : <code>boolean</code>
actor has a shield equipped

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+equippedShield"></a>

#### pf2eActor.equippedShield : <code>object</code>
actor equipped shield

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+defenseProficiencies"></a>

#### pf2eActor.defenseProficiencies : <code>object</code>
actor defense proficiencies

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+savingThrows"></a>

#### pf2eActor.savingThrows : <code>object</code>
actor saving throws

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+hp"></a>

#### pf2eActor.hp : <code>object</code>
actor HP

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+dying"></a>

#### pf2eActor.dying : <code>object</code>
actor dying

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+wounded"></a>

#### pf2eActor.wounded : <code>object</code>
actor wounds

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+immunities"></a>

#### pf2eActor.immunities : <code>string</code>
actor immunities

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+resistance"></a>

#### pf2eActor.resistance : <code>string</code>
actor resistance

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+weaknesses"></a>

#### pf2eActor.weaknesses : <code>string</code>
actor weaknesses

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+conditions"></a>

#### pf2eActor.conditions : <code>string</code>
actor conditions

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+skills"></a>

#### pf2eActor.skills : <code>object</code>
actor skills

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+languages"></a>

#### pf2eActor.languages : <code>string</code>
actor languages

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+perception"></a>

#### pf2eActor.perception : <code>Object</code>
actor perception

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+senses"></a>

#### pf2eActor.senses : <code>string</code>
actor senses

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+hasArmorEquipped"></a>

#### pf2eActor.hasArmorEquipped : <code>boolean</code>
actor is wearing armor

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+equippedArmor"></a>

#### pf2eActor.equippedArmor : <code>Object</code>
actor armor worn

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+baseSpeed"></a>

#### pf2eActor.baseSpeed : <code>string</code>
actor base speed

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+baseMovement"></a>

#### pf2eActor.baseMovement : <code>object</code>
actor base movement

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+movement"></a>

#### pf2eActor.movement : <code>array</code>
actor list of movement

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+strikes"></a>

#### pf2eActor.strikes : <code>array</code>
actor strikes

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+weaponProficiencies"></a>

#### pf2eActor.weaponProficiencies : <code>Object</code>
actor weapon proficiencies

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+classDC"></a>

#### pf2eActor.classDC : <code>Object</code>
actor class DC

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+ancestryAndHeritageAbilities"></a>

#### pf2eActor.ancestryAndHeritageAbilities : <code>array</code>
actor ancestry and heritage abilities

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+ancestryFeats"></a>

#### pf2eActor.ancestryFeats : <code>array</code>
actor ancestry feats

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+backgroundSkillFeats"></a>

#### pf2eActor.backgroundSkillFeats : <code>array</code>
actor background skill feats

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+skillFeats"></a>

#### pf2eActor.skillFeats : <code>array</code>
actor skill feats

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+generalFeats"></a>

#### pf2eActor.generalFeats : <code>array</code>
actor general feats

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+attributeBoosts"></a>

#### pf2eActor.attributeBoosts : <code>array</code>
actor attribute boosts

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+classFeats"></a>

#### pf2eActor.classFeats : <code>array</code>
actor class feats

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+classFeatures"></a>

#### pf2eActor.classFeatures : <code>array</code>
actor class features

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+items"></a>

#### pf2eActor.items : <code>array</code>
all actor items

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+heldItems"></a>

#### pf2eActor.heldItems : <code>array</code>
actor held items

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+consumables"></a>

#### pf2eActor.consumables : <code>array</code>
actor consumables

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+wornItems"></a>

#### pf2eActor.wornItems : <code>array</code>
actor worn items

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+coins"></a>

#### pf2eActor.coins : <code>Object</code>
actor coins

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+totalBulk"></a>

#### pf2eActor.totalBulk : <code>number</code>
actor total bulk

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+gemsAndArtwork"></a>

#### pf2eActor.gemsAndArtwork : <code>array</code>
actor gems and artwork

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+details"></a>

#### pf2eActor.details : <code>Object</code>
actor details

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+activities"></a>

#### pf2eActor.activities : <code>array</code>
actor actions, free actions and reactions

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+hasArcaneTradition"></a>

#### pf2eActor.hasArcaneTradition : <code>boolean</code>
actor has spells belonging to the arcane tradition

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+hasOccultTradition"></a>

#### pf2eActor.hasOccultTradition : <code>boolean</code>
actor has spells belonging to the occult tradition

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+hasPrimalTradition"></a>

#### pf2eActor.hasPrimalTradition : <code>boolean</code>
actor has spells belonging to the primal tradition

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+hasDivineTradition"></a>

#### pf2eActor.hasDivineTradition : <code>boolean</code>
actor has spells belonging to the divine tradition

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+isPreparedCaster"></a>

#### pf2eActor.isPreparedCaster : <code>boolean</code>
actor is a prepared caster

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+isSpontaneousCaster"></a>

#### pf2eActor.isSpontaneousCaster : <code>boolean</code>
actor is a spontaneous caster

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+spellCastingEntries"></a>

#### pf2eActor.spellCastingEntries : <code>array</code>
actor spellcasting entries

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+spellProficiency"></a>

#### pf2eActor.spellProficiency : <code>object</code>
actor spell proficiency

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+highestSpellProficiency"></a>

#### pf2eActor.highestSpellProficiency : <code>Object</code>
actor's highest spellcasting proficiency

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+spellSlots"></a>

#### pf2eActor.spellSlots : <code>array</code>
actor spellslots

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+cantripRank"></a>

#### pf2eActor.cantripRank : <code>number</code>
actor cantrip rank

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+focusPoints"></a>

#### pf2eActor.focusPoints : <code>object</code>
actor focus points

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+focusSpellRank"></a>

#### pf2eActor.focusSpellRank : <code>number</code>
actor focus spell rank

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+maximumSpellRank"></a>

#### pf2eActor.maximumSpellRank : <code>number</code>
actor maximum spell rank

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+knownSpells"></a>

#### pf2eActor.knownSpells : <code>array</code>
actor known spells

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+knownFormulas"></a>

#### pf2eActor.knownFormulas : <code>array</code>
actor know formulas

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+knownRituals"></a>

#### pf2eActor.knownRituals : <code>array</code>
actor known rituals

**Kind**: instance property of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
<a name="module_PF2eHelper..pf2eActor+_items"></a>

#### pf2eActor.\_items(containerId, level) ⇒ <code>array</code>
Enumerate actor items in a container

**Kind**: instance method of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| containerId | <code>null</code> \| <code>string</code> | <code></code> | the id of the container to get the items from (null for the root) |
| level | <code>number</code> | <code>0</code> | a number indicating the level of depth the item is in |

<a name="module_PF2eHelper..pf2eActor+_rawItem"></a>

#### pf2eActor.\_rawItem(item) ⇒ <code>object</code>
parse an item into the requested format

**Kind**: instance method of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  

| Param | Type | Description |
| --- | --- | --- |
| item | <code>object</code> | the item to parse |

<a name="module_PF2eHelper..pf2eActor+flatItems"></a>

#### pf2eActor.flatItems(itemList) ⇒ <code>array</code>
return a flat list of items

**Kind**: instance method of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  

| Param | Type | Description |
| --- | --- | --- |
| itemList | <code>array</code> | list of items to parse |

<a name="module_PF2eHelper..pf2eActor+_calculatePrice"></a>

#### pf2eActor.\_calculatePrice(price) ⇒ <code>array</code>
Calculate the price based on the price object

**Kind**: instance method of [<code>pf2eActor</code>](#module_PF2eHelper..pf2eActor)  
**Returns**: <code>array</code> - an array containing all coins  

| Param | Type | Description |
| --- | --- | --- |
| price | <code>object</code> | the price object |

<a name="module_PF2eHelper..pf2eActorPropertyError"></a>

### PF2eHelper~pf2eActorPropertyError ⇐ <code>Error</code>
pf2e Actor Property Error

**Kind**: inner class of [<code>PF2eHelper</code>](#module_PF2eHelper)  
**Extends**: <code>Error</code>  
<a name="new_module_PF2eHelper..pf2eActorPropertyError_new"></a>

#### new pf2eActorPropertyError(moduleName, className, methodName, message)

| Param | Type | Description |
| --- | --- | --- |
| moduleName | <code>string</code> | the name of the module the error has occurred in |
| className | <code>string</code> | the name of the class the error has occurred in |
| methodName | <code>string</code> | the name of the method the error has occurred in |
| message | <code>string</code> | the error message |

<a name="module_PF2eHelper..pf2ePlayer"></a>

### PF2eHelper~pf2ePlayer ⇐ <code>pf2eActor</code>
pf2e player character class

**Kind**: inner class of [<code>PF2eHelper</code>](#module_PF2eHelper)  
**Extends**: <code>pf2eActor</code>  

* [~pf2ePlayer](#module_PF2eHelper..pf2ePlayer) ⇐ <code>pf2eActor</code>
    * [new pf2ePlayer(game, actor)](#new_module_PF2eHelper..pf2ePlayer_new)
    * [.background](#module_PF2eHelper..pf2ePlayer+background) : <code>Object</code>
    * [.knownFormulas](#module_PF2eHelper..pf2ePlayer+knownFormulas) : <code>array</code>

<a name="new_module_PF2eHelper..pf2ePlayer_new"></a>

#### new pf2ePlayer(game, actor)

| Param | Type | Description |
| --- | --- | --- |
| game | <code>object</code> | the Foundry VTT game object |
| actor | <code>object</code> | the Foundry VTT actor object |

<a name="module_PF2eHelper..pf2ePlayer+background"></a>

#### pf2ePlayer.background : <code>Object</code>
actor background

**Kind**: instance property of [<code>pf2ePlayer</code>](#module_PF2eHelper..pf2ePlayer)  
<a name="module_PF2eHelper..pf2ePlayer+knownFormulas"></a>

#### pf2ePlayer.knownFormulas : <code>array</code>
actor know formulas

**Kind**: instance property of [<code>pf2ePlayer</code>](#module_PF2eHelper..pf2ePlayer)  
<a name="module_PF2eHelper..pf2eNPC"></a>

### PF2eHelper~pf2eNPC ⇐ <code>pf2eActor</code>
pf2e player NPC class

**Kind**: inner class of [<code>PF2eHelper</code>](#module_PF2eHelper)  
**Extends**: <code>pf2eActor</code>  

* [~pf2eNPC](#module_PF2eHelper..pf2eNPC) ⇐ <code>pf2eActor</code>
    * [new pf2eNPC(game, actor)](#new_module_PF2eHelper..pf2eNPC_new)
    * [.ac](#module_PF2eHelper..pf2eNPC+ac) : <code>object</code>
    * [.strikes](#module_PF2eHelper..pf2eNPC+strikes) : <code>array</code>
    * [.skills](#module_PF2eHelper..pf2eNPC+skills) : <code>object</code>

<a name="new_module_PF2eHelper..pf2eNPC_new"></a>

#### new pf2eNPC(game, actor)

| Param | Type | Description |
| --- | --- | --- |
| game | <code>object</code> | the Foundry VTT game object |
| actor | <code>object</code> | the Foundry VTT actor object |

<a name="module_PF2eHelper..pf2eNPC+ac"></a>

#### pf2eNPC.ac : <code>object</code>
actor ac

**Kind**: instance property of [<code>pf2eNPC</code>](#module_PF2eHelper..pf2eNPC)  
<a name="module_PF2eHelper..pf2eNPC+strikes"></a>

#### pf2eNPC.strikes : <code>array</code>
actor strikes

**Kind**: instance property of [<code>pf2eNPC</code>](#module_PF2eHelper..pf2eNPC)  
<a name="module_PF2eHelper..pf2eNPC+skills"></a>

#### pf2eNPC.skills : <code>object</code>
actor skills

**Kind**: instance property of [<code>pf2eNPC</code>](#module_PF2eHelper..pf2eNPC)  
