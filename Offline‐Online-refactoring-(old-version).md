V1 
---

The following is a guide to refactor the project in accordance to the new offline-online policy in docs/offline-online-policy.md.

# Offline policy alignment: work plan

This page splits the work needed to make the code match [`docs/offline-online-policy.md`](../blob/main/docs/offline-online-policy.md). Every task has a number (`OP-nn`), belongs to one **track**, and says what it depends on. Tracks run in parallel; tasks inside a track run in order unless stated otherwise.

The policy is the reference. Section numbers below (§) point to it. Each task removes its own line from section 9 "Known gaps" of the policy when it merges.

## 1. How to work on a task

1. Take a task nobody has, assign it to yourself on its issue, and check its dependencies are merged.
2. Before coding, write in the issue how your design behaves when each dependency fails (offline, server refusal, app killed, retry). Ask the team about any key choice.
3. Branch from `main` and open the PR against `main`. Do not stack PRs. If a task depends on another, wait for the merge.
4. After coding, describe in the PR how the code behaves when each dependency fails or is retried.

### Definition of done (every task)

- The feature works and matches the policy section it names.
- Unit tests for all new code, at least 90% coverage on new code, including failure paths and boundary values.
- A rules change comes with Firestore rules tests covering allowed and refused cases, in a **new test file** (not in the 1400-line `FirestoreSecurityRulesTest.kt`, to avoid conflicts).
- `./gradlew check` and `./gradlew ktfmtCheck` pass. Code covered by emulator tests also passes `./gradlew connectedDebugAndroidTest`.
- MVVM is kept: ViewModels never import Firebase. New logic goes in its own class; do not grow `FridgeViewModel` (1100+ lines).
- Every new public class, function, screen and test tag has KDoc. No literal value left in code: names go in constants or string resources, defined once and shared. Dependencies are mandatory constructor parameters without defaults. Compose state is collected with `collectAsStateWithLifecycle()`.
- SonarCloud gate passes, Minor issues included.
- Every error is handled: logged or shown to the user.
- The PR has: `Closes #N`, assignee, reviewer, label, milestone, and an AI section saying what the agent wrote, what you decided, and what you checked by hand in the app. Tick a checklist item only when it is really done.
- New commits after an approval (merging `main` included) need a new approval before merge.

## 2. Tracks

| Track | Theme | Tasks | Can start | Owner |
|---|---|---|---|---|
| **0** | Tracking and policy wording | OP-00 | now | |
| **A** | Item write path | OP-01, OP-02, OP-03, OP-04, OP-05, OP-06, OP-07 | OP-01, OP-02, OP-03 now | |
| **B** | Chat and settings | OP-08, OP-09, OP-10 | OP-08, OP-10 now | |
| **C** | Sync visibility and infrastructure | OP-11, OP-12, OP-13, OP-14, OP-15 | OP-11, OP-14 now | |
| **D** | Finance foundations (phase 1 and start of phase 2) | OP-16, OP-17, OP-18 | all three now | |
| **E** | Finance writes (phase 2) | OP-19, OP-20, OP-21, OP-22, OP-23 | after OP-17 and OP-18 | |

**Eleven tasks can start the same day, across five tracks:** OP-00, OP-01, OP-02, OP-03, OP-08, OP-10, OP-11, OP-14, OP-16, OP-17, OP-18. Tracks A, B, C and D need at least one person each; track E starts when D has delivered its foundations.

## 3. Dependency map

```
Track 0   OP-00 (independent)

Track A   OP-01 ─┐
          OP-02 ─┼─► OP-04 ─► OP-05
          OP-03 ─┘     └────► OP-06 (optional)
          OP-07 (soft: after OP-01..03, same screen)

Track B   OP-08 ─► OP-09
          OP-10 (independent)

Track C   OP-11 (independent)
          OP-12 (soft: after OP-01..03, same screen) ─► OP-13 ─► OP-15
          OP-14 (audit, independent) ──────────────────────────┘

Track D   OP-16, OP-17, OP-18 (independent of each other)

Track E   OP-17 + OP-18 ─► OP-19 ─► OP-20 ─┐
          OP-17 + OP-18 ─► OP-21 ──────────┼─► OP-23
                           OP-19 ─► OP-22  │
          (OP-20 and OP-21 both required) ─┘
```

"Soft" means it works technically but will cause merge conflicts on `FridgeViewModel.kt` or the fridge screen if it runs at the same time.

## 4. Conflict guide

| Shared file | Tasks that touch it | Rule |
|---|---|---|
| `ui/fridge/FridgeViewModel.kt` | OP-01, OP-02, OP-03, OP-07, OP-12, OP-06 | Each task edits its own function; merge the small ones first |
| `model/item/FirebaseItemRepository.kt` | OP-01, OP-02, OP-03, OP-04, OP-06 | Same: one function each |
| `firestore.rules` | OP-03, OP-04, OP-17 | Keep each change in its own block (items vs ledger) |
| `docs/offline-online-policy.md` | every task (section 9 line) | Edit only your own line |
| `res/values/strings.xml` and feature string files | many | Add strings in a feature file when one exists |

Merge order tip: small PRs first (OP-11, OP-10, OP-03), then medium ones. A branch that conflicts is updated **after** the earlier PR merges, not before, because every update after an approval needs a new approval.

## 5. Decisions needed before starting

| # | Decision | Needed by | Recommendation |
|---|---|---|---|
| D1 | A status write with the **same** value on an eaten or discarded item cannot be refused by rules (see OP-00). Accept it as a harmless no-op, or add a marker field to make it refusable? | OP-00, OP-03 | Accept as a no-op; keep one chat message through the deterministic message id |
| D2 | Source of the "syncing" banner state: aggregate `hasPendingWrites` of all listeners, or `waitForPendingWrites()` | OP-13 | Present both with their failure behaviour in the issue, then decide |
| D3 | Are the +/- buttons in scope? | OP-06 | Optional; do it last if time allows |
| D4 | Keep chat **activity** messages (eaten/discarded, replayed from a durable store) awaiting the server; queue only text messages | OP-08 | Yes |
| D5 | Reopen #387 or create a tracking issue (it closed on merge, but its second criterion, "all implementations follow the rules", is still open) | OP-00 | A tracking issue linking one sub-issue per task |

