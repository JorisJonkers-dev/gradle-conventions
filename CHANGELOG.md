# Changelog

## [0.7.5](https://github.com/JorisJonkers-dev/gradle-conventions/compare/v0.7.4...v0.7.5) (2026-12-25)


### Bug Fixes

* **deps:** update dependency org.jetbrains.kotlin:kotlin-gradle-plugin to v2.4.20 [security] ([#69](https://github.com/JorisJonkers-dev/gradle-conventions/issues/69)) ([9a082d4](https://github.com/JorisJonkers-dev/gradle-conventions/commit/9a082d4ddecb479014761cec7fa5d082e6ac24d9))
* **deps:** update dependency org.springframework.boot:spring-boot-gradle-plugin to v4.2.1 ([#80](https://github.com/JorisJonkers-dev/gradle-conventions/issues/80)) ([120695d](https://github.com/JorisJonkers-dev/gradle-conventions/commit/120695d6ea4ca62f3cb8089ae4ee84f6628a344b))
* **deps:** update minor and patch dependencies ([#71](https://github.com/JorisJonkers-dev/gradle-conventions/issues/71)) ([42a8ce4](https://github.com/JorisJonkers-dev/gradle-conventions/commit/42a8ce449b749c1adeddbee4e294216565544f20))
* **deps:** update minor and patch dependencies to v2.0.0-alpha.8 ([#77](https://github.com/JorisJonkers-dev/gradle-conventions/issues/77)) ([f569594](https://github.com/JorisJonkers-dev/gradle-conventions/commit/f5695943af1c0910a7d71e8048ffd3cafd371eb4))

## [0.7.4](https://github.com/JorisJonkers-dev/gradle-conventions/compare/v0.7.3...v0.7.4) (2026-11-20)


### Bug Fixes

* **ci:** cancel superseded runs and skip label events ([#60](https://github.com/JorisJonkers-dev/gradle-conventions/issues/60)) ([87a460f](https://github.com/JorisJonkers-dev/gradle-conventions/commit/87a460f7c8068f350f67da1f10e626335aa1f8f7))

## [0.7.3](https://github.com/JorisJonkers-dev/gradle-conventions/compare/v0.7.2...v0.7.3) (2026-11-20)


### Bug Fixes

* **ci:** pass the packages proxy token to the Gradle wrapper in the publish jobs ([#62](https://github.com/JorisJonkers-dev/gradle-conventions/issues/62)) ([036294f](https://github.com/JorisJonkers-dev/gradle-conventions/commit/036294f5509412a0064d5eb7c0c566e53d87209f))

## [0.7.2](https://github.com/JorisJonkers-dev/gradle-conventions/compare/v0.7.1...v0.7.2) (2026-11-12)


### Bug Fixes

* **hygiene:** never cancel a run of the required hygiene checks ([#56](https://github.com/JorisJonkers-dev/gradle-conventions/issues/56)) ([08a9797](https://github.com/JorisJonkers-dev/gradle-conventions/commit/08a979772a1cbc91043ec691e26b31a45135428d))

## [0.7.1](https://github.com/JorisJonkers-dev/gradle-conventions/compare/v0.7.0...v0.7.1) (2026-08-27)


### Bug Fixes

* renormalize gradlew.bat line endings ([#32](https://github.com/JorisJonkers-dev/gradle-conventions/issues/32)) ([174c2b3](https://github.com/JorisJonkers-dev/gradle-conventions/commit/174c2b3c35ab1f4f35eb1d8b5bc1acf7819f93ab))

## [0.7.0](https://github.com/JorisJonkers-dev/gradle-conventions/compare/v0.6.0...v0.7.0) (2026-07-01)


### Features

* **ktlint:** exclude vendored .github-workflows tree by default ([#21](https://github.com/JorisJonkers-dev/gradle-conventions/issues/21)) ([1fd788c](https://github.com/JorisJonkers-dev/gradle-conventions/commit/1fd788caf724f5b7338c061b6e9f85c85dab7ab3))

## [0.6.0](https://github.com/JorisJonkers-dev/gradle-conventions/compare/v0.5.6...v0.6.0) (2026-07-01)


### Features

* enforce warnings-as-errors for Kotlin conventions ([#19](https://github.com/JorisJonkers-dev/gradle-conventions/issues/19)) ([8208540](https://github.com/JorisJonkers-dev/gradle-conventions/commit/82085407f132abacbc76532b5c2193d862fd2076))

## [0.5.6](https://github.com/JorisJonkers-dev/gradle-conventions/compare/v0.5.5...v0.5.6) (2026-06-30)


### Bug Fixes

* **testing:** bump JaCoCo to 0.8.13 for Kotlin value-class coverage ([#16](https://github.com/JorisJonkers-dev/gradle-conventions/issues/16)) ([9f33fdf](https://github.com/JorisJonkers-dev/gradle-conventions/commit/9f33fdfce8d40b1e156fc7482668d5051fd2c893))

## [0.5.5](https://github.com/JorisJonkers-dev/gradle-conventions/compare/v0.5.4...v0.5.5) (2026-06-29)


### Bug Fixes

* continue after published coordinate conflicts ([#13](https://github.com/JorisJonkers-dev/gradle-conventions/issues/13)) ([d247435](https://github.com/JorisJonkers-dev/gradle-conventions/commit/d247435b4411d60688661333ede65204eaa51092))

## [0.5.4](https://github.com/JorisJonkers-dev/gradle-conventions/compare/v0.5.3...v0.5.4) (2026-06-29)


### Bug Fixes

* publish only missing package coordinates ([d7246a3](https://github.com/JorisJonkers-dev/gradle-conventions/commit/d7246a389d9d29f99c69fb6a2693993f94df7d9b))

## [0.5.3](https://github.com/JorisJonkers-dev/gradle-conventions/compare/v0.5.2...v0.5.3) (2026-06-29)


### Bug Fixes

* skip existing package publishes ([#9](https://github.com/JorisJonkers-dev/gradle-conventions/issues/9)) ([c31aa1b](https://github.com/JorisJonkers-dev/gradle-conventions/commit/c31aa1b702839ca0f2b653c0a1e99ddf8d30a39c))

## [0.5.2](https://github.com/JorisJonkers-dev/gradle-conventions/compare/v0.5.1...v0.5.2) (2026-06-29)


### Bug Fixes

* bump reusable workflow pins ([80ff2bc](https://github.com/JorisJonkers-dev/gradle-conventions/commit/80ff2bc28d38d35933b04eef8f44a2817c229d55))

## [0.5.1](https://github.com/JorisJonkers-dev/gradle-conventions/compare/v0.5.0...v0.5.1) (2026-06-29)


### Bug Fixes

* add shared JVM test warning args ([#5](https://github.com/JorisJonkers-dev/gradle-conventions/issues/5)) ([dc99ae2](https://github.com/JorisJonkers-dev/gradle-conventions/commit/dc99ae29f95fa5233e54b64fd5c0bbce11f2fde8))

## [0.5.0](https://github.com/JorisJonkers-dev/gradle-conventions/compare/v0.4.0...v0.5.0) (2026-06-28)


### Features

* publish JorisJonkers Gradle convention plugin ids ([#3](https://github.com/JorisJonkers-dev/gradle-conventions/issues/3)) ([a19a301](https://github.com/JorisJonkers-dev/gradle-conventions/commit/a19a301adc2bc5a2d7bfa1d21f451115193288d7))

## [0.4.0](https://github.com/ExtraToast/gradle-conventions/compare/v0.3.0...v0.4.0) (2026-06-09)


### Features

* configurable kotlin/spring/test conventions (round 3) ([#11](https://github.com/ExtraToast/gradle-conventions/issues/11)) ([d2e0ebd](https://github.com/ExtraToast/gradle-conventions/commit/d2e0ebd9f17983ef0d163a21e66dcbe4c14040d5))
