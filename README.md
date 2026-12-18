# su-sws/drupal-patches

Shared Drupal core and contrib patches for SU-SWS sites, applied with
[cweagans/composer-patches](https://github.com/cweagans/composer-patches).

## Hosting our own patches

Patches we write or modify live in `patches/`. When a change merges to `11.x`, the
`Publish patches` workflow publishes that directory to GitHub Pages:

    https://su-sws.github.io/drupal-patches/<file>.patch

To add or change a patch:

1. Add the file to `patches/`. Give changed patches a **new filename** (e.g. add a version or
   date) rather than overwriting one: released versions of this package still point to the old
   URL, and GitHub Pages caches files for a few minutes.
2. Reference it in `composer.json` under `extra.patches` with the Pages URL above.
3. Open a pull request. Merging it publishes the patch and creates a release.

Patches available on drupal.org (issue files or merge request diffs saved as files) can be
referenced there directly.
