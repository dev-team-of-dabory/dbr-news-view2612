# dbr-news-view2612

`dabory/dbr-news-views` packages the complete Dabory news Blade views. Install it in each theme’s own `vendor` directory. The current release tag is **v2612.0.1** (December 2026).

## Contents

- `resources/views/news/dbrx2610`: 206 files copied from the latest shared core news views, including 204 Blade templates.
- `composer.json`: package metadata.
- `artifacts/`: Composer artifact ZIPs; retain released versions for rollback.
- `bin/build-artifacts.sh`: builds an optional ZIP using the release version supplied through `COMPOSER_ROOT_VERSION`.
- `tests/view-source.php`: integration check that requires an existing Dabory tenant and its core services.

## Use from a theme

Add this repository to the theme Composer configuration and require the package:

```json
{
    "repositories": [
        {"type": "vcs", "url": "https://github.com/dev-team-of-dabory/dbr-news-view2612.git"}
    ],
    "require": {"dabory/dbr-news-views": "^2612.0"}
}
```

Run `composer update dabory/dbr-news-views --no-dev --no-plugins --no-scripts` to create or update the theme lock, then deploy with `composer install --no-dev --no-plugins --no-scripts`. Private repositories require read access.

The core needs the news view loader (`NewsViewSource` and `NewsViewFinder`) with support for `vendor/dabory/dbr-news-views`. Existing installations of `dabory/news-views` remain supported by the updated loader. When migrating a theme, replace the old Composer requirement with `dabory/dbr-news-views: ^2612.0` and update its lock file. Set `DBR_NEWS_VIEW_SOURCE=vendor` (or `composer`) in the tenant environment. An unset value or `standard` retains legacy core views. Theme overrides under `pro/resources/views/news` take priority. The package contains views; shared PHP services and CSS/JS remain provided by Dabory core.

## Release

Keep `version` out of composer.json; Composer reads the version from Git tags. Synchronize the package views with the core standard, validate and commit the changes, then create an annotated release tag such as `v2612.0.1`.

To build an optional ZIP from that tagged commit, run:

```sh
COMPOSER_ROOT_VERSION=2612.0.1 sh bin/build-artifacts.sh
```

Push the release commit and its tag together. Never move a published tag or overwrite a released ZIP. Use `2612.0.2` for the next compatible fix and `2612.1.0` for compatible feature additions. Core standard views and package views must be updated together; synchronization is not automatic.

Git publication and Packagist registration are separate. This repository can be consumed directly through the VCS repository configuration above.
