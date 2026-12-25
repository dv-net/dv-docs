# Changelog

## [Unreleased]

## [0.0.25] - 2026-12-25

- docs: the seed phrase is no longer described as a download from the merchant panel; it is shown with `dv-signer admin export-mnemonic` on the signer host. The private-key export FAQ is removed: an address private key is derived from that seed [DNS-567]

## [0.0.24] - 2026-12-18

- feat: document the installation with dv-signer (one server or a separate signer server, master password, unlock, backups) and the upgrade to dv-signer (steps, checks after it, `wipe-secrets`, deleting the backup, later updates, payouts from the processing wallet with `policy.external.processing_payout`), update the modules page with dv-signer; all locales

## [0.0.23] - 2026-11-20

- feat: document external refunds, dirty wallet addresses, and store-wide currency rates

## [0.0.22] - 2026-06-15

- feat: redirect `/` to browser locale with `/en/` fallback; require locale prefix in docs URLs [DV-4365]

## [0.0.21] - 2026-06-11

- feat: add TRON processing documentation pages (settings and network overview) for all supported locales [DV-4278]
- fix: move recovery onboarding guides to FAQ and sync TRON fee/energy updates across locales [DV-4278]
- feat: add and localize onboarding recovery guides (wrong-network deposit, key export, seed phrase, wallet import) [DV-4289]
- fix: remove unnecessary translations from the connecting-payment-form-without-api page [DV-4160]
- feat: add Advanced Troubleshooting section and “Re-reading a Block from Blockchain” page (all locales) [DV-4240]

## [0.0.20]

- feat: add proxying requests to exchanges documentation
- fix: curl output in two endpoints has been fixed [DV-4067]
- fix: gtag connection has been changed [DV-3975]

## [0.0.19] - 2025-11-26

- update: update python docs and add telegram example
- feat: add extended route docs
- feat: link to the simple payment form demo

## [0.0.18] - 2025-11-18

- update: added translations for architecture note and system requirements

## [0.0.17] - 2025-11-17

- docs: update packages and services section, remove dv-env reference

## [0.0.16] - 2025-11-17

- feat: added zoom when clicking on an image in docs [DV-3752]
- remove: remove unnecessary page about integration

## [0.0.15] - 2025-11-11

- docs: documentation about unconfirmed transactions
- fix: minor fixes

## [0.0.14] - 2025-11-06

- feat: add SDK js-sdk and php sdk
- fix: improved documentation - fixed typos, text wrapping, and formatting

## [0.0.13] - 2025-10-13

- docs: add docker setup instructions

## [0.0.12] - 2025-10-10

- fix: minor fixes

## [0.0.11] - 2025-10-10

- feat: added cloud and on-premises info

## [0.0.10] - 2025-10-08

- feat: added integration examples [DV-3369]

## [0.0.9] - 2025-09-30

- feat: added secure nginx configuration [DV-3408]
- feat: added api.dv.net logging [DV-3372]

## [0.0.8] - 2025-09-16

- feat: added security section [DV-3288]
- update: updated documentation [DV-2787]
- feat: added Russian translation for "Delete withdrawal from processing" [DV-2816]
- feat: added screenshots to "Creating deposit wallets" guide [DV-2673]
- feat: added new screenshots for Binance integration [DV-2690]
- fix: updated translation and documentation generation, fixed ID bug [DV-2579]
- feat: added select component for array type in POST requests [DV-2585]
- feat: added new screenshots for Bybit integration [DV-2694]
- feat: added new exchanges integration page [DV-3067]
- update: updated documentation [DV-3062]
- update: updated system requirements [DV-2252]

## [0.0.7] - 2025-07-10

- fix: fixed images [DV-2137]
- fix: fixed Russian text and updated title anchors for exchanges connection page [DV-2129]
- update: updated API documentation [DV-2266]
- feat: added custom Google Analytics tag [DV-2255]
- feat: added scroll functionality for exchange anchors [DV-2194]
- update: updated integration instructions [DV-2267]
- feat: added descriptions for webhook parameters [DV-2439]
- fix: fixed text in payment form without API guide [DV-2242]
- feat: added new exchange integration guides: Bybit, Gate.io, MEXC [DV-2344]
- fix: fixed documentation text [DV-2521]
- fix: fixed exchange integration text [DV-2689]
- fix: fixed webhooks documentation text [DV-2675]
- fix: fixed Gate.io link [DV-2728]
- update: updated MEXC guide, added KuCoin tutorial [DV-2731]

## [0.0.6] - 2025-05-26

- feat: added new documentation section [DV-1458]
- refactor: migrated to remote vpoa library, updated language selector [DV-1980]
- feat: added German and Estonian language support [DV-1870]
- feat: added system translation integration in library [DV-2000]
- feat: added new documentation topic [DV-2007]
- feat: added topic-based translations to documentation [DV-2014]
- update: updated language selector [DV-2038]
- fix: fixed Binance PNG images [DV-2054]
- feat: added new documentation topic [DV-2081]
- fix: improved JSON formatting [DV-2064]
- refactor: replaced "dvpay" with "dv-net" in all links [DV-2097]

## [0.0.4] - 2025-04-25

- feat: added English translations [DV-1866]
- fix: fixed Russian text [DV-1871]
- fix: generated new documentation, fixed script paths, updated Russian translations [DV-1889]

## [0.0.3] - 2025-04-22

- fix: fixed startup redirect, refactored code [DV-1474]
- feat: added Google Analytics integration [DV-1522]
- feat: added logo, favicon, and English installation instructions [DV-1641]
- refactor: updated project structure, refactored code, added README [DV-1526]

## [0.0.2] - 2025-03-20

- feat: added new documentation
- feat: added translations for prev/next navigation buttons [DV-1260]
- fix: fixed navbar styles [DV-1261]

## [0.0.1] - 2025-02-28

- feat: added menu items translation [DV-1256]
- feat: added documentation articles [DV-1188]
- feat: added CI/CD pipeline [DV-1122]
- feat: added server directive configuration [DV-1049]
- fix: synchronized regions and locales [DV-1048]
- refactor: moved vitepress-openapi to local repository [DV-1047]
- feat: initial project setup [DV-972]
