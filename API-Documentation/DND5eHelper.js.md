<a name="module_DND5eHelper"></a>

## DND5eHelper
DND5eHelper module

**Author**: William Leemans  
**Copyright**: William Leemans 2024  

* [DND5eHelper](#module_DND5eHelper)
    * _static_
        * [.dnd5eHelper](#module_DND5eHelper.dnd5eHelper) ⇐ <code>genericHelper</code>
            * [.getActorObject(game, actor)](#module_DND5eHelper.dnd5eHelper.getActorObject) ⇒ <code>Object</code>
    * _inner_
        * [~dnd5eActor](#module_DND5eHelper..dnd5eActor)
            * [new dnd5eActor(game, actor)](#new_module_DND5eHelper..dnd5eActor_new)
            * [.abilities](#module_DND5eHelper..dnd5eActor+abilities) : <code>Object</code>
            * [.ac](#module_DND5eHelper..dnd5eActor+ac) : <code>Object</code>
            * [.actions](#module_DND5eHelper..dnd5eActor+actions) : <code>array</code>
            * [.alignment](#module_DND5eHelper..dnd5eActor+alignment) : <code>string</code>
            * [.armorProficiencies](#module_DND5eHelper..dnd5eActor+armorProficiencies) : <code>array</code>
            * [.attacks](#module_DND5eHelper..dnd5eActor+attacks) : <code>array</code>
            * [.background](#module_DND5eHelper..dnd5eActor+background) : <code>Object</code>
            * [.classLevels](#module_DND5eHelper..dnd5eActor+classLevels) : <code>Array</code>
            * [.coins](#module_DND5eHelper..dnd5eActor+coins) : <code>Object</code>
            * [.deathSave](#module_DND5eHelper..dnd5eActor+deathSave) : <code>Object</code>
            * [.details](#module_DND5eHelper..dnd5eActor+details) : <code>Object</code>
            * [.equipment](#module_DND5eHelper..dnd5eActor+equipment) : <code>array</code>
            * [.features](#module_DND5eHelper..dnd5eActor+features) : <code>array</code>
            * [.hasInspiration](#module_DND5eHelper..dnd5eActor+hasInspiration)
            * [.hd](#module_DND5eHelper..dnd5eActor+hd) : <code>number</code>
            * [.hp](#module_DND5eHelper..dnd5eActor+hp) : <code>Object</code>
            * [.initiative](#module_DND5eHelper..dnd5eActor+initiative) : <code>Object</code>
            * [.knownSpells](#module_DND5eHelper..dnd5eActor+knownSpells) : <code>array</code>
            * [.languages](#module_DND5eHelper..dnd5eActor+languages) : <code>array</code>
            * [.movement](#module_DND5eHelper..dnd5eActor+movement) : <code>array</code>
            * [.name](#module_DND5eHelper..dnd5eActor+name) : <code>string</code>
            * [.ownerName](#module_DND5eHelper..dnd5eActor+ownerName) : <code>string</code>
            * [.proficiencyBonus](#module_DND5eHelper..dnd5eActor+proficiencyBonus) : <code>number</code>
            * [.race](#module_DND5eHelper..dnd5eActor+race) : <code>Object</code>
            * [.skills](#module_DND5eHelper..dnd5eActor+skills) : <code>Object</code>
            * [.spellAttackBonus](#module_DND5eHelper..dnd5eActor+spellAttackBonus) : <code>number</code>
            * [.spellCastingAbility](#module_DND5eHelper..dnd5eActor+spellCastingAbility) : <code>string</code>
            * [.spellSaveDC](#module_DND5eHelper..dnd5eActor+spellSaveDC) : <code>number</code>
            * [.spellSlots](#module_DND5eHelper..dnd5eActor+spellSlots) : <code>array</code>
            * [.toolProficiencies](#module_DND5eHelper..dnd5eActor+toolProficiencies) : <code>array</code>
            * [.traits](#module_DND5eHelper..dnd5eActor+traits) : <code>array</code>
            * [.weaponProficiencies](#module_DND5eHelper..dnd5eActor+weaponProficiencies) : <code>array</code>
            * [.xp](#module_DND5eHelper..dnd5eActor+xp)
            * [.removeSecrets(html)](#module_DND5eHelper..dnd5eActor+removeSecrets) ⇒ <code>string</code>
        * [~dnd5eActorPropertyError](#module_DND5eHelper..dnd5eActorPropertyError) ⇐ <code>Error</code>
            * [new dnd5eActorPropertyError(moduleName, className, methodName, message)](#new_module_DND5eHelper..dnd5eActorPropertyError_new)
        * [~dnd5ePlayer](#module_DND5eHelper..dnd5ePlayer) ⇐ <code>dnd5eActor</code>
            * [new dnd5ePlayer(game, actor)](#new_module_DND5eHelper..dnd5ePlayer_new)
            * [.armorProficiencies](#module_DND5eHelper..dnd5ePlayer+armorProficiencies) : <code>array</code>
            * [.background](#module_DND5eHelper..dnd5ePlayer+background) : <code>Object</code>
            * [.race](#module_DND5eHelper..dnd5ePlayer+race) : <code>Object</code>
            * [.weaponProficiencies](#module_DND5eHelper..dnd5ePlayer+weaponProficiencies) : <code>array</code>
        * [~dnd5eNPC](#module_DND5eHelper..dnd5eNPC) ⇐ <code>dnd5eActor</code>
            * [new dnd5eNPC(game, actor)](#new_module_DND5eHelper..dnd5eNPC_new)

<a name="module_DND5eHelper.dnd5eHelper"></a>

### DND5eHelper.dnd5eHelper ⇐ <code>genericHelper</code>
**Kind**: static class of [<code>DND5eHelper</code>](#module_DND5eHelper)  
**Extends**: <code>genericHelper</code>  
<a name="module_DND5eHelper.dnd5eHelper.getActorObject"></a>

#### dnd5eHelper.getActorObject(game, actor) ⇒ <code>Object</code>
Determine what type of actor we're dealing with and return an object which can parse all data

**Kind**: static method of [<code>dnd5eHelper</code>](#module_DND5eHelper.dnd5eHelper)  

| Param | Type | Description |
| --- | --- | --- |
| game | <code>Object</code> | the Foundry VTT game object |
| actor | <code>Object</code> | the Foundry VTT actor object |

<a name="module_DND5eHelper..dnd5eActor"></a>

### DND5eHelper~dnd5eActor
D&D 5e actor abstraction base class

**Kind**: inner class of [<code>DND5eHelper</code>](#module_DND5eHelper)  

* [~dnd5eActor](#module_DND5eHelper..dnd5eActor)
    * [new dnd5eActor(game, actor)](#new_module_DND5eHelper..dnd5eActor_new)
    * [.abilities](#module_DND5eHelper..dnd5eActor+abilities) : <code>Object</code>
    * [.ac](#module_DND5eHelper..dnd5eActor+ac) : <code>Object</code>
    * [.actions](#module_DND5eHelper..dnd5eActor+actions) : <code>array</code>
    * [.alignment](#module_DND5eHelper..dnd5eActor+alignment) : <code>string</code>
    * [.armorProficiencies](#module_DND5eHelper..dnd5eActor+armorProficiencies) : <code>array</code>
    * [.attacks](#module_DND5eHelper..dnd5eActor+attacks) : <code>array</code>
    * [.background](#module_DND5eHelper..dnd5eActor+background) : <code>Object</code>
    * [.classLevels](#module_DND5eHelper..dnd5eActor+classLevels) : <code>Array</code>
    * [.coins](#module_DND5eHelper..dnd5eActor+coins) : <code>Object</code>
    * [.deathSave](#module_DND5eHelper..dnd5eActor+deathSave) : <code>Object</code>
    * [.details](#module_DND5eHelper..dnd5eActor+details) : <code>Object</code>
    * [.equipment](#module_DND5eHelper..dnd5eActor+equipment) : <code>array</code>
    * [.features](#module_DND5eHelper..dnd5eActor+features) : <code>array</code>
    * [.hasInspiration](#module_DND5eHelper..dnd5eActor+hasInspiration)
    * [.hd](#module_DND5eHelper..dnd5eActor+hd) : <code>number</code>
    * [.hp](#module_DND5eHelper..dnd5eActor+hp) : <code>Object</code>
    * [.initiative](#module_DND5eHelper..dnd5eActor+initiative) : <code>Object</code>
    * [.knownSpells](#module_DND5eHelper..dnd5eActor+knownSpells) : <code>array</code>
    * [.languages](#module_DND5eHelper..dnd5eActor+languages) : <code>array</code>
    * [.movement](#module_DND5eHelper..dnd5eActor+movement) : <code>array</code>
    * [.name](#module_DND5eHelper..dnd5eActor+name) : <code>string</code>
    * [.ownerName](#module_DND5eHelper..dnd5eActor+ownerName) : <code>string</code>
    * [.proficiencyBonus](#module_DND5eHelper..dnd5eActor+proficiencyBonus) : <code>number</code>
    * [.race](#module_DND5eHelper..dnd5eActor+race) : <code>Object</code>
    * [.skills](#module_DND5eHelper..dnd5eActor+skills) : <code>Object</code>
    * [.spellAttackBonus](#module_DND5eHelper..dnd5eActor+spellAttackBonus) : <code>number</code>
    * [.spellCastingAbility](#module_DND5eHelper..dnd5eActor+spellCastingAbility) : <code>string</code>
    * [.spellSaveDC](#module_DND5eHelper..dnd5eActor+spellSaveDC) : <code>number</code>
    * [.spellSlots](#module_DND5eHelper..dnd5eActor+spellSlots) : <code>array</code>
    * [.toolProficiencies](#module_DND5eHelper..dnd5eActor+toolProficiencies) : <code>array</code>
    * [.traits](#module_DND5eHelper..dnd5eActor+traits) : <code>array</code>
    * [.weaponProficiencies](#module_DND5eHelper..dnd5eActor+weaponProficiencies) : <code>array</code>
    * [.xp](#module_DND5eHelper..dnd5eActor+xp)
    * [.removeSecrets(html)](#module_DND5eHelper..dnd5eActor+removeSecrets) ⇒ <code>string</code>

<a name="new_module_DND5eHelper..dnd5eActor_new"></a>

#### new dnd5eActor(game, actor)

| Param | Type | Description |
| --- | --- | --- |
| game | <code>Object</code> | The foundry VTT game object |
| actor | <code>Object</code> | Foundry VTT actor object |

<a name="module_DND5eHelper..dnd5eActor+abilities"></a>

#### dnd5eActor.abilities : <code>Object</code>
get the actor's abilities

**Kind**: instance property of [<code>dnd5eActor</code>](#module_DND5eHelper..dnd5eActor)  
<a name="module_DND5eHelper..dnd5eActor+ac"></a>

#### dnd5eActor.ac : <code>Object</code>
get the actor's ac

**Kind**: instance property of [<code>dnd5eActor</code>](#module_DND5eHelper..dnd5eActor)  
<a name="module_DND5eHelper..dnd5eActor+actions"></a>

#### dnd5eActor.actions : <code>array</code>
get the actor's actions

**Kind**: instance property of [<code>dnd5eActor</code>](#module_DND5eHelper..dnd5eActor)  
<a name="module_DND5eHelper..dnd5eActor+alignment"></a>

#### dnd5eActor.alignment : <code>string</code>
get the actor's alignment

**Kind**: instance property of [<code>dnd5eActor</code>](#module_DND5eHelper..dnd5eActor)  
<a name="module_DND5eHelper..dnd5eActor+armorProficiencies"></a>

#### dnd5eActor.armorProficiencies : <code>array</code>
get the actor's armor proficiencies

**Kind**: instance property of [<code>dnd5eActor</code>](#module_DND5eHelper..dnd5eActor)  
<a name="module_DND5eHelper..dnd5eActor+attacks"></a>

#### dnd5eActor.attacks : <code>array</code>
get the actor's attacks

**Kind**: instance property of [<code>dnd5eActor</code>](#module_DND5eHelper..dnd5eActor)  
<a name="module_DND5eHelper..dnd5eActor+background"></a>

#### dnd5eActor.background : <code>Object</code>
get the actor's background

**Kind**: instance property of [<code>dnd5eActor</code>](#module_DND5eHelper..dnd5eActor)  
<a name="module_DND5eHelper..dnd5eActor+classLevels"></a>

#### dnd5eActor.classLevels : <code>Array</code>
get the actor class list as an array

**Kind**: instance property of [<code>dnd5eActor</code>](#module_DND5eHelper..dnd5eActor)  
<a name="module_DND5eHelper..dnd5eActor+coins"></a>

#### dnd5eActor.coins : <code>Object</code>
get the actor's coins

**Kind**: instance property of [<code>dnd5eActor</code>](#module_DND5eHelper..dnd5eActor)  
<a name="module_DND5eHelper..dnd5eActor+deathSave"></a>

#### dnd5eActor.deathSave : <code>Object</code>
get the actor's death saves

**Kind**: instance property of [<code>dnd5eActor</code>](#module_DND5eHelper..dnd5eActor)  
<a name="module_DND5eHelper..dnd5eActor+details"></a>

#### dnd5eActor.details : <code>Object</code>
get the actor's character details

**Kind**: instance property of [<code>dnd5eActor</code>](#module_DND5eHelper..dnd5eActor)  
<a name="module_DND5eHelper..dnd5eActor+equipment"></a>

#### dnd5eActor.equipment : <code>array</code>
get the actor's equipment

**Kind**: instance property of [<code>dnd5eActor</code>](#module_DND5eHelper..dnd5eActor)  
<a name="module_DND5eHelper..dnd5eActor+features"></a>

#### dnd5eActor.features : <code>array</code>
get the actor's features

**Kind**: instance property of [<code>dnd5eActor</code>](#module_DND5eHelper..dnd5eActor)  
<a name="module_DND5eHelper..dnd5eActor+hasInspiration"></a>

#### dnd5eActor.hasInspiration
get whether the actor has inspiration

**Kind**: instance property of [<code>dnd5eActor</code>](#module_DND5eHelper..dnd5eActor)  
<a name="module_DND5eHelper..dnd5eActor+hd"></a>

#### dnd5eActor.hd : <code>number</code>
return the actor's hit dice

**Kind**: instance property of [<code>dnd5eActor</code>](#module_DND5eHelper..dnd5eActor)  
<a name="module_DND5eHelper..dnd5eActor+hp"></a>

#### dnd5eActor.hp : <code>Object</code>
get the actor's hitpoints

**Kind**: instance property of [<code>dnd5eActor</code>](#module_DND5eHelper..dnd5eActor)  
<a name="module_DND5eHelper..dnd5eActor+initiative"></a>

#### dnd5eActor.initiative : <code>Object</code>
get the actor's initiative

**Kind**: instance property of [<code>dnd5eActor</code>](#module_DND5eHelper..dnd5eActor)  
<a name="module_DND5eHelper..dnd5eActor+knownSpells"></a>

#### dnd5eActor.knownSpells : <code>array</code>
get the actor's known spells

**Kind**: instance property of [<code>dnd5eActor</code>](#module_DND5eHelper..dnd5eActor)  
<a name="module_DND5eHelper..dnd5eActor+languages"></a>

#### dnd5eActor.languages : <code>array</code>
get the actor's languages

**Kind**: instance property of [<code>dnd5eActor</code>](#module_DND5eHelper..dnd5eActor)  
<a name="module_DND5eHelper..dnd5eActor+movement"></a>

#### dnd5eActor.movement : <code>array</code>
get the actor's movement types

**Kind**: instance property of [<code>dnd5eActor</code>](#module_DND5eHelper..dnd5eActor)  
<a name="module_DND5eHelper..dnd5eActor+name"></a>

#### dnd5eActor.name : <code>string</code>
get the actor name

**Kind**: instance property of [<code>dnd5eActor</code>](#module_DND5eHelper..dnd5eActor)  
<a name="module_DND5eHelper..dnd5eActor+ownerName"></a>

#### dnd5eActor.ownerName : <code>string</code>
get the actor owner name

**Kind**: instance property of [<code>dnd5eActor</code>](#module_DND5eHelper..dnd5eActor)  
<a name="module_DND5eHelper..dnd5eActor+proficiencyBonus"></a>

#### dnd5eActor.proficiencyBonus : <code>number</code>
get actor's base proficiency bonus

**Kind**: instance property of [<code>dnd5eActor</code>](#module_DND5eHelper..dnd5eActor)  
<a name="module_DND5eHelper..dnd5eActor+race"></a>

#### dnd5eActor.race : <code>Object</code>
get the actor's race

**Kind**: instance property of [<code>dnd5eActor</code>](#module_DND5eHelper..dnd5eActor)  
<a name="module_DND5eHelper..dnd5eActor+skills"></a>

#### dnd5eActor.skills : <code>Object</code>
get the actor's skills

**Kind**: instance property of [<code>dnd5eActor</code>](#module_DND5eHelper..dnd5eActor)  
<a name="module_DND5eHelper..dnd5eActor+spellAttackBonus"></a>

#### dnd5eActor.spellAttackBonus : <code>number</code>
get the actor's spell attack bonus

**Kind**: instance property of [<code>dnd5eActor</code>](#module_DND5eHelper..dnd5eActor)  
<a name="module_DND5eHelper..dnd5eActor+spellCastingAbility"></a>

#### dnd5eActor.spellCastingAbility : <code>string</code>
get the actor's spell casting ability

**Kind**: instance property of [<code>dnd5eActor</code>](#module_DND5eHelper..dnd5eActor)  
<a name="module_DND5eHelper..dnd5eActor+spellSaveDC"></a>

#### dnd5eActor.spellSaveDC : <code>number</code>
get the actor's spell save DC

**Kind**: instance property of [<code>dnd5eActor</code>](#module_DND5eHelper..dnd5eActor)  
<a name="module_DND5eHelper..dnd5eActor+spellSlots"></a>

#### dnd5eActor.spellSlots : <code>array</code>
get the actor's spell slots

**Kind**: instance property of [<code>dnd5eActor</code>](#module_DND5eHelper..dnd5eActor)  
<a name="module_DND5eHelper..dnd5eActor+toolProficiencies"></a>

#### dnd5eActor.toolProficiencies : <code>array</code>
get the actor's tool proficiencies

**Kind**: instance property of [<code>dnd5eActor</code>](#module_DND5eHelper..dnd5eActor)  
<a name="module_DND5eHelper..dnd5eActor+traits"></a>

#### dnd5eActor.traits : <code>array</code>
get the actor's traits

**Kind**: instance property of [<code>dnd5eActor</code>](#module_DND5eHelper..dnd5eActor)  
<a name="module_DND5eHelper..dnd5eActor+weaponProficiencies"></a>

#### dnd5eActor.weaponProficiencies : <code>array</code>
get the actor's weapon proficiencies

**Kind**: instance property of [<code>dnd5eActor</code>](#module_DND5eHelper..dnd5eActor)  
<a name="module_DND5eHelper..dnd5eActor+xp"></a>

#### dnd5eActor.xp
get the actor's XP count

**Kind**: instance property of [<code>dnd5eActor</code>](#module_DND5eHelper..dnd5eActor)  
<a name="module_DND5eHelper..dnd5eActor+removeSecrets"></a>

#### dnd5eActor.removeSecrets(html) ⇒ <code>string</code>
Remove secrets from the given html

**Kind**: instance method of [<code>dnd5eActor</code>](#module_DND5eHelper..dnd5eActor)  

| Param | Type | Description |
| --- | --- | --- |
| html | <code>string</code> | the html to be stripped of secrets |

<a name="module_DND5eHelper..dnd5eActorPropertyError"></a>

### DND5eHelper~dnd5eActorPropertyError ⇐ <code>Error</code>
DND 5e Property Error class

**Kind**: inner class of [<code>DND5eHelper</code>](#module_DND5eHelper)  
**Extends**: <code>Error</code>  
<a name="new_module_DND5eHelper..dnd5eActorPropertyError_new"></a>

#### new dnd5eActorPropertyError(moduleName, className, methodName, message)

| Param | Type | Description |
| --- | --- | --- |
| moduleName | <code>string</code> | the name of the module the error has occurred in |
| className | <code>string</code> | the name of the class the error has occurred in |
| methodName | <code>string</code> | the name of the method the error has occurred in |
| message | <code>string</code> | the error message |

<a name="module_DND5eHelper..dnd5ePlayer"></a>

### DND5eHelper~dnd5ePlayer ⇐ <code>dnd5eActor</code>
dnd5e player character abstraction class

**Kind**: inner class of [<code>DND5eHelper</code>](#module_DND5eHelper)  
**Extends**: <code>dnd5eActor</code>  

* [~dnd5ePlayer](#module_DND5eHelper..dnd5ePlayer) ⇐ <code>dnd5eActor</code>
    * [new dnd5ePlayer(game, actor)](#new_module_DND5eHelper..dnd5ePlayer_new)
    * [.armorProficiencies](#module_DND5eHelper..dnd5ePlayer+armorProficiencies) : <code>array</code>
    * [.background](#module_DND5eHelper..dnd5ePlayer+background) : <code>Object</code>
    * [.race](#module_DND5eHelper..dnd5ePlayer+race) : <code>Object</code>
    * [.weaponProficiencies](#module_DND5eHelper..dnd5ePlayer+weaponProficiencies) : <code>array</code>

<a name="new_module_DND5eHelper..dnd5ePlayer_new"></a>

#### new dnd5ePlayer(game, actor)

| Param | Type | Description |
| --- | --- | --- |
| game | <code>Object</code> | The foundry VTT game object |
| actor | <code>Object</code> | Foundry VTT actor object |

<a name="module_DND5eHelper..dnd5ePlayer+armorProficiencies"></a>

#### dnd5ePlayer.armorProficiencies : <code>array</code>
get the player's armor proficiencies

**Kind**: instance property of [<code>dnd5ePlayer</code>](#module_DND5eHelper..dnd5ePlayer)  
<a name="module_DND5eHelper..dnd5ePlayer+background"></a>

#### dnd5ePlayer.background : <code>Object</code>
get the player's background

**Kind**: instance property of [<code>dnd5ePlayer</code>](#module_DND5eHelper..dnd5ePlayer)  
<a name="module_DND5eHelper..dnd5ePlayer+race"></a>

#### dnd5ePlayer.race : <code>Object</code>
get the player's race

**Kind**: instance property of [<code>dnd5ePlayer</code>](#module_DND5eHelper..dnd5ePlayer)  
<a name="module_DND5eHelper..dnd5ePlayer+weaponProficiencies"></a>

#### dnd5ePlayer.weaponProficiencies : <code>array</code>
get the player's weapon proficiencies

**Kind**: instance property of [<code>dnd5ePlayer</code>](#module_DND5eHelper..dnd5ePlayer)  
<a name="module_DND5eHelper..dnd5eNPC"></a>

### DND5eHelper~dnd5eNPC ⇐ <code>dnd5eActor</code>
dnd5e non player character abstraction class

**Kind**: inner class of [<code>DND5eHelper</code>](#module_DND5eHelper)  
**Extends**: <code>dnd5eActor</code>  
<a name="new_module_DND5eHelper..dnd5eNPC_new"></a>

#### new dnd5eNPC(game, actor)

| Param | Type | Description |
| --- | --- | --- |
| game | <code>Object</code> | The foundry VTT game object |
| actor | <code>Object</code> | Foundry VTT actor object |

