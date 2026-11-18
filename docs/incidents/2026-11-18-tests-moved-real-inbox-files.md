# 2026-11-18 Test runs moved real files out of the deemix inbox
Status: open (one file to put back)            Severity: wrong data

## Symptom
`npm test` took ~8 minutes, with `deemix.test.js` and `torrent.e2e.test.js` each over 90 s on their own.
While looking into that, a full-size FLAC ("The Tallest Man on Earth – 06 - The Gardener", 25 MB)
turned up inside a test's temp library under `/tmp/songarr-test-*`.

## Impact
- Since the drop-folder importer landed (2026-10-06, `4a2ce0c`), the default `inboxPaths` was the
  production deemix download folder. On a dev machine where that path is a live network mount, every
  test that runs `worker.processQueue()` scanned the real inbox and, once a file was stable for 30 s,
  **moved** it into the test's temp library. The temp library is deleted when the test file finishes.
- Confirmed: 1 file (The Gardener), moved at 12:03 on 2026-11-18 by a test run that was killed before its
  cleanup, so the file survived. The live instance had queued it in deemix; its track sits at
  `downloading` because the file it waits for is gone.
- Possible: earlier test runs that finished normally deleted whatever they had moved. Two leftover inbox
  folders have no library match: *City To City / The Road Ahead (2005)* (an empty `CD2`) and
  *Various Artists / Woodstock '99 (1999)* (`cover.jpg` only).

## Timeline (local time, UTC-7)
- 2026-10-06: drop-folder importer, with the default inbox set to the production path (git log).
- 2026-11-18 ~11:00–12:10: several test runs while timing the slow suite; one killed at 12:03 leaves the
  FLAC behind (file mtime in the temp dir).
- 2026-11-18 ~12:30: cause found (below); fix and this write-up the same day.

## Evidence
- Active handles sampled every 3 s during the slow test: a single `FSReqPromise` the whole time
  (a long filesystem walk, no network or child processes).
- `fs.promises.readdir` counted by top directory during one deemix test: 216 reads under the production
  inbox, 4 under the test's temp dir.
- `server/db.js` default `inboxPaths` held the production inbox path, picked up by any test with a fresh DB.
- Live DB: "The Gardener" (`75926042`) `status: downloading`, no file; library has only track 07 of that album.
- Leftover inbox check: of 47 inbox album folders with no library audio at the same path, 39 were found
  under a different folder name or by album in the DB, 6 were single compilation tracks filed under the
  track's artist, and 2 remain unexplained (listed above).

## Root cause
- **Verified:** a production path as the default inbox, combined with a test harness that sets the data,
  music and binary dirs to temp but leaves settings defaults alone. The importer moves files, so a test
  could take them.
- **Verified:** the slow suite was the same bug: each worker cycle walked the network share.

## Why it was silent
The importer logs moves at `console.log`, and the test helper silences the console. The live instance only
sees a deemix item that finished with no file, which looks like an ordinary deemix failure.

## Why we can't (fully) prove it
Test runs that finished normally deleted their temp dirs, and there is no record of which test runs ran
while the share was mounted. The two unexplained folders could also be deemix's own partial downloads.

## Actions
- Done: default `inboxPaths` is now `[]`; `test/db.test.js` asserts it. Suite now runs in ~1 s.
- Done: the recovered FLAC was copied out of the temp dir to a safe place.
- Proposed (-> TODO.md): put The Gardener back into the inbox so the live worker imports it; check
  the two unexplained folders against deemix's queue history; delete the old `/tmp/songarr-test-*` dirs
  (some test files don't clean up after themselves).