---

## 6. Task cards

Sizes are rough: **S** under ~150 changed lines, **M** a few hundred, **L** large or risky. File lists are starting points, not an audit.

### Track 0: tracking and policy wording

#### OP-00: Tracking issue and policy wording fix
- **Size:** S. **Depends on:** none. **Policy:** §2.4, §5, §7.
- **Goal:** one tracking issue for this plan, and a policy text that rules can really enforce.
- **Do:**
  1. Create or reopen the tracking issue and one sub-issue per task, with label, milestone and assignee.
  2. Docs-only PR correcting §2.4, §5 and §7. The policy says a second status write on a terminal item is refused "even with the same value". Firestore rules cannot do this: after the write, the item looks the same as before, and `request.resource.data.diff(resource.data).affectedKeys()` does not list a field whose value did not change, so the rules cannot tell "wrote EATEN again" from "did not touch the status". What rules can enforce: **a different value is refused** (`EATEN` then `DISCARDED`, or back to `ACTIVE`). A same-value write is accepted and changes nothing. There is still one chat message, because the activity message id is `itemId:TYPE` (`FridgeViewModel.kt`, `PENDING_ACTIVITY_ID_SEPARATOR`) and only the original sender can rewrite it (`firestore.rules`, chat block).
  3. Rewrite the matching test lines in §7.
- **Done when:** the policy states only what the rules enforce, and the tracking issue lists every task below.

### Track A: item write path

#### OP-01: Queued item creation
- **Size:** S/M. **Depends on:** none. **Policy:** §1 (local first), §3, §9 (items).
- **Goal:** adding an item offline completes at once; the item appears as pending and the dialog never waits for the server.
- **Start from:** `model/item/FirebaseItemRepository.kt` (`addItem` waits on `document.set(...).await()`), `model/item/ItemRepository.kt`, `ui/fridge/FridgeViewModel.kt` (add flow), `ui/fridge/AddItemHost.kt`.
- **Do:**
  - The document id is generated locally (`items.document()`), so submission can return at once with the id. Follow the queued-write pattern already used by `updateItem` and `addItems` (`ItemWrite`).
  - The ViewModel closes the dialog after submission and tracks the confirmation like edits do.
  - Remove the legacy server-confirmed `deleteItem`; use `deleteItemQueued`.
  - The automatic image lookup stays best effort: offline, it is skipped.
- **If it fails:** a refusal before submission (blank name, quantity out of range) keeps the form open with an error, as today. A server refusal later (member removed, rules) shows a message and the item disappears. App killed: the SDK replays the write at the next launch.
- **Tests:** repository unit tests (a never-completing task does not block; invalid input is rejected); ViewModel tests (dialog closes while confirmation is pending; failure message); emulator test: add offline, reconnect, item exists once.
- **Done when:** adding an item offline never leaves the dialog in a saving state.

#### OP-02: Edit writes only the changed fields, atomically
- **Size:** M. **Depends on:** none. **Policy:** §2.2, §2.3, §8.1.
- **Goal:** two members editing different fields offline keep both changes.
- **Start from:** `model/item/FirebaseItemRepository.kt` (`updateItem` always writes name, quantity and expiration date), `model/item/ItemWrite.kt` (`ItemEdit`), `ui/fridge/FridgeViewModel.kt` (`saveEdit` and the opened-draft comparison already used for sharing and category).
- **Do:** compare each field with the value the dialog opened with; send one `update()` with only the changed fields; send nothing when nothing changed. Quantity from the form is the absolute value. Never `set(..., merge)` on an item (it would recreate a deleted one).
- **If it fails:** the whole edit is refused or applied; on refusal the local values revert and the existing edit error is shown. A deleted item shows "This item was deleted".
- **Tests:** each field alone, several fields, no change; emulator test with a second writer (the `adminPatch` pattern): different fields both kept, same field last arrival wins.
- **Done when:** unchanged fields are never written.

#### OP-03: Status transition rule
- **Size:** S/M. **Depends on:** OP-00 (wording and D1). **Policy:** §2.4, §5.
- **Goal:** the first terminal status wins; a later different one is refused.
- **Start from:** `firestore.rules` (item update block), `ui/fridge/FridgeViewModel.kt` (`setItemStatus`, `reportStatusError`), string resources, a new rules test file.
- **Do:** in the item update rule, when the status differs from the stored one, the stored one must be `ACTIVE`. Show a clear message when the write is refused ("already marked as eaten/discarded"). The chat activity is already posted only after a confirmed write.
- **If it fails:** offline, both writes are queued; the first to reach the server wins; the other is refused, the local value reverts to the winner's, and its author sees the message.
- **Tests (rules):** `ACTIVE` to `EATEN` allowed; `EATEN` to `DISCARDED` refused; `EATEN` to `ACTIVE` refused; same value accepted as a no-op; other field edited on a terminal item allowed. Emulator: two clients, one winner, one chat message.
- **Done when:** the rules tests pass and the message is shown on a refused status write.

#### OP-04: `lastEditedBy` and `lastEditedAt`
- **Size:** M/L. **Depends on:** OP-02, OP-03. **Policy:** §2.2, §5.
- **Goal:** every user change records who made it and when (server time).
- **Start from:** `firestore.rules` (item rules), `model/item/Item.kt`, `FirebaseItemRepository.kt` (every writer: `updateItem`, `setItemStatus`, `setItemSharing`, and OP-06 later), `toItemOrNull`.
- **Do:** rules require `lastEditedBy == request.auth.uid` and `lastEditedAt == request.time` for every change except the automatic `image` update; items without these fields stay valid; the parser tolerates missing fields and reads a pending timestamp with the estimate behaviour (`ServerTimestampBehavior.ESTIMATE`).
- **If it fails:** a write with a wrong uid or a client time is refused like any other refusal.
- **Tests (rules):** allowed with the caller's uid and server time; refused with another uid or a client time; the image-only update allowed without them; old items still readable and editable.
- **Done when:** every writer sets both fields and old items still work.

