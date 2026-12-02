# hien.thenguyens.dev

Personal portfolio for Hien Nguyen. It's a single static page built with plain HTML and CSS. There's no framework, build step or JavaScript. It's hosted on Firebase Hosting (Spark plan).

```
public/            # everything that gets deployed
  index.html
  404.html
  styles.css
  favicon.svg
  apple-touch-icon.png
  og-image.png     # 1200×630 social preview
design/            # HTML sources for the two PNGs (not deployed)
firebase.json      # hosting config: headers, caching, clean URLs
.firebaserc        # Firebase project alias (project ID only, not a secret)
```

## Prerequisites

- Node.js and the Firebase CLI: `npm install -g firebase-tools`
- Sign in once: `firebase login`. This opens a browser. Use your personal Google account.

## Preview locally

This runs the Firebase Hosting emulator, which applies the same headers and 404 handling as production:

```bash
firebase emulators:start --only hosting --project demo-portfolio
```

Then open http://localhost:5050. The port is set in `firebase.json`, because macOS AirPlay uses 5000. The `demo-` project ID runs fully offline and needs no sign-in.

For a quick preview without Firebase:

```bash
python3 -m http.server 8000 --directory public
```

## Deploy

Deploys run automatically through GitHub Actions:

| Event | Workflow | Result |
|---|---|---|
| Open or update a pull request to `main` | `.github/workflows/preview.yml` | Deploys to a temporary preview URL (expires in 7 days) and comments the link on the PR |
| Merge or push to `main` | `.github/workflows/deploy.yml` | Deploys to https://hien.thenguyens.dev and checks that it loads |

So the usual flow is: branch → open a PR → check the preview link → merge.
**Anything merged to `main` goes live.** You can also re-run a production deploy from the
**Actions** tab (Deploy → Run workflow).

**If you changed `styles.css`**, bump its version in every page. For example, change
`/styles.css?v=3` to `?v=4` in `public/index.html` and `public/404.html`.
CSS is cached for an hour, so without the bump, returning visitors could see new HTML with an old
stylesheet. The preview workflow fails if `styles.css` changed and the version wasn't bumped.

### How GitHub signs in to Google (no keys)

The workflows use **Workload Identity Federation**. Each run gets a short-lived token, so there is
no service account key anywhere.

- The deploy service account has only the **Firebase Hosting Admin** role.
- The workload identity provider trusts only GitHub Actions tokens from this repository's and
  owner's numeric IDs, so a renamed or re-created repo can't use it.
- Pull requests from forks never run the deploy step.
- The provider name and service account email are stored as repository secrets
  (**Settings → Secrets and variables → Actions**):
  - `GCP_WORKLOAD_IDENTITY_PROVIDER`
  - `GCP_SERVICE_ACCOUNT`

  They're identifiers, not credentials, but storing them as secrets keeps them out of the code
  and masks them in the public Actions logs.

To revoke CI access entirely, run this, or delete the deploy service account in the Google Cloud
console:

```bash
gcloud iam workload-identity-pools delete github --location global --project hien-thenguyens-dev
```

### Manual deploy (fallback)

```bash
firebase deploy --only hosting
```

To try a change on a temporary URL from your machine:

```bash
firebase hosting:channel:deploy preview --expires 7d
```

## Custom domain (one-time setup)

The site is served at `hien.thenguyens.dev`. DNS is managed at **Porkbun**.

> **Don't touch the email records.** The root domain uses iCloud Mail. Leave these alone:
> the MX records, the TXT records at the root (`v=spf1 …` and `apple-domain=…`), `_dmarc` and
> the `sig1._domainkey` CNAME.

1. In the Firebase console, go to **Hosting → Add custom domain** and enter `hien.thenguyens.dev`.
   Leave the redirect option off.
2. Firebase shows the records to add. They're normally:
   - `A` at host `hien` pointing to the IP Firebase shows
   - `TXT` at host `hien` with value `hosting-site=<site-id>`

   Copy the exact values from the console.
3. In Porkbun, open **Domain Management → thenguyens.dev → DNS**. First check that nothing already
   exists at host `hien` (A, AAAA, CNAME or TXT), then add only the records from step 2.
   - Porkbun's default parking setup includes a wildcard `*` CNAME to `pixie.porkbun.com`.
     Real records at `hien` override it for that name, so you don't need to delete it.
4. Wait for Firebase to verify the domain and issue the certificate. This usually takes minutes but
   can take up to 24 hours. HTTPS is automatic and required, because `.dev` is HSTS-preloaded.

Check the records:

```bash
dig +short hien.thenguyens.dev A
```

```bash
dig +short hien.thenguyens.dev TXT
```

```bash
curl -sI https://hien.thenguyens.dev | head -1
```

Check that the email records are unchanged:

```bash
for q in "thenguyens.dev MX" "thenguyens.dev TXT" "sig1._domainkey.thenguyens.dev CNAME"; do dig +short $q; done
```

## Rollback

- **Fastest:** in the Firebase console, go to **Hosting → Release history**, find the last good release
  and choose **⋮ → Roll back**. Nothing is rebuilt, and it takes effect in seconds.
- **From git:** `git revert <bad-commit>` (or check out a good commit), then `firebase deploy --only hosting`.
- **Remove the custom domain entirely:** delete the `hien` A and TXT records in Porkbun and remove the
  domain in Firebase. Don't change any other records.

## Secrets

There aren't any. `.firebaserc` contains only the project ID, which is fine to commit. Never commit
service account keys, CI tokens or `.env` files. `.gitignore` blocks the common names. CI uses
keyless Workload Identity Federation (see Deploy), so there are no GitHub secrets either.
