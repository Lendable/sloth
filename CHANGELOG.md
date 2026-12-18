# Changelog

## [1.2.3](https://github.com/Lendable/sloth/compare/1.2.2...1.2.3) (2026-12-18)


### Bug Fixes

* **sec-auto:** Aikido Fix 1 critical issue in vite and 56 other issues ([#169](https://github.com/Lendable/sloth/issues/169)) ([ae892ad](https://github.com/Lendable/sloth/commit/ae892ad8fb884cf98bbaf715e0bc76af6b95e72a))

## [1.2.2](https://github.com/Lendable/sloth/compare/1.2.1...1.2.2) (2026-11-02)


### Bug Fixes

* Don't fail on check runs cancelled by a newer workflow run ([#164](https://github.com/Lendable/sloth/issues/164)) ([e77e78c](https://github.com/Lendable/sloth/commit/e77e78caf5d99b04ff86e2109c0fca2889fb54b3))
* **sec-auto:** Aikido Fix security issue in undici via minor version upgrade from 7.28.0 to 7.29.0 ([#153](https://github.com/Lendable/sloth/issues/153)) ([1ec67a4](https://github.com/Lendable/sloth/commit/1ec67a4c8fb3592b46e170c9071106225d88555b))

## [1.2.1](https://github.com/Lendable/sloth/compare/1.2.0...1.2.1) (2026-07-30)


### Bug Fixes

* **deps:** Update @actions/core, @actions/github and undici to patch advisories ([#148](https://github.com/Lendable/sloth/issues/148)) ([4f4f118](https://github.com/Lendable/sloth/commit/4f4f118709af7f483725a9cdea9dcfb329bbd4b7))

## [1.2.0](https://github.com/Lendable/sloth/compare/1.1.0...1.2.0) (2026-05-15)


### Features

* Add case-sensitive input to control name matching behaviour ([#139](https://github.com/Lendable/sloth/issues/139)) ([78a8f18](https://github.com/Lendable/sloth/commit/78a8f185e03b0ff0ac0f6defab9c56f90f9f2c90))

## [1.1.0](https://github.com/Lendable/sloth/compare/1.0.0...1.1.0) (2026-04-07)


### Features

* Add allow-empty option for path-filtered workflow support ([#131](https://github.com/Lendable/sloth/issues/131)) ([caf95c6](https://github.com/Lendable/sloth/commit/caf95c69c1f2288f768180938b4c9d6659176d76))

## [1.0.0](https://github.com/Lendable/sloth/compare/0.2.2...1.0.0) (2026-03-30)


### ⚠ BREAKING CHANGES

* default node version bumped to v24

### Features

* Enhance ignored checks to support wildcard patterns ([#128](https://github.com/Lendable/sloth/issues/128)) ([7428b53](https://github.com/Lendable/sloth/commit/7428b53ec0e9f9b44883a530775fe67c62ed3e81))

## [0.2.2](https://github.com/Lendable/sloth/compare/0.2.1...0.2.2) (2025-10-15)


### Bug Fixes

* Filter out older restarted actions ([#118](https://github.com/Lendable/sloth/issues/118)) ([8d1d319](https://github.com/Lendable/sloth/commit/8d1d319215b60b0c4324f8adc6fd7cc3b26be9c4))

## [0.2.1](https://github.com/Lendable/sloth/compare/0.2.0...0.2.1) (2025-06-13)


### Bug Fixes

* **deps:** Update dependency @actions/core to v1.11.1 ([#90](https://github.com/Lendable/sloth/issues/90)) ([75b9566](https://github.com/Lendable/sloth/commit/75b956615dbc51d7851573ed0c8032c20f69b6b5))

## [0.2.0](https://github.com/Lendable/sloth/compare/0.1.3...0.2.0) (2024-05-02)


### Features

* Increase default interval from 5s to 10s ([#44](https://github.com/Lendable/sloth/issues/44)) ([a2ae61f](https://github.com/Lendable/sloth/commit/a2ae61fbabe2e93a6da690016bf3972d1c8b4098))
* Increase default timeout from 300s to 600s ([#43](https://github.com/Lendable/sloth/issues/43)) ([81df647](https://github.com/Lendable/sloth/commit/81df647164e88bfb2cc9e0e1421ae5643b24374f))

## [0.1.3](https://github.com/Lendable/sloth/compare/0.1.2...0.1.3) (2024-05-02)


### Bug Fixes

* Graceful error handling in main loop ([#30](https://github.com/Lendable/sloth/issues/30)) ([138bbb3](https://github.com/Lendable/sloth/commit/138bbb397c0bed5d1a39f2c5af21dd3535e3a9d6))