#### OP-05: "Edited by <member>" display
- **Size:** S/M. **Depends on:** OP-04. **Policy:** §2.2.
- **Start from:** `ui/fridge/FridgeProductCard.kt` or the item detail, `model/user/MemberNameRepository.kt`, `ui/fridge/FridgeOwnerNames.kt`.
- **Do:** after sync, show who touched the item last; show the estimated time while pending; show nothing for items without the fields. The attribution is per item, not per field; say so in the KDoc.
- **Tests:** shown, hidden for old items, unknown member name, pending estimated time.

#### OP-06: +/- quantity buttons (optional, decision D3)
- **Size:** M. **Depends on:** OP-04. **Policy:** §2.3.
- **Do:** `increment(+1)` or `increment(-1)` from the card; disabled at 1 and at 9999; the rules already check the result, so no quantity-rule change is needed. Show "The quantity cannot go below 1" or "above 9999" on refusal. **Never re-send an increment from application code and offer no retry**; only the SDK queue replays it.
- **Tests:** two `-1` give `-2` in total; boundary values 0, 1, 9999, 10000; refusal reverts the value; no retry path exists.

#### OP-07: Confirmation before eaten or discarded
- **Size:** S. **Depends on:** soft after OP-01 to OP-03 (same screen). **Policy:** §2.4.
- **Why:** there is no undo, and today `FridgeScreen.kt` calls `setItemStatus` directly while deletion already asks for confirmation.
- **Do:** add a confirmation step for both actions, following the pattern of `requestRemoval`/`confirmRemoval` in its own small class rather than growing `FridgeViewModel`.
- **Tests:** confirm, cancel, double tap, screen recreated while the dialog is open.

### Track B: chat and settings

#### OP-08: Queued chat text messages
- **Size:** M. **Depends on:** none (decision D4). **Policy:** §2.7, §9 (chat).
- **Start from:** `model/chat/FirebaseChatRepository.kt` (`post` and `writeMessage` wait on `set(...).await()`), `ui/chat/ChatViewModel.kt`.
- **Do:** text messages return after SDK submission; the local snapshot already shows the message as pending. **Leave the activity messages (eaten/discarded) as they are**: they are replayed from a durable store and rely on telling a transient failure from a refusal. Incident messages stay online only.
- **If it fails:** a server refusal shows the message as rejected; the app does not retry it.
- **Tests:** a never-completing task does not block sending; refusal handling; activity path unchanged.

#### OP-09: Chat sending indicator and estimated time
- **Size:** S/M. **Depends on:** OP-08. **Policy:** §2.7, §4.
- **Start from:** `ui/chat/ChatListItems.kt`, `ChatComponents.kt`, `ChatClock.kt`, `FirebaseChatRepository.kt` (snapshots with metadata).
- **Do:** read `hasPendingWrites` per message with metadata changes; show a sending indicator and an estimated time until the server time arrives; the order stays by server time.
- **Tests:** pending then confirmed; stable order after sync.

#### OP-10: Queued reminder settings
- **Size:** S. **Depends on:** none. **Policy:** §2.8, §9 (settings).
- **Start from:** `model/user/FirebaseExpirationPreferencesRepository.kt` (`set(..., merge).await()` twice), `ui/settings/NotificationSettingsViewModel.kt`.
- **Do:** submit the write without waiting; settings that cannot be read fall back to defaults through the single shared function.
- **Tests:** write does not block; unreadable settings fall back; boundary values of the shared function (soon window 1 to 60, repeat 0 to 30).

### Track C: sync visibility and infrastructure

#### OP-11: Explicit Firestore cache and `Application` class
- **Size:** S. **Depends on:** none. **Policy:** §4.1, §9 (infrastructure).
- **Why:** the app has no `Application` class and many places call `FirebaseFirestore.getInstance()` (activity and workers). Settings must be applied before the first use.
- **Do:** add an `Application` class (declare it in the manifest) that applies the persistent cache settings through a small injected configurator class. The cache size is a named constant defined once. Pending writes are never evicted; only cached documents are.
- **Tests:** the configurator applies the settings once; it runs before the first use (activity, workers).

#### OP-12: Pending indicator on items
- **Size:** M. **Depends on:** soft after OP-01 to OP-03. **Policy:** §4.
- **Start from:** `FirebaseItemRepository.observeFridgeSync` (already computes `pendingWriteIds`, used today only to replay chat activities), `ui/fridge/FridgeProductCard.kt`.
- **Do:** expose the pending ids to the UI through a **new class**, not through more `FridgeViewModel` state; show the indicator after a short delay (named constant) so it does not flash while online; add an accessibility description.
- **Tests:** pending then synced; delay boundary; indicator removed on rejection.

#### OP-13: Connectivity class and global banner
- **Size:** L. **Depends on:** OP-12 (decision D2). **Policy:** §4, §4.1.
- **Do:** one injected class decides offline and syncing by combining the Android network state with snapshot metadata (`isFromCache`). One global banner shows *offline* and *syncing*; no screen decides on its own. Write the design and its failure behaviour in the issue first.
- **Tests:** the banner follows the network state and `isFromCache`; offline with pending writes; reconnect.

#### OP-14: Audit of the actions blocked offline
- **Size:** S (no code). **Depends on:** none. **Policy:** §3.
- **Do:** for each row of §3, check in the app what happens offline today: disabled with a message, silent button, or hangs. List create or join a household, pseudo change, photo uploads, image lookup, barcode lookup, recipes, receipt backup, sign-in. Output: a table in the issue, then one sub-task per gap.

#### OP-15: Disabled-with-message actions
- **Size:** M, split per screen. **Depends on:** OP-13, OP-14. **Policy:** §1 (principle 4), §3.
- **Do:** use the connectivity class to disable each blocked action with an explanation, never a silent button, and keep manual alternatives (a photo step can be skipped; a barcode product can be entered by hand).
- **Tests:** disabled with a message offline, enabled online, for each action.

### Track D: finance foundations

