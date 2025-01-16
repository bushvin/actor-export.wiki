<a name="module_SF2eHelper"></a>

## SF2eHelper
SF2eHelper module. Provides a couple of classes overriding PF2eHelper classes

**Author**: William Leemans  
**Copyright**: William Leemans 2025

This module should allow future-proof management of SF2e resources. Changes
may be made that break at some point. Be careful!  

* [SF2eHelper](#module_SF2eHelper)
    * _static_
        * [.sf2eHelper](#module_SF2eHelper.sf2eHelper) ⇐ <code>pf2eHelper</code>
            * [.getActorObject(game, actor)](#module_SF2eHelper.sf2eHelper.getActorObject) ⇒ <code>Object</code>
        * [.sf2ePlayer](#module_SF2eHelper.sf2ePlayer) ⇐ <code>pf2ePlayer</code>
            * [new exports.sf2ePlayer(game, actor)](#new_module_SF2eHelper.sf2ePlayer_new)
            * [.credits](#module_SF2eHelper.sf2ePlayer+credits) : <code>string</code>
            * [.upb](#module_SF2eHelper.sf2ePlayer+upb) : <code>string</code>
            * [.valuables](#module_SF2eHelper.sf2ePlayer+valuables) : <code>Array.&lt;Item&gt;</code>
            * [._calculatePrice(price)](#module_SF2eHelper.sf2ePlayer+_calculatePrice) ⇒ <code>array</code>
            * [._strike(rawStrike)](#module_SF2eHelper.sf2ePlayer+_strike) ⇒ <code>Object</code>
        * [.sf2eNPC](#module_SF2eHelper.sf2eNPC) ⇐ <code>pf2eNPC</code>
            * [new exports.sf2eNPC(game, actor)](#new_module_SF2eHelper.sf2eNPC_new)
            * [.credits](#module_SF2eHelper.sf2eNPC+credits) : <code>string</code>
            * [.upb](#module_SF2eHelper.sf2eNPC+upb) : <code>string</code>
            * [.valuables](#module_SF2eHelper.sf2eNPC+valuables) : <code>Array.&lt;Item&gt;</code>
            * [._calculatePrice(price)](#module_SF2eHelper.sf2eNPC+_calculatePrice) ⇒ <code>array</code>
            * [._strike(rawStrike)](#module_SF2eHelper.sf2eNPC+_strike) ⇒ <code>Object</code>
    * _inner_
        * [~_calculatePrice(price)](#module_SF2eHelper.._calculatePrice) ⇒ <code>array</code>
        * [~_strike(rawStrike, strike)](#module_SF2eHelper.._strike) ⇒ <code>Object</code>

<a name="module_SF2eHelper.sf2eHelper"></a>

### SF2eHelper.sf2eHelper ⇐ <code>pf2eHelper</code>
**Kind**: static class of [<code>SF2eHelper</code>](#module_SF2eHelper)  
**Extends**: <code>pf2eHelper</code>  
<a name="module_SF2eHelper.sf2eHelper.getActorObject"></a>

#### sf2eHelper.getActorObject(game, actor) ⇒ <code>Object</code>
Determine what type of actor we're dealing with and return an object which can parse all data

**Kind**: static method of [<code>sf2eHelper</code>](#module_SF2eHelper.sf2eHelper)  

| Param | Type | Description |
| --- | --- | --- |
| game | <code>Object</code> | the Foundry VTT game object |
| actor | <code>Object</code> | the Foundry VTT actor object |

<a name="module_SF2eHelper.sf2ePlayer"></a>

### SF2eHelper.sf2ePlayer ⇐ <code>pf2ePlayer</code>
sf2e player character class

**Kind**: static class of [<code>SF2eHelper</code>](#module_SF2eHelper)  
**Extends**: <code>pf2ePlayer</code>  

* [.sf2ePlayer](#module_SF2eHelper.sf2ePlayer) ⇐ <code>pf2ePlayer</code>
    * [new exports.sf2ePlayer(game, actor)](#new_module_SF2eHelper.sf2ePlayer_new)
    * [.credits](#module_SF2eHelper.sf2ePlayer+credits) : <code>string</code>
    * [.upb](#module_SF2eHelper.sf2ePlayer+upb) : <code>string</code>
    * [.valuables](#module_SF2eHelper.sf2ePlayer+valuables) : <code>Array.&lt;Item&gt;</code>
    * [._calculatePrice(price)](#module_SF2eHelper.sf2ePlayer+_calculatePrice) ⇒ <code>array</code>
    * [._strike(rawStrike)](#module_SF2eHelper.sf2ePlayer+_strike) ⇒ <code>Object</code>

<a name="new_module_SF2eHelper.sf2ePlayer_new"></a>

#### new exports.sf2ePlayer(game, actor)

| Param | Type | Description |
| --- | --- | --- |
| game | <code>Object</code> | the Foundry VTT game object |
| actor | <code>Object</code> | the Foundry VTT actor object |

<a name="module_SF2eHelper.sf2ePlayer+credits"></a>

#### sf2ePlayer.credits : <code>string</code>
Return the number of credits the character has

**Kind**: instance property of [<code>sf2ePlayer</code>](#module_SF2eHelper.sf2ePlayer)  
<a name="module_SF2eHelper.sf2ePlayer+upb"></a>

#### sf2ePlayer.upb : <code>string</code>
Return the number of upb the character has

**Kind**: instance property of [<code>sf2ePlayer</code>](#module_SF2eHelper.sf2ePlayer)  
<a name="module_SF2eHelper.sf2ePlayer+valuables"></a>

#### sf2ePlayer.valuables : <code>Array.&lt;Item&gt;</code>
actor valuables

**Kind**: instance property of [<code>sf2ePlayer</code>](#module_SF2eHelper.sf2ePlayer)  
<a name="module_SF2eHelper.sf2ePlayer+_calculatePrice"></a>

#### sf2ePlayer.\_calculatePrice(price) ⇒ <code>array</code>
Calculate the price based on the price object

**Kind**: instance method of [<code>sf2ePlayer</code>](#module_SF2eHelper.sf2ePlayer)  
**Returns**: <code>array</code> - an array containing all coins  

| Param | Type | Description |
| --- | --- | --- |
| price | <code>Object</code> | the price object |

<a name="module_SF2eHelper.sf2ePlayer+_strike"></a>

#### sf2ePlayer.\_strike(rawStrike) ⇒ <code>Object</code>
Return a single strike with all calculated information

**Kind**: instance method of [<code>sf2ePlayer</code>](#module_SF2eHelper.sf2ePlayer)  
**Returns**: <code>Object</code> - formatted strike  

| Param | Type |
| --- | --- |
| rawStrike | <code>Object</code> | 

<a name="module_SF2eHelper.sf2eNPC"></a>

### SF2eHelper.sf2eNPC ⇐ <code>pf2eNPC</code>
sf2e player NPC class

**Kind**: static class of [<code>SF2eHelper</code>](#module_SF2eHelper)  
**Extends**: <code>pf2eNPC</code>  

* [.sf2eNPC](#module_SF2eHelper.sf2eNPC) ⇐ <code>pf2eNPC</code>
    * [new exports.sf2eNPC(game, actor)](#new_module_SF2eHelper.sf2eNPC_new)
    * [.credits](#module_SF2eHelper.sf2eNPC+credits) : <code>string</code>
    * [.upb](#module_SF2eHelper.sf2eNPC+upb) : <code>string</code>
    * [.valuables](#module_SF2eHelper.sf2eNPC+valuables) : <code>Array.&lt;Item&gt;</code>
    * [._calculatePrice(price)](#module_SF2eHelper.sf2eNPC+_calculatePrice) ⇒ <code>array</code>
    * [._strike(rawStrike)](#module_SF2eHelper.sf2eNPC+_strike) ⇒ <code>Object</code>

<a name="new_module_SF2eHelper.sf2eNPC_new"></a>

#### new exports.sf2eNPC(game, actor)

| Param | Type | Description |
| --- | --- | --- |
| game | <code>Object</code> | the Foundry VTT game object |
| actor | <code>Object</code> | the Foundry VTT actor object |

<a name="module_SF2eHelper.sf2eNPC+credits"></a>

#### sf2eNPC.credits : <code>string</code>
Return the number of credits the character has

**Kind**: instance property of [<code>sf2eNPC</code>](#module_SF2eHelper.sf2eNPC)  
<a name="module_SF2eHelper.sf2eNPC+upb"></a>

#### sf2eNPC.upb : <code>string</code>
Return the number of upb the character has

**Kind**: instance property of [<code>sf2eNPC</code>](#module_SF2eHelper.sf2eNPC)  
<a name="module_SF2eHelper.sf2eNPC+valuables"></a>

#### sf2eNPC.valuables : <code>Array.&lt;Item&gt;</code>
actor valuables

**Kind**: instance property of [<code>sf2eNPC</code>](#module_SF2eHelper.sf2eNPC)  
<a name="module_SF2eHelper.sf2eNPC+_calculatePrice"></a>

#### sf2eNPC.\_calculatePrice(price) ⇒ <code>array</code>
Calculate the price based on the price object

**Kind**: instance method of [<code>sf2eNPC</code>](#module_SF2eHelper.sf2eNPC)  
**Returns**: <code>array</code> - an array containing all coins  

| Param | Type | Description |
| --- | --- | --- |
| price | <code>Object</code> | the price object |

<a name="module_SF2eHelper.sf2eNPC+_strike"></a>

#### sf2eNPC.\_strike(rawStrike) ⇒ <code>Object</code>
Return a single strike with all calculated information

**Kind**: instance method of [<code>sf2eNPC</code>](#module_SF2eHelper.sf2eNPC)  
**Returns**: <code>Object</code> - formatted strike  

| Param | Type |
| --- | --- |
| rawStrike | <code>Object</code> | 

<a name="module_SF2eHelper.._calculatePrice"></a>

### SF2eHelper~\_calculatePrice(price) ⇒ <code>array</code>
Calculate the price based on the price object

**Kind**: inner method of [<code>SF2eHelper</code>](#module_SF2eHelper)  
**Returns**: <code>array</code> - an array containing all coins  

| Param | Type | Description |
| --- | --- | --- |
| price | <code>Object</code> | the price object |

<a name="module_SF2eHelper.._strike"></a>

### SF2eHelper~\_strike(rawStrike, strike) ⇒ <code>Object</code>
Return a single strike with all calculated information

**Kind**: inner method of [<code>SF2eHelper</code>](#module_SF2eHelper)  
**Returns**: <code>Object</code> - formatted strike  

| Param | Type |
| --- | --- |
| rawStrike | <code>Object</code> | 
| strike | <code>Object</code> | 

