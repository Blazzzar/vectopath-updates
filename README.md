# vectopath-updates

The public update channel ("shelf") for the **Vectopath** WordPress plugin
(slug `vectopath`) — served by GitHub Pages at
`https://blazzzar.github.io/vectopath-updates/`.

Sites running Vectopath read `vectopath.json` (which versions exist on
the `stable` and `beta` tracks, plus retained releases for one-click
rollback) and download the built zips from `zips/`.

Nothing sensitive lives here: the zips contain only the plugin code — no
artwork, no passwords, no keys. The source, history, and docs live
in the private [`vectopath`](https://github.com/Blazzzar/vectopath)
repo.

**Don't edit this repo by hand** — `bin/publish-channel.sh` in the code
repo writes the manifest, adds the new zip, trims retention to the last
5 releases, and prunes unreferenced zips.