#### OP-16: Balances derived from the cache
- **Size:** M. **Depends on:** none. **Policy:** §2.6, §9 (finances).
- **Start from:** `model/finance/FirestoreHouseholdFinanceRepository.kt`, `FirestoreFinanceSnapshots.kt` (`isServerConfirmed`), `HouseholdFinanceSnapshot.kt`, `ui/finance/BalancesUiState.kt` (`Offline`), `BalancesScreen.kt`.
- **Do:** compute balances from cached data on every device; label them *provisional* while a write is pending or the data comes from the cache; keep an offline state only when there is no data at all.
- **Tests:** cached balances shown offline; provisional label; empty cache.

#### OP-17: Ledger rules and rules tests
- **Size:** M. **Depends on:** none. **Policy:** §2.6, §5, §8.2.
- **Start from:** `firestore.rules` (expenses and settlements blocks; today `allow write: if false`).
- **Do:** create-only writes; author against `request.auth.uid`; the author and every participant belong to the household; positive and capped amounts (`MAX_PURCHASE_CENTS`); non-empty participants; `createdAt` against `request.time`; edit and void by the author only, limited to the allowed fields. The Cloud Functions keep working because the Admin SDK bypasses rules. Rules deployment is a separate step: agree on when with the team.
- **Tests (rules, new file):** every allowed and refused case above, including a non-member participant, a negative amount, an over-cap amount, an edit by another member, a forbidden field change.

#### OP-18: Ledger data model and shared split function
- **Size:** M. **Depends on:** none. **Policy:** §2.6, §9 (finances).
- **Start from:** `model/finance/SharedExpense.kt` (stores explicit `shares`, strict parsing), `BalanceCalculator.kt`, `FinanceFields.kt`, `ui/staging/PurchaseReview.kt` (the equal split, sorted by user id).
- **Do:** new shape with total and participants plus author fields and `voidedAt`; keep reading old documents that store `shares`; move the equal split into one shared function used by the preview and the calculator (order by user id, remainder cents to the first members); the calculator ignores invalid records and flags them, and excludes voided ones.
- **Tests:** remainder distribution, one participant, many participants, total of 1 cent; legacy `shares` documents; invalid records flagged; voided excluded and restored included.

### Track E: finance writes (phase 2)

#### OP-19: Direct expense writes
- **Size:** M. **Depends on:** OP-17, OP-18. **Policy:** §2.6, §8.2.
- **Do:** a repository that creates an expense with a client-generated id by a **create-only** write. When the outcome is uncertain, read the document by id: if it exists, the creation is done and nothing is rewritten (so `createdAt` never moves); if it does not exist and no write is pending, create it again with the same id and payload.
- **Tests:** replay creates one record; an edit or void before the check does not turn into a rejection; refusal handling.

#### OP-20: Migrate expense callers, the purchase journal and the marker
- **Size:** L (highest risk). **Depends on:** OP-19. **Policy:** §9 (finances).
- **Start from:** `model/staging/ReceiptSynchronization.kt`, `ReceiptSyncWorker.kt`, `ui/receipts/InventorySaveViewModel.kt`, `ReceiptHistoryViewModel.kt`, `model/receipt/ReceiptDepartureSync.kt`, the `expenseSubmissions` marker (referenced by the `receiptBackups` rule in `firestore.rules`).
- **Do:** move every caller to direct writes **without losing purchases already pending in the journal**; keep the marker pattern coherent with the `receiptBackups` rule; do not touch inventory that is already confirmed.
- **Tests:** a purchase pending before the migration is still sent exactly once; interrupted migration; marker compatibility.

#### OP-21: Direct settlements, void and overpay warning
- **Size:** M/L. **Depends on:** OP-17, OP-18. **Policy:** §2.6, §8.2.
- **Start from:** `model/finance/FirebaseSettlementRepository.kt`, `ui/finance/SettlementViewModel.kt`, `SettlementBalances.kt`.
- **Do:** create settlements by create-only writes; add voiding by the payer (`voidedAt`, restorable by the same author); warn, without blocking, when a settlement exceeds the computed debt.
- **Tests:** void and restore; overpay warning; only the payer can void.

#### OP-22: Edit and void an expense (UI)
- **Size:** M. **Depends on:** OP-19. **Policy:** §2.6.
- **Do:** only the author (the payer) can edit or void; a voided record disappears from balances and can be restored; the UI shows pending and rejected states.
- **Tests:** author-only controls, void, restore, rejected edit.

#### OP-23: Remove the Cloud Functions and deploy
- **Size:** S. **Depends on:** OP-20, OP-21. **Policy:** §8.2.
- **Do:** once nothing calls them, remove `recordExpense`, `recordSettlement` and their client adapters and policy classes (`FirebaseExpenseSubmissionRepository`, `FirebaseSettlementRepository`, `FinanceCallablePolicy`, `functions/expenses.js`, `functions/settlements.js` and their tests); deploy rules first, then the app, then remove the functions.
- **Done when:** no code path calls a finance callable and the policy §9 has no finance line left.


---







V2 

---
The following is a guide to refactor the project in accordance to the new offline-online policy in docs/offline-online-policy.md.

# Offline policy alignment: work plan

This page splits the work needed to make the code match [`docs/offline-online-policy.md`](../blob/main/docs/offline-online-policy.md). Every task has a number (`OP-nn`), belongs to one **track**, and says what it depends on. Tracks run in parallel; tasks inside a track run in order unless stated otherwise.

The policy is the reference. Section numbers below (§) point to it. Each task removes its own line from section 9 "Known gaps" of the policy when it merges.

Warning : we must first start with the phase 1 refactoring and then do the phase 2 (track E and a bit of track D) if we have time.

## 1. How to work on a task

1. Take a task nobody has, assign it to yourself on its issue, and check its dependencies are merged.
2. Before coding, write in the issue how your design behaves when each dependency fails (offline, server refusal, app killed, retry). Ask the team about any key choice.
3. Branch from `main` and open the PR against `main`. Do not stack PRs. If a task depends on another, wait for the merge.
4. After coding, describe in the PR how the code behaves when each dependency fails or is retried.

### Definition of done (every task)

