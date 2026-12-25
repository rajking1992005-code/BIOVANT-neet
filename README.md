# BIOVANT NEET

BIOVANT is a React + TypeScript + Vite study app packaged for Android with Capacitor.

## Source files

The application source needs to be placed in the repository root (the folder containing `package.json`, `src/`, `api/`, `server/`, and `capacitor.config.ts`). The prepared project archive is named `biovant-neet-android-ready.zip`.

## Build an Android APK

After the application source is pushed to `main`:

1. Open **Actions → Build Android APK → Run workflow**.
2. Wait for the workflow to finish.
3. Download `biovant-neet-debug-apk` from the run's **Artifacts** section.

The workflow also runs on pushes to `main`/ `master`. Push a tag such as `v1.0.0` to attach the APK to a GitHub Release.

## Required Actions secrets

Add these under **Settings → Secrets and variables → Actions** if the deployed backend uses them:

- `VITE_SUPABASE_URL`
- `VITE_SUPABASE_ANON_KEY` (public anon/publishable key only)
- `VITE_API_BASE_URL` (HTTPS backend origin)
- `VITE_GOOGLE_CLIENT_ID` (optional)

The Android app still depends on its deployed API and Supabase backend. Never put service-role keys, vault keys, or other server secrets in `VITE_` variables or the APK.
