# jpgrms apt repository

Apps by jpgrms for Ubuntu on 64-bit PCs (amd64) and 64-bit ARM computers
(arm64), served by GitHub Pages.

**Moved to https://packages.jpgrms.com** (repository
[jpgrmsandoval/packages](https://github.com/jpgrmsandoval/packages)).
Machines set up from here move over with their next `sudo apt upgrade`:
`jpgrmsandoval-apt` 2.0 installs `packages-jpgrms` and removes this
repository's entry. This repository stays online so machines that
upgrade later still move; it gets no new releases after Battle Tank
Masters v6.1.0.

**Issues here are for the repository itself** (signing key, `apt update`
errors, the setup package); new ones belong in
[jpgrmsandoval/packages](https://github.com/jpgrmsandoval/packages/issues).
Report bugs in an app on that app's own page, e.g. [Battle Tank Masters](https://github.com/jpgrmsandoval/battle-tank-masters-releases/issues).

## Maintaining it

- `tools/build-repo-package` builds `jpgrmsandoval-apt`: 1.x added this
  repository and its signing key to a machine; 2.0 is the transitional
  package that moves it to packages.jpgrms.com.
- `tools/publish PACKAGE.deb...` adds packages (`all`, `amd64`, `arm64`;
  one index per architecture, `all` packages in each), signs the index with key
  `24A9 8668 9854 757E EFCE  3ACF C15E 7C97 A136 C39A`, regenerates
  `index.html` (now a "moved" page), commits and pushes.
- Each app builds its own `.deb` in its own source repository.
