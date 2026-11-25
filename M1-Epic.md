## Epic E1: Core ShareMate Experience — M1

**Statement:** As a ShareMate user, I want to securely sign in, create or join a household, and manage my fridge inventory, so that I can easily keep track of my food, share it with my household members and reduce food waste.

**Tracking issue:** [#152](https://github.com/ShareMate-Swent/sharemate/issues/152) — Epic: Shared Fridge Management — M1 (closed).
**Milestone:** M1 (Sprints 1–2).

Every link below goes to the GitHub issue or pull request that tracks the work. User stories are listed with their US number and their issue. Pull requests are grouped under the story they implement. Pull requests closed without merge are not listed.

### User Stories

#### 1. Authentication

* **US-1 [#8](https://github.com/ShareMate-Swent/sharemate/issues/8) - User Authentication (Sign up & Log in):** As a user, I want to register, log in and log out with my email and password, so that my data is protected.
  * Tasks 1.1 to 1.5: [#53](https://github.com/ShareMate-Swent/sharemate/issues/53) [#54](https://github.com/ShareMate-Swent/sharemate/issues/54) [#55](https://github.com/ShareMate-Swent/sharemate/issues/55) [#56](https://github.com/ShareMate-Swent/sharemate/issues/56) [#57](https://github.com/ShareMate-Swent/sharemate/issues/57) [#58](https://github.com/ShareMate-Swent/sharemate/issues/58) [#59](https://github.com/ShareMate-Swent/sharemate/issues/59) [#60](https://github.com/ShareMate-Swent/sharemate/issues/60)
  * PRs: [#46](https://github.com/ShareMate-Swent/sharemate/pull/46) authentication repository, [#47](https://github.com/ShareMate-Swent/sharemate/pull/47) authentication ViewModel, [#48](https://github.com/ShareMate-Swent/sharemate/pull/48) email forms, [#50](https://github.com/ShareMate-Swent/sharemate/pull/50) connect authentication to the app, [#51](https://github.com/ShareMate-Swent/sharemate/pull/51) Figma welcome screen, [#113](https://github.com/ShareMate-Swent/sharemate/pull/113) welcome screen constraints fix
* **US-19 [#95](https://github.com/ShareMate-Swent/sharemate/issues/95) - Sign in with Google:** As a user, I want to sign in with my Google account, so that I can access the app without creating a new password.
  * Tasks 19.1 to 19.4: [#100](https://github.com/ShareMate-Swent/sharemate/issues/100) [#101](https://github.com/ShareMate-Swent/sharemate/issues/101) [#102](https://github.com/ShareMate-Swent/sharemate/issues/102) [#103](https://github.com/ShareMate-Swent/sharemate/issues/103)
  * PRs: [#112](https://github.com/ShareMate-Swent/sharemate/pull/112) Google sign-in

#### 2. Household Management

* **US-2 [#9](https://github.com/ShareMate-Swent/sharemate/issues/9) - Household Creation & Joining:** As a user, I want to create a household or join one with an invite code, so that I can share a fridge with my flatmates.
  * Tasks: [#31](https://github.com/ShareMate-Swent/sharemate/issues/31) [#32](https://github.com/ShareMate-Swent/sharemate/issues/32) [#33](https://github.com/ShareMate-Swent/sharemate/issues/33) [#34](https://github.com/ShareMate-Swent/sharemate/issues/34) [#79](https://github.com/ShareMate-Swent/sharemate/issues/79) [#85](https://github.com/ShareMate-Swent/sharemate/issues/85)
  * PRs: [#43](https://github.com/ShareMate-Swent/sharemate/pull/43) User and Household models, [#45](https://github.com/ShareMate-Swent/sharemate/pull/45) household creation, [#67](https://github.com/ShareMate-Swent/sharemate/pull/67) [#68](https://github.com/ShareMate-Swent/sharemate/pull/68) join household screen, [#70](https://github.com/ShareMate-Swent/sharemate/pull/70) join with invite-code lookup, [#71](https://github.com/ShareMate-Swent/sharemate/pull/71) household choice screen, [#72](https://github.com/ShareMate-Swent/sharemate/pull/72) Firestore security rules, [#73](https://github.com/ShareMate-Swent/sharemate/pull/73) emulator tests of the rules, [#81](https://github.com/ShareMate-Swent/sharemate/pull/81) membership gate, [#82](https://github.com/ShareMate-Swent/sharemate/pull/82) onboarding after sign-in, [#107](https://github.com/ShareMate-Swent/sharemate/pull/107) Figma mockups
* **US-18 [#87](https://github.com/ShareMate-Swent/sharemate/issues/87) - Leave a Household:** As a user, I want to leave my household, so that I can stop sharing a fridge I no longer belong to.
  * Tasks 18.1 to 18.4: [#96](https://github.com/ShareMate-Swent/sharemate/issues/96) [#97](https://github.com/ShareMate-Swent/sharemate/issues/97) [#98](https://github.com/ShareMate-Swent/sharemate/issues/98) [#99](https://github.com/ShareMate-Swent/sharemate/issues/99)
  * PRs: [#108](https://github.com/ShareMate-Swent/sharemate/pull/108) leave household in the repository and rules, [#115](https://github.com/ShareMate-Swent/sharemate/pull/115) Leave household action in Settings

#### 3. Fridge Inventory

* **US-16 [#23](https://github.com/ShareMate-Swent/sharemate/issues/23) - App Navigation:** As a user, I want to move between the app screens, so that I can reach every feature.
  * Tasks: [#29](https://github.com/ShareMate-Swent/sharemate/issues/29) [#30](https://github.com/ShareMate-Swent/sharemate/issues/30)
  * PRs: [#39](https://github.com/ShareMate-Swent/sharemate/pull/39) app navigation
* **Create fridge [#27](https://github.com/ShareMate-Swent/sharemate/issues/27):** As a household member, I want a fridge for my household, so that the items have a place to live.
  * PRs: [#64](https://github.com/ShareMate-Swent/sharemate/pull/64) create fridge, [#120](https://github.com/ShareMate-Swent/sharemate/pull/120) wire the fridge screen to its ViewModel ([#89](https://github.com/ShareMate-Swent/sharemate/issues/89))
* **US-4 [#11](https://github.com/ShareMate-Swent/sharemate/issues/11) - Add Item Manually to Fridge:** As a user, I want to add a food item with a name, category, quantity and expiry date, so that my inventory stays up to date.
  * PRs: [#74](https://github.com/ShareMate-Swent/sharemate/pull/74) manual item entry, [#121](https://github.com/ShareMate-Swent/sharemate/pull/121) quantity input, [#122](https://github.com/ShareMate-Swent/sharemate/pull/122) fridge controls extracted
* **Item data and storage:** [#42](https://github.com/ShareMate-Swent/sharemate/issues/42) items and receipts data representation, [#28](https://github.com/ShareMate-Swent/sharemate/issues/28) item repository on Firebase.
  * PRs: [#41](https://github.com/ShareMate-Swent/sharemate/pull/41) item and receipt classes, [#69](https://github.com/ShareMate-Swent/sharemate/pull/69) Firestore persistence, [#77](https://github.com/ShareMate-Swent/sharemate/pull/77) Firebase fix
* **Expiry date fix [#130](https://github.com/ShareMate-Swent/sharemate/issues/130):** PR [#132](https://github.com/ShareMate-Swent/sharemate/pull/132) refactors the expiry date handling and status logic.

#### 4. Item Management & Offline Support

* **US-10 [#17](https://github.com/ShareMate-Swent/sharemate/issues/17) - Edit, Consume or Discard an Item:** As a user, I want to edit an item, mark it as eaten or thrown away, or delete it after confirmation, even offline, so that the inventory always reflects reality.
  * Task 10.5: [#117](https://github.com/ShareMate-Swent/sharemate/issues/117) restore the edit dialog UI tests
  * PRs: [#83](https://github.com/ShareMate-Swent/sharemate/pull/83) item mutations and offline repository, [#105](https://github.com/ShareMate-Swent/sharemate/pull/105) edit UI and ViewModel, [#111](https://github.com/ShareMate-Swent/sharemate/pull/111) eaten and discarded actions, [#116](https://github.com/ShareMate-Swent/sharemate/pull/116) offline permanent deletion, [#119](https://github.com/ShareMate-Swent/sharemate/pull/119) edit dialog test coverage
* **Remove Item from Fridge [#63](https://github.com/ShareMate-Swent/sharemate/issues/63):** As a user, I want to delete an item permanently after confirmation.
  * PRs: [#75](https://github.com/ShareMate-Swent/sharemate/pull/75) remove item from fridge
* **US-11 [#18](https://github.com/ShareMate-Swent/sharemate/issues/18) - Filter and Sort Items:** As a user, I want to sort items by name or expiry date and filter them by category or owner, so that I find what I need quickly.
  * PRs: [#62](https://github.com/ShareMate-Swent/sharemate/pull/62) sorting and filtering in the ViewModel

#### 5. Food Images

* **Food images [#44](https://github.com/ShareMate-Swent/sharemate/issues/44) [#134](https://github.com/ShareMate-Swent/sharemate/issues/134) [#135](https://github.com/ShareMate-Swent/sharemate/issues/135) [#136](https://github.com/ShareMate-Swent/sharemate/issues/136):** As a user, I want each item to show a food image with a loading state and a fallback, so that the fridge is easy to scan visually.
  * PRs: [#49](https://github.com/ShareMate-Swent/sharemate/pull/49) Openverse image search, [#66](https://github.com/ShareMate-Swent/sharemate/pull/66) image selection rules, [#78](https://github.com/ShareMate-Swent/sharemate/pull/78) images on fridge cards, [#80](https://github.com/ShareMate-Swent/sharemate/pull/80) images research, [#128](https://github.com/ShareMate-Swent/sharemate/pull/128) image lookup timeout fix
* **Still open: [#93](https://github.com/ShareMate-Swent/sharemate/issues/93)** Finish item images: display and persistence.

#### 6. Quality, CI & Delivery

* **Continuous integration:** [#52](https://github.com/ShareMate-Swent/sharemate/issues/52) instrumented tests on the Android and Firebase emulators.
  * PRs: [#1](https://github.com/ShareMate-Swent/sharemate/pull/1) CI workflow for tests and linting, [#2](https://github.com/ShareMate-Swent/sharemate/pull/2) SonarCloud, [#61](https://github.com/ShareMate-Swent/sharemate/pull/61) emulator tests in CI
* **End-to-end tests:** [#91](https://github.com/ShareMate-Swent/sharemate/issues/91) main user flow tests.
  * PRs: [#126](https://github.com/ShareMate-Swent/sharemate/pull/126) end-to-end tests, [#127](https://github.com/ShareMate-Swent/sharemate/pull/127) edit test image selector fix
* **Installable APK:** [#90](https://github.com/ShareMate-Swent/sharemate/issues/90) publish the APK from CI, [#104](https://github.com/ShareMate-Swent/sharemate/issues/104) CI fix, [#123](https://github.com/ShareMate-Swent/sharemate/issues/123) APK test, [#125](https://github.com/ShareMate-Swent/sharemate/issues/125) app icon.
  * PRs: [#118](https://github.com/ShareMate-Swent/sharemate/pull/118) signed debug APK, [#129](https://github.com/ShareMate-Swent/sharemate/pull/129) app icon and name
* **Unfinished screens [#92](https://github.com/ShareMate-Swent/sharemate/issues/92):** a "not yet supported" message is shown for screens and actions that are not built yet.
* **Code cleaning [#65](https://github.com/ShareMate-Swent/sharemate/issues/65):** PR [#76](https://github.com/ShareMate-Swent/sharemate/pull/76) untracks local configuration and build files.
* **Documentation and design:** [#24](https://github.com/ShareMate-Swent/sharemate/issues/24) architecture diagram ([#88](https://github.com/ShareMate-Swent/sharemate/issues/88) Sprint 2 update), [#25](https://github.com/ShareMate-Swent/sharemate/issues/25) Figma mockups ([#109](https://github.com/ShareMate-Swent/sharemate/issues/109) [#94](https://github.com/ShareMate-Swent/sharemate/issues/94) M1 version), [#37](https://github.com/ShareMate-Swent/sharemate/issues/37) README.
  * PRs: [#6](https://github.com/ShareMate-Swent/sharemate/pull/6) Figma link, [#38](https://github.com/ShareMate-Swent/sharemate/pull/38) [#40](https://github.com/ShareMate-Swent/sharemate/pull/40) README, [#133](https://github.com/ShareMate-Swent/sharemate/pull/133) [#149](https://github.com/ShareMate-Swent/sharemate/pull/149) architecture diagram link
* **Scrum:** [#7](https://github.com/ShareMate-Swent/sharemate/issues/7) test backlog, [#84](https://github.com/ShareMate-Swent/sharemate/issues/84) Scrum Master retrospective, [#86](https://github.com/ShareMate-Swent/sharemate/issues/86) individual retrospective.

### Acceptance Criteria

* Users can register and sign in with email/password or Google, and log out.
* Authenticated users can create, join or leave a household and reach the right private or shared fridge.
* Food items can be created, viewed, edited, sorted and filtered.
* Items marked as eaten or discarded leave the active inventory without being permanently deleted; permanent deletion needs a confirmation.
* Item changes made offline are synchronised when the connection returns.
* Firestore security rules protect user and household data, and are covered by emulator tests.
* Core functionality is covered by automated tests, and an installable APK is published from CI.

### M1 Outcome

By the end of M1, the core ShareMate experience works: Firebase Authentication with Google Sign-In, household management, and a reactive fridge inventory with offline-compatible item operations. This is the foundation for [M2](M2-Epic): barcode and receipt scanning, shared expenses, notifications and personal photos.

### Notes

* Two stories that appear in the M1 epic description were tracked under the **M2** milestone: US-3 Offline Virtual Fridge View ([#10](https://github.com/ShareMate-Swent/sharemate/issues/10)) and US-17 Images of items in the fridge ([#26](https://github.com/ShareMate-Swent/sharemate/issues/26)). Their M1 work is in the pull requests listed above ([#83](https://github.com/ShareMate-Swent/sharemate/pull/83) [#116](https://github.com/ShareMate-Swent/sharemate/pull/116) for offline, [#78](https://github.com/ShareMate-Swent/sharemate/pull/78) for images).
