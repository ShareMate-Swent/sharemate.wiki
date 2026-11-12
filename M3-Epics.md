# Project Epics

These epics cover features already discussed in the project that still need implementation or completion. They are based on existing User Stories, rather than new feature ideas. The linked issues remain the reference for scope and acceptance criteria.

The breakdowns below organize those stories into user-facing steps; they do not create new GitHub issues or assign new US numbers.

## Epic 1: Recipe Suggestions from the Fridge

**Statement:** As a flatmate, I want recipe suggestions based on the food available in the virtual fridge so that I can plan meals and reduce food waste.

**Existing story:** [US-9 — Automated Recipe Suggestions (#16)](https://github.com/ShareMate-Swent/sharemate/issues/16).

**Remaining scope:** The Recipes screen is currently a placeholder. Ingredient-based suggestions and recipe instructions still need to be implemented.

### User Stories — breakdown of US-9

- **Request suggestions:** As a flatmate, I want to request recipes from the fridge so that the suggestions use the ingredients currently available.
- **Browse matching recipes:** As a flatmate, I want to see the recipes matching my available ingredients so that I can choose what to cook.
- **Read the instructions:** As a flatmate, I want to open a suggested recipe and read its instructions so that I can prepare the meal.

### Expected outcome

- A "Suggest Recipes" action is available from the fridge.
- Suggestions use the current inventory and are displayed as a list of recipes.
- Opening a recipe displays its instructions.
- Loading, no matching recipes and service failures are handled without losing the fridge inventory.

**Dependencies:** Current fridge inventory and selection of a recipe service, as already planned in US-9. Meal calendars, shopping lists and dietary preference features are not added by this epic.

## Epic 2: Complete Household Chat Activity & Notifications

**Statement:** As a household member, I want the chat to show shared food activity and notify me about new messages so that I can follow what is happening in the household.

**Existing stories:**

- [US-33 — Fridge activity badges in the household chat (#265)](https://github.com/ShareMate-Swent/sharemate/issues/265).
- [US-36 — Notification on household chat received (#315)](https://github.com/ShareMate-Swent/sharemate/issues/315).

**Existing foundation:** [US-6 — Household Group Chat (#13)](https://github.com/ShareMate-Swent/sharemate/issues/13) is already closed: basic messaging and history exist. Activity message types also exist in the model. Chat navigation was [temporarily disabled for M2 (#311)](https://github.com/ShareMate-Swent/sharemate/issues/311). This epic covers the remaining integration and features, rather than rebuilding the chat.

### User Stories

- **Shared food activity (US-33):** As a household member, I want a badge when someone eats or throws away shared food so that I know what happened and who did it.
- **New message notifications (US-36):** As a household member, I want to be notified when a new household chat message arrives so that I do not have to keep the chat open to follow the conversation.

### Expected outcome

- The chat is accessible again when its postponed functionality is delivered.
- Food activity badges show the item name, its image when available, the action, the member's name and the time.
- Badges are visually distinct from text messages and appear chronologically.
- Private items do not generate household activity badges.
- Undoing an accidental eaten/thrown action does not leave a misleading badge, and a badge failure does not block the fridge action.
- New message notification behavior is implemented after refining US-36, whose issue currently contains only a title and "To be completed".

**Points to refine for US-36:** Notification recipients, behavior while the conversation is open, notification content and the action when tapping it. These are open decisions, not previously agreed acceptance criteria.

**Dependencies:** Existing chat and household membership, plus fridge actions for US-33. Notifications for food activity badges remain outside US-33. Incident reporting is grouped separately below.

## Epic 3: Incident Reporting & Household Alerts

**Statement:** As a flatmate, I want to report an apartment incident with a photo and description and alert my roommates so that everyone is aware of the problem.

**Existing story:** [US-7 — Incident Reporting & Push Notifications (#14)](https://github.com/ShareMate-Swent/sharemate/issues/14), which already depends on the household chat.

**Remaining scope:** Photo-based incident reporting and its household alerts remain to be implemented. This is an existing planned feature, separate from ordinary chat messages.

### User Stories — breakdown of US-7

- **Describe an incident:** As a flatmate, I want to take a photo or choose one from my gallery and add a description so that I can explain an apartment problem.
- **Share the report:** As a household member, I want to view reported incidents in the household's shared incident view so that I can see the photo and description.
- **Alert roommates:** As the member reporting an incident, I want the other household members to receive a push notification so that they become aware of the issue promptly.

### Expected outcome

- Reporting supports camera capture or gallery selection and a text description.
- A saved report is visible to members of the same household.
- Saving the incident triggers a push notification to the other household members.
- The report is integrated with the chat as planned in US-7.

**Point to refine:** US-7 mentions both chat integration and an "Incidents" or dashboard view. The team still needs to choose how these entry points fit together before implementing the screens.

**Dependencies:** Household chat, photo storage and push notification delivery. Repair assignments, incident resolution workflows and maintenance calendars are not added by this epic.

## Scope boundary

The existing [Automated Barcode Scanning & Shared Expenses epic](Sprint-3) remains on the Sprint 3 page.
