# M3 Epics

Features already discussed that still need implementation. Each story can be implemented and merged on its own unless it says **Depends on**. `[#n]` is the GitHub issue that tracks the story.

---

## Epic 1: Recipe Suggestions from the Fridge

**Statement:** As a flatmate, I want recipe suggestions based on the food in the virtual fridge, so that I can plan meals and reduce food waste.

**Parent story:** [US-9 (#16)](https://github.com/ShareMate-Swent/sharemate/issues/16). The Recipes screen is currently a placeholder.

> **⚠️ Warning — offline use:** as written, these stories assume the user is online (recipes come from an external service, and the offline case only shows an error with a retry, see US 3.1). The offline policy may need to change: users might need to use recipes offline too (for example cached recipes and last suggestions). To be decided before implementation, as it affects US 1.1, 2.2, 2.6 and 3.1.

### User Stories

#### 1. Recipe Data

* **US 1.1 [#338](https://github.com/ShareMate-Swent/sharemate/issues/338) - Recipe Service:** As a user, I want the app to fetch recipes from an external service, so that suggestions come from a real source. *(Task 9.1)*
* **US 1.2 [#339](https://github.com/ShareMate-Swent/sharemate/issues/339) - Available Ingredients:** As a user, I want recipes based on the food currently available in the fridge, so that suggestions match what we have. *(Task 9.2)*
* **US 1.3 [#340](https://github.com/ShareMate-Swent/sharemate/issues/340) - Ingredient Expiry Status:** As a user, I want each available ingredient marked as *expired*, *expires soon* or *not expired yet*, so that suggestions can take freshness into account.
  * "Soon" uses the user's existing "expires soon" setting, with the default value if it cannot be read. Boundary days are tested.
  * *Depends on: US 1.2.*

#### 2. Suggestions

* **US 2.1 [#341](https://github.com/ShareMate-Swent/sharemate/issues/341) - Suggest Recipes Button:** As a user, I want a "Suggest Recipes" button on the fridge screen, so that I can ask for ideas when I want. *Depends on: US 1.2 (UI can start with a fake repository).*
* **US 2.2 [#342](https://github.com/ShareMate-Swent/sharemate/issues/342) - Recipe List:** As a user, I want to see recipe cards matching my ingredients, so that I can choose what to cook. *(Task 9.3)* *Depends on: US 1.1.*
* **US 2.3 [#343](https://github.com/ShareMate-Swent/sharemate/issues/343) - Full Matches First:** As a user, I want recipes where I have all the ingredients shown first, then recipes where some are missing, with the missing ingredients listed on the card, so that I can cook right away or know what to buy. *Depends on: US 2.2.*
* **US 2.4 [#344](https://github.com/ShareMate-Swent/sharemate/issues/344) - Recipe Options:** As a user, I want a filter / sort bar on the recipe list, so that I can choose how suggestions are presented. The bar must make it easy to add new options later. *Depends on: US 2.2.*
* **US 2.5 [#345](https://github.com/ShareMate-Swent/sharemate/issues/345) - Use Expiring Food First:** As a user, I want an option that shows first the recipes using my *expired* or *expires soon* ingredients, so that I reduce food waste. *Depends on: US 1.3, US 2.4.*
* **US 2.6 [#346](https://github.com/ShareMate-Swent/sharemate/issues/346) - Recipe Instructions:** As a user, I want to open a recipe and read its instructions, so that I can cook it. *Depends on: US 2.2.*

#### 3. Failure Handling

* **US 3.1 [#347](https://github.com/ShareMate-Swent/sharemate/issues/347) - Empty and Error States:** As a user, I want clear messages and a retry when there are no matches, I am offline or the service fails, so that I am never stuck and my inventory is untouched. *(Task 9.4)* *Depends on: US 1.1, US 2.2.*

**Open points:**
* Which recipe service, and whether its key stays out of the app.
* Should *expired* ingredients be used in suggestions by default, or only when the user chooses the "expiring first" option? (Food safety.)
* Other options to consider in US 2.4: only recipes I can cook now, maximum number of missing ingredients, maximum cooking time. Each would be its own small story.

---

## Epic 2: Household Chat Activity & Notifications

**Statement:** As a household member, I want the chat to show shared food activity and notify me about new messages, so that I can follow what happens in the household.

**Parent stories:** [US-33 (#265)](https://github.com/ShareMate-Swent/sharemate/issues/265), [US-36 (#315)](https://github.com/ShareMate-Swent/sharemate/issues/315). The chat itself ([US-6 #13](https://github.com/ShareMate-Swent/sharemate/issues/13)) is done but its navigation was disabled in [#311](https://github.com/ShareMate-Swent/sharemate/issues/311).

### User Stories

#### 1. Chat Access

* **US 1.1 [#348](https://github.com/ShareMate-Swent/sharemate/issues/348) - Re-enable Chat Navigation:** As a member, I want to open the chat from the navigation again, so that I can use the M3 features. *Reverts #311.*

#### 2. Fridge Activity Badges (US-33)

* **US 2.1 [#273](https://github.com/ShareMate-Swent/sharemate/issues/273) - Activity Message Type:** As a member, I want activity (eaten, thrown) stored as chat messages with item name and image. *Done ([#277](https://github.com/ShareMate-Swent/sharemate/pull/277)).*
* **US 2.2 [#349](https://github.com/ShareMate-Swent/sharemate/issues/349) - Activity Message Rules:** As a member, I want the server to refuse forged activity messages, so that badges can be trusted. *(author vs `request.auth`, time vs `request.time`, rules tests)* *Depends on: US 2.1.*
* **US 2.3 [#274](https://github.com/ShareMate-Swent/sharemate/issues/274) - Post Activity on Eat / Throw:** As a member, I want a badge posted when I mark a shared item eaten or thrown, so that everyone knows what happened. Private items never post. *(Task 33.2)* *Depends on: US 2.1.*
* **US 2.4 [#350](https://github.com/ShareMate-Swent/sharemate/issues/350) - Non-blocking Posting:** As a member, I want the fridge action to succeed even if the badge fails or I am offline. *Depends on: US 2.3.*
* **US 2.5 [#351](https://github.com/ShareMate-Swent/sharemate/issues/351) - Undo Cleans the Badge:** As a member, I want undoing an eaten / thrown action to leave no misleading badge. *Depends on: US 2.3.*
* **US 2.6 [#275](https://github.com/ShareMate-Swent/sharemate/issues/275) - Activity Badge Display:** As a member, I want activity shown as a distinct card (icon, color, item, member, time) in chronological order, in real time. *(Task 33.3)* *Depends on: US 2.1.*

#### 3. Push Foundation (shared with Epic 3)

* **US 3.1 [#352](https://github.com/ShareMate-Swent/sharemate/issues/352) - Push Registration:** As a member, I want my device registered for push (FCM, token saved and refreshed, permission, token rules), so that the app can reach me when closed.
* **US 3.2 [#353](https://github.com/ShareMate-Swent/sharemate/issues/353) - Chat Notification Channel:** As a member, I want chat notifications in their own channel, so that I can mute them separately from expiry reminders.

#### 4. New Message Notifications (US-36)

* **US 4.1 [#315](https://github.com/ShareMate-Swent/sharemate/issues/315) - Refine US-36:** As the team, we want the open decisions written as acceptance criteria: recipients, behavior while the chat is open, content, action on tap.
* **US 4.2 [#354](https://github.com/ShareMate-Swent/sharemate/issues/354) - Send Notification on New Message:** As a member, I want the other members notified when I post a message (not for activity badges). *Depends on: US 3.1, US 4.1.*
* **US 4.3 [#355](https://github.com/ShareMate-Swent/sharemate/issues/355) - Show and Open the Notification:** As a member, I want to see the sender and a preview, and open the chat by tapping it. *Depends on: US 3.1, US 3.2, US 4.1.*
* **US 4.4 [#356](https://github.com/ShareMate-Swent/sharemate/issues/356) - Notification Rules:** As a member, I want notifications to follow my settings (default enabled if unreadable) and to stay silent while I read the chat. *Depends on: US 4.3.*

**Parallel tracks:** (a) US 2.2 → 2.3 → 2.4 / 2.5, with US 2.6 alongside; (b) US 3.1 and 3.2; (c) US 1.1 and US 4.1.

---

## Epic 3: Incident Reporting & Household Alerts (in the chat)

**Statement:** As a flatmate, I want to report an apartment incident with a photo and a description directly in the household chat, so that my roommates see the alert there and are aware of the problem.

**Parent story:** [US-7 (#14)](https://github.com/ShareMate-Swent/sharemate/issues/14). An incident is a chat message of a new type, shown as an alert card. There is no separate incidents screen.

### User Stories

#### 1. Photo

* **US 1.1 [#357](https://github.com/ShareMate-Swent/sharemate/issues/357) - Incident Photo Capture:** As a flatmate, I want to take a photo or choose one from my gallery, so that I can show the problem. *(Task 7.4)*
* **US 1.2 [#358](https://github.com/ShareMate-Swent/sharemate/issues/358) - Incident Photo Storage:** As a user, I want my incident photo uploaded to the cloud and readable only by my household. *(Task 7.1; own storage path, rules and tests, since the current one is bound to fridge items)*

#### 2. Reporting from the Chat

* **US 2.1 [#359](https://github.com/ShareMate-Swent/sharemate/issues/359) - Incident Message Type:** As a member, I want incidents stored as chat messages with a photo and a description. *Depends on: Epic 2 US 2.1 (message types).*
* **US 2.2 [#360](https://github.com/ShareMate-Swent/sharemate/issues/360) - Incident Message Rules:** As a member, I want the server to refuse forged incidents. *(author vs `request.auth`, time vs `request.time`, rules tests)* *Depends on: US 2.1.*
* **US 2.3 [#361](https://github.com/ShareMate-Swent/sharemate/issues/361) - Report Form in the Chat:** As a flatmate, I want a "Report an incident" action in the chat with a photo and a description, so that I can alert my roommates. *Depends on: US 1.1.*
* **US 2.4 [#362](https://github.com/ShareMate-Swent/sharemate/issues/362) - Send Incident with Retry:** As a flatmate, I want a clear error and a retry if sending fails, without redoing what already succeeded (a photo already uploaded is not uploaded again). *Depends on: US 1.2, US 2.1, US 2.3.*

#### 3. Alerts

* **US 3.1 [#363](https://github.com/ShareMate-Swent/sharemate/issues/363) - Incident Alert Card:** As a member, I want an incident to appear in the chat as a distinct alert card (icon, photo, description, reporter, time), in real time. *Depends on: US 2.1.*
* **US 3.2 [#364](https://github.com/ShareMate-Swent/sharemate/issues/364) - Incident Push Notification:** As a member, I want a push notification when someone reports an incident, opening the chat on tap. *(Task 7.3; reuses the Epic 2 notification, with incident wording)* *Depends on: Epic 2 US 4.2, 4.3; US 2.1.*

**Parallel tracks:** US 1.1, US 1.2 and US 2.1 can start together; then US 2.2 / 2.3 / 3.1; then US 2.4 and 3.2.

---

## Scope boundary

The Barcode Scanning & Shared Expenses epic stays on the [M2 page](M2-Epic). Repair assignments, incident resolution, shopping lists and meal calendars are not part of M3.
