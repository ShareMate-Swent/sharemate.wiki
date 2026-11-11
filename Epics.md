# Project Epics

These three epics group existing User Stories by user goal. The linked issues remain the source of truth for acceptance criteria and delivery status. Grouping a story here does not mean it has been implemented.

The existing [Automated Barcode Scanning & Shared Expenses epic](Sprint-3) remains documented on the Sprint 3 page.

## Epic: Accounts, Profiles & Household Membership

**Statement:** As a flatmate, I want to manage my account, profile and household membership so that I can share the right household with people I recognize.

### User Stories

* **[US-1 — User Authentication (Sign up & Log in)](https://github.com/ShareMate-Swent/sharemate/issues/8):** As a flatmate, I want to sign up and log in using my email and password so that my personal and shared household data remains secure.
* **[US-19 — Sign in with Google](https://github.com/ShareMate-Swent/sharemate/issues/95):** As a flatmate, I want to sign in with my Google account so that I can start using ShareMate without creating and remembering another password.
* **[US-2 — Household Creation & Joining](https://github.com/ShareMate-Swent/sharemate/issues/9):** As a logged-in user, I want to create a new household or join an existing one using a unique PIN code so that I can link my profile to my roommates.
* **[US-15 — Private or Shared Fridge](https://github.com/ShareMate-Swent/sharemate/issues/22):** As a user, I want to choose between a private fridge and a shared fridge so that I can manage my food alone or with my flatmates.
* **[US-18 — Leave a Household](https://github.com/ShareMate-Swent/sharemate/issues/87):** As a member of a household, I want to leave it so that I can join or create a different one, for example when I move out.
* **[US-21 — Settings Screen](https://github.com/ShareMate-Swent/sharemate/issues/137):** As a household member, I want a Settings screen that shows my profile, my account and my household so that I can check who I'm signed in as, share the invite code and manage my membership in one place.
* **[US-31 — Household Members List](https://github.com/ShareMate-Swent/sharemate/issues/166):** As a household member, I want to see who else is in my household so that I know who I share the fridge with.
* **[US-32 — Add and change my profile photo](https://github.com/ShareMate-Swent/sharemate/issues/268):** As a user who signs up with email, I want to add a profile photo by taking a picture or choosing one from my gallery, and change it later in Settings, so that my roommates can recognize me.
* **[US-34 — Show pseudo instead of Firebase id in the Fridge Owner filter](https://github.com/ShareMate-Swent/sharemate/issues/264):** As a household member, I want to see members' pseudos instead of their Firebase ids in the Fridge "Owner" filter, and to set and edit my own pseudo, so that I can easily recognise who owns each item.

**Dependencies and scope:** Authentication comes before household onboarding. Settings provides access to membership and profile management; the members list and Owner filter use member profiles.

## Epic: Everyday Fridge Management & Food Waste Reduction

**Statement:** As a flatmate, I want to keep an accurate fridge inventory, identify what I can use and act before food expires so that I can plan meals and avoid waste, including when I am offline.

### User Stories

* **[US-3 — Offline Virtual Fridge View](https://github.com/ShareMate-Swent/sharemate/issues/10):** As a flatmate shopping without internet access, I want to view the cached virtual fridge inventory so that I know exactly what items I need to buy.
* **[US-4 — Add Item Manually to Fridge](https://github.com/ShareMate-Swent/sharemate/issues/11):** As a flatmate, I want to manually type and add a new grocery item to the virtual fridge so that the rest of the household can see the updated inventory.
* **[US-10 — Edit, Consume or Discard an Item](https://github.com/ShareMate-Swent/sharemate/issues/17):** As a user, I want to edit an item and mark it as eaten or thrown away so that my virtual fridge always matches my real one.
* **[US-11 — Filter and Sort Items](https://github.com/ShareMate-Swent/sharemate/issues/18):** As a user, I want to filter and sort my items by expiry date, category or owner so that I can quickly find what I need.
* **[US-12 — Shared and Personal Items](https://github.com/ShareMate-Swent/sharemate/issues/19):** As a flatmate sharing a fridge, I want to mark items as shared or personal so that everyone knows what they can use.
* **[US-17 — Images of items in the fridge](https://github.com/ShareMate-Swent/sharemate/issues/26):** As a roommate using ShareMate, I want each item in the virtual fridge to be displayed with an illustrative image, so that I can visually identify food items quickly at a glance.
* **[US-13 — Expiry Reminders](https://github.com/ShareMate-Swent/sharemate/issues/20):** As a user, I want to receive a reminder before food in my fridge expires so that I can eat it in time and avoid waste.
* **[US-20 — Expiry Notifications Parameters](https://github.com/ShareMate-Swent/sharemate/issues/106):** As a user, I want to customize expiry notification timing and frequency so that reminders suit my needs.
* **[US-9 — Automated Recipe Suggestions](https://github.com/ShareMate-Swent/sharemate/issues/16):** As a flatmate, I want to receive automated recipe suggestions based on the current virtual fridge inventory so that we can reduce food waste.

**Dependencies and scope:** Inventory operations use the user's current fridge and membership. Reminders and recipe suggestions use inventory data. Automated scanning and expense splitting remain grouped in the existing scanning epic.

## Epic: Household Communication & Shared Activity

**Statement:** As a household member, I want to discuss apartment matters, report incidents and see shared food activity in one conversation so that everyone can coordinate daily life.

### User Stories

* **[US-6 — Household Group Chat](https://github.com/ShareMate-Swent/sharemate/issues/13):** As a flatmate, I want to send a text message in a shared household chatroom so that I can easily discuss apartment matters with my roommates.
* **[US-7 — Incident Reporting & Push Notifications](https://github.com/ShareMate-Swent/sharemate/issues/14):** As a flatmate, I want to upload a photo to report an apartment incident (e.g., a broken sink) and trigger a push notification so that everyone is immediately aware of the issue.
* **[US-33 — Fridge activity badges in the household chat](https://github.com/ShareMate-Swent/sharemate/issues/265):** As a household member, I want a badge in the household chat whenever someone eats or throws away a fridge item, so that everyone knows what happened to shared food and who did it.

**Dependencies and scope:** Incident reporting and activity badges build on the household chat (US-6). Activity badges also use fridge actions (US-10); private items do not produce badges, and a badge failure must not block the fridge action. Notifications for activity badges are outside US-33.
