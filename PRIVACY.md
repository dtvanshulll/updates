# StoryClip Privacy Policy

**Last updated: December 3, 2026.** Applies to the StoryClip desktop
application and the storyclip website.

StoryClip is a local-first desktop app: your videos, transcripts and
projects live on your computer, and nothing is collected "about you" in
the way a cloud service collects users. This page states exactly what the
app stores, what it sends, and who sees it.

## What is stored on your PC

Everything the app creates lives under `%LOCALAPPDATA%\StoryClip` and in
the project folders you choose:

- projects, transcripts, split plans, rendered videos and subtitle files
- your preferences (`settings.json`)
- an activity history of uploads, failures and removals (JSONL, trimmed to
  2,000 events, 30-day rotated logs)
- upload quota records

**Credentials are encrypted.** YouTube, Instagram, Telegram, Cloudflare R2
and AI-provider keys/tokens are encrypted with Windows DPAPI
(CryptProtectData), which binds them to your Windows user account — other
local accounts and other machines cannot read them.

## What leaves your PC, and when

The app has no telemetry, no analytics, no crash reporting and no accounts.
Network calls happen only when you trigger a feature:

| Feature | What is sent | To whom |
|---|---|---|
| **YouTube upload** | the video, title/description/hashtags you set | Google (your own connected account, via OAuth) |
| **Instagram publish** | the video — staged briefly in **your own** Cloudflare R2 bucket so Meta can fetch it, then deleted | Meta's Graph API |
| **AI features** (Ranked Moments, AI metadata) — **only if you configure a provider and API key** | excerpts/summaries of the video's transcript | the AI provider you chose (OpenAI-compatible endpoint, NVIDIA NIM, Gemini, or another preset) |
| **Telegram notifications** | success/failure messages | your own Telegram bot |
| **Update check** | a plain request for a small JSON file (no identifier; your IP is visible to GitHub as with any web request) | GitHub (raw.githubusercontent.com) |
| **Video download** (yt-dlp) | a request for the video URL you asked for | the video's host |
| **Google Drive import** | file listings/metadata for the files you pick | Google, using your own API key |
| **Narration** (first run, source builds only) | a one-time model download | GitHub releases (the installed build ships the model bundled) |

If you never configure an AI provider, use Telegram, or connect Instagram,
none of those calls ever happen. The app works fully offline except for the
features that by definition need a network.

## What we collect

- **In the app: nothing.** No identifiers, no usage stats, no crash dumps.
- **On the website:** the feedback form stores whatever you type (an
  optional contact and your message) in a private inbox readable only by
  the developer. Nothing else is collected; no analytics or tracking
  cookies run on the site. If the site later offers optional sign-in, that
  is handled by Clerk (authentication) and covered by an addendum on the
  site itself.

## Deletion

- **Everything in the app:** uninstalling StoryClip removes the program;
  to remove all data, delete `%LOCALAPPDATA%\StoryClip` (Settings →
  General shows the exact folder). Deleting a project inside the app
  deletes its files.
- **YouTube/Google data:** disconnect the account in the app or revoke it
  at myaccount.google.com/permissions.
- **Instagram:** remove StoryClip's access in your Meta developer
  settings.
- **Feedback you sent:** ask and it will be deleted — see contact below.

## Third-party services, summarized

Google (YouTube/Drive), Meta (Instagram), Cloudflare (R2 staging, your own
bucket), the AI provider you configure, Telegram, and GitHub (update
checks, model download). Each processes data under its own privacy policy
once your request reaches it. StoryClip never sells data and has nothing
to sell — it does not have your data.

## Children

StoryClip is not directed at children under 13 and the developer does not
knowingly collect their data (there is nothing to collect).

## Changes

Material changes to this policy ship inside the app's update notes and at
the top of this page with a new date.

## Contact

Questions, deletion requests, anything else: open an issue at
github.com/dtvanshulll/updates or use the feedback form on the website.
