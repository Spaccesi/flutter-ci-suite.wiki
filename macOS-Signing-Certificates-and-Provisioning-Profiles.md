
> **Remember, documentation is king.** For the full official reference, see [Certificates — Apple Developer](https://developer.apple.com/support/certificates/) and [Create an App Store provisioning profile](https://developer.apple.com/help/account/provisioning-profiles/create-an-app-store-provisioning-profile/).

This guide walks you through creating macOS distribution and installer certificates, a provisioning profile, and storing them as GitHub repository secrets.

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
   - **Common Name** — a descriptive name (e.g., `My App macOS Distribution`)
   - **Request is** — select **Saved to disk**
4. Click **Continue** and save the `.certSigningRequest` file

---

### Step 2 — Create the Distribution Certificate

1. Go to [Apple Developer > Certificates](https://developer.apple.com/account/resources/certificates/list)
2. Click the **+** button to create a new certificate
3. Select **Apple Distribution** (for Mac App Store) or **Developer ID Application** (for direct distribution)
4. Upload the CSR file from Step 1
5. Click **Continue**, then **Download** the `.cer` file

---

### Step 3 — Export the Distribution Certificate as P12

1. Double-click the downloaded `.cer` file to install it in Keychain Access
2. In Keychain Access, find the certificate under **My Certificates**
3. Right-click the certificate and select **Export...**
4. Choose **Personal Information Exchange (.p12)** as the format
5. Set an **export password** — save this for later
6. Click **Save**

---

### Step 4 — Encode the Distribution Certificate with Base64

```bash
base64 -i DistributionCertificate.p12 | pbcopy
```

---

## Part B — Installer Certificate

The installer certificate is required to sign `.pkg` files for Mac App Store submission.

### Step 5 — Create the Installer Certificate

1. Go to [Apple Developer > Certificates](https://developer.apple.com/account/resources/certificates/list)
2. Click the **+** button
3. Select **Mac Installer Distribution** (for Mac App Store) or **Developer ID Installer** (for direct distribution)
4. Upload the **same CSR** from Step 1 (or create a new one)
5. Click **Continue**, then **Download** the `.cer` file

---

### Step 6 — Export the Installer Certificate as P12

1. Double-click the `.cer` file to install it in Keychain Access
2. Find the certificate under **My Certificates**
3. Right-click and select **Export...**
4. Choose **Personal Information Exchange (.p12)** format
5. Set an **export password** — save this for later
6. Click **Save**

---

### Step 7 — Encode the Installer Certificate with Base64

```bash
base64 -i InstallerCertificate.p12 | pbcopy
```

---

## Part C — Provisioning Profile

### Step 8 — Create a Provisioning Profile

1. Go to [Apple Developer > Profiles](https://developer.apple.com/account/resources/profiles/list)
2. Click the **+** button
3. Under **Distribution**, select **Mac App Store Connect**
4. Select your **App ID**
5. Select the **distribution certificate** from Step 2
6. Name the profile and click **Generate**
7. **Download** the `.provisionprofile` file

---

### Step 9 — Encode the Provisioning Profile with Base64

```bash
base64 -i profile.provisionprofile | pbcopy
```

---

## Step 10 — Store Secrets in GitHub

Go to **Your repository > Settings > Secrets and variables > Actions** and create the following secrets:

| Secret name | Value |
|-------------|-------|
| `MACOS_DISTRIBUTION_CERTIFICATE_BASE64` | Base64-encoded distribution P12 from Step 4 |
| `MACOS_DISTRIBUTION_CERTIFICATE_PASSWORD` | Distribution P12 export password from Step 3 |
| `MACOS_INSTALLER_CERTIFICATE_BASE64` | Base64-encoded installer P12 from Step 7 |
| `MACOS_INSTALLER_CERTIFICATE_PASSWORD` | Installer P12 export password from Step 6 |
| `MACOS_PROVISIONING_PROFILE_BASE64` | Base64-encoded provisioning profile from Step 9 |

---

## Step 11 — Use the Secrets in Your Workflow

```yaml
- name: Build macOS
  uses: Spaccesi/flutter-actions-suite/build/macos@main
  with:
    macos-distribution-certificate-base64: ${{ secrets.MACOS_DISTRIBUTION_CERTIFICATE_BASE64 }}
    macos-distribution-certificate-password: ${{ secrets.MACOS_DISTRIBUTION_CERTIFICATE_PASSWORD }}
    macos-installer-certificate-base64: ${{ secrets.MACOS_INSTALLER_CERTIFICATE_BASE64 }}
    macos-installer-certificate-password: ${{ secrets.MACOS_INSTALLER_CERTIFICATE_PASSWORD }}
    macos-provisioning-profile-base64: ${{ secrets.MACOS_PROVISIONING_PROFILE_BASE64 }}
```

---

## Summary

| Step | Action |
|------|--------|
| 1 | Create a Certificate Signing Request (CSR) |
| 2 | Create an Apple Distribution certificate |
| 3–4 | Export and encode the distribution certificate as P12 |
| 5 | Create a Mac Installer Distribution certificate |
| 6–7 | Export and encode the installer certificate as P12 |
| 8–9 | Create and encode a provisioning profile |
| 10 | Store all five values as GitHub secrets |
| 11 | Reference the secrets in your workflow |
