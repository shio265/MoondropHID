# Moondrop HID

[![jsDelivr](https://data.jsdelivr.com/v1/package/gh/shio265/MoondropHID/badge)](https://www.jsdelivr.com/package/gh/shio265/MoondropHID)

A JavaScript/TypeScript library for connecting to, reading, and writing Moondrop DAC configurations via WebHID.
Runs in browsers that support WebHID.

## Supported devices

| Name | Protocol | Status |
| --- | --- | --- |
| Old Fashioned | Legacy | Supported |
| Rays | Native | Supported |
| Marigold | Native | Supported |
| MOONDROP Marigold | Native | Supported |
| FreeDSP Pro | Native | Supported |
| MOONRIVER 3 | Native | Supported |
| FreeDSP Mini | Native | Supported |
| FreeDSP | Conexant | Supported |
| DAWN PRO2 | Native | Supported |
| Echo A | Native | Supported |
| ECHO-B | Conexant | Supported |
| AG Rays | Native | Supported |
| DHA15 | Native | Supported |
| Deco Audio System | Native | Supported |
| INN Deco75-DH Audio | Native | Supported |
| ddHiFi DSP IEM - Memory | Native | Supported |
| MD-QT-042 | WalkPlay | Experimental |
| MOONDROP HiFi with PD | WalkPlay | Experimental |
| DAWN PRO 2 | WalkPlay | Supported |
| CDSP | KTMicro | Supported |
| Chu2 DSP | KTMicro | Supported |

## Setup

### GitHub Packages

Add the following to your application's `.npmrc`:

```ini
@shio265:registry=https://npm.pkg.github.com
//npm.pkg.github.com/:_authToken=${GITHUB_PACKAGES_TOKEN}
```

Set a GitHub **classic** PAT with the `read:packages` permission in the
`GITHUB_PACKAGES_TOKEN` environment variable, then install the package:

```sh
bun add @shio265/moondrop-hid
```

Import it in your application:

```js
import { createClient } from '@shio265/moondrop-hid';
```

### jsDelivr

```js
import { createClient } from 'https://cdn.jsdelivr.net/gh/shio265/MoondropHID@0.1.0/src/index.js';
```

Replace it with another release version if needed.
[Browse the CDN files](https://www.jsdelivr.com/package/gh/shio265/MoondropHID).

## Usage

Both methods use the same client API. Add these buttons to your page:

```html
<button id="connect">Connect and read configuration</button>
<button id="save">Write EQ</button>
<button id="disconnect">Disconnect</button>
```

Add the following JavaScript after your chosen import. For jsDelivr, put the
import and this code in a `<script type="module">` after the buttons.

```js
const dac = createClient();

document.querySelector('#connect').onclick = async () => {
  try {
    const device = await dac.connect();
    if (!device) return; // The user canceled device selection

    console.log('Device:', device.model);
    if (device.capabilities.supportsRead) {
      console.log(await dac.readConfig());
    }
  } catch (error) {
    console.error(error);
  }
};

document.querySelector('#save').onclick = async () => {
  try {
    const result = await dac.writeConfig({
      filters: [{ type: 'PK', freq: 1000, gain: -3, q: 1 }],
      globalGain: 0
    });
    console.log(result);
  } catch (error) {
    console.error(error);
  }
};

document.querySelector('#disconnect').onclick = () =>
  dac.disconnect().catch(console.error);
```

## Development and release

Bun 1.4.3 or later is required. The library is built with [Bunup](https://bunup.dev/):

```sh
bun install --frozen-lockfile
bun run check
bun pm pack
```
