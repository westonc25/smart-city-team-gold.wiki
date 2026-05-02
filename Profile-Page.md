# Profile Page

**Author(s): Nick Kooshki** 

## Brief Description

This page is the user's account hub in Smart City. It is where users update their account info, change their password, manage notification preferences, and review their post history. Users land here by tapping the **Profile** tab in the bottom navigation bar.

---

## Annotated Screenshots

The Profile Page is taller than a single phone screen, so it is shown here in two views.

### View 1 — Account Management

<img width="533" height="596" alt="profile-account-management" src="https://github.com/user-attachments/assets/7ed96f2e-7821-4953-b93c-b6d8cad6dbf2" />

*Caption: The top half of the Profile Page (Account Management view), showing the profile picture, **Change Profile Picture** button, **Account Information** card (Name and Email), and **Security** card (Password and **Update Password** button). The callout highlights the section as the part of the screen that provides account management.*

### View 2 — Preferences & Activity

<img width="526" height="596" alt="profile-preferences-activity" src="https://github.com/user-attachments/assets/6377e1f0-1e9b-420e-89e8-fece19c3a89b" />

*Caption: The bottom half of the Profile Page (Preferences & Activity view), showing the **Preferences** card with the Notifications toggle, the **Save Changes** and **Cancel** buttons, and the **Post History** list. Two callouts highlight the **Notifications** toggle (allows users to customize account preferences) and the **Post History** section (tracks user activity through post history).*

---

## Layout Reference

The Profile Page is a vertically scrolling screen. From top to bottom, the visible elements are:

1. **Profile Header**
   - **Profile picture** — a circular avatar at the top of the screen showing the user's current photo (or a default placeholder).
   - **Heading** — *Profile*
   - **Subtitle** — *Manage your account information, preferences, and post history.*
   - **Change Profile Picture button** — opens the device's photo picker so the user can select a new image.
2. **Account Information Card** *(part of the "Provides account management" callout)*
   - Section label: *Account Information*
   - **Name** field — editable text field, prefilled with the user's current display name (e.g., *John Doe*).
   - **Email** field — editable text field, prefilled with the user's current email address (e.g., *john@example.com*).
3. **Security Card** *(part of the "Provides account management" callout)*
   - Section label: *Security*
   - **Password** field — masked text field for entering a new password.
   - **Update Password** button — submits the new password to the backend.
4. **Preferences Card** *(callout: "Allow users to customize account preferences")*
   - Section label: *Preferences*
   - **Notifications toggle** — a single switch labeled *Notifications* with the helper text *Receive updates about your posts, replies, and account activity.*
5. **Action Row**
   - **Save Changes** button — primary filled button. Persists changes to Account Information and Preferences. Appears disabled until a field is edited.
   - **Cancel** button — discards unsaved edits and reverts the fields to their last saved values.
6. **Post History Card** *(callout: "Tracks user activity through post history")*
   - Section label: *Post History* with a count on the right (for example, *3 posts*)
   - A vertical list of cards, one per post created by the user. Each card displays:
     - The post **category** (uppercase, color-coded — *GENERAL*, *QUESTION*, *SAFETY*, etc.)
     - A relative **timestamp** (for example, *2 hours ago*, *Yesterday*, *3 days ago*)
     - The post **title**
     - A summary line showing **likes** count and **comments** count
7. **Bottom Tab Bar** — present on all authenticated screens, with **Map**, **Forum**, and **Profile** (active) tabs.

---

## Control Reference Table

