# M3 Epics

Features already discussed that still need implementation. Each story can be implemented and merged on its own unless it says **Depends on**. `[#n]` is the GitHub issue that tracks the story.

**Numbering** (same as the issue titles, see [US Index](US-Index)): `US-n` is a story, `US-n.k` a sub-story of `US-n`, `Task n.k` a task of `US-n`. Epics are E1 to E5 (this page: E3, E4, E5).

---

## E3: Recipe Suggestions from the Fridge

**Statement:** As a flatmate, I want recipe suggestions based on the food in the virtual fridge, so that I can plan meals and reduce food waste.

**Parent story:** [US-9 (#16)](https://github.com/ShareMate-Swent/sharemate/issues/16). The Recipes screen is currently a placeholder.

> **⚠️ Warning — offline use:** as written, these stories assume the user is online (recipes come from an external service, and the offline case only shows an error with a retry, see US-9.10). The offline policy may need to change: users might need to use recipes offline too (for example cached recipes and last suggestions). To be decided before implementation, as it affects US-9.1, 2.2, 2.6 and 3.1.

### User Stories

#### Recipe Data

* **US-9.1 [#338](https://github.com/ShareMate-Swent/sharemate/issues/338) - Recipe Service:** As a user, I want the app to fetch recipes from an external service, so that suggestions come from a real source.
* **US-9.2 [#339](https://github.com/ShareMate-Swent/sharemate/issues/339) - Available Ingredients:** As a user, I want recipes based on the food currently available in the fridge, so that suggestions match what we have.
* **US-9.3 [#340](https://github.com/ShareMate-Swent/sharemate/issues/340) - Ingredient Expiry Status:** As a user, I want each available ingredient marked as *expired*, *expires soon* or *not expired yet*, so that suggestions can take freshness into account.
  * "Soon" uses the user's existing "expires soon" setting, with the default value if it cannot be read. Boundary days are tested.
  * *Depends on: US-9.2.*

#### Suggestions

* **US-9.4 [#341](https://github.com/ShareMate-Swent/sharemate/issues/341) - Suggest Recipes Button:** As a user, I want a "Suggest Recipes" button on the fridge screen, so that I can ask for ideas when I want. *Depends on: US-9.2 (UI can start with a fake repository).*
* **US-9.5 [#342](https://github.com/ShareMate-Swent/sharemate/issues/342) - Recipe List:** As a user, I want to see recipe cards matching my ingredients, so that I can choose what to cook. *Depends on: US-9.1.*
* **US-9.6 [#343](https://github.com/ShareMate-Swent/sharemate/issues/343) - Full Matches First:** As a user, I want recipes where I have all the ingredients shown first, then recipes where some are missing, with the missing ingredients listed on the card, so that I can cook right away or know what to buy. *Depends on: US-9.5.*
* **US-9.7 [#344](https://github.com/ShareMate-Swent/sharemate/issues/344) - Recipe Options:** As a user, I want a filter / sort bar on the recipe list, so that I can choose how suggestions are presented. The bar must make it easy to add new options later. *Depends on: US-9.5.*
* **US-9.8 [#345](https://github.com/ShareMate-Swent/sharemate/issues/345) - Use Expiring Food First:** As a user, I want an option that shows first the recipes using my *expired* or *expires soon* ingredients, so that I reduce food waste. *Depends on: US-9.3, US-9.7.*
* **US-9.9 [#346](https://github.com/ShareMate-Swent/sharemate/issues/346) - Recipe Instructions:** As a user, I want to open a recipe and read its instructions, so that I can cook it. *Depends on: US-9.5.*

#### Failure Handling

* **US-9.10 [#347](https://github.com/ShareMate-Swent/sharemate/issues/347) - Empty and Error States:** As a user, I want clear messages and a retry when there are no matches, I am offline or the service fails, so that I am never stuck and my inventory is untouched. *Depends on: US-9.1, US-9.5.*

**Open points:**
* Which recipe service, and whether its key stays out of the app.
* Should *expired* ingredients be used in suggestions by default, or only when the user chooses the "expiring first" option? (Food safety.)
* Other options to consider in US-9.7: only recipes I can cook now, maximum number of missing ingredients, maximum cooking time. Each would be its own small story.

---

## E4: Household Chat Activity & Notifications

**Statement:** As a household member, I want the chat to show shared food activity and notify me about new messages, so that I can follow what happens in the household.

**Parent stories:** [US-33 (#265)](https://github.com/ShareMate-Swent/sharemate/issues/265), [US-36 (#315)](https://github.com/ShareMate-Swent/sharemate/issues/315). The chat itself ([US-6 #13](https://github.com/ShareMate-Swent/sharemate/issues/13)) is done but its navigation was disabled in [#311](https://github.com/ShareMate-Swent/sharemate/issues/311).

### Work items

#### Chat access (follow-up of US-6)

* **Task 6.5 [#348](https://github.com/ShareMate-Swent/sharemate/issues/348) - Re-enable Chat Navigation:** As a member, I want to open the chat from the navigation again, so that I can use the M3 features. *Reverts #311.*

#### Fridge Activity Badges (US-33)

* **Task 33.1 [#273](https://github.com/ShareMate-Swent/sharemate/issues/273) - Activity Message Type:** As a member, I want activity (eaten, thrown) stored as chat messages with item name and image. *Done ([#277](https://github.com/ShareMate-Swent/sharemate/pull/277)).*
* **Task 33.2 [#274](https://github.com/ShareMate-Swent/sharemate/issues/274) - Post Activity on Eat / Throw:** As a member, I want a badge posted when I mark a shared item eaten or thrown, so that everyone knows what happened. Private items never post. The fridge action succeeds even if the badge fails or I am offline, and undoing an eaten / thrown action leaves no misleading badge. *Depends on: Task 33.1.*
* **Task 33.3 [#275](https://github.com/ShareMate-Swent/sharemate/issues/275) - Activity Badge Display:** As a member, I want activity shown as a distinct card (icon, color, item, member, time) in chronological order, in real time. *Depends on: Task 33.1.*
* **Task 33.4 [#349](https://github.com/ShareMate-Swent/sharemate/issues/349) - Activity Message Rules:** As a member, I want the server to refuse forged activity messages, so that badges can be trusted. *(author vs `request.auth`, time vs `request.time`, rules tests)* *Depends on: Task 33.1.*

#### Push Foundation and New Message Notifications (US-36, shared with E5)

* **US-36 [#315](https://github.com/ShareMate-Swent/sharemate/issues/315) - Notification on Household Chat Received:** As a member, I want the other members notified when I post a message (not for activity badges). This story also carries the sending itself and the open decisions to write as acceptance criteria: recipients, behavior while the chat is open, content, action on tap. *Depends on: Task 36.1.*
* **Task 36.1 [#352](https://github.com/ShareMate-Swent/sharemate/issues/352) - Push Registration:** As a member, I want my device registered for push (FCM, token saved and refreshed, permission, token rules), so that the app can reach me when closed.
* **Task 36.2 [#353](https://github.com/ShareMate-Swent/sharemate/issues/353) - Chat Notification Channel:** As a member, I want chat notifications in their own channel, so that I can mute them separately from expiry reminders.
* **Task 36.3 [#355](https://github.com/ShareMate-Swent/sharemate/issues/355) - Show and Open the Notification:** As a member, I want to see the sender and a preview, and open the chat by tapping it. *Depends on: Task 36.1, Task 36.2, US-36 ([#315](https://github.com/ShareMate-Swent/sharemate/issues/315)).*
* **Task 36.4 [#356](https://github.com/ShareMate-Swent/sharemate/issues/356) - Notification Rules:** As a member, I want notifications to follow my settings (default enabled if unreadable) and to stay silent while I read the chat. *Depends on: Task 36.3.*

**Parallel tracks:** (a) Task 33.4 → Task 33.2, with Task 33.3 alongside; (b) Task 36.1 and Task 36.2; (c) Task 6.5 and the decisions of US-36.

#### Merged stories

Three stories of the first version of this page no longer have their own issue: "Non-blocking Posting" (#350) and "Undo Cleans the Badge" (#351) are covered by Task 33.2 ([#274](https://github.com/ShareMate-Swent/sharemate/issues/274)), and "Send Notification on New Message" (#354) by US-36 ([#315](https://github.com/ShareMate-Swent/sharemate/issues/315)). See [US Index](US-Index).

---

## E5: Incident Reporting & Household Alerts (in the chat)

**Statement:** As a flatmate, I want to report an apartment incident with a photo and a description directly in the household chat, so that my roommates see the alert there and are aware of the problem.

**Parent story:** [US-7 (#14)](https://github.com/ShareMate-Swent/sharemate/issues/14). An incident is a chat message of a new type, shown as an alert card. There is no separate incidents screen.

### User Stories

#### Photo

* **US-7.1 [#357](https://github.com/ShareMate-Swent/sharemate/issues/357) - Incident Photo Capture:** As a flatmate, I want to take a photo or choose one from my gallery, so that I can show the problem.
* **US-7.2 [#358](https://github.com/ShareMate-Swent/sharemate/issues/358) - Incident Photo Storage:** As a user, I want my incident photo uploaded to the cloud and readable only by my household. *(own storage path, rules and tests, since the current one is bound to fridge items)*

#### Reporting from the Chat

* **US-7.3 [#359](https://github.com/ShareMate-Swent/sharemate/issues/359) - Incident Message Type:** As a member, I want incidents stored as chat messages with a photo and a description. *Depends on: Task 33.1 ([#273](https://github.com/ShareMate-Swent/sharemate/issues/273), message types).*
* **US-7.4 [#360](https://github.com/ShareMate-Swent/sharemate/issues/360) - Incident Message Rules:** As a member, I want the server to refuse forged incidents. *(author vs `request.auth`, time vs `request.time`, rules tests)* *Depends on: US-7.3.*
* **US-7.5 [#361](https://github.com/ShareMate-Swent/sharemate/issues/361) - Report Form in the Chat:** As a flatmate, I want a "Report an incident" action in the chat with a photo and a description, so that I can alert my roommates. *Depends on: US-7.1.*
* **US-7.6 [#362](https://github.com/ShareMate-Swent/sharemate/issues/362) - Send Incident with Retry:** As a flatmate, I want a clear error and a retry if sending fails, without redoing what already succeeded (a photo already uploaded is not uploaded again). *Depends on: US-7.2, US-7.3, US-7.5.*

#### Alerts

* **US-7.7 [#363](https://github.com/ShareMate-Swent/sharemate/issues/363) - Incident Alert Card:** As a member, I want an incident to appear in the chat as a distinct alert card (icon, photo, description, reporter, time), in real time. *Depends on: US-7.3.*
* **US-7.8 [#364](https://github.com/ShareMate-Swent/sharemate/issues/364) - Incident Push Notification:** As a member, I want a push notification when someone reports an incident, opening the chat on tap. *(reuses the E4 notification, with incident wording)* *Depends on: #315 (sending), Task 36.3 ([#355](https://github.com/ShareMate-Swent/sharemate/issues/355)); US-7.3.*

**Parallel tracks:** US-7.1, US-7.2 and US-7.3 can start together; then US-7.4, US-7.5 and US-7.7; then US-7.6 and US-7.8.

---

## Scope boundary

The Barcode Scanning & Shared Expenses epic (E2) stays on the [M2 page](M2-Epic). Repair assignments, incident resolution, shopping lists and meal calendars are not part of M3.