- The feature works and matches the policy section it names.
- Unit tests for all new code, at least 90% coverage on new code, including failure paths and boundary values.
- A rules change comes with Firestore rules tests covering allowed and refused cases, in a **new test file** (not in the 1400-line `FirestoreSecurityRulesTest.kt`, to avoid conflicts).
- `./gradlew check` and `./gradlew ktfmtCheck` pass. Code covered by emulator tests also passes `./gradlew connectedDebugAndroidTest`.
- MVVM is kept: ViewModels never import Firebase. New logic goes in its own class; do not grow `FridgeViewModel` (1100+ lines).
- Every new public class, function, screen and test tag has KDoc. No literal value left in code: names go in constants or string resources, defined once and shared. Dependencies are mandatory constructor parameters without defaults. Compose state is collected with `collectAsStateWithLifecycle()`.
- SonarCloud gate passes, Minor issues included.
- Every error is handled: logged or shown to the user.
- The PR has: `Closes #N`, assignee, reviewer, label, milestone, and an AI section saying what the agent wrote, what you decided, and what you checked by hand in the app. Tick a checklist item only when it is really done.
- New commits after an approval (merging `main` included) need a new approval before merge.

## 2. Tracks

| Track | Theme | Tasks | Can start | Owner |
|---|---|---|---|---|
| **0** | Tracking and policy wording | OP-00 | now | |
| **A** | Item write path | OP-01, OP-02, OP-03, OP-04, OP-05 | OP-01, OP-02, OP-03 now | |
| **B** | Chat and settings | OP-08, OP-09, OP-10 | OP-08, OP-10 now | |
| **C** | Sync visibility and infrastructure | OP-11, OP-12, OP-13, OP-14, OP-15 | OP-11, OP-14 now | |
| **D** | Finance foundations (phase 1 and start of phase 2) | OP-16, OP-17, OP-18 | all three now | |
| **E** | Finance writes (phase 2) | OP-19, OP-20, OP-21, OP-22, OP-23 | after OP-17 and OP-18 | |

**Eleven tasks can start the same day, across five tracks:** OP-00, OP-01, OP-02, OP-03, OP-08, OP-10, OP-11, OP-14, OP-16, OP-17, OP-18. Tracks A, B, C and D need at least one person each; track E starts when D has delivered its foundations.

## 3. Dependency map

```
Track 0   OP-00 (independent)

Track A   OP-01 ─┐
          OP-02 ─┼─► OP-04 ─► OP-05
          OP-03 ─┘

Track B   OP-08 ─► OP-09
          OP-10 (independent)

Track C   OP-11 (independent)
          OP-12 (soft: after OP-01..03, same screen) ─► OP-13 ─► OP-15
          OP-14 (audit, independent) ──────────────────────────┘

Track D   OP-16, OP-17, OP-18 (independent of each other)

Track E   OP-17 + OP-18 ─► OP-19 ─► OP-20 ─┐
          OP-17 + OP-18 ─► OP-21 ──────────┼─► OP-23
                           OP-19 ─► OP-22  │
          (OP-20 and OP-21 both required) ─┘
```

"Soft" means it works technically but will cause merge conflicts on `FridgeViewModel.kt` or the fridge screen if it runs at the same time.

## 4. Conflict guide

| Shared file | Tasks that touch it | Rule |
|---|---|---|
| `ui/fridge/FridgeViewModel.kt` | OP-01, OP-02, OP-03, OP-12 | Each task edits its own function; merge the small ones first (OP-03 only adds a call in the failure branches of `saveEdit` and the sharing change) |
| `model/item/FirebaseItemRepository.kt` | OP-01, OP-02, OP-03, OP-04 | Same: one function each |
| `model/chat/FirebaseChatRepository.kt` | OP-03, OP-08, OP-09 | Same: one function each (OP-03 only touches `stableActivityId`) |
| `firestore.rules` | OP-03, OP-04, OP-17 | Keep each change in its own block (items vs ledger) |
| `docs/offline-online-policy.md` | every task (section 9 line) | Edit only your own line |
| `res/values/strings.xml` and feature string files | many | Add strings in a feature file when one exists |

Merge order tip: small PRs first (OP-11, OP-10, OP-03), then medium ones. A branch that conflicts is updated **after** the earlier PR merges, not before, because every update after an approval needs a new approval.

## 5. Decisions needed before starting

| # | Decision | Needed by | Recommendation |
|---|---|---|---|
| D1 | A status write with the **same** value on an eaten or discarded item cannot be refused by rules (see OP-00). Accept it as a harmless no-op, or add a marker field to make it refusable? | OP-00, OP-03 | **Decided:** accept as a no-op. The marker-field alternative (`statusChangedAt`) is written in the policy in parentheses and stays possible later. One chat message needs a code change: drop the sender id from the activity message id (OP-03) |
| D2 | Source of the "syncing" banner state: aggregate `hasPendingWrites` of all listeners, or `waitForPendingWrites()` | OP-13 | Present both with their failure behaviour in the issue, then decide |
| D3 | Are the +/- buttons in scope? | OP-06 (removed) | **Decided:** no. The buttons are out of scope and OP-06 is removed; a quantity changes only through the edit form |
| D4 | Keep chat **activity** messages (eaten/discarded, replayed from a durable store) awaiting the server; queue only text messages | OP-08 | Yes |
| D5 | Reopen #387 or create a tracking issue (it closed on merge, but its second criterion, "all implementations follow the rules", is still open) | OP-00 | A tracking issue linking one sub-issue per task |

---

## 6. Task cards

Sizes are rough: **S** under ~150 changed lines, **M** a few hundred, **L** large or risky. File lists are starting points, not an audit.

### Track 0: tracking and policy wording

