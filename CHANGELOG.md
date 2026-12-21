# Changelog

## [0.8.3](https://github.com/lezli01/hotrulez/compare/v0.8.2...v0.8.3) (2026-12-21)


### Maintenance

* Build with Kotlin 2.5.0, IntelliJ Platform Gradle Plugin 2.20.1, and Gradle 9.9.4; target IntelliJ IDEA 2025.2.6.6 ([#64](https://github.com/lezli01/hotrulez/issues/64)) ([0a9b401](https://github.com/lezli01/hotrulez/commit/0a9b401a48a1d19d6d287e5a0876eb812533f972))
* Generate the parser and lexer with the IntelliJ Platform Grammar-Kit subplugin, replacing the archived standalone Grammar-Kit plugin ([#64](https://github.com/lezli01/hotrulez/issues/64)) ([0a9b401](https://github.com/lezli01/hotrulez/commit/0a9b401a48a1d19d6d287e5a0876eb812533f972))
* Verified compatible with IntelliJ-based IDEs 2025.2 through 2026.3

## [0.8.2](https://github.com/lezli01/hotrulez/compare/v0.8.1...v0.8.2) (2026-09-08)


### Bug Fixes

* point Storage quick-doc links at live Firebase page ([c59169b](https://github.com/lezli01/hotrulez/commit/c59169b32f2f139318397bc2089241cddd96b2fc))

## [0.8.1](https://github.com/lezli01/hotrulez/compare/v0.8.0...v0.8.1) (2026-07-06)


### Bug Fixes

* drop deprecated ParameterInfoHandler overrides flagged by the verifier ([#36](https://github.com/lezli01/hotrulez/issues/36)) ([32def5d](https://github.com/lezli01/hotrulez/commit/32def5dd79c1fa19cdd7031b4b824de742e99fd9))

## [0.8.0](https://github.com/lezli01/hotrulez/compare/v0.7.0...v0.8.0) (2026-07-05)


### Features

* flag unknown members on closed Firebase Rules built-in receivers ([#34](https://github.com/lezli01/hotrulez/issues/34)) ([a4139c0](https://github.com/lezli01/hotrulez/commit/a4139c01664544fff74eedc1c4ec902f3cd2f3b7))

## [0.7.0](https://github.com/lezli01/hotrulez/compare/v0.6.1...v0.7.0) (2026-07-04)


### Features

* 0.8 Authoring Polish — structure view, folding, quick docs, parameter info ([7fa2a07](https://github.com/lezli01/hotrulez/commit/7fa2a070255a842568743eb8cefe69d0369ab5de))
* actionable diagnostics — quick-fixes & symbol inspection (0.7) ([548dad8](https://github.com/lezli01/hotrulez/commit/548dad8129327bf79415d6e473fcac0826e1a4ca))
* add authoring polish — structure view, folding, quick docs, parameter info ([dc5de3b](https://github.com/lezli01/hotrulez/commit/dc5de3b274cfb6a5651675b8ba8d75271db4f242))


### Bug Fixes

* **authoring:** correct comment attribution and cross-service dialect gate ([4dbc6bc](https://github.com/lezli01/hotrulez/commit/4dbc6bcfb1ba9bf209ad5d3cd929f84e33c6878e))
* capitalize the HotRulez brand on human-facing surfaces ([#32](https://github.com/lezli01/hotrulez/issues/32)) ([693c3c3](https://github.com/lezli01/hotrulez/commit/693c3c3513e57c6cdd46db671c0b00647c8cc1ee))
* **diagnostics:** keep rules_version first when scaffolding a top-level function ([a8308b9](https://github.com/lezli01/hotrulez/commit/a8308b997350a9d6775ad95bbb0bcc38019c10ca))

## [0.6.1](https://github.com/lezli01/hotrulez/compare/v0.6.0...v0.6.1) (2026-06-30)


### Bug Fixes

* **description:** render Buy Me a Coffee as text link, not broken image ([726f4a1](https://github.com/lezli01/hotrulez/commit/726f4a1e41233fecf5cf42366d5033398da8bb75))
* **description:** render Buy Me a Coffee as text link, not broken image ([159f13c](https://github.com/lezli01/hotrulez/commit/159f13c2ecf9939ba2570bea5667d5e31677dac7))

## [0.6.0](https://github.com/lezli01/hotrulez/compare/v0.5.0...v0.6.0) (2026-06-29)


### Features

* support Cloud Storage rules alongside Cloud Firestore ([f115c19](https://github.com/lezli01/hotrulez/commit/f115c19390fe8c178cd4370c344e851e80b7962a))
* support Cloud Storage rules alongside Cloud Firestore ([03b589d](https://github.com/lezli01/hotrulez/commit/03b589df472fc7f8b4a067a740aab9e55e66571a))

## [0.5.0](https://github.com/lezli01/hotrulez/compare/v0.4.0...v0.5.0) (2026-06-28)


### Features

* add Firestore Rules symbol intelligence (v2) ([fe04f41](https://github.com/lezli01/hotrulez/commit/fe04f41f2afd7ef26aca14f6e814c5937b403299))
* Firestore Rules symbol intelligence (v2 / 0.5) ([cd872f4](https://github.com/lezli01/hotrulez/commit/cd872f4d48ba315e74dec835c21f078c25b4ccd1))

## [0.4.0](https://github.com/lezli01/hotrulez/compare/v0.3.0...v0.4.0) (2026-06-27)


### Features

* **ide:** add file icon, brace/quote/comment handling, and docs ([a36617b](https://github.com/lezli01/hotrulez/commit/a36617be704a4fb0bc075a98caebe3cb0a412433))
* Milestone 5 — IDE polish (file icon, brace/quote/comment) and docs ([9e0a327](https://github.com/lezli01/hotrulez/commit/9e0a327e6660f95310dc3119da1fe824da4714b6))


### Bug Fixes

* **editor:** don't auto-insert a closing brace before word-like tokens ([dbd1da2](https://github.com/lezli01/hotrulez/commit/dbd1da252a926d4ddd9f8f780e3c712677603456))

## [0.3.0](https://github.com/lezli01/hotrulez/compare/v0.2.0...v0.3.0) (2026-06-26)


### Features

* add Firestore Rules diagnostics (annotator + inspections) ([8f18b54](https://github.com/lezli01/hotrulez/commit/8f18b54c35a6ba97b7defaf2f121fcba784c3e4b))
* add Grammar-Kit + JFlex grammar for Firestore Rules ([a974202](https://github.com/lezli01/hotrulez/commit/a97420228c638c111c88606ba9d0fa5a64072ea2))


### Bug Fixes

* address review findings in formatter and diagnostics ([a87397c](https://github.com/lezli01/hotrulez/commit/a87397c1a596761e544eb999757bdf23ba6198d0))
* align generated parser integrations ([bf7fd42](https://github.com/lezli01/hotrulez/commit/bf7fd4272e5d06f189f5ca602af157488ad52c22))
* **diagnostics:** correct false-positive and false-negative warnings ([7c1539d](https://github.com/lezli01/hotrulez/commit/7c1539d4313a7263e9cca046e4bf11e7b4a8b8bf))
* **diagnostics:** handle default rules version semantics ([38daa05](https://github.com/lezli01/hotrulez/commit/38daa05c8537d71f21d191c8adc06060964c9ce5))
* **diagnostics:** stop the recursive-wildcard warning stacking on the placement error ([febd918](https://github.com/lezli01/hotrulez/commit/febd918182a595cef17fd4791d8c25ac1bed8c4d))
* **diagnostics:** validate rules_version value ([58d6498](https://github.com/lezli01/hotrulez/commit/58d6498197ef52cbe38e3c1a5cd748d418451b5c))
* **formatter:** hang new lines in literals and argument lists to match reformat ([04f5ea5](https://github.com/lezli01/hotrulez/commit/04f5ea5d1fad3f47d1af2abe2789b59ddfac0bbf))
* harden Firestore rules parsing and diagnostics ([5198987](https://github.com/lezli01/hotrulez/commit/51989877a6e5a72cfde73af70cac9d778fca9e44))
* **lexer:** align highlighting lexer with the JFlex parser lexer ([34a5bed](https://github.com/lezli01/hotrulez/commit/34a5bed34e5d6da74dc328e0327b749bfa59b151))
* **lexer:** reject backtick as an invalid character ([cdd1426](https://github.com/lezli01/hotrulez/commit/cdd142664fffd53da7a91d60a9cbc483a01e567c))
* **parser:** recover blocks and path literals ([54d7302](https://github.com/lezli01/hotrulez/commit/54d7302807b46b4af333cc0eb544961f52b8590d))
* **parser:** recover from malformed top-level and function-body syntax ([d180d2f](https://github.com/lezli01/hotrulez/commit/d180d2fc6c2df15e98b6692f0610ec8880285a11))
* **parser:** tolerate a blockless service while editing ([eb55b3b](https://github.com/lezli01/hotrulez/commit/eb55b3b94970f552bbe92aeae97513d6a6bb1d53))
* restore formatter indent and service-name highlighting ([47b33e3](https://github.com/lezli01/hotrulez/commit/47b33e3408fb5d85e5b4427602a48f4c4e69c1a0))

## [0.2.0](https://github.com/lezli01/hotrulez/compare/v0.1.0...v0.2.0) (2026-06-24)


### Features

* cover ternary, the is operator, and built-in types/namespaces ([baf0231](https://github.com/lezli01/hotrulez/commit/baf0231bd96618de22e458ee86a052a762e20533))
* enhance Firestore Rules syntax highlighting and formatting ([c35045b](https://github.com/lezli01/hotrulez/commit/c35045b2e017a21d6c32a7d36d09bf5dc8da68fe))
* enrich Firestore Rules syntax highlighting ([efa6b8a](https://github.com/lezli01/hotrulez/commit/efa6b8a1cbbe38e62b6ae7ed68207d9c31138859))
* format path expressions and $() interpolation in conditions ([00030e5](https://github.com/lezli01/hotrulez/commit/00030e5cf445a2b6663331787e4af11b3d053fd4))
* hang-indent chained-call and map-literal continuations ([b3cde1a](https://github.com/lezli01/hotrulez/commit/b3cde1a3030d3c8312d47c377da6379685a728ec))
* highlight the let keyword ([b17d6b8](https://github.com/lezli01/hotrulez/commit/b17d6b8bfb06081e8f98d9cdab6ad274d3885d5e))
* indent multi-line expressions and keep grouping-paren spacing ([3823bd0](https://github.com/lezli01/hotrulez/commit/3823bd04bf88dc03cf7220169c815a57874c5d76))
* separate Firestore Rules block members with blank lines ([2ac6d9a](https://github.com/lezli01/hotrulez/commit/2ac6d9a6a60a27a637574df18e44196706097259))


### Bug Fixes

* prevent parser hang on map literals and stray braces ([01ad410](https://github.com/lezli01/hotrulez/commit/01ad4104065c3161e3ca300f25065cc0899d4a6d))

## 0.1.0 (2026-06-23)


### Features

* add firestore rules formatter ([630d9b6](https://github.com/lezli01/hotrulez/commit/630d9b6baeeaf3863ea14fc15b9f0029110a747d))
* scaffold plugin and syntax highlighting ([2b665e2](https://github.com/lezli01/hotrulez/commit/2b665e23bb8374bdf133fcb5891b15636ea86e88))
