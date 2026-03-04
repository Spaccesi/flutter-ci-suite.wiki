
> **Remember, documentation is king.** For the full official reference, see [Publish a snap — Snapcraft documentation](https://documentation.ubuntu.com/snapcraft/stable/how-to/publishing/publish-a-snap/).

This guide walks you through generating a Snapcraft Store credentials token for automated Linux app publishing, and storing it as a GitHub repository secret.

---

## Prerequisites

- A [Snapcraft](https://snapcraft.io) account
- `snapcraft` CLI installed locally — [installation guide](https://snapcraft.io/docs/installing-snapcraft)
- Your snap name must already be registered with `snapcraft register <snap-name>`

> **Note:** You must register your snap name before you can generate a scoped token or upload any revision. No manual first upload is required — once the name is registered, you can publish directly from CI.

---

## Step 1 — Log In to Snapcraft

Make sure you are logged in locally:

```bash
snapcraft login
```

Follow the prompts to authenticate with your Snapcraft/Ubuntu One account.

---

## Step 2 — Export the Credentials Token

Generate an exportable credentials token:

```bash
snapcraft export-login --snaps=<snap-name> --channels=stable,candidate,beta,edge exported-token.txt
```

Replace `<snap-name>` with your snap's registered name.

Options:
- `--snaps` — restrict the token to specific snaps (recommended)
- `--channels` — restrict the token to specific channels
- `--acls` — restrict to specific permissions (e.g., `package_upload`)

For a more restrictive token (recommended for CI):

```bash
snapcraft export-login --snaps=<snap-name> --acls=package_upload exported-token.txt
```

---

## Step 3 — Store the Secret in GitHub

1. Go to **Your repository > Settings > Secrets and variables > Actions**
2. Click **New repository secret**
3. Name it `SNAP_STORE_TOKEN`
4. Paste the **entire contents** of `exported-token.txt`
5. Click **Create**

> After storing the token, delete the local `exported-token.txt` file.

---

## Step 4 — Use the Secret in Your Workflow

```yaml
- name: Publish to Snap Store
  uses: Spaccesi/flutter-actions-suite/publish/snap-store@main
  with:
    snap-store-token: ${{ secrets.SNAP_STORE_TOKEN }}
```

---

## Summary

| Step | Action |
|------|--------|
| 1 | Log in to Snapcraft locally |
| 2 | Export a scoped credentials token |
| 3 | Store the token as a GitHub secret |
| 4 | Reference the secret in your workflow |
