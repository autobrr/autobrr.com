---
slug: v1.93.0
title: v1.93.0
description: "autobrr v1.93.0 release notes: 7 new features and 10 bug fixes, including send `tmdbId` to `Sonarr` and add Swedish translations."
authors: [rogerrabbit]
---
## Changelog

### New Features

* feat(action): send `tmdbId` to `Sonarr` ([#2883](https://github.com/autobrr/autobrr/pull/2883)) ([@tYiZQMr93eYPp](https://github.com/tYiZQMr93eYPp))
* feat(i18n): add Swedish translations ([#2880](https://github.com/autobrr/autobrr/pull/2880)) ([@NickWick13](https://github.com/NickWick13))
* feat(indexers): add AnimeCove ([#2897](https://github.com/autobrr/autobrr/pull/2897)) ([@zze0s](https://github.com/zze0s))
* feat(indexers): add Crumbs ([#2885](https://github.com/autobrr/autobrr/pull/2885)) ([@zze0s](https://github.com/zze0s))
* feat(irc): add per-network bouncer replay setting ([#2898](https://github.com/autobrr/autobrr/pull/2898)) ([@zze0s](https://github.com/zze0s))
* feat(lists): add Trending Albums to the Metacritic dropdown ([#2887](https://github.com/autobrr/autobrr/pull/2887)) ([@s0up4200](https://github.com/s0up4200))
* feat(lists): add new and upcoming PC games to the Metacritic dropdown ([#2888](https://github.com/autobrr/autobrr/pull/2888)) ([@s0up4200](https://github.com/s0up4200))

### Bug fixes

* fix(actions): send paused to Transmission when Add paused is off ([#2891](https://github.com/autobrr/autobrr/pull/2891)) ([@aksbhaskar](https://github.com/aksbhaskar))
* fix(feeds): RSS magnet type fetching torrent links ([#2895](https://github.com/autobrr/autobrr/pull/2895)) ([@zze0s](https://github.com/zze0s))
* fix(filters): reset additional check flags per filter ([#2886](https://github.com/autobrr/autobrr/pull/2886)) ([@zze0s](https://github.com/zze0s))
* fix(i18n): localize cleanup intervals and user menu label ([#2881](https://github.com/autobrr/autobrr/pull/2881)) ([@NickWick13](https://github.com/NickWick13))
* fix(indexers): Crumbs IRC nick and account examples ([#2894](https://github.com/autobrr/autobrr/pull/2894)) ([@zze0s](https://github.com/zze0s))
* fix(indexers): Fuzer download URL with API key ([#2890](https://github.com/autobrr/autobrr/pull/2890)) ([@zze0s](https://github.com/zze0s))
* fix(indexers): TorrentDay IRC parse size as binary ([#2877](https://github.com/autobrr/autobrr/pull/2877)) ([@mvanhorn](https://github.com/mvanhorn))
* fix(irc): network stuck when login precedes end of registration ([#2892](https://github.com/autobrr/autobrr/pull/2892)) ([@mogery](https://github.com/mogery))
* fix(matrix): set release implementation for Matrix announces ([#2878](https://github.com/autobrr/autobrr/pull/2878)) ([@zze0s](https://github.com/zze0s))
* fix(torznab): omit the category parameter when no filters are selected ([#2893](https://github.com/autobrr/autobrr/pull/2893)) ([@mustangpt](https://github.com/mustangpt))

### Other work

* build(ci): build arm images on amd64 runners and gate publish on docker ([#2879](https://github.com/autobrr/autobrr/pull/2879)) ([@zze0s](https://github.com/zze0s))
* ci: drop macos from test matrix ([#2896](https://github.com/autobrr/autobrr/pull/2896)) ([@zze0s](https://github.com/zze0s))