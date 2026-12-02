# TubeDrive website

The public website for the [TubeDrive](https://github.com/prokawsar/tubedrive) Android app: home page, privacy policy and terms of service. These are the pages Google needs to verify TubeDrive's OAuth consent screen.

Plain static HTML and CSS, with no build step and no dependencies.

| Page | File | URL on Vercel |
|---|---|---|
| Home page | `index.html` | `/` |
| Privacy policy | `privacy.html` | `/privacy` |
| Terms of service | `terms.html` | `/terms` |
| Not found | `404.html` | any other path |

`vercel.json` turns on clean URLs (`/privacy` instead of `/privacy.html`).

## Preview locally

```bash
npx serve .          # or: python3 -m http.server 8000
```

## Deploy to Vercel

Either import the GitHub repo at [vercel.com/new](https://vercel.com/new) (Framework preset: **Other**, no build command, output directory `.`), or from this folder:

```bash
npx vercel           # first time: links the project
npx vercel --prod
```

---

## Google OAuth verification checklist

TubeDrive asks for `youtube.upload` and `youtube.readonly`. Both are **sensitive** scopes (not restricted), so verification needs the pages here, a verified domain, scope justifications and a demo video. No security assessment (CASA) is needed.

### 1. Domain

Google only accepts a home page and privacy policy on a domain **you own and have verified** in Google Search Console.

- **Best:** a custom domain (for example `tubedrive.app`) added to the Vercel project.
- A `*.vercel.app` address can be verified in Search Console, but Google's reviewers sometimes reject apps hosted on shared platform domains. A custom domain avoids that.

Verify it at [search.google.com/search-console](https://search.google.com/search-console):
- **Domain property** (custom domain): add the TXT record Google gives you to your DNS.
- **URL-prefix property**: choose *HTML tag* and paste the `<meta name="google-site-verification" ...>` tag into the `<head>` of `index.html` (there's a placeholder comment), or choose *HTML file* and put Google's `google*.html` file in this folder. Redeploy, then click Verify.

Use the **same Google account** that owns the Cloud project, or add that account as an owner in Search Console.

### 2. Google Auth Platform → Branding

In [console.cloud.google.com/auth/branding](https://console.cloud.google.com/auth/branding):

| Field | Value |
|---|---|
| App name | `TubeDrive` (must match the name on the website) |
| User support email | your email |
| App logo | optional. Uploading a logo also needs brand review; leave it empty for a faster review |
| Application home page | `https://<your-domain>/` |
| Application privacy policy link | `https://<your-domain>/privacy` |
| Application terms of service link | `https://<your-domain>/terms` |
| Authorized domains | `<your-domain>` |
| Developer contact | your email |

### 3. Data access → scope justifications

In **Data access**, the scopes should be exactly `youtube.upload` and `youtube.readonly`. Suggested justifications:

> **youtube.upload:** TubeDrive is an Android app that backs up the videos on the user's phone to the user's own YouTube channel as private videos. This scope is used only to upload the videos the user chose (by folder, after explicit in-app consent) with the privacy setting the user picked. There is no server: uploads go directly from the phone to the YouTube Data API.

> **youtube.readonly:** Used to (1) show the user which channel their videos will be uploaded to (channels.list, mine=true), and (2) list the videos TubeDrive previously uploaded to that channel (playlistItems.list on the channel's uploads playlist), so the app does not upload the same video twice after a reinstall or on a new phone. The data is only stored on the user's device and is never shared. A narrower scope can't do this: youtube.upload doesn't allow reading the channel or its uploads.

### 4. Demo video

Upload a video to YouTube (Unlisted is fine) and paste its link in the verification form. It must show:

1. The **app name "TubeDrive"** on the phone and on the consent screen.
2. The **full OAuth flow**: tap *Sign in with Google*, choose the account, the consent screen in **English** with both permissions listed. Show the browser address bar so the **Client ID** in the URL is visible (it must be the client of the project being verified).
3. **Each scope in use**:
   - `youtube.readonly`: the channel name shown after sign-in ("Connected. Videos will go to ...").
   - `youtube.upload`: choose a folder, give consent, record or share a video, show it uploading in the app, then show it in YouTube Studio as **Private**.
   - The duplicate check: show an already uploaded video being marked *Backed up* instead of uploaded again.
4. Optional: Settings → Sign out, to show access can be removed.

Record the phone screen (Android's built-in Screen recorder) and keep it short (2–4 minutes).

### 5. Submit

**Verification Center** → *Prepare for verification* → *Submit*. Google replies by email to the developer contact, usually within a few days to a few weeks. Answer any follow-up questions from the same thread.

### Note on "bring your own project"

TubeDrive currently has each user connect their **own** Google Cloud project. Verifying your project removes the "Google hasn't verified this app" warning **only for people who sign in through your project's client**. Friends who set up their own projects still see it on theirs. Also, everyone signing in through one project shares that project's YouTube API quota.

## License

The website content is © 2026 Kawsar Ahmed. The app is licensed under the Apache License 2.0.
