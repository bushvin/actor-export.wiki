# Custom Providers

Custom providers are simple to create if you know the lay of the land, that is how the `actor-export` libraries work and how the Foundry VTT `actor` object is defined.

## imports

For starters, you need to import any and all JavaScript modules you want to use. These  need to include the full path to the JavaScript files, due to how [dynamic imports](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/import) work in JavaScript.

`actor-export` will provide your code as an [Encoded URI Component](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/encodeURIComponent). Because of this, there is no base working URI.

Any Provider class you write **must** extend the `baseProvider` class. This is validated when executed.

### Existing Provider class

If you wish to reuse code for your custom provider, these are the (currently) available Provider modules:

#### PDF Provider class

```JavaScript
// Get the PDF Provider
import { pdfProvider } from 'https://<hostname of your instance>/modules/actor-export/scripts/lib/providers/PDFProvider.js';
```

#### Scribe Provider classes
```JavaScript
// Get the Scribe Provider
import { scribeProvider } from 'https://<hostname of your instance>/modules/actor-export/scripts/lib/providers/ScribeProvider.js';
```

## JavaScript code

After the imports you need to add the JavaScript code which will perform all the heavy lifting. If you are using the built-in providers, please check the relevant modules (files) for documentation of how to use the `classes` and `functions`.
Certain Foundry VTT objects are available for you:

- `game` object
- `actor` object

```JavaScript
const mapper = pdfProvider(actor);
/* or */
const mapper = scribeProvider(actor);

/* Add code here
```

## exports

At the end of your `module`, you need to export the Provider object so it can be interpreted by `actor-export`:

```javascript
export { mapper };
```

## Examples

## Export an actor's PF2e spell list

```JavaScript
// import the relevant modules and objects
import { scribeProvider } from 'https://<hostname of your instance>/modules/actor-export/scripts/lib/providers/ScribeProvider.js';
import { pf2eHelper } from 'https://<hostname of your instance>/modules/actor-export/scripts/lib/helpers/PF2eHelper.js';

// Create the Provider object
const mapper = new scribeProvider(actor);
/* by default there is no destination filename, as it is supposed to be
 * in the sheet.json file, which accompanies regular provider definitions
 * overriding destinationFileName and sourceFileURI is REQUIRED!
 * in the case of scribeProvider
 */
mapper.destinationFileName = 'spellist.scribe';
mapper.sourceFileURI = 'spellist.scribe';

/* Do the heaving lifing */
const spells = actor.items
    .filter((i) => i.type === 'spell')
    .sort((a, b) => (a.name < b.name ? -1 : a.name > b.name ? 1 : 0));

const headerCells = ['Spell', 'actions', 'Defense', 'rank', 'range', 'AofE'];
const spellTable = new scribeProvider.class.scribeTableEntry('Spell List', headerCells);
actor.items
    .filter((i) => i.type === 'spell')
    .sort((a, b) => (a.name < b.name ? -1 : a.name > b.name ? 1 : 0))
    .forEach((el) => {
    const activity = pf2eHelper.formatSpellCastingTime(el.system.time.value, pf2eHelper.scribeActivityGlyphs);
    let defense = '';
    if (el.system.defense?.passive !== undefined) {
        defense = el.system.defense.passive.statistic;
    } else if (el.system.defense?.save !== undefined) {
        defense =
            (el.system.defense.save.basic ? 'Basic ' : '') + pf2eHelper.capitalize(el.system.defense.save.statistic);
    }
    const spellType = el.isCantrip ? 'Cantrip' : el.isFocusSpell ? 'Focus' : 'Spell';
    const rank = `${spellType} ${el.rank}`;
    const range = el.system.range?.value || '';
    let AofE = '';
    if (el.system.area !== null) {
        AofE = `${el.system.area.value}ft ${el.system.area.type}`;
    } else {
        AofE = el.system.target?.value || '';
    }
    spellTable.addContentRow([el.name, activity, defense, rank, range, AofE]);
});

mapper.scribe(mapper.destinationFileName, spellTable.scribify());

// Export the mapper object
export { mapper };

```
