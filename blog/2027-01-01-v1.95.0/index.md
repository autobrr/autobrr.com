---
slug: v1.95.0
title: v1.95.0
description: "autobrr v1.95.0 release notes: 5 new features and 18 bug fixes, including add sequential download and add DesiTorrents."
authors: [rogerrabbit]
---
## Changelog

### New Features

* feat(actions): add sequential download ([#2948](https://github.com/autobrr/autobrr/pull/2948)) ([@zze0s](https://github.com/zze0s))
* feat(indexers): add DesiTorrents ([#2934](https://github.com/autobrr/autobrr/pull/2934)) ([@zze0s](https://github.com/zze0s))
* feat(indexers): add Vultu ([#2939](https://github.com/autobrr/autobrr/pull/2939)) ([@sa777an](https://github.com/sa777an))
* feat(indexers): update RetroFlix site URL and announce format ([#2927](https://github.com/autobrr/autobrr/pull/2927)) ([@auto98](https://github.com/auto98))
* feat(notifications): add WxPusher Simple Push ([#2937](https://github.com/autobrr/autobrr/pull/2937)) ([@cicdworker](https://github.com/cicdworker))

### Bug fixes

* fix(database): time zone handling in stats, weekly limits and last run times ([#2680](https://github.com/autobrr/autobrr/pull/2680)) ([@thejdubb02](https://github.com/thejdubb02) and [@zze0s](https://github.com/zze0s))
* fix(downloaders): Deluge errors on concurrent pushes ([#2930](https://github.com/autobrr/autobrr/pull/2930)) ([@zze0s](https://github.com/zze0s))
* fix(downloaders): return SABnzbd errors when adding an nzb ([#2921](https://github.com/autobrr/autobrr/pull/2921)) ([@sudo2k16](https://github.com/sudo2k16))
* fix(feeds): bad pubDate failing the whole feed ([#2941](https://github.com/autobrr/autobrr/pull/2941)) ([@zze0s](https://github.com/zze0s))
* fix(feeds): items listing both a torrent and an NZB ([#2944](https://github.com/autobrr/autobrr/pull/2944)) ([@zze0s](https://github.com/zze0s))
* fix(feeds): map newznab and torznab subcategories ([#2942](https://github.com/autobrr/autobrr/pull/2942)) ([@zze0s](https://github.com/zze0s))
* fix(feeds): treat missing torznab downloadvolumefactor as not freeleech ([#2920](https://github.com/autobrr/autobrr/pull/2920)) ([@sudo2k16](https://github.com/sudo2k16))
* fix(filters): keep external webhook headers with = in the value ([#2924](https://github.com/autobrr/autobrr/pull/2924)) ([@ksuvar](https://github.com/ksuvar))
* fix(filters): match ? as one character in wildcards ([#2917](https://github.com/autobrr/autobrr/pull/2917)) ([@Jetttyy777](https://github.com/Jetttyy777))
* fix(filters): reject numbers outside the int32 range ([#2935](https://github.com/autobrr/autobrr/pull/2935)) ([@zze0s](https://github.com/zze0s))
* fix(filters): sanitize match tags when updating a filter ([#2925](https://github.com/autobrr/autobrr/pull/2925)) ([@ksuvar](https://github.com/ksuvar))
* fix(indexers): Curupira missing categories ([#2938](https://github.com/autobrr/autobrr/pull/2938)) ([@zze0s](https://github.com/zze0s))
* fix(indexers): update Fuzer URL ([#2933](https://github.com/autobrr/autobrr/pull/2933)) ([@daymanondev](https://github.com/daymanondev) and [@zze0s](https://github.com/zze0s))
* fix(irc): added indexer channel stuck in Idle on running network ([#2943](https://github.com/autobrr/autobrr/pull/2943)) ([@zze0s](https://github.com/zze0s))
* fix(releases): keep freeleech and metadata on action retry ([#2950](https://github.com/autobrr/autobrr/pull/2950)) ([@zze0s](https://github.com/zze0s))
* fix(web): collapse the settings navigation on small screens ([#2918](https://github.com/autobrr/autobrr/pull/2918)) ([@sudo2k16](https://github.com/sudo2k16))
* fix(web): confirm before closing the drawer on a new API key ([#2919](https://github.com/autobrr/autobrr/pull/2919)) ([@sudo2k16](https://github.com/sudo2k16))
* fix: keep keys in urls out of errors and notifications ([#2922](https://github.com/autobrr/autobrr/pull/2922)) ([@sudo2k16](https://github.com/sudo2k16))

### Other work

* build(deps): bump the golang group with 3 updates ([#2945](https://github.com/autobrr/autobrr/pull/2945)) ([@dependabot](https://github.com/dependabot)[bot])
* build(deps): bump the npm group in /web with 14 updates ([#2946](https://github.com/autobrr/autobrr/pull/2946)) ([@dependabot](https://github.com/dependabot)[bot])
* chore(indexers): deprecate F1Carreras ([#2949](https://github.com/autobrr/autobrr/pull/2949)) ([@zze0s](https://github.com/zze0s))
* ci(release): create draft releases and clean up release notes ([#2947](https://github.com/autobrr/autobrr/pull/2947)) ([@zze0s](https://github.com/zze0s))