# AGENTS.md

Strongcopy is a macOS menu bar accessory app (Swift Package Manager, no Xcode project) that shows a "Copied" HUD when the pasteboard changes. `README.md` is the detailed reference; this file lists what agents need first.

## Layout

- `Sources/Strongcopy`: the app. `Sources/StrongcopyBrand`: icon and menu bar artwork geometry, drawn in code. `Sources/GenerateAppIcon`: writes `AppIcon.icns`.
- `Tests/StrongcopyTests`: XCTest suite (also covers `web/`, e.g. `web/styles.css` and the privacy page's canonical URL).
- `scripts/`: packaging and verification. Shared helpers are in `scripts/lib/` (`app-bundle.sh` builds the bundle for both packagers, `verify.sh` asserts it for both verifiers).
- `Packaging/`: `Info.plist` owns bundle identity; packaging only sets `CFBundleShortVersionString` and `CFBundleVersion`. `Strongcopy.entitlements` is sandbox-only.
- `web/`: static site for strongcopy.mahata.org (plain HTML/CSS, no build step, no JavaScript).

## Commands

```bash
swift build
swift test                       # what CI runs, plus the icon check below
swift run GenerateAppIcon /tmp/AppIcon.icns && scripts/verify-app-icon.sh /tmp/AppIcon.icns
scripts/package-macos.sh 0.1.0 && scripts/verify-macos-package.sh dist/Strongcopy-0.1.0.dmg 0.1.0 1
python3 -m http.server --directory web 8000
```

- Requires full Xcode 26+ (Swift 6.2 tools). If `swift test` fails with `no such module 'XCTest'`, the active developer dir is Command Line Tools; use `DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer swift test`.
- `swift run` builds and then blocks with no output: the app has no window, Dock icon, or logging. Don't use it as a check; it never exits on its own.

## Releases

- Every successful CI run on a push to `main` packages, notarizes, and publishes a new patch release (`.github/workflows/release.yml`). Merging is shipping.
- Changes that can't affect the app should be listed in `paths-ignore` in `.github/workflows/ci.yml` (`web/**` and this file already are). `web/` deploys separately via `pages.yml`.

## Conventions

- Work test-first; add XCTest coverage for behavior changes.
- Artwork is code, not binary assets. `web/icon.svg` and `web/favicon.svg` mirror `StrongcopyBrand` by hand, so update them together.
- Keep the privacy claims true: the app reads only the pasteboard change counter, stores nothing, and makes no network connections. A change to that must update `web/privacy/` in the same commit.
- `StrongcopyLinks.privacyPolicy` in `Sources/Strongcopy/StatusItemController.swift` must match `web/privacy/`'s canonical URL; a test enforces this. Don't move published `web/` URLs (App Store Connect cites them).
- GitHub Actions are pinned to commit SHAs with a trailing version comment.
