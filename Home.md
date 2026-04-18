# Smart City Introduction

Welcome to the **Smart City** wiki. The central reference for understanding, navigating, and contributing to the Smart City mobile application built by Team Gold.

Smart City is a community-driven mobile app that connects residents to their local environment. Users can explore an interactive map of their surroundings, report and browse community forum posts tied to real locations, navigate to destinations with turn-by-turn directions, and manage their personal profile all from one place.

---
## What the App Does

| Feature | Description |
|---|---|
| 🗺️ **Interactive Map** | Explore your city using a real-time Mapbox-powered map with your live location |
| 🔍 **Location Search** | Search for places near you and get driving directions with ETA |
| 🧭 **Turn-by-Turn Navigation** | Step-by-step route guidance updated as you move |
| 💬 **Community Forum** | Browse, create, and vote on geo-tagged posts from residents nearby |
| 🖼️ **Photo Posts** | Attach photos to forum posts to provide visual context |
| 📍 **Distance Awareness** | See how far each forum post is from your current location |
| 🔔 **Notifications** | Receive in-app alerts for community activity and city updates |
| 👤 **User Profiles** | Manage your account, view your post history, and control preferences |

---
## Getting Started

If you are a **new contributor or reviewer**, start here:

1. **[[Login Screen]]** — How users sign in or create an account
2. **[[Sign Up Screen]]** — Account creation flow and validation
3. **[[Interfaces]]** — Overview of all screens and how they connect
4. **[[Map Screen]]** — The primary map view and its controls
5. **[[Forum Feed]]** — How community posts are listed and filtered

---

## Core Wiki Pages

### 🗺️ Map & Navigation
- [[Map Screen]] — Map view, search, and location tracking
- [[Navigating the Map]] — How routing and turn-by-turn navigation works

### 💬 Forum & Community
- [[Forum Feed]] — Browsing and filtering community posts
- [[Browsing the Forum]] — Reading posts and comments
- [[Create Post]] — How to submit a new forum post
- [[Submitting a Forum Post]] — Step-by-step post creation guide

### 👤 Account & Profile
- [[Login Screen]] — Authentication entry point
- [[Sign Up Screen]] — New user registration
- [[User Authentication]] — How sessions and tokens work
- [[Profile Page]] — Viewing and editing your profile
- [[Managing Profile]] — Updating account info and preferences

### 📚 Reference
- [[Interfaces]] — Full interface and screen map
- [[Table of Contents]] — Complete wiki index
- [[Glossary]] — Key terms and definitions
- [[Process]] — Development process and workflow
- [[References]] — External resources and libraries used

---

## Tech Stack

Smart City is built with the following core technologies:

- **React Native** (via Expo) — Cross-platform mobile framework
- **Expo Router** — File-based navigation
- **Mapbox** (`@rnmapbox/maps`) — Interactive maps, routing, and search
- **Elysia + Bun** — Backend API server
- **expo-notifications** — Push notification support
- **expo-location** — Device GPS and location services
- **expo-image-picker** — Photo capture and gallery access

---
## Project Structure

```
smart-city-team-gold/
├── mobile/          # React Native / Expo app
│   ├── app/         # Screens (Expo Router)
│   ├── components/  # Reusable UI components
│   ├── context/     # Global state (Forum, Notifications)
│   ├── lib/         # Utility services (API, distance, notifications)
│   └── types/       # TypeScript type definitions
└── backend/         # Elysia/Bun API server
```


## Contributing

All development takes place on the [GitHub repository](https://github.com/westonc25/smart-city-team-gold). Feature work is done on branches and merged into `main` via pull requests.

For questions about specific screens or features, refer to the relevant wiki page linked above or reach out in the team channel.

---
Author(s): Tony Cairuz