#### OP-00: Tracking issue and policy wording fix
- **Size:** S. **Depends on:** none. **Policy:** §2.4, §5, §7.
- **Goal:** one tracking issue for this plan, and a policy text that rules can really enforce.
- **Do:**
  1. Create or reopen the tracking issue and one sub-issue per task, with label, milestone and assignee.
  2. Docs-only PR correcting §2.4, §5 and §7. The policy says a second status write on a terminal item is refused "even with the same value". Firestore rules cannot do this: after the write, the item looks the same as before, and `request.resource.data.diff(resource.data).affectedKeys()` does not list a field whose value did not change, so the rules cannot tell "wrote EATEN again" from "did not touch the status". What rules can enforce: **a different value is refused** (`EATEN` then `DISCARDED`, or back to `ACTIVE`). A same-value write is accepted and changes nothing (the marker-field alternative `statusChangedAt` is noted in parentheses, not chosen). One chat message is left only if the activity message id stops containing the sender: today `FirebaseChatRepository.stableActivityId` hashes the household, the **sender** and `itemId:TYPE` (`FridgeViewModel.kt`, `PENDING_ACTIVITY_ID_SEPARATOR`), so two members leave two messages. The policy states the target (an id without the sender, rewritable only by the sender of the first message, `firestore.rules`, chat block) and §9 lists the gap; the code change is in OP-03. The same PR describes in §2.5 how a refused item write is explained (see OP-03).
  3. Rewrite the matching test lines in §7.
- **Done when:** the policy states only what the rules enforce, and the tracking issue lists every task below.

### Track A: item write path

OP-06 (the +/- quantity buttons) and OP-07 (the confirmation before eaten or discarded) were removed from the plan, and their numbers are not reused.

#### OP-01: Queued item creation
- **Size:** S/M. **Depends on:** none. **Policy:** §1 (local first), §3, §9 (items).
- **Goal:** adding an item offline completes at once; the item appears as pending and the dialog never waits for the server.
- **Start from:** `model/item/FirebaseItemRepository.kt` (`addItem` waits on `document.set(...).await()`), `model/item/ItemRepository.kt`, `ui/fridge/FridgeViewModel.kt` (add flow), `ui/fridge/AddItemHost.kt`.
- **Do:**
  - The document id is generated locally (`items.document()`), so submission can return at once with the id. Follow the queued-write pattern already used by `updateItem` and `addItems` (`ItemWrite`).
  - The ViewModel closes the dialog after submission and tracks the confirmation like edits do.
  - Remove the legacy server-confirmed `deleteItem`; use `deleteItemQueued`.
  - The automatic image lookup stays best effort: offline, it is skipped.
- **If it fails:** a refusal before submission (blank name, quantity out of range) keeps the form open with an error, as today. A server refusal later (member removed, rules) shows a message and the item disappears. App killed: the SDK replays the write at the next launch.
- **Tests:** repository unit tests (a never-completing task does not block; invalid input is rejected); ViewModel tests (dialog closes while confirmation is pending; failure message); emulator test: add offline, reconnect, item exists once.
- **Done when:** adding an item offline never leaves the dialog in a saving state.

#### OP-02: Edit writes only the changed fields, atomically
- **Size:** M. **Depends on:** none. **Policy:** §2.2, §2.3, §2.5, §8.1.
- **Goal:** two members editing different fields offline keep both changes.
- **Start from:** `model/item/FirebaseItemRepository.kt` (`updateItem` always writes name, quantity and expiration date), `model/item/ItemWrite.kt` (`ItemEdit`), `ui/fridge/FridgeViewModel.kt` (`saveEdit` and the opened-draft comparison already used for sharing and category).
- **Do:** compare each field with the value the dialog opened with; send one `update()` with only the changed fields; send nothing when nothing changed. Quantity from the form is the absolute value. Never `set(..., merge)` on an item (it would recreate a deleted one).
- **If it fails:** the whole edit is refused or applied; on refusal the local values revert and the existing edit error (`fridge_edit_sync_failed`) is shown. The reason ("This item was deleted", "no longer shared") is named by the refusal explainer built in OP-03; until OP-03 merges, the generic message stays.
- **Tests:** each field alone, several fields, no change; emulator test with a second writer (the `adminPatch` pattern): different fields both kept, same field last arrival wins.
- **Done when:** unchanged fields are never written.

#### OP-03: Status transition rule and refusal explanation
- **Size:** M. **Depends on:** OP-00 (wording and D1). **Policy:** §2.4, §2.5, §5.
- **Goal:** the first terminal status wins; a later different one is refused; two members marking the same item eaten leave one chat message; a refused edit, status or sharing write tells the author why.
- **Start from:** `firestore.rules` (item update block), `ui/fridge/FridgeViewModel.kt` (`setItemStatus`, `reportStatusError`, and only the failure branches of `saveEdit` and the sharing change), `model/chat/FirebaseChatRepository.kt` (`stableActivityId`), string resources, a new rules test file.
- **Do:**
  - In the item update rule, when the status differs from the stored one, the stored one must be `ACTIVE`. A same-value write stays accepted (decision D1).
  - Explain the refusal, for every item write (edit, status, sharing). Every refusal by the rules is the same permission-denied error, so after a refused item write read the item from the server once, through a repository method (ViewModels never import Firebase) and in its own small class, not in `FridgeViewModel`. A missing item gives "This item was deleted", a denied read gives "This item is no longer shared with you", and, for a status write only, a terminal status gives "already marked as eaten/discarded". Anything else, or a failed read, gives the generic message of that write (`fridge_edit_sync_failed`, `fridge_status_sync_failed`, ...). That read is never retried. Call the class from the failure branches of the edit, status and sharing writes; the edit keeps its generic message until this task merges (OP-02).
  - Remove the sender id from the activity message id in `stableActivityId`. The second member's activity write is then refused by `isIdenticalActivityReplay` and dropped, as the app already does for a refusal. Messages already posted keep their old ids; nothing is migrated.
  - The chat activity is already posted only after a confirmed write.
- **If it fails:** offline, both writes are queued; the first to reach the server wins; the other is refused, the local value reverts to the winner's, and its author sees the reason. If both members marked the item eaten, both writes are accepted and the second activity message is refused and dropped, so one message is left (the name on it is that of the member whose app posted first).
- **Tests (rules):** `ACTIVE` to `EATEN` allowed; `EATEN` to `DISCARDED` refused; `EATEN` to `ACTIVE` refused; same value accepted as a no-op; other field edited on a terminal item allowed. Emulator: two clients with different statuses leave one winner and one refusal; two clients marking eaten leave one chat message; each refusal reason gives its message (for a status write: terminal, deleted, access lost, failed read; for an edit and a sharing write: deleted, access lost, failed read); the activity id is the same for two senders. Unit tests for the new class and for the id.
- **Done when:** the rules tests pass, a refused edit, status or sharing write shows the message that names its reason, and two members marking the same item eaten leave one chat message.

