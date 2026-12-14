# Piano Coach: deploying to Firebase Hosting

A single-page practice app (HTML only). It runs entirely in the browser; microphone audio is analysed on the device and never uploaded.
It has its own Firebase project (`pianocoach-96d69`) and is completely separate from any other app.

## One-off setup
1. Firebase console -> project `pianocoach-96d69` -> Hosting -> Get started (just to switch Hosting on; you do not need to follow the CLI steps it shows). The app will live at https://pianocoach-96d69.web.app
2. Google Cloud console -> IAM & Admin -> Service accounts (check the project picker says `pianocoach-96d69`) -> Create service account `github-deploy`. Give it ONE role: Firebase Hosting Admin. Then Keys -> Add key -> Create new key -> JSON.
3. GitHub -> this repo -> Settings -> Secrets and variables -> Actions -> New repository secret `FIREBASE_SERVICE_ACCOUNT` = the whole JSON. Delete the downloaded file afterwards.

## Deploying / updating
GitHub -> Actions -> Deploy -> Run workflow. To update the app, replace `public/index.html` and run it again.

## If the first deploy fails
- "Permission denied" / "caller does not have permission": add the role Service Usage Consumer to the service account too.
- "Site not found": finish step 1 (Hosting -> Get started).
