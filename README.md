# opencol.github.io

The OpenCol website: what OpenCol is, the download, and every release's changes.
Live at **https://opencol.github.io/**.

The site belongs to the community as much as the game does. Found a typo, a better
screenshot, a feature that deserves a card? Open a pull request — every merge to
`main` is live a minute later.

## What is where

```
src/pages/index.html    the landing page - edit this for the words on the front page
src/pages/rules.html    /rules/ - how rule options are decided
src/pages/404.html      the page for a broken link
src/layout.html         the bar and footer every page shares
assets/site.css         this site's own layout, on top of the design system
assets/vendor/col.css   the OpenCol design system (OpenCol/web-ui), vendored
assets/img/             the screenshots and the ship
site.json               links (Discord, issues, stores) and the download buttons
scripts/build.mjs       turns all of the above into _site/
```

What changes with every OpenCol release is **not** written here. The build reads
it from [OpenCol/OpenCol](https://github.com/OpenCol/OpenCol) on GitHub:

- the version, date and download buttons, from the latest release;
- `/changelog/`, from `CHANGELOG.md` on OpenCol's `main` (`site.json` >
  `changelogRef`), so a fix to it or its pictures shows without a release;
- `/changelog/<version>/`, one page per release, from its release notes;
- the map count and the six featured maps (`site.json` > `maps.featured`), from
  the public catalogue of [OpenCol/maps](https://github.com/OpenCol/maps);
- on `/rules/`, every rule option and the `OPENCOL.INI` defaults, from the
  latest release's CHANGELOG, "The rules" section.

The latest release's packages (`.zip`, and `.tar.gz` for Linux) and the
changelog's pictures are copied into the site (`/download/`, `/media/`). A
package gets a download button when `site.json` > `downloads` has an entry whose
`match` is in its name.

## Run it

```sh
npm install
npm run dev                                  # build and serve on http://localhost:8000
npm run dev -- --offline                     # again, from .cache/, no network
```

A page is plain HTML. `{{name}}` inserts a value the build knows (`{{version}}`,
`{{discordUrl}}`, `{{root}}` for links between pages); a name it does not know
stops the build, so a typo cannot ship.

## The design system

Pages use the classes of [col.css](https://github.com/OpenCol/web-ui) (`col-card`,
`col-btn`, `col-plate`...). Something another OpenCol page could use belongs
there, not in `assets/site.css`. The copy here is a web-ui release; after a new one,
`npm run sync-css -- vX.Y.Z` and commit.

## Deploying

`.github/workflows/pages.yml` builds and deploys on every push to `main`, every
morning, and by hand (*Actions > Pages > Run workflow*).

An OpenCol release reaches the site by itself: OpenCol's release workflow sends
`repository_dispatch: opencol-release` when it has published the release (with
the `SITE_DISPATCH_TOKEN` secret in OpenCol/OpenCol), and the morning build
catches it otherwise. Nothing in this repository changes for a release.

**`snapshot/` is frozen.** It holds what the build read while OpenCol/OpenCol was
private: the releases 0.1 to 0.14, whose notes, packages and pictures live on only
in the private `opencol-archive`, and the maps catalogue. The build lists those
releases beside the live ones and reads from it any file GitHub no longer has.
Do not regenerate or delete it: that would take the old release pages off the site.
