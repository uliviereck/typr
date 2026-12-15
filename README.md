# Typr

[![][Fontspector]](https://uliviereck.github.io/typr/fontspector/fontspector-report.html)
[![][OpenType]](https://uliviereck.github.io/typr/fontspector/fontspector-report.html)
[![][Universal]](https://uliviereck.github.io/typr/fontspector/fontspector-report.html)
[![][Google Fonts]](https://uliviereck.github.io/typr/fontspector/fontspector-report.html)
[![][Glyphset]](https://uliviereck.github.io/typr/fontspector/fontspector-report.html)

[Fontspector]: https://img.shields.io/endpoint?url=https%3A%2F%2Fuliviereck.github.io%2Ftypr%2Fbadges%2FFontspectorQA.json
[OpenType]: https://img.shields.io/endpoint?url=https%3A%2F%2Fuliviereck.github.io%2Ftypr%2Fbadges%2FOpentypeSpecificationChecks.json
[Universal]: https://img.shields.io/endpoint?url=https%3A%2F%2Fuliviereck.github.io%2Ftypr%2Fbadges%2FUniversalProfileChecks.json
[Google Fonts]: https://img.shields.io/endpoint?url=https%3A%2F%2Fuliviereck.github.io%2Ftypr%2Fbadges%2FFontFileChecks.json
[Outline Correctness]: https://img.shields.io/endpoint?url=https%3A%2F%2Fuliviereck.github.io%2Ftypr%2Fbadges%2FOutlineCorrectnessChecks.json
[Glyphset]: https://img.shields.io/endpoint?url=https%3A%2F%2Fuliviereck.github.io%2Ftypr%2Fbadges%2FGlyphsetChecks.json

The typeface “Typr” draws on the style of typewritten text. It is a monospaced font that offers a fresh take on a classic typewriter typeface: the “Remington”. It can be used in any context where a technical or nostalgic aesthetic is desired.

Don't hesitate to create images!

![Typr specimen 1](documentation/typr_specimen_01.jpg)
![Typr specimen 2](documentation/typr_specimen_02.jpg)

## About

Description of you and/or organisation goes here.

## Building

Fonts are built automatically by GitHub Actions — take a look in the "Actions" tab for the latest build.

If you want to build fonts manually on your own computer:

- `make build` will produce font files.
- `make test` will run [Fontspector](https://fonttools.github.io/fontspector/)'s quality assurance tests.
- `make proof` will generate HTML proof files.

The proof files and QA tests are also available automatically via GitHub Actions — look at https://uliviereck.github.io/typr.

## Changelog

When you update your font (new version or new release), please report all notable changes here, with a date.
[Font Versioning](https://github.com/googlefonts/gf-docs/tree/main/Spec#font-versioning) is based on semver.
Changelog example:

**26 May 2021. Version 2.13**

- MAJOR Font turned to a variable font.
- SIGNIFICANT New Stylistic sets added.

## License

This Font Software is licensed under the SIL Open Font License, Version 1.1.
This license is available with a FAQ at https://openfontlicense.org

## Repository Layout

This font repository structure is inspired by [Unified Font Repository v0.3](https://github.com/unified-font-repository/Unified-Font-Repository), modified for the Google Fonts workflow.
