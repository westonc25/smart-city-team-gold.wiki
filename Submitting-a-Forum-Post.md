# Submitting a Forum Post

**Author(s):** Derrick Stewart, Nick Kooshki, Weston Carmack

This page walks through the task of creating a new community forum post in Smart City. For the layout and fields referenced below, see the [Create Post](https://github.com/westonc25/smart-city-team-gold/wiki/Create-Post) interface page.

---

## Overview

Posts in Smart City are geo-tagged to a location so that other residents nearby can see and respond to them. Every post has a category, a title, and a body. Once submitted, the post appears in the [Forum Feed](https://github.com/westonc25/smart-city-team-gold/wiki/Forum-Feed) for other users in the area to browse and comment on.

> You must be logged in to create a post. If you are not authenticated, see [User Authentication](https://github.com/westonc25/smart-city-team-gold/wiki/User-Authentication) first.

---

## Task 1 — Open the Create Post Form

**Interface:** [Create Post](https://github.com/westonc25/smart-city-team-gold/wiki/Create-Post)

1. Tap the **Forum** tab in the bottom navigation bar to open the [Forum Feed](https://github.com/westonc25/smart-city-team-gold/wiki/Forum-Feed).

<img width="655" height="237" alt="Image" src="https://github.com/user-attachments/assets/0e4c2c0e-cd70-45d3-a165-ee18920314c3" />

2. In the top-right corner of the feed, tap the **+ Create Post** button.

<img width="282" height="212" alt="Image" src="https://github.com/user-attachments/assets/f208a139-481b-41c8-809d-65cf45f8999a" />

3. The [Create Post](https://github.com/westonc25/smart-city-team-gold/wiki/Create-Post) sheet slides up over the feed, ready for input.

<img width="216" height="480" alt="Image" src="https://github.com/user-attachments/assets/2e1974a1-372c-44d9-8598-63c3c3fbce46" />

---

## Task 2 — Choose a Category

**Interface:** [Create Post](https://github.com/westonc25/smart-city-team-gold/wiki/Create-Post) — category chips

1. At the top of the form, find the **Category** row.

<img width="284" height="78" alt="Image" src="https://github.com/user-attachments/assets/6e2cbf4c-af8b-435b-8f0e-45b3eb65d9c0" />

2. Tap the chip that best describes your post:
    - **General** — everyday updates and discussion
    - **Events** — community events, meetups, and clean-ups
    - **Safety** — hazards, outages, or safety observations
    - **Question** — requests for information from the community
3. The selected chip is highlighted. Only one category can be selected.

> Choosing the right category helps other residents find your post while browsing the [Forum Feed](https://github.com/westonc25/smart-city-team-gold/wiki/Forum-Feed).

---

## Task 3 — Write the Post Title

**Interface:** [Create Post](https://github.com/westonc25/smart-city-team-gold/wiki/Create-Post) — title field

1. Tap the **Title** field (labeled *Enter post title*).

<img width="338" height="78" alt="Image" src="https://github.com/user-attachments/assets/097bc600-398c-4ae1-8b45-08c51280d87f" />

2. Type a short, descriptive title that summarizes your post.
3. Keep the title concise — this is what users see first in the feed.

---

## Task 4 — Write the Post Body

**Interface:** [Create Post](https://github.com/westonc25/smart-city-team-gold/wiki/Create-Post) — post body field

1. Tap the **Post** field (labeled *What would you like to share?*).

<img width="342" height="143" alt="Image" src="https://github.com/user-attachments/assets/85571c8d-780f-4b5f-8a4f-8565220d3604" />

2. Type the full text of your post, including any relevant details.
3. The field expands as you type to fit longer entries.

---

## Task 5 — Submit the Post

**Interface:** [Create Post](https://github.com/westonc25/smart-city-team-gold/wiki/Create-Post) — action buttons

1. Once the category, title, and body are filled in, tap the **Post** button in the bottom-right of the form.

<img width="273" height="89" alt="Image" src="https://github.com/user-attachments/assets/53b1754f-a18d-4cb1-989d-dce830801ea2" />

2. The app sends the post to the backend, tagged with your current location and session.
3. On success:
    - The form closes.
    - The new post appears at the top of the [Forum Feed](https://github.com/westonc25/smart-city-team-gold/wiki/Forum-Feed).
    - Other users in the area see the post in their feed as it syncs.
4. To discard your post without submitting, tap **Cancel** instead. The form closes and no post is created.

<img width="268" height="81" alt="Image" src="https://github.com/user-attachments/assets/d0255f3a-5503-4e7f-a801-1decfb3b01a8" />

---

## Task 6 — View and Manage Your Post

**Interface:** [Profile Page](https://github.com/westonc25/smart-city-team-gold/wiki/Profile-Page) — Post History

1. After submitting, tap the **Profile** tab in the bottom navigation bar.

<img width="317" height="66" alt="Image" src="https://github.com/user-attachments/assets/5a887572-c424-4495-a9d8-7b9d4a50552a" />

2. Scroll to the **Post History** section of the [Profile Page](https://github.com/westonc25/smart-city-team-gold/wiki/Profile-Page).
3. Your newly submitted post appears in the list along with its timestamp, category, and engagement counts.

<img width="345" height="565" alt="Image" src="https://github.com/user-attachments/assets/a007680b-0d86-4e4b-8465-216f1bc2ed14" />

4. Tap any post in your history to reopen it and read comments.

---

## Common Issues

| Symptom | Likely Cause | What To Do |
| --- | --- | --- |
| **Post** button is disabled | A required field (category, title, or body) is missing | Fill in all fields and try again |
| Post fails to submit | Network error or expired session | Check your connection and log in again if prompted |
| Post does not appear in the feed | Brief sync delay | Pull down on the feed to refresh |
| Location tag is missing | Location permission not granted | Enable location in device settings, then retry |

---

## Related Pages

- [Create Post](https://github.com/westonc25/smart-city-team-gold/wiki/Create-Post) — interface reference for the post creation form
- [Forum Feed](https://github.com/westonc25/smart-city-team-gold/wiki/Forum-Feed) — interface reference for where your post appears after submission
- [Browsing the Forum](https://github.com/westonc25/smart-city-team-gold/wiki/Browsing-the-Forum) — how to read and comment on other posts
- [User Authentication](https://github.com/westonc25/smart-city-team-gold/wiki/User-Authentication) — log in before creating a post