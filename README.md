# VX frontend distribution

The Composer package `mathsgod/vx-www-dist` ships compiled assets under
`dist/`. Serve only that directory or use the PUXT-VX Frontend middleware.
Legacy files at the repository root remain for older deployments and are
excluded from the Composer zip archive.

Source lives in [mathsgod/vx](https://github.com/mathsgod/vx).
The publishing workflow checks the newest stable numeric tag hourly.
Use **Run workflow** with an explicit version for an immediate release.
The source package version must match the tag. Published tags are immutable.

Until the package is listed on Packagist, configure the repository in
the consuming application's root composer.json.

```sh
composer config repositories.vx-www-dist vcs https://github.com/mathsgod/vx-www-dist
composer require 'mathsgod/vx-www-dist:^1.0'
```
