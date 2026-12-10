# Releasing

## Changelog

`CHANGELOG.md` is the only changelog, in [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) form. `readme.txt` has no `== Changelog ==` section.

`[Unreleased]` is the difference from the last release, not a work log: a change a user would notice has an entry, a change to something itself new in `[Unreleased]` edits that entry, a fix to a bug that only unreleased work introduced adds none, and work added and then removed leaves nothing. Tests, fixtures, tooling, and developer docs add nothing.

New code says `@since Unreleased`, not a guessed version.

## Version bump

Update the version in **all** of these:

- `readme.txt`: Stable tag
- `package.json`: the `version` field
- `bws-block-visibility-acf-datetime-extension.php`: the `Version` header and `BWS_ACF_DATETIME_VERSION`

Then:

- Move the `[Unreleased]` entries in `CHANGELOG.md` under a `## [X.Y.Z] - YYYY-MM-DD` heading, and update the link references at the bottom.
- Replace every `@since Unreleased` in PHP with the version.
- Add an Upgrade Notice entry to `readme.txt` only if a site owner must act.

## Release

CI is the sole release builder. After the version bump is committed, tag and push:

```
git tag v<version>
git push origin v<version>
```

Pushing a `v*` tag runs `.github/workflows/release.yml`, which:

1. Runs `scripts/check-release.sh`, which fails unless every stated version matches the tag, `CHANGELOG.md` has a section for the version, `readme.txt` has no changelog, and no PHP says `@since Unreleased`.
2. Runs `npm ci` and `npm run package`.
3. Checks that the zip holds the runtime files and no dev files.
4. Creates a GitHub release with that `CHANGELOG.md` section as its body and attaches `bws-block-visibility-acf-datetime-extension-<version>.zip`.

The plugin-update-checker on live sites reads that release asset.

To check before tagging, run `bash scripts/check-release.sh v<version> <notes-file>`. To rebuild a failed release without moving its tag, run the Release workflow by hand (Actions, Run workflow) and give it the tag. This works for tags that contain `scripts/check-release.sh`.

## Package

`npm run package` is what CI runs, and it works locally too. It builds the JS, creates the zip, then adds the version to the filename:

1. `npm run build` compiles `assets/js/editor-control.js` to `build/` with webpack.
2. `wp-scripts plugin-zip` (WordPress's official tool) creates the zip. Because `package.json` has a `files` list (`build/`, `includes/`, `libs/`, the main PHP file, `uninstall.php`, `readme.txt`, `LICENSE`), only those are packaged. Add any new runtime directory or file there or it will not ship.
3. `rename-zip.js` renames the zip to `bws-block-visibility-acf-datetime-extension-<version>.zip` using the version in `package.json`.

The archive's internal directory is the clean slug, `bws-block-visibility-acf-datetime-extension/`, with no version. The version appears only in the zip filename.

`build/` is gitignored and not committed. Run `npm run build` after a fresh clone or any JS change before testing locally.
