# Browsing the Forum

**Author(s):** Derrick Stewart, Nick Kooshki

This page covers the tasks a user performs when reading community content in Smart City: viewing the feed, opening a post, reading comments, and filtering by category. For the layout of the feed itself, see the [Forum Feed](https://github.com/westonc25/smart-city-team-gold/wiki/Forum-Feed) interface page.

---

## Overview

The Community Forum is a geo-tagged feed of posts created by nearby residents. Each post includes a category, title, body, author, timestamp, and comment count. Posts are refreshed live as new content syncs from the backend, and opening a post shows its full content alongside its comment thread.

---

## Task 1 — Open the Forum

**Interface:** [Forum Feed](https://github.com/westonc25/smart-city-team-gold/wiki/Forum-Feed)

1. From any authenticated screen, tap the **Forum** tab in the bottom navigation bar.
2. The [Forum Feed](https://github.com/westonc25/smart-city-team-gold/wiki/Forum-Feed) loads, showing the **Community Forum** header, the post count, and a **+ Create Post** button.
3. While posts are loading, a loading state is shown. If no posts exist yet, an empty state reading **No posts yet** is displayed instead.

---

## Task 2 — Read Posts in the Feed

**Interface:** [Forum Feed](https://github.com/westonc25/smart-city-team-gold/wiki/Forum-Feed) — post cards

1. Scroll vertically through the feed to browse posts.
2. Each card shows:
    - A **category chip** (for example, *Safety*, *Events*, *Question*, *General*)
    - A **timestamp** (relative, such as *2h ago*)
    - A **title** and a short **preview** of the post body
    - The **author's display name**
    - The **comment count**
3. Pull down on the feed to refresh and pull in any new posts from the backend.

---

## Task 3 — Open a Post and Read Its Comments

**Interface:** Post Detail screen (opened from the [Forum Feed](https://github.com/westonc25/smart-city-team-gold/wiki/Forum-Feed))

1. In the feed, tap any post card.
2. The post detail screen opens, showing:
    - The full post title and body
    - The author and timestamp
    - The category chip
    - The full list of comments beneath the post, ordered by time
3. Scroll to read all comments on the post.
4. Tap the **back arrow** in the top-left to return to the feed.

> **Note:** New comments made by any user sync globally across the app — if a comment is added while you are viewing the post, it appears automatically without needing to refresh.

---

## Task 4 — Add a Comment to a Post

**Interface:** Post Detail screen

1. Open the post as described in Task 3.
2. Tap the comment input field at the bottom of the screen.
3. Type your comment.
4. Tap the **send** button to submit.
5. The comment appears in the thread immediately and is visible to other users browsing the same post.

> You must be logged in to add a comment. If your session has expired, the app prompts you to log in again via the [Login Screen](https://github.com/westonc25/smart-city-team-gold/wiki/Login-Screen).

---

## Task 5 — Understand Post Categories

Posts are tagged with one of the following categories when they are created. The color-coded chip helps you scan the feed quickly:

| Category | Typical Use |
| --- | --- |
| **General** | Everyday community updates and discussion |
| **Events** | Meetups, clean-ups, gatherings, and scheduled activities |
| **Safety** | Outages, hazards, or safety-related observations |
| **Question** | Requests for information from the community |

For details on how these categories are set when creating a post, see [Submitting a Forum Post](https://github.com/westonc25/smart-city-team-gold/wiki/Submitting-a-Forum-Post).

---

## Common Issues

| Symptom | Likely Cause | What To Do |
| --- | --- | --- |
| Feed is empty with "No posts yet" | No posts in your area, or backend returned no results | Try pulling to refresh; create the first post with **+ Create Post** |
| Posts do not load | Network error or expired session | Check your connection; if prompted, log in again |
| New comment not appearing | Global sync briefly delayed | Wait a moment or navigate out and back into the post |
| Cannot tap **+ Create Post** | User not authenticated | Log in from the [Login Screen](https://github.com/westonc25/smart-city-team-gold/wiki/Login-Screen) |

---

## Related Pages

- [Forum Feed](https://github.com/westonc25/smart-city-team-gold/wiki/Forum-Feed) — interface reference for the feed layout
- [Create Post](https://github.com/westonc25/smart-city-team-gold/wiki/Create-Post) — interface reference for the post creation form
- [Submitting a Forum Post](https://github.com/westonc25/smart-city-team-gold/wiki/Submitting-a-Forum-Post) — step-by-step task guide for creating a new post
- [Navigating the Map](https://github.com/westonc25/smart-city-team-gold/wiki/Navigating-the-Map) — see the locations posts are tied to