#### OP-04: `lastEditedBy` and `lastEditedAt`
- **Size:** M/L. **Depends on:** OP-02, OP-03. **Policy:** §2.2, §5.
- **Goal:** every user change records who made it and when (server time).
- **Start from:** `firestore.rules` (item rules), `model/item/Item.kt`, `FirebaseItemRepository.kt` (every writer: `updateItem`, `setItemStatus`, `setItemSharing`), `toItemOrNull`.
- **Do:** rules require `lastEditedBy == request.auth.uid` and `lastEditedAt == request.time` for every change except the automatic `image` update; items without these fields stay valid; the parser tolerates missing fields and reads a pending timestamp with the estimate behaviour (`ServerTimestampBehavior.ESTIMATE`).
- **If it fails:** a write with a wrong uid or a client time is refused like any other refusal.
- **Tests (rules):** allowed with the caller's uid and server time; refused with another uid or a client time; the image-only update allowed without them; old items still readable and editable.
- **Done when:** every writer sets both fields and old items still work.

#### OP-05: "Edited by <member>" display
- **Size:** S/M. **Depends on:** OP-04. **Policy:** §2.2.
- **Start from:** `ui/fridge/FridgeProductCard.kt` or the item detail, `model/user/MemberNameRepository.kt`, `ui/fridge/FridgeOwnerNames.kt`.
- **Do:** after sync, show who touched the item last; show the estimated time while pending; show nothing for items without the fields. The attribution is per item, not per field; say so in the KDoc.
- **Tests:** shown, hidden for old items, unknown member name, pending estimated time.

### Track B: chat and settings

#### OP-08: Queued chat text messages
- **Size:** M. **Depends on:** none (decision D4). **Policy:** §2.7, §9 (chat).
- **Start from:** `model/chat/FirebaseChatRepository.kt` (`post` and `writeMessage` wait on `set(...).await()`), `ui/chat/ChatViewModel.kt`.
- **Do:** text messages return after SDK submission; the local snapshot already shows the message as pending. **Leave the activity messages (eaten/discarded) as they are**: they are replayed from a durable store and rely on telling a transient failure from a refusal (OP-03 changes only their document id, not how they are sent). Incident messages stay online only.
- **If it fails:** a server refusal shows the message as rejected; the app does not retry it.
- **Tests:** a never-completing task does not block sending; refusal handling; activity path unchanged.

#### OP-09: Chat sending indicator and estimated time
- **Size:** S/M. **Depends on:** OP-08. **Policy:** §2.7, §4.
- **Start from:** `ui/chat/ChatListItems.kt`, `ChatComponents.kt`, `ChatClock.kt`, `FirebaseChatRepository.kt` (snapshots with metadata).
- **Do:** read `hasPendingWrites` per message with metadata changes; show a sending indicator and an estimated time until the server time arrives; the order stays by server time.
- **Tests:** pending then confirmed; stable order after sync.

#### OP-10: Queued reminder settings
- **Size:** S. **Depends on:** none. **Policy:** §2.8, §9 (settings).
- **Start from:** `model/user/FirebaseExpirationPreferencesRepository.kt` (`set(..., merge).await()` twice), `ui/settings/NotificationSettingsViewModel.kt`.
- **Do:** submit the write without waiting; settings that cannot be read fall back to defaults through the single shared function.
- **Tests:** write does not block; unreadable settings fall back; boundary values of the shared function (soon window 1 to 60, repeat 0 to 30).

### Track C: sync visibility and infrastructure

#### OP-11: Explicit Firestore cache and `Application` class
- **Size:** S. **Depends on:** none. **Policy:** §4.1, §9 (infrastructure).
- **Why:** the app has no `Application` class and many places call `FirebaseFirestore.getInstance()` (activity and workers). Settings must be applied before the first use. The SDK default already keeps a persistent cache on Android, so pending writes survive a restart today; this task makes the size explicit and the configuration central.
- **Do:** add an `Application` class (declare it in the manifest) that applies the persistent cache settings through a small injected configurator class. The cache size is a named constant defined once. Pending writes are never evicted; only cached documents are.
- **Tests:** the configurator applies the settings once; it runs before the first use (activity, workers).

#### OP-12: Pending indicator on items
- **Size:** M. **Depends on:** soft after OP-01 to OP-03. **Policy:** §4.
- **Start from:** `FirebaseItemRepository.observeFridgeSync` (already computes `pendingWriteIds`, used today only to replay chat activities), `ui/fridge/FridgeProductCard.kt`.
- **Do:** expose the pending ids to the UI through a **new class**, not through more `FridgeViewModel` state; show the indicator after a short delay (named constant) so it does not flash while online; add an accessibility description.
- **Tests:** pending then synced; delay boundary; indicator removed on rejection.

#### OP-13: Connectivity class and global banner
- **Size:** L. **Depends on:** OP-12 (decision D2). **Policy:** §4, §4.1.
- **Do:** one injected class decides offline and syncing by combining the Android network state with snapshot metadata (`isFromCache`). One global banner shows *offline* and *syncing*; no screen decides on its own. Write the design and its failure behaviour in the issue first.
- **Tests:** the banner follows the network state and `isFromCache`; offline with pending writes; reconnect.

#### OP-14: Audit of the actions blocked offline
- **Size:** S (no code). **Depends on:** none. **Policy:** §3.
- **Do:** for each row of §3, check in the app what happens offline today: disabled with a message, silent button, or hangs. List create or join a household, pseudo change, photo uploads, image lookup, barcode lookup, recipes, receipt backup, sign-in. Output: a table in the issue, then one sub-task per gap.

#### OP-15: Disabled-with-message actions
- **Size:** M, split per screen. **Depends on:** OP-13, OP-14. **Policy:** §1 (principle 4), §3.
- **Do:** use the connectivity class to disable each blocked action with an explanation, never a silent button, and keep manual alternatives (a photo step can be skipped; a barcode product can be entered by hand).
- **Tests:** disabled with a message offline, enabled online, for each action.

