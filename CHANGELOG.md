# Changelog

Notable changes to the dwv-angular viewer component library. The format is
based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the
project follows [Semantic Versioning](https://semver.org/).

## [v0.11.0](https://github.com/ivmartel/dwv-angular/releases/tag/v0.11.0) - 30/11/2026

### Breaking changes

- The package is now scoped: `@ivmartel/dwv-angular` (was `dwv-angular`).
- The component is renamed `DwvViewerComponent` with the `dwv-viewer`
  selector (was `DwvComponent` and `dwv-angular`).
- The `urls` input is now a white space separated `string` (was `string[]`).
- Requires Angular 22 (was 18.2) and dwv 0.37 (was 0.34).
- The application must provide an Angular Material (Material 3) theme and
  the Material Icons font, and serve the dwv web workers. See the
  [Setup](projects/dwv-angular/README.md#setup) section of the library
  readme.

### Added

- Right panel, foldable and resizable, next to the image.
- Annotation list in the right panel
  [#1203](https://github.com/ivmartel/dwv-angular/issues/1203):
  go to and highlight an annotation, show its quantification,
  change its colour, show or hide it,
  delete it; lock a group, show or hide its labels and save it as DICOM SR.
- Tapping the canvas selects the annotation under the pointer.
- Info overlay on the image
  [#137](https://github.com/ivmartel/dwv-angular/issues/137).
- Window level presets and draw shape selection in the toolbar
  [#47](https://github.com/ivmartel/dwv-angular/issues/47)
- `loadFromWindowLocation` input: load the data described by the page URL.
- The `uri` and `urls` inputs are watched: a new value is loaded on top of
  the existing data.
- Several viewers can be used on the same page.
- Load errors are shown in a snackbar (was a browser alert).

### Changed

- Zoneless change detection and signals.
- Revised drop box.
- The tags dialog uses the dwv 0.37 meta data format.
- The library is built with `@angular/build:library`.
- Development: Yarn 4
  [#1118](https://github.com/ivmartel/dwv-angular/issues/1118) and Vitest
  [#1120](https://github.com/ivmartel/dwv-angular/issues/1120).

### Fixed

- The closed right panel toggle no longer adds a horizontal page scrollbar.
- The load progress reaches 100%.
- Info overlay font colour.
- Data without an instance number.

---

## [v0.10.0](https://github.com/ivmartel/dwv-angular/releases/tag/v0.10.0) - 07/07/2025

### Changed

- Update dwv to v0.35.0
- Update angular to v19 [#931](https://github.com/ivmartel/dwv-angular/issues/931)

---

## [v0.9.0](https://github.com/ivmartel/dwv-angular/releases/tag/v0.9.0) - 22/11/2024

### Changed

- Publish the angular component on npm [#873](https://github.com/ivmartel/dwv-angular/issues/873)
- Update angular to v18 [#801](https://github.com/ivmartel/dwv-angular/issues/801)
