Change Log
==========

## [3.0.0](https://github.com/integromat/vscode-apps-sdk/compare/2.9.0...3.0.0) (2026-12-17)


### ⚠ BREAKING CHANGES

* **local-dev:** create IMLJSON code files as .iml.jsonc ([#373](https://github.com/integromat/vscode-apps-sdk/issues/373))

### Features

* add Clone to Local Folder action to Examples view ([#371](https://github.com/integromat/vscode-apps-sdk/issues/371)) ([4efaf68](https://github.com/integromat/vscode-apps-sdk/commit/4efaf68b48a2e64f67c3e787a73c113a3883b644))
* add delay property to pagination JSON schema ([#353](https://github.com/integromat/vscode-apps-sdk/issues/353)) ([a9f603d](https://github.com/integromat/vscode-apps-sdk/commit/a9f603d31371e04ae8fc7bac16328b4dc23dc220))
* hover-to-open navigation for RPC and function references ([#369](https://github.com/integromat/vscode-apps-sdk/issues/369)) ([6ff5f3d](https://github.com/integromat/vscode-apps-sdk/commit/6ff5f3dd9960ccbeb24de3beb1cca935de89eaa0))
* **local-dev:** create IMLJSON code files as .iml.jsonc ([#373](https://github.com/integromat/vscode-apps-sdk/issues/373)) ([3b74889](https://github.com/integromat/vscode-apps-sdk/commit/3b74889adba4d338c8e7361a728e54bd2efd07af))


### Build System

* bump the deps-minor-update group across 1 directory with 10 updates ([#372](https://github.com/integromat/vscode-apps-sdk/issues/372)) ([94a0cd0](https://github.com/integromat/vscode-apps-sdk/commit/94a0cd0906d86e0b4aaabe3ae0bb99c9ef6d86c9))
* bump the devdeps-minor-update group across 1 directory with 5 updates ([#357](https://github.com/integromat/vscode-apps-sdk/issues/357)) ([b19adc9](https://github.com/integromat/vscode-apps-sdk/commit/b19adc916584eb8e3d47f0329e982cd0eafa02b2))


### Continuous Integration

* **codeowners:** sync CODEOWNERS with repository owner ([c8290d1](https://github.com/integromat/vscode-apps-sdk/commit/c8290d1342bbde2384914313e2a604c636832025))
* update validate-pr.yml [skip CI] ([45affd1](https://github.com/integromat/vscode-apps-sdk/commit/45affd1fd1092107e1ea5f43e05866633081525a))

## [2.9.0](https://github.com/integromat/vscode-apps-sdk/compare/2.8.0...2.9.0) (2026-08-07)


### Features

* add per-app component search ([#361](https://github.com/integromat/vscode-apps-sdk/issues/361)) ([619162d](https://github.com/integromat/vscode-apps-sdk/commit/619162d14cda52403c6afc026ce72ee7443f5e74))


### Miscellaneous Chores

* remove legacy Integromat support ([#366](https://github.com/integromat/vscode-apps-sdk/issues/366)) ([f96798f](https://github.com/integromat/vscode-apps-sdk/commit/f96798f41e3809fa9a926c8d8140e74ac2de37d6))


### Continuous Integration

* update release-please.yml [skip CI] ([440e266](https://github.com/integromat/vscode-apps-sdk/commit/440e266eed2df3cb79f7a0433ebf33eb28e9a242))
* update validate-pr.yml [skip CI] ([8dae437](https://github.com/integromat/vscode-apps-sdk/commit/8dae4376b651cd9fc60e53886df86f56b6e60506))

## [2.8.0](https://github.com/integromat/vscode-apps-sdk/compare/2.7.0...2.8.0) (2026-07-20)


### Features

* **schemas:** sync endpoint IMLJSON schemas with web zone ([#364](https://github.com/integromat/vscode-apps-sdk/issues/364)) ([54ebfff](https://github.com/integromat/vscode-apps-sdk/commit/54ebfff7b2b27048c5d26a6d967093e999283a2b))

## [2.7.0](https://github.com/integromat/vscode-apps-sdk/compare/2.6.0...2.7.0) (2026-07-01)


### Features

* **endpoints:** add support for SDK endpoint type ([#362](https://github.com/integromat/vscode-apps-sdk/issues/362)) ([c8a2687](https://github.com/integromat/vscode-apps-sdk/commit/c8a26875c7ccaa174c429112e25a9a84a07a94df))

## [2.6.0](https://github.com/integromat/vscode-apps-sdk/compare/2.5.0...2.6.0) (2026-06-23)


### Features

* add search field to filter custom apps ([#359](https://github.com/integromat/vscode-apps-sdk/issues/359)) ([f3eebc7](https://github.com/integromat/vscode-apps-sdk/commit/f3eebc784ed149d81e7c38915d6abbffc64fa7c5))
* lazy background loading of app icons ([#360](https://github.com/integromat/vscode-apps-sdk/issues/360)) ([6d13b8d](https://github.com/integromat/vscode-apps-sdk/commit/6d13b8dcb020e9b1c0a8ea3c21f57250bc4f913c))


### Bug Fixes

* run IML function tests against draft code, not published code ([#338](https://github.com/integromat/vscode-apps-sdk/issues/338)) ([ba449d9](https://github.com/integromat/vscode-apps-sdk/commit/ba449d98e76f131d7ce055a5396c9ac00a5ba17d))


### Build System

* bump the devdeps-minor-update group with 2 updates ([#339](https://github.com/integromat/vscode-apps-sdk/issues/339)) ([7a395b3](https://github.com/integromat/vscode-apps-sdk/commit/7a395b3a903cda7c8b17be3637f9fcb48368a39b))
* bump vscode-languageclient from 10.0.0-next.20 to 10.0.0-next.21 ([#340](https://github.com/integromat/vscode-apps-sdk/issues/340)) ([3af925d](https://github.com/integromat/vscode-apps-sdk/commit/3af925d14fa287723f3ed80665c28656a0ef0979))
* bump vscode-languageserver from 10.0.0-next.16 to 10.0.0-next.17 ([#341](https://github.com/integromat/vscode-apps-sdk/issues/341)) ([163fab9](https://github.com/integromat/vscode-apps-sdk/commit/163fab9e91daf8f442c9ce401b1b051ed6656a5d))


### Continuous Integration

* update release-please.yml [skip CI] ([ecefb1c](https://github.com/integromat/vscode-apps-sdk/commit/ecefb1c0d0c6eb944c757f2b3cad1410da840868))
* update validate-pr.yml ([3c1bff4](https://github.com/integromat/vscode-apps-sdk/commit/3c1bff4f10c8bdd61fda93c8f5fa67936dd11cb7))
* update validate-pr.yml ([10857a5](https://github.com/integromat/vscode-apps-sdk/commit/10857a58ada1059aa0914cbc3a134176fea54a9a))
* update validate-pr.yml [skip CI] ([b4152ce](https://github.com/integromat/vscode-apps-sdk/commit/b4152ceb1e361d79a1e9106f6d3d95d0fa0634be))

## [2.5.0](https://github.com/integromat/vscode-apps-sdk/compare/2.4.1...2.5.0) (2026-03-16)


### Features

* pre-deploy validator of connection/webhook references ([54ed55e](https://github.com/integromat/vscode-apps-sdk/commit/54ed55e94921465e3505aad029e4764c061eb4d7))


### Bug Fixes

* detect and handle stale component mappings (deleted externally) ([#335](https://github.com/integromat/vscode-apps-sdk/issues/335)) ([54ed55e](https://github.com/integromat/vscode-apps-sdk/commit/54ed55e94921465e3505aad029e4764c061eb4d7))
* use dynamic componentType instead of hardcoded 'module' in createRemoteAppComponent ([#333](https://github.com/integromat/vscode-apps-sdk/issues/333)) ([8f8a68f](https://github.com/integromat/vscode-apps-sdk/commit/8f8a68f33eb90abb98940c514ee42015c89b359c))


### Build System

* bump @vscode/extension-telemetry from 1.4.0 to 1.5.0 in the deps-minor-update group ([#329](https://github.com/integromat/vscode-apps-sdk/issues/329)) ([8e0592b](https://github.com/integromat/vscode-apps-sdk/commit/8e0592bf3868104fb7616a999b01307f1f503323))
* bump eslint from 9.30.0 to 10.0.0 ([#327](https://github.com/integromat/vscode-apps-sdk/issues/327)) ([6d0ff99](https://github.com/integromat/vscode-apps-sdk/commit/6d0ff999f7e3720d8066e2cd54e2f5d54d997be3))
* bump glob from 11.0.0 to 13.0.4 ([#330](https://github.com/integromat/vscode-apps-sdk/issues/330)) ([7b9ec75](https://github.com/integromat/vscode-apps-sdk/commit/7b9ec758dd9d821b771568ce8077a528ad1a20bd))
* bump globals from 16.3.0 to 17.3.0 ([#332](https://github.com/integromat/vscode-apps-sdk/issues/332)) ([c9311f4](https://github.com/integromat/vscode-apps-sdk/commit/c9311f4e831a1466d0276b4865ab370ac8eb70d6))
* bump the deps-minor-update group with 4 updates ([#325](https://github.com/integromat/vscode-apps-sdk/issues/325)) ([5fc7071](https://github.com/integromat/vscode-apps-sdk/commit/5fc707177d7a587d6f26d8e72aaed4dfd6d522fb))
* bump the deps-minor-update group with 4 updates ([#336](https://github.com/integromat/vscode-apps-sdk/issues/336)) ([432e048](https://github.com/integromat/vscode-apps-sdk/commit/432e04899a5d5ae96a26fbed614f0dda355e486c))
* bump the devdeps-minor-update group across 1 directory with 5 updates ([#337](https://github.com/integromat/vscode-apps-sdk/issues/337)) ([b295b6f](https://github.com/integromat/vscode-apps-sdk/commit/b295b6ff8d9163e908b363acc60e82f7ac77fd51))
* bump the devdeps-minor-update group with 5 updates ([#324](https://github.com/integromat/vscode-apps-sdk/issues/324)) ([3efef01](https://github.com/integromat/vscode-apps-sdk/commit/3efef010e3b590f22417d5116a009ba8008a6268))
* **deps:** uuid to node:crypto, vscode 1.95 to 1.109, language lib 9 to 10 next, typescript 5.5 to 5.9 ([#307](https://github.com/integromat/vscode-apps-sdk/issues/307)) ([03f05ef](https://github.com/integromat/vscode-apps-sdk/commit/03f05efae5ebc10b9d4fd0bfc22a922d7b180272))

## [2.4.1](https://github.com/integromat/vscode-apps-sdk/compare/2.4.0...2.4.1) (2026-03-03)


### Miscellaneous Chores

* dependabot cooldown settings ([#314](https://github.com/integromat/vscode-apps-sdk/issues/314)) ([7846a47](https://github.com/integromat/vscode-apps-sdk/commit/7846a47d56b4e4a60127d6f00e217dde236984ec))
* pin github action to a hash ([#308](https://github.com/integromat/vscode-apps-sdk/issues/308)) ([3786305](https://github.com/integromat/vscode-apps-sdk/commit/3786305c78df5ce51616f9969e2f936af4021db9))
* tune HTTP response error logging ([#322](https://github.com/integromat/vscode-apps-sdk/issues/322)) ([cf7937c](https://github.com/integromat/vscode-apps-sdk/commit/cf7937cf7e5d126c68cc78532dbc9ae299afe307))


### Build System

* bump @vscode/extension-telemetry from 0.9.8 to 1.4.0 ([#317](https://github.com/integromat/vscode-apps-sdk/issues/317)) ([06db2d8](https://github.com/integromat/vscode-apps-sdk/commit/06db2d8938718cfe0097f15519976c1257a1a407))
* bump applicationinsights from 3.8.0 to 3.9.0 in the deps-minor-update group ([#301](https://github.com/integromat/vscode-apps-sdk/issues/301)) ([78f29ca](https://github.com/integromat/vscode-apps-sdk/commit/78f29ca377d2ad020068cbb2ec4686664b334d79))
* bump compressing from 1.10.3 to 2.1.0 ([#318](https://github.com/integromat/vscode-apps-sdk/issues/318)) ([dcc3835](https://github.com/integromat/vscode-apps-sdk/commit/dcc3835333e3f8ee6731a20e6422d2c13319d5f3))
* bump the deps-minor-update group with 3 updates ([#306](https://github.com/integromat/vscode-apps-sdk/issues/306)) ([2c280f5](https://github.com/integromat/vscode-apps-sdk/commit/2c280f504c96a740de7a02a199dc9142199c1c84))
* bump the devdeps-minor-update group with 2 updates ([#303](https://github.com/integromat/vscode-apps-sdk/issues/303)) ([04f3f0f](https://github.com/integromat/vscode-apps-sdk/commit/04f3f0fa0256e1208fd5afd9c9d8ce99e2dac602))

## [2.4.0](https://github.com/integromat/vscode-apps-sdk/compare/2.3.1...2.4.0) (2025-08-19)


### Features

* add support for multiple and external connections ([#299](https://github.com/integromat/vscode-apps-sdk/issues/299)) ([351fbf7](https://github.com/integromat/vscode-apps-sdk/commit/351fbf75766a7baec847647ace665ad8d7bd5ed2))


### Miscellaneous Chores

* tune makecomapp.schema.json generating from types with `Tagger` ([#300](https://github.com/integromat/vscode-apps-sdk/issues/300)) ([f60e702](https://github.com/integromat/vscode-apps-sdk/commit/f60e702bb2ff3dda7c2d84858df25a2b5487e9c3))


### Build System

* bump the deps-minor-update group with 2 updates ([#297](https://github.com/integromat/vscode-apps-sdk/issues/297)) ([16329b4](https://github.com/integromat/vscode-apps-sdk/commit/16329b4f8fb391ef518a83d1681f4f1e70540245))
* bump the devdeps-minor-update group with 2 updates ([#296](https://github.com/integromat/vscode-apps-sdk/issues/296)) ([2396979](https://github.com/integromat/vscode-apps-sdk/commit/2396979d5ea40907ce3785d07d32840bf7b8aa39))


### Continuous Integration

* **codeowners:** sync CODEOWNERS with repository owner ([952ad7d](https://github.com/integromat/vscode-apps-sdk/commit/952ad7d18e8b160eedeb3b50e11ce926a37e94d9))

## [2.3.1](https://github.com/integromat/vscode-apps-sdk/compare/2.3.0...2.3.1) (2025-07-03)


### Bug Fixes

* error in a module deployment and an app import ([#294](https://github.com/integromat/vscode-apps-sdk/issues/294)) ([54d15bc](https://github.com/integromat/vscode-apps-sdk/commit/54d15bc4c7ad6cf1651ead28ad39cb82d4f813b0))


### Miscellaneous Chores

* code&doc quality minor improvement ([#287](https://github.com/integromat/vscode-apps-sdk/issues/287)) ([f71bd21](https://github.com/integromat/vscode-apps-sdk/commit/f71bd210494918f1f2bb9416868d6574d1ee8839))


### Build System

* bump the devdeps-minor-update group with 4 updates ([#289](https://github.com/integromat/vscode-apps-sdk/issues/289)) ([34f780f](https://github.com/integromat/vscode-apps-sdk/commit/34f780f6a8fabd97ffed0528ac0272fc989b247c))
* bump the eslint group with 3 updates ([#288](https://github.com/integromat/vscode-apps-sdk/issues/288)) ([3e01d39](https://github.com/integromat/vscode-apps-sdk/commit/3e01d39660aa71f33dfd4e286f8ce44fa9eb3a0a))
* bump vscode-json-languageservice from 5.6.0 to 5.6.1 in the deps-minor-update group ([#290](https://github.com/integromat/vscode-apps-sdk/issues/290)) ([38a6cca](https://github.com/integromat/vscode-apps-sdk/commit/38a6cca0f94dd366e6ed1b8ce0ad7fc5e66dcf17))

## [2.3.0](https://github.com/integromat/vscode-apps-sdk/compare/2.2.6...2.3.0) (2025-07-01)


### Features

* custom apps allow to add description to options ([#281](https://github.com/integromat/vscode-apps-sdk/issues/281)) ([a1f750c](https://github.com/integromat/vscode-apps-sdk/commit/a1f750cef9cfd7976d9588e5c7f14a7278d9deed))


### Bug Fixes

* error when creating a new module through the vs code ([#284](https://github.com/integromat/vscode-apps-sdk/issues/284)) ([a90ead3](https://github.com/integromat/vscode-apps-sdk/commit/a90ead326ecb343896dd57c051a91b1e9daee848))
* extend RPC name maxlength to 64 chars ([#286](https://github.com/integromat/vscode-apps-sdk/issues/286)) ([e5f86fd](https://github.com/integromat/vscode-apps-sdk/commit/e5f86fd3287bd4624984e8262c01e958987a24a4))

## [2.2.6](https://github.com/integromat/vscode-apps-sdk/compare/v2.2.5...2.2.6) (2025-01-21)

### Bug Fixes

* mappable and static parameters json schema validation issue for plain rpc string ([#260](https://github.com/integromat/vscode-apps-sdk/issues/260)) ([cbdae4b](https://github.com/integromat/vscode-apps-sdk/commit/cbdae4b9d0e87737a5bc22c4b9c66ffaac035fbe))
* tune text of origin selection dialog ([#263](https://github.com/integromat/vscode-apps-sdk/issues/263)) ([234be2d](https://github.com/integromat/vscode-apps-sdk/commit/234be2d274af3b62c23840e44bf0c7b67525efe3))

### Documentation

* update readme and Local Development doc ([#262](https://github.com/integromat/vscode-apps-sdk/issues/262)) ([828378a](https://github.com/integromat/vscode-apps-sdk/commit/828378a732e3ad5b0d89836728cec53ee5b20449))

## [2.2.5](https://github.com/integromat/vscode-apps-sdk/compare/v2.1.0...v2.2.5) (2024-12-18)

- Added keyboard shortcut for deployment.
- Added support for the theme property of the banner directive in the App Interface.
- Fixed the in-editor validation of `makecomapp.json` file.
- Added feature "delete component" into Local Development for Apps.
- Added interface `type='banner'` into JSON schema.
- Rapidly improved deployment of local app files. Only the changed data are being deployed now.
- Added "Apply for all" into component mapping alignment process.
- Added feature "Remember origin and do not ask again".
- Updated URLs to Custom Apps documentation.
- Removed dependency on `static.integromat.com` web.
- Updated list of autocompleted/suggested IML functions.

## [2.1.0](https://github.com/integromat/vscode-apps-sdk/compare/v2.0.0...v2.1.0) (2024-10-09)

- Fixed the IML spead operator`"{{...}}": "{{something}}"` highlighting.
- Improved wizard of new module: Added questions for connection and alternative connection.
- Added the in-editor validation of `makecomapp.json` project file.
- Fixed the issue `"options.maxOutputLength" is out of range` occured during ZIP import.

## [2.0.0](https://github.com/integromat/vscode-apps-sdk/compare/v1.3.27...v2.0.0) (2024-07-02)

### New feature: Local Development for Apps

The entire Make app can become a folder on your local computer, and you can version it with GIT like any common source code.
Local Development for Apps is a game-changing feature that bridges the gap between your local development environment and apps hosted on Make.
It empowers developers to work efficiently, iterate faster, and have a full control of changes, history and deployment of applications - all without disrupting the live apps running in production.

### Other improvements, changes, fixes

- Added `imt-vsce-local-mode` HTTP header for selected requests.
- Changed header `x-imt-apps-sdk-version` to `imt-apps-sdk-version`.
- Implemented telemetry. Follows official VSC extension guidelines and respects user's VSCode global telemetry preference.
- Updated (iml)json language features to latest version from microsoft/vscode github repo (used json language server 9.0.1)
- Fix: Custom IML function unit testing was not able to test recursive functions
- Enabled document indent autodetection during autoformat (spaces vs. tabs)
- Migrate `vm2` to `node:vm`
- Renamed some context menu item texts
- Library `@integromat/iml` update from v2 to v3
- More user friendly errors in case of invalid code's JSON structure
- Removed redundant extension "activationEvents" from package.json
- Custom function testing fails, when using another custom function (#105)
- Added publication VSCode context flag `isPreReleaseVersion` for being able to build production and pre-release versions from same codebase.

## [1.3.27](https://github.com/integromat/vscode-apps-sdk/compare/1.3.22...v1.3.27) (2023-08-03)

### Fixed

- Error during app import (#21)
- Fail to save file kept open during VS Code restart
- Fail to activate the extension for new users with no settings (#87)
- Fail to display opensource app icons in treeview (#82)
- Fail to load apps list if there is single app with multiple versions (#91)

### Changes

- Keep original indent of JSON files. Do not execute the auto format automatically.
- Update dependencies `request-light`, `uuid`, `vscode-json-languageservice`, `vscode-languageclient`, `vscode-languageserver`, `tempy`
- First environment configuration process is more friendly (#87)
- Opensource apps rename to "Examples" (#95)

## [1.3.22](https://github.com/integromat/vscode-apps-sdk/compare/v1.3.19...v1.3.22) (22023-07-18)

### Fixed

- Module deletion
- Attempts to upload files not belonging to extension
- Error in case of parameters defined as rpc://

### Changes

- Temporary directory is removed on the end of extension lifecycle
- Prevent to remove empty JSON lines by autoformat
- Update `vm2` library to `3.9.19`
- Error handling improvement
- Remove `mkdirp` library - refactorize to build-in function
- Refactorize `request`, `request-promise` library to `axios`
- Update `jsonc-parser` library from `v2` to `v3`
- Update `jimp` library from `0.10.3` to `0.22.8`

### Removed

- Connection template "Digest auth"

## 1.3.19 [2023-04-18]

### Fixed

- `vm2` library security patch

## 1.3.18 [2023-04-11]

### Fixed

- `vm2` library security patch

## 1.3.17 [2023-04-11]

### Fixed

- `vm2` library security patch

## 1.3.16 [2022-12-08]

### New Features

- Implemented to creating a new universal module

## 1.3.15 [2022-11-28]

### Fixed

- Hot Fix of Make domain URL configuation when adding a new environment "eu1.make.com" => "eu1.make.com/api"

## 1.3.14 [2022-11-22]

### Fixed

- Fixed Show changes feature

## 1.3.13 [2022-10-26]

### Fixed

- Rebranded and removed step for version when cloning/creating an app (only admin can)

## 1.3.12

### Fixed

- removed whitespace on Mata.version whitespace

## 1.3.11

### Fixed

- Fixed to retrieve all apps on Make admin eny by Minsu

## 1.3.10

### Fixed

- Renamed Integromat 2.0 to Make

## 1.3.9

### Fixed

- Bad Packaging

## 1.3.8

### Fixed

- Apps Tree Provider

## 1.3.7

### Updated

- Using Update instead of Publish on Web Hooks
- Fixed Top Level string RPC calls in JSONCs
- Fixed Export Command

## 1.3.6

### Fixed

- API Base URL validation

## 1.3.5

### Fixed

- Another part of App Export

## 1.3.4

### Fixed

- App Export

## 1.3.3

### Fixed

- JSON schema validation improved, minor tweaks in schemas

## 1.3.2

### Added

- Support for V2 admin

## 1.3.1

### Fixed

- Extended length on CA field validation (to 8192)

## 1.3.0

### Added

- Support for multiple versions of Apps
- Cloning Apps
- Cloning Modules

## 1.2.9

### Added

- App Archive corruption detection
- App Import failsave
- App Import Rename Option

### Fixed

- Apps Import/Export Tweaks
- Null value guards

## 1.2.8

### Added

- Early Access Connection for 2.0 API

## 1.2.7

### Fixed

- Import for Apps without an icon

## 1.2.6

### Fixed

- Language Server

## 1.2.5

### Modified

- Minor Tweaks

## 1.2.4

### Modified

- Better Environment Management

## 1.2.3

### Fixed

- Connection Changes

## 1.2.2

### Modified

- Path to WHOAMI call in V2

## 1.2.1

### Modified

- Source Upload error messages improved

## 1.2.0

### Added

- Compatibility with the new API version (not available to use yet, but the support is added)

### Fixed and modified

- Several bugfixes and tweaks

## 1.1.2

### Fixed

- Docs Bug

## 1.1.1

### Added

- Apps Descriptions

## 1.1.0

### Added

- Apps Import

### Modified

- Minor tweaks
- Snippet fixes

## 1.0.18

### Added

- Filter snippet
- Alternative Connection Support
- More IML keywords highlight
- RPCs and Modules count in app detail

### Fixed

- Connection rename bracket
- Body not required with delete method

### Modified

- OAuth validation schema
- Editable -> Mappable

## 1.0.17

### Added

- Metadata and Convert to validation schemas
- labels for nested keys in UDT Generator
- Email snippet
- Grouped options to validation schemas
- Commit message support
- Parameter type "any"
- Multiple versions support
- Favorite apps unique select

### Modified

- UDF generator persistent

## 1.0.16

### Added

- Changes support on Groups
- Data Structure Generator
- App Detail page
- Module Detail page

### Modified

- Better module hover
- Better app hover
- Public/Private indicators changed

## 1.0.15

### Added

- Connection data hints when editing "Communication"
- Module description on hover in tree
- Action CRUD type specification support
- Change module type (action <=> search)
- Module groups support
- Universal module view RUD support

## 1.0.14

### Added

- Integer snippet
- Uinteger snippet
- URL snippet
- Mappable directive for parameters

### Fixed

- Validation schema select mode -> chose mistype fixed
- Trigger validation schema -> order unordered
- Default value doesn't jump to array anymore
- Typos in docs
- Date in trigger specification is required only when the trigger type is date

## 1.0.13

### Added

- Export App
- Temp variables provider
- Webhook custom keys validation (verification, respond)

### Fixed

- Docs links
- Empty language select

## 1.0.12

### Modified

- Updated API
- POST/PUT swap

## 1.0.11

### Added

- log(.sanitize) directive validation
- 'x-imt-apps-sdk-version' header to all requests

## 1.0.10

### Modified

- Minor icon endpoint tweaks

### Fixed

- select.options.value type string as default

## 1.0.9

### Added

- Connection type showing in braces
- Module description editation
- Inbuilt (Static) IML functions provider
- Showing docs abstract when adding an inbuild IML function

### Fixed

- Request-Less Communication allowed in JSON validation

## 1.0.8

### Added

- Parameters map builder
- Parameters provider (providing parameters available in the current context)

### Fixed

- Preview/Open behavior (open permanently not forced anymore)
- Select.Options validation schema fixed

## 1.0.7

### Added

- Complex IMLJSON validation
- IMLJSON language server
- IMLJSON keys IntelliSense

### Fixed

- When saving to the server fails, file is marked as unsaved

### Modified

- Disabled old KeywordProvider as it's now replaced with IMLJSON IntelliSense

## 1.0.6

### Added

- JSONC comments support

## 1.0.5

### Added

- Module connection/webhook picker placeholder

### Fixed

- Undefined keyword

### Modified

- Delete Core method

## 1.0.4

### Added

- it function support in IML tests
- Integromat Help command
- Publish / Hide App or Module
- IML tests with users' functions
- Keybind and command for running IML test

### Fixed

- OpenSource apps icons
- Webhook connection picker placeholder

### Modified

- Test output channel

## 1.0.3

### Added

- Readme
- KebabCase for App ID
- Icons for refresh and add app command
- Better tooltips
- JSONC formatter
- Hover provider for parameter types
- Links from hover provider to new docs

### Fixed

- Source Uploader catches only Apps SDK files
- Check mark symbol displaying correctly on UNIX-based systems
- Annoying icon flickering when the app tree is refreshed

### Modified

- Validator messages contains examples
- Added options, validate, nested and value to key hover provider

### Removed

- Google Analytics tracker

## 1.0.2

### Added

- Added repository URL to package.json
- Prepared Google Analytics tracker
- Hover provider for parameters except options, validate and nested

### Fixed

- Removed trailing comma from select param snippet

### Removed

- Removed invalid env message. No reason for displaying it.

## 1.0.1

### Added

- Extension icon

### Modified

- Extension name

## 1.0.0

Initial release
