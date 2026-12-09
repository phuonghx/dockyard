# Changelog
All notable changes to this project are documented here. Format: [Keep a Changelog](https://keepachangelog.com),
versions follow [Semantic Versioning](https://semver.org).

## [Unreleased]

## [1.0.2] - 2026-12-09
### Fixed
- Volume and network rows no longer raise a `TypeError` on every refresh: the image tag chip read `tags`, which only images have. This flooded the Plasma log and wasted CPU.

## [1.0.1] - 2026-11-27
### Fixed
- Text in the tabs, the status tokens and the chips (for example "In use" and image tags) is now centred instead of sticking to the left edge.
- Tabs are a little taller, so their border no longer hugs the label.
### Changed
- Screenshots in the README and on the website are regenerated.

## [1.0.0] - 2026-11-26
### Added
- First release of Dockyard for Plasma 6 on Fedora.
- Manifest strip: the whole fleet as one row of cells coloured by state.
- Fleet CPU and memory with history, plus per-container CPU, memory and network.
- Containers grouped by Compose project, with project-wide start, stop and restart.
- Per container: start, stop, restart, pause, kill, remove (two-step), coloured live logs, shell, clickable ports.
- Images, volumes and networks with an "unused only" filter and safe removal.
- "Free up space" panel that explains and sizes every clean-up.
- Desktop notifications for crashes, failing health checks and restart loops.
- Docker, rootless Docker and Podman detection; clear "not running" and "no permission" screens.
- Dark and light themes, bundled Geist fonts, keyboard focus, optional running count on the panel icon.
- Translations (see `po/`) and a language picker: the 🌐 button in the popup and a Language setting, applied instantly; "Automatic" follows the system. READMEs in several languages under `docs/i18n/` with language buttons.
- Website on GitHub Pages, one page per language with a language selector with Open Graph, Twitter card, JSON-LD, sitemap and hreflang; README banner.
- `tools/package.sh` and a release workflow that attach `dockyard-<version>.plasmoid` to every `v*` tag.
- Links to the KDE Store and openDesktop.org page in the README, the translated READMEs and the website.
- "Open on" setting to choose which tab the popup starts on.
- Illustrated README (English and Vietnamese), contributor docs, CLA, issue and PR templates, CI.
- `tools/screenshots.sh` regenerates the README images from a fake engine.
