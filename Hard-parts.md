<!-- Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com> -->

# Hard parts

The parts of ShareMate that are easy to break because the reason behind the code is not visible in
the code. Each section says what the part does, why it is built that way, the rules to keep, and
where to read more. Read the relevant section before changing one of these areas.

- [Offline mode and sync status](#offline-mode-and-sync-status)
- [Receipts: inventory first, expense second](#receipts-inventory-first-expense-second)
- [Finance: an append-only ledger](#finance-an-append-only-ledger)
- [Recipe suggestions](#recipe-suggestions)
- [Households: joining, leaving, private fridges](#households-joining-leaving-private-fridges)
- [Push notifications and deep links](#push-notifications-and-deep-links)
- [Photos and images](#photos-and-images)
- [Firebase changes need a deployment](#firebase-changes-need-a-deployment)

---

## Offline mode and sync status

**What it does.** Every screen works offline. Reads come from the Firestore persistent cache;
writes are applied locally at once and sent when the connection returns. The user sees a global
*offline* or *syncing* banner and a *pending* mark on items that are not confirmed yet.

**Why it is built this way.** Firestore already queues writes offline, so the app does not keep a
second local database: the cache *is* the local store. Firestore has no "online" flag, so the app
has to work out the state itself.

**How it works.**

- `FirestoreCacheConfigurator` enables the persistent cache once, at startup, before any Firestore
  use.
- `PendingWriteTracker` collects the snapshot metadata (`isFromCache`, `hasPendingWrites`) that
  active listeners report. `MonitoredItemRepository` wraps the item repository to feed it.
- `SyncStatusMonitor` is the **only** class that decides *offline* vs *syncing*: it combines the
  Android network state (`AndroidNetworkStatusSource`) with that metadata, and asks Firestore for
  pending writes at launch and on each reconnection (`PendingWritesWaiter`). Both states appear
  after a short delay so a brief drop or a fast write never flickers.
- These objects live in `ShareMateApplication` (`SyncStatusHost`), not in an activity, so a
  rotation does not reset them.

**Rules to keep.**

- Never let a user action wait for the server when Firestore can queue the write.
- Edit with one `update()` holding only the changed fields plus `lastEditedBy`/`lastEditedAt`.
  Never `set(..., merge)` an existing item: it would recreate an item another member deleted.
- Conflicts follow one table (last arrival at the server wins field by field; the first terminal
  status wins; deletion wins). Do not add a feature-specific exception.
- Something that needs a Storage upload or a callable cannot use the Firestore queue: make it a
  durable, idempotent job (see receipts and manual debts below), or disable it offline with a
  visible explanation.
- No screen decides on its own whether the app is offline: read `SyncStatusMonitor`.

**Known limits.** A write on a document that no listener observes (e.g. the push token) does not
show *syncing* while online. A rejected write is announced only while the process is alive.

**Read more:** [offline and online policy](https://github.com/ShareMate-Swent/sharemate/blob/main/docs/offline-online-policy.md)
(single source of truth, with the known gaps in section 9), and the wiki page
[offline/online refactoring](Offline‐Online-refactoring).

---

## Receipts: inventory first, expense second

**What it does.** A scanned receipt (camera + on-device OCR, `model/ocr`) is reviewed by the user,
then becomes fridge items *and* a shared expense.

**Why it is hard.** Two writes to different places must both happen exactly once, even if the app
is killed, goes offline or the server rejects one of them, and the photo needs Storage, which has
no offline queue.

**How it works.**

- Before anything is sent, the reviewed rows, the payer, the exact shares and **one UUID** shared by
  the inventory and the expense are saved to a local journal (`model/staging`:
  `InventorySubmissionStore`, `ReceiptSubmissionStore`).
- Inventory is written first. Once confirmed it is never replayed. Then the expense.
- `ReceiptSyncWorker` (WorkManager, network-constrained) resumes journaled work after a restart;
  `ReceiptSynchronization` replays it with the same identities.
- An unknown outcome is retried with the same payload; a rejected expense needs an explicit retry
  by the user, who can also set it aside.

**Rules to keep.** Persist before you enqueue. Keep the same id and payload on every retry. Never
assume a cancelled or rejected attempt did not commit.

**Read more:** [purchase review](https://github.com/ShareMate-Swent/sharemate/blob/main/docs/purchase-review.md),
[expense submission](https://github.com/ShareMate-Swent/sharemate/blob/main/docs/purchase-expense-submission.md),
[purchase recovery](https://github.com/ShareMate-Swent/sharemate/blob/main/docs/purchase-recovery.md).

---

## Finance: an append-only ledger

**What it does.** Expenses, settlements and manual debts between members produce the balances.

**Why it is built this way.** Two members can record payments offline at the same time. An
append-only ledger (records are added, a settlement is voided rather than edited) merges without
conflicts, and balances are always recomputed from the records (`BalanceCalculator`).

**How it works.**

- New expenses and settlements are written directly to Firestore; the rules check the author and
  the amounts.
- Some operations go through callables in `europe-west6` (`recordManualDebt`, `changeManualDebt`,
  `correctReceipt`, `deleteReceipt`, `recoverLegacyReceiptExpenseV1`), because they need a server
  check the client cannot do. Manual debts are queued with WorkManager
  (`WorkManagerManualDebtQueue`) with a stable operation id.
- Amounts are integer **cents**; equal splits give the remainder cents in a fixed order (by UID).

**Rules to keep.** Never edit or delete a ledger record in place. Keep money in cents. A retry of a
callable reuses its original operation id and payload.

**Read more:** offline policy section 2.6 and 8.2,
[finance rollout runbook](https://github.com/ShareMate-Swent/sharemate/blob/main/docs/finance-rollout.md),
[functions/README.md](https://github.com/ShareMate-Swent/sharemate/blob/main/functions/README.md).

---

## Recipe suggestions

**What it does.** From the fridge, the user asks for recipes; the ones that use items expiring
soon come first. A detail view shows the full recipe.

**How it works.**

- The app reads the eligible inventory once and calls the `suggestRecipes` callable with at most
  50 ingredient names (`MAX_RECIPE_REQUEST_INGREDIENTS`, matched by `MAX_INGREDIENTS` in
  `functions/ingredient-limits.js`; a test checks they agree). Details come from `getRecipeDetails`.
- The callable reserves quota, normalizes the ingredient names (a lexicon, with an optional Groq
  fallback that is off by default) and queries **Spoonacular**. The API key is a Cloud Functions
  secret (`SPOONACULAR_API_KEY`) and never reaches the app.
- Failures are mapped to domain errors in `FirebaseRecipeFailures`; the UI offers an explicit
  retry and never loops. The last result is kept as a limited offline preview
  (`RecipePreviewStore`).

**Rules to keep.** Recipes need the network: show the offline state, do not queue. If you change
the ingredient cap, change it on both sides. An empty fridge stops before the callable.

**Read more:** [recipe ingredients](https://github.com/ShareMate-Swent/sharemate/blob/main/docs/issue-339-recipe-ingredients.md),
[details](https://github.com/ShareMate-Swent/sharemate/blob/main/docs/issue-346-recipe-details.md),
[failure and recovery](https://github.com/ShareMate-Swent/sharemate/blob/main/docs/issue-347-recipe-recovery.md),
[ingredient normalization](https://github.com/ShareMate-Swent/sharemate/blob/main/docs/recipes/ingredient-normalization-v1.md).

---

## Households: joining, leaving, private fridges

- A shared household is joined with an **invite code**; the code is a document in `inviteCodes`
  and the join batch must send it, so the rules can check it. Older clients that omit it can no
  longer join.
- Membership is stored on both sides (the household's members and the user's link). The
  household's member list is the one the code reads; update both together.
- Every user also has a **private** fridge (no invite code). Deleting it goes through the
  `deletePrivateHousehold` callable, which removes its items, photos and receipts.
- After leaving a household, `LeftHouseholdMemory` (process-scoped, so it survives rotation)
  stops the app from showing the old household from a stale cache. Deleting a household
  triggers `cleanupDeletedHouseholdReceipts` on the server.

---

## Push notifications and deep links

- Firestore triggers in `functions/index.js` (`notifyHouseholdChat`, `notifyHouseholdItem`,
  `notifyHouseholdReceipt`) send FCM messages to the other members' push tokens. "Item eaten"
  notifications are batched with a Cloud Tasks queue so a member does not get one per item.
- Each device registers its token under the user (`notifications/push/PushTokenRegistrar`,
  stored through `model/push/PushTokenRepository`).
- A notification opens the app through a `sharemate://app/...` deep link. **`AppDeepLinks` is the
  single place** that builds these URIs and declares the matching navigation deep links, so they
  never drift apart. Add new targets there.
- A chat notification is not shown while that chat is open (`ForegroundChat`).

---

## Photos and images

- Item images are picked automatically from Wikimedia Commons (`CommonsFoodImageRepository`,
  `FoodImageSelector`) using the bundled food catalog, and cached.
- Personal photos are uploaded to Storage at `itemPhotos/<itemId>/<uuid>` with the owner in the
  metadata; the rules compare it with the item's owner. Only the path is stored on the item, never
  a download URL. JPEG/PNG only, at most 5 MiB.
- Storage has no offline queue: uploads fail offline and must say so.

**Read more:** [personal photo storage](https://github.com/ShareMate-Swent/sharemate/blob/main/docs/personal-photo-storage.md).

---

## Firebase changes need a deployment

Merging to `main` builds the APK but **does not deploy** Firestore rules, indexes or Cloud
Functions. When your PR changes `firestore.rules`, `storage.rules`, `firestore.indexes.json` or
`functions/`, say so in the PR and coordinate the deployment with the team, in the order the
relevant doc gives (often: rules and functions before releasing the app). See
[receipt Firestore deployment](https://github.com/ShareMate-Swent/sharemate/blob/main/docs/receipt-firestore-deployment.md).
