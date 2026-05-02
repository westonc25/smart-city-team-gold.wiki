# Create Post Page

**Author(s):** Nick Kooshki

## Brief Description

This screen is a modal sheet that slides up over the [Forum Feed](https://github.com/westonc25/smart-city-team-gold/wiki/Forum-Feed) and lets the user compose a new community post. Users land here after tapping the **+ Create Post** button at the top of the feed.

---

## Annotated Screenshot

<img width="530" height="559" alt="create-post-annotated" src="https://github.com/user-attachments/assets/c0c04eda-0dd8-4ea9-8bdf-246190499e8c" />

*Caption: The Create Post modal in its default state, sliding up over the Forum Feed. Three callouts highlight the key interactive areas: the **Category** chips that improve forum structure, the **Title** field that captures user input, and the **Post** button that submits the post to display on the feed.*

---

## Layout Reference

The screen is a bottom sheet modal layered on top of the Forum Feed. From top to bottom, the visible elements are:

1. **Modal Header** — The label *Create Post*.
2. **Subtitle / Helper Text** — *Share an update, event, question, or safety concern with the community.* This sets context for the user about what kinds of posts belong in the forum.
3. **Category Section** *(callout: "Added categories to improve forum structure")*
   - Section label: *Category*
   - A horizontal row of four selectable chips:
     - **General** (selected by default, filled blue)
     - **Events**
     - **Safety**
     - **Question**
   - Only one chip can be selected at a time. The selected chip is filled; unselected chips are outlined.
4. **Title Section** *(callout: "Captures the user input")*
   - Section label: *Title*
   - A single-line text field with placeholder text *Enter post title*.
5. **Post Body Section**
   - Section label: *Post*
   - A multi-line text area with placeholder text *What would you like to share?*
   - The field grows in height as the user types longer entries.
6. **Action Row** (bottom-right of the modal) *(callout on the **Post** button: "Submits the post to display on the feed")*
   - **Cancel** — secondary button, dismisses the modal without saving.
   - **Post** — primary filled button, submits the post.

The Forum Feed is partially visible behind the modal but is non-interactive while the modal is open.

---

## Control Reference Table

| Control | Action | Task Page |
| --- | --- | --- |
| **Category chip — General** | Tags the post as a general community update | [Submitting a Forum Post](https://github.com/westonc25/smart-city-team-gold/wiki/Submitting-a-Forum-Post) |
| **Category chip — Events** | Tags the post as an event, meetup, or community gathering | [Submitting a Forum Post](https://github.com/westonc25/smart-city-team-gold/wiki/Submitting-a-Forum-Post) |
| **Category chip — Safety** | Tags the post as a safety-related observation (outage, hazard, etc.) | [Submitting a Forum Post](https://github.com/westonc25/smart-city-team-gold/wiki/Submitting-a-Forum-Post) |
| **Category chip — Question** | Tags the post as a question for the community | [Submitting a Forum Post](https://github.com/westonc25/smart-city-team-gold/wiki/Submitting-a-Forum-Post) |
| **Title field** | Captures the short headline shown in the feed | [Submitting a Forum Post](https://github.com/westonc25/smart-city-team-gold/wiki/Submitting-a-Forum-Post) |
| **Post field** | Captures the full body content of the post | [Submitting a Forum Post](https://github.com/westonc25/smart-city-team-gold/wiki/Submitting-a-Forum-Post) |
| **Cancel button** | Closes the modal without submitting; any typed content is discarded | [Submitting a Forum Post](https://github.com/westonc25/smart-city-team-gold/wiki/Submitting-a-Forum-Post) |
| **Post button** | Submits the new post to the backend, geo-tagged to the user's current location | [Submitting a Forum Post](https://github.com/westonc25/smart-city-team-gold/wiki/Submitting-a-Forum-Post) |

---

## Navigation In / Out

**Entry points (how the user gets here):**
- From the [Forum Feed](https://github.com/westonc25/smart-city-team-gold/wiki/Forum-Feed) — by tapping the **+ Create Post** button at the top right of the feed header.

**Exit points (how the user leaves):**
- **Cancel** → Returns to the [Forum Feed](https://github.com/westonc25/smart-city-team-gold/wiki/Forum-Feed) with no changes; typed content is discarded.
- **Post** → Submits the post, closes the modal, and returns to the [Forum Feed](https://github.com/westonc25/smart-city-team-gold/wiki/Forum-Feed) with the newly created post inserted at the top.
- **Swipe down on the modal** → Same effect as Cancel; the modal is dismissed and any typed content is discarded.

---

## States

The Create Post screen has the following states:

| State | What the User Sees |
| --- | --- |
| **Default / Empty** | Modal opens with **General** preselected, both text fields empty, and the **Post** button enabled. |
| **In Progress** | User has typed in the Title and/or Post field. Content is held in the form until submitted or canceled. |
| **Submitting** | After tapping **Post**, the button enters a brief loading state while the request reaches the backend. |
| **Success** | On a successful response, the modal closes and the new post appears at the top of the feed. |
| **Error** | If the submission fails (network error, expired session, validation failure), an inline error message is shown above the action row and the user can retry. |

> **Tip:** If the on-screen keyboard covers the Post field while typing, the modal automatically lifts so the active field stays visible.

---

## Related Pages

**Process / Task pages:**
- [Submitting a Forum Post](https://github.com/westonc25/smart-city-team-gold/wiki/Submitting-a-Forum-Post) — step-by-step task guide for filling out and submitting this form

**Other Interface pages:**
- [Forum Feed](https://github.com/westonc25/smart-city-team-gold/wiki/Forum-Feed) — the feed the user returns to after submitting
- [Profile Page](https://github.com/westonc25/smart-city-team-gold/wiki/Profile-Page) — where the new post will also appear in the user's Post History
- [Login Screen](https://github.com/westonc25/smart-city-team-gold/wiki/Login-Screen) — if the user's session has expired, they are routed here before posting