# updates

Update hub for ANSHUL's apps. Each app checks one small JSON file here at
launch; installers ship as release assets in this same public repo, so
apps can self-update without their source repos being public.

## How an app checks

Fetch `https://raw.githubusercontent.com/dtvanshulll/updates/main/manifests/<app>.json`:

```json
{
  "latest": "0.2.0",
  "url": "https://github.com/dtvanshulll/updates/releases/download/<app>-v<version>/<installer>.exe",
  "notes": "## What's new\n- ..."
}
```

- `latest` - the newest version (semver, compared against the running build)
- `url` - the installer asset attached to this repo's `<app>-v<version>` release
- `notes` - optional changelog shown on the update screen

## Adding a release

1. Attach the installer to a release tagged `<app>-v<version>` in this repo.
2. Update `manifests/<app>.json` (a workflow validates the JSON on every push).
