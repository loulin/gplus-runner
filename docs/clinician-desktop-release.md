# Gplus Clinician Desktop release (gplus-runner)

`release-macos-clinician-desktop.yml` and `release-windows-clinician-desktop.yml` are the
manual workflow-dispatch entries for the private `loulin/gplus` Gplus Clinician Desktop
release (macOS universal DMG / Windows x64 NSIS installer).

Both workflows are `workflow_dispatch` only and read the `production` or `staging`
GitHub Environment. The source entrypoints remain the truth:

- `apps/gplus-clinician-app/tool/release/release.sh publish --channel <staging|production>`
- `apps/gplus-clinician-app/tool/release/release-windows.sh publish --channel <staging|production>`

## Inputs

| Input | Value |
| --- | --- |
| `profile` | `staging` | `production` |
| `tag` | `gplus-clinician-desktop-vX.Y.Z` (production) or `gplus-clinician-desktop-vX.Y.Z-staging` |
| `source_branch` | Named branch in `loulin/gplus` whose HEAD is the tag commit (usually `master`) |

The annotated desktop tag must already exist at the checked out HEAD before dispatch.
Create it once from the reviewed release commit (the same tag is shared by macOS and
Windows); the workflow verifies the tag object, peeled commit, tag message fields
(`App`, `Channel`, `Targets`, `Source-SHA`), and pubspec version against the checkout.
The macOS and Windows releases remain serial: run one platform to completion before
the other.

## Credentials

The workflows reuse the environment-scoped secrets already used by
`release-macos-desktop.yml` (`ASC_*`, `MAC_DEVELOPER_ID_*`, `QINIU_*`, `RELEASE_TOKEN`)
and `build-windows-desktop.yml` (`SIMPLYSIGN_*`). No new secret is required.
The macOS workflow imports the Developer ID P12 into a temporary keychain and removes
it in an `always()` cleanup step; the Windows workflow derives
`WIN_CSC_SUBJECT_NAME` from the pinned Certum public certificate in
`scripts/certum-code-signing-public.pem` and locates `signtool.exe` from Windows Kits.

Both workflows check out `loulin/gplus` at the named source branch through the
read-only `GPLUS_SOURCE_READER_APP_ID` app token. The token cannot push: the release
tag is created manually before dispatch.
