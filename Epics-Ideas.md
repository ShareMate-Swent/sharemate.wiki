# Project Epics

These three epics propose new features for ShareMate. Each contains new User Stories and acceptance criteria for backlog refinement. The story identifiers below are local to this page; no GitHub issues or delivery milestones have been assigned.

The existing [Automated Barcode Scanning & Shared Expenses epic](Sprint-3) remains documented on the Sprint 3 page.

## Epic 1: Shared Shopping List

**Statement:** As a household member, I want to coordinate grocery and household supply purchases with my roommates so that we buy what we need without buying the same things twice.

### E1-US1 — Manage shopping list items

As a household member, I want to add, edit and remove shopping list items so that everyone knows what the household needs.

**Acceptance criteria:**

- An item has a required name, a positive quantity and an optional note, such as a preferred brand or pack size.
- Members can edit or remove an item, and other members see the updated list when connected.
- The list clearly separates items still needed from purchased items and displays an empty state when nothing is needed.

### E1-US2 — Coordinate who buys what

As a household member, I want to claim items I plan to buy so that my roommates can avoid buying them again.

**Acceptance criteria:**

- A member can claim an unassigned item or release their own claim; the list shows the shopper's display name.
- If two members claim the same item, only one claim is confirmed and the other member sees that it is already taken.
- A claim awaiting synchronization is visibly pending and is not presented as confirmed.

### E1-US3 — Mark purchases and undo mistakes

As a household member, I want to mark an item as purchased and undo that action so that the list reflects what still needs buying.

**Acceptance criteria:**

- Marking an item as purchased moves it out of the items still needed.
- A purchased item can be restored without re-entering its name, quantity or note.
- Marking an item as purchased does not automatically create a fridge item or expense.

### E1-US4 — Use the list while shopping offline

As a household member shopping without internet access, I want to read the saved list and record changes so that I can continue shopping.

**Acceptance criteria:**

- A previously loaded list remains available after restarting the app offline.
- Adding items and marking purchases update the local list immediately and show a pending status.
- Pending changes synchronize after reconnection without duplicate entries; rejected changes remain visible with an explanation.

**Scope and dependencies:** Uses the current household and member profiles. Covers groceries and supplies such as toilet paper or cleaning products. Automatic replenishment, expense creation and inventory updates are outside the first version.

## Epic 2: Household Chores & Rotation

**Statement:** As a flatmate, I want to organize recurring chores and see who is responsible so that household work is clear and shared over time.

### E2-US1 — Create and assign a chore

As a household member, I want to create a chore with a due date and an assignee so that everyone knows what needs doing and who is responsible.

**Acceptance criteria:**

- A chore has a required title, a due date, an optional description and either one current household member as assignee or no assignee.
- Members can edit or delete a chore; deleting requires confirmation.
- Assigned and unassigned chores are distinguishable, and assignments cannot target someone outside the household.

### E2-US2 — Track completion

As a household member, I want to mark a chore as completed and reopen it after a mistake so that the household can track remaining work.

**Acceptance criteria:**

- Each occurrence has a visible pending or completed status.
- Completing an occurrence records who completed it and when; repeating the action does not create another completion.
- Reopening restores that occurrence to pending without creating an extra occurrence.

### E2-US3 — Rotate recurring chores

As a household member, I want recurring chores to rotate among selected roommates so that the same person does not always get the same task.

**Acceptance criteria:**

- A chore can repeat weekly with an ordered rotation of selected current members.
- Completing an occurrence creates the next occurrence once, seven days after its scheduled date, assigned to the next eligible member.
- Members who leave are skipped; if no eligible member remains, the next occurrence is unassigned.
- Reopening the preceding occurrence does not create or rotate another next occurrence.

### E2-US4 — See my upcoming and overdue chores

As a household member, I want a view of my upcoming and overdue chores so that I can plan my work.

**Acceptance criteria:**

- Members can switch between all household chores and their own assignments.
- Pending chores appear by due date, with overdue chores clearly identified; completed chores can be viewed separately.
- Previously loaded chores remain readable offline, and loading failures offer a retry without showing an empty household as if it had no chores.

**Scope and dependencies:** Uses household membership and member profiles. The first version covers one-off chores and weekly rotation. Points, rankings, automatic penalties and notification reminders are outside this epic.

## Epic 3: Shared Household Calendar

**Statement:** As a household member, I want a shared calendar for visits, meals and apartment events so that we can plan together and avoid scheduling surprises.

### E3-US1 — Create and manage a household event

As a household member, I want to publish an event with its time and details so that my roommates know what is planned.

**Acceptance criteria:**

- An event has a required title, start and end date/time, plus an optional location and description; the end must be after the start.
- The creator can edit or cancel the event; other members can view it but cannot edit or cancel it.
- Cancelling an event keeps a visible cancelled status and removes it from upcoming active events.

### E3-US2 — Browse the household agenda

As a household member, I want to browse upcoming events by date so that I can check the household's plans.

**Acceptance criteria:**

- The agenda lists active events in chronological order and allows filtering by a selected day.
- Each entry shows its title, start/end time and creator; opening it displays the full details.
- Times are displayed in the device's local time zone, and an event spanning multiple days appears on every day it overlaps.

### E3-US3 — Respond to an invitation

As a household member, I want to indicate whether I will attend an event so that the organizer can plan for the right number of people.

**Acceptance criteria:**

- A member can choose Going, Maybe or Not going and change their response.
- Each member has at most one current response per event; no response is shown separately from Not going.
- The event details show responses using member display names; members can change only their own response.

### E3-US4 — Set a personal event reminder

As a household member, I want to choose a reminder for an event so that I do not forget it.

**Acceptance criteria:**

- A member can select no reminder, 15 minutes before or one day before an upcoming event.
- Reminders are personal; changing one does not change another member's preference.
- A reminder already scheduled on the device works offline. Once an event change or cancellation reaches the device, its reminder is updated or cancelled.
- Denying notification permission keeps the calendar usable and explains why reminders cannot be delivered.

**Scope and dependencies:** Uses household membership and member profiles; reminders use device notifications. External calendar synchronization, recurring events and automatic creation of events from chores are outside the first version.

## Rules shared by the three epics

- Only authenticated current household members can access household lists, chores and events; authorization must also be enforced by the data layer's security rules.
- Switching accounts or households must never display the previous household's data. Revoked membership must prevent subsequent server reads and writes.
- Queued writes must remain scoped to their originating account and household. A server rejection must not be displayed as a successful save.
