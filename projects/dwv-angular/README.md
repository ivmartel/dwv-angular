# dwv-angular

Medical viewer [Angular](https://angular.dev/) component using [DWV](https://github.com/ivmartel/dwv) (DICOM Web Viewer).

All coding/implementation contributions and comments are welcome.

dwv-angular is not certified for diagnostic use. Released under GNU GPL-3.0 license (see [license.txt](https://github.com/ivmartel/dwv-angular/blob/main/license.txt)).

## Setup

Install the package (`dwv` comes as a dependency) and Angular Material:

```sh
yarn add @ivmartel/dwv-angular @angular/material @angular/cdk
```

Then, in the application:

1. **Serve the dwv web workers**: they decode compressed data (JPEG, JPEG 2000, RLE) and must be available in the `assets/workers` folder (relative to the calling html). With the Angular CLI, add to the build `assets` in `angular.json`:

   ```json
   {
     "glob": "**/*",
     "input": "node_modules/dwv/dist/assets",
     "output": "/assets"
   }
   ```

2. **Include an Angular Material theme**: the components use the Material 3 system tokens (`--mat-sys-*`). Also set a body font, the overlays and legend use the inherited one. For example in the global `styles.scss`:

   ```scss
   @use '@angular/material' as mat;

   html {
     color-scheme: light dark;
     @include mat.theme((
       color: mat.$azure-palette
     ));
   }

   body {
     font-family: sans-serif;
   }
   ```

3. **Load the Material Icons font**, for example in `index.html`:

   ```html
   <link href="https://fonts.googleapis.com/icon?family=Material+Icons" rel="stylesheet">
   ```

4. **Import the component** (standalone) and use it in a template:

   ```ts
   import { DwvViewerComponent } from '@ivmartel/dwv-angular';

   @Component({
     selector: 'app-root',
     imports: [DwvViewerComponent],
     template: '<dwv-viewer></dwv-viewer>'
   })
   export class AppComponent {}
   ```

5. **Raise the bundle budget**: dwv makes the initial bundle about 1.7 MB, above the 1 MB error budget of a new Angular CLI application, which fails the production build. Raise the `initial` budget of the production configuration in `angular.json`, for example:

   ```json
   {
     "type": "initial",
     "maximumWarning": "2MB",
     "maximumError": "3MB"
   }
   ```

The build warns that some dwv dependencies (`jszip`, `magic-wand-tool`) are not ESM. The warning is harmless; it can be silenced by listing them in the build `allowedCommonJsDependencies` option.

See the [demo application](https://github.com/ivmartel/dwv-angular/tree/main/projects/dwv-angular-app) for a complete example.

## Inputs

| Input | Type | Default | Description |
| --- | --- | --- | --- |
| `uri` | `string` | - | URI with search arguments describing the data to load, for example `https://www.demo.com/index.html?input=file.dcm` (see the dwv `getURLsFromKeyValueUri` function). |
| `urls` | `string` | - | White space separated urls of the data to load. |
| `loadFromWindowLocation` | `boolean` | `false` | Use the window location as input URI if it contains search arguments. |
| `showLegend` | `boolean` | `false` | Show the footer legend ("Powered by" dwv and Angular, with their versions). |

The data inputs are checked in order: `uri`, `urls` then `loadFromWindowLocation`; the first one that is set is used. `uri` and `urls` are watched: when one changes to a new value, it is loaded on top of the existing data (`loadFromWindowLocation` is only read on init). If no data is loaded, a dropbox is shown to load data from the local system.

Examples:

```html
<!-- dropbox to load local data -->
<dwv-viewer [showLegend]="true"></dwv-viewer>

<!-- load from a URI -->
<dwv-viewer uri="https://www.demo.com/index.html?input=file.dcm"></dwv-viewer>

<!-- load a list of urls -->
<dwv-viewer
  urls="https://www.demo.com/file0.dcm https://www.demo.com/file1.dcm">
</dwv-viewer>

<!-- load from the page URL, for example http://localhost:4200/?input=file.dcm -->
<dwv-viewer [loadFromWindowLocation]="true"></dwv-viewer>
```

## Sizing

The `<dwv-viewer>` component fills its container (`height: 100%`): its parent element needs a definite height, otherwise the image view collapses. For example, for a full page viewer:

```css
html, body, app-root {
  height: 100%;
}
body {
  margin: 0;
}
app-root {
  display: block;
}
```

The size can also be set directly on the element (`dwv-viewer { height: 600px; }`), or with `flex: 1` when it is inside a flex container.

## NPM
[![npm](https://img.shields.io/npm/v/@ivmartel/dwv-angular.svg)](https://www.npmjs.com/package/@ivmartel/dwv-angular)

Steps to publish:

```bash
# build (from the root of the repo)
yarn run build-lib

# move to build dir
cd dist/dwv-angular

# publish
npm publish
```
