# dwv-angular project

Medical image viewer [Angular](https://angular.dev/) component using [DWV](https://github.com/ivmartel/dwv) (DICOM Web Viewer), with a demo application:
 - [dwv-angular](./projects/dwv-angular): the viewer component library, the main deliverable of this repository
 - [dwv-angular-app](./projects/dwv-angular-app): demo Angular application integrating the dwv-angular component

All coding/implementation contributions and comments are welcome. Releases should be ready for deployment otherwise download the code and install dependencies with `yarn install` (Yarn 4, via [Corepack](https://nodejs.org/api/corepack.html)).

dwv-angular is not certified for diagnostic use. Released under GNU GPL-3.0 license (see [license.txt](license.txt)).

[![Node.js CI](https://github.com/ivmartel/dwv-angular/actions/workflows/nodejs-ci.yml/badge.svg)](https://github.com/ivmartel/dwv-angular/actions/workflows/nodejs-ci.yml)

## Available Scripts

Run with `yarn run <script>`:
 - `build-lib`: build the library (required before serving, building or testing the app)
 - `watch-lib`: rebuild the library on change (development configuration)
 - `start`: serve the demo app with hot reload at localhost:4200
 - `build`: build the project specified as argument
 - `lint`: run linting
 - `test`: run unit tests in watch mode for the project specified as argument
 - `test-ci`: run all unit tests once, with coverage
 - `clean`: clean the Angular cache

This project uses the [Angular CLI](https://angular.dev/cli).

## Steps to run the viewer from scratch

```sh
# get the code
git clone https://github.com/ivmartel/dwv-angular.git

# move to its folder
cd dwv-angular

# install dependencies
yarn install

# build the library
yarn run build-lib

# call the start script to launch the viewer on a local server
yarn run start
```

You can now open a browser at http://localhost:4200 and enjoy!

## DWVs' Web workers
Web workers used in dwv need to be available in the `./assets/workers` folder (relative to the calling html). Angular copies them in the build
of the dwv-angular-app (not the lib).
