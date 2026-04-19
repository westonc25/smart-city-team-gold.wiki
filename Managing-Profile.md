# Managing Profile

**Author(s):** Derrick Stewart, Nick Kooshki

This page covers the tasks a user performs to manage their account in Smart City: updating account information, changing passwords, adjusting preferences, reviewing post history, and signing out. For the layout and fields referenced below, see the [Profile Page](https://github.com/westonc25/smart-city-team-gold/wiki/Profile-Page) interface page.

---

## Overview

The Profile tab is where users maintain their account. It is divided into four sections: a header with a profile picture, **Account Information**, **Security**, **Preferences**, and **Post History**. All changes are persisted to the backend and tied to the user's authenticated session.

> All tasks on this page require an active session. If you are not logged in, see [User Authentication](https://github.com/westonc25/smart-city-team-gold/wiki/User-Authentication).

---

## Task 1 — Open Your Profile

**Interface:** [Profile Page](https://github.com/westonc25/smart-city-team-gold/wiki/Profile-Page)

1. Tap the **Profile** tab in the bottom navigation bar.
2. The [Profile Page](https://github.com/westonc25/smart-city-team-gold/wiki/Profile-Page) opens with your profile picture, account info, security controls, preferences, and post history.

---

## Task 2 — Change Your Profile Picture

**Interface:** [Profile Page](https://github.com/westonc25/smart-city-team-gold/wiki/Profile-Page) — header

1. At the top of the [Profile Page](https://github.com/westonc25/smart-city-team-gold/wiki/Profile-Page), tap **Change Profile Picture**.
2. Grant photo library access if prompted.
3. Choose an image from your device.
4. Confirm the selection. The new picture uploads and replaces the existing one across the app.

---

## Task 3 — Update Account Information

**Interface:** [Profile Page](https://github.com/westonc25/smart-city-team-gold/wiki/Profile-Page) — Account Information section

1. In the **Account Information** section, tap the **Name** field.
2. Edit your display name.
3. Tap the **Email** field to edit your email address if needed.
4. Tap **Save Changes** to persist your updates.
5. A confirmation indicates the update was saved; if there was a problem, an error message appears instead.

---

## Task 4 — Update Your Password

**Interface:** [Profile Page](https://github.com/westonc25/smart-city-team-gold/wiki/Profile-Page) — Security section

1. Scroll to the **Security** section of the [Profile Page](https://github.com/westonc25/smart-city-team-gold/wiki/Profile-Page).
2. In the **Password** field, enter your new password.
3. Tap **Update Password**.
4. On success, your password is changed immediately and the next login will require the new password.
5. On failure (for example, password too weak), an error message is displayed.

---

## Task 5 — Manage Preferences

**Interface:** [Profile Page](https://github.com/westonc25/smart-city-team-gold/wiki/Profile-Page) — Preferences section

1. Scroll to the **Preferences** section.
2. Toggle **Notifications** on or off to control whether you receive in-app alerts about:
    - New comments on your posts
    - Replies and interactions on content you have engaged with
    - Account activity
3. Tap **Save Changes** to persist your preferences.
4. To discard edits without saving, tap **Cancel**.

---

## Task 6 — Review Your Post History

**Interface:** [Profile Page](https://github.com/westonc25/smart-city-team-gold/wiki/Profile-Page) — Post History section

1. Scroll to the **Post History** section of the [Profile Page](https://github.com/westonc25/smart-city-team-gold/wiki/Profile-Page).
2. Each entry shows:
    - The post's **category** and **timestamp**
    - The post **title**
    - **Like** and **comment** counts
3. Tap any post to reopen it in the forum and read comments.
4. The total number of posts you have made is displayed at the top of the section.

---

## Task 7 — Log Out

**Interface:** [Profile Page](https://github.com/westonc25/smart-city-team-gold/wiki/Profile-Page) — logout control

1. Scroll to the bottom of the [Profile Page](https://github.com/westonc25/smart-city-team-gold/wiki/Profile-Page).
2. Tap **Log Out**.
3. Your session token is cleared from the device and you are returned to the [Login Screen](https://github.com/westonc25/smart-city-team-gold/wiki/Login-Screen).

---

## Common Issues

| Symptom | Likely Cause | What To Do |
| --- | --- | --- |
| **Save Changes** does nothing | No fields were edited | Edit a field before saving |
| Password update rejected | Password does not meet strength requirements | Use a stronger password and retry |
| Profile picture does not update | Photo permission denied or upload failed | Grant permission in device settings and retry |
| Post history is empty | You have not created any posts yet | Create a post from [Submitting a Forum Post](https://github.com/westonc25/smart-city-team-gold/wiki/Submitting-a-Forum-Post) |
| Changes revert after saving | Session expired during the request | Log in again via [User Authentication](https://github.com/westonc25/smart-city-team-gold/wiki/User-Authentication) and retry |

---

## Related Pages

- [Profile Page](https://github.com/westonc25/smart-city-team-gold/wiki/Profile-Page) — interface reference for the profile layout
- [User Authentication](https://github.com/westonc25/smart-city-team-gold/wiki/User-Authentication) — logging in, signing up, and signing out
- [Submitting a Forum Post](https://github.com/westonc25/smart-city-team-gold/wiki/Submitting-a-Forum-Post) — create new posts that appear in your post history
- [Browsing the Forum](https://github.com/westonc25/smart-city-team-gold/wiki/Browsing-the-Forum) — review comments on your posts