<!-- Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com> -->

# Onboarding

This page takes you from a fresh clone to your first merged PR. It is written for humans and for
AI agents: an agent should read it together with
[AGENTS.md](https://github.com/ShareMate-Swent/sharemate/blob/main/AGENTS.md).

## 1. Get the app running (about 30 minutes)

1. Install Android Studio, JDK 17 and the Android SDK 34. For instrumented tests and Cloud
   Functions, also Node.js 22 and the Firebase CLI (`npm install -g firebase-tools`).
2. Clone `ShareMate-Swent/sharemate` and open it in Android Studio. `app/google-services.json` is
   committed, so the app talks to the team's Firebase project with no extra setup.
3. Run the `app` configuration on an emulator with Google Play services (API 34 or 35; Espresso
   tests do not work on API 37 images).
4. Create an account, create a household, add an item, scan a barcode. You now know the main
   flow that the end-to-end tests cover.

Then run the checks once so you know they pass before you change anything:

```bash
./gradlew check
./gradlew ktfmtCheck
```

If `check` fails on a fresh `main`, look at the latest CI run on `main` before debugging: someone
else's merge may have broken it.

## 2. Find your way in the code

Read the README's architecture section first. Then:

| You want to change... | Look in |
|---|---|
| A screen | `ui/<feature>/`: the screen, its ViewModel, `<Feature>Layout` for sizes |
| How data is read or written | `model/<feature>/`: the repository interface and its Firebase implementation |
| Which screen opens when | `ui/navigation/` (`AppNavigation`, `TabGraph`, `AppDeepLinks`) and `ui/household/AuthHouseholdGate` |
| What a user may read or write | `firestore.rules`, `storage.rules` (and their tests in `functions/`) |
| Server-side logic | `functions/` (recipes, finance callables, notifications) |
| Where a repository is created | `MainActivity` (or `ShareMateApplication` for app-scoped objects) |

Before you touch anything that writes shared data, read [Hard parts](Hard-parts) and the
[offline and online policy](https://github.com/ShareMate-Swent/sharemate/blob/main/docs/offline-online-policy.md).

Good first files to read, in this order: `model/item/ItemRepository.kt`, its Firebase
implementation and `FakeItemRepository` in the tests; then the fridge screen and its ViewModel.
They show every convention of the codebase on a feature you have just used.

## 3. Your first change

1. Take an issue assigned to you on the board (or ask the Scrum Master for one). It must be a
   sub-issue of a `[US-n]` user story, with an estimate and a priority.
2. Branch from an up-to-date `main`: `feature/<issue>-<short-name>` (or `bugfix/`,
   `documentation/`).
3. Make the change, with unit tests, following AGENTS.md. Run `./gradlew ktfmtFormat`,
   `./gradlew check` and `./gradlew ktfmtCheck`.
4. Try it in the app as a user would, on your final commit.
5. Open the PR with the template filled in (see
   [Conventions and processes](Conventions-and-processes#pull-requests)), and ask for a reviewer.

## 4. Things that trip up newcomers

- **Instrumented tests** need the Firebase emulators
  (`firebase emulators:start --only auth,firestore,storage,functions --project demo-sharemate-ci`)
  and `--init-script .github/firebase-emulator.init.gradle`; without it, tests that call Cloud
  Functions hit the real project and fail. They also uninstall the app from the emulator.
- **Right after booting an emulator**, the network may not reach the Firebase emulators yet
  (`ConnectException` on port 9099). Wait a few seconds and retry.
- **"Check your internet connection" on sign-up** in the emulator after a network change: restart
  the emulator (or start it with `-dns-server 8.8.8.8`).
- **Dialog tests** do not work under Robolectric (text fields never become idle): put them in
  `androidTest/`.
- **Merging Android code does not deploy Firebase.** Rules, indexes and Cloud Functions are
  deployed separately; see
  [receipt Firestore deployment](https://github.com/ShareMate-Swent/sharemate/blob/main/docs/receipt-firestore-deployment.md)
  and [functions/README.md](https://github.com/ShareMate-Swent/sharemate/blob/main/functions/README.md).
- **`git add .`** pulls in `local.properties` and local agent files. Stage your files by name.
