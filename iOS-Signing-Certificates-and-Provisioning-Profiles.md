
> **Remember, documentation is king.** For the full official reference, see [Certificates — Apple Developer](https://developer.apple.com/support/certificates/) and [Create an App Store provisioning profile](https://developer.apple.com/help/account/provisioning-profiles/create-an-app-store-provisioning-profile/).

This guide walks you through creating an iOS distribution certificate and provisioning profile, then storing them as GitHub repository secrets.

---

## Prerequisites

- An active [Apple Developer Program](https://developer.apple.com/programs/) membership
- macOS with **Keychain Access** and **Xcode** installed
- Access to the [Apple Developer Portal](https://developer.apple.com/account)

---

## Part A — Distribution Certificate

### Step 1 — Create a Certificate Signing Request (CSR)

1. Open **Keychain Access** on your Mac
2. From the menu bar, select **Keychain Access > Certificate Assistant > Request a Certificate From a Certificate Authority...**
3. Fill in:
   - **User Email Address** — your Apple Developer email
   - **Common Name** — a descriptive name (e.g., `My App Distribution`)
   - **Request is** — select **Saved to disk**
4. Click **Continue** and save the `.certSigningRequest` file

---

### Step 2 — Create the Distribution Certificate

1. Go to [Apple Developer > Certificates](https://developer.apple.com/account/resources/certificates/list)
2. Click the **+** button to create a new certificate
3. Select **Apple Distribution** (used for both App Store and Ad Hoc distribution)
4. Click **Continue**
5. Upload the CSR file from Step 1
6. Click **Continue**, then **Download** the `.cer` file

---

### Step 3 — Install and Export as P12

1. Double-click the downloaded `.cer` file to install it in Keychain Access
2. In Keychain Access, find the certificate under **My Certificates**
3. Right-click the certificate and select **Export...**
4. Choose **Personal Information Exchange (.p12)** as the format
5. Set an **export password** — save this, you will need it later
6. Click **Save**

---

### Step 4 — Encode the P12 with Base64

```bash
# macOS
base64 -i Certificates.p12 | pbcopy
```

---

## Part B — Provisioning Profile

### Step 5 — Create a Provisioning Profile

1. Go to [Apple Developer > Profiles](https://developer.apple.com/account/resources/profiles/list)
2. Click the **+** button to create a new profile
3. Select the appropriate type:
   - **App Store Connect** — for App Store distribution
   - **Ad Hoc** — for testing on registered devices
4. Select your **App ID**
5. Select the **distribution certificate** you created in Step 2
6. *(Ad Hoc only)* Select the **devices** to include
7. Name the profile and click **Generate**
8. **Download** the `.mobileprovision` file

---

### Step 6 — Encode the Provisioning Profile with Base64

```bash
# macOS
base64 -i profile.mobileprovision | pbcopy
```

---

## Step 7 — Store Secrets in GitHub

Go to **Your repository > Settings > Secrets and variables > Actions** and create the following secrets:

| Secret name | Value |
|-------------|-------|
| `IOS_DISTRIBUTION_CERTIFICATE_BASE64` | The Base64-encoded P12 from Step 4 |
| `IOS_DISTRIBUTION_CERTIFICATE_PASSWORD` | The P12 export password from Step 3 |
| `IOS_PROVISIONING_PROFILE_BASE64` | The Base64-encoded provisioning profile from Step 6 |

---

## Step 8 — Use the Secrets in Your Workflow

```yaml
- name: Build iOS
  uses: Spaccesi/flutter-actions-suite/build/ios@main
  with:
    ios-distribution-certificate-base64: ${{ secrets.IOS_DISTRIBUTION_CERTIFICATE_BASE64 }}
    ios-distribution-certificate-password: ${{ secrets.IOS_DISTRIBUTION_CERTIFICATE_PASSWORD }}
    ios-provisioning-profile-base64: ${{ secrets.IOS_PROVISIONING_PROFILE_BASE64 }}
```

---

## Summary

| Step | Action |
|------|--------|
| 1 | Create a Certificate Signing Request (CSR) |
| 2 | Create an Apple Distribution certificate |
| 3 | Export the certificate as a P12 file |
| 4 | Encode the P12 with Base64 |
| 5 | Create a provisioning profile |
| 6 | Encode the provisioning profile with Base64 |
| 7 | Store all three values as GitHub secrets |
| 8 | Reference the secrets in your workflow |
