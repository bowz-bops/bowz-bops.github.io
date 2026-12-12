---
layout: default
title: Bowz Bops
---

[![Application CI](https://github.com/bowz-bops/bowz-bops/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/bowz-bops/bowz-bops/actions/workflows/ci.yml)

## Overview

Bowz Bops gives UH Mānoa students a place to find campus playlists and meet
classmates through music. Browse by major, find students with overlapping artists or songs, and see the stories behind their favorite tracks.

Students create playlists for studying, commuting, the beach, workouts, and
other campus routines. They can save favorites, like public mixes, and discuss
the songs on a playlist. Public profiles bring a student's music, interests,
and playlists together in one place.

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

The M3 application is hosted on Vercel and uses PostgreSQL on Neon. The live release includes Discover People, playlist discussions, customizable profiles, playlist cover uploads, and Spotify playlist import.

## User Guide

The latest screenshots use demonstration data. The authorization and missing-page examples retain their M2 screenshots. Playlists, likes, saves,
comments, and profiles persist in PostgreSQL. Spotify provides embedded previews
and opens full tracks on its own service.

### First Visit

Open Bowz Bops while signed out to browse **Discover Music**. Sign in to create, save, like, or discuss playlists. On phones, use the menu button to open the navigation.

[Open Bowz Bops](https://bowz-bops.vercel.app/)

### Sign In Page

Sign in with your email and password. Signing in normally opens **My Playlists**. If an action prompted you to sign in, you return to the page you were using. Incorrect credentials show an error.

[Open Sign In](https://bowz-bops.vercel.app/auth/signin)

![M3 sign-in form](images/screenshots/m3/sign-in.webp)

### Create Account Page

Registration requires email, password and confirmation, display name, and a unique
username. The account and linked profile are created together. Bio is optional
and can be added later through Edit Profile. Registration opens My Playlists.

[Open Create Account](https://bowz-bops.vercel.app/auth/signup)

![M3 registration form](images/screenshots/m3/create-account.webp)

### Discover Music

Browse public playlists in Studying, Commuting, Beach, Workout, Chill, Party, and
Throwbacks. Search by playlist, creator, or keywords; expand category sections to
see more. Preview a playlist to see up to five tracks, then use the details link for the full list and discussion. Creator names open public profiles. Signed-in users can like, save,
and share playlists. Private playlists are excluded.

[Open Discover](https://bowz-bops.vercel.app/discover)

![M3 public playlist discovery](images/screenshots/m3/discover.webp)

### Discover People

Open **Discover People** to browse public student profiles by major or search
for an artist. Sign in and add your major and favorite music to use **My major**
and see shared artists or songs. Open a result to see that student's profile
and public playlists.

[Open Discover People](https://bowz-bops.vercel.app/discover-people)

![M3 Discover People](images/screenshots/m3/discover-people.webp)

### Playlist Details

Open a playlist to see its creator, category, ordered songs, available duration,
and Spotify track links. Search and sort the track list, select a Spotify preview,
and use persistent like/save controls when signed in. Missing or inaccessible
playlists show an unavailable message.

The **Discussion** section appears below the songs. Sign in to post a comment
or delete one you wrote. Guests can read public discussions. Song suggestions
from other users are deferred.

[Open an example playlist](https://bowz-bops.vercel.app/playlist-details?playlist=17)

![M3 playlist discussion](images/screenshots/m3/discussion.webp)

### Create Playlist

Signed-in students enter a name, category, and visibility. Add songs manually or paste a shareable link into **Spotify playlist link** and choose **Import Spotify tracks**. Imported and manually added songs share one editable list. Bowz Bops saves up to 200 songs per playlist, depending on which tracks Spotify makes available. You can also save a Spotify playlist link on its own to use the embedded player.
Each song requires a title, artist, and valid Spotify track link; year, genre,
and duration in seconds are optional. Add or remove songs, reorder with drag-and-drop
or Move up/Move down, and use **Finish** to save and open the playlist in My Playlists.
**Reset** discards unsaved changes. Use **Add cover** to choose a JPEG, PNG,
or WebP up to 10 MB. The editor previews the compressed cover before saving.
**Fill from Spotify** fills in available track information. Review the result and supply any missing required fields. Genre is optional and entered manually.

[Open Create Playlist](https://bowz-bops.vercel.app/create-playlist)

![M3 playlist creation form](images/screenshots/m3/create-playlist.webp)

### Edit Playlist

Use **Edit** on an owned playlist card in My Playlists. The form loads that
playlist's actual ID and stored songs. Change fields or track order and choose
**Finish** to persist changes; **Reset** restores the loaded version. The server
checks ownership. Use the cover controls to replace or remove your image.
Removing it restores the generated playlist artwork after you save.

![M3 editing a selected owned playlist](images/screenshots/m3/edit-playlist.webp)

### My Profile and Playlists

My Playlists loads the signed-in student's collection and profile. Search and
sort owned playlists; **Create Playlist**, **Edit**, and **View** target the real
pages or selected track dialog. Shuffle changes the dialog's local song order
without changing stored order or starting audio playback. Use **Spotify preview** beside a track to open its inline player.

Saved Playlists appears beneath the owned collection. Saves made on Discover,
Details, or Leaderboard appear here after navigation or refresh. **View** opens the playlist details page, where you can like or comment. Remove offers
**Undo**. Saves remain account-specific across refresh and sign-in. **Edit Profile**
opens a full page. My Playlists displays your profile picture and banner, optional
details and social links, and your **My life in 3 songs** selections. The playlist
share control opens the share options or copies a link you can send yourself.

[Open My Playlists](https://bowz-bops.vercel.app/my-playlists)

![M3 signed-in profile and playlist library](images/screenshots/m3/my-playlists.webp)

### Edit Profile

From My Playlists, select **Edit Profile**. You can update your name, username,
bio, major, hobbies, favorite artists, and social links. Upload a picture for
the circular avatar and choose a separate cover photo. For a banner that fills
the header, select **Fill** and adjust **Crop position** before saving. Remove
either image to restore its default. Choose **Save Changes** to publish your edits.

Under **My life in 3 songs**, add up to three Spotify tracks and explain why
they matter to you. Visitors can listen to available embedded previews or open
the track on Spotify to save it to their library there.

![M3 full-page profile editor](images/screenshots/m3/edit-profile.webp)

### Public Creator Profiles

Select a creator's name on Discover Music, Discover People, Playlist Details,
or Leaderboard. Their profile shows the information they chose to publish,
including social profile links, songs with stories, and public playlists.
Private playlists and account email addresses stay private.

![M3 public creator profile](images/screenshots/m3/public-profile.webp)

### Leaderboard

The leaderboard ranks public playlists by persisted likes. Filter by any of the
seven categories, view tracks, open creator profiles, and like/save when signed
in. Rankings and counts use database records rather than independent mock data.

[Open Leaderboard](https://bowz-bops.vercel.app/leaderboard)

![M3 leaderboard rankings](images/screenshots/m3/leaderboard.webp)

### Change Password

Open the account menu and choose **Change Password**. Enter the current password,
a new password of 6–40 characters, and matching confirmation. **Change** saves the
new password only after verifying the current one; incorrect current passwords
show feedback. **Reset** clears the fields. Sign-in is required.

![M3 Change Password form](images/screenshots/m3/change-password.webp)

### Sign Out

Choose **Sign Out** in the account menu, then confirm on the sign-out page. You
return to **Discover Music**, and account-only pages require sign-in again.

![M3 sign-out confirmation](images/screenshots/m3/sign-out.webp)

### Access and Missing-Page Feedback

The **Not Authorized** page provides permission feedback when access is denied.
An unknown page or missing creator profile shows **Page not found**. Use the navbar to return to Discover or your library. A missing or private
playlist instead shows **Playlist unavailable** on Playlist Details.

![M2 authorization feedback](images/screenshots/m2/not-authorized.webp)

![M2 missing-page feedback](images/screenshots/m2/not-found.webp)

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

### Jyn

- Profile and playlist cover uploads failed on her phone. The error appeared away from the image picker.
- She only learned that meaningful songs require Spotify links after trying to save.
- She liked the Spotify player on her profile and wanted the same preview option for playlist tracks.
- She suggested filling in the song title and artist from the Spotify link.

**Changes made** — Added a phone-photo upload fallback, visible required-field labels, inline Spotify previews in My Playlists, and **Fill from Spotify**. A follow-up expanded autofill with metadata from Spotify’s public player. [App PR #113](https://github.com/bowz-bops/bowz-bops/pull/113) [App PR #107](https://github.com/bowz-bops/bowz-bops/pull/107)

**Follow-up fix released** — Profile picture, profile cover, and playlist cover upload errors now appear next to the affected picker. [App PR #117](https://github.com/bowz-bops/bowz-bops/pull/117)

### Anonymous

- After creating a playlist, the confirmation screen still offered **Save playlist**. The tester suggested removing that option for the playlist’s creator immediately after creation.

**Changes made** — The popup no longer shows **Save playlist** when creators finish making a playlist or reopen their own playlist from **My Playlists**. Other listeners can still save it. [App PR #115](https://github.com/bowz-bops/bowz-bops/pull/115)

### Anonymous

- The embedded Spotify player sounded loud, and the tester couldn’t find a volume control.
- The tester suggested opening **Discover Music** by default so visitors can browse playlists before signing in.

**Volume control** — Spotify’s embedded player offers no volume control that Bowz Bops can add. Listeners can adjust playback volume using their device’s volume controls.

**Landing-page fix released** — Signed-out visitors now land on **Discover Music**. Signing in normally opens **My Playlists**. Signing in from an action returns visitors to the playlist or page they were using. [App PR #117](https://github.com/bowz-bops/bowz-bops/pull/117)

### Anonymous

- The playlist preview already showed every song in the tester’s playlist, so **View full list of songs** was confusing. The tester suggested showing only 5–10 songs in the popup if it keeps that link.

**Fix released** — The playlist popup shows up to five songs. Longer playlists link to **View full list of songs** with the total track count. Shorter playlists link to **View playlist details**. [App PR #117](https://github.com/bowz-bops/bowz-bops/pull/117)

### Anonymous

- The tester suggested bringing an existing Spotify playlist into Bowz Bops, then adding a short caption, to avoid entering every song by hand.
- During preview testing, a teammate noticed that imported tracks and manually added songs appeared separately after saving.

**Changes made** — Users can paste a Spotify playlist link, import tracks, and add a description. Imported and manually added songs now appear together in one ordered Bowz Bops track list after saving. The importer supports up to 200 tracks when Spotify provides access. A 200-track import was verified in preview. [App PR #115](https://github.com/bowz-bops/bowz-bops/pull/115)

### Follow-up from Jyn

- **Saved Playlists:** The track preview made it hard to reach the Like button. **View** now opens the playlist details page. [App PR #118](https://github.com/bowz-bops/bowz-bops/pull/118)
- **Like status on reload:** A previously liked playlist briefly displayed **Like**. The details page now shows a loading state until it knows whether you’ve liked the playlist. [App PR #119](https://github.com/bowz-bops/bowz-bops/pull/119)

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

Use Node.js 24 LTS with its bundled npm, Git, and PostgreSQL 18 (the version used by CI). The application uses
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
   you supplied. Seeding creates demonstration accounts, profiles, and playlists. Repeat runs preserve existing account passwords. New users
   create their own persistent records through the application.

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
`tests/`; each page owner maintains the tests for their page. The suite
uses page objects in `tests/pages/app-pages.ts` for navigation and shared form
interactions, plus isolated fixtures and seeded demonstration accounts. GitHub Actions provisions a disposable PostgreSQL
service, applies migrations, seeds test accounts, then runs lint, build and the
browser tests.

For local browser testing, use a **separate disposable local database** and set
`DATABASE_URL`, `AUTH_SECRET`, `AUTH_URL`, and the seed password variables in the
terminal running the commands. Set the URL to `http://localhost:3000` and use a
database name such as `bowz_bops_test`. Apply migrations and seed that test
database before starting. Do not run browser fixtures against shared Neon data.

The M3 suite covers registration, navigation, Discover Music, Details and comments,
Discover People, Create/Edit, cover uploads, Leaderboard, saved playlists, profile editing, public creator profiles, seeded data, Spotify import and track autofill, and Change Password. Regression tests confirm removed starter routes return 404 and their menu links
are absent for both regular users and administrators. Password tests verify
incorrect-current-password rejection and sign-in with the new password.
Fixtures create unique test accounts and clean up their own records. The library
integration test exercises create → edit → discover → another account saves →
refresh → unsave. CI uses a disposable test database and test-only credentials.

### Make and Review a Change

Routes and route handlers are under `src/app/`, shared UI is in
`src/components/`, and shared validation and database access are in `src/lib/`.
The Prisma schema and checked-in migrations live under `prisma/`.
For a playlist form change, start with `src/components/music/PlaylistEditor.tsx`
and the Create/Edit specs. Update the shared Page Object when the form interaction
changes, then run the relevant specs locally.

Create an `issue-XX` branch from the latest `main`, commit your changes, and open
a PR referencing the issue. GitHub Actions runs Chromium, Firefox, and WebKit
against its own PostgreSQL service. Review the PR and CI before merging.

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
environment that explicitly runs the seed command. The build generates Prisma
and applies checked-in migrations on production. Preview builds skip migrations
by default. Set `APPLY_PREVIEW_MIGRATIONS=1` only on a preview configured with
its own disposable Neon branch.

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

M2 connected the page mockups to PostgreSQL with shared models and seeded
music data. Account/profile creation, playlist creation/editing, persistent saves
and likes, profile editing, privacy checks, and leaderboard rankings are
implemented. Playwright tests cover page behavior and cross-page integration.
M1 and M2 screenshots remain in the repository as development history.

[View the M2 Project Board](https://github.com/orgs/bowz-bops/projects/3/views/2)

### Milestone 3

Milestone 3 added Discover People, playlist discussions, customizable profiles and playlist covers, and **My Life in 3 Songs**. The team expanded the demo playlists and added Playwright coverage for the new flows.

Community testing led to a **Discover Music** landing page for signed-out visitors, upload errors beside the affected picker, clearer labels for required Spotify links, and inline track previews. Playlist popups show up to five songs and hide **Save playlist** from the creator. Users can paste an eligible Spotify playlist link, add a description, and import up to 200 tracks when Spotify provides access. Imported and manually added songs appear together in one ordered Bowz Bops list.

The checked-in [seed catalog](https://github.com/bowz-bops/bowz-bops/blob/84126f297fd2c3d9e09cd381e58134c2ae988c7d/config/settings.development.json) contains 17 demo playlists across seven categories and 93 configured track entries, including 81 direct Spotify track links. Tracks can appear in multiple playlists. These counts describe the seed fixture. Members can also create and share their own mixes and profiles on the live app.

[View the M3 Project Board](https://github.com/orgs/bowz-bops/projects/4/views/1)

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