| Control | Action | Task Page |
| --- | --- | --- |
| **Change Profile Picture button** | Opens the device photo picker; selected image replaces the profile picture | [Managing Profile](https://github.com/westonc25/smart-city-team-gold/wiki/Managing-Profile) |
| **Name field** | Edits the user's display name | [Managing Profile](https://github.com/westonc25/smart-city-team-gold/wiki/Managing-Profile) |
| **Email field** | Edits the user's email address | [Managing Profile](https://github.com/westonc25/smart-city-team-gold/wiki/Managing-Profile) |
| **Password field** | Captures a new password to replace the current one | [Managing Profile](https://github.com/westonc25/smart-city-team-gold/wiki/Managing-Profile) |
| **Update Password button** | Submits the new password to the backend | [Managing Profile](https://github.com/westonc25/smart-city-team-gold/wiki/Managing-Profile) |
| **Notifications toggle** | Enables or disables in-app notifications about posts, replies, and account activity | [Managing Profile](https://github.com/westonc25/smart-city-team-gold/wiki/Managing-Profile) |
| **Save Changes button** | Persists edits to Account Information and Preferences | [Managing Profile](https://github.com/westonc25/smart-city-team-gold/wiki/Managing-Profile) |
| **Cancel button** | Reverts all unsaved changes back to the last saved values | [Managing Profile](https://github.com/westonc25/smart-city-team-gold/wiki/Managing-Profile) |
| **Post History card** | Tapping a card opens the post in the forum so the user can read its comments | [Browsing the Forum](https://github.com/westonc25/smart-city-team-gold/wiki/Browsing-the-Forum) |
| **Map tab** | Switches to the Map Screen | — |
| **Forum tab** | Switches to the Forum Feed | — |

---

## Navigation In / Out

**Entry points (how the user gets here):**
- From any authenticated screen — by tapping the **Profile** tab in the bottom navigation bar.

**Exit points (how the user leaves):**
- **Map tab** → switches to the [Map Screen](https://github.com/westonc25/smart-city-team-gold/wiki/Map-Screen).
- **Forum tab** → switches to the [Forum Feed](https://github.com/westonc25/smart-city-team-gold/wiki/Forum-Feed).
- **Tap a Post History card** → opens that post in the forum so the user can read its comments.
- **Change Profile Picture** → temporarily routes to the device's native photo picker; the user returns to the Profile Page once they confirm or cancel.

---

## States

The Profile Page has the following states:

| State | What the User Sees |
| --- | --- |
| **Loading** | While account info and post history are being fetched, a loading indicator is shown in place of each section's content. |
| **Loaded / Default** | All sections populated with the user's current data. **Save Changes** is disabled until a field is edited. |
| **Editing** | One or more fields have been changed. **Save Changes** becomes active. **Cancel** is also active. |
| **Saving** | After tapping **Save Changes** or **Update Password**, the button enters a brief loading state while the backend processes the request. |
| **Success** | On a successful save, the field values are committed and a brief confirmation is shown. |
| **Error** | If a request fails (network issue, weak password, expired session), an inline error message appears under the relevant field and the user can retry. |
| **Empty Post History** | A user who has not yet created any posts sees an empty-state message in place of the post list, prompting them to visit the [Forum Feed](https://github.com/westonc25/smart-city-team-gold/wiki/Forum-Feed). |

> **Note:** The like and comment counts shown on each Post History card are pulled live from the backend, so a post you created earlier may show updated engagement numbers when you return to this screen.

---

## Related Pages

**Process / Task pages:**
- [Managing Profile](https://github.com/westonc25/smart-city-team-gold/wiki/Managing-Profile) — step-by-step task guide for editing account info, updating password, and managing preferences
- [Browsing the Forum](https://github.com/westonc25/smart-city-team-gold/wiki/Browsing-the-Forum) — reading and commenting on posts opened from your Post History
- [User Authentication](https://github.com/westonc25/smart-city-team-gold/wiki/User-Authentication) — covers session handling

**Other Interface pages:**
- [Forum Feed](https://github.com/westonc25/smart-city-team-gold/wiki/Forum-Feed) — accessible from the Forum tab; also where posts in your history are displayed
- [Map Screen](https://github.com/westonc25/smart-city-team-gold/wiki/Map-Screen) — accessible from the Map tab
- [Create Post](https://github.com/westonc25/smart-city-team-gold/wiki/Create-Post) — submitting new posts that will appear in your Post History