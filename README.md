# website

The gscore web site, served at <https://gscore.music/>.

Nothing of the site is kept here: `.github/workflows/pages.yml` builds it
from [gscoremusic/gscore](https://github.com/gscoremusic/gscore) — the
editor is gscore itself compiled to WebAssembly, and the gallery is gscore
engraving its own samples — and publishes it with GitHub Pages.

It is rebuilt every night, whenever this repository changes, when gscore's
main branch changes (if gscore's Pages workflow is given a `WEBSITE_TOKEN`
secret), and by hand from the Actions tab, which also takes a gscore branch
or tag to build.