### Track D: finance foundations

#### OP-16: Balances derived from the cache
- **Size:** S (smaller than first estimated). **Depends on:** none. **Policy:** §2.6, §9 (finances).
- **State today:** mostly done. `FirestoreHouseholdFinanceRepository` already publishes cached ledgers with `isSynced` false, `SettlementViewModel` shows an offline state only when the cache is empty, and the balances show "Showing cached balances. Waiting for the server to confirm them." (`settlement_cached_balances`). Tests exist (`cachedLedgerIsPublishedWithoutWaitingForServer` and `eachCachedOrPendingSourceMakesTheLedgerProvisionalUntilAcknowledged` in `FirestoreHouseholdFinanceRepositoryTest`).
- **Start from:** `model/finance/FirestoreHouseholdFinanceRepository.kt`, `FirestoreHouseholdExpenseRepository.kt`, `FirestoreFinanceSnapshots.kt` (`isServerConfirmed`), `HouseholdFinanceSnapshot.kt`, `ui/finance/BalancesUiState.kt` (`Offline`), `BalancesScreen.kt`.
- **Do:** check by hand in the app, offline with a filled cache, that balances show with the provisional note, and that an empty cache shows the offline state. `FirestoreHouseholdExpenseRepository` still skips cached snapshots (its own test asserts it) and no class in the app uses it: make it follow the same rule, or remove it if nothing will use it. Then remove the finance balances line from §9 of the policy.
- **Tests:** the existing tests cover cached balances, the provisional flag and the empty cache; add only what the change to `FirestoreHouseholdExpenseRepository` needs.

#### OP-17: Ledger rules and rules tests
- **Size:** M. **Depends on:** none. **Policy:** §2.6, §5, §8.2.
- **Start from:** `firestore.rules` (expenses and settlements blocks; today `allow write: if false`).
- **Do:** create-only writes; author against `request.auth.uid`; the author and every participant belong to the household; positive and capped amounts (`MAX_PURCHASE_CENTS`); non-empty participants; `createdAt` against `request.time`; edit and void by the author only, limited to the allowed fields. The Cloud Functions keep working because the Admin SDK bypasses rules. Rules deployment is a separate step: agree on when with the team.
- **Tests (rules, new file):** every allowed and refused case above, including a non-member participant, a negative amount, an over-cap amount, an edit by another member, a forbidden field change.

#### OP-18: Ledger data model and shared split function
- **Size:** M. **Depends on:** none. **Policy:** §2.6, §9 (finances).
- **Start from:** `model/finance/SharedExpense.kt` (stores explicit `shares`, strict parsing), `BalanceCalculator.kt`, `FinanceFields.kt`, `ui/staging/PurchaseReview.kt` (the equal split, sorted by user id).
- **Do:** new shape with total and participants plus author fields and `voidedAt`; keep reading old documents that store `shares`; move the equal split into one shared function used by the preview and the calculator (order by user id, remainder cents to the first members); the calculator ignores invalid records and flags them, and excludes voided ones.
- **Tests:** remainder distribution, one participant, many participants, total of 1 cent; legacy `shares` documents; invalid records flagged; voided excluded and restored included.

### Track E: finance writes (phase 2)

#### OP-19: Direct expense writes
- **Size:** M. **Depends on:** OP-17, OP-18. **Policy:** §2.6, §8.2.
- **Do:** a repository that creates an expense with a client-generated id by a **create-only** write. When the outcome is uncertain, read the document by id: if it exists, the creation is done and nothing is rewritten (so `createdAt` never moves); if it does not exist and no write is pending, create it again with the same id and payload.
- **Tests:** replay creates one record; an edit or void before the check does not turn into a rejection; refusal handling.

#### OP-20: Migrate expense callers, the purchase journal and the marker
- **Size:** L (highest risk). **Depends on:** OP-19. **Policy:** §9 (finances).
- **Start from:** `model/staging/ReceiptSynchronization.kt`, `ReceiptSyncWorker.kt`, `ui/receipts/InventorySaveViewModel.kt`, `ReceiptHistoryViewModel.kt`, `model/receipt/ReceiptDepartureSync.kt`, the `expenseSubmissions` marker (referenced by the `receiptBackups` rule in `firestore.rules`).
- **Do:** move every caller to direct writes **without losing purchases already pending in the journal**; keep the marker pattern coherent with the `receiptBackups` rule; do not touch inventory that is already confirmed.
- **Tests:** a purchase pending before the migration is still sent exactly once; interrupted migration; marker compatibility.

#### OP-21: Direct settlements, void and overpay warning
- **Size:** M/L. **Depends on:** OP-17, OP-18. **Policy:** §2.6, §8.2.
- **Start from:** `model/finance/FirebaseSettlementRepository.kt`, `ui/finance/SettlementViewModel.kt`, `SettlementBalances.kt`.
- **Do:** create settlements by create-only writes; add voiding by the payer (`voidedAt`, restorable by the same author); warn, without blocking, when a settlement exceeds the computed debt.
- **Tests:** void and restore; overpay warning; only the payer can void.

#### OP-22: Edit and void an expense (UI)
- **Size:** M. **Depends on:** OP-19. **Policy:** §2.6.
- **Do:** only the author (the payer) can edit or void; a voided record disappears from balances and can be restored; the UI shows pending and rejected states.
- **Tests:** author-only controls, void, restore, rejected edit.

#### OP-23: Remove the Cloud Functions and deploy
- **Size:** S. **Depends on:** OP-20, OP-21. **Policy:** §8.2.
- **Do:** once nothing calls them, remove `recordExpense`, `recordSettlement` and their client adapters and policy classes (`FirebaseExpenseSubmissionRepository`, `FirebaseSettlementRepository`, `FinanceCallablePolicy`, `functions/expenses.js`, `functions/settlements.js` and their tests); deploy rules first, then the app, then remove the functions.
- **Done when:** no code path calls a finance callable and the policy §9 has no finance line left.
