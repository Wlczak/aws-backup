# Recently Closed Issues

Kept as searchable context for past architectural calls. The git log has the full history.

| # | Commit | Summary |
| --- | --- | --- |
| — | — | Updated the web minimatch override from 11.0.1 to 11.0.10 to fix wildcard compilation, literal escaping, and shared matcher cache advisories without upgrading other dependencies |
| #384 | — | Made graceful Stop/Continue a two-phase atomic handshake so Continue during drain replans pending uploads in the same run instead of still finalizing as stopped |
| #389 | — | Added Settings → About release checks and operator-confirmed, checksum-verified self-update; restart preserves the executable path, drains SSE promptly, uses backward-compatible `serve` arguments, and warns when replacing a development build |
| — | — | First-password creation now clears any session and requires an explicit login before onboarding can access settings; onboarding-time 401s return to that login screen |
| — | — | Added double-click/no-command launch plus a mandatory web onboarding guide for password, source, and reachable S3 setup, with safe fresh-install defaults and legacy-install compatibility |
| #369 | — | SMB source paths now normalize slash and backslash input into a share-relative path without the leading separator rejected by go-smb2 |
| #367 | — | Added a revision-aware, five-minute in-memory response cache for file list/tree/subtree/stats APIs, bounded by a 128 MiB LRU and invalidated by every application file-table mutation |
| #366 | — | Added an authenticated local folder browser/creator API and a reusable web picker for source, temp, mirror-download, and restore-target directory fields |
| — | — | Dashboard, Files, Logs, Profiles, Restore, and Download now use shared shimmer skeletons for element-level loading feedback instead of leaving empty cards/tables while API calls are in flight |
| #319 | 7884d47 | Final write-buffer flush is now a hard gate before `FinishRun`, so a failed drain aborts the run instead of finalizing it with S3 and SQLite out of sync |
| #316 | 3db259a | `serve` now keeps waiting for engine shutdown after the 10s `Server.Shutdown` deadline expires, so `app.close()` does not tear down DB/storage while a run or post-run DB sync is still draining |
| #305 | — | Shutdown now cancels the restore SQS consumer and closes the app immediately instead of waiting for the consumer to drain, removing the occasional 30s exit stall |
| #313 | — | Dashboard live copy/upload rows now show a frontend-derived speed meter from recent status updates, so active file cards surface throughput without any backend API changes |
| — | — | Cancelled runs now classify interrupted scan-state writes as `cancelled` instead of `failed`, so a mid-run cancel no longer gets misreported when SQLite aborts the status update |
| — | — | Fixed paused scan batches from promoting open ancestor folders into the completed-folder cache, which could make later batches skip unscanned subtrees |
| — | — | Dashboard now has an "Invalidate scan cache" action that clears the persistent completed-folder cache for the active profile via `DELETE /api/scan-cache` |
| — | — | Persistent scan-folder cache now survives run completion in `run_scan_folders`, seeds later full runs from the active profile DB, and is bypassed by scan-only / explicit `ScanPaths` rescans |
| — | — | Logs page now has a "Copy run log" button that copies the selected run's header and full log text to the clipboard |
| — | — | Added a separate browser-log pipeline: public same-origin `/api/client-logs` ingest, authenticated list/clear endpoints, frontend error/toast/request capture, and a debug toggle in the app header |
| — | — | Batched full runs now fail fast on the first real upload error instead of cycling into the next scan batch with the same bad row still pending |
| — | — | Documented that `/api/status` is the authoritative dashboard source of truth and `/api/events` is optional live detail, not a required control plane for scan-only runs |
| — | — | Dashboard now shows a pending current-run card from the returned run ID immediately after start, then reconciles with `/api/status` and SSE once the engine catches up |
| — | — | Fixed the dashboard SSE client to unwrap the event payload correctly, so upload and scan progress events are no longer dropped on parse |
| — | — | Dashboard cancel now shows a local cancelling state, and the scan status line falls back to the run row's scanned count when SSE lags so it stays in sync with the index gadget |
| — | — | Dashboard now batches live SSE run updates every 100 ms so scan-only runs stay responsive when the event stream is chatty |
| — | — | Throttled live copy/upload progress to a 500 ms cadence so the dashboard gets fewer state mutations and the SSE stream carries less chatter |
| — | — | Dashboard current-run stats now show scanned bytes from a real `bytes_scanned` counter instead of reusing upload bytes |
| — | — | Fixed segmented scan pause accounting so the byte budget accumulates across flushes instead of resetting after every DB batch |
| — | — | Batched full scans now resume after each paused folder batch so scan/upload cycles continue until the tree is fully covered |
| #141 | — | Full backup runs now alternate scan batches and uploads on a soft `backup.scan_batch_bytes` budget, persist run-scoped completed folders, and skip already-completed folders on subsequent scan batches |
| — | — | Added cookie auth with a central-config bcrypt hash, public `/api/auth/*` endpoints, and `./aws-backup passwd` bootstrap for first-time setup |
| #195 / #196 | — | Restore-trigger and inventory-sync now run as background jobs with `restore_job_id` / `/api/status` recovery, plus `restore_manifest_*` SSE for inventory manifest fetch/parse |
| — | — | Added a tag-triggered GitHub release workflow that builds the embedded web bundle once, cross-compiles `aws-backup` for Linux/Windows/macOS, and uploads the binaries plus `SHA256SUMS` to the release |
| — | — | CI smoke test now edits the generated active profile config under `/tmp/profiles/default/config.json`, matching `serve`'s central/profile layout so the binary can start with the localdir root injected |
| — | — | Profiles with empty `s3.bucket` can now be activated for setup/scan-only use; S3-dependent actions reject until storage is configured |
| — | — | Cloned profile creation now clears `s3.bucket` and `sqs.queue_url` so new profiles do not accidentally attach to the active profile's bucket or restore queue |
| — | — | Profile management moved to a dedicated page with create, switch, rename, and delete actions; the header now links to that page instead of inline profile controls |
| — | — | Added named backup profiles: central server config plus per-profile source/S3/SQS/backup config and per-profile `index.db`, with idle-only switching from the web header |
| — | — | Dashboard restore counts now exclude the reserved `index.db` snapshot, so it no longer inflates the restored total |
| — | — | Restore estimates now exclude the reserved `index.db` snapshot object so the local DB does not appear as one extra restorable file |
| — | — | Restore downloads now seed their total byte budget before the worker starts, so `/api/status` can replay the full size immediately on refresh |
| — | — | Dashboard "Glacier restores" card now shows `restored X/Y` next to the restored badge so the denominator matches total indexed files |
| — | — | Restore downloads now stage each object in the temp cache first and only promote fully downloaded files into the target directory |
| — | — | Full-download mirror reruns now reuse a DB-backed snapshot of the download folder, and the dashboard has a manual "Rescan download folder" action to refresh that snapshot on demand |
| — | — | Dashboard mirror downloads now have a cancel button so operators can stop a rerun without waiting for the current file to finish |
| — | — | Restore download progress now includes per-file byte meters and the Download page shows a separate download activity section instead of blending it with upload status |
| — | — | Download tab now starts restore downloads in the background, tracks live progress through `/api/status` + `restore_download_*`, and keeps the terminal summary visible after reloads |
| — | — | Logs page now has a clear-all action that truncates `run_logs` via `DELETE /api/run-logs` while preserving the `runs` table history |
| — | — | Download tab now prefills its target directory from `backup.download_dir`, and the dashboard no longer exposes the full-download trigger; the mirror job still exists server-side for direct use |
| — | — | `serve` now auto-creates a starter `config.json` at the resolved config path on first launch, so the manual `config init` bootstrap step is no longer required before the first run |
| — | — | Source rescans now reclassify vanished uploaded/zipped rows as `cloud_only`, keep `missing` reserved for rows absent from both local and S3, and authoritative sync turns cloud-backed rows into `missing` only when the object is actually gone |
| — | — | Restore estimates now include the temporary S3 Standard storage copy in the total, and restore requests accept retention periods up to 180 days |
| — | — | Zip grouping now folds tiny sibling folders into parent-level zip pools even at the top level, so fan-out heavy trees collapse into a few archives instead of thousands of S3 objects |
| — | — | Full-download mirror job now carries an object-count + GET/egress cost estimate for the missing set, so the UI can show the expected download cost once the mirror scan has determined what is actually missing |
| — | — | SQLite connection pool now closes the idle connection after 15 minutes and transparently reopens on the next query; the DB handle itself stays alive for the process lifetime |
| — | — | Dashboard can now trigger a full mirror download from Settings-backed `backup.download_dir`, scan the mirror into `download_present` / `download_checked_at`, and fetch only missing rows (reusing cached zip archives from `backup.tmp_dir` when available) |
| — | — | Download tab now shows a live status line for idle/running/complete/failed restore downloads, alongside the existing progress bar |
| — | — | S3 sync now discovers standalone root objects directly from the bucket listing and normalizes every S3-present row into `uploaded` or `cloud_only`; source rescans preserve bucket-backed state on unchanged rows |
| — | — | Cloud-index sync now ignores standalone DB keys that no longer exist in S3, so the authoritative compare stays bucket-grounded instead of counting stale local metadata as cloud-backed |
| — | — | Staticcheck cleanup removed an unused mirror helper and simplified the mirror zip error accumulation loop to satisfy `S1011`/`U1000` |
| — | — | CI lint job now runs frontend ESLint via `web/npm run lint`, with a checked-in flat config covering JS, TS, and Svelte sources |
| — | — | CI test job now restores the Go module and build caches explicitly before `go test -race -short ./...` |
| — | — | Zip archives now live in a dedicated `zips` table, `files.md5` stores per-file hashes again, and zip-backed files point at the archive row via `files.zip_id` |
| — | — | Promoted `cloud_only` to a stored file state so sync can recreate S3-only rows without source scans collapsing them back to `missing` |
| — | — | Dashboard Index card now shows the restored-file count from restore_status stats |
| #283 | — | Merge sync buttons into one authoritative cloud compare: list S3 objects + zip indexes, compare to the local scan set, recreate cloud-only rows as `cloud_only`, and reset only still-local stale rows to pending |
| — | — | `cloud_only` is now a stored state; legacy `missing` rows without an `s3_key` still stay labeled `missing` |
| — | — | Download tab now reports restored / in-progress / not-restoring counts and only estimates downloadable rows |
| — | — | Added `/api/restore/download` and a separate Download tab for local restore + MD5 verify flow, with `restore_download_*` SSE progress |
| #38 | db02540 | `MarkMissing` includes `zipped` rows |
| #39 | f1880af | `currentRun` leak + `discardResponse` header on panic |
| #43 | b223d84 | Reconcile DB from S3 zip indexes at backup start |
| #44 | de9b06e | `hasPrefixPath` extracted to shared `pathutil` package |
| #63 | e96f640 | `applySettings` closes swapped-out source/storage; PUT settings was 409 during a run *(superseded by deferred-apply, ad3af15)* |
| #80 | — | Reproducible builds via `-trimpath` |
| #82 | 031f359 | `MarkMissing` now includes `pending` and `failed` rows |
| #85 | e96f640 | `Server.Shutdown` waits on `runWg` before DB/storage teardown |
| #86 | 031f359 | `downloadDBFromS3` writes atomically via `.part` + rename |
| #87 | ac6714a | `HasPrefixPath` tolerates trailing slash on prefix |
| #88 | e96f640 | SMB.Open transparently re-dials + remounts on session-level errors |
| #89 | 031f359 | `handlePutSettings` surfaces rollback errors |
| #90 | 031f359 | `source.Scan` cancels walker via `WithCancelCause` on flush failure |
| #91 | e96f640 | `StoragePrefix` accessed via `cfgMu`-guarded `storagePrefix()` |
| #92 | ac6714a | Upload loop uses partial `UpdateUploadStats`, preserves scan count |
| #93 | ac6714a | `runWithID` returns real `runErr` even when `FinishRun` fails |
| #94 | e96f640 | `deps.Config` accessed via `cfgMu`-guarded `snapshotConfig()` / `updateConfig()` |
| #95 | 8589466 | `processZipGroup` uploads `.index.txt` sidecar before the zip |
| #96 | 031f359 | `LoadCloudIndex` skips `.index.txt` sidecars whose zip is missing |
| #97 | ac6714a | `Storage.List` callers normalize prefix via `pathutil.NormalizeS3ListPrefix` |
| #100 | ac6714a | `handleTriggerRun` goroutine defers `cancel()` to release run context |
| #101 | ebfb6c5 | `config.Save` fsyncs tmp file and parent dir for crash-safe atomic write |
| #102 | ebfb6c5 | LocalDir / SMB walkers log + skip per-entry errors instead of aborting |
| #103 | ebfb6c5 | `ReconcileZip` requires `uploaded_at IS NULL` to avoid rebinding modified files |
| #109 | ebfb6c5 | S3 multipart uploads request composed full-object SHA256 checksum |
| #115 | ebfb6c5 | `applySettings` pre-validates the cron expression before any swap |
| #116 | ebfb6c5 | `Storage.PutIfAbsent` via S3 `IfNoneMatch=*`; engine retries on collision |
| #118 | ebfb6c5 | Drain writeBuffer before `FinishRun` so files_uploaded matches DB |
| #121 | ebfb6c5 | `reconcileFromS3` deletes orphan `.index.txt` sidecars |
| #122 | 29dd2d3 | Default `Backup.Schedule = ""` so fresh installs don't silently cron |
| #123 | f74932e | `upload_progress` SSE event with throttled `progressReader` |
| #124 | 601cce6 | Graceful Stop endpoint + `RunStopped` status; engine polls `StopRequested` |
| #125 | 86a44f7 | `syncDBToS3` uses `PutStandard` so the DB sidecar lands in STANDARD tier |
| #126 | 2613de2 | `upload_plan` SSE event carries totals up front |
| #127 | 79220b4 | Resume cached tmp on retry via stable `ind-{fileID}` name |
| #128 | — | Distinguish user-cancel from shutdown-cancel; post-run DB sync to S3 |
| #130 | — | SSE replay of run_log on reconnect |
| #131 | — | `Deps.Storage` is a getter so handlers see the live storage post-swap |
| #133 | 5aa8908 | Pre-flight `skipIfMatches` dedup before each `Storage.Put` |
| #136 | 9004b24 | Dashboard pins active uploads above active copies |
| #137 | b6fa1e3 | `source.Scan` ProgressFn → `scan_progress` SSE event |
| #138 | d26c7fa | Pre-flight `ensureTmpSpace` with 64 MiB margin (cross-platform) |
| #143 | — | Boot-UI HTTP server during S3 index download |
| #153 | — | `Deps.ConfigMu` shared with cmd-side `appState.mu` |
| #70 | — | Dashboard polls `/api/status` at 30s when idle, 3s during a run |
| #64 | — | `/api/files?all=true` capped at 50k rows; oversized indexes 400 with paginate hint |
| #75 | — | Restore verifies bytes against DB md5 in flight; `RestoreOptions.SkipChecksum` opts out |
| #182 | — | `/api/status` treats a stale `currentRun` id as idle (200 + null current) instead of 500 |
| #181 | — | Scheduler trigger uses `context.Background()`; old 5 min timeout only canceled bookkeeping while the engine ran unbounded |
| #183 | — | `decodeJSON` sanitises CR/LF and caps decoder errors at 256 chars (log-injection guard) |
| #176 | — | SSE replay captures cutoff before `ListLogs`; live forwarder drops `run_log` events with `At <= cutoff` to dedupe overlap |
| #169 | — | `runPipeline` logs which group was abandoned when a retry can't be re-queued during a stop, instead of silently bumping `groupErrCount` |
| #173 | — | Schema management migrated from GORM `AutoMigrate` to goose-embedded SQL migrations; `00002_multipart_unique_indexes.sql` enforces partial UNIQUE on `multipart_uploads(file_id|zip_key)` |
| #69 | — | `Stats` MIN(restore_expires_at) scans a `NullString` and parses with multiple layouts; legacy DBs no longer 500 the dashboard on data-format drift |
| — | 4b3b2b9 | Live `copy_progress` SSE event for source→tmp phase |
| — | ea82784 | `S3.MultipartThreshold` config option |
| — | ad3af15 | Settings PUT during a run is queued, not 409'd; applied post-run |
| #170 | — | `reconcileFromS3` skips orphan sidecar delete on cancel — no spurious "orphan delete failed" log on user stop |
| #172 | — | `ListPending` selects only `id, path, size, mtime` (the columns the engine consumes) instead of `SELECT *` |
| #174 | — | `source.Scan` flush goroutine recovers from panic and surfaces it via `flushErrCh` so a bad flush can't deadlock Scan |
| #175 | — | `S3Storage.Get` translates `InvalidObjectState` to new `ErrGlacierThawing` sentinel; restore wraps it as "still thawing" in `RestoreStats.Errors` |
| #190 | — | inventory `parseSchema` strips surrounding double-quotes per column so quoted manifest schemas still match bare names |
| #198 | — | `Dashboard.triggerRun` no longer resets state after the await — `run_start` SSE handler is the sole source of truth |
| #205 | — | `db_sync_failed` clears the pending 8s auto-hide timer so a recent `db_sync_complete` doesn't wipe the failure banner |
| #207 | — | `Files.svelte` clears `searchTimer` and aborts in-flight `load()` writes on unmount |
| #208 | — | `format.bytes()` switched to base-2 (KiB/MiB/GiB) to match StorageSettings + `du` conventions |
| #199 | — | Dashboard upload counters derived from `itemProgress` so SSE replay/reconnect can't double-count |
| #201 | 76093d0 | `subscribeEvents` adds an `onmessage` fallback so untyped SSE frames are forwarded (and warned on in dev) instead of silently dropped |
| #200 | e781690 | Dashboard `itemProgress` evicts oldest terminal items beyond a 200-cap so a 50k-file run doesn't keep every entry in `$state` for the tab lifetime |
| #209 | 45e0789 | Restore double-click confirm resets via `$effect` on `raw`/`targetDir` so editing the path between clicks forces a fresh confirm |
| #211 | 4e64502 | Dashboard/Files/Logs/Restore route polling+action errors through `toast.error` per the project convention; inline `{#if err}` cards removed |
| #202 | 141f9f7 | `Restore.loadInventory` guards on an `aborted` flag so navigating away mid-fetch doesn't write to torn-down `$state` |
| #203 | 552799a | `request<T>` throws a typed `ApiError` with `kind: 'network' \| 'http' \| 'parse'`; HTTP errors carry `status` + first 200 chars of the body |
| #212 | 87770e9 | `selection.pruneToIds(present)`; Files tree-mode load drops dangling selection rows so deletions don't carry into Restore preload |
| #204 | bf6a791 | `api.files` accepts `AbortSignal`; Files.svelte aborts the prior load before each new one; AbortError surfaced as `ApiError` kind=`abort` |
| #197 | 93dd96d | `Server.inventorySyncBusy` CAS-guards `handleInventorySync` so concurrent clicks 409 instead of both downloading the manifest |
| #193 | 93dd96d | `restoreZipMembers` falls back to a case-folded zip-member lookup with a slog.Info "used X" line; ambiguous case-insensitive matches surface as a per-member error |
| #194 | 93dd96d | `writeFromReader` removes the partial dst on any non-checksum error so a zero-byte file doesn't masquerade as a tiny successful restore on retry |
| #188 | dc20388 | `findLatestManifest` skips manifests younger than a 5-minute settle window so a too-fresh manifest doesn't hit NoSuchKey on its data files |
| #189 | dc20388 | `ListLatestKeys` reads LastModified for the chosen manifest and slog.Warns when its age exceeds 2× the configured frequency |
| #192 | dc20388 | Scanner shares a `golang.org/x/time/rate` token bucket (4000 rps, burst 200) across the worker pool to stay under S3's 5500 rps per-prefix HEAD/GET ceiling |
| #191 | dc20388 | `handleRestoreScanFull` and `handleInventorySync` reject with 409 when a backup run is in flight to avoid HEAD-driven status writes racing engine writes on the same `s3_key` |
| #185 | f31f152 | `Consumer.receiveMu` serialises Receive+process between Run and DrainAll so the drain can't fire `OnDrainComplete` while Run is mid-batch |
| #186 | f31f152 | `handleMessage` spawns a heartbeat that calls `ChangeMessageVisibility(visSec)` every visSec/3 so a slow batch can't be redelivered mid-process |
| #187 | f31f152 | `fetchManifest` verifies sibling `manifest.checksum` MD5, asserts `sourceBucket` matches the read bucket, and propagates per-data-file MD5s into `fetchDataKeys` |
| #180 | 4b78a81 | `applyPendingSettings` bails when shutdownCh is closed; persisted config reapplies on next start instead of building new clients during teardown |
| #179 | 4b78a81 | `cachedStats` releases the mutex on cache-hit and uses `singleflight.Do` for misses; errors get a 500ms backoff so a degraded DB isn't replayed instantly |
| #178 | 4b78a81 | `cachedAllFiles` mirrors `cachedStats` (2s TTL keyed on status\|search, singleflight, 500ms error backoff) so a poll loop can't saturate SQLite via `?all=true` |
| #177 | 4b78a81 | `handleTestSource` wraps `source.FromConfig` in a 10s `context.WithTimeout` so a black-holed SMB host can't pin a goroutine for the OS default ~75s |
| #171 | bb9a1c6 | `MarkUploadedMany` checks ctx between rows; `ReconcileZip` checks ctx between chunks so a cancel releases the SQLite write lock at the next chunk boundary |
| #167 | bb9a1c6 | `putResumable` takes runID and tags every emitted `EventUploadProgress`; resume-path emits also throttled to `defaultProgressInterval` |
| #166 | bb9a1c6 | `PutResumable` derives an `uploadCtx` cancelled on first worker error; coalesces errors via `errors.Join`; verifies `len(completed)==expected` before `CompleteMultipart` |
| #168 | bb9a1c6 | `countingReadCloser` tracks per-roundtrip bytes, exposes `Seek` forwarding, and wraps `req.GetBody`; both refund prior bytes via `fn(-n)` so retries don't double-count |
| #132 | 8051920 | `handleDeleteCloudPaths` calls `MarkMissingByPaths` for every successfully-deleted source path so the next existence check doesn't re-upload them |
| #256 | 6d5bfa2 | `engine.New` honors `ZipMaxBytes < 0` as 'disable cap'; only `0` falls back to the 2 GiB default |
| #250 | 349187b | `config.Validate` rejects `sqs.max_messages=0` so an invalid config fails at save time, not on the first ReceiveMessage |
| #271 | 3c1d6df | `cachedAllFiles` re-emits the underlying DB error on cache hit instead of serving an empty 200 |
| #270 | 6c1c157 | `fetchManifest` rejects manifests whose `sourceBucket` is empty or doesn't equal the read bucket — closes the empty-bypass left by #187 |
| #232 | ad60bd7 | `fetchManifest` rejects manifests with any empty `MD5checksum` so per-data-file verification can't be silently skipped |
| — | — | CI `govulncheck` moved to Go 1.25.10 after GO-2026-4971 / GO-2026-4918 in 1.25.9 |
| — | — | Post-run DB sync now uploads a `VACUUM INTO` snapshot instead of the live `index.db` file |
| #275 | e83c614 | `fetchDataKeys` bounds compressed/uncompressed reads (8 GiB hard cap on gzip stream + manifest-Size compressed cap + 1 MiB per-field cap) — gzip-bomb hardening |
| #274 | e438112 | `Validate` URL-parses `s3.endpoint` / `sqs.queue_url`, requires http/https + non-empty host, and rejects IMDS-class hosts to block credential exfiltration / metadata SSRF |
| #273 | c905d34 | `originGuard` chi middleware on `/api` rejects mismatched-Origin requests so a hostile page can't read /api/events on a loopback dev server |
| #272 | 4325aef | `securityHeaders` middleware sets nosniff, frame-ancestors 'none', no-referrer, and a self+inline CSP on every response |
| #77 | — | Dashboard / restore / download SSE handlers now consume typed event objects from `subscribeEvents` and ignore malformed payloads instead of reading `data as any` |
| #99 | — | `backup.chunk_size` now drives scan upsert batching in `source.Scan`; the upload path no longer pretends to batch individual-file staging, so the knob once again matches the documented scan behavior |
| #265 | 81bdbb2 | `MarkRestoreInProgress` predicate uses `COALESCE(restore_status,'') != 'restored'` so legacy NULL rows participate |
| #266 | b072465 | Modified-file branch of `UpsertFile`/`UpsertFileBatch` resets `restore_status` + `restore_expires_at` so a re-uploaded file doesn't carry the prior Glacier-restore lifecycle |
| #268 | 55c663b | `PutResumable` errors immediately when the requested object would require >10000 parts, suggesting a minimum `part_size` |
| #267 | 671e743 | Timed-out `handleTestSource` SMB branch spawns a drain goroutine that closes any late-successful dial |
| #269 | 41f31f9 | `runBootDownload`'s 750 ms shutdown wait now `select`s on `ctx.Done()` so SIGINT during boot tears down promptly |
| #260 / #264 | 6c74e50 | `runBackup` honours `signal.NotifyContext`; `fetchDataKeys` PathUnescapes inventory CSV keys so spaces / `+` survive |
| #263 | 81bb494 | Dashboard log only ingests run_log + run lifecycle events (skips per-thread copy/upload progress) |
| #261 | 0b5d884 | `subscribeEvents` debounces onStatus to open↔error transitions only |
| #262 | d804bdd | Logs `<tr>` and Files path `<td>` get role=button + tabindex + Enter/Space activation |
| dashboard-replay | — | persist `files_planned`/`bytes_planned` on `runs`; `sseReplay` synthesises `upload_plan` so a mid-run page reload sees the progress denominator |
| dashboard-zip-count | — | dashboard `uploads` derivation weights each item by `files` from `upload_start`/`upload_complete` so a zip group of N files counts as N completed, not 1 |
| files-lazy-tree | — | new `/api/files/tree` + `/api/files/subtree-ids`; Files page tree view fetches one folder per expand instead of `all=true` dumping the whole index up front |
| restore-batch | — | `RequestRestore` flips covered rows via one bulk `MarkRestoreInProgressMany` (chunked, deduped) instead of one UPDATE per file — a 2000-file zip restore now takes ms, not minutes |
| scan-batch | — | `UpsertFileBatch` partitions via one bulk SELECT then bulk-inserts new rows + bulk-updates `last_seen_at` for unchanged ones, instead of SELECT+INSERT-or-UPDATE per file. Plus `PRAGMA synchronous=NORMAL` paired with WAL to drop the per-commit fsync. Big scans are several × faster |
| estimate-batch | — | `/api/restore/estimate` runs one `SELECT COUNT(*), SUM(size)` with the path filter pushed into SQL instead of paging the whole index into Go and prefix-matching per row. A "select all" estimate on a 1M-row index goes from seconds to ms |
| estimate-depth | — | `RestoreEstimateStats` chunks the OR'd path filter into batches of `sqlChunkSize` and sums across them, so a ~5000-path estimate no longer trips SQLite's `SQLITE_MAX_EXPR_DEPTH` (default 1000) with `Expression tree is too large` |
| restore-request-progress | — | `RequestRestore` emits `restore_request_*` SSE events (one per archive key, throttled every 10) and the Restore page renders a progress bar under "Request retrieval" so a multi-thousand-file thaw shows live `processed/total` instead of looking hung |
| estimate-skip-thawed | — | `RestoreEstimateStats` and `RequestRestore` now exclude rows whose `restore_status` is `in_progress` or `restored` from the count/bytes used for cost + the trigger's S3 calls — re-issuing on those would just extend the AWS expiry and re-bill retrieval. New `already_in_progress_*` / `already_restored_*` (estimate) and `files_skipped_*` (trigger) fields surface what got filtered, and the Restore page shows them under the estimate + result cards |
| log-trim | — | `run_logs` is now auto-trimmed after every `FinishRun` (and once at startup): per-run cap `backup.log_max_per_run` (default 5000, drops lowest-severity oldest first) + age cutoff `backup.log_retention_days` (default 30). Stops a chatty run from growing the DB unboundedly; runs row + terminal `error_message` are preserved so dashboard history is intact |
| remember-completed | — | dashboard seeds `uploads.completed` from `runs.files_uploaded` on every status poll + on `run_start` SSE replay, so a page reload mid-run recovers the completed count instead of resetting the progress bar to 0 |
| #259 / #257 / #252 / #249 | 8f2c7a7 | defer-Close staged file via closure on Put; `uploadProgressCtx` final emit must-emit-once via dedicated atomic; resume verify checks ctx; SQS S3 event key uses PathUnescape |
| #258 | 403898a | `runServe` waits on the SQS consumer goroutine via a done channel before `app.close()` runs |
| #255 / #233 | 8768f89 / d6bfae2 | `applyMu` serialises post-run `applyPendingSettings`, PUT /api/settings, and `handleTriggerRun` so neither a fresh PUT nor a fresh BuildEngine can race the swap |
| #254 | aef5ee5 | `md5AndSHA256File` hashes a staged zip in a single pass via `io.MultiWriter` |
| #253 | 526b99d | `LocalDir.Walk` surfaces a root-level read error so a transient I/O blip doesn't produce an empty walk + MarkMissing avalanche |
| #245 / #244 / #243 / #242 / #241 / #240 | b5107ca | scheduler trigger panic-recovery; `LocalDir.Open` re-checks via EvalSymlinks; `cachedStats` re-emits err on hit; `Restore` maps `RestoreAlreadyInProgress` / `InvalidObjectState` to sentinels; `?page` capped at 100000; `indexWrittenThisRun` flag distinguishes wrote-vs-matched sidecar |
| #234 / #237 / #236 | aa61e09 | bootui builds the error span via createElement + textContent (no innerHTML); pipeline cancel/stop/ctx-Done preserves ind-* tmps; `events.Bus` enforces a 256-subscriber cap and SSE responds 503 when full |
| #235 / #239 / #238 / #251 | d6bfae2 | SMB negotiation+auth+mount under `conn.SetDeadline`; SMB.Walk aborts on session-level errors instead of silently truncating; `/api/sync*` and `/delete-cloud-paths` use `context.WithoutCancel` + server timeout; new `00003_run_logs_fk.sql` migration restores the documented FK |
| #225 / #246 / #227 / #226 / #228 / #230 / #231 / #248 / #247 | 101cfce | `fetchDataKeys` errors on schema-short rows; `MarkRestoreCleared` clears stale in_progress/restored on no-header HEAD; ctx checks in every chunked DB write; Dashboard fix-action errors go through toast; restore preserves `zf.Mode().Perm()`; Logs.svelte uses an AbortController; `PutResumable` derives `partSize` from stored part max; `File.RestoreExpiresAt` flex-parsed in AfterFind from a NullString-backed shadow column; `db.Stats` computes the soonest restore expiry in Go after parseFlexTime |
| #323 | — | Dashboard SQS-drain and full restore-scan controls honor the persisted active restore job from `/api/status`, preventing duplicate maintenance work after refresh |
| #322 | — | Restore-page inventory sync follows the full active job state from `/api/status`, so the button cannot relaunch once manifest processing advances into its HEAD scan |
| #320 | — | Failed and cancelled restore jobs are rebuilt from `/api/status.restore_job_last` and remain visible after a Restore-page reload |
| #318 | — | Authoritative sync computes `cloud_missing_from_local` against every source-present row instead of only the already cloud-missing subset |
| #317 | — | New zip sidecars store each member's size alongside its path; cloud-only row recreation preserves that size while legacy path-only indexes remain readable |
| #411 | — | Upload reconciliation recovers pending rows after local DB upload metadata loss only when a current zip sidecar matches the exact source-relative path and file size; legacy path-only entries no longer suppress uploads |
| #306 | — | The shared web API wrapper drives a delayed global activity spinner so slow API calls have a consistent visible and accessible busy cue |
| #224 / #221 / #222 / #220 / #219 / #218 / #223 | a4fbbe1 | `decodeJSON` wraps the body in `http.MaxBytesReader(16 MiB)`; config dir is 0o700 + chmod-tightened; `/api/sync*` and `/delete-cloud-paths` 409 when a run is in flight; SQS `Run()` does Receive outside `receiveMu`; heartbeat tolerates 3 consecutive failures before giving up; `safeJoin` walks ancestors via EvalSymlinks; `ListLogs` paginates (default 500, max 5000) |
