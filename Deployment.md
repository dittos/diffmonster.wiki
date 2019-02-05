## Prepare

Diff Monster (currently) requires Firebase Auth, Firebase Database, Firebase Hosting.

1. [Create Firebase project (free)](https://console.firebase.google.com/)
2. [Create GitHub app and connect it to Firebase](https://firebase.google.com/docs/auth/web/github-auth#before_you_begin)

## Install tools

* Node.js (8.x is recommended. **10.x does not work**)
* [Yarn](https://yarnpkg.com/en/docs/install)
* Firebase CLI: `yarn global add firebase-tools`

## Prepare build

1. Login to Firebase: `firebase login`
2. Clone repo and `cd`: `git clone https://github.com/dittos/diffmonster.git; cd diffmonster`
3. Generate `.firebaserc`: `firebase use --add` (select created project and enter alias `default`)
4. Copy `src/config.js.sample` to `src/config.js` and edit it. (see comments)
5. Install NPM dependencies: `yarn`

## Deploy

Run `yarn run build && firebase deploy` from cloned repo directory.