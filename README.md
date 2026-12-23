# jpgrms apt repository

Apps by jpgrms for Ubuntu on 64-bit PCs, served by GitHub Pages.

Install instructions: https://jpgrmsandoval.github.io/apt

## Maintaining it

- `tools/build-repo-package` builds `jpgrmsandoval-apt`, the package that
  adds this repository and its signing key to a machine. Every app here
  depends on it. Bump `tools/jpgrmsandoval-apt/VERSION` when it changes.
- `tools/publish PACKAGE.deb...` adds packages, signs the index with key
  `24A9 8668 9854 757E EFCE  3ACF C15E 7C97 A136 C39A`, regenerates
  `index.html`, commits and pushes.
- Each app builds its own `.deb` in its own source repository.
