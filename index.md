---
layout: default
title: Bowz Bops
---

## Overview

Bowz Bops is a music-sharing application for the UH Mānoa
community. Students can create playlists, share their favorite
songs, and discover playlists for studying, working out,
partying, or going to the beach.

Users can organize songs into playlists and provide information
such as the song title, artist, year, genre, and an optional
Spotify or YouTube link. They can browse other users' playlists
and like their favorites.

Bowz Bops focuses on music shared by the campus community.
User profiles, personal playlists, and likes provide an
individual experience, while category rankings help students
discover popular playlists.

### Project Links

- [GitHub Organization](https://github.com/bowz-bops)
- [Application Repository](https://github.com/bowz-bops/bowz-bops)
- [Documentation Repository](https://github.com/bowz-bops/bowz-bops.github.io)

### Team Contract

[Read our signed Team Contract](https://docs.google.com/document/d/1ABdf0wHjsd3Jak8W_jqSBIyNmYgeHcjmLPMzYItvUhA/edit?usp=drivesdk)

Our team contract records our agreed contribution and behavior expectations,
conflict-resolution process, and each member's signature. It is publicly
accessible with read-only access.

## Deployment

[Visit the live Bowz Bops application](https://bowz-bops.vercel.app/).

The application is hosted on Vercel. The live app includes the M1 My Playlists and Leaderboard mockups.

## User Guide

These screenshots were captured from the deployed application on November 19, 2026.
The M1 pages demonstrate the navigation, layout, and intended interactions.
Playlist likes, saves, profile edits, and form changes are demonstrations and do
not persist to the database or synchronize between pages. Refreshing resets them.
Playback controls are visual demonstrations, not an audio streaming service.

### Landing Page

The landing page introduces Bowz Bops with a tropical, vinyl-inspired background
and buttons for **Sign In** and **Create Account**. The shared navbar links to
Discover, Create Playlist, Leaderboard, and My Playlists.

[Open the landing page](https://bowz-bops.vercel.app/)

![Deployed Bowz Bops landing page with tropical background and shared navigation](images/screenshots/m1/landing-page.jpg)

*Landing page by Kenneth Hironaka.*

### Sign In Page

Enter an email and password to use the existing account authentication flow.
The page includes a link to Create Account and uses the landing page's background
and shared navigation. Live seed passwords are shared privately, not in this guide.

[Open Sign In](https://bowz-bops.vercel.app/auth/signin)

![Sign In page with email and password fields](images/screenshots/m1/sign-in.jpg)

### Create Account Page

The current registration form has **Email**, **Password**, and **Confirm Password**
fields, along with **Create Account**, **Reset**, and a link back to Sign In.
Username and display-name fields from the original paper sketch are not part of
this version. This screen documents the current account form, not completed
playlist or profile database integration.

[Open Create Account](https://bowz-bops.vercel.app/auth/signup)

![Create Account page showing the current registration fields](images/screenshots/m1/create-account.jpg)

*Account page styling by Kenneth Hironaka.*

### Discover Playlists

Browse fictional campus playlists grouped into **Studying**, **Beach**,
**Workout**, **Chill**, and **Party**. Category shortcuts jump to each section;
search narrows the sample collection, and expandable sections reveal additional
playlists. Cards include creator links, a playlist preview, and temporary Like,
Save, and Share controls. The separate Playlist Details page provides a longer
track-list view.

The team's planned category set also includes **Commuting** and **Throwbacks**;
those two categories are not yet shown in this Discover mockup. The create/edit
forms also still contain some earlier category labels, to be aligned in M2.

[Open Discover Playlists](https://bowz-bops.vercel.app/discover)

![Discover Playlists mockup showing the campus directory and category shortcuts](images/screenshots/m1/discover.jpg)

*Discover mockup by Timothy Lovejoy.*

### Playlist Details

The detail view shows a sample playlist's cover, title, creator, category,
description, likes, track count, and total duration. The track table includes
song titles, artists, years, durations, and example external listening links.
Search, sorting, playlist selection, and temporary like/save/share controls
demonstrate the intended experience. Play/pause controls do not stream audio,
and some external links are examples rather than song-specific destinations.
**Add Song** currently opens a notice for future database integration.

[Open Playlist Details](https://bowz-bops.vercel.app/playlist-details)

![Playlist Details mockup showing a sample playlist overview and track-list controls](images/screenshots/m1/playlist-details.jpg)

*Playlist Details mockup by Timothy Lovejoy.*

### Create Playlist

The creation form has playlist name, category, visibility, and song fields for
title, artist, year, genre, and an optional link. The plus button adds a song to
the working list and the trash button removes it. **Save** and **Finish** display
local feedback; they do not create a database record. One sample track is present
initially. Both the navbar's **Create Playlist** link and the button inside
My Playlists open this page.

[Open Create Playlist](https://bowz-bops.vercel.app/create-playlist)

![Create Playlist mockup with playlist information and song-entry controls](images/screenshots/m1/create-playlist.jpg)

### Edit Playlist

The edit form starts with the sample **John's Bops** playlist. Users can change
its name, category, visibility, and working track list, then try **Save** or
**Reset**. The **Edit** buttons on My Playlists now open this page, but they do not
yet load the selected card's data. Loading the selected playlist, enforcing
ownership, and saving changes to PostgreSQL are M2 work.

[Open Edit Playlist](https://bowz-bops.vercel.app/edit-playlist)

![Edit Playlist mockup showing the sample playlist and Reset control](images/screenshots/m1/edit-playlist.jpg)

*Create and Edit webpage mockups by Mona Mutzenberg, based on the team's paper designs.*

### My Profile and Playlists

The sample profile appears above a searchable, sortable collection of owned
playlists. **Saved Playlists** is underneath the owned collection. Cards show
illustrated cover art, category, song count, and likes. **View** opens a sample
track dialog; **Edit** opens the separate edit-page mockup. The sample collection
includes **Campus Commute** (Commuting) and **Throwback Rotation** (Throwbacks),
alongside the Studying, Beach, and Workout playlists. Search matches playlist
titles and categories, including these two new categories.

**Edit Profile** previews changes to name, username, bio, profile picture, and
background. **Share** provides a copyable link and Facebook, Twitter/X, Instagram,
Spotify, and YouTube icons. Facebook and X open sharing destinations; the other
icons copy the link with instructions. These controls do not publish directly to
all of those services. Removing a saved playlist offers Undo. Profile and saved
changes are local to this page and reset on refresh.

[Open My Playlists](https://bowz-bops.vercel.app/my-playlists)

![My Profile and Playlists mockup with profile banner, owned playlists, and Saved Playlists below](images/screenshots/m1/my-playlists.jpg)

*My Playlists mockup by Katrina Flessas. The November 19 M1 screenshot predates
the Commuting and Throwbacks sample playlists.*

### Leaderboard

The Leaderboard highlights the top three sample playlists and lists all sample
rankings in **The full rotation**. Its category filters include **Studying**,
**Commuting**, **Beach**, **Workout**, **Chill**, **Party**, and **Throwbacks**.
Campus Commute and Throwback Rotation provide sample results for the two added
categories. Category filters narrow the list; playlist
controls open track previews, and creator links open sample creator profiles.
Like and save controls demonstrate local state only and do not update the My
Playlists collection or a database-backed ranking.

[Open Leaderboard](https://bowz-bops.vercel.app/leaderboard)

![Leaderboard mockup with top-three playlists, category filters, and complete ranking table](images/screenshots/m1/leaderboard.jpg)

*Initial Leaderboard mockup by Katrina Flessas; Mona Mutzenberg owns its M2 development.
The November 19 M1 screenshot predates the Commuting and Throwbacks filters.*

### Original Paper Designs

The initial sketches remain available for comparison with the implemented M1 mockups:
[Landing](images/mockups/landing-page-mockup.jpg),
[Sign In](images/mockups/sign-in-mockup.jpg),
[Create Account](images/mockups/create-account-mockup.jpg),
[Discover](images/mockups/discover-playlists-mockup.jpg),
[Playlist Details](images/mockups/display-playlist-mockup.jpg),
[Create Playlist](images/mockups/create-playlist-mockup.jpg),
[Edit Playlist](images/mockups/edit-playlist-mockup.jpg), and
[My Playlists](images/mockups/profile-my-playlists.jpg).

## Community Feedback

Community feedback has not yet been collected.

This section will describe feedback from UH Mānoa users and
changes made in response to their suggestions.

## Developer Guide

### Technology

- Next.js
- React
- Bootstrap 5
- PostgreSQL
- Prisma
- GitHub
- Vercel
- Neon (hosted PostgreSQL)

### Local Installation

Use Node.js 24 LTS, npm, Git, and a PostgreSQL database. The application uses
Next.js 16, React 19, Prisma 7, and NextAuth. You can use a local PostgreSQL
server; pgAdmin is an optional database client. The deployed application uses
PostgreSQL hosted on Neon.

1. Clone the **application** repository and install its locked dependencies:

   ```sh
   git clone https://github.com/bowz-bops/bowz-bops.git
   cd bowz-bops
   npm ci
   ```

2. Create an empty local development database, or obtain access to the team's
   designated Neon development/preview branch. In Neon, open the project,
   select the intended branch, and use **Connect** to obtain its connection
   string. Keep the SSL parameters supplied by Neon. Avoid using production for
   development or test runs.

3. Create `.env` in the application root. Replace every placeholder below:

   ```dotenv
   DATABASE_URL="postgresql://USER:PASSWORD@HOST:5432/DATABASE"
   AUTH_SECRET="REPLACE_WITH_A_LONG_RANDOM_SECRET"
   AUTH_URL="http://localhost:3000"
   SEED_ADMIN_PASSWORD="CHOOSE_A_PRIVATE_LOCAL_TEST_PASSWORD"
   SEED_USER_PASSWORD="CHOOSE_A_PRIVATE_LOCAL_TEST_PASSWORD"
   ```

   Generate a random authentication secret with
   `node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"`.
   `DATABASE_URL` tells Prisma where to connect. `AUTH_SECRET` protects sign-in
   sessions. The seed variables supply initial account passwords without putting
   passwords in source code. These variables serve different purposes; changing
   them does not repair TypeScript or ESLint errors. `.env` is ignored by Git.

4. Generate the client and apply the existing migrations:

   ```sh
   npx prisma generate
   npx prisma migrate deploy
   npm run seed
   npm run dev
   ```

   Open [localhost:3000](http://localhost:3000). The current seed account emails
   are listed in `config/settings.development.json`; use the private seed password
   you supplied. Seeding does not replace existing account passwords. At this
   stage the seed script creates template accounts and template records; playlist
   fixtures and seed profiles are tracked separately in
   [application issue #25](https://github.com/bowz-bops/bowz-bops/issues/25).
   Loading the schema does not automatically connect every page to the database.

Use `prisma migrate dev` only when intentionally developing a new schema
migration on a development database. Do not reset or reseed production while
following these setup instructions.

### Checks and Browser Tests

```sh
npm run lint
npm run build
npx playwright install
npm run playwright
```

Playwright starts the production server itself, so build first. Its specs are in
`tests/`; each page owner maintains the tests for their page. The existing suite
uses seeded template accounts. GitHub Actions provisions a disposable PostgreSQL
service, applies migrations, seeds test accounts, then runs lint, build and the
browser tests.

For local browser testing, use a **separate disposable local database** and set
`DATABASE_URL`, `AUTH_SECRET`, `AUTH_URL`, and the seed password variables in the
terminal running the commands. Set the URL to `http://localhost:3000` and use a
database name such as `bowz_bops_test`. Apply migrations and seed that test
database before starting. Do not run browser fixtures against shared Neon data.

The M2 My Playlists/Profile tests proposed in
[PR #51](https://github.com/bowz-bops/bowz-bops/pull/51) create isolated accounts
and clean up their own records. That PR also documents the save/unsave endpoint
for the other page owners. Its local lint, production build, migrations, and
seven Chromium scenarios passed; the PR is separate from the deployed M1 guide
and screenshots above. Final M2 screenshots will follow the integrated release.

### Deployment Instructions

The application project is connected to its GitHub repository on Vercel. Keep
`main` as the production branch and develop changes through issue branches and
pull requests. Check the PR's build/test results and deployment logs before
merging; a Vercel permission error is different from an application build error.

In the Vercel **project's** environment settings, verify `DATABASE_URL` points to
the intended Neon branch for each deployment environment. Preview/development
should use the team's designated nonproduction branch. Configure the
application authentication secret there as well. A local `AUTH_URL` value must
not be copied into a hosted deployment. Seed passwords are needed only in the
environment that explicitly runs the seed command; do not seed on every build.

A database connected through `DATABASE_URL` can work even when Vercel's Storage
list is empty. Neon manages the PostgreSQL database, and Vercel runs the app.
Teammates need Neon access or the appropriate connection details to inspect the
database; Vercel membership alone does not provide Neon access. Keep connection
strings and passwords out of issues, screenshots, and this public guide.

## Development History

### Milestone 1

Milestone 1 establishes the foundation of Bowz Bops through initial
application setup and deployment, a landing page, and visual mockups
for sign-in, playlist discovery, playlist details, playlist creation and
editing, and user profiles and personal playlists. It also includes
project documentation, page screenshots, and verified setup instructions.
The team tracks assignments and progress on the M1 project board.

[View the M1 Project Board](https://github.com/orgs/bowz-bops/projects/1/views/2)

### Milestone 2

M2 will introduce shared playlist models and fictional seed data, connect the
page mockups to PostgreSQL, and implement persistent playlist creation, editing,
saving, profile changes, and leaderboard likes. Page owners will update their
Playwright coverage alongside their features. Documentation and screenshots will
be refreshed as working features are merged.

[View the M2 Project Board](https://github.com/orgs/bowz-bops/projects/3/views/2)

## Contact Us

Bowz Bops is developed by four UH Mānoa students.

<div class="team-grid">
  <div class="team-card">
    <img src="https://avatars.githubusercontent.com/u/145536182?s=176&v=4" alt="Kenneth Hironaka's GitHub avatar" width="88" height="88" loading="lazy">
    <strong>Kenneth Hironaka</strong>
    <a href="https://github.com/kenneth-hironaka">@kenneth-hironaka</a>
  </div>
  <div class="team-card">
    <img src="https://avatars.githubusercontent.com/u/123511180?s=176&v=4" alt="Timothy Lovejoy's GitHub avatar" width="88" height="88" loading="lazy">
    <strong>Timothy Lovejoy</strong>
    <a href="https://github.com/LyingCakes">@LyingCakes</a>
  </div>
  <div class="team-card">
    <img src="https://avatars.githubusercontent.com/u/327657024?s=176&v=4" alt="Katrina Flessas's GitHub avatar" width="88" height="88" loading="lazy">
    <strong>Katrina Flessas</strong>
    <a href="https://github.com/katrinaflessas">@katrinaflessas</a>
  </div>
  <div class="team-card">
    <img src="https://avatars.githubusercontent.com/u/330619060?s=176&v=4" alt="Mona Mutzenberg's GitHub avatar" width="88" height="88" loading="lazy">
    <strong>Mona Mutzenberg</strong>
    <a href="https://github.com/mmutze">@mmutze</a>
  </div>
</div>

For questions or feedback, please
[open an issue](https://github.com/bowz-bops/bowz-bops/issues).

