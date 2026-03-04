
> **Remember, documentation is king.** For the full official reference, see [Getting Started — Google Play Developer API](https://developers.google.com/android-publisher/getting_started).

This guide walks you through creating a Google Play service account for automated Android app publishing, and storing the credentials as a GitHub repository secret.

---

## Prerequisites

- A [Google Play Developer account](https://play.google.com/console)
- Access to the [Google Cloud Console](https://console.cloud.google.com)
- Your app must already be created in the Google Play Console

> **Important:** The first version of your app must be uploaded **manually** through the Google Play Console before the API can be used for subsequent uploads. Create your app, complete the store listing, upload your first AAB/APK, and submit it to at least one track (e.g., internal testing). Only after this initial manual submission will automated publishing via the service account work.

---

## Step 1 — Create a Google Cloud Project (if needed)

1. Go to the [Google Cloud Console](https://console.cloud.google.com)
2. Create a new project or select an existing one
3. Note the **project ID**

---

## Step 2 — Enable the Google Play Android Developer API

1. In the Google Cloud Console, go to **APIs & Services > Library**
2. Search for **Google Play Android Developer API**
3. Click **Enable**

---

## Step 3 — Create a Service Account

1. Go to **IAM & Admin > Service Accounts**
2. Click **Create Service Account**
3. Fill in:
   - **Name** — e.g., `play-store-publisher`
   - **Description** — e.g., `Service account for automated Play Store uploads`
4. Click **Create and Continue**
5. Skip the optional roles step (permissions are granted in Play Console instead)
6. Click **Done**

---

## Step 4 — Generate a JSON Key

1. From the Service Accounts list, click on the account you just created
2. Go to the **Keys** tab
3. Click **Add Key > Create new key**
4. Select **JSON** as the key type
5. Click **Create** — the JSON file will download automatically

> Keep this file private. Never commit it to version control.

---

## Step 5 — Grant Access in Google Play Console

1. Go to the [Google Play Console](https://play.google.com/console)
2. Navigate to **Setup > API access**
3. Link your Google Cloud project if not already linked
4. Find your service account in the list and click **Manage permissions**
5. Under **App permissions**, add your app and grant the following permissions:
   - **Release to production, exclude devices, and use Play App Signing**
   - **Release apps to testing tracks**
   - **Manage testing tracks and edit tester lists**
6. Click **Invite user**, then **Send invite**

> It may take up to 24 hours for the permissions to propagate.

---

## Step 6 — Store the Secret in GitHub

Go to **Your repository > Settings > Secrets and variables > Actions** and create the following secret:

| Secret name | Value |
|-------------|-------|
| `GOOGLE_PLAY_SERVICE_ACCOUNT_JSON` | The **entire contents** of the downloaded JSON file (paste as plain text, not Base64) |

---

## Step 7 — Use the Secret in Your Workflow

```yaml
- name: Publish to Play Store
  uses: Spaccesi/flutter-actions-suite/publish/play-store@main
  with:
    android-service-account-json: ${{ secrets.GOOGLE_PLAY_SERVICE_ACCOUNT_JSON }}
    android-package-name: com.example.myapp
    android-track: internal
```

---

## Summary

| Step | Action |
|------|--------|
| 1 | Create or select a Google Cloud project |
| 2 | Enable the Google Play Android Developer API |
| 3 | Create a service account |
| 4 | Generate and download a JSON key |
| 5 | Grant the service account access in Google Play Console |
| 6 | Store the JSON key as a GitHub secret |
| 7 | Reference the secret in your workflow |
