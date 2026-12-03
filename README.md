# Voice Recording App

A React web app for collecting voice recordings. Users sign in, read short phrases aloud (quotes, advice and so on), and record each one in the browser. The app uploads every clip to the cloud and keeps track of which phrases each user has already recorded, a lot like a crowd-sourced speech dataset.

I built it in 2022 as a front-end + Firebase project.

## Features

- **Sign-in:** email/password or Google, using Firebase Authentication. Each user gets a profile document in Firestore.
- **Recording in the browser** with `react-media-recorder`. Record, listen back, then submit.
- **Phrase sets stored in Firestore** ("folders" of texts). The record page only shows phrases you haven't recorded yet.
- **Uploads** go to Firebase Storage under the phrase and user, and the clip's link is saved alongside the recording.
- **My account** page listing your recordings.
- **Contribution guidelines** page (what counts as a good recording, common misreadings).

## Stack

React 18 · React Router 6 · Context API · Firebase (Auth, Firestore, Storage) · react-media-recorder · Sass / CSS modules

## Run it

```bash
npm install
npm start          # http://localhost:3000
```

The Firebase project settings are in `src/utils/firebase/firebase.utils.js`. To run the app against your own backend, create a Firebase project with Auth, Firestore and Storage turned on, and replace the `firebaseConfig` values.

## Structure

```
src/
  routes/        home, record, authentification, my account, tips (guidelines), navigation
  components/    audio recorder, sign-in / sign-up forms, dynamic text, user profile, footer
  contexts/      user, files (phrase sets), recordings
  utils/firebase Firebase setup + auth, Firestore and Storage helpers
  text-data.js   seed phrases for the Firestore folders
```
