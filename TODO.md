# Songarr TODO

## [IN PROGRESS]

## [PENDING]
- (2026-12-11) **Inbox artist folder follows tag spelling, not the library folder.** Artist folder comes from albumartist||artist exactly, so `Chvrches` (FLAC `ALBUM ARTIST` tag wins over `album_artist`) made a second folder beside `CHVRCHES`, and ASCII `Jay-Z` would sit beside the library's `Jay‐Z` (U+2010). Fixed by hand once. Fix: match case- and punctuation-insensitively to an existing library folder before creating one; list "would create new artist folder" in the attention list. Also: ~250 loose Moody Blues tracks and loose Every Open Eye tracks sit at artist level (no album folders).
- **Playlist tidy + Winter smart playlist** (Jake OK 2026-12-07, blocked: icebox went off the LAN mid-task). Prefix the 34 holiday playlists `🎄 ` and the rotating ones (Daily Mix 1–6, Discover Weekly, Weekly Exploration/Jams, ListenBrainz Recommended) `Mix · ` via `PATCH /api/v1/playlists/:id` (the M3U follows the rename), then write `Playlists/Winter.nsp`: any of `inPlaylist` (path) over the 🎄 M3Us, or title/album keywords. No holiday genre tags exist (Deezer genres only), so tagging files isn't needed for this. Rename one first and check whether Navidrome drops or keeps the old playlist when its M3U disappears.
- **Incident 2026-11-18 follow-ups** (`docs/incidents/2026-11-18-tests-moved-real-inbox-files.md`): put "The Tallest Man on Earth – 06 - The Gardener" (recovered, outside the repo) back into the deemix inbox so the live worker imports it (live track `75926042` sits at `downloading`); check *City To City / The Road Ahead* and *Woodstock '99* against deemix's history; delete old `/tmp/songarr-test-*` dirs (some test files don't clean up).
- 80 library tracks are MP3 with a FLAC target (imported before the upgrade path, or never re-requested). Re-requesting one upgrades it (checked 2026-10-31); a bulk "upgrade lossy" action would sweep them. The torrent upgrade path (deemix unset) is still proven against mocks only.
- Spotify playlists cap at 100 tracks: the embed page only lists the first 100 (seen 2026-10-12, every big import stopped at exactly 100). Getting past it needs the Spotify Web API, which no longer serves Spotify's own (37i9dQZF…) playlists to client-credentials apps. Decision (owner, 2026-10-18): no Spotify developer app, so the 100-track cap stays; the playlist page now says so when a linked playlist has 100 source tracks.
- SABnzbd still gets the indexer URL (`mode=addurl`); switch to `mode=addfile` if SAB ever runs where it can't reach Prowlarr. SABnzbd/Transmission/Deluge are proven against the mocks only.

## [COMPLETED]
- [COMPLETED] 2026-11-18: slow `npm test` (~8 min) was tests walking the real deemix inbox over a network mount, because the default `inboxPaths` was the production path; the importer moved at least one real file into a test's temp library (incident doc). Default is now `[]` (db test asserts it); suite runs in ~1 s, 75/75.
- [COMPLETED] 2026-11-18: "Christmas Crackers" linked add-only (76 of 80 matched, queued in deemix).
- [COMPLETED] 2026-11-18: v0.2.11 released (Jake OK): inbox FLAC-over-lossy, Spotify embed retry, Deezer rate-limit log; tests 75/75.
- [COMPLETED] 2026-11-18: 98 Kings of Leon FLACs in the deemix inbox were the same recordings as the library's FLACs (codec, rate, depth, sample count all equal; only tags/art differ). 85 missing `.lrc` and 7 covers copied into the library, inbox copies deleted. Inbox fix: a FLAC arriving for a track the library holds lossy now replaces that file and takes over its tracks (before, it landed beside the MP3 as a second entry).
- [COMPLETED] 2026-11-18: "Christmas Crackers" "No tracks found" was transient: the page parses fine (80 tracks) from both a desktop and the live container; it failed during the 33-playlist link burst. Embed fetch now retries once on a page with no tracks. Same logs: `getDeezerTrackDetails` TypeError was Deezer's 200-with-`{error}` rate-limit reply; now logged as such.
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
