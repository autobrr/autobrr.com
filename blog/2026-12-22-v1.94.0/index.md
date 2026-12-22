---
slug: v1.94.0
title: v1.94.0
description: "autobrr v1.94.0 release notes: 1 new feature and 12 bug fixes, including mark single notifications as read without confirmation."
authors: [rogerrabbit]
---
## Changelog

### New Features

* feat(notifications): mark single notifications as read without confirmation ([#2907](https://github.com/autobrr/autobrr/pull/2907)) ([@zze0s](https://github.com/zze0s))

### Bug fixes

* fix(auth): prevent concurrent onboarding creating multiple users ([#2906](https://github.com/autobrr/autobrr/pull/2906)) ([@zze0s](https://github.com/zze0s))
* fix(database): SQLite to PostgreSQL convert with invalid UTF-8 text ([#2904](https://github.com/autobrr/autobrr/pull/2904)) ([@zze0s](https://github.com/zze0s))
* fix(feeds): extract magnet links from RSS HTML content ([#2910](https://github.com/autobrr/autobrr/pull/2910)) ([@PleaseStopAsking](https://github.com/PleaseStopAsking))
* fix(filters): allow spaces around the dash in number ranges ([#2916](https://github.com/autobrr/autobrr/pull/2916)) ([@Jetttyy777](https://github.com/Jetttyy777))
* fix(indexers): RetroMoviesClub move to own IRC network and update announce format ([#2901](https://github.com/autobrr/autobrr/pull/2901)) ([@un2t](https://github.com/un2t))
* fix(indexers): parse Crumbs log score with trailing tags ([#2902](https://github.com/autobrr/autobrr/pull/2902)) ([@zze0s](https://github.com/zze0s))
* fix(indexers): support HappyFappy FL and X2 announces ([#2905](https://github.com/autobrr/autobrr/pull/2905)) ([@thef4tdaddy](https://github.com/thef4tdaddy))
* fix(release): continue feed batch after a failed release ([#2913](https://github.com/autobrr/autobrr/pull/2913)) ([@sudo2k16](https://github.com/sudo2k16))
* fix(releases): default freeleech percent to 100 for Freeleech tag ([#2903](https://github.com/autobrr/autobrr/pull/2903)) ([@zze0s](https://github.com/zze0s))
* fix(releases): resolving magnet links with proxy ([#2914](https://github.com/autobrr/autobrr/pull/2914)) ([@zze0s](https://github.com/zze0s))
* fix(transmission): keep TLS skip verify off the shared transport ([#2912](https://github.com/autobrr/autobrr/pull/2912)) ([@sudo2k16](https://github.com/sudo2k16))
* fix(web): align header controls and navigation breakpoints ([#2911](https://github.com/autobrr/autobrr/pull/2911)) ([@sudo2k16](https://github.com/sudo2k16))

### Other work

* build(deps): bump the golang group with 13 updates ([#2908](https://github.com/autobrr/autobrr/pull/2908)) ([@dependabot](https://github.com/dependabot)[bot])
* build(deps): bump the npm group in /web with 17 updates ([#2909](https://github.com/autobrr/autobrr/pull/2909)) ([@dependabot](https://github.com/dependabot)[bot])