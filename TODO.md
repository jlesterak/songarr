# Songarr TODO

## [IN PROGRESS]

## [PENDING]
- (2026-12-11) **Inbox artist folder follows tag spelling, not the library folder.** Artist folder comes from albumartist||artist exactly, so `Chvrches` (FLAC `ALBUM ARTIST` tag wins over `album_artist`) made a second folder beside `CHVRCHES`, and ASCII `Jay-Z` would sit beside the library's `Jay‐Z` (U+2010). Fixed by hand once. Fix: match case- and punctuation-insensitively to an existing library folder before creating one; list "would create new artist folder" in the attention list. Also: ~250 loose Moody Blues tracks and loose Every Open Eye tracks sit at artist level (no album folders).
- **Incident 2026-11-18 follow-ups** (`docs/incidents/2026-11-18-tests-moved-real-inbox-files.md`): check *City To City / The Road Ahead* and *Woodstock '99* against deemix's history.
- 80 library tracks are MP3 with a FLAC target (imported before the upgrade path, or never re-requested). Re-requesting one upgrades it (checked 2026-10-31); a bulk "upgrade lossy" action would sweep them. The torrent upgrade path (deemix unset) is still proven against mocks only.
- Spotify playlists cap at 100 tracks: the embed page only lists the first 100 (seen 2026-10-12, every big import stopped at exactly 100). Getting past it needs the Spotify Web API, which no longer serves Spotify's own (37i9dQZF…) playlists to client-credentials apps. Decision (owner, 2026-10-18): no Spotify developer app, so the 100-track cap stays; the playlist page now says so when a linked playlist has 100 source tracks.
- SABnzbd still gets the indexer URL (`mode=addurl`); switch to `mode=addfile` if SAB ever runs where it can't reach Prowlarr. SABnzbd/Transmission/Deluge are proven against the mocks only.

## [COMPLETED]
- [COMPLETED] 2026-12-20 (Jake OK 12-07, again 12-20): playlist tidy. 35 holiday playlists prefixed `🎄 `, 10 rotating ones `Mix · ` via `PATCH /api/v1/playlists/:id` (backup `icebox:~/songarr-playlists-bak-20261220.tgz`). Navidrome **keeps** the old playlist when its M3U disappears, so the 44 old-name copies were deleted via Subsonic `deletePlaylist` (`icebox:~/nd-dedupe-renamed.py`; only where the renamed twin existed). `Playlists/Winter.nsp` = any `inPlaylist` over the 35 🎄 playlists by Navidrome id (renaming a 🎄 playlist again changes its id: regenerate Winter.nsp).
- [COMPLETED] 2026-12-20: "The Gardener" FLAC restored (incident 2026-11-18): inbox import into `Shallow Grave (2008)/`; the MP3 sat in a separate `Shallow Grave (2010)/` folder, so the inbox did not replace it. Track 75926042 repointed to the FLAC in db.json with songarr stopped (backup `db.json.bak-20261220-gardener`), duplicate `inbox:` track dropped, Daily Mix 4 M3U line repointed, MP3 + empty folder removed. Inbox note: a file is imported on the second worker cycle after it appears (5 min interval), so moving it in between resets the wait.
- [COMPLETED] 2026-12-20: no old `/tmp/songarr-test-*` dirs left (incident follow-up).
- [COMPLETED] 2026-11-18: slow `npm test` was tests walking the real deemix inbox (default `inboxPaths` now `[]`; suite ~1 s, 75/75; incident doc).
- [COMPLETED] 2026-11-18: "Christmas Crackers" linked add-only (76 of 80 matched); its "No tracks found" was transient (embed fetch now retries once).
- [COMPLETED] 2026-11-18: v0.2.11 released (Jake OK) and live on icebox.
- [COMPLETED] 2026-11-18: 98 duplicate Kings of Leon FLACs in the inbox resolved (`.lrc`/covers copied, inbox copies deleted); inbox FLAC now replaces a lossy library file.
- [COMPLETED] 2026-10-31: confirmed live: library import (FLAC) and deemix MP3-to-FLAC upgrade work; YouTube 403s gone (2,120 of 2,121 imported; the one failure has no YouTube candidates).
- [COMPLETED] 2026-10-31: v0.2.10 released (Jake OK) and live on icebox: the 10-28 "wrong version" review/swap; tests 74/74.
- [COMPLETED] 2026-10-28: "Wrong version" review (search Deezer again and swap everywhere, or delete the file, block its source and re-queue); shipped in v0.2.10.
- [COMPLETED] 2026-10-26: v0.2.9 (playlist cover mosaics) live on icebox; publish job now times out after 20 min (two arm64/QEMU hangs).
- [COMPLETED] 2026-10-25: Navidrome M3U sync confirmed (all 30 `.m3u8` files show as synced playlists).
- [COMPLETED] 2026-10-25: v0.2.8 deployed; ListenBrainz linked, 142/142 matched. Weekly Exploration/Jams were stale since 2026-09-14: if they stay stale, set those two to sync off.
- [COMPLETED] 2026-10-25: ListenBrainz playlist sources (recommended, Weekly Exploration, Weekly Jams, single playlists; ISRC-first matching; 142/142 matched live) and bulk playlist edit (API + grid bar). 72 tests.
- [COMPLETED] 2026-10-20: package.json declares `"license": "Unlicense"` to match LICENSE.
- [COMPLETED] 2026-10-19: arm64 build passed on the laptop (`scripts/build-local.sh --all`); `publish.yml` builds linux/amd64 + linux/arm64 (QEMU).
- [COMPLETED] 2026-10-19: README "Known Limitations" covers YouTube's bot check (HTTP 429 on shared IPs).
(Entries before 2026-10-15 archived 2026-10-24; see git history.